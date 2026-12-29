---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256
batch: 256
phase: 2
record_type: pcie_ptm_clock_roles_analysis
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- path: agent-workspace/lead/MYOS2-LEAD-002/326-kernel-pcie-ptm-clock-roles-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 22362563ee97
  blob: be79928b2df9
  uses:
  - key: 本批给值与边
    used_at: 正文定点解释18案、12边
    lines:
    - 157
    - 205
    byte_range:
    - 13672
    - 21069
    five:
    - 7397
    - 49
    - 0
    - 0
    - e6c6b765ddf1
  - key: C326.graph
    used_at: 给值、图定义、顺序和边界
    lines:
    - 159
    - 203
    byte_range:
    - 13695
    - 20315
    five:
    - 6620
    - 45
    - 0
    - 0
    - a0d434292db4
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/facts-and-boundaries.yaml
  version: 作者冻结字节
  blob: 8ca2489000c4
  file_sha256_short12: 26cdf044169e
  uses:
  - key: /graph/A/cells
    used_at: 逐箭头与终点事件全格重开
    lines:
    - 525
    - 740
    byte_range:
    - 27356
    - 248511
    five:
    - 221155
    - 216
    - 0
    - 0
    - 0f4900e38702
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles-paths.dot
  version: 作者冻结字节
  blob: 649f48f9a66f
  file_sha256_short12: fa8f039989a6
  uses:
  - key: /graph/B/cells
    used_at: 逐箭头与终点事件全格重开
    lines:
    - 528
    - 743
    byte_range:
    - 33581
    - 304962
    five:
    - 271381
    - 216
    - 0
    - 0
    - '341372548341'
- path: mykernel/include/uapi/asm-generic/pci_regs.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: c94ea649681d
  uses:
  - key: Q01
    used_at: PTM 固定字段定义
    lines:
    - 704
    - 704
    byte_range:
    - 38674
    - 38729
    five:
    - 55
    - 1
    - 0
    - 3
    - efa5b88867b2
  - key: Q02
    used_at: PTM 固定字段定义
    lines:
    - 705
    - 705
    byte_range:
    - 38729
    - 38786
    five:
    - 57
    - 1
    - 0
    - 3
    - 8cda69b75d62
  - key: Q03
    used_at: PTM 固定字段定义
    lines:
    - 737
    - 737
    byte_range:
    - 40667
    - 40733
    five:
    - 66
    - 1
    - 0
    - 3
    - 9b5a806f7c90
  - key: Q04
    used_at: PTM 固定字段定义
    lines:
    - 1060
    - 1060
    byte_range:
    - 57557
    - 57610
    five:
    - 53
    - 1
    - 0
    - 5
    - ecf2e38cdc3c
  - key: Q05
    used_at: PTM 固定字段定义
    lines:
    - 1061
    - 1061
    byte_range:
    - 57610
    - 57673
    five:
    - 63
    - 1
    - 0
    - 3
    - ee086bfa1dca
  - key: Q06
    used_at: PTM 固定字段定义
    lines:
    - 1062
    - 1062
    byte_range:
    - 57673
    - 57736
    five:
    - 63
    - 1
    - 0
    - 3
    - 1e3df8166328
  - key: Q07
    used_at: PTM 固定字段定义
    lines:
    - 1063
    - 1063
    byte_range:
    - 57736
    - 57795
    five:
    - 59
    - 1
    - 0
    - 3
    - 0a512e69e5e3
  - key: Q08
    used_at: PTM 固定字段定义
    lines:
    - 1064
    - 1064
    byte_range:
    - 57795
    - 57866
    five:
    - 71
    - 1
    - 0
    - 2
    - a85c6bcedf9e
  - key: Q09
    used_at: PTM 固定字段定义
    lines:
    - 1065
    - 1065
    byte_range:
    - 57866
    - 57917
    five:
    - 51
    - 1
    - 0
    - 5
    - c10e026175e6
  - key: Q10
    used_at: PTM 固定字段定义
    lines:
    - 1066
    - 1066
    byte_range:
    - 57917
    - 57977
    five:
    - 60
    - 1
    - 0
    - 3
    - fe91993dee91
  - key: Q11
    used_at: PTM 固定字段定义
    lines:
    - 1067
    - 1067
    byte_range:
    - 57977
    - 58036
    five:
    - 59
    - 1
    - 0
    - 3
    - 418a6790810f
  - key: O01
    used_at: 扩展能力头分区注释
    lines:
    - 703
    - 703
    byte_range:
    - 38621
    - 38674
    five:
    - 53
    - 1
    - 0
    - 1
    - e9d71adf531a
  - key: O02
    used_at: PTM 分区注释
    lines:
    - 1059
    - 1059
    byte_range:
    - 57523
    - 57557
    five:
    - 34
    - 1
    - 0
    - 1
    - 313a59147f6e
- path: mykernel/include/uapi/asm-generic/int-ll64.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 14802a5ae5f4
  uses:
  - key: O06
    used_at: 无符号整数类型背景
    lines:
    - 27
    - 27
    byte_range:
    - 594
    - 624
    five:
    - 30
    - 1
    - 0
    - 3
    - f9ff53293ba0
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 6019436417ad
  uses:
  - key: time.CF
    used_at: P3/P4 固定版本辨别
    lines:
    - 41
    - 41
    byte_range:
    - 1339
    - 1381
    five:
    - 42
    - 1
    - 0
    - 1
    - cbbe2a0a6613
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 2e9d5b195559
  uses:
  - key: time.PN
    used_at: P3/P4 固定版本辨别
    lines:
    - 79
    - 79
    byte_range:
    - 2285
    - 2317
    five:
    - 32
    - 1
    - 0
    - 1
    - fbc05cdd7f27
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 6019436417ad
  uses:
  - key: live.CF
    used_at: P3/P4 固定版本辨别
    lines:
    - 41
    - 41
    byte_range:
    - 1339
    - 1381
    five:
    - 42
    - 1
    - 0
    - 1
    - cbbe2a0a6613
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 2e9d5b195559
  uses:
  - key: live.PN
    used_at: P3/P4 固定版本辨别
    lines:
    - 79
    - 79
    byte_range:
    - 2285
    - 2317
    five:
    - 32
    - 1
    - 0
    - 1
    - fbc05cdd7f27
- path: mykernel/scripts/options_flags.cmake
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: 69f129d529fe
  uses:
  - key: historical.CF
    used_at: P3/P4 固定版本辨别
    lines:
    - 40
    - 40
    byte_range:
    - 1317
    - 1346
    five:
    - 29
    - 1
    - 0
    - 1
    - c507a180ec1d
- path: mykernel/debug/panic.c
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: a66882bf491d
  uses:
  - key: historical.PN
    used_at: P3/P4 固定版本辨别
    lines:
    - 79
    - 79
    byte_range:
    - 2285
    - 2321
    five:
    - 36
    - 1
    - 0
    - 1
    - 274d8814828a
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/deferred-findings.yaml
  version: 作者冻结字节
  blob: 23173cb97657
  file_sha256_short12: 9b8de417f5a4
  uses:
  - key: /repairs
    used_at: 四旧成员的作者补证状态
    lines:
    - 24857
    - 26107
    byte_range:
    - 395483
    - 433640
    five:
    - 38157
    - 1251
    - 0
    - 0
    - 9bb40563162b
  - key: /MyOS2:256:U256-01
    used_at: 实际采用的单独限制
    lines:
    - 26527
    - 26670
    byte_range:
    - 445745
    - 449543
    five:
    - 3798
    - 144
    - 0
    - 0
    - deac13f0975f
  - key: /author_frozen_count
    used_at: 冻结未结计数
    lines:
    - 26108
    - 26112
    byte_range:
    - 433640
    - 433742
    five:
    - 102
    - 5
    - 0
    - 0
    - dbd581336c0a
- path: mykernel/include/linux/device/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: ea7f708f9879
  uses:
  - key: O03
    used_at: 设备成员行注释
    lines:
    - 657
    - 662
    byte_range:
    - 21494
    - 21662
    five:
    - 168
    - 6
    - 0
    - 18
    - be806f37e573
  - key: O04
    used_at: 公开 API 和备用体行注释
    lines:
    - 1952
    - 1962
    byte_range:
    - 73933
    - 74354
    five:
    - 421
    - 11
    - 0
    - 11
    - 0d66606c7146
- path: mykernel/drivers/pci/pci.h
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 838b762151d2
  uses:
  - key: O05
    used_at: 内部初始化及保存等声明行注释
    lines:
    - 509
    - 521
    byte_range:
    - 17900
    - 18463
    five:
    - 563
    - 13
    - 0
    - 13
    - c0a7d4e08e0c
status: final
open_questions:
- 四项文档补证和三组集合待本轮具名独审。
- 实际双端 PTM 原字、采用和同次时钟观测待证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-116
author_task_id: 01a2c064-ce1d-7ba2-8854-44b3ab852271
turn_id: 01a2c064-d9e0-7142-9353-8c7cc6fdf431
signed_at: '2026-12-29T14:29:03.316607+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 536
  physical: 537
  utc: '2026-12-29T06:28:59.784Z'
  sha256_short12: 863e234d9dec
P13:
  native: &id001
    ordinal: 537
    physical: 538
    utc: '2026-12-29T06:28:59.784Z'
    sha256_short12: 48f3ea9111f8
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 371411
  - 365437
  - 0
  - 241
  - 195
  - 371652
  total:
  - 17197345
  - 16829112
  - 0
  - 60886
  - 11540
  - 17258231
  peak_native: *id001
  peak_last:
  - 371411
  - 365437
  - 0
  - 241
  - 195
  - 371652
  peak_total:
  - 17197345
  - 16829112
  - 0
  - 60886
  - 11540
  - 17258231
  context_window: 475000
sample_record_short12: f054b82873cc
sample_values_short12: b396d026401a
sample_count:
- 96
- 72
- 24
- 72
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
compilation: NOT_RUN
preprocessing: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
simulation: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
graph_total:
- 432
- 332
- 100
- 332
required_sample:
- 96
- 72
- 24
- 72
case_count: 18
edge_definitions_per_graph: 12
history_document_counts:
  closed_document: 151
  open_document: 4
  technical_deferred: 106
  total: 261
signed_sample_fingerprint: b396d026401a
---
# PCIe 精确时间测量的双端角色与时钟粒度

按固定源码和 326 号合同的 18 组普通给值，P、Q 各解一次自己的扩展头、能力和控制字。两张图共有 432 格，332 格产出结果，100 格为空。规定四案为 96/72/24/72，四数依次是格数、有值格、空格、结果事件。

P 的能力起点为 `0x140`，能力字与控制字分别位于 `0x144`、`0x148`。Q 的起点为 `0x280`，两个相对字位于 `0x284`、`0x288`。偏移属于各自配置空间。Q01–Q03 取扩展头低 16 位和第 16–19 位，并由合同规定用 ID `0x001f`、版本 1 才访问该端后两字。已给的异 ID 或异版本仍返回该端的头。高位随原字保留。

Q04–Q08 分别给能力偏移、请求能力、响应能力、根能力及 `0xff00` 掩码，所得粒度是 0–255 的原码。Q09–Q11 给控制偏移、使能和根选择。C06 说明 Q 根能力为假而根选择为真，两者可同时从给值读出。E11 在 P 能力、Q 能力、P 控制、Q 控制全齐后形成九个布尔位。E12 只访问前两项，以 `LT/EQ/GT` 排原码。C16 缺 P 控制，配对角色为空，粒度仍为 66/65/GT。

O01/O02 给区段定位，O06 给无符号类型背景。O03–O05 是结构成员、公开 API、内部声明或备用体所在的行注释。实证缺口按 `MyOS2:256:U256-01` 登记。若要确认实际采用，需获准的同次、同链、双端功能及原寄存器字和字段消费者。若要判断实际时差、准确度或同步成功，还需同次时钟观察。

## 十八案

`?` 表示输入缺失。给出的零用于正常求值。每端三个字段组分别列 ID/版本/守卫、请求/响应/根能力/粒度原码、使能/根选择。所有码和布尔的结果按十进制列示，布尔以 0、1 显示。E11 位序和 E12 码序按图的边定义。每案写出 E01–E12 对应的 A/B 物理行，末列依次列各空格的本地首因，完整图别和有序传播链在证据件。

| 案 | P.H/C/T 十六进制 | P 头 · 能力 · 控制 | Q.H/C/T 十六进制 | Q 头 · 能力 · 控制 | E11 | E12 | 单图有值/空 | E01–E12 A/B 原行 | 空格与首因 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 0001001f 00000101 00000001 | 31/1/1 · 1/0/0/1 · 1/0 | 0001001f 00000406 00000003 | 31/1/1 · 0/1/1/4 · 1/1 | 1/1/1/1/1/1/1/1/1 | 1/4/LT | 12/0 | 525/528 526/529 527/530 528/531 529/532 530/533 531/534 532/535 533/536 534/537 535/538 536/539 | ∅ |
| C02 | 0001001f 00000000 00000000 | 31/1/1 · 0/0/0/0 · 0/0 | 0001001f 00000000 00000000 | 31/1/1 · 0/0/0/0 · 0/0 | 0/0/0/0/0/0/0/0/0 | 0/0/EQ | 12/0 | 537/540 538/541 539/542 540/543 541/544 542/545 543/546 544/547 545/548 546/549 547/550 548/551 | ∅ |
| C03 | 0001001f 0000ff07 00000003 | 31/1/1 · 1/1/1/255 · 1/1 | 0001001f 0000ff07 00000003 | 31/1/1 · 1/1/1/255 · 1/1 | 1/1/1/1/1/1/1/1/1 | 255/255/EQ | 12/0 | 549/552 550/553 551/554 552/555 553/556 554/557 555/558 556/559 557/560 558/561 559/562 560/563 | ∅ |
| C04 | 0001001f 00001002 00000002 | 31/1/1 · 0/1/0/16 · 0/1 | 0001001f 00000801 00000001 | 31/1/1 · 1/0/0/8 · 1/0 | 0/0/0/0/0/1/0/0/0 | 16/8/GT | 12/0 | 561/564 562/565 563/566 564/567 565/568 566/569 567/570 568/571 569/572 570/573 571/574 572/575 | ∅ |
| C05 | 0001001f ffffffff ffffffff | 31/1/1 · 1/1/1/255 · 1/1 | 0001001f f0030006 80000003 | 31/1/1 · 0/1/1/0 · 1/1 | 1/1/1/1/1/1/1/1/1 | 255/0/GT | 12/0 | 573/576 574/577 575/578 576/579 577/580 578/581 579/582 580/583 581/584 582/585 583/586 584/587 | ∅ |
| C06 | 3001001f abc03401 00000401 | 31/1/1 · 1/0/0/52 · 1/0 | 0001001f 15003402 00000003 | 31/1/1 · 0/1/0/52 · 1/1 | 1/1/0/1/1/1/1/0/1 | 52/52/EQ | 12/0 | 585/588 586/589 587/590 588/591 589/592 590/593 591/594 592/595 593/596 594/597 595/598 596/599 | ∅ |
| C07 | 0001001f 00007f01 00000001 | 31/1/1 · 1/0/0/127 · 1/0 | 0001001f 00008006 00000001 | 31/1/1 · 0/1/1/128 · 1/0 | 1/1/1/0/1/1/1/0/1 | 127/128/LT | 12/0 | 597/600 598/601 599/602 600/603 601/604 602/605 603/606 604/607 605/608 606/609 607/610 608/611 | ∅ |
| C08 | 0001001f 00008005 00000003 | 31/1/1 · 1/0/1/128 · 1/1 | 0001001f 00007f04 00000002 | 31/1/1 · 0/0/1/127 · 0/1 | 1/0/1/1/1/0/0/1/0 | 128/127/GT | 12/0 | 609/612 610/613 611/614 612/615 613/616 614/617 615/618 616/619 617/620 618/621 619/622 620/623 | ∅ |
| C09 | 0001001f 00000001 00000000 | 31/1/1 · 1/0/0/0 · 0/0 | 0001001f 0000ff06 00000003 | 31/1/1 · 0/1/1/255 · 1/1 | 1/1/1/1/0/1/1/1/0 | 0/255/LT | 12/0 | 621/624 622/625 623/626 624/627 625/628 626/629 627/630 628/631 629/632 630/633 631/634 632/635 | ∅ |
| C10 | 0001001f 0000ff01 00000001 | 31/1/1 · 1/0/0/255 · 1/0 | 0001001f 00000006 00000000 | 31/1/1 · 0/1/1/0 · 0/0 | 1/1/1/0/1/0/1/0/0 | 255/0/GT | 12/0 | 633/636 634/637 635/638 636/639 637/640 638/641 639/642 640/643 641/644 642/645 643/646 644/647 | ∅ |
| C11 | 00010018 11223344 00000003 | 24/1/0 · ∅ · ∅ | 0001001f 50000406 00000003 | 31/1/1 · 0/1/1/4 · 1/1 | ∅ | ∅ | 6/6 | 645/648 646/649 647/650 648/651 649/652 650/653 651/654 652/655 653/656 654/657 655/658 656/659 | E03→E03.guard E04→E03.guard E05→E05.guard E06→E05.guard E11→E03.guard E12→E03.guard |
| C12 | 0001001f 00000201 00000001 | 31/1/1 · 1/0/0/2 · 1/0 | 00010018 aabbccdd 00000002 | 24/1/0 · ∅ · ∅ | ∅ | ∅ | 6/6 | 657/660 658/661 659/662 660/663 661/664 662/665 663/666 664/667 665/668 666/669 667/670 668/671 | E07→E07.guard E08→E07.guard E09→E09.guard E10→E09.guard E11→E07.guard E12→E07.guard |
| C13 | 0002001f 00001001 00000001 | 31/2/0 · ∅ · ∅ | 0001001f 00001006 00000003 | 31/1/1 · 0/1/1/16 · 1/1 | ∅ | ∅ | 6/6 | 669/672 670/673 671/674 672/675 673/676 674/677 675/678 676/679 677/680 678/681 679/682 680/683 | E03→E03.guard E04→E03.guard E05→E05.guard E06→E05.guard E11→E03.guard E12→E03.guard |
| C14 | ? 00000801 00000001 | ∅ · ∅ · ∅ | 0001001f 00000806 00000003 | 31/1/1 · 0/1/1/8 · 1/1 | ∅ | ∅ | 5/7 | 681/684 682/685 683/686 684/687 685/688 686/689 687/690 688/691 689/692 690/693 691/694 692/695 | E01→P.H E03→P.H E04→P.H E05→P.H E06→P.H E11→P.H E12→P.H |
| C15 | 0001001f ? 00000001 | 31/1/1 · ∅ · 1/0 | 0001001f 00000806 00000003 | 31/1/1 · 0/1/1/8 · 1/1 | ∅ | ∅ | 8/4 | 693/696 694/697 695/698 696/699 697/700 698/701 699/702 700/703 701/704 702/705 703/706 704/707 | E03→P.C E04→P.C E11→P.C E12→P.C |
| C16 | 0001001f 00004201 ? | 31/1/1 · 1/0/0/66 · ∅ | 0001001f 00004106 00000003 | 31/1/1 · 0/1/1/65 · 1/1 | ∅ | 66/65/GT | 9/3 | 705/708 706/709 707/710 708/711 709/712 710/713 711/714 712/715 713/716 714/717 715/718 716/719 | E05→P.T E06→P.T E11→P.T |
| C17 | 0001001f 00008001 00000001 | 31/1/1 · 1/0/0/128 · 1/0 | 0001001f ? ? | 31/1/1 · ∅ · ∅ | ∅ | ∅ | 6/6 | 717/720 718/721 719/722 720/723 721/724 722/725 723/726 724/727 725/728 726/729 727/730 728/731 | E07→Q.C E08→Q.C E09→Q.T E10→Q.T E11→Q.C E12→Q.C |
| C18 | ? ? ? | ∅ · ∅ · ∅ | ? ? ? | ∅ · ∅ · ∅ | ∅ | ∅ | 0/12 | 729/732 730/733 731/734 732/735 733/736 734/737 735/738 736/739 737/740 738/741 739/742 740/743 | E01→P.H E02→Q.H E03→P.H E04→P.H E05→P.H E06→P.H E07→Q.H E08→Q.H E09→Q.H E10→Q.H E11→P.H E12→P.H |


C12 的 Q 扩展头已有其他 ID，Q.C 与 Q.T 均未访。C14 的 P 扩展头实访缺失，后续由上游传播。C15 的 P.C 实访缺失，P.T 自己的独立守卫仍成立。C17 中 Q.C 和 Q.T 分别在各自取字边缺失，E11、E12 都从 Q 能力分支先遇缺项。C18 中每端头独立实访空，有向后继依赖按合同顺序跳过。

## 历史补证状态

R253-01 的正式引文计量回到 AD254.L143，双图独审方法和作者计量分别回到 L205、L234。R254-01 逐条校对 155 个首诊，四个先前漏记的 `OPEN` 原句及 R247-01 的首退时分秒单列。R255-01 重解两份第 255 批图的全部 216 对，给两侧的 73 个非空首因各自还原图别。R255-02 给五次各 96 格的坐标与签前取数指纹分别保留足窗，并补齐 E254 的首个正式引文标签。四项均待具名独审，R254-02 沿发表的已闭裁定。
