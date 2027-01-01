---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-NVME-IDENTIFY-VIEWS-268
record_type: kernel_nvme_identify_views_contract
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-268
designer_task_id: 01a2d07a-785f-7cc0-b2dd-3479b18edd25
designer_turn_id: 01a2d07a-7c35-7423-b641-cd2ee26fd234
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
evidence_class: 固定 Identify 初始化式、命名字段、独立普通值与已采纳原件
date: '2027-01-01'
date_timezone: Asia/Shanghai
status: final
phase: 2
batch: 268
contract_number: 338
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: 0344a9484b11
previous_release_short12: a6f4d8b179b1
owner_order_turn: 01a2cd1e-1ecf-7280-bfc2-ca857dae1d3e
owner_continuation_turn: 01a2cf01-c299-7161-82eb-86ebf709cc2b
coordinator_task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X19
release_boundary: IN_WINDOW
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md @ a6f4d8b179b1 L1–610 源短签 199d80aca4e3
- agent-workspace/README.md @ a6f4d8b179b1 L1–52 源短签 3eacc59b473a
- agent-workspace/conventions.md @ a6f4d8b179b1 L1–63 源短签 78cf52c177ed
- agent-workspace/tasks/00-gpt-task-protocol-v2.md @ a6f4d8b179b1 L1–117 源短签 3a38f239f4a8
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md @ a6f4d8b179b1 L1–108 源短签 87611ad53e68
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md @ a6f4d8b179b1 L1–41 源短签 9fbdaf9a174b
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md @ a6f4d8b179b1 L1–45 源短签 3c4665950f27
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md @ a6f4d8b179b1 L1–79 源短签 a60f26834a71
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md @ a6f4d8b179b1 L1–68 源短签 4170527390d2
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md @ a6f4d8b179b1 L1–58 源短签 e2f8e1ad062d
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md @ a6f4d8b179b1 L1–65 源短签 256e51a561a5
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md @ a6f4d8b179b1 L1–68 源短签 94610f2cbccc
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md @ a6f4d8b179b1 L1–140 源短签 b48ecd092860
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md @ a6f4d8b179b1 L1–59 源短签 078c013e797e
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md @ a6f4d8b179b1 L1–67 源短签 15df133f06ce
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md @ a6f4d8b179b1 L1–122 源短签 5663f6a293fe
- Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md @ 016ab9422da4 L1–17 源短签 747381e11a89
- Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md @ 590e4eb16508 L1–35 源短签 d93ef66c34dc
- Meta-Agent/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md @ 590e4eb16508 L1–33 源短签 2895ff5b585b
- Meta-Agent/current/behavior-guidance-entry.md @ b234c6c91a2e L1–49 源短签 b6f90a7ded46
- Meta-Agent/agent-guidance/model-registry.md @ b234c6c91a2e L1–94 源短签 d028276fd654
- Mnemosyne/README.md @ 273f02080353 L1–44 源短签 6470d9888f7e
- Mnemosyne/commands/receive-mnemosyne-handoff.md @ 273f02080353 L1–86 源短签 27c9c8ae49f3
- Mnemosyne/current/human-approved-spec.md @ 273f02080353 L186–205 源短签 6565dda20b88
- Mnemosyne/notes/registries/project-research-display-name-registry-v0.1.md @ 273f02080353 L445–595 源短签 44623fc0b5cd
- review-kit/README.md @ 接收配套 L1–19 源短签 2022395d8ee4
- review-kit/archive/agent-guidance/norm-candidates/README.md @ 接收配套 L1–94 源短签 8a04c2610fe0
- review-kit/FULL-RULES.md @ 接收配套 L1–572 源短签 c875594cc212
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/MANIFEST.md @ 0344a9484b11 Blob 2ddf5efafb3f L1–959,911,946
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml @ 0344a9484b11 Blob abf8cf5dd15c L1–451,23–369,417,418–425,427,439,440,441,442,443,446,447
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/evidence.md @ 0344a9484b11 Blob cb9c90c988cd L1–1274,1029–1269,1099–1100
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/facts-and-boundaries.yaml @ 0344a9484b11 Blob 827b9c378856 L1–605
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/kernel-agp-capability-views-paths.dot @ 0344a9484b11 Blob bc719e6c718a L1–737
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/kernel-agp-capability-views.md @ 0344a9484b11 Blob ff77d75f3e2d L1–706,666
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md @ 09e2f34ac907 Blob 35ba6a779da5 L192
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/MANIFEST.md @ 21354341682b Blob e92df4e88d65 L24
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/deferred-findings.yaml @ 21354341682b Blob dcfdbe47ba70 L27–371
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md @ 21354341682b Blob e1af938f6d6f L78–79,190–193,199–202,208–213,219–222,228–233,239–243,249–254,260–264,270–276,282–288,294–298,304–309
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/facts-and-boundaries.yaml @ 21354341682b Blob 2c3fa5292859 L76,228,229
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot @ 21354341682b Blob f1117fa7bb95 L106–107,319,320,511–512,513
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records.md @ 21354341682b Blob 22a6b7bbdb79 L65
- mykernel/debug/panic.c @ 265f8a5a04cd Blob 2e9d5b195559 L79
- mykernel/scripts/options_flags.cmake @ 265f8a5a04cd Blob 6019436417ad L41
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261-review.md @ 2c2bee720590 Blob 4bcf530567a6 L123,513–514,515
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md @ 360b02f915bb Blob 2d3d9385af99 L11,12
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml @ 360b02f915bb Blob 4ec1186c6baf L450
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/deferred-findings.yaml @ 51e8766d4b47 Blob 9e5f574dc974 L2635,2636,2839,2840,2841,2842,2843,2844,2845,2846,2847,2848,2849,2850,2851,2852,2853,2854,2855,2856,2857,3131,3132,3133,3139
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml @ 65de55f7a5ef Blob 9e9a2d64b995 L31
- agent-workspace/conventions.md @ 6a02edaf7832 Blob ca21465d1319 L6
- agent-workspace/lead/MYOS2-LEAD-002/333-kernel-edd-boot-disk-fields-contract.md @ 6a02edaf7832 Blob 295f1e903430 L132,136,137,138,139,141,145,146,147,148,149,150,171
- agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md @ 6a02edaf7832 Blob 55305e8a9a1c L111,112,113,114,115,116,117,118,119,120
- agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md @ 6a02edaf7832 Blob acbf58a9d2ed L208,209,210,211,212,213,233–244,565,580–598
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md @ 6a02edaf7832 Blob 2dd70d822b3b L62,74
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md @ 6a02edaf7832 Blob 71cd82e50906 L946,947,948
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md @ 6a02edaf7832 Blob 8820fae01dda L818–820
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md @ 6a02edaf7832 Blob a4396779acd4 L244–246
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md @ 6a02edaf7832 Blob ea5c3bb6a5bf L642
- agent-workspace/tasks/00-gpt-task-protocol-v2.md @ 6a02edaf7832 Blob ebb0e304cf48 L22
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml @ 89d77ef909b3 Blob e1b528266625 L404
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/MANIFEST.md @ 9bb78cf23db5 Blob f686d413b246 L1–2057
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml @ 9bb78cf23db5 Blob a4894c368943 L1–2609
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/evidence.md @ 9bb78cf23db5 Blob 6c980701b741 L1–1913
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/facts-and-boundaries.yaml @ 9bb78cf23db5 Blob 8a2ac7ab3805 L1–715
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/kernel-pcie-sriov-vf-geometry-paths.dot @ 9bb78cf23db5 Blob 9bb4cda5aae6 L1–708
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/kernel-pcie-sriov-vf-geometry.md @ 9bb78cf23db5 Blob 97266aafb9ea L1–542
- mykernel/arch/x86_64/myos/MineOS_NVMe.c @ a039d9803ade Blob 6602a0c42fcf L15–16,42–44,556–558,574–575,576–578,580,595–596,597–599,601,605
- mykernel/arch/x86_64/myos/MineOS_NVMe.h @ a039d9803ade Blob 763c279f85f9 L23,234–238,239–240,253–254,340–343,446–447,450–454,456–459,460–462,489–493
- mykernel/block/efi.h @ a039d9803ade Blob 1b37e8e462de L23,95,96–98,99,100–102,103–104,109–111,112–113
- mykernel/debug/panic.c @ a039d9803ade Blob 2e9d5b195559 L79
- mykernel/include/linux/fs/MBR.h @ a039d9803ade Blob 3ae0c4942635 L16–19,20–23,24–25,30–32
- mykernel/scripts/options_flags.cmake @ a039d9803ade Blob 6019436417ad L41
- agent-workspace/conventions.md @ a6f4d8b179b1 Blob ca21465d1319 L6
- agent-workspace/lead/MYOS2-LEAD-002/337-kernel-agp-capability-views-contract.md @ a6f4d8b179b1 Blob 13f62eaab4ad L1–38,1–463
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md @ a6f4d8b179b1 Blob 2dd70d822b3b L62,74
- agent-workspace/lead/MYOS2-LEAD-002/84-user-fat-allocation-geometry-contract.md @ a6f4d8b179b1 Blob 712012b95448 L87
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2027-01-01-mbr-partition-records266-reviewed-agp-capability-views267.md @ a6f4d8b179b1 Blob 250c8a5566b5 L1–272,98–120
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MBR-PARTITION-RECORDS-266-review.md @ a6f4d8b179b1 Blob 84927ed812b2 L1–35,1–734,357,358
- agent-workspace/tasks/00-gpt-task-protocol-v2.md @ a6f4d8b179b1 Blob ebb0e304cf48 L22
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml @ ac55374e0122 Blob e42c1a0a24d7 L41
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/MANIFEST.md @ c5c307125ad0 Blob 979f80c34e0b L57,58
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/evidence.md @ c5c307125ad0 Blob 032c8949cf11 L202,203,204,205,206,207,208,212,213,214,215,216,217,218,222,223,224,225,226,227,228,232,233,234,235,236,237,238,242,243,244,245,246,247,248,252,253,254,255,256,257,258
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/kernel-edd-boot-disk-fields-paths.dot @ c5c307125ad0 Blob 098ba80e4235 L1521,1522,1524,1525,1527,1528,1529,1530,1532,1533,1534,1535,1536,1537,1538,1539,1540,1541,1542,1543,1544,1546,1547,1548,1549,1550,1551,1552,1553,1555,1556,1558,1559,1561,1562,1564,1565,1567,1568,1569,1570,1572,1574,1575,1576,1577,1578,1579,1580,1581,1583,1584,1586,1587,1589,1590,1592,1593,1595,1596,1597,1598,1600,1601,1602,1603,1604,1605,1607,1608,1609,1610,1611,1612,1613,1614,1616,1617,1619,1620,1622,1623,1625,1627,1628,1629,1630,1632,1634,1636,1637,1639,1641,1643,1644,1646,1647,1648,1650,1651,1652,1653,1654,1655,1656,1657,1658,1659,1660,1661,1662,1664,1665,1666,1667,1668,1669,1670,1671,1673,1675,1676,1678,1679,1681,1682,1684,1685,1686,1687,1689,1690,1691,1692,1693,1694,1695,1696,1697,1698,1699,1700,1701,1703,1704,1705,1706,1707,1708,1709,1710,1712,1713,1715,1716
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/kernel-edd-boot-disk-fields.md @ c5c307125ad0 Blob 3a018bd7cd0d L68,69,70,71,72,73,95,96,97,98,99,100
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml @ c5c307125ad0 Blob a4894c368943 L740,2609
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/evidence.md @ c5c307125ad0 Blob 34e23b25ff8c L591,592,593,594,595,596,597,598,599,604,605,606,607,608,609,610,611,612,617,618,619,620,621,622,623,624,625,630,631,632,633,634,635,636,637,638,643,644,645,646,647,648,649,650,651,656,657,658,659,660,661,662,663,664,669,670,671,672,673,674,675,676,677,682,683,684,685,686,687,688,689,690
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/facts-and-boundaries.yaml @ c5c307125ad0 Blob d5f13ca30863 L610,611,612,613,614,615,616,617,618,620,621,622,623,624,625,626,627,628,630,631,632,633,634,635,636,637,638,640,641,642,643,644,645,646,647,648,650,651,652,653,654,655,656,657,658,660,661,662,663,664,665,666,667,668,670,671,672,673,674,675,676,677,678,680,681,682,683,684,685,686,687,688
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/kernel-statx-metadata-views-paths.dot @ c5c307125ad0 Blob f230d1951d9d L1203,1208,1211,1216,1220,1224,1229,1239,1249,1257,1262,1265,1270,1274,1276,1281,1283,1293,1300,1305,1308,1313,1315,1319,1324,1334,1336,1344,1349,1352,1357,1361,1365,1370,1380,1390,1397,1402,1404,1409,1412,1415,1420,1430,1440,1448,1450,1453,1455,1457,1459,1464,1466,1468,1475,1480,1483,1488,1490,1492,1497,1499,1501,1508,1513,1516,1521,1523,1525,1527,1537,1547
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/MANIFEST.md @ c5c307125ad0 Blob ffbad8737286 L88–89,90,103,194
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/deferred-findings.yaml @ c5c307125ad0 Blob d89d2ea66037 L3261,3262,3263,3264,3266,3268,3306,3501,3522,3577,3580
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields.md @ c5c307125ad0 Blob 8cffb049e2f2 L88,146–161,163
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md @ d8fa3dc37ac5 Blob 8820fae01dda L594,595,596,602,760–761,796,797,798,799,800,801,802,803,804,805,806,807,808,809,810,811,812,813
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml @ da8485a61841 Blob b780abccb88e L459
- agent-workspace/lead/MYOS2-LEAD-002/336-kernel-mbr-partition-records-contract.md @ e8705ca5b9a1 Blob 8d67f71e57c9 L128–134,160–172,165,237,241,245,249,253,257,261,265,269,273,277,281
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md @ e8705ca5b9a1 Blob 2dd70d822b3b L62,74
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md @ e8705ca5b9a1 Blob 79d6e7fabe27 L225
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md @ e8705ca5b9a1 Blob 8a460378c9fc L225,227,229,231,231–233,235,239
- mykernel/debug/panic.c @ e8e60cd19540 Blob a66882bf491d L79
- mykernel/scripts/options_flags.cmake @ e8e60cd19540 Blob 69f129d529fe L40–41
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md @ f908be6058f9 Blob 931b6dca7f92 L454
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml @ fdcd684858e9 Blob 43c08a41257b L1461
- 同发 267 采纳裁定 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-AGP-CAPABILITY-VIEWS-267-review.md 内嵌具名原审原件 L1–801 a7b9792fa2b1
- 267 作者 G04 及独立停笔回执，作者本人原件 359842e6ba5f、3a0f79579c91
- X19 所交整组 API 设计候选 deeb1eb77ec5、收据 da5323e9e7a9
open_questions:
- R255-02
- R258-03
- R262-03
- R265-01
- R265-02
- R266-02
- R266-03
- R267-01
- R267-02
- R267-03
- 实际构建、设备报告、完整运行和下游真实消费须另有授权与实证。
---

# 第 268 批　NVMe Identify 请求、命名空间容量字段与所选 LBA 格式

工程问题是读清两个 Identify 初始化式怎样区分请求对象，以及给定命名空间记录时，哪些字段实际决定本版源码中的块长表达式。交付须让维护者沿一个取值或首缺追到输入栏、源定义及实际消费行。全题限固定文本与合成普通值。

已发表主线的 273 个编号合同中，84 号 L87 曾允许点引块长生产点，目的是说明 FAT 传输单位。这里核两个请求、三种独立容量值和一个选槽表达式。SATA/ATA 标识、MBR/GPT 盘面、块传输、PRP、队列及设备观察各有自己的范围。旧合同交集见 [L87–87 [8504,8828) 324/1/0/0/c7672abe3a46](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/84-user-fat-allocation-geometry-contract.md#L87)。

## 固定合同输入

各案以本侧底表为输入。标号、槽号、数位位置是逻辑坐标。请求字段按名字访问。两个容量分量指原逻辑数的低、高 32 位，元数据分量为低、高 8 位。它们均为题给值，不要求 C 位字段内存布局、主机端序或结构体偏移。整数全程精确，ds 的有值输入仅 9、10、12。

下表的 Q-C 和 Q-N 是两个请求底案。A 顺序 k=CID、n=NSID、o=OPC、w=Dword10。B 独立使用 o,w,n,k。

| 原键 | A 逻辑字段 k,n,o,w（十六进制） | B 逻辑字段 o,w,n,k（十进制） |
| --- | --- | --- |
| Q-C | 5A5A, 0, 06, 1 | 6, 1, 0, 23130 |
| Q-N | 5A5A, 1, 06, 0 | 6, 0, 1, 23130 |

F 为格式槽。A 的元组顺序是 ms,ds,rp（十六进制），B 是 rp,ds,ms.lo,ms.hi（十进制）。F0 是全体 64 个槽的默认规则。其余行仅覆盖点名的槽，最终应用本侧个案覆盖。

| 槽原键（下标十进制） | A 底值 | B 底值 |
| --- | --- | --- |
| F0 全体默认 | 0000,09,00 | 0,9,0,0 |
| F3 槽 3 | 0008,0A,01 | 1,10,8,0 |
| F15 槽 15 | 0100,0C,02 | 2,12,0,1 |
| F16 槽 16 | 0040,0C,03 | 3,12,64,0 |
| F63 槽 63 | 0020,09,03 | 3,9,32,0 |

下表 W 的五字段 A 为 nsze,ncap,nuse / nlbaf,flbas（十六进制），B 是三个 (lo,hi) / nlbaf,flbas（十进制）。M 只改变点名叶，保留各侧其他底值。I-C 选全十五格但不给任何命名空间叶，I-N 只选五格。全体 W、M 使用各自 Q-N，选全十五格。

| 案 | 底案与选格 | A 本侧输入或覆盖 | B 本侧输入或覆盖 |
| --- | --- | --- | --- |
| I-C | Q-C，全格 | 本侧 Q-C | 本侧 Q-C |
| I-N | Q-N，k,n,o,w,g | 本侧 Q-N | 本侧 Q-N |
| W0 | Q-N + F | 0,0,0 / 0F,00 | (0,0),(0,0),(0,0) / 15,0 |
| W1 | Q-N + F | 0,0,0 / 0F,10 | (0,0),(0,0),(0,0) / 15,16 |
| W2 | Q-N + F | 0000000100000020,0000000100000010,8 / 0F,23 | (32,1),(16,1),(8,0) / 15,35 |
| W3 | Q-N + F | 0120,0100,0080 / 3F,3F | (288,0),(256,0),(128,0) / 63,63 |
| M1 | 各侧 W2 | ncap 整叶缺 | 仅 ncap.hi 缺，lo=16 |
| M2 | 各侧 W3 | flbas 缺 | flbas 缺 |
| M3 | 各侧 W3 | L[15].ds 缺 | L[15].ds 缺 |
| M4 | 各侧 W3 | L[15].ms 整叶缺 | 仅 L[15].ms.lo 缺，ms.hi=1 |

## 列规则、逻辑坐标与访问次序

依次取表中的候选输入，遇首个假守卫、原叶缺或上游空则停。以 V 标有型值、D 标直接原叶缺、P 标上游空、G 标有型假守卫。g 自身取假仍为 V。每次实际访问正好一条实边，含致停的一访。算术、字面常数和未访后缀不产生边。每个 V 产生一个 STATIC_DISPLAY，零和假各照实展示。每个已选格只计算一次，其上游格在一条直接边上作为单一输入。A 在图中由供应端指向消费格，B 由消费格指向供应端。

输入终点坐标为（侧，案，本侧底案，本案覆盖，命名字段，槽号，逻辑分量）。用 Q.CID[0,16)、Q.NSID[0,32)、Q.OPC[0,8)、Q.Dword10[0,32)。N.nsze/ncap/nuse[0,64)、N.nlbaf/flbas[0,8)。F[j].ms[0,16)、F[j].ds/rp[0,8)。半开区间按逻辑位计，B 的分量占相应半区。输出坐标沿原字段，g 用四请求字段的有序集合，j 用 N.flbas[0,4)，m/s/r 在 j 可定时指实际槽内字段，b 指该槽 ds 的投影和目标 bootdisk_LBAsize。未知 j 保留符号 F[未定]，不生成任何虚构槽边。原取数窗口仍用被访问的整字段或分量。

| 列 | 型 | 候选的严格顺序 | 运算与返回 | 固定证位 |
| --- | --- | --- | --- | --- |
| k | u16 | Q.CID | A、B 各取本侧单一命名字段 | Q02,Q06,Q08 |
| n | u32 | Q.NSID | 本侧单叶 | Q03,Q06,Q08 |
| o | u8 | Q.OPC | 本侧单叶 | Q01,Q02,Q06,Q08 |
| w | u32 | Q.Dword10 | 本侧单叶 | Q04,Q07,Q09 |
| g | bool | k,n,o,w | 先全取四格，再比较 Q-N 字面元组。两种请求是全部输入域。此守卫属于展示模型 | Q01–04,Q06–09 |
| z | u64 | g, N.nsze | A 取整叶。B 先 lo 后 hi，lo+4294967296×hi | Q10 |
| a | u64 | g, N.ncap | 各自独立取该字段，分量规则同 z | Q10 |
| u | u64 | g, N.nuse | 各自独立取该字段，分量规则同 z | Q10 |
| t | u8 | g, N.nlbaf | 展示原值 | Q11 |
| f | u8 | g, N.flbas | 展示原值 | Q11 |
| j | 非负整数 0..15 | g,f | A 取 f & 0x0F。B 取 f−16×⌊f/16⌋ | Q11,Q13,Q14 |
| m | u16 | g,j,F[j].ms | A 取整叶。B 依次取 lo、hi，lo+256×hi | Q12,Q13 |
| s | u8 | g,j,F[j].ds | 两侧各取本侧选中槽的 ds | Q12–14 |
| r | u8 | g,j,F[j].rp | 两侧各取本侧选中槽的 rp | Q12,Q13 |
| b | int | g,s | A 用源码字面 2 << s。B 从 2 起做 s 次倍增 | Q05,Q14 |

## 逐案验收

各格配对以（案，列）为键。十案各两份独立底表、各自的覆盖与首缺来源必须在成品可定位。每一格列出业务坐标和候选/实访/未访次序，区分致停邻接端与经上游追到的最终根。无图时以下数字是合同验算预期。

| 案 | g | z,a,u | t,f,j | m,s,r,b | 单侧格/V/D/P/G/空/事件 | A/B 实边 |
| --- | --- | --- | --- | --- | --- | --- |
| I-C | 假 | G, G, G | G, G, G | G, G, G, G | 15/5/0/0/10/10/5 | 18/18 |
| I-N | 真 | —, —, — | —, —, — | —, —, —, — | 5/5/0/0/0/0/5 | 8/8 |
| W0 | 真 | 0, 0, 0 | 15, 0, 0 | 0, 9, 0, 1024 | 15/15/0/0/0/0/15 | 31/35 |
| W1 | 真 | 0, 0, 0 | 15, 16, 0 | 0, 9, 0, 1024 | 15/15/0/0/0/0/15 | 31/35 |
| W2 | 真 | 4294967328, 4294967312, 8 | 15, 35, 3 | 8, 10, 1, 2048 | 15/15/0/0/0/0/15 | 31/35 |
| W3 | 真 | 288, 256, 128 | 63, 63, 15 | 256, 12, 2, 8192 | 15/15/0/0/0/0/15 | 31/35 |
| M1 | 真 | 4294967328, D, 8 | 15, 35, 3 | 8, 10, 1, 2048 | 15/14/1/0/0/1/14 | 31/35 |
| M2 | 真 | 288, 256, 128 | 63, D, P | P, P, P, P | 15/9/1/5/0/6/9 | 28/31 |
| M3 | 真 | 288, 256, 128 | 63, 63, 15 | 256, D, 2, P | 15/13/1/1/0/2/13 | 31/35 |
| M4 | 真 | 288, 256, 128 | 63, 63, 15 | D, 12, 2, 8192 | 15/14/1/0/0/1/14 | 31/34 |


| 范围 | 单侧格/V/D/P/G/空/事件 | A 原叶/上游/实边 | B 原叶/上游/实边 |
| --- | --- | --- | --- |
| 请求 | 20/10/0/0/10/10/10 | 8/18/26 | 8/18/26 |
| 完整 | 60/60/0/0/0/0/60 | 48/76/124 | 64/76/140 |
| 缺项 | 60/50/4/6/0/10/50 | 45/76/121 | 59/76/135 |
| 全体 | 140/120/4/6/10/20/120 | 101/170/271 | 131/170/301 |
| 指定 I-C、W2、M2、M4 | 60/43/2/5/10/17/43 | 37/71/108 | 47/71/118 |

五个请求/分类列各选十次，其余每列九次。全量为 140 对，A/B 合计 280 格、240 有型、40 空、240 事件，实边 572。指定四案 60 对，两侧合计 120/86/34/86，实边 226。按列复核各自的分母与有型、直接缺、传播、假守卫。

| 列 | 单侧 格/V/D/P/G/空/事件 | A/B 实边 |
| --- | --- | --- |
| k | 10/10/0/0/0/0/10 | 10/10 |
| n | 10/10/0/0/0/0/10 | 10/10 |
| o | 10/10/0/0/0/0/10 | 10/10 |
| w | 10/10/0/0/0/0/10 | 10/10 |
| g | 10/10/0/0/0/0/10 | 40/40 |
| z | 9/8/0/0/1/1/8 | 17/25 |
| a | 9/7/1/0/1/2/7 | 17/25 |
| u | 9/8/0/0/1/1/8 | 17/25 |
| t | 9/8/0/0/1/1/8 | 17/17 |
| f | 9/7/1/0/1/2/7 | 17/17 |
| j | 9/7/0/1/1/2/7 | 17/17 |
| m | 9/6/1/1/1/3/6 | 24/30 |
| s | 9/6/1/1/1/3/6 | 24/24 |
| r | 9/7/0/1/1/2/7 | 24/24 |
| b | 9/6/0/2/1/3/6 | 17/17 |

两侧全体各有 9 个真、1 个假与 23 个有型整数零。指定四案各有 3 个真、1 个假与 4 个整数零。I-C 的十个专项列均首访 g 即止。W0/W1 只改 f 高半字节，二者下标均为 0。W2 容量的高 32 位独立，b 为 2048。W3 下标 15，2 左移 12 得 8192。M1 的 B 先取到 ncap.lo=16 再遇高分量缺。M2 先在 f 直缺，五个派生格循本侧根传播，格式叶均未访问。M3 已知槽 15，仅 ds 缺传到 b。M4 的 B 首个元数据分量缺，第二分量 1 未访，但 ds 已有值，b 仍为 8192。

固定式的低四位投影对所有 u8 输入给出 0..15。每个该范围内的下标可由同值 f 得到，64 槽声明中的 16..63 不属于此表达式的像。两表为槽 16 和 63 指定了实值，正确路径没有到二者的实边。初值 512 由另一声明给出。材料缺项不产生回退结果。三个容量、nlbaf、ms、rp 都有独立展示格。L605 的本题大小运算只消费选中槽的 ds，不在该式中附加报告槽数、容量关系、元数据大小或规范指数换算。结果不外推容量单位、编译 ABI、设备报告、实测块长或后续传输。

## 固定源码与版本

H 为 mykernel/arch/x86_64/myos/MineOS_NVMe.h，C 为 mykernel/arch/x86_64/myos/MineOS_NVMe.c。固定 time 的整件分别为 18771/601/0/1098/6176b5aeceed 与 17663/642/0/742/71d0bf8291d3。下表每个技术槽在 E 用独立引文标签、同符号固定行锚和原文围栏一次，从开标签到闭栏登记完整字节。符号在多行初始化式中时，同时把变量定义行单列为上下文。

| 技术槽 | 原符号或成员 | 用途 | 固定行、字节窗与五数 |
| --- | --- | --- | --- |
| Q01 | H · ADMIN_CMD_IDENTIFY | Identify 操作码 | [L23–23 [697,731) 34/1/0/3/68bcb4cb9362](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L23) |
| Q02 | H · OPC / CID | 两个逻辑字段的宽度与名称 | [L234–238 [8193,8354) 161/5/0/32/ec1fe06f5429](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L234-L238) |
| Q03 | H · NSID | 命名空间选择字段 | [L239–240 [8354,8405) 51/2/0/6/c5e50c2b3627](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L239-L240) |
| Q04 | H · Dword10 | 请求字面量所在逻辑字段 | [L253–254 [8623,8654) 31/2/0/4/28f88ce9ac82](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L253-L254) |
| Q05 | C · NVMeID_NS_1 / bootdisk_LBAsize | 结果类型及独立初值 512 | [L42–44 [1176,1324) 148/3/0/1/61885bbe3a1e](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L42-L44) |
| Q06 | C · ASQ_Identify 的 CID / NSID / OPC | 控制器请求三项 | [L576–578 [15423,15510) 87/3/0/17/52bf5a7ad848](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L576-L578) |
| Q07 | C · ASQ_Identify.Dword10 | 控制器请求第四项 | [L580–580 [15559,15602) 43/1/0/10/e564fa553a96](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L580) |
| Q08 | C · ASQ_Identify_NS1 的 CID / NSID / OPC | 命名空间请求三项 | [L597–599 [16054,16158) 104/3/0/23/c9c2b77f91c4](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L597-L599) |
| Q09 | C · ASQ_Identify_NS1.Dword10 | 命名空间请求第四项 | [L601–601 [16213,16277) 64/1/0/10/370402c2c302](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L601) |
| Q10 | H · nvme_id_ns::nsze / ncap / nuse | 三个互相独立的声明字段 | [L456–459 [13472,13548) 76/4/0/12/4651c6f286b2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L456-L459) |
| Q11 | H · nvme_id_ns::nlbaf / flbas | 两个原字节，选槽只用 flbas | [L460–462 [13548,13594) 46/3/0/12/3a6fb3dc8d17](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L460-L462) |
| Q12 | H · nvme_lbaf::ms / ds / rp | 槽内三种逻辑字段 | [L450–454 [13391,13471) 80/5/0/12/7e2079060306](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L450-L454) |
| Q13 | H · nvme_id_ns::lbaf | 数组 64 槽及名称 | [L489–493 [14024,14119) 95/5/0/15/7efaa5aac027](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L489-L493) |
| Q14 | C · NVMe_IOqueue_init::bootdisk_LBAsize | 低四位与字面 2 左移 ds | [L605–605 [16365,16441) 76/1/0/1/ea6c3f799b0e](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L605) |

头文件直接包含文字及两个变量的身份另据 [L15–16 [501,550) 49/2/0/0/692887c4d8d6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L15-L16)、[L556–558 [14914,15006) 92/3/0/1/d87aaff65714](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L556-L558)、[L574–575 [15390,15423) 33/2/0/2/ef54b4b67eb6](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L574-L575)、[L595–596 [15955,16054) 99/2/0/2/a206e97c232a](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.c#L595-L596)、[L340–343 [10649,10787) 138/4/0/3/5c28550c6ddf](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L340-L343)、[L446–447 [13310,13389) 79/2/0/2/b4df8e2a23bb](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_NVMe.h#L446-L447)。同一文字的出现只支持所列声明和用法。

| 完整 ref 与固定提交 | H/C Blob | CF 文本窗 | PN 文本窗 |
| --- | --- | --- | --- |
| refs/remotes/origin/time @ a039d9803ade | 763c279f85f9/6602a0c42fcf | 6019436417ad [L41–41 [1339,1381) 42/1/0/1/cbbe2a0a6613](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | 2e9d5b195559 [L79–79 [2285,2317) 32/1/0/1/fbc05cdd7f27](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) |
| refs/remotes/origin/master @ 265f8a5a04cd | 763c279f85f9/6602a0c42fcf | 6019436417ad [L41–41 [1339,1381) 42/1/0/1/cbbe2a0a6613](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | 2e9d5b195559 [L79–79 [2285,2317) 32/1/0/1/fbc05cdd7f27](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) |
| refs/heads/master @ e8e60cd19540 | f26a87d59d8b/767b22c0b316 | 69f129d529fe [L40–41 [1317,1378) 61/2/0/2/feb588246f49](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40-L41) | a66882bf491d [L79–79 [2285,2321) 36/1/0/1/274d8814828a](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) |

CF 和 PN 的完整路径为 mykernel/scripts/options_flags.cmake 和 mykernel/debug/panic.c。time 与直连 master 的 CF 为 kernel/no-pie/pic 禁用行，PN 是 smp_processor_id。历史 master 的 CF 分两行给 large、PIE 及 freestanding 文本，PN 是 raw_smp_processor_id。分支身份由完整 ref 和提交确定，共用 Blob 的物理窗只计一次。

## 第 267 批采纳与历史版次

第 267 批作者冻结及开账为文书已闭 194、文书开放 11、技术待证 113、总数 318。X19 已采纳具名原审的限定技术 PASS_BOUNDED_SOURCE_MODEL 与正式 RETURN_DOCUMENTATION。R265-03、R266-01、R266-04、R266-05 获闭，七项旧文书继续，R267-01 至 R267-03 首开。第 268 批据此接收 **198/10/113/321**。113 个技术待证保留，上一批为 NO_NEW_GATE。旧稿冻结时实际 D00=[]、技术候选 null、FIRST 不适用。新批的补证与判决分别登记。

I267 指此次采纳的具名原审内文，原件 L1–801，首行从报告标题算，短签 a7b9792fa2b1。其直接定位为同发 agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-AGP-CAPABILITY-VIEWS-267-review.md 的嵌入原件，发表后以实际固定提交、Blob 及嵌入起行换算。采纳正文的上海签时字段未提供，保留缺项。I267 的各签时按原行保全。267 来源合同、266 已发裁定与同发检查点分别为 [L1–38 [0,1275) 1275/38/0/0/59782d6521bb](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/337-kernel-agp-capability-views-contract.md#L1-L38)、[L1–35 [0,1382) 1382/35/0/0/b4ad179a5e9e](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MBR-PARTITION-RECORDS-266-review.md#L1-L35)、[L98–120 [3136,4721) 1585/23/0/0/38746c2fea82](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2027-01-01-mbr-partition-records266-reviewed-agp-capability-views267.md#L98-L120)。

| 原件 | 固定 267 执行路径 | Blob | 全件五数（字节/LF/CR/TAB/SHA短十二） |
| --- | --- | --- | --- |
| M | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/MANIFEST.md](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/MANIFEST.md#L1-L959) | 2ddf5efafb3f | 64214/959/0/0/0a417c40e4ff |
| T | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/kernel-agp-capability-views.md](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/kernel-agp-capability-views.md#L1-L706) | ff77d75f3e2d | 156332/706/0/0/3f2419cb3b4b |
| A | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/facts-and-boundaries.yaml#L1-L605) | 827b9c378856 | 170825/605/0/0/d81c69e66912 |
| B | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/kernel-agp-capability-views-paths.dot](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/kernel-agp-capability-views-paths.dot#L1-L737) | bc719e6c718a | 270707/737/0/0/daeb48657fe6 |
| D | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L1-L451) | abf8cf5dd15c | 2858552/451/0/0/363389668a3f |
| E | [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/evidence.md](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/evidence.md#L1-L1274) | cb9c90c988cd | 1038688/1274/0/94/a3eff811f160 |

267 执行提交 0344a9484b11 的唯一父为 21354341682b。六件共 4,559,318 字节。此前 2,926 个非树项保全。主线 G04 16:35:00，作者实核 G04 16:36:11，停笔 16:36:16.406285，均为 2027-01-01 上海。原稿作者 MYOS2-LEAD-002-CODEX-EXEC-127、实例 01a2d04c-3338-7691-b151-552678ba4ad8，G04 轮 01a2d063-6d4e-7192-b3d1-59e46e481ae6。本人核作者 G04、停止单及实际固定执行件相合，原审短签与采纳记录相合。两 PR 分页至空，PR16 评论/审查/行评 104/1/0，PR17 为 536/30/0。各角色的原观察时间各归其人。[267 作者 G04 交付](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8277075626)

项目归档按原轨道与完整原 ID 计。D267 的直接版链为 [L417–417 [758819,1078294) 319475/1/0/0/b75d29894b2f](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L417)、[L418–425 [1078294,1539184) 460890/8/0/0/f46446f5ce73](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L418-L425)。I267.L115–165、其后逐项签及 I267.L792–801 提供当期原审。205 份旧文书加三份新增为 208 份，198 已闭、10 开放。本期四项判闭须与此前 194 项保全分列，每个首次诊断、首次原签、各版变化及最新实签都保留各自键和精度。若缺旧栏，将可打开的原件、检索范围和实际空值保存在同一限定 ID 下。

216–266 的 51 期加 267 为 52 期，每期保留作者冻结、原审及采纳三种实况。90 个旧图版（含 223 原图与 224 对 223 的修订）加 267 两图为 92 版。按格/有型/空/展示计，旧全体 16160/10676/5484/10872，加 376/282/94/282 为 16536/10958/5578/11154。旧指定样 3818/2532/1286/2616，加 144/88/56/88 为 3962/2620/1342/2704。实边在各自有此字段的版上单计。267 为 A 314、B 373，指定样 118、139。

D00-245 至 D00-267 共 23 组，15 组全闭，D00-248、259 为空，D00-255、258、262、265、266、267 为开放。前一轮闭组本轮只保全，267 没有新增全闭组。I267.L139–165 有成员真值与空组。按各版完整有序成员还原组判，历史 171 份表、19 份首判、264/265/266 的 20/21/22 组、267 的 23 组分列。113 个技术门逐原称留 DEFERRED_NEEDS_EVIDENCE，110 门来自 87 份首物，原签序 1649 字段加九项直接补证为 1658，U261/U262/U263 独立首序 13/14/15。268 作者有合法且本题独立的新缺才另立首门，实填 FIRST 原返与字段顺序。独审另判。

## 十项未闭文书的补证与关闭条件

各项照料人 MYOS2-A-X19。作者在新件追加实物，独审逐项判。遇缺保留原证精度、搜过的公开范围及未定位字段。同一期原人、原生成物与原时只由真实旧件举证。以下来源登记到实际消费它的那一件，保留原键，避免串接多期说明。

### R255-02　五个阶段的同期凭据

I267.L115 与 D267.L439 给 236–243 八期各五阶段，合计 40 笔。逐笔保存原作者、原轮、原时、原生原返的序、物理行、UTC 和行签、双图样本、规范签/含尾签件及缺栏。实查有 32 个原时缺、40 笔同期原返与阶段两签未齐。56 个后期旁证单列，244.FIRST 的 104/86/18/86 为合并返回，保留其原记 COMBINED_RETURN。每笔对应原人、原阶段、证物和两签齐备才可判闭。固定证位 [L439–439 [1539672,1657042) 117370/1/0/0/ffa3b663297e](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L439)。抽核实际原件 [L11–11 [326,370) 44/1/0/0/83bfd38f08e3](https://github.com/08822407d/MyOS2/blob/360b02f915bb/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md#L11)、[L12–12 [370,425) 55/1/0/0/88624bc603df](https://github.com/08822407d/MyOS2/blob/360b02f915bb/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md#L12)、[L450–450 [2039447,2039505) 58/1/0/0/81e563eed46c](https://github.com/08822407d/MyOS2/blob/360b02f915bb/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml#L450)、[L454–454 [44413,44540) 127/1/0/0/92ee6c887222](https://github.com/08822407d/MyOS2/blob/f908be6058f9/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259-review.md#L454)。

### R258-03　同一 D00 组的多个表版

按组、提交、版序和表内原成员定位 17 组 171 版。29 版直接列 JSON，142 版按原列文本记录，87 个原生栏缺。每版核表头和成员原句、值序、原人、时精度、原生轮及两签。19 个首判和后期独立组表保持原版，后期成员不替代缺失旧栏。各版能够重开并复得原员、原时、原返与两签才可判闭。依据 I267.L116、[L440–440 [1657042,1995944) 338902/1/0/0/9ccd48525b7a](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L440) 与 [L515–515 [44349,44621) 272/1/0/0/37e9a7706d30](https://github.com/08822407d/MyOS2/blob/2c2bee720590/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261-review.md#L515)、[L513–514 [44216,44349) 133/2/0/0/073690d0dcd1](https://github.com/08822407d/MyOS2/blob/2c2bee720590/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261-review.md#L513-L514)、[L123–123 [5504,5867) 363/1/0/0/4a793d0551d4](https://github.com/08822407d/MyOS2/blob/2c2bee720590/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261-review.md#L123)、[L225–225 [23167,23403) 236/1/0/0/a31118302884](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md#L225)。

### R262-03　250 作者当期的 D00 候选

从固定 9bb78cf23db5 的六份作者原件逐一重开。登记同一组历史检索命中与原行，不把邻批样例或后审空表倒填为作者自报。关闭条件为取回 250 作者同批候选根、字段原值和阶段签时，转接时这三栏仍为 null。另列 245、246、251、252、253 的原例，以及独立后审的实际数组。依据 I267.L117、[L441–441 [1995944,2015434) 19490/1/0/0/4224d1377614](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L441)。

| 250 原件 | 固定范围、整件五数 | 旧检索逐命中核回 |
| --- | --- | --- |
| MANIFEST.md | [L1–2057 [0,106623) 106623/2057/0/0/d86e9a86c31d](https://github.com/08822407d/MyOS2/blob/9bb78cf23db5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/MANIFEST.md#L1-L2057) | 4 |
| deferred-findings.yaml | [L1–2609 [0,4863308) 4863308/2609/0/0/ed62a2b04864](https://github.com/08822407d/MyOS2/blob/9bb78cf23db5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml#L1-L2609) | 38 |
| evidence.md | [L1–1913 [0,1189460) 1189460/1913/0/54/acf0f2cba228](https://github.com/08822407d/MyOS2/blob/9bb78cf23db5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/evidence.md#L1-L1913) | 13 |
| facts-and-boundaries.yaml | [L1–715 [0,441264) 441264/715/0/0/c8a55ee8bb93](https://github.com/08822407d/MyOS2/blob/9bb78cf23db5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/facts-and-boundaries.yaml#L1-L715) | 3 |
| kernel-pcie-sriov-vf-geometry-paths.dot | [L1–708 [0,524537) 524537/708/0/0/6c9a78018336](https://github.com/08822407d/MyOS2/blob/9bb78cf23db5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/kernel-pcie-sriov-vf-geometry-paths.dot#L1-L708) | 3 |
| kernel-pcie-sriov-vf-geometry.md | [L1–542 [0,29803) 29803/542/0/0/30be28b0b81d](https://github.com/08822407d/MyOS2/blob/9bb78cf23db5/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/kernel-pcie-sriov-vf-geometry.md#L1-L542) | 4 |


| 期 | 原候选字段 | 固定作者原行 |
| --- | --- | --- |
| 245 | D00 = [] | [L31–31 [424335,424345) 10/1/0/0/39aa2357cd34](https://github.com/08822407d/MyOS2/blob/65de55f7a5ef/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml#L31) |
| 246 | D00 = [] | [L41–41 [470775,470785) 10/1/0/0/39aa2357cd34](https://github.com/08822407d/MyOS2/blob/ac55374e0122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml#L41) |
| 251 | D00_251_author = [] | [L459–459 [32285,32304) 19/1/0/0/c4d247c32f08](https://github.com/08822407d/MyOS2/blob/da8485a61841/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml#L459) |
| 252 | D00_252_author = [] | [L404–404 [32195,32214) 19/1/0/0/985538ae41e0](https://github.com/08822407d/MyOS2/blob/89d77ef909b3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml#L404) |
| 253 | D00_253 = [] | [L1461–1461 [53747,53759) 12/1/0/0/4cbdd88d97c5](https://github.com/08822407d/MyOS2/blob/fdcd684858e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml#L1461) |

已复核的后审原栏和签为 [L740–740 [12435,12444) 9/1/0/0/2a93c9d12f1c](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml#L740)、[L2609–2609 [4863163,4863308) 145/1/0/0/68da07de9fbe](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml#L2609)、[L642–642 [176721,176953) 232/1/0/0/66487fe0acfe](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md#L642)。

### R265-01　阶段全集与独立终签

保持 D/T/E/M 与 A/B/COMPARE/M_FINAL 分账。按阶段数/格数/指定格/已定位/合并/待定位，第 263–266 版依次为 140/13340/2668/99/1/40、144/13628/2740/103/1/40、148/13948/2820/107/1/40、152/14196/2882/111/1/40。267 的 D/T/E/M 各取 144 格和四案原物，其原签在 I267.L39–50 与各件冻结尾。若按同一前三项口径加此四笔，得 156/14772/3026，已定位项新增四笔。265 版仍有 30 个原人或实例、135 个原轮缺（定位中的 94 笔缺原轮）。分别保全 A/B/COMPARE/M_FINAL。D267.L442 对 266.M_FINAL 的旧定位是 AD266.L357（实际为 M），修正原行 L358 为 15:13:26.729935、695/696、5e70d27883d5/9ca35f161fd8。逐阶段同期原人、原轮、原物、原样、定位及两签齐全才关闭，不能用重开时刻填写旧签。依据 I267.L118、L792 后核行、[L442–442 [2015434,2230022) 214588/1/0/0/096b02392595](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L442)、[L357–357 [30339,30461) 122/1/0/0/5b4c31af8168](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MBR-PARTITION-RECORDS-266-review.md#L357) 与 [L358–358 [30461,30589) 128/1/0/0/e2b597bdbe16](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MBR-PARTITION-RECORDS-266-review.md#L358)。

### R265-02　首诊原句与可证时刻

205 个旧限定 ID 逐成员找回首诊原句、第一证物、原状态措辞、原签人/轮及原时的实际精度。3 个 267 首件从 I267.L129、131、133 及其具名签行另立。当期实判、后期注解与首诊分别入栏。260 三个实签为 20:23:56.416467、20:34:39.721188、20:36:34.466012。263 九笔为微秒，173 已证时间只至 2026-12-01。R181-01 在 D267 的 first_original 为 []，已有线索指向 09e2f34ac907 上的首诊，需取出实字节与原措辞，维持字段原型。按所有成员独立验回原句和首证，时间和身份只能填足以证明的精度。依据 I267.L119、D267.L417、[L443–443 [2230022,2235719) 5697/1/0/0/a12c42af9306](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L443)、[L192–192 [10498,11859) 1361/1/0/0/2644d8b50cdb](https://github.com/08822407d/MyOS2/blob/09e2f34ac907/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md#L192)。另核四笔旧首签原证 [L946–946 [234864,235603) 739/1/0/0/c6dca5d09e34](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md#L946)、[L947–947 [235603,236346) 743/1/0/0/7fdcda3e9c97](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md#L947)、[L948–948 [236346,237113) 767/1/0/0/149362cada57](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md#L948)、[L244–246 [23131,23722) 591/3/0/0/6dbe76ac132d](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md#L244-L246)。

### R266-02　旧引文的完整边界

M268 专列 266 的十二笔勘误，逐笔把 M266.L24 的旧登记同 E266 从标签、开栏、源码到闭栏的真实范围配对，给对应固定头文件及原定义。D267.L446 有十二条，9 笔旧窗未达闭栏，6 笔未取完 C 行。M267 的 Q01–Q12 只属 AGP。三期槽号分带批号。判闭条件是 M268 的独立勘误十二项在原 E 与源码上全部逐字可复开。旧 M 源 [L24–24 [756,13774) 13018/1/0/0/90eb4cfc842c](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/MANIFEST.md#L24)，D267 [L446–446 [2844643,2851589) 6946/1/0/0/bd028f894565](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L446)，原判 I267.L122。

| 266 槽 | M266 登记的 E 行 | E266 完整原栏（含尾） | time 项目原定义 |
| --- | --- | --- | --- |
| Q01 | 190/193 | [L190–193 [665066,665165) 99/4/0/3/eab8fbb06482](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L190-L193) | [L23–23 [722,759) 37/1/0/3/0323a90f2c62](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L23) |
| Q02 | 199/202 | [L199–202 [665467,665594) 127/4/0/5/b3844133f601](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L199-L202) | [L95–95 [3076,3145) 69/1/0/5/6f688e038887](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L95) |
| Q03 | 208/211 | [L208–213 [665916,666114) 198/6/0/15/51602cc2dbc6](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L208-L213) | [L96–98 [3145,3285) 140/3/0/15/69ca37a5596d](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L96-L98) |
| Q04 | 219/222 | [L219–222 [666378,666497) 119/4/0/5/08f146ce3297](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L219-L222) | [L99–99 [3285,3346) 61/1/0/5/e14c74f6ef86](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L99) |
| Q05 | 228/231 | [L228–233 [666815,667047) 232/6/0/15/fea9dfa79ec3](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L228-L233) | [L100–102 [3346,3520) 174/3/0/15/7f01c3c0441a](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L100-L102) |
| Q06 | 239/242 | [L239–243 [667350,667547) 197/5/0/8/b5e640f0552b](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L239-L243) | [L103–104 [3520,3659) 139/2/0/8/9f201d8e7d05](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L103-L104) |
| Q07 | 249/252 | [L249–254 [667876,668004) 128/6/0/13/29bf2ee9219f](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L249-L254) | [L109–111 [3719,3793) 74/3/0/13/03cdf45b3c8d](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L109-L111) |
| Q08 | 260/263 | [L260–264 [668333,668446) 113/5/0/7/870d67e3e813](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L260-L264) | [L112–113 [3793,3852) 59/2/0/7/94ce573a8e85](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/efi.h#L112-L113) |
| Q09 | 270/273 | [L270–276 [668762,668927) 165/7/0/13/29ffc643a236](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L270-L276) | [L16–19 [442,527) 85/4/0/13/566705a2cfb5](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L16-L19) |
| Q10 | 282/285 | [L282–288 [669240,669399) 159/7/0/14/418bbd91960d](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L282-L288) | [L20–23 [527,606) 79/4/0/14/af6a57485439](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L20-L23) |
| Q11 | 294/297 | [L294–298 [669708,669824) 116/5/0/4/b561aeb53a26](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L294-L298) | [L24–25 [606,642) 36/2/0/4/7b543cd6f3bd](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L24-L25) |
| Q12 | 304/307 | [L304–309 [670142,670280) 138/6/0/6/44b7fe15f053](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L304-L309) | [L30–32 [722,786) 64/3/0/6/958a4cf8bf58](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/MBR.h#L30-L32) |

### R266-03　MBR 的 T04 双向取证

T、E、D 在本期分别给出 266.T04 的原案说明、四键节点/实箭头和判闭条件。A 在整 signature[1FE,200) 缺，t 为 D，c 为 P。B 先取 1FE=55，再缺 1FF，t 为 D，c 为 P。其余 36 格均有型。关键区别是 A 的旧箭头嵌在节点行 actual[0].arrow，B 三条旧箭头各有自己一行。成品逐键保存两边的端点、方向、原取序、真实叶、坐标、直接根与最终根。四键都能从 E 的配对行双向复到图和原 C336 才可关闭。I267.L123、D267 [L447–447 [2851589,2852986) 1397/1/0/0/8e839fb2fe00](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L447)。

| 266 键 | 节点与实际箭头 | 终点及配对 |
| --- | --- | --- |
| A.T04.t | [L228–228 [77381,78241) 860/1/0/0/e99aa783c819](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/facts-and-boundaries.yaml#L228) | A.named.t [L76–76 [19664,19942) 278/1/0/0/2a7bec10b464](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/facts-and-boundaries.yaml#L76) |
| A.T04.c | [L229–229 [78241,79095) 854/1/0/0/ddb1a956e992](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/facts-and-boundaries.yaml#L229) | 先达 A.t，再到整叶 |
| B.T04.t | [L319–319 [150023,151485) 1462/1/0/0/41295840a908](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot#L319)、[L511–512 [297919,298360) 441/2/0/0/44d4f54c19f8](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot#L511-L512) | B.byte.1FE、1FF [L106–107 [38760,39518) 758/2/0/0/999ff9cc3a3c](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot#L106-L107) |
| B.T04.c | [L320–320 [151485,152589) 1104/1/0/0/8ed776c6cd02](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot#L320)、[L513–513 [298360,298580) 220/1/0/0/76917c0eaa0c](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records-paths.dot#L513) | 至 B.t。E266 配对 [L78–79 [192650,201039) 8389/2/0/0/37b21b7dc0fd](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/evidence.md#L78-L79) |

T266 的案与汇总、C336 的具体覆盖、267 实际已补及余项分别见 [L65–65 [66692,79074) 12382/1/0/0/49459862afe3](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/kernel-mbr-partition-records.md#L65)、[L165–165 [12116,12206) 90/1/0/0/089e6bbb56f2](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/336-kernel-mbr-partition-records-contract.md#L165)、[L666–666 [20883,21178) 295/1/0/0/066ca023efd5](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/kernel-agp-capability-views.md#L666)、[L1099–1100 [859480,861671) 2191/2/0/0/ca9cdd6358df](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/evidence.md#L1099-L1100)。

### R267-01　逐个缺窗登记实际原版

以 D266 的 345 条原物、5781 用途、3917 物理窗为固定全集。D267 有 347 个输入对象。按（提交，Blob）只相交 333 对。对同对象所有已登行区间求并集再判包含，覆盖 3366 窗、4902 用途。余下 22 个对象含 551 窗、879 用途，其中 12 个整对象缺席。I266 所说 3933 窗按该份独审自己的范围列。D268 按 D266 原用途给定的行和原键复开并登记到自身 inputs_read，或逐笔展示同版已有登记怎样覆盖。一个固定对象只列一次，各用途引同表，区间并集不能跨提交借用。每个缺窗在本件可按原路径、原键、行/字节及含尾五数重取，551 个与实际已覆盖者合账后才可关闭。直接清单与旧声明为 [L27–371 [971,372495) 371524/345/0/0/88ffe809aff0](https://github.com/08822407d/MyOS2/blob/21354341682b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mbr-partition-records-266/deferred-findings.yaml#L27-L371)、[L23–369 [765,755147) 754382/347/0/0/cb350bc38a00](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L23-L369)、[L427–427 [1539298,1539537) 239/1/0/0/11793374d731](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/deferred-findings.yaml#L427)，首次原诊 I267.L129。下表各原行的 used 列给出全部精确窗及用途，首个缺窗附实物。

| D266 原行 | 固定提交/Blob | D267 原登记 | 缺窗/用途 | 首个实缺原窗 |
| --- | --- | --- | --- | --- |
| 141 | 51e8766d4b47:9e5f574dc974 | 部分 | 25/41 | [L2635–2635 [74996,76727) 1731/1/0/0/e24336719a56](https://github.com/08822407d/MyOS2/blob/51e8766d4b47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/deferred-findings.yaml#L2635) |
| 179 | 6a02edaf7832:295f1e903430 | 整件缺 | 13/119 | [L132–132 [10855,10984) 129/1/0/0/2a887d08c977](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/333-kernel-edd-boot-disk-fields-contract.md#L132) |
| 180 | 6a02edaf7832:2dd70d822b3b | 整件缺 | 2/2 | [L62–62 [4520,4638) 118/1/0/0/faa48cf6310b](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L62) |
| 181 | 6a02edaf7832:55305e8a9a1c | 整件缺 | 10/144 | [L111–111 [8740,8960) 220/1/0/0/ec2c48477ad4](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md#L111) |
| 184 | 6a02edaf7832:8820fae01dda | 部分 | 1/1 | [L818–820 [90721,91165) 444/3/0/0/587641565dec](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md#L818-L820) |
| 186 | 6a02edaf7832:acbf58a9d2ed | 部分 | 9/9 | [L208–208 [12836,12894) 58/1/0/0/f01014f6fb3f](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/lead/MYOS2-LEAD-002/335-kernel-x86-boot-image-fields-contract.md#L208) |
| 187 | 6a02edaf7832:ca21465d1319 | 整件缺 | 1/1 | [L6–6 [264,460) 196/1/0/0/35a326e1d050](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/conventions.md#L6) |
| 189 | 6a02edaf7832:ebb0e304cf48 | 整件缺 | 1/1 | [L22–22 [1763,1824) 61/1/0/0/face5cd8d85d](https://github.com/08822407d/MyOS2/blob/6a02edaf7832/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22) |
| 276 | c5c307125ad0:032c8949cf11 | 整件缺 | 42/42 | [L202–202 [145346,146228) 882/1/0/0/242674a2f43a](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/evidence.md#L202) |
| 278 | c5c307125ad0:098ba80e4235 | 整件缺 | 155/155 | [L1521–1521 [462177,462231) 54/1/0/0/123308b6f1aa](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/kernel-edd-boot-disk-fields-paths.dot#L1521) |
| 286 | c5c307125ad0:34e23b25ff8c | 整件缺 | 72/72 | [L591–591 [15229,18289) 3060/1/0/0/53b3d270f31c](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/evidence.md#L591) |
| 288 | c5c307125ad0:3a018bd7cd0d | 整件缺 | 12/84 | [L68–68 [33502,33784) 282/1/0/0/d6fc00058f98](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-edd-boot-disk-fields-263/kernel-edd-boot-disk-fields.md#L68) |
| 294 | c5c307125ad0:8cffb049e2f2 | 部分 | 3/3 | [L88–88 [14048,14558) 510/1/0/0/397a9d383236](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/kernel-x86-boot-image-fields.md#L88) |
| 295 | c5c307125ad0:979f80c34e0b | 部分 | 2/2 | [L57–57 [3546,3587) 41/1/0/0/2e3a755849e2](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-chs-routing-260/MANIFEST.md#L57) |
| 300 | c5c307125ad0:d5f13ca30863 | 整件缺 | 72/72 | [L610–610 [15286,16118) 832/1/0/0/e7328f140297](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/facts-and-boundaries.yaml#L610) |
| 302 | c5c307125ad0:d89d2ea66037 | 部分 | 11/11 | [L3261–3261 [1476672,1506384) 29712/1/0/0/a690563f2f6c](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/deferred-findings.yaml#L3261) |
| 305 | c5c307125ad0:f230d1951d9d | 整件缺 | 72/72 | [L1203–1203 [48119,49969) 1850/1/0/0/1a7588dc5d1c](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-statx-metadata-views-264/kernel-statx-metadata-views-paths.dot#L1203) |
| 310 | c5c307125ad0:ffbad8737286 | 部分 | 4/4 | [L88–89 [4023,4731) 708/2/0/0/b88d90fbcbde](https://github.com/08822407d/MyOS2/blob/c5c307125ad0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-x86-boot-image-fields-265/MANIFEST.md#L88-L89) |
| 330 | d8fa3dc37ac5:8820fae01dda | 部分 | 23/23 | [L594–594 [64538,64688) 150/1/0/0/3b26ee330718](https://github.com/08822407d/MyOS2/blob/d8fa3dc37ac5/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-EDD-BOOT-DISK-FIELDS-263-review.md#L594) |
| 347 | e8705ca5b9a1:2dd70d822b3b | 整件缺 | 2/2 | [L62–62 [4520,4638) 118/1/0/0/faa48cf6310b](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L62) |
| 348 | e8705ca5b9a1:8a460378c9fc | 部分 | 7/7 | [L225–225 [15968,16206) 238/1/0/0/adbdaf89893e](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-X86-BOOT-IMAGE-FIELDS-265-review.md#L225) |
| 349 | e8705ca5b9a1:8d67f71e57c9 | 部分 | 12/12 | [L237–237 [20794,21354) 560/1/0/0/92ac7eee6e29](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/336-kernel-mbr-partition-records-contract.md#L237) |

### R267-02　241 次旧字节消费的数值出典

E267.L1029–1269 的 OLD266_BYTE 逐笔已有 E266 和 B266 原终点。另须在 E268 直接列出固定 C336 的两个原表头、五行默认位置和本案覆盖行。把原地址、默认叶、原列/组/序、实际覆盖（含缺）、生效值、格与边逐键回连，真实未访问的后缀不计。241 次实访含 232 个有值、9 个缺。其中 33 次用了覆盖。1FE 的默认 55 来自旧表 L134：E267.L1029 直接取它，L1095 则用 L163 的 AA 覆盖。E268 独立登记值表和两期实证出处、241 个消费都可回到对应数值字节与原格才可关闭。I267.L131。原表与消费 [L128–134 [8768,9098) 330/7/0/0/1bced18a4fc6](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/336-kernel-mbr-partition-records-contract.md#L128-L134)、[L160–172 [11729,12949) 1220/13/0/0/9aff678be977](https://github.com/08822407d/MyOS2/blob/e8705ca5b9a1/agent-workspace/lead/MYOS2-LEAD-002/336-kernel-mbr-partition-records-contract.md#L160-L172)、[L1029–1269 [788854,1036373) 247519/241/0/0/eab4297c6ed1](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/evidence.md#L1029-L1269)。

### R267-03　清单自身的唯一引文

在 M268 单列旧 M267 自身与协议原行的定点勘误，登记旧 M267.L911 [21449,21510)，61/1/0/0/face5cd8d85d，M267.L946 原字段只给 true。协议 L22 同字节。在新 M 实际成品中同样定位自己的唯一协议原题名，登记物理行、半开字节窗、含尾五数，与每一件实际 P6 命中位置分别列出。旧 M 的这一项和 E 的十二个技术命中原判 13/13/0 保留。勘误引用历史窗，无须在新件复印一份相同标签。旧锚和本次 M 自身都能逐字定位方可关闭。I267.L133、[L911–911 [21449,21510) 61/1/0/0/face5cd8d85d](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/MANIFEST.md#L911)、[L946–946 [48727,49010) 283/1/0/0/eb10d054e69f](https://github.com/08822407d/MyOS2/blob/0344a9484b11/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-agp-capability-views-267/MANIFEST.md#L946)、[L22–22 [1763,1824) 61/1/0/0/face5cd8d85d](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)。

## 六件交付与独立验收

固定结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nvme-identify-views-268/。以下为获派作者的交付。用本件确有消费的路径、固定 ref/提交、Blob、原键、行与半开字节窗及含尾五数运行定点复查。已稳定的单一原物按版本只登记一次，其他消费者以原键引用。历史期次、不同版本、模型推论、签前局部与冻结全件保持可区分。

| 文件 | 必交内容及直接来源 |
| --- | --- |
| MANIFEST.md | 六个文件名单、其余五件的 Blob 和五数、当期 G00 与发布后 G04 的状态、P1–P13、开工四句和全域 P6 实数。当前 E 的 14 个实际完整引文窗、当前 M 自身题名原行/字节、266 十二笔勘误、267.M 自身旧窗分别给出处。M 的本件定位以稳定标题计算，最终全文由 M_FINAL 另签。 |
| kernel-nvme-identify-views.md | 按两份底表和十五列规则解释两个请求、容量投影、格式槽与字面式。列每侧每案和每列的状态/事件、全体与四案样本。复开本合同的底表、覆盖和规则、H/C 真正使用的定义行。另给 266.T04 四键原案勘误。 |
| facts-and-boundaries.yaml | A 图自持十案的本侧默认、覆盖、命名原叶、格的型、值、坐标、所有有序候选/实际/未访、根和事件。逐边供应端→消费格，保存实际方向和行。动态 j 未定用符号后缀。输入直接引本合同 A 各表头、底/覆盖及 H/C 所用定义。 |
| kernel-nvme-identify-views-paths.dot | B 图自持独立请求表、32/8 位数位、槽表、覆盖和逐格记录。消费格→实际叶/上游格。每边有序且有真实端点、字段位、状态、原因。图作为文本查，不运行绘图。输入直接引 B 表、具体分量与 H/C 中实际用行。 |
| deferred-findings.yaml | 十项各自旧诊、上期采纳、当期补证、仍缺字段、照料人及判闭条件。208 个文书 ID、113 个技术待证、52 期/92 图/23 组均按各自原键保全。D266 原清单与本期实际消费的旧原物（尤其 22 物 551 窗）逐版本直接登记。作者冻账单列，不预判独审、组闭或首门。 |
| evidence.md | A、B 冻结后再填本件头的双方真实图 Blob、五数和取数范围。140 对逐键复到两张图、T 侧案、C338 双表和覆盖、规则与 Q 定义。取两侧原始节点、实际箭头和终点各自真实存放行、字节/摘要及次序。E268 的 241 个旧 B 消费明确补 C336 的默认表、覆盖表、表头与确切原值行。 |

各件文件头有 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、status、base_snapshot、inputs_read、open_questions，以及阶段、规范身份、原实例/轮、客户端与档位。发表前尚未知的同批提交用 PENDING_PUBLICATION，保留冻结 Blob/行窗，发表后由 G04 补实。正式交付以六件完整净差异和后验回读为准。

P1 对成品、摘要与拟发表字段各自实扫。P2 每个技术锚与固定源码 1–5 原行逐字比较，保留 TAB/LF、原键和含尾围栏。P3/P4 核固定提交、原 ref、完整树项与 CF/PN 见证。P5/P7 明示只有声明、字面请求与合成值成立。P6 按最终六件实扫十六进制字节前缀 5B 56 45 52 49 46 49 45 44。E 的 Q01–Q14 是技术引文 14 项，M 的开工协议原题名另 1 项，预期 15/15/0。逐文件给精确命中行/字节窗，包括零命中、M 自身与旁证的不同性质。M/E 的外层 JSON 使用正常编码，不得让实际字节偏离所引原文。若改行导致位置变化，以实际终稿再验。

P8 保全各版原档、裁定与真值。P9 完整本机及项目运行 NOT_RUN。P10 两侧独立建模，各次复开原格、箭头、叶与显示事件，逐案/列/组合回算。P11 实际各席分别读取 28 项和已发合同、上轮含具名原审全文的正式裁定及同发检查点，每一整段真实返回后另次确认。自 218 起实际获派作者随后在本人原处亲取首次 G00，保留 217 原时序。每遇上下文压缩，第一操作只读核进度、最后完整原返、最新后决与断点，独立返回后接续。

P12 限本地固定文件、原始字节与普通值。项目程序和脚本、预处理、编译链接、Graphviz、VM、实机、真实 I/O、安全测试、密码分析不在范围内。主线接收的 API 设计由本席独立核原件和普通值。后续如有主线授权的附加协助，登记真实来源、采用或舍弃之处，仍由本席实际签。P13 各阶段从本席原生记录取当时最近计量和截至当时单次 input 最大的计量，分别记原生序/物理行/UTC/含尾行签、容量、当次及累计六数（输入，缓存命中，缓存写，输出，其中推理，总计），无法验证的栏保持原状。

作者 A、B 各在本侧成图时实取 140 格，COMPARE 另取双图 280 格、140 对、271/301 实边。D/T/E/M 各独立取冻结双图 I-C、W2、M2、M4 的指定 120 格（每侧 60/43/17/43、实边 108/118），并重开本件实际证物。M_FINAL 另取 M 全文及同一样本。合法首次新门 FIRST 要有本期原返和同一指定样，否则照实记录无候选。每阶段独立留原人、原轮、时间精度、原返坐标、实取样本、原证物、两签。规范签为排序键紧凑 UTF-8 JSON 无尾 LF 的 SHA-256。含规范签的签件按原键序、两空格缩进和一尾 LF 另计。自检从最终六件解析明细、汇总，核型/状态、方向、顺序、根、零值和真假。

发表后同一作者实际重取活动及固定 Contents、API Blob、唯一提交与评论、旧树及两 PR 各分页至空，独立 G04 后 STOP_WRITING。独审在停笔后独立复算两底表、全部 140 对与 572 实边、P6、十个补证、历版与真实 D00。逐项裁定、正文、终审和交回各自实取指定样与对应证物。后继设计的合同与交回两次分别重开本期六件、两图指定样、作者 G04 原件与停笔、主线 G04、具名原审及真实采纳。实做者签署自己的决定。

## 开工原句及发布节奏

以下是 267 开工所据固定 lead 的原句。268 正式开工还要从届时实际发表的 lead 取同四窗，注明所属文件、原行、字节及用途。

唯一可写区 [L6–6 [264,460) 196/1/0/0/35a326e1d050](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/conventions.md#L6)

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

P2 题名及非技术命中 [L22–22 [1763,1824) 61/1/0/0/face5cd8d85d](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

净差异与完整回读 [L62–62 [4520,4638) 118/1/0/0/faa48cf6310b](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L62)

> 多个不同文件的顺序写入不得假装原子完成；最终以整体净差异和完整回读为交付标准。

按规定回读已有结果 [L74–74 [5487,5776) 289/1/0/0/5b7332ae86e9](https://github.com/08822407d/MyOS2/blob/a6f4d8b179b1/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

当前 PR17 在作者 G04 后有 1065 个唯一正项和 4887 个零命中负项。同发包的正项为 267 独审、限定技术、正式退文书、四个实闭，加 268 TASK_RELEASE，共 8 项。其中 7 项移出旧负账。132 个本次负项中 118 项此前未登记。实际 G04 后的预期为 1073/4998。两批十个未闭文书及六个开放组均查未冒领关闭，268 未派席/交付/裁定/暂停和 EXEC-39 至 EXEC-128 的具名交付均查零。保持历次实发与 G04 标记。

MYOS2-A-X19 为唯一协调及未来串行发表人。X19 依 Owner 的 261–270 令及恢复令维持 Max。完成 267 裁定、检查点及 338 合同的发表回读后，本窗 2/5、换代 7/20。268 待主线实际派单，作者和独审 UNASSIGNED，首次 G00 NOT_TAKEN，首项 NOT_STARTED，结果目录 NOT_CREATED，业务写者为空。270 裁定及 271 合同发表回读后五批暂停。271 等 Owner 在 X19 原处另令。280 后任务若仍在办则安排二十批交接，300 或提前全部办完即止。

## 实读与设计来源

本席 MYOS2-LEAD-002-CODEX-DESIGN-268，客户端 gpt-6.2-astra / max，后台 UNATTESTED。已实读 16 项项目规范、MA 1.1-r10.359 及其接收配套、Mne 指定范围等 28 项，13 段各有完整原返，另次逐段确认。原返序 42、47、52、57、62、67、72、77、82、87、92、97、102，读账 25fa03fbe08b。领读后另从固定提交取 337、266 已采纳裁定（含具名原审全文）及同发检查点，重开 267 独审、交回、采纳、作者本人 G04 及停笔。

| 固定原件 | 物理行 | 含尾段短签 | 本人原生序/物理行/UTC/含尾行签 |
| --- | --- | --- | --- |
| 337 | 1–289 | 5e214642081d | 132/133/2027-01-01T09:02:21.851Z/5890b8bb0ca4 |
| 337 | 290–425 | 32324e5211ab | 137/138/2027-01-01T09:02:25.190Z/7115056c2b69 |
| 337 | 426–463 | 1e31354804c2 | 142/143/2027-01-01T09:02:29.166Z/04100deab056 |
| 266 采纳原件 | 1–353 | 9975e1cf0d22 | 147/148/2027-01-01T09:02:32.762Z/1aaf4c5036cc |
| 266 采纳原件 | 354–523 | 5367309cb50a | 152/153/2027-01-01T09:02:36.175Z/a3bbf63edad6 |
| 266 采纳原件 | 524–692 | 3c36723d8310 | 157/158/2027-01-01T09:02:39.520Z/f707344fdce8 |
| 266 采纳原件 | 693–734 | 310affe0da24 | 162/163/2027-01-01T09:02:42.979Z/11b369f37637 |
| 266 检查点 | 1–272 | 838ffca83095 | 243/244/2027-01-01T09:05:47.361Z/fe19f9074c2e |
| 267 具名原审 | 1–236 | 4b940db8d037 | 248/249/2027-01-01T09:05:51.088Z/4681e1d9a551 |
| 267 具名原审 | 237–389 | ec1c06866515 | 255/256/2027-01-01T09:05:55.231Z/ddad6a7ca5f7 |
| 267 具名原审 | 390–556 | 2a4497751f28 | 262/263/2027-01-01T09:05:59.235Z/bc38e88c9c79 |
| 267 具名原审 | 557–733 | 12eceed50498 | 267/268/2027-01-01T09:06:02.941Z/42f936b0ec72 |
| 267 具名原审 | 734–801 | 4e814982c054 | 272/273/2027-01-01T09:06:06.098Z/38144f0a873f |
| 267 具名交回 | 1–120 | 25285cf7d491 | 277/278/2027-01-01T09:06:09.126Z/dd0ced929c5d |
| 267 采纳移交 | 1–120 | 25285cf7d491 | 282/283/2027-01-01T09:06:12.324Z/5f702788d3b1 |
| 267 作者 G04 | 1–126 | 359842e6ba5f | 287/288/2027-01-01T09:06:15.363Z/43469940e306 |
| 267 作者停笔 | 1–87 | 3a0f79579c91 | 292/293/2027-01-01T09:06:18.662Z/3af476564298 |

附加技术设计由 X19 依 Owner 授权一次整组交 OpenAI Responses API，实配 gpt-6.2-astra / max。候选 deeb1eb77ec5，收据 da5323e9e7a9。输入 39945、缓存命中 0、缓存写入 39942、输出 23290（含推理 19363）、总计 63235。收据估算 1.331044 美元，实扣未载，本席接口调用零。候选只作技术设计输入。本人核固定 H/C 的声明、两份初始化式与 L605，由各自独立的表分别复算全部十案、十五列、140 对及实访次序。采用两种请求、分量表示、源表达式和十个案例。候选可选样 I-C/W2/M2/M3 每侧 60/42/18/42、A/B 边 108/119。本稿将 M3 换为 M4，使指定样覆盖 B 在首个元数据分量停止且另一路大小仍出值。M3 仍在全量查验。每个定位窗、历史十项、P6 全域与本席双签据实际原件另定。

## 设计者署名

MYOS2-LEAD-002-CODEX-DESIGN-268，实例 01a2d07a-785f-7cc0-b2dd-3479b18edd25，原生轮 01a2d07a-7c35-7423-b641-cd2ee26fd234。客户端 gpt-6.2-astra / max，后台 UNATTESTED。上海实签 2027-01-01T17:20:55.858258+08:00。签前正文五数 81731/513/0/0/61aa091eb750。另次重取 267 六件、作者本人 G04 与停笔、主线 G04、原始独审、实际采纳及 H03/W03/M02/M03 双图样本 144 格、88 有型、56 空、88 事件，A/B 边 118/139。本人原返 557/558/2027-01-01T09:20:36.342Z/e93c3a370b2b，样本 2b599c36de09，证物 fbda68a82e96，规范签/含尾签件 cbb0d73d53ec/729b7b8bf74c。

| P13 | 原生序/物理行/UTC/行签 | 容量 | 当次六数 | 累计六数 |
| --- | --- | --- | --- | --- |
| 最近 | 565/566/2027-01-01T09:20:45.492Z/e639bde8a1c6 | 258400 | 224683/217973/0/383/117/225066 | 10853639/10413508/0/50568/10226/10904207 |
| 单次输入最大 | 163/164/2027-01-01T09:02:42.979Z/4ec04551b408 | 258400 | 250383/233792/0/95/0/250478 | 3229747/2999316/0/4997/1219/3234744 |
