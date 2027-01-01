---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-SCREEN-INFO-FIELDS-262
batch: 262
record_type: screen_info_fields_ordinary_value_report
evidence_class: 固定源码、普通值模型、实际原件
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
author_task_id: 01a2cd6d-bb8b-7a10-97dc-33a08e7164a4
authored_by: MYOS2-LEAD-002-CODEX-EXEC-122
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time
source_pin_short12: a039d9803ade
status: final
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/332-kernel-screen-info-fields-contract.md
- mykernel/arch/x86_64/include/uapi/asm/bootparam.h
- mykernel/include/uapi/linux/screen_info.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/ioport.h
- mykernel/include/linux/device/pci.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/deferred-findings.yaml
actual_use:
  C332_CASE:
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 2c2bee720590
    path: agent-workspace/lead/MYOS2-LEAD-002/332-kernel-screen-info-fields-contract.md
    blob: eccca5d65c5a
    key: C332
    line:
    - 136
    - 161
    byte:
    - 11063
    - 13818
    five:
    - 2755
    - 26
    - 0
    - 0
    - 2ca0f2b34ea3
    use: 给值及校准边界，实值另由 A/B 各自重取
  C332_RULE:
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 2c2bee720590
    path: agent-workspace/lead/MYOS2-LEAD-002/332-kernel-screen-info-fields-contract.md
    blob: eccca5d65c5a
    key: C332
    line:
    - 113
    - 130
    byte:
    - 8792
    - 10564
    five:
    - 1772
    - 18
    - 0
    - 0
    - 13c18f88da7a
    use: 分格规则、守卫及模型位权
  C332_TYPE:
    ref: refs/heads/agent/MYOS2-LEAD-002
    commit: 2c2bee720590
    path: agent-workspace/lead/MYOS2-LEAD-002/332-kernel-screen-info-fields-contract.md
    blob: eccca5d65c5a
    key: C332
    line:
    - 89
    - 107
    byte:
    - 5713
    - 8365
    five:
    - 2652
    - 19
    - 0
    - 0
    - 91388369c802
    use: 结构和位宽范围
  P_INCL:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/arch/x86_64/include/uapi/asm/bootparam.h
    blob: f820532760e9
    key: P_INCL
    line:
    - 29
    - 33
    byte:
    - 756
    - 880
    five:
    - 124
    - 5
    - 0
    - 0
    - 82755eb2390d
    use: 非汇编分支和显式包含
  P_VID:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/arch/x86_64/include/uapi/asm/bootparam.h
    blob: f820532760e9
    key: P_VID
    line:
    - 43
    - 49
    byte:
    - 1077
    - 1204
    five:
    - 127
    - 7
    - 0
    - 12
    - 95c83064b7c2
    use: 独立 vid_mode
  P_PARENT:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/arch/x86_64/include/uapi/asm/bootparam.h
    blob: f820532760e9
    key: P_PARENT
    line:
    - 120
    - 124
    byte:
    - 2774
    - 2956
    five:
    - 182
    - 5
    - 0
    - 13
    - 262590132ec6
    use: 子结构和相邻注释偏移
  P_HDR:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/arch/x86_64/include/uapi/asm/bootparam.h
    blob: f820532760e9
    key: P_HDR
    line:
    - 161
    - 164
    byte:
    - 4470
    - 4716
    five:
    - 246
    - 4
    - 0
    - 6
    - 71682912fd24
    use: 另一个 hdr 和 e820_table 成员
  P_PACK:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/arch/x86_64/include/uapi/asm/bootparam.h
    blob: f820532760e9
    key: P_PACK
    line:
    - 168
    - 168
    byte:
    - 4831
    - 4858
    five:
    - 27
    - 1
    - 0
    - 0
    - d25a9043dcbe
    use: 父结构 packed
  P_END:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/arch/x86_64/include/uapi/asm/bootparam.h
    blob: f820532760e9
    key: P_END
    line:
    - 218
    - 218
    byte:
    - 7162
    - 7188
    five:
    - 26
    - 1
    - 0
    - 0
    - c8aaf026980d
    use: 非汇编条件末端
  S_INCL:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: S_INCL
    line:
    - 5
    - 5
    byte:
    - 120
    - 152
    five:
    - 32
    - 1
    - 0
    - 0
    - 6e71c49c2765
    use: 类型头拼写
  S_NOTE:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: S_NOTE
    line:
    - 7
    - 9
    byte:
    - 153
    - 215
    five:
    - 62
    - 3
    - 0
    - 0
    - 8dec5c02e040
    use: 仅源码注释
  S_LEGACY:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: S_LEGACY
    line:
    - 11
    - 24
    byte:
    - 216
    - 655
    five:
    - 439
    - 14
    - 0
    - 54
    - 82d93e33a10c
    use: 旧字段、标签与光标位的成员声明
  S_GEOM:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: S_GEOM
    line:
    - 26
    - 33
    byte:
    - 656
    - 932
    five:
    - 276
    - 8
    - 0
    - 33
    - b7491697d698
    use: 线性组、几何、低字、大小码、行距
  S_CHANNEL:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: S_CHANNEL
    line:
    - 34
    - 41
    byte:
    - 932
    - 1168
    five:
    - 236
    - 8
    - 0
    - 40
    - 53fd5a743a00
    use: 红绿蓝和保留通道的两字段
  S_END:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: S_END
    line:
    - 42
    - 49
    byte:
    - 1168
    - 1420
    five:
    - 252
    - 8
    - 0
    - 31
    - 4d0423cd4426
    use: 能力、高字、尾数组和 packed
  U8:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob: 14802a5ae5f4
    key: U8
    line:
    - 20
    - 21
    byte:
    - 442
    - 501
    five:
    - 59
    - 2
    - 0
    - 7
    - fe9f89030706
    use: u8 文本类型来源
  U16:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob: 14802a5ae5f4
    key: U16
    line:
    - 23
    - 24
    byte:
    - 502
    - 564
    five:
    - 62
    - 2
    - 0
    - 6
    - 1a37ebc692f1
    use: u16 文本类型来源
  U32:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob: 14802a5ae5f4
    key: U32
    line:
    - 26
    - 27
    byte:
    - 565
    - 624
    five:
    - 59
    - 2
    - 0
    - 7
    - c6d2ebfc9541
    use: u32 文本类型来源
  U64:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob: 14802a5ae5f4
    key: U64
    line:
    - 29
    - 35
    byte:
    - 625
    - 804
    five:
    - 179
    - 7
    - 0
    - 22
    - f7cae0555698
    use: u64 两分支文本类型来源
  Q01:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_MDA
    line:
    - 51
    - 51
    byte:
    - 1421
    - 1481
    five:
    - 60
    - 1
    - 0
    - 5
    - 9a21148a48cd
    use: 定义和原值
  Q02:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_CGA
    line:
    - 52
    - 52
    byte:
    - 1481
    - 1532
    five:
    - 51
    - 1
    - 0
    - 7
    - 1f0e879a9d87
    use: 定义和原值
  Q03:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_EGAM
    line:
    - 53
    - 53
    byte:
    - 1532
    - 1596
    five:
    - 64
    - 1
    - 0
    - 5
    - 8edb66b602d4
    use: 定义和原值
  Q04:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_EGAC
    line:
    - 54
    - 54
    byte:
    - 1596
    - 1652
    five:
    - 56
    - 1
    - 0
    - 6
    - 6beca70aad73
    use: 定义和原值
  Q05:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_VGAC
    line:
    - 55
    - 55
    byte:
    - 1652
    - 1709
    five:
    - 57
    - 1
    - 0
    - 6
    - b5c1e3ab0405
    use: 定义和原值
  Q06:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_VLFB
    line:
    - 56
    - 56
    byte:
    - 1709
    - 1771
    five:
    - 62
    - 1
    - 0
    - 5
    - 4b3f96f636e3
    use: 定义和原值
  Q07:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_PICA_S3
    line:
    - 58
    - 58
    byte:
    - 1772
    - 1839
    five:
    - 67
    - 1
    - 0
    - 4
    - 28cd8bd3c5a8
    use: 定义和原值
  Q08:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_MIPS_G364
    line:
    - 59
    - 59
    byte:
    - 1839
    - 1908
    five:
    - 69
    - 1
    - 0
    - 2
    - 344cc3509cc4
    use: 定义和原值
  Q09:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_SGI
    line:
    - 60
    - 60
    byte:
    - 1908
    - 1974
    five:
    - 66
    - 1
    - 0
    - 4
    - e3fad829da14
    use: 定义和原值
  Q10:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_TGAC
    line:
    - 62
    - 62
    byte:
    - 1975
    - 2020
    five:
    - 45
    - 1
    - 0
    - 4
    - baeb8f15f601
    use: 定义和原值
  Q11:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_SUN
    line:
    - 64
    - 64
    byte:
    - 2021
    - 2075
    five:
    - 54
    - 1
    - 0
    - 4
    - e4db6234e1fc
    use: 定义和原值
  Q12:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_SUNPCI
    line:
    - 65
    - 65
    byte:
    - 2075
    - 2141
    five:
    - 66
    - 1
    - 0
    - 3
    - 3e4bff20a7ac
    use: 定义和原值
  Q13:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_PMAC
    line:
    - 67
    - 67
    byte:
    - 2142
    - 2208
    five:
    - 66
    - 1
    - 0
    - 4
    - 85258d2ecd01
    use: 定义和原值
  Q14:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_TYPE_EFI
    line:
    - 69
    - 69
    byte:
    - 2209
    - 2263
    five:
    - 54
    - 1
    - 0
    - 6
    - f00f2a1195d7
    use: 定义和原值
  Q15:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_FLAGS_NOCURSOR
    line:
    - 71
    - 71
    byte:
    - 2264
    - 2343
    five:
    - 79
    - 1
    - 0
    - 4
    - 1c7b09bf258c
    use: 定义和原值
  Q16:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_CAPABILITY_SKIP_QUIRKS
    line:
    - 73
    - 73
    byte:
    - 2344
    - 2390
    five:
    - 46
    - 1
    - 0
    - 1
    - 281a219e958c
    use: 定义和原值
  Q17:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: VIDEO_CAPABILITY_64BIT_BASE
    line:
    - 74
    - 74
    byte:
    - 2390
    - 2470
    five:
    - 80
    - 1
    - 0
    - 3
    - 4f298804d92a
    use: 定义和原值
  S_x:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_x
    line:
    - 12
    - 12
    byte:
    - 237
    - 265
    five:
    - 28
    - 1
    - 0
    - 6
    - b9d1ebe1a655
    use: orig_x 的声明、文本类型与偏移注释
  S_y:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_y
    line:
    - 13
    - 13
    byte:
    - 265
    - 293
    five:
    - 28
    - 1
    - 0
    - 6
    - f647323de420
    use: orig_y 的声明、文本类型与偏移注释
  S_pg:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_video_page
    line:
    - 15
    - 15
    byte:
    - 324
    - 359
    five:
    - 35
    - 1
    - 0
    - 3
    - e1b6eda9ddca
    use: orig_video_page 的声明、文本类型与偏移注释
  S_m:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_video_mode
    line:
    - 16
    - 16
    byte:
    - 359
    - 393
    five:
    - 34
    - 1
    - 0
    - 3
    - 26f2d325232f
    use: orig_video_mode 的声明、文本类型与偏移注释
  S_c:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_video_cols
    line:
    - 17
    - 17
    byte:
    - 393
    - 427
    five:
    - 34
    - 1
    - 0
    - 3
    - 2cdf0c46de64
    use: orig_video_cols 的声明、文本类型与偏移注释
  S_f:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.flags
    line:
    - 18
    - 18
    byte:
    - 427
    - 454
    five:
    - 27
    - 1
    - 0
    - 6
    - 74581170da1f
    use: flags 的声明、文本类型与偏移注释
  S_n:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_video_lines
    line:
    - 22
    - 22
    byte:
    - 548
    - 583
    five:
    - 35
    - 1
    - 0
    - 3
    - 8f62e4e62926
    use: orig_video_lines 的声明、文本类型与偏移注释
  S_t:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_video_isVGA
    line:
    - 23
    - 23
    byte:
    - 583
    - 618
    five:
    - 35
    - 1
    - 0
    - 3
    - d04015138666
    use: orig_video_isVGA 的声明、文本类型与偏移注释
  S_pt:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.orig_video_points
    line:
    - 24
    - 24
    byte:
    - 618
    - 655
    five:
    - 37
    - 1
    - 0
    - 3
    - 4f41febb30d1
    use: orig_video_points 的声明、文本类型与偏移注释
  S_w:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.lfb_width
    line:
    - 27
    - 27
    byte:
    - 704
    - 735
    five:
    - 31
    - 1
    - 0
    - 5
    - fb01bf79ad13
    use: lfb_width 的声明、文本类型与偏移注释
  S_h:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.lfb_height
    line:
    - 28
    - 28
    byte:
    - 735
    - 767
    five:
    - 32
    - 1
    - 0
    - 5
    - 03577e538bc7
    use: lfb_height 的声明、文本类型与偏移注释
  S_d:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.lfb_depth
    line:
    - 29
    - 29
    byte:
    - 767
    - 798
    five:
    - 31
    - 1
    - 0
    - 5
    - 4e4734bd6084
    use: lfb_depth 的声明、文本类型与偏移注释
  S_Lo:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.lfb_base
    line:
    - 30
    - 30
    byte:
    - 798
    - 828
    five:
    - 30
    - 1
    - 0
    - 5
    - 36cf4dd7e103
    use: lfb_base 的声明、文本类型与偏移注释
  S_s:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.lfb_size
    line:
    - 31
    - 31
    byte:
    - 828
    - 858
    five:
    - 30
    - 1
    - 0
    - 5
    - 98372d2b0ede
    use: lfb_size 的声明、文本类型与偏移注释
  S_j:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.lfb_linelength
    line:
    - 33
    - 33
    byte:
    - 897
    - 932
    five:
    - 35
    - 1
    - 0
    - 4
    - 2359b2f3d1a4
    use: lfb_linelength 的声明、文本类型与偏移注释
  S_red_size:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.red_size
    line:
    - 34
    - 34
    byte:
    - 932
    - 961
    five:
    - 29
    - 1
    - 0
    - 5
    - 7746fe0fba4d
    use: red_size 的声明、文本类型与偏移注释
  S_red_pos:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.red_pos
    line:
    - 35
    - 35
    byte:
    - 961
    - 989
    five:
    - 28
    - 1
    - 0
    - 5
    - b29eff92de90
    use: red_pos 的声明、文本类型与偏移注释
  S_green_size:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.green_size
    line:
    - 36
    - 36
    byte:
    - 989
    - 1020
    five:
    - 31
    - 1
    - 0
    - 5
    - 96c796ae7e6e
    use: green_size 的声明、文本类型与偏移注释
  S_green_pos:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.green_pos
    line:
    - 37
    - 37
    byte:
    - 1020
    - 1050
    five:
    - 30
    - 1
    - 0
    - 5
    - 1197f499ec84
    use: green_pos 的声明、文本类型与偏移注释
  S_blue_size:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.blue_size
    line:
    - 38
    - 38
    byte:
    - 1050
    - 1080
    five:
    - 30
    - 1
    - 0
    - 5
    - 2667cfe51bff
    use: blue_size 的声明、文本类型与偏移注释
  S_blue_pos:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.blue_pos
    line:
    - 39
    - 39
    byte:
    - 1080
    - 1109
    five:
    - 29
    - 1
    - 0
    - 5
    - 2e07c966d402
    use: blue_pos 的声明、文本类型与偏移注释
  S_rsvd_size:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.rsvd_size
    line:
    - 40
    - 40
    byte:
    - 1109
    - 1139
    five:
    - 30
    - 1
    - 0
    - 5
    - 2f794418b05d
    use: rsvd_size 的声明、文本类型与偏移注释
  S_rsvd_pos:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.rsvd_pos
    line:
    - 41
    - 41
    byte:
    - 1139
    - 1168
    five:
    - 29
    - 1
    - 0
    - 5
    - 9b24bc7b58b7
    use: rsvd_pos 的声明、文本类型与偏移注释
  S_K:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.capabilities
    line:
    - 46
    - 46
    byte:
    - 1295
    - 1328
    five:
    - 33
    - 1
    - 0
    - 4
    - 2f096f827f07
    use: capabilities 的声明、文本类型与偏移注释
  S_Hi:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info.ext_lfb_base
    line:
    - 47
    - 47
    byte:
    - 1328
    - 1361
    five:
    - 33
    - 1
    - 0
    - 4
    - 5943e3a11ea1
    use: ext_lfb_base 的声明、文本类型与偏移注释
  S_tail:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/linux/screen_info.h
    blob: 72169c66bb1b
    key: screen_info._reserved
    line:
    - 48
    - 48
    byte:
    - 1361
    - 1393
    five:
    - 32
    - 1
    - 0
    - 4
    - a0ac06154c30
    use: _reserved 的声明、文本类型与偏移注释
  R261_io:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/linux/kernel/ioport.h
    blob: 4a2ac2f58b56
    key: IORESOURCE_PCI_EA_BEI
    line:
    - 127
    - 127
    byte:
    - 4666
    - 4736
    five:
    - 70
    - 1
    - 0
    - 4
    - 636ec524c41c
    use: bit5
  R261_read:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/linux/device/pci.h
    blob: ea7f708f9879
    key: PCI_OP_READ
    line:
    - 2802
    - 2803
    byte:
    - 105041
    - 105158
    five:
    - 117
    - 2
    - 0
    - 6
    - 51439e9f489c
    use: byte, u8 and width 1
  R261_id:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    blob: c94ea649681d
    key: PCI_CAP_ID_EA
    line:
    - 225
    - 229
    byte:
    - 10348
    - 10617
    five:
    - 269
    - 5
    - 0
    - 18
    - 5fd41dbaccf1
    use: ID group
  R261_alias:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    blob: c94ea649681d
    key: PCI_CAP_ID_MAX
    line:
    - 230
    - 230
    byte:
    - 10617
    - 10657
    five:
    - 40
    - 1
    - 0
    - 3
    - c341625732d7
    use: alias of EA
  R261_cap_fields:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    blob: c94ea649681d
    key: capability next/flags/size
    line:
    - 231
    - 233
    byte:
    - 10657
    - 10814
    five:
    - 157
    - 3
    - 0
    - 10
    - f092f0f5f567
    use: field locations
  R261_calc:
    ref: refs/remotes/origin/time
    commit: a039d9803ade
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    blob: c94ea649681d
    key: PCI_EA compound fields
    line:
    - 407
    - 411
    byte:
    - 19511
    - 19777
    five:
    - 266
    - 5
    - 0
    - 17
    - 659126b35d1d
    use: Base, MaxOffset, bit1 and low mask
  A_C01:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C01
    line:
    - 1742
    - 1755
    byte:
    - 84408
    - 100197
    five:
    - 15789
    - 14
    - 0
    - 0
    - 9dd2108897aa
    use: C01 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C02:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C02
    line:
    - 1757
    - 1770
    byte:
    - 100204
    - 115985
    five:
    - 15781
    - 14
    - 0
    - 0
    - d11b033f7a08
    use: C02 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C03:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C03
    line:
    - 1772
    - 1785
    byte:
    - 115992
    - 131774
    five:
    - 15782
    - 14
    - 0
    - 0
    - 1c9ff1c277b1
    use: C03 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C04:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C04
    line:
    - 1787
    - 1800
    byte:
    - 131781
    - 147574
    five:
    - 15793
    - 14
    - 0
    - 0
    - 838c7508a810
    use: C04 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C05:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C05
    line:
    - 1802
    - 1815
    byte:
    - 147581
    - 163350
    five:
    - 15769
    - 14
    - 0
    - 0
    - 486b6237c2a2
    use: C05 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C06:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C06
    line:
    - 1817
    - 1830
    byte:
    - 163357
    - 179147
    five:
    - 15790
    - 14
    - 0
    - 0
    - 632d106b1aad
    use: C06 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C07:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C07
    line:
    - 1832
    - 1845
    byte:
    - 179154
    - 194945
    five:
    - 15791
    - 14
    - 0
    - 0
    - 56406ce8f89f
    use: C07 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C08:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C08
    line:
    - 1847
    - 1860
    byte:
    - 194952
    - 210747
    five:
    - 15795
    - 14
    - 0
    - 0
    - 2a3a6d7694f0
    use: C08 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C09:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C09
    line:
    - 1862
    - 1875
    byte:
    - 210754
    - 226516
    five:
    - 15762
    - 14
    - 0
    - 0
    - 61b9ae7488c7
    use: C09 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C10:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C10
    line:
    - 1877
    - 1890
    byte:
    - 226523
    - 242248
    five:
    - 15725
    - 14
    - 0
    - 0
    - 9c3803f9208a
    use: C10 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C11:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C11
    line:
    - 1892
    - 1905
    byte:
    - 242255
    - 258053
    five:
    - 15798
    - 14
    - 0
    - 0
    - ab9510e240c7
    use: C11 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C12:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C12
    line:
    - 1907
    - 1920
    byte:
    - 258060
    - 273799
    five:
    - 15739
    - 14
    - 0
    - 0
    - a1ab4fa448f5
    use: C12 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C13:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C13
    line:
    - 1922
    - 1935
    byte:
    - 273806
    - 289518
    five:
    - 15712
    - 14
    - 0
    - 0
    - 6595c8cede9d
    use: C13 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C14:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C14
    line:
    - 1937
    - 1950
    byte:
    - 289525
    - 305197
    five:
    - 15672
    - 14
    - 0
    - 0
    - 0d1fae0a877c
    use: C14 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C15:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C15
    line:
    - 1952
    - 1965
    byte:
    - 305204
    - 320938
    five:
    - 15734
    - 14
    - 0
    - 0
    - c39f9b7d221c
    use: C15 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C16:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C16
    line:
    - 1967
    - 1980
    byte:
    - 320945
    - 336710
    five:
    - 15765
    - 14
    - 0
    - 0
    - 9fea11640372
    use: C16 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C17:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C17
    line:
    - 1982
    - 1995
    byte:
    - 336717
    - 352299
    five:
    - 15582
    - 14
    - 0
    - 0
    - e2aa384a8498
    use: C17 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C18:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C18
    line:
    - 1997
    - 2010
    byte:
    - 352306
    - 368049
    five:
    - 15743
    - 14
    - 0
    - 0
    - cf48dd5ab759
    use: C18 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C19:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C19
    line:
    - 2012
    - 2025
    byte:
    - 368056
    - 383712
    five:
    - 15656
    - 14
    - 0
    - 0
    - 37d2f93148f3
    use: C19 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_C20:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: /cells/C20
    line:
    - 2027
    - 2040
    byte:
    - 383719
    - 399496
    five:
    - 15777
    - 14
    - 0
    - 0
    - c8d36b4087c4
    use: C20 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  A_totals:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/facts-and-boundaries.yaml
    blob: c9ae1acb2ba1
    sha256_short12: e17316336ffd
    key: totals
    line:
    - 2041
    - 2041
    byte:
    - 399496
    - 400955
    five:
    - 1459
    - 1
    - 0
    - 0
    - 8d713d173bc4
    use: 从披露的明细重新核计，原件统计字段
  B_C01:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C01_E01…E14
    line:
    - 1232
    - 1258
    byte:
    - 24677
    - 44381
    five:
    - 19704
    - 27
    - 0
    - 0
    - 7c96c9d2c9b5
    use: C01 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C02:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C02_E01…E14
    line:
    - 1289
    - 1315
    byte:
    - 47018
    - 66714
    five:
    - 19696
    - 27
    - 0
    - 0
    - 8576fd89a222
    use: C02 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C03:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C03_E01…E14
    line:
    - 1346
    - 1372
    byte:
    - 69363
    - 89060
    five:
    - 19697
    - 27
    - 0
    - 0
    - 4ce213cb1225
    use: C03 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C04:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C04_E01…E14
    line:
    - 1403
    - 1429
    byte:
    - 91697
    - 111404
    five:
    - 19707
    - 27
    - 0
    - 0
    - c49952c5671e
    use: C04 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C05:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C05_E01…E14
    line:
    - 1460
    - 1486
    byte:
    - 114037
    - 133723
    five:
    - 19686
    - 27
    - 0
    - 0
    - c483198f3187
    use: C05 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C06:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C06_E01…E14
    line:
    - 1517
    - 1543
    byte:
    - 136350
    - 156051
    five:
    - 19701
    - 27
    - 0
    - 0
    - a198e3f690ba
    use: C06 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C07:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C07_E01…E14
    line:
    - 1574
    - 1600
    byte:
    - 158689
    - 178396
    five:
    - 19707
    - 27
    - 0
    - 0
    - 2da58b6c1c1c
    use: C07 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C08:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C08_E01…E14
    line:
    - 1631
    - 1657
    byte:
    - 181033
    - 200743
    five:
    - 19710
    - 27
    - 0
    - 0
    - 8b4ddee900a0
    use: C08 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C09:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C09_E01…E14
    line:
    - 1688
    - 1714
    byte:
    - 203380
    - 223064
    five:
    - 19684
    - 27
    - 0
    - 0
    - 831084f61f48
    use: C09 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C10:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C10_E01…E14
    line:
    - 1745
    - 1771
    byte:
    - 225693
    - 245335
    five:
    - 19642
    - 27
    - 0
    - 0
    - de5c74737db1
    use: C10 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C11:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C11_E01…E14
    line:
    - 1802
    - 1828
    byte:
    - 247968
    - 267675
    five:
    - 19707
    - 27
    - 0
    - 0
    - 822f82d728bd
    use: C11 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C12:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C12_E01…E14
    line:
    - 1859
    - 1885
    byte:
    - 270324
    - 289966
    five:
    - 19642
    - 27
    - 0
    - 0
    - 5c42237f06fc
    use: C12 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C13:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C13_E01…E14
    line:
    - 1916
    - 1942
    byte:
    - 292611
    - 312225
    five:
    - 19614
    - 27
    - 0
    - 0
    - 723c31e8261c
    use: C13 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C14:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C14_E01…E14
    line:
    - 1973
    - 1999
    byte:
    - 314879
    - 334453
    five:
    - 19574
    - 27
    - 0
    - 0
    - d58f7cd37be8
    use: C14 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C15:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C15_E01…E14
    line:
    - 2030
    - 2056
    byte:
    - 337094
    - 356714
    five:
    - 19620
    - 27
    - 0
    - 0
    - e78bafa4c991
    use: C15 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C16:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C16_E01…E14
    line:
    - 2087
    - 2113
    byte:
    - 359356
    - 379034
    five:
    - 19678
    - 27
    - 0
    - 0
    - f1b6a428d9fa
    use: C16 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C17:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C17_E01…E14
    line:
    - 2144
    - 2170
    byte:
    - 381680
    - 401176
    five:
    - 19496
    - 27
    - 0
    - 0
    - 3ef802f68476
    use: C17 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C18:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C18_E01…E14
    line:
    - 2201
    - 2227
    byte:
    - 403821
    - 423481
    five:
    - 19660
    - 27
    - 0
    - 0
    - 651bdb00ec1b
    use: C18 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C19:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C19_E01…E14
    line:
    - 2258
    - 2284
    byte:
    - 426140
    - 445715
    five:
    - 19575
    - 27
    - 0
    - 0
    - ff14f381e373
    use: C19 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_C20:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: C20_E01…E14
    line:
    - 2315
    - 2341
    byte:
    - 448366
    - 468030
    five:
    - 19664
    - 27
    - 0
    - 0
    - 43a8c3afa2c7
    use: C20 的 14 个有序格；该侧有型结果、先访、取得、首因与产值事件
  B_totals:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/kernel-screen-info-fields-paths.dot
    blob: e920f3c98166
    sha256_short12: f96f814a4b0f
    key: totals
    line:
    - 2343
    - 2343
    byte:
    - 468034
    - 469498
    five:
    - 1464
    - 1
    - 0
    - 0
    - 5c4c7f5a473c
    use: 从披露的明细重新核计，原件统计字段
  D_repairs:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/deferred-findings.yaml
    blob: a1230dec4266
    sha256_short12: 5c1bf894b499
    key: /repairs
    line:
    - 5356
    - 38957
    byte:
    - 415918
    - 1197530
    five:
    - 781612
    - 33602
    - 0
    - 0
    - 2e03caf58c6d
    use: R261-01 至 R261-05 历史补证原位
  D_old_technical_gates:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/deferred-findings.yaml
    blob: a1230dec4266
    sha256_short12: 5c1bf894b499
    key: /old_technical_gates
    line:
    - 187299
    - 187410
    byte:
    - 4792019
    - 5322978
    five:
    - 530959
    - 112
    - 0
    - 0
    - 14ae520ee498
    use: 111 项旧门独立原位
  D_current_first_technical_gate:
    ref: refs/heads/claude/dazzling-cori-q0dnyt
    version: 本批冻结待发表
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/deferred-findings.yaml
    blob: a1230dec4266
    sha256_short12: 5c1bf894b499
    key: /current_first_technical_gate
    line:
    - 187411
    - 187411
    byte:
    - 5322978
    - 5328639
    five:
    - 5661
    - 1
    - 0
    - 0
    - 5d136eec536d
    use: 新门首登及真实恢复条件
open_questions:
- 活动构建、填充和实际消费者、描述符真实端序及映射仍待同次原证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
report_totals:
  A:
    all:
    - 280
    - 261
    - 19
    - 261
    selected:
    - 56
    - 52
    - 4
    - 52
    slots:
    - 640
    - 614
    - 595
    - 26
    by_groups:
    - - 84
      - 84
      - 0
      - 84
    - - 70
      - 70
      - 0
      - 70
    - - 70
      - 63
      - 7
      - 63
    - - 56
      - 44
      - 12
      - 44
    base_forms:
      L32: 13
      H64: 4
      EMPTY: 3
    high_visits: 5
    high_acquired: 4
  B:
    all:
    - 280
    - 261
    - 19
    - 261
    selected:
    - 56
    - 52
    - 4
    - 52
    slots:
    - 640
    - 614
    - 595
    - 26
    by_groups:
    - - 84
      - 84
      - 0
      - 84
    - - 70
      - 70
      - 0
      - 70
    - - 70
      - 63
      - 7
      - 63
    - - 56
      - 44
      - 12
      - 44
    base_forms:
      L32: 13
      H64: 4
      EMPTY: 3
    high_visits: 5
    high_acquired: 4
---

# x86 启动参数的 screen_info 显示描述符

## 结论

固定头文件给出结构位置、字段声明及 17 个宏定义。20 案按 C332 的小端普通值模型展开，A、B 每侧 280 格、261 个有型值、19 个空、261 个产值事件。
P 中 screen_info 注为 0x000，紧随的 apm_bios_info 注为 0x040。本模型据注释取 [00,40)。S 和 P 都有 packed 拼写，实际编译的大小待证。
E01 使用完整 orig_video_isVGA 字节。C01 的 orig_video_mode 为 70，t 为 10，类型为 MDA。C16 缺 t，即使 m 为 70 也停在 t。P 中 hdr.vid_mode 是独立 u16。
显示类型标签本身不替其他格选择字段。E02 的光标位置和文本几何是旧字段。E03 单取 f bit0。E04 同时保留 K 原码、bit0 的 skip 与 bit1 的 wide。
E05 只在前序取到 K 的分量及低字后访问所需的高字。低字在 [18,1C)，高字在 [3A,3E)，大小原码独立位于 [1C,20)。E06、E07、E08 分别保留几何、行距及大小，大小的单位仍待证。
E09–E12 的四对成员分别给宽度和位置，E14 逐对消费。零宽仍取位置。尾数组 [3E,40) 的 A5 5A 仅用来区分两种保留字段。

## 源布局、模型边界及普通字段

| 字段 | S 物理行 | 偏移（十六进制） | 宽度（字节） |
|---|---:|---:|---:|
| orig_x | 12 | 00 | 1 |
| orig_y | 13 | 01 | 1 |
| orig_video_page | 15 | 04 | 2 |
| orig_video_mode | 16 | 06 | 1 |
| orig_video_cols | 17 | 07 | 1 |
| flags | 18 | 08 | 1 |
| orig_video_lines | 22 | 0E | 1 |
| orig_video_isVGA | 23 | 0F | 1 |
| orig_video_points | 24 | 10 | 2 |
| lfb_width | 27 | 12 | 2 |
| lfb_height | 28 | 14 | 2 |
| lfb_depth | 29 | 16 | 2 |
| lfb_base | 30 | 18 | 4 |
| lfb_size | 31 | 1C | 4 |
| lfb_linelength | 33 | 24 | 2 |
| red_size | 34 | 26 | 1 |
| red_pos | 35 | 27 | 1 |
| green_size | 36 | 28 | 1 |
| green_pos | 37 | 29 | 1 |
| blue_size | 38 | 2A | 1 |
| blue_pos | 39 | 2B | 1 |
| rsvd_size | 40 | 2C | 1 |
| rsvd_pos | 41 | 2D | 1 |
| capabilities | 46 | 36 | 4 |
| ext_lfb_base | 47 | 3A | 4 |
| _reserved | 48 | 3E | 2 |

## 取值规则和证位

| 格 | 题给有序成员或上游 | A 有值公式 | B 有值公式 | 合同原行 |
|---|---|---|---|---|
| E01 | t ／ [0F,10) | whole u8 type tag, exhaustive VIDEO_TYPE lookup, otherwise OTHER | whole byte 0F, compare all 14 raw codes, otherwise OTHER | 115 |
| E02 | x, y, pg, m, c, n, pt ／ [00,01), [01,02), [04,06), [06,07), [07,08), [0E,0F), [10,12) | ordered legacy position, page, mode, columns, lines, points | ordered legacy position, page, mode, columns, lines, points | 116 |
| E03 | f ／ [08,09) | flags and bool(flags & 1) | b08 and b08 mod 2 | 117 |
| E04 | K ／ [36,3A) | capabilities and bool(K & 1), bool(K & 2) | sum b[36+i]*256^i; b36 mod 2; floor(b36/2) mod 2 | 118 |
| E05 | E04, Lo, Hi ／ E04, [18,1C), [3A,3E) | L32(Lo) if !wide; H64((u64(Hi) << 32) OR Lo) if wide with both words | L32=sum low bytes at 18–1B weighted 256^0–3; H64 adds high bytes at 3A–3D weighted 256^4–7 | 119 |
| E06 | w, h, d ／ [12,14), [14,16), [16,18) | ordered width, height, depth | ordered width, height, depth | 120 |
| E07 | j ／ [24,26) | line length raw | line length raw | 121 |
| E08 | s ／ [1C,20) | size raw | size raw | 122 |
| E09 | red_size, red_pos ／ [26,27), [27,28) | red size and position | red size and position | 123 |
| E10 | green_size, green_pos ／ [28,29), [29,2A) | green size and position | green size and position | 124 |
| E11 | blue_size, blue_pos ／ [2A,2B), [2B,2C) | blue size and position | blue size and position | 125 |
| E12 | rsvd_size, rsvd_pos ／ [2C,2D), [2D,2E) | reserved channel size and position | reserved channel size and position | 126 |
| E13 | E06, E07 ／ E06, E07 | geometry, then line length | geometry, then line length | 127 |
| E14 | E09, E10, E11, E12 ／ E09, E10, E11, E12 | red, green, blue, reserved pairs in order | red, green, blue, reserved pairs in order | 128 |

各格按顺序检测。当格的失败只在本侧已到访的端记录未取得和终点。直接缺值、上游无值及未访原因分别记录。两个布尔原位独立。
本模型把有型值的产生记为一次事件。元组为一次事件，空格无产值。零、false 或 OTHER 都是可产出的有型值。

### A 路逐案明值及原格

| 案例 | 格/值/空/事件 | 候选/实访/取得/未访 | E01 | E02 | E03 | E04 | E05 | E06 | E07 | E08 | E09 | E10 | E11 | E12 | E13 | E14 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 14/14/0/14 | 32/31/31/1 | (10,MDA) L1742 | (0C,07,0001,70,50,19,0010) L1743 | (00,false) L1744 | (00000000,false,false) L1745 | (L32,89ABCDEF) L1746 | (0280,01E0,0020) L1747 | 0A00 L1748 | 01020304 L1749 | (08,10) L1750 | (08,08) L1751 | (08,00) L1752 | (08,18) L1753 | (0280,01E0,0020,0A00) L1754 | ((08,10),(08,08),(08,00),(08,18)) L1755 |
| C02 | 14/14/0/14 | 32/31/31/1 | (11,CGA) L1757 | (0C,07,0001,03,50,19,0010) L1758 | (01,true) L1759 | (00000000,false,false) L1760 | (L32,89ABCDEF) L1761 | (0280,01E0,0020) L1762 | 0A00 L1763 | 01020304 L1764 | (08,10) L1765 | (08,08) L1766 | (08,00) L1767 | (08,18) L1768 | (0280,01E0,0020,0A00) L1769 | ((08,10),(08,08),(08,00),(08,18)) L1770 |
| C03 | 14/14/0/14 | 32/31/31/1 | (20,EGAM) L1772 | (0C,07,0001,03,50,19,0010) L1773 | (00,false) L1774 | (00000001,true,false) L1775 | (L32,89ABCDEF) L1776 | (0280,01E0,0020) L1777 | 0A00 L1778 | 01020304 L1779 | (08,10) L1780 | (08,08) L1781 | (08,00) L1782 | (08,18) L1783 | (0280,01E0,0020,0A00) L1784 | ((08,10),(08,08),(08,00),(08,18)) L1785 |
| C04 | 14/14/0/14 | 32/32/32/0 | (21,EGAC) L1787 | (0C,07,0001,03,50,19,0010) L1788 | (00,false) L1789 | (00000002,false,true) L1790 | (H64,0123456789ABCDEF) L1791 | (0280,01E0,0020) L1792 | 0A00 L1793 | 01020304 L1794 | (08,10) L1795 | (08,08) L1796 | (08,00) L1797 | (08,18) L1798 | (0280,01E0,0020,0A00) L1799 | ((08,10),(08,08),(08,00),(08,18)) L1800 |
| C05 | 14/14/0/14 | 32/32/32/0 | (22,VGAC) L1802 | (0C,07,0001,03,50,19,0010) L1803 | (00,false) L1804 | (00000003,true,true) L1805 | (H64,0000000089ABCDEF) L1806 | (0280,01E0,0020) L1807 | 0A00 L1808 | 01020304 L1809 | (08,10) L1810 | (08,08) L1811 | (08,00) L1812 | (08,18) L1813 | (0280,01E0,0020,0A00) L1814 | ((08,10),(08,08),(08,00),(08,18)) L1815 |
| C06 | 14/14/0/14 | 32/32/32/0 | (23,VLFB) L1817 | (0C,07,0001,03,50,19,0010) L1818 | (00,false) L1819 | (00000002,false,true) L1820 | (H64,8000000100000000) L1821 | (0280,01E0,0020) L1822 | 0A00 L1823 | 01020304 L1824 | (08,10) L1825 | (08,08) L1826 | (08,00) L1827 | (08,18) L1828 | (0280,01E0,0020,0A00) L1829 | ((08,10),(08,08),(08,00),(08,18)) L1830 |
| C07 | 14/14/0/14 | 32/31/31/1 | (30,PICA_S3) L1832 | (0C,07,0001,03,50,19,0010) L1833 | (00,false) L1834 | (00000000,false,false) L1835 | (L32,89ABCDEF) L1836 | (0280,01E0,0020) L1837 | 0A40 L1838 | 01020304 L1839 | (08,10) L1840 | (08,08) L1841 | (08,00) L1842 | (08,18) L1843 | (0280,01E0,0020,0A40) L1844 | ((08,10),(08,08),(08,00),(08,18)) L1845 |
| C08 | 14/14/0/14 | 32/31/31/1 | (31,MIPS_G364) L1847 | (0C,07,0001,03,50,19,0010) L1848 | (00,false) L1849 | (00000000,false,false) L1850 | (L32,89ABCDEF) L1851 | (0140,00F0,0010) L1852 | 0A40 L1853 | 01020304 L1854 | (05,0B) L1855 | (06,05) L1856 | (05,00) L1857 | (00,1F) L1858 | (0140,00F0,0010,0A40) L1859 | ((05,0B),(06,05),(05,00),(00,1F)) L1860 |
| C09 | 14/14/0/14 | 32/31/31/1 | (33,SGI) L1862 | (0C,07,0001,03,50,19,0010) L1863 | (00,false) L1864 | (00000000,false,false) L1865 | (L32,89ABCDEF) L1866 | (0280,01E0,0020) L1867 | 0A00 L1868 | 00000000 L1869 | (08,00) L1870 | (08,08) L1871 | (08,10) L1872 | (08,18) L1873 | (0280,01E0,0020,0A00) L1874 | ((08,00),(08,08),(08,10),(08,18)) L1875 |
| C10 | 14/14/0/14 | 32/31/31/1 | (40,TGAC) L1877 | (0C,07,0001,03,50,19,0010) L1878 | (00,false) L1879 | (00000000,false,false) L1880 | (L32,89ABCDEF) L1881 | (0000,0000,0000) L1882 | 0000 L1883 | 01020304 L1884 | (00,00) L1885 | (00,00) L1886 | (00,00) L1887 | (00,00) L1888 | (0000,0000,0000,0000) L1889 | ((00,00),(00,00),(00,00),(00,00)) L1890 |
| C11 | 14/14/0/14 | 32/31/31/1 | (50,SUN) L1892 | (0C,07,0001,03,50,19,0010) L1893 | (80,false) L1894 | (80000000,false,false) L1895 | (L32,00000000) L1896 | (0280,01E0,0020) L1897 | 0A00 L1898 | 01020304 L1899 | (08,10) L1900 | (08,08) L1901 | (08,00) L1902 | (08,18) L1903 | (0280,01E0,0020,0A00) L1904 | ((08,10),(08,08),(08,00),(08,18)) L1905 |
| C12 | 14/13/1/13 | 32/32/31/0 | (51,SUNPCI) L1907 | (0C,07,0001,03,50,19,0010) L1908 | (00,false) L1909 | (00000002,false,true) L1910 | ∅ L1911 | (0280,01E0,0020) L1912 | 0A00 L1913 | 01020304 L1914 | (08,10) L1915 | (08,08) L1916 | (08,00) L1917 | (08,18) L1918 | (0280,01E0,0020,0A00) L1919 | ((08,10),(08,08),(08,00),(08,18)) L1920 |
| C13 | 14/13/1/13 | 32/31/30/1 | (60,PMAC) L1922 | (0C,07,0001,03,50,19,0010) L1923 | (00,false) L1924 | (00000003,true,true) L1925 | ∅ L1926 | (0280,01E0,0020) L1927 | 0A00 L1928 | 01020304 L1929 | (08,10) L1930 | (08,08) L1931 | (08,00) L1932 | (08,18) L1933 | (0280,01E0,0020,0A00) L1934 | ((08,10),(08,08),(08,00),(08,18)) L1935 |
| C14 | 14/12/2/12 | 32/30/28/2 | (70,EFI) L1937 | (0C,07,0001,03,50,19,0010) L1938 | (01,true) L1939 | ∅ L1940 | ∅ L1941 | (0280,01E0,0020) L1942 | 0A00 L1943 | 01020304 L1944 | (08,10) L1945 | (08,08) L1946 | (08,00) L1947 | (08,18) L1948 | (0280,01E0,0020,0A00) L1949 | ((08,10),(08,08),(08,00),(08,18)) L1950 |
| C15 | 14/12/2/12 | 32/31/29/1 | (7F,OTHER) L1952 | (0C,07,0001,03,50,19,0010) L1953 | (00,false) L1954 | (00000000,false,false) L1955 | (L32,89ABCDEF) L1956 | (0280,01E0,0020) L1957 | 0A00 L1958 | 01020304 L1959 | (08,10) L1960 | (08,08) L1961 | (08,00) L1962 | ∅ L1963 | (0280,01E0,0020,0A00) L1964 | ∅ L1965 |
| C16 | 14/13/1/13 | 32/31/30/1 | ∅ L1967 | (0C,07,0001,70,50,19,0010) L1968 | (00,false) L1969 | (00000000,false,false) L1970 | (L32,89ABCDEF) L1971 | (0280,01E0,0020) L1972 | 0A00 L1973 | 01020304 L1974 | (08,10) L1975 | (08,08) L1976 | (08,00) L1977 | (08,18) L1978 | (0280,01E0,0020,0A00) L1979 | ((08,10),(08,08),(08,00),(08,18)) L1980 |
| C17 | 14/10/4/10 | 32/26/22/6 | (23,VLFB) L1982 | (0C,07,0001,03,50,19,0010) L1983 | (00,false) L1984 | (00000000,false,false) L1985 | (L32,89ABCDEF) L1986 | ∅ L1987 | 0A00 L1988 | 01020304 L1989 | ∅ L1990 | (08,08) L1991 | (08,00) L1992 | (08,18) L1993 | ∅ L1994 | ∅ L1995 |
| C18 | 14/12/2/12 | 32/31/29/1 | (70,EFI) L1997 | (0C,07,0001,03,50,19,0010) L1998 | (00,false) L1999 | (00000000,false,false) L2000 | (L32,89ABCDEF) L2001 | (0280,01E0,0020) L2002 | ∅ L2003 | 01020304 L2004 | (08,10) L2005 | (08,08) L2006 | (08,00) L2007 | (08,18) L2008 | ∅ L2009 | ((08,10),(08,08),(08,00),(08,18)) L2010 |
| C19 | 14/11/3/11 | 32/29/26/3 | (00,OTHER) L2012 | ∅ L2013 | ∅ L2014 | (00000000,false,false) L2015 | (L32,89ABCDEF) L2016 | (0280,01E0,0020) L2017 | 0A00 L2018 | ∅ L2019 | (08,10) L2020 | (08,08) L2021 | (08,00) L2022 | (08,18) L2023 | (0280,01E0,0020,0A00) L2024 | ((08,10),(08,08),(08,00),(08,18)) L2025 |
| C20 | 14/11/3/11 | 32/29/26/3 | (23,VLFB) L2027 | (0C,07,0001,03,50,19,0010) L2028 | (00,false) L2029 | (80000002,false,true) L2030 | (H64,FFFFFFFFFFFFFFFF) L2031 | (0280,01E0,0020) L2032 | 0A00 L2033 | 01020304 L2034 | (08,10) L2035 | ∅ L2036 | ∅ L2037 | (08,18) L2038 | (0280,01E0,0020,0A00) L2039 | ∅ L2040 |

### B 路逐案明值及原格

| 案例 | 格/值/空/事件 | 候选/实访/取得/未访 | E01 | E02 | E03 | E04 | E05 | E06 | E07 | E08 | E09 | E10 | E11 | E12 | E13 | E14 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 14/14/0/14 | 32/31/31/1 | (10,MDA) L1232 | (0C,07,0001,70,50,19,0010) L1234 | (00,false) L1236 | (00000000,false,false) L1238 | (L32,89ABCDEF) L1240 | (0280,01E0,0020) L1242 | 0A00 L1244 | 01020304 L1246 | (08,10) L1248 | (08,08) L1250 | (08,00) L1252 | (08,18) L1254 | (0280,01E0,0020,0A00) L1256 | ((08,10),(08,08),(08,00),(08,18)) L1258 |
| C02 | 14/14/0/14 | 32/31/31/1 | (11,CGA) L1289 | (0C,07,0001,03,50,19,0010) L1291 | (01,true) L1293 | (00000000,false,false) L1295 | (L32,89ABCDEF) L1297 | (0280,01E0,0020) L1299 | 0A00 L1301 | 01020304 L1303 | (08,10) L1305 | (08,08) L1307 | (08,00) L1309 | (08,18) L1311 | (0280,01E0,0020,0A00) L1313 | ((08,10),(08,08),(08,00),(08,18)) L1315 |
| C03 | 14/14/0/14 | 32/31/31/1 | (20,EGAM) L1346 | (0C,07,0001,03,50,19,0010) L1348 | (00,false) L1350 | (00000001,true,false) L1352 | (L32,89ABCDEF) L1354 | (0280,01E0,0020) L1356 | 0A00 L1358 | 01020304 L1360 | (08,10) L1362 | (08,08) L1364 | (08,00) L1366 | (08,18) L1368 | (0280,01E0,0020,0A00) L1370 | ((08,10),(08,08),(08,00),(08,18)) L1372 |
| C04 | 14/14/0/14 | 32/32/32/0 | (21,EGAC) L1403 | (0C,07,0001,03,50,19,0010) L1405 | (00,false) L1407 | (00000002,false,true) L1409 | (H64,0123456789ABCDEF) L1411 | (0280,01E0,0020) L1413 | 0A00 L1415 | 01020304 L1417 | (08,10) L1419 | (08,08) L1421 | (08,00) L1423 | (08,18) L1425 | (0280,01E0,0020,0A00) L1427 | ((08,10),(08,08),(08,00),(08,18)) L1429 |
| C05 | 14/14/0/14 | 32/32/32/0 | (22,VGAC) L1460 | (0C,07,0001,03,50,19,0010) L1462 | (00,false) L1464 | (00000003,true,true) L1466 | (H64,0000000089ABCDEF) L1468 | (0280,01E0,0020) L1470 | 0A00 L1472 | 01020304 L1474 | (08,10) L1476 | (08,08) L1478 | (08,00) L1480 | (08,18) L1482 | (0280,01E0,0020,0A00) L1484 | ((08,10),(08,08),(08,00),(08,18)) L1486 |
| C06 | 14/14/0/14 | 32/32/32/0 | (23,VLFB) L1517 | (0C,07,0001,03,50,19,0010) L1519 | (00,false) L1521 | (00000002,false,true) L1523 | (H64,8000000100000000) L1525 | (0280,01E0,0020) L1527 | 0A00 L1529 | 01020304 L1531 | (08,10) L1533 | (08,08) L1535 | (08,00) L1537 | (08,18) L1539 | (0280,01E0,0020,0A00) L1541 | ((08,10),(08,08),(08,00),(08,18)) L1543 |
| C07 | 14/14/0/14 | 32/31/31/1 | (30,PICA_S3) L1574 | (0C,07,0001,03,50,19,0010) L1576 | (00,false) L1578 | (00000000,false,false) L1580 | (L32,89ABCDEF) L1582 | (0280,01E0,0020) L1584 | 0A40 L1586 | 01020304 L1588 | (08,10) L1590 | (08,08) L1592 | (08,00) L1594 | (08,18) L1596 | (0280,01E0,0020,0A40) L1598 | ((08,10),(08,08),(08,00),(08,18)) L1600 |
| C08 | 14/14/0/14 | 32/31/31/1 | (31,MIPS_G364) L1631 | (0C,07,0001,03,50,19,0010) L1633 | (00,false) L1635 | (00000000,false,false) L1637 | (L32,89ABCDEF) L1639 | (0140,00F0,0010) L1641 | 0A40 L1643 | 01020304 L1645 | (05,0B) L1647 | (06,05) L1649 | (05,00) L1651 | (00,1F) L1653 | (0140,00F0,0010,0A40) L1655 | ((05,0B),(06,05),(05,00),(00,1F)) L1657 |
| C09 | 14/14/0/14 | 32/31/31/1 | (33,SGI) L1688 | (0C,07,0001,03,50,19,0010) L1690 | (00,false) L1692 | (00000000,false,false) L1694 | (L32,89ABCDEF) L1696 | (0280,01E0,0020) L1698 | 0A00 L1700 | 00000000 L1702 | (08,00) L1704 | (08,08) L1706 | (08,10) L1708 | (08,18) L1710 | (0280,01E0,0020,0A00) L1712 | ((08,00),(08,08),(08,10),(08,18)) L1714 |
| C10 | 14/14/0/14 | 32/31/31/1 | (40,TGAC) L1745 | (0C,07,0001,03,50,19,0010) L1747 | (00,false) L1749 | (00000000,false,false) L1751 | (L32,89ABCDEF) L1753 | (0000,0000,0000) L1755 | 0000 L1757 | 01020304 L1759 | (00,00) L1761 | (00,00) L1763 | (00,00) L1765 | (00,00) L1767 | (0000,0000,0000,0000) L1769 | ((00,00),(00,00),(00,00),(00,00)) L1771 |
| C11 | 14/14/0/14 | 32/31/31/1 | (50,SUN) L1802 | (0C,07,0001,03,50,19,0010) L1804 | (80,false) L1806 | (80000000,false,false) L1808 | (L32,00000000) L1810 | (0280,01E0,0020) L1812 | 0A00 L1814 | 01020304 L1816 | (08,10) L1818 | (08,08) L1820 | (08,00) L1822 | (08,18) L1824 | (0280,01E0,0020,0A00) L1826 | ((08,10),(08,08),(08,00),(08,18)) L1828 |
| C12 | 14/13/1/13 | 32/32/31/0 | (51,SUNPCI) L1859 | (0C,07,0001,03,50,19,0010) L1861 | (00,false) L1863 | (00000002,false,true) L1865 | ∅ L1867 | (0280,01E0,0020) L1869 | 0A00 L1871 | 01020304 L1873 | (08,10) L1875 | (08,08) L1877 | (08,00) L1879 | (08,18) L1881 | (0280,01E0,0020,0A00) L1883 | ((08,10),(08,08),(08,00),(08,18)) L1885 |
| C13 | 14/13/1/13 | 32/31/30/1 | (60,PMAC) L1916 | (0C,07,0001,03,50,19,0010) L1918 | (00,false) L1920 | (00000003,true,true) L1922 | ∅ L1924 | (0280,01E0,0020) L1926 | 0A00 L1928 | 01020304 L1930 | (08,10) L1932 | (08,08) L1934 | (08,00) L1936 | (08,18) L1938 | (0280,01E0,0020,0A00) L1940 | ((08,10),(08,08),(08,00),(08,18)) L1942 |
| C14 | 14/12/2/12 | 32/30/28/2 | (70,EFI) L1973 | (0C,07,0001,03,50,19,0010) L1975 | (01,true) L1977 | ∅ L1979 | ∅ L1981 | (0280,01E0,0020) L1983 | 0A00 L1985 | 01020304 L1987 | (08,10) L1989 | (08,08) L1991 | (08,00) L1993 | (08,18) L1995 | (0280,01E0,0020,0A00) L1997 | ((08,10),(08,08),(08,00),(08,18)) L1999 |
| C15 | 14/12/2/12 | 32/31/29/1 | (7F,OTHER) L2030 | (0C,07,0001,03,50,19,0010) L2032 | (00,false) L2034 | (00000000,false,false) L2036 | (L32,89ABCDEF) L2038 | (0280,01E0,0020) L2040 | 0A00 L2042 | 01020304 L2044 | (08,10) L2046 | (08,08) L2048 | (08,00) L2050 | ∅ L2052 | (0280,01E0,0020,0A00) L2054 | ∅ L2056 |
| C16 | 14/13/1/13 | 32/31/30/1 | ∅ L2087 | (0C,07,0001,70,50,19,0010) L2089 | (00,false) L2091 | (00000000,false,false) L2093 | (L32,89ABCDEF) L2095 | (0280,01E0,0020) L2097 | 0A00 L2099 | 01020304 L2101 | (08,10) L2103 | (08,08) L2105 | (08,00) L2107 | (08,18) L2109 | (0280,01E0,0020,0A00) L2111 | ((08,10),(08,08),(08,00),(08,18)) L2113 |
| C17 | 14/10/4/10 | 32/26/22/6 | (23,VLFB) L2144 | (0C,07,0001,03,50,19,0010) L2146 | (00,false) L2148 | (00000000,false,false) L2150 | (L32,89ABCDEF) L2152 | ∅ L2154 | 0A00 L2156 | 01020304 L2158 | ∅ L2160 | (08,08) L2162 | (08,00) L2164 | (08,18) L2166 | ∅ L2168 | ∅ L2170 |
| C18 | 14/12/2/12 | 32/31/29/1 | (70,EFI) L2201 | (0C,07,0001,03,50,19,0010) L2203 | (00,false) L2205 | (00000000,false,false) L2207 | (L32,89ABCDEF) L2209 | (0280,01E0,0020) L2211 | ∅ L2213 | 01020304 L2215 | (08,10) L2217 | (08,08) L2219 | (08,00) L2221 | (08,18) L2223 | ∅ L2225 | ((08,10),(08,08),(08,00),(08,18)) L2227 |
| C19 | 14/11/3/11 | 32/29/26/3 | (00,OTHER) L2258 | ∅ L2260 | ∅ L2262 | (00000000,false,false) L2264 | (L32,89ABCDEF) L2266 | (0280,01E0,0020) L2268 | 0A00 L2270 | ∅ L2272 | (08,10) L2274 | (08,08) L2276 | (08,00) L2278 | (08,18) L2280 | (0280,01E0,0020,0A00) L2282 | ((08,10),(08,08),(08,00),(08,18)) L2284 |
| C20 | 14/11/3/11 | 32/29/26/3 | (23,VLFB) L2315 | (0C,07,0001,03,50,19,0010) L2317 | (00,false) L2319 | (80000002,false,true) L2321 | (H64,FFFFFFFFFFFFFFFF) L2323 | (0280,01E0,0020) L2325 | 0A00 L2327 | 01020304 L2329 | (08,10) L2331 | ∅ L2333 | ∅ L2335 | (08,18) L2337 | (0280,01E0,0020,0A00) L2339 | ∅ L2341 |

### 每个空格的有序停止和两侧消费键

| 案与边 | A 实访及其停止 | B 实访及其停止 | A/B 首终极空根 |
|---|---|---|---|
| C12.E05 | /cells/C12/E04 ACQUIRED → /members/C12/Lo ACQUIRED → /members/C12/Hi VISITED_ABSENT | C12_E04 ACQUIRED → C12_B18_4 ACQUIRED → C12_B3A_4 VISITED_ABSENT | /members/C12/Hi / C12_B3A_4 |
| C13.E05 | /cells/C13/E04 ACQUIRED → /members/C13/Lo VISITED_ABSENT，未到 /members/C13/Hi | C13_E04 ACQUIRED → C13_B18_4 VISITED_ABSENT，未到 C13_B3A_4 | /members/C13/Lo / C13_B18_4 |
| C14.E04 | /members/C14/K VISITED_ABSENT | C14_B36_4 VISITED_ABSENT | /members/C14/K / C14_B36_4 |
| C14.E05 | /cells/C14/E04 VISITED_UPSTREAM_EMPTY，未到 /members/C14/Lo, /members/C14/Hi | C14_E04 VISITED_UPSTREAM_EMPTY，未到 C14_B18_4, C14_B3A_4 | /members/C14/K / C14_B36_4 |
| C15.E12 | /members/C15/rsvd_size ACQUIRED → /members/C15/rsvd_pos VISITED_ABSENT | C15_B2C_1 ACQUIRED → C15_B2D_1 VISITED_ABSENT | /members/C15/rsvd_pos / C15_B2D_1 |
| C15.E14 | /cells/C15/E09 ACQUIRED → /cells/C15/E10 ACQUIRED → /cells/C15/E11 ACQUIRED → /cells/C15/E12 VISITED_UPSTREAM_EMPTY | C15_E09 ACQUIRED → C15_E10 ACQUIRED → C15_E11 ACQUIRED → C15_E12 VISITED_UPSTREAM_EMPTY | /members/C15/rsvd_pos / C15_B2D_1 |
| C16.E01 | /members/C16/t VISITED_ABSENT | C16_B0F_1 VISITED_ABSENT | /members/C16/t / C16_B0F_1 |
| C17.E06 | /members/C17/w ACQUIRED → /members/C17/h VISITED_ABSENT，未到 /members/C17/d | C17_B12_2 ACQUIRED → C17_B14_2 VISITED_ABSENT，未到 C17_B16_2 | /members/C17/h / C17_B14_2 |
| C17.E09 | /members/C17/red_size ACQUIRED → /members/C17/red_pos VISITED_ABSENT | C17_B26_1 ACQUIRED → C17_B27_1 VISITED_ABSENT | /members/C17/red_pos / C17_B27_1 |
| C17.E13 | /cells/C17/E06 VISITED_UPSTREAM_EMPTY，未到 /cells/C17/E07 | C17_E06 VISITED_UPSTREAM_EMPTY，未到 C17_E07 | /members/C17/h / C17_B14_2 |
| C17.E14 | /cells/C17/E09 VISITED_UPSTREAM_EMPTY，未到 /cells/C17/E10, /cells/C17/E11, /cells/C17/E12 | C17_E09 VISITED_UPSTREAM_EMPTY，未到 C17_E10, C17_E11, C17_E12 | /members/C17/red_pos / C17_B27_1 |
| C18.E07 | /members/C18/j VISITED_ABSENT | C18_B24_2 VISITED_ABSENT | /members/C18/j / C18_B24_2 |
| C18.E13 | /cells/C18/E06 ACQUIRED → /cells/C18/E07 VISITED_UPSTREAM_EMPTY | C18_E06 ACQUIRED → C18_E07 VISITED_UPSTREAM_EMPTY | /members/C18/j / C18_B24_2 |
| C19.E02 | /members/C19/x ACQUIRED → /members/C19/y ACQUIRED → /members/C19/pg ACQUIRED → /members/C19/m ACQUIRED → /members/C19/c VISITED_ABSENT，未到 /members/C19/n, /members/C19/pt | C19_B00_1 ACQUIRED → C19_B01_1 ACQUIRED → C19_B04_2 ACQUIRED → C19_B06_1 ACQUIRED → C19_B07_1 VISITED_ABSENT，未到 C19_B0E_1, C19_B10_2 | /members/C19/c / C19_B07_1 |
| C19.E03 | /members/C19/f VISITED_ABSENT | C19_B08_1 VISITED_ABSENT | /members/C19/f / C19_B08_1 |
| C19.E08 | /members/C19/s VISITED_ABSENT | C19_B1C_4 VISITED_ABSENT | /members/C19/s / C19_B1C_4 |
| C20.E10 | /members/C20/green_size ACQUIRED → /members/C20/green_pos VISITED_ABSENT | C20_B28_1 ACQUIRED → C20_B29_1 VISITED_ABSENT | /members/C20/green_pos / C20_B29_1 |
| C20.E11 | /members/C20/blue_size VISITED_ABSENT，未到 /members/C20/blue_pos | C20_B2A_1 VISITED_ABSENT，未到 C20_B2B_1 | /members/C20/blue_size / C20_B2A_1 |
| C20.E14 | /cells/C20/E09 ACQUIRED → /cells/C20/E10 VISITED_UPSTREAM_EMPTY，未到 /cells/C20/E11, /cells/C20/E12 | C20_E09 ACQUIRED → C20_E10 VISITED_UPSTREAM_EMPTY，未到 C20_E11, C20_E12 | /members/C20/green_pos / C20_B29_1 |

## 汇总与指定四案

| 路径和范围 | 格/值/空/事件 | 候选/实访/取得/未访 |
|---|---|---|
| A 20案 | 280/261/19/261 | 640/614/595/26 |
| A 四案 | 56/52/4/52 | 128/123/119/5 |
| A C01–06 | 84/84/0/84 | 见逐案 |
| A C07–11 | 70/70/0/70 | 见逐案 |
| A C12–16 | 70/63/7/63 | 见逐案 |
| A C17–20 | 56/44/12/44 | 见逐案 |
| B 20案 | 280/261/19/261 | 640/614/595/26 |
| B 四案 | 56/52/4/52 | 128/123/119/5 |
| B C01–06 | 84/84/0/84 | 见逐案 |
| B C07–11 | 70/70/0/70 | 见逐案 |
| B C12–16 | 70/63/7/63 | 见逐案 |
| B C17–20 | 56/44/12/44 | 见逐案 |
| 双侧全图 | 560/522/38/522 | 1280/1228/1190/52 |
| 双侧指定 | 112/104/8/104 | 256/246/238/10 |

| 路/格 | 格/值/空/事件 | 候选/实访/取得/未访 |
|---|---|---|
| A/E01 | 20/19/1/19 | 20/20/19/0 |
| A/E02 | 20/19/1/19 | 140/138/137/2 |
| A/E03 | 20/19/1/19 | 20/20/19/0 |
| A/E04 | 20/19/1/19 | 20/20/19/0 |
| A/E05 | 20/17/3/17 | 60/44/41/16 |
| A/E06 | 20/19/1/19 | 60/59/58/1 |
| A/E07 | 20/19/1/19 | 20/20/19/0 |
| A/E08 | 20/19/1/19 | 20/20/19/0 |
| A/E09 | 20/19/1/19 | 40/40/39/0 |
| A/E10 | 20/19/1/19 | 40/40/39/0 |
| A/E11 | 20/19/1/19 | 40/39/38/1 |
| A/E12 | 20/19/1/19 | 40/40/39/0 |
| A/E13 | 20/18/2/18 | 40/39/37/1 |
| A/E14 | 20/17/3/17 | 80/75/72/5 |
| B/E01 | 20/19/1/19 | 20/20/19/0 |
| B/E02 | 20/19/1/19 | 140/138/137/2 |
| B/E03 | 20/19/1/19 | 20/20/19/0 |
| B/E04 | 20/19/1/19 | 20/20/19/0 |
| B/E05 | 20/17/3/17 | 60/44/41/16 |
| B/E06 | 20/19/1/19 | 60/59/58/1 |
| B/E07 | 20/19/1/19 | 20/20/19/0 |
| B/E08 | 20/19/1/19 | 20/20/19/0 |
| B/E09 | 20/19/1/19 | 40/40/39/0 |
| B/E10 | 20/19/1/19 | 40/40/39/0 |
| B/E11 | 20/19/1/19 | 40/39/38/1 |
| B/E12 | 20/19/1/19 | 40/40/39/0 |
| B/E13 | 20/18/2/18 | 40/39/37/1 |
| B/E14 | 20/17/3/17 | 80/75/72/5 |

C03 与 C12 同缺高字。C03 的 bit1 为假，第三槽不选。C12 到访第三槽才失败。C13 的低字缺失，所以第三槽为短路未访。
C05 的高字值零实际取得。C01 的 L32 和 C05 的 H64 具有相同整数值及不同标签类型。C06 取得高字 80000001 和低字零。
C07 与 C01 几何相同，行距各为 0A40 和 0A00。C08 和 C07 的行距相同，几何不同。C08 保留通道为 (00,1F)。C10 各几何原值和通道有型零。
C17 的 E07 单独有值，但 E13 先遇空的 E06。C18 的 E13 先取 E06，后遇空的 E07。C20 先得到无符号 64 位全 FF，E14 则在 E10 停，E11 和 E12 留未访。
每侧 13 个直接缺值、6 个上游无值。26 个未访由 13 个守卫未选及 13 个停止后未访构成。E05 高字五次到访、四次取得。

## 261 的定点补证及本题限界

261 R261-01 的三组定义附于本件来源表。ioport.h 的 L127 为 IORESOURCE_PCI_EA_BEI 的 bit5。pci.h L2802–2803 的 PCI_OP_READ 一字节条目给 byte、u8 与宽度 1。pci_regs.h L225–229 为能力 ID，L230 另为最大值别名，L231–233 为 next、flags、size。
261 R261-04 的 Base 与 MaxOffset 两路低字从各自真正取到的 u32 X 求 4×floor(X/4)，也可用 X−X mod 4。旗值单独求 floor(X/2) mod 2。C07 的 FFFFFFFE 得商 3FFFFFFF、低字 FFFFFFFC、旗 true。D 的 44 个原格窗逐案列出缺席、到访顺序、两路值和纠正公式。
D 保留 161 已闭和 8 待审，111 个旧技术条件另列。本批 U262-01 新首登覆盖同一启动描述符；其真实填充者、活动布局、字段端序与同份对象的有序消费者待证。映射、行距及通道的实际采用另依该门证物。
