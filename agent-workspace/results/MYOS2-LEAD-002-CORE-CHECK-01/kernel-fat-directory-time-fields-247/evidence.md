---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247
batch: 247
record_type: fat_directory_time_fields_evidence
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
evidence_class: 固定源码、普通值和具名原件
date: '2026-12-27'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/317-kernel-fat-directory-time-fields-contract.md
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/fs/fat32.h
- mykernel/fs/fat/myos_fat32_namei.c
- mykernel/fs/fat/namei_vfat.c
- mykernel/fs/fat/myos_fat32.c
- mykernel/fs/fat/inode.c
- mykernel/include/uapi/linux/types.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- facts-and-boundaries.yaml
- kernel-fat-directory-time-fields-paths.dot
- deferred-findings.yaml
- kernel-fat-directory-time-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds.md
- AD246
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/316-kernel-pcie-ltr-l12-thresholds-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md
- FIRST236 具名留存原件
- FIRST237 具名留存原件
- FIRST238 具名留存原件
- FIRST239 具名留存原件
- FIRST240 具名留存原件
- FIRST241 具名留存原件
- FIRST242 具名留存原件
- FIRST243 具名留存原件
- FIRST244 具名留存原件
- DS244 具名留存原件
- TS244 具名留存原件
- ES244 具名留存原件
- MS244 具名留存原件
- R1 具名留存原件
- R2 具名留存原件
- RET241_1 具名留存原件
- COMPARE241 具名留存原件
- RET241_2 具名留存原件
- R234FIRST 具名留存原件
- ASC242 具名留存原件
- HB242 具名留存原件
- STOP242 具名留存原件
- RET242 具名留存原件
- ADOPTION242 具名留存原件
- READBACK242 具名留存原件
- 具名独审自检原件
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds-paths.dot
- 作者逐门比较
- 作者首笔
- 作者首笔样本
- 作者待证件样本
- 作者主件样本
- 作者证据件样本
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/MANIFEST.md
- 作者清单样本
- mykernel/include/linux/device/pci.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md
- mykernel/drivers/pci/access.c
status: final
open_questions:
- R245-01、R245-03、R246-01 及两个历史 D00 待具名独审。
- 真实输入与父目录对象关系、缓冲区采用和盘面持久性待另行授权取原证。
phase: 2
signed_by: MYOS2-LEAD-002-CODEX-EXEC-107
author_task_id: 01a2b7af-860a-73c1-9329-14e0f02293ca
turn_id: 01a2b7af-959c-7213-9462-6988be66937b
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-27T22:00:27.301896+08:00'
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
preprocessing: NOT_RUN
compilation: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
VM: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
P13:
  native: &id001
    ordinal: 707
    physical: 708
    utc: '2026-12-27T14:00:26.874Z'
    sha256_short12: 52935e1d9927
  last:
  - 445171
  - 444305
  - 0
  - 2737
  - 302
  - 447908
  total:
  - 30572812
  - 30126064
  - 0
  - 79827
  - 10633
  - 30652639
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  context_window: 475000
  peak_input: 445171
  peak_native: *id001
  earliest_observed:
    ordinal: 23
    physical: 24
    utc: '2026-12-27T13:27:53.771Z'
    sha256_short12: 2a82cd753ba8
read_channel: mixed
per_source_actual_use:
  M245:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
    version: 65de55f7a5ef
    five:
    - 65491
    - 73
    - 0
    - 0
    - 0ebcc3ce5b63
    blob: 41c6b2cb81ed
    line_count: 73
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 73
    - 73
    - 66736d828e75
    windows:
    - - 14
      - 16
      - 2fe5a8058034
    - - 22
      - 22
      - 2a60608e9721
    - - 23
      - 23
      - 5cb1c0db20d0
    - - 28
      - 28
      - e072a1bd6d9e
    - - 40
      - 40
      - d0392d405513
    - - 42
      - 42
      - ebbc422e9e32
    - - 73
      - 73
      - 66736d828e75
  D246:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml
    version: ac55374e0122
    five:
    - 7398884
    - 800
    - 0
    - 0
    - 8bf078e0201b
    blob: e42c1a0a24d7
    line_count: 800
    first_line:
    - 1
    - 1
    - 66608d6857a3
    last_line:
    - 800
    - 800
    - 4de11cc58a09
    windows:
    - - 12
      - 12
      - 5ba38ef7250b
    - - 13
      - 13
      - 0ee51607d991
    - - 25
      - 25
      - 8c17d2399222
    - - 46
      - 46
      - 36383bbc2b49
    - - 51
      - 51
      - f1d62e051000
    - - 52
      - 52
      - 42e6ad978f4f
    - - 456
      - 456
      - c6c66364db30
    - - 457
      - 457
      - b5a8331e4684
    - - 458
      - 458
      - 7c832b2cc96a
    - - 459
      - 459
      - d810b2d83b2f
    - - 460
      - 460
      - b424dbc1b966
    - - 461
      - 461
      - af0f7184071a
    - - 462
      - 462
      - e5654b6f1fe3
    - - 463
      - 463
      - 479f900d4949
    - - 464
      - 464
      - 0fccb259f4dc
    - - 465
      - 465
      - 32f3b97c7254
    - - 466
      - 466
      - db420cf62b39
    - - 467
      - 467
      - fefa5e56df0c
    - - 468
      - 468
      - 054532abef22
    - - 469
      - 469
      - f6d855055f12
    - - 470
      - 470
      - 6b67b6501c54
    - - 471
      - 471
      - 057bfbe3e41b
    - - 472
      - 472
      - 901aa86e895a
    - - 473
      - 473
      - 8afda9b3516d
    - - 474
      - 474
      - f98d15aa1243
    - - 475
      - 475
      - 6c135562d0d7
    - - 476
      - 476
      - 642f046bc012
    - - 477
      - 477
      - 4493fb88a5b9
    - - 478
      - 478
      - 0e53d47cbadf
    - - 479
      - 479
      - 7f78229cb7d0
    - - 480
      - 480
      - b7af558c1382
    - - 481
      - 481
      - b091b6487b6a
    - - 482
      - 482
      - 1507bb9f056f
    - - 483
      - 483
      - 3bf631aaf16a
    - - 484
      - 484
      - 40e8ee9ba92e
    - - 485
      - 485
      - f0ddb12ffacf
    - - 486
      - 486
      - 375d9db22c5b
    - - 487
      - 487
      - 318745b2611b
    - - 488
      - 488
      - 092f1c95c0f5
    - - 489
      - 489
      - d86910ec3b82
    - - 490
      - 490
      - 50fc16bd99e1
    - - 491
      - 491
      - 92939683a981
    - - 492
      - 492
      - b537a3898a95
    - - 493
      - 493
      - a449ef7d0afc
    - - 494
      - 494
      - ec59fea69375
    - - 495
      - 495
      - 4e1c3e470f3e
    - - 496
      - 496
      - 47927ff1c7f3
    - - 497
      - 497
      - 82848616693b
    - - 498
      - 498
      - eb5e1a3112ea
    - - 499
      - 499
      - e10f4a769623
    - - 500
      - 500
      - 4e3dad10c6e9
    - - 501
      - 501
      - d25d69e789b9
    - - 502
      - 502
      - 55a99b90b3b9
    - - 503
      - 503
      - eb9a73183758
    - - 504
      - 504
      - 8686466e1011
    - - 505
      - 505
      - e584e8ef1892
    - - 506
      - 506
      - d338f3d0b71c
    - - 507
      - 507
      - b915bdb600af
    - - 508
      - 508
      - '974881829685'
    - - 509
      - 509
      - db1cf623408a
    - - 510
      - 510
      - 50ad2e3164d3
    - - 511
      - 511
      - ff0a3edf2e31
    - - 512
      - 512
      - d30108fdfa74
    - - 513
      - 513
      - da5c653f806e
    - - 514
      - 514
      - b81d8145e556
    - - 515
      - 515
      - f442f5855190
    - - 516
      - 516
      - 0cb832c99cfa
    - - 517
      - 517
      - b91cacc5e7b9
    - - 518
      - 518
      - 11d6a7ef6ea6
    - - 519
      - 519
      - 1107e8badf12
    - - 520
      - 520
      - 42d83f162ea2
    - - 521
      - 521
      - 4ddf09ab958e
    - - 522
      - 522
      - 5d58bffb1786
    - - 523
      - 523
      - 1051acf5acb4
    - - 524
      - 524
      - ffb4ff8cd075
    - - 525
      - 525
      - 1ae7307569c5
    - - 526
      - 526
      - 71d4343a8885
    - - 527
      - 527
      - d239075314e2
    - - 528
      - 528
      - 9a31b2ef9025
    - - 529
      - 529
      - fe7fde5cbc02
    - - 530
      - 530
      - 36903dbfa2d5
    - - 531
      - 531
      - b76173412279
    - - 532
      - 532
      - 4a86533c0b0f
    - - 533
      - 533
      - 39f2e7c515dc
    - - 534
      - 534
      - 965352e17e8e
    - - 535
      - 535
      - 110555322e64
    - - 536
      - 536
      - 36fbb96e153c
    - - 537
      - 537
      - 559ba4409319
    - - 538
      - 538
      - f2a5778f89c9
    - - 539
      - 539
      - 74a0f205d103
    - - 540
      - 540
      - 2ea246367b6f
    - - 541
      - 541
      - a967f848f409
    - - 542
      - 542
      - a901659a6444
    - - 543
      - 543
      - e4cb713a562a
    - - 544
      - 544
      - d1d25bfbd140
    - - 545
      - 545
      - c194764ea4d5
    - - 546
      - 546
      - 76aec5b41cc7
    - - 547
      - 547
      - b92c7bc8ffbf
    - - 548
      - 548
      - 63db03eaf170
    - - 549
      - 549
      - 788822050e90
    - - 550
      - 550
      - 63943455ec98
    - - 551
      - 551
      - 492fae59358b
    - - 552
      - 552
      - 98ffe54522fc
    - - 553
      - 553
      - 9ebdab7ed5e3
    - - 554
      - 554
      - bd178a71ce09
    - - 555
      - 555
      - cfb1bda19e35
    - - 556
      - 556
      - 313b9e9c93f1
    - - 557
      - 557
      - b3c1f8810478
    - - 558
      - 558
      - 3f76296e453b
    - - 559
      - 559
      - 8b60f87d2a8a
    - - 560
      - 560
      - a61bc9aaa0ef
    - - 561
      - 561
      - 02923f3738a2
    - - 562
      - 562
      - e83053e959f1
    - - 563
      - 563
      - a962a46a707a
    - - 564
      - 564
      - eeb8b4605a03
    - - 565
      - 565
      - 6ce89af5718e
    - - 566
      - 566
      - 92db76572d6e
    - - 567
      - 567
      - cbfe48f85c85
    - - 568
      - 568
      - 48d4df09e6e7
    - - 569
      - 569
      - 63bef7246501
    - - 570
      - 570
      - fa146b1a957b
    - - 571
      - 571
      - 9480e8b581e8
    - - 572
      - 572
      - bc04115ea930
    - - 573
      - 573
      - 93568c8535c9
    - - 574
      - 574
      - 2eeb604d7a95
    - - 575
      - 575
      - f2754aa67f09
    - - 576
      - 576
      - 834c78d954bf
    - - 577
      - 577
      - d319ea9ce1dd
    - - 578
      - 578
      - 3a43e02a4915
    - - 579
      - 579
      - b485d6d8132b
    - - 580
      - 580
      - d8593849d4d4
    - - 581
      - 581
      - 3d7e83a5d366
    - - 582
      - 582
      - b93d4b4c3e14
    - - 583
      - 583
      - 9f6d7ccb428d
    - - 584
      - 584
      - 7866cc9a87b1
    - - 585
      - 585
      - 826c6f15b1a7
    - - 586
      - 586
      - 914e62a2ab13
    - - 587
      - 587
      - 9a649632e535
    - - 588
      - 588
      - ae4116fcb828
    - - 589
      - 589
      - a8ab1c72dcce
    - - 590
      - 590
      - 6ca7847a0f9b
    - - 591
      - 591
      - d5c5658a874a
    - - 592
      - 592
      - f37841dbaa67
    - - 593
      - 593
      - 79bc72fa5786
  E246:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/evidence.md
    version: ac55374e0122
    five:
    - 153247
    - 281
    - 0
    - 65
    - 2f223c2508be
    blob: 43be33a2e5b4
    line_count: 281
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 281
    - 281
    - 1a4e5c188048
    windows:
    - - 26
      - 26
      - e978e0207462
    - - 40
      - 40
      - 3c1233669adb
    - - 45
      - 45
      - 4447d525fc91
    - - 54
      - 54
      - 123c260143e0
    - - 58
      - 58
      - a54f6e1c7f75
    - - 59
      - 59
      - e3e10577698f
    - - 60
      - 60
      - 26d2f387903d
    - - 61
      - 61
      - 4b4476e4c61e
    - - 62
      - 62
      - 7b2b4d9df3bc
    - - 63
      - 63
      - 404a985f137b
    - - 64
      - 64
      - 0ef178f871ac
    - - 65
      - 65
      - ddc569af6c3c
    - - 66
      - 66
      - afe3b5c94bc1
    - - 67
      - 67
      - b72396a81a3a
    - - 68
      - 68
      - 7c57aca7f22c
    - - 69
      - 69
      - 42387091c90c
  T246:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds.md
    version: ac55374e0122
    five:
    - 126711
    - 180
    - 0
    - 0
    - 1c3b93a97104
    blob: 87fa63e42861
    line_count: 180
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 180
    - 180
    - 90576ea364e4
    windows:
    - - 26
      - 26
      - fdbdc8916804
    - - 39
      - 39
      - b6add1083f50
    - - 161
      - 161
      - 2373441be61a
  I246:
    embedded_in: AD246
    outer:
    - 90
    - 625
    version: 69bb35cdb2b7
    five:
    - 201454
    - 536
    - 0
    - 0
    - 2929ef5cd2ba
    blob: f7507b5227e3
    line_count: 536
    first_line:
    - 1
    - 1
    - f59d4a2eb00e
    last_line:
    - 536
    - 536
    - a12ed1bc1e6e
    windows:
    - - 173
      - 173
      - a808b68d0805
    - - 175
      - 175
      - dd5177e01647
    - - 189
      - 189
      - 01ba4719c80b
    - - 191
      - 191
      - 01ba4719c80b
    - - 194
      - 194
      - bc610a471189
    - - 198
      - 198
      - 4102f21551a1
    - - 288
      - 288
      - 16d7f8adacae
    - - 289
      - 289
      - ec8ab328d625
    - - 290
      - 290
      - 73f8c9a655a9
    - - 291
      - 291
      - b627be7778c4
    - - 292
      - 292
      - 4db6fa59d69f
    - - 293
      - 293
      - 35530e898900
    - - 294
      - 294
      - 118dd6ff4b4e
    - - 295
      - 295
      - 031cf549f1fc
    - - 296
      - 296
      - 748a5b836570
    - - 297
      - 297
      - f098f8fd0d2a
    - - 298
      - 298
      - 3736d9a4d957
    - - 299
      - 299
      - 11e892585aba
    - - 300
      - 300
      - c8ed449b41b1
    - - 301
      - 301
      - 2f95de034b78
    - - 302
      - 302
      - f04e07dffdb1
    - - 303
      - 303
      - 3673159eb034
    - - 304
      - 304
      - 70ec5888ac8b
    - - 305
      - 305
      - 8f73573769cc
    - - 306
      - 306
      - 174f134a9fcb
    - - 307
      - 307
      - 768e80730a06
    - - 308
      - 308
      - 3a42c08dd827
    - - 309
      - 309
      - 6d7d75a31e33
    - - 310
      - 310
      - 602e75dd9c08
    - - 311
      - 311
      - fd0d70d90c43
    - - 312
      - 312
      - c22f18865d1c
    - - 313
      - 313
      - f6774db5b1d1
    - - 314
      - 314
      - 40a71c96e994
    - - 315
      - 315
      - 98d990d57637
    - - 316
      - 316
      - 255100d53eef
    - - 317
      - 317
      - e7ae69aeb7a7
    - - 318
      - 318
      - 9e062faace2e
    - - 319
      - 319
      - 24bebca1ca6b
    - - 320
      - 320
      - d163ef3c9775
    - - 321
      - 321
      - de2f1d53c939
    - - 322
      - 322
      - 1167f31fed04
    - - 323
      - 323
      - 02f96d649245
    - - 324
      - 324
      - 257b212435b9
    - - 325
      - 325
      - a30ee6b37563
    - - 326
      - 326
      - ea655a30e413
    - - 327
      - 327
      - c52f04b79657
    - - 328
      - 328
      - ed06068fbd80
    - - 329
      - 329
      - 0be71340d35c
    - - 330
      - 330
      - d8748ae7129c
    - - 331
      - 331
      - a7315a694aa1
    - - 332
      - 332
      - f53edddc919a
    - - 333
      - 333
      - a2551e6e9c04
    - - 334
      - 334
      - 565db1e50361
    - - 335
      - 335
      - ab9f2a691b3f
    - - 336
      - 336
      - 6416c94d1091
    - - 337
      - 337
      - 6182396b9585
    - - 338
      - 338
      - e60a66b0d55f
    - - 339
      - 339
      - 1303cbff8cbe
    - - 340
      - 340
      - 1c7e9ebc6518
    - - 341
      - 341
      - 9d8c92e7edf3
    - - 342
      - 342
      - 6150676925dd
    - - 343
      - 343
      - 0cdd86793d64
    - - 344
      - 344
      - 9a89a30196eb
    - - 345
      - 345
      - da659058d032
    - - 346
      - 346
      - d890312dea71
    - - 347
      - 347
      - deb604d3b5cd
    - - 348
      - 348
      - 2106e60c96aa
    - - 349
      - 349
      - 90e6004f0aab
    - - 350
      - 350
      - a7590282c342
    - - 351
      - 351
      - 27047778b158
    - - 352
      - 352
      - 2d9f776ed510
    - - 353
      - 353
      - 0971a36bede4
    - - 354
      - 354
      - 577f95b00e6a
    - - 355
      - 355
      - 9e00ce74e181
    - - 356
      - 356
      - a072f541a2e8
    - - 414
      - 414
      - 1acb076c46cd
    - - 415
      - 415
      - 9f3446d751dc
    - - 416
      - 416
      - 6333de74572f
    - - 418
      - 418
      - d201e09af4f3
    - - 419
      - 419
      - c64beb9915ce
    - - 420
      - 420
      - c8fe5e70ea1a
    - - 422
      - 422
      - 7bf9d0dd2c0e
    - - 423
      - 423
      - 737af78dce12
    - - 425
      - 425
      - d96e77daa82c
    - - 426
      - 426
      - d653610e210d
    - - 427
      - 427
      - 2aafdae858b3
    - - 429
      - 429
      - c574b87a1e36
    - - 430
      - 430
      - efa99863a84c
    - - 431
      - 431
      - f0dbb43c6c77
    - - 433
      - 433
      - ebe00b1e9f8c
    - - 434
      - 434
      - cdc79b8c4342
    - - 435
      - 435
      - 6238ff77de2c
    - - 437
      - 437
      - c4e189d99599
    - - 438
      - 438
      - 2976ccbad255
    - - 439
      - 439
      - 79e5a001e662
    - - 441
      - 441
      - a28e3e5f185b
    - - 442
      - 442
      - f3e86c65c76b
    - - 444
      - 444
      - 3ef3621e414c
    - - 445
      - 445
      - 0abfb35f7375
    - - 446
      - 446
      - 168d109bd869
    - - 447
      - 447
      - 473c4c226e6e
    - - 449
      - 449
      - 42ace5cf0617
    - - 450
      - 450
      - 355c3303514a
    - - 452
      - 452
      - 60fe4401a00f
    - - 453
      - 453
      - c28c5d48c606
    - - 454
      - 454
      - d68beb13133c
    - - 456
      - 456
      - 6e5acc3fde8e
    - - 457
      - 457
      - 8489a45dc487
    - - 458
      - 458
      - a828c4e9541b
    - - 460
      - 460
      - 903dabafc24e
    - - 461
      - 461
      - 71c95864bffb
    - - 462
      - 462
      - bbba42233b40
    - - 464
      - 464
      - aaabd89a0112
    - - 465
      - 465
      - 59561feeff0b
    - - 466
      - 466
      - 7768883f01fe
    - - 468
      - 468
      - 49af400f0ee6
    - - 469
      - 469
      - e551a2897c50
    - - 471
      - 471
      - 4d34fca6a85b
    - - 473
      - 473
      - 485ba123d634
    - - 475
      - 475
      - c3347930df82
    - - 477
      - 477
      - 8bf0f8ad5bbd
    - - 479
      - 479
      - b884caff8727
    - - 480
      - 480
      - 627677698b9c
    - - 482
      - 482
      - f4df26fb5b54
    - - 484
      - 484
      - 91a1124f4bc2
    - - 485
      - 485
      - 8f72c11e4f2c
    - - 486
      - 486
      - 81100a564117
    - - 488
      - 488
      - dbc900072fdd
    - - 490
      - 490
      - baea6008abc8
    - - 492
      - 492
      - f13b44a69cee
    - - 494
      - 494
      - 06925f775413
    - - 495
      - 495
      - 028607600176
    - - 497
      - 497
      - f47ca39c2bdd
    - - 499
      - 499
      - cfc76f5d8f18
    - - 502
      - 502
      - f0085ee75b8e
    - - 504
      - 504
      - ced7628dac70
    - - 505
      - 505
      - fefa9b10f9e7
    - - 508
      - 508
      - 37295016a5fd
    - - 509
      - 509
      - 3563b609cef4
    - - 512
      - 512
      - a6db995c0d4f
    - - 513
      - 513
      - f96bfac0689a
    - - 515
      - 515
      - 908ea5c4f3f3
    - - 517
      - 517
      - 44320deb8c24
    - - 519
      - 519
      - 3c4fbaa38b96
  OR173:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
    version: 9f88faad1f52
    five:
    - 30736
    - 287
    - 0
    - 0
    - 99f271467166
    blob: a4396779acd4
    line_count: 287
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 287
    - 287
    - 2a547796978b
    windows:
    - - 1
      - 54
      - dc94002c5022
    - - 55
      - 287
      - 166997edb0d8
    - - 56
      - 56
      - dff9467af756
    - - 63
      - 63
      - 1e3d9e59ddfd
    - - 244
      - 244
      - 6708e689d57f
    - - 244
      - 246
      - 6dbe76ac132d
    - - 287
      - 287
      - 2a547796978b
  C316:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/316-kernel-pcie-ltr-l12-thresholds-contract.md
    version: 05c34fc66ec7
    five:
    - 73801
    - 519
    - 0
    - 0
    - e1fca76a46c2
    blob: b4672517b768
    line_count: 519
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 519
    - 519
    - c0be1756cc2b
    windows:
    - - 227
      - 227
      - 3d3142e666ef
    - - 228
      - 228
      - d2081acd9ad2
    - - 229
      - 229
      - 2ed11cb6e290
    - - 230
      - 230
      - 582e8dba7e57
    - - 231
      - 231
      - e59b1d5845b5
    - - 232
      - 232
      - 489df51ae30b
    - - 233
      - 233
      - e2b6d34c1b0d
    - - 234
      - 234
      - 6199de892ec6
    - - 235
      - 235
      - fc88f2de9481
    - - 236
      - 236
      - 875a057a42fe
    - - 237
      - 237
      - f251b95fba8d
    - - 238
      - 238
      - e2b8f9ce00d0
    - - 239
      - 239
      - 41b86b9daf60
    - - 240
      - 240
      - df358742facf
    - - 241
      - 241
      - df9c80b2875d
    - - 242
      - 242
      - d635f6292904
    - - 243
      - 243
      - bc7a84666964
    - - 244
      - 244
      - f17b48c06987
    - - 245
      - 245
      - 68dae22d9e72
    - - 246
      - 246
      - f2f6564a263f
    - - 247
      - 247
      - 91fb084309e7
    - - 248
      - 248
      - 8d0060a23ef4
    - - 249
      - 249
      - 7576e5a6066b
    - - 250
      - 250
      - 87eba0e2de82
    - - 251
      - 251
      - 79a1fe8d01de
    - - 252
      - 252
      - a33a162f6953
    - - 253
      - 253
      - 8c606a9b0dbf
    - - 254
      - 254
      - 957aed0109a3
    - - 255
      - 255
      - 170c52785c4e
    - - 256
      - 256
      - 0c6b7b54de4b
    - - 257
      - 257
      - 6c5592cf8487
    - - 258
      - 258
      - 28fed85b4999
    - - 259
      - 259
      - 5c04b290824b
    - - 260
      - 260
      - b7d5e5644786
    - - 261
      - 261
      - e25fdc58e030
    - - 262
      - 262
      - a9bd09944606
    - - 263
      - 263
      - 24c7e36e768f
    - - 264
      - 264
      - ed676779bcae
    - - 265
      - 265
      - 673f8d6cb58e
    - - 266
      - 266
      - 3ad93fceff70
    - - 267
      - 267
      - d76d6ad5a00e
    - - 268
      - 268
      - 30f5373874a1
    - - 269
      - 269
      - 6932a18e2359
    - - 270
      - 270
      - 0ca1d7242f36
    - - 271
      - 271
      - 9a3df51d5872
    - - 272
      - 272
      - 6175323fbb8a
    - - 273
      - 273
      - bb649d8b3803
    - - 274
      - 274
      - a52dfc8237b7
    - - 275
      - 275
      - c879b2e6ccfd
    - - 276
      - 276
      - 3ec57c320048
    - - 277
      - 277
      - 9eee4814b061
    - - 278
      - 278
      - 667983da89e4
    - - 279
      - 279
      - aa14cf578161
    - - 280
      - 280
      - 6f48a6cc4097
    - - 281
      - 281
      - 1ab8d9a701df
    - - 282
      - 282
      - 08c1448ba2bd
    - - 283
      - 283
      - a18776a49865
    - - 284
      - 284
      - 9a94a479a78c
    - - 285
      - 285
      - f87b43bbf50e
    - - 286
      - 286
      - ad33e43f7772
    - - 287
      - 287
      - 5db32142a571
    - - 288
      - 288
      - c1915b71335f
    - - 289
      - 289
      - 3f62df7fa8ff
  D245:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml
    version: 65de55f7a5ef
    five:
    - 4357478
    - 617
    - 0
    - 0
    - 7c0c9c2ff009
    blob: 9e9a2d64b995
    line_count: 617
    first_line:
    - 1
    - 1
    - 66608d6857a3
    last_line:
    - 617
    - 617
    - 29e33702e4ad
    windows:
    - - 133
      - 133
      - caa30e1d1cbc
    - - 134
      - 134
      - b508839e9b7b
    - - 135
      - 135
      - c00257cf1d9b
    - - 136
      - 136
      - 6ae1a8f4846d
    - - 137
      - 137
      - 46cd614f9599
    - - 138
      - 138
      - d78b3d764a30
    - - 139
      - 139
      - 04d85ba37753
    - - 140
      - 140
      - f2f02612bfe1
    - - 141
      - 141
      - 2796afff78e2
    - - 142
      - 142
      - 073ceb04b01f
    - - 143
      - 143
      - a069535569a6
    - - 144
      - 144
      - da52dc3b2919
    - - 145
      - 145
      - 32ea62055137
    - - 146
      - 146
      - b8f129449dcf
    - - 147
      - 147
      - 59516bf1cbee
    - - 148
      - 148
      - 23ea2152bb83
    - - 149
      - 149
      - b3fdf2d2e3fd
    - - 150
      - 150
      - 02371026db10
    - - 151
      - 151
      - 05b2c46e6a87
    - - 152
      - 152
      - 767a6b070969
    - - 153
      - 153
      - 8bc44bfe7b82
    - - 154
      - 154
      - 39ef2dd28130
    - - 155
      - 155
      - 7617782465e4
    - - 156
      - 156
      - addcac1b67d9
    - - 157
      - 157
      - 7387acbb8180
    - - 158
      - 158
      - 2946dc58b250
    - - 159
      - 159
      - 84f8528cec7b
    - - 160
      - 160
      - a709e8f16bf6
    - - 161
      - 161
      - 5c58c53c6f1f
    - - 162
      - 162
      - 335c2087865b
    - - 163
      - 163
      - 8d95b206c9d0
    - - 164
      - 164
      - c2376ab4df62
    - - 165
      - 165
      - c2e1d23bbbb6
    - - 166
      - 166
      - 76dc24435d99
    - - 167
      - 167
      - 34c6542aa431
    - - 168
      - 168
      - ec738bd6327c
    - - 169
      - 169
      - a7d96053821f
    - - 170
      - 170
      - 2122c5ee5f7b
    - - 171
      - 171
      - 58fffd311451
    - - 172
      - 172
      - 04ae6ed39aca
    - - 173
      - 173
      - aa53cf386dfd
    - - 174
      - 174
      - 5ccc2b6f72d0
    - - 175
      - 175
      - 180e265be634
    - - 176
      - 176
      - 11d6a28d3899
    - - 177
      - 177
      - e65dfcc260f5
    - - 178
      - 178
      - 230fd7c260f9
    - - 179
      - 179
      - 19138e0eea51
    - - 180
      - 180
      - 4f0f60a30242
    - - 181
      - 181
      - 1f4ff153f42a
    - - 182
      - 182
      - ed7e056fe72b
    - - 183
      - 183
      - ed5c55d7d245
    - - 184
      - 184
      - 37721b3e63b8
    - - 185
      - 185
      - 7e089b705125
    - - 186
      - 186
      - 04cb4b0ec003
    - - 187
      - 187
      - 61e0aa0f7686
    - - 188
      - 188
      - d1098905c4af
    - - 189
      - 189
      - 5af376e641a0
    - - 190
      - 190
      - a0020f54452e
    - - 191
      - 191
      - 44f61926a2a4
    - - 192
      - 192
      - 33a1f59a767b
    - - 193
      - 193
      - 8bbd5b889f46
    - - 194
      - 194
      - 28af36e1dfc6
    - - 195
      - 195
      - 4cf0e61142a5
    - - 196
      - 196
      - c12fda2efaa5
    - - 197
      - 197
      - 10f2d20c9ab4
    - - 198
      - 198
      - 57176c85da7b
    - - 199
      - 199
      - 9970085637b8
    - - 200
      - 200
      - ba42f06e38dc
    - - 201
      - 201
      - 4e95f0bb8141
    - - 259
      - 259
      - 102f7315e529
    - - 260
      - 260
      - 43c87fcd0e38
    - - 261
      - 261
      - e826c6d6dc22
    - - 263
      - 263
      - ed8fff373b6a
    - - 264
      - 264
      - e866e07d21fc
    - - 265
      - 265
      - 0b01ec4e6ac9
    - - 267
      - 267
      - d4f59a5836c4
    - - 268
      - 268
      - ce820dd88c66
    - - 270
      - 270
      - f575b2050e87
    - - 271
      - 271
      - febf87aa4d18
    - - 272
      - 272
      - 959dcdd98788
    - - 274
      - 274
      - a0a837c03d35
    - - 275
      - 275
      - 990f28101801
    - - 276
      - 276
      - 755f7c2d3665
    - - 278
      - 278
      - 1a503f19b380
    - - 279
      - 279
      - 26d0eab05091
    - - 280
      - 280
      - 6cc6944c2093
    - - 282
      - 282
      - a50bfbec4be1
    - - 283
      - 283
      - 47f77f63eb55
    - - 284
      - 284
      - 135d45ed20ed
    - - 286
      - 286
      - 7fe8b09f902f
    - - 287
      - 287
      - 6ee76af49872
    - - 289
      - 289
      - d6820b3041a1
    - - 290
      - 290
      - 9feeda80a39f
    - - 291
      - 291
      - b6019a77eb84
    - - 292
      - 292
      - 90e167b1f31f
    - - 294
      - 294
      - ccb4563b9b6e
    - - 295
      - 295
      - 23e4995d61d6
    - - 297
      - 297
      - b463ca2079a5
    - - 298
      - 298
      - 05fd0f6a4ec0
    - - 299
      - 299
      - 828570bad37d
    - - 301
      - 301
      - d46f29b0bf92
    - - 302
      - 302
      - 12e73c25f741
    - - 303
      - 303
      - bd3ebe6aab37
    - - 305
      - 305
      - 68d24c96b662
    - - 306
      - 306
      - f5fa37fcc67a
    - - 307
      - 307
      - 0a4f3e758a56
    - - 309
      - 309
      - 60936ab4adf5
    - - 310
      - 310
      - 602f92ca6620
    - - 311
      - 311
      - bee2c197bb8c
    - - 313
      - 313
      - fd1f28391327
    - - 314
      - 314
      - 1afc6af5505b
    - - 316
      - 316
      - 6ab3af86fdf5
    - - 318
      - 318
      - 44d2a35f5589
    - - 320
      - 320
      - ad02f75c8417
    - - 322
      - 322
      - 591c1aeb5b28
    - - 324
      - 324
      - d047261caf99
    - - 325
      - 325
      - 2446a408022e
    - - 327
      - 327
      - 4e0759761e74
    - - 329
      - 329
      - 37873f386baf
    - - 330
      - 330
      - 05766249affb
    - - 331
      - 331
      - 1a8cde3820f2
    - - 333
      - 333
      - 37695d2ffe3d
    - - 335
      - 335
      - e37fedc250b8
    - - 337
      - 337
      - 183cf8938b80
    - - 339
      - 339
      - beb9cd857d00
    - - 340
      - 340
      - a06697f50397
    - - 342
      - 342
      - cfea64feae98
    - - 344
      - 344
      - 976dc8b8b7c7
    - - 347
      - 347
      - a29ca65ade84
    - - 349
      - 349
      - 0ae92e9b920b
    - - 350
      - 350
      - 661198b1fff1
    - - 353
      - 353
      - 6a367ae51451
    - - 354
      - 354
      - e7d5ff14b9a8
    - - 357
      - 357
      - 9465272bcaeb
    - - 358
      - 358
      - 8a5717f60036
    - - 360
      - 360
      - 2c625dfedb51
    - - 362
      - 362
      - 24cfc09c3f42
    - - 364
      - 364
      - fc157e97c23b
  OR174:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
    version: 1f892c961e2c
    five:
    - 37947
    - 413
    - 0
    - 0
    - 2d037927e598
    blob: 0adca1c82aec
    line_count: 413
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 413
    - 413
    - 14053aa00d42
    windows:
    - - 1
      - 85
      - 5d928f40d2b6
    - - 86
      - 413
      - f953f0327499
    - - 87
      - 87
      - 03f81e50b42f
    - - 94
      - 94
      - bbafab16000b
    - - 222
      - 222
      - 5f498a32391d
    - - 243
      - 243
      - aec66a272b0d
    - - 413
      - 413
      - 14053aa00d42
  OR175:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
    version: a2dbc69c5058
    five:
    - 32604
    - 354
    - 0
    - 0
    - 1dd07f6f2578
    blob: a4b8ad10abdf
    line_count: 354
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 354
    - 354
    - b2ecab96bb19
    windows:
    - - 1
      - 88
      - 4b91a9c83def
    - - 89
      - 354
      - dee71269161b
    - - 90
      - 90
      - 3d42f7fafc5d
    - - 257
      - 257
      - f83df07467eb
    - - 259
      - 259
      - 5b982096b2eb
    - - 354
      - 354
      - b2ecab96bb19
  OR176:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
    version: 1e1ef89a2ac8
    five:
    - 29021
    - 316
    - 0
    - 0
    - 7b714d1d926b
    blob: faa7e197ef6c
    line_count: 316
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 316
    - 316
    - 8034b917bb36
    windows:
    - - 1
      - 88
      - f179f2b90426
    - - 89
      - 316
      - 454de2fd7e12
    - - 97
      - 97
      - c179d6782561
    - - 220
      - 220
      - 0143815deb74
    - - 222
      - 222
      - b20f3387abd8
    - - 308
      - 308
      - 4c2782c21d72
    - - 316
      - 316
      - 8034b917bb36
  OR179:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
    version: ee2b7f4f92fc
    five:
    - 27128
    - 267
    - 0
    - 0
    - ff4eccfe72c5
    blob: 5b9b564cd19d
    line_count: 267
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 267
    - 267
    - 3e6b17149d33
    windows:
    - - 1
      - 87
      - fb2636c59ac4
    - - 88
      - 267
      - ff279f847f44
    - - 101
      - 101
      - 3972d5725a5b
    - - 193
      - 193
      - 27b00f6dd0ab
    - - 195
      - 195
      - 9890ed8282d7
    - - 267
      - 267
      - 3e6b17149d33
  OR181:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
    version: 09e2f34ac907
    five:
    - 27830
    - 295
    - 0
    - 0
    - f552f1cd32bc
    blob: 35ba6a779da5
    line_count: 295
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 295
    - 295
    - 31331478f485
    windows:
    - - 1
      - 87
      - 4a41cafe341b
    - - 88
      - 295
      - f5884e8ee90d
    - - 96
      - 96
      - 0d2e09d3d7d9
    - - 192
      - 192
      - 2644d8b50cdb
    - - 194
      - 194
      - d519e98273f2
    - - 295
      - 295
      - 31331478f485
  OR183:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
    version: bb6bf400ba90
    five:
    - 32484
    - 282
    - 0
    - 0
    - 6ae14a8366e0
    blob: 592bce451de7
    line_count: 282
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 282
    - 282
    - 5bfd99da3482
    windows:
    - - 1
      - 84
      - 954927b4b837
    - - 85
      - 282
      - 53dda0c32d53
    - - 98
      - 98
      - ec7a16233b36
    - - 195
      - 195
      - 74f2e936028d
    - - 195
      - 197
      - 47c4e5449bd0
    - - 282
      - 282
      - 5bfd99da3482
  OR184:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
    version: ac29315d3aa9
    five:
    - 36099
    - 311
    - 0
    - 0
    - 53768d6af8fa
    blob: 241be1c4ed04
    line_count: 311
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 311
    - 311
    - f00c9dcdaac5
    windows:
    - - 1
      - 87
      - 401c8f85d6e1
    - - 88
      - 311
      - b85b924093c5
    - - 101
      - 101
      - f683d107b1b9
    - - 228
      - 228
      - ba8038c65042
    - - 230
      - 230
      - a86447ce40ff
    - - 238
      - 238
      - 309ba8d25122
    - - 240
      - 240
      - e5e9f583c0d8
    - - 311
      - 311
      - f00c9dcdaac5
  OR185:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
    version: 8a9405be31cf
    five:
    - 26236
    - 278
    - 0
    - 0
    - d9548bce1d82
    blob: acac50c0ae36
    line_count: 278
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 278
    - 278
    - 2d5376c481f9
    windows:
    - - 1
      - 86
      - 97bab04fa603
    - - 87
      - 278
      - e9fefa43d774
    - - 100
      - 100
      - 9c3f07314aa0
    - - 262
      - 262
      - 22102fc210b1
    - - 262
      - 264
      - 103667144fc6
    - - 278
      - 278
      - 2d5376c481f9
  OR186:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
    version: 0887d2907f15
    five:
    - 36684
    - 326
    - 0
    - 0
    - 5d121d16803e
    blob: 2da8cfcd5815
    line_count: 326
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 326
    - 326
    - 2cd8fceb5cca
    windows:
    - - 1
      - 87
      - 94af4b07030a
    - - 88
      - 326
      - c561cf431e62
    - - 101
      - 101
      - e0bcc61a8f73
    - - 308
      - 308
      - dd82f4e47f49
    - - 308
      - 310
      - 3828d51bb025
    - - 314
      - 314
      - 40e6dd393a07
    - - 314
      - 316
      - 93f95bc5d0b8
    - - 326
      - 326
      - 2cd8fceb5cca
  OR187:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md
    version: 831878d0be43
    five:
    - 28932
    - 285
    - 0
    - 0
    - f42f2a1dc6b8
    blob: d8acff64ffe7
    line_count: 285
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 285
    - 285
    - 22b14ca9d2d8
    windows:
    - - 1
      - 87
      - 70094acea2f6
    - - 88
      - 285
      - add4ad286260
    - - 94
      - 94
      - e807acaf2327
    - - 191
      - 191
      - 96686a5dffcc
    - - 206
      - 208
      - 0dee064b8889
    - - 285
      - 285
      - 22b14ca9d2d8
  OR188:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md
    version: 476080339aea
    five:
    - 29181
    - 271
    - 0
    - 0
    - 3aaa10cfa317
    blob: a3f3d9e92faf
    line_count: 271
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 271
    - 271
    - 21b879b66c71
    windows:
    - - 1
      - 90
      - 6d37050aec6c
    - - 91
      - 271
      - c2eb61aee662
    - - 97
      - 97
      - c258677fac79
    - - 251
      - 251
      - 340d89fd0581
    - - 255
      - 255
      - 5fbc4cbd9cff
    - - 259
      - 259
      - 399550f4bbdc
    - - 271
      - 271
      - 21b879b66c71
  OR190:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
    version: fd514e880535
    five:
    - 28564
    - 272
    - 0
    - 0
    - a7b09902a249
    blob: 5c9b2e4223ce
    line_count: 272
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 272
    - 272
    - 9dca2792a0f9
    windows:
    - - 1
      - 86
      - fe1fba49905a
    - - 87
      - 272
      - 8a71f009927e
    - - 93
      - 93
      - 8047195a1615
    - - 239
      - 239
      - 35c0d1313273
    - - 243
      - 243
      - ee80a424f084
    - - 247
      - 247
      - 770699ad6b2a
    - - 253
      - 253
      - c6b4ef7aca0f
    - - 272
      - 272
      - 9dca2792a0f9
  OR191:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
    version: 5390b44ae1b7
    five:
    - 34989
    - 277
    - 0
    - 0
    - 8dcfdb09a4ed
    blob: 293a5dd82c8a
    line_count: 277
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 277
    - 277
    - 3b0a40c3390c
    windows:
    - - 1
      - 88
      - 44af25a4e037
    - - 89
      - 277
      - bf5ccb9b97eb
    - - 95
      - 95
      - 4eda9199aff8
    - - 200
      - 200
      - 3c9ca149dc9e
    - - 263
      - 263
      - a8f5ccd426d9
    - - 267
      - 267
      - 1408b3e48fef
    - - 277
      - 277
      - 3b0a40c3390c
  OR192:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
    version: 6187c9b07a86
    five:
    - 34246
    - 283
    - 0
    - 0
    - a64aa6298d20
    blob: a2be7b9cf7eb
    line_count: 283
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 283
    - 283
    - 4a7cd33becda
    windows:
    - - 1
      - 87
      - b251fa0323c2
    - - 88
      - 283
      - 4c038717dc43
    - - 94
      - 94
      - 49b53aa02442
    - - 200
      - 200
      - 55dbd7442a05
    - - 268
      - 268
      - aab82aa92b57
    - - 279
      - 279
      - 06f0c3cdbc7f
    - - 283
      - 283
      - 4a7cd33becda
  OR193:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
    version: 9fd9d54f51f3
    five:
    - 30168
    - 268
    - 0
    - 0
    - e45b0c7f9ca5
    blob: ad3a61f8b018
    line_count: 268
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 268
    - 268
    - 3faaedaa2c6d
    windows:
    - - 1
      - 85
      - 421190623f81
    - - 86
      - 268
      - 0769a9790356
    - - 92
      - 92
      - d733b3cba4af
    - - 191
      - 191
      - 4ed3852841bf
    - - 264
      - 264
      - 6eddc732473b
    - - 268
      - 268
      - 3faaedaa2c6d
  OR194:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
    version: 8ee2bf4e7572
    five:
    - 34389
    - 265
    - 0
    - 0
    - 1b847d51aea8
    blob: 6a34321756c6
    line_count: 265
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 265
    - 265
    - 873efd308737
    windows:
    - - 1
      - 85
      - eda0074b908a
    - - 86
      - 265
      - 21d2e37ea505
    - - 93
      - 93
      - a414193dcbdd
    - - 197
      - 197
      - d3b75fefd6e3
    - - 255
      - 255
      - 0aceca4ee197
    - - 259
      - 259
      - ae2d3adaa11c
    - - 265
      - 265
      - 873efd308737
  OR195:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
    version: caebeb9420c1
    five:
    - 38115
    - 310
    - 0
    - 0
    - 589288f04086
    blob: 38d8dbf8de5a
    line_count: 310
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 310
    - 310
    - 656c67717d43
    windows:
    - - 1
      - 86
      - b925475a32bb
    - - 87
      - 310
      - 8a29c2de3e27
    - - 94
      - 94
      - 434063477a03
    - - 183
      - 183
      - 971a9920fc0a
    - - 184
      - 184
      - f0b8c80d40de
    - - 202
      - 202
      - fda702646282
    - - 294
      - 294
      - c619a0a8b31a
    - - 306
      - 306
      - 4eea4d1e264f
    - - 310
      - 310
      - 656c67717d43
  OR196:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
    version: 5b549d906a7a
    five:
    - 39623
    - 319
    - 0
    - 0
    - 4e2d62127368
    blob: 8c744286ab5f
    line_count: 319
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 319
    - 319
    - 340292cf5f79
    windows:
    - - 1
      - 87
      - d4a6adb7f618
    - - 88
      - 319
      - 480d6a22d0da
    - - 95
      - 95
      - 3f1d6b90e0fb
    - - 182
      - 182
      - 81608a1affa2
    - - 183
      - 183
      - 724e06683400
    - - 184
      - 184
      - dfef80870240
    - - 289
      - 289
      - 7a151b149eee
    - - 313
      - 313
      - 5f0f6d86a26b
    - - 315
      - 315
      - 8534fba0b001
    - - 319
      - 319
      - 340292cf5f79
  OR197:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md
    version: dcf12cf07ceb
    five:
    - 32813
    - 240
    - 0
    - 0
    - 844a9f031de7
    blob: 7ed0cf7a9c5f
    line_count: 240
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 240
    - 240
    - 40ad56cc8ceb
    windows:
    - - 1
      - 90
      - f63bbd8fac92
    - - 91
      - 240
      - f5bc8b5821d8
    - - 97
      - 97
      - d3705f892be8
    - - 173
      - 173
      - 623074807bc2
    - - 174
      - 174
      - b2122e97c176
    - - 175
      - 175
      - b720cd1fc66c
    - - 176
      - 176
      - b9fdddd9c64a
    - - 177
      - 177
      - 7482f4b70f07
    - - 193
      - 193
      - 3acf1ddc57b6
    - - 228
      - 228
      - b02dc2a4692c
    - - 230
      - 230
      - 9828cfdc55eb
    - - 232
      - 232
      - 4e27f3507e26
    - - 234
      - 234
      - 446f578ce899
    - - 236
      - 236
      - e3d3042929af
    - - 240
      - 240
      - 40ad56cc8ceb
  OR198:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md
    version: 5777d7682374
    five:
    - 34505
    - 276
    - 0
    - 0
    - 699d84687090
    blob: 18f5b80a8c95
    line_count: 276
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 276
    - 276
    - d9b93e67ea72
    windows:
    - - 1
      - 91
      - 239e53a4ff9a
    - - 92
      - 276
      - 9e7147d8928e
    - - 98
      - 98
      - 1b0bc2961187
    - - 136
      - 136
      - 83739dedeebe
    - - 137
      - 137
      - d97c7b88bea0
    - - 138
      - 138
      - c0a61107992b
    - - 139
      - 139
      - c5f4dd7473aa
    - - 266
      - 266
      - 5fc3247752f4
    - - 268
      - 268
      - 556d6ecfc2ee
    - - 270
      - 270
      - 962c9803f48a
    - - 272
      - 272
      - 368d6258130e
    - - 276
      - 276
      - d9b93e67ea72
  OR199:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md
    version: 42ee771ca3c9
    five:
    - 36974
    - 261
    - 0
    - 0
    - dc14274d3983
    blob: c3d3ef903e06
    line_count: 261
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 261
    - 261
    - ebaf6bc75761
    windows:
    - - 1
      - 91
      - 79d8e6e74f81
    - - 92
      - 261
      - ca42d132c2fd
    - - 98
      - 98
      - f5ce80ecf8fb
    - - 136
      - 136
      - c64913321c1e
    - - 137
      - 137
      - 22e368408737
    - - 138
      - 138
      - 4343548b2427
    - - 139
      - 139
      - a1d130891aca
    - - 140
      - 140
      - 7fd6ba58db07
    - - 187
      - 187
      - f08dedd0eeea
    - - 247
      - 247
      - be0f57610416
    - - 251
      - 251
      - 19fc0df4c88a
    - - 253
      - 253
      - 4bedbf211227
    - - 255
      - 255
      - d36c5c539f34
    - - 257
      - 257
      - 4a9f6234642b
    - - 259
      - 259
      - c384d04ec58e
    - - 261
      - 261
      - ebaf6bc75761
  OR200:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md
    version: d2e3f4811b40
    five:
    - 30060
    - 241
    - 0
    - 0
    - 6690f2d0078e
    blob: 9371b610718c
    line_count: 241
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 241
    - 241
    - 30038388e512
    windows:
    - - 1
      - 91
      - 150d68f6f44c
    - - 92
      - 241
      - 44b52e167054
    - - 98
      - 98
      - f514536f60c9
    - - 138
      - 138
      - fd149786d0aa
    - - 139
      - 139
      - f6847ec59796
    - - 140
      - 140
      - 2f662d66c765
    - - 141
      - 141
      - 0a3003decf0f
    - - 223
      - 223
      - 7cf59044b081
    - - 233
      - 233
      - d9d6df141e07
    - - 235
      - 235
      - 705bfad82f4c
    - - 237
      - 237
      - 63295df35f57
    - - 239
      - 239
      - f7e70c22ec6f
    - - 241
      - 241
      - 30038388e512
  OR201:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md
    version: 17cb6029fc54
    five:
    - 36767
    - 257
    - 0
    - 0
    - dfb6d3732ffb
    blob: 6be8f1f700b3
    line_count: 257
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 257
    - 257
    - cfc2c26da74e
    windows:
    - - 1
      - 91
      - f24e83432659
    - - 92
      - 257
      - a57734828cdd
    - - 98
      - 98
      - 65cdb06b9173
    - - 162
      - 162
      - 3a52510fce96
    - - 231
      - 231
      - 57aae903829b
    - - 232
      - 232
      - d7aacfdbccdd
    - - 233
      - 233
      - e875bbd4dd30
    - - 234
      - 234
      - 79b10483344c
    - - 235
      - 235
      - be9e03c2b5d6
    - - 257
      - 257
      - cfc2c26da74e
  OR202:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md
    version: 76ec37945991
    five:
    - 41035
    - 285
    - 0
    - 0
    - e629b6ee3c5d
    blob: ef0476943f59
    line_count: 285
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 285
    - 285
    - 8acf2a6372a0
    windows:
    - - 1
      - 90
      - 73142f49f12a
    - - 91
      - 285
      - 901fc5f289b5
    - - 97
      - 97
      - 740dc77e6c6b
    - - 264
      - 264
      - 4b134f3834d2
    - - 265
      - 265
      - 6af74244276b
    - - 266
      - 266
      - e04a468f53a0
    - - 285
      - 285
      - 8acf2a6372a0
  OR203:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md
    version: 966254729c45
    five:
    - 45260
    - 273
    - 0
    - 0
    - 3f312ed175c3
    blob: 011774eefa07
    line_count: 273
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 273
    - 273
    - a1b9cfeac7a4
    windows:
    - - 1
      - 94
      - 5028cf4909c1
    - - 95
      - 273
      - faa0515f82b9
    - - 101
      - 101
      - e5de12bd7b67
    - - 265
      - 265
      - b33eaca2c8a9
    - - 266
      - 266
      - cb4debd6c601
    - - 267
      - 267
      - af2795739b19
    - - 268
      - 268
      - 67becfce931b
    - - 269
      - 269
      - a67025239f9b
    - - 273
      - 273
      - a1b9cfeac7a4
  OR204:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
    version: 53e9f690119e
    five:
    - 44838
    - 395
    - 0
    - 0
    - e4804767d7a2
    blob: c3b0f8cdbf09
    line_count: 395
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 395
    - 395
    - 1e00c1cbc889
    windows:
    - - 1
      - 88
      - fcf54a90be74
    - - 89
      - 395
      - f998758c71dc
    - - 96
      - 96
      - e1a553246056
    - - 207
      - 207
      - c90f6cc0bd63
    - - 223
      - 223
      - e249c27e4fe6
    - - 395
      - 395
      - 1e00c1cbc889
  OR205:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
    version: ab7c231e3cc5
    five:
    - 49339
    - 494
    - 0
    - 0
    - 8a90d44d82a4
    blob: 3c65bd5eecca
    line_count: 494
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 494
    - 494
    - 8d666c000e53
    windows:
    - - 1
      - 86
      - 7141e03ccdf6
    - - 87
      - 494
      - 3536dbbc42e1
    - - 94
      - 94
      - e23427560464
    - - 174
      - 174
      - 129f1414d6d6
    - - 285
      - 285
      - fc8014fa84b9
    - - 303
      - 303
      - 5066e4cd8fba
    - - 341
      - 341
      - 7316ae793714
    - - 494
      - 494
      - 8d666c000e53
  OR207:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
    version: f29e226b2445
    five:
    - 38266
    - 408
    - 0
    - 0
    - cee02cbdfbc7
    blob: 3056d3feb7d0
    line_count: 408
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 408
    - 408
    - 97e998753a23
    windows:
    - - 1
      - 86
      - 74b6666265d9
    - - 87
      - 408
      - 643094b06afe
    - - 95
      - 95
      - 3ee30a3d255a
    - - 161
      - 161
      - 3bfd5f5acb41
    - - 165
      - 165
      - 01ddc03e3429
    - - 169
      - 169
      - d92700f9962d
    - - 266
      - 266
      - a53f82ead219
    - - 408
      - 408
      - 97e998753a23
  OR208:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md
    version: e3dbed8061ab
    five:
    - 54606
    - 484
    - 0
    - 0
    - a23cde6b624c
    blob: dea239f9cca0
    line_count: 484
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 484
    - 484
    - a3b63fcfcef3
    windows:
    - - 1
      - 89
      - 39b9a0e1edf6
    - - 90
      - 484
      - 25fe0e8a833b
    - - 98
      - 98
      - 8a823dc01e83
    - - 157
      - 157
      - 532112340cfe
    - - 318
      - 318
      - d05ef54bc05c
    - - 322
      - 322
      - ca807cc7ce1c
    - - 326
      - 326
      - 7992ece20ab8
    - - 484
      - 484
      - a3b63fcfcef3
  OR209:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md
    version: c851c1021562
    five:
    - 50092
    - 498
    - 0
    - 0
    - 2110fc9c618d
    blob: 79ffcaaee10b
    line_count: 498
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 498
    - 498
    - f607d20d32a5
    windows:
    - - 1
      - 88
      - 9d92a1d06353
    - - 89
      - 498
      - 1821dd9c383f
    - - 97
      - 97
      - 631b304febdf
    - - 299
      - 299
      - 92561c08ad87
    - - 301
      - 301
      - 05bd903c103f
    - - 303
      - 303
      - 76154929a59a
    - - 307
      - 307
      - bfb83861a1dd
    - - 498
      - 498
      - f607d20d32a5
  OR210:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
    version: 5e5f8bf45a27
    five:
    - 58267
    - 498
    - 0
    - 0
    - cc288591642e
    blob: ebb1b27b39db
    line_count: 498
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 498
    - 498
    - 867296ee2a8b
    windows:
    - - 1
      - 89
      - e76df4daa103
    - - 90
      - 498
      - 9e7c827d35ab
    - - 98
      - 98
      - 6880f8ee14ea
    - - 297
      - 297
      - 62100499cb14
    - - 299
      - 299
      - 19066db19e7c
    - - 301
      - 301
      - bc979a4145b3
    - - 303
      - 303
      - 492b4f374e4a
    - - 305
      - 305
      - 82257232c17f
    - - 307
      - 307
      - 7cb94ea2b546
    - - 498
      - 498
      - 867296ee2a8b
  OR211:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
    version: 435d601a7cec
    five:
    - 62364
    - 447
    - 0
    - 0
    - 830506b93c13
    blob: e4ba0b1ba871
    line_count: 447
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 447
    - 447
    - 60e6073c842a
    windows:
    - - 1
      - 91
      - e0977ccac800
    - - 92
      - 447
      - 71fd23fdcca5
    - - 100
      - 100
      - 58327b2750b3
    - - 167
      - 167
      - 001730035964
    - - 169
      - 169
      - 86d6fad42ff2
    - - 258
      - 258
      - a94f7b55a98a
    - - 260
      - 260
      - c0c734d9cc1e
    - - 262
      - 262
      - 1c7c6fb34f9a
    - - 266
      - 266
      - e889ad3f8d62
    - - 447
      - 447
      - 60e6073c842a
  OR212:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md
    version: c65c97b5e1a8
    five:
    - 69325
    - 479
    - 0
    - 0
    - 39e48f098e2b
    blob: 4a910f0ea337
    line_count: 479
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 479
    - 479
    - f88535bcf92d
    windows:
    - - 1
      - 93
      - 80710342c4d5
    - - 94
      - 479
      - 9d4655d36cee
    - - 102
      - 102
      - eff19b767fa0
    - - 171
      - 171
      - 02e2943c1ee6
    - - 272
      - 272
      - 5e7eb91df8b1
    - - 287
      - 287
      - 7a8082bfae7c
    - - 291
      - 291
      - c977d8e5341c
    - - 479
      - 479
      - f88535bcf92d
  OR213:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md
    version: 00e629e46a3a
    five:
    - 52911
    - 433
    - 0
    - 0
    - 8527c1edda2a
    blob: e1447e2002b2
    line_count: 433
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 433
    - 433
    - 0b053e48baae
    windows:
    - - 1
      - 94
      - 225ccd288cff
    - - 95
      - 433
      - ca7d5728b991
    - - 103
      - 103
      - 8e1a2d789bb8
    - - 174
      - 174
      - 3cfcd362acd7
    - - 264
      - 264
      - 2a996c00091b
    - - 266
      - 266
      - 49438d40a6d0
    - - 268
      - 268
      - 28e11067c637
    - - 433
      - 433
      - 0b053e48baae
  OR214:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md
    version: 37b5348b63c1
    five:
    - 50279
    - 430
    - 0
    - 0
    - 1048e946d243
    blob: 31535ef4d036
    line_count: 430
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 430
    - 430
    - 831b27e90909
    windows:
    - - 1
      - 91
      - c4b6cecd76c7
    - - 92
      - 430
      - d3e6b8bd40ba
    - - 100
      - 100
      - d3e088617376
    - - 173
      - 173
      - f073d3bca978
    - - 262
      - 262
      - 1b30894f23d3
    - - 264
      - 264
      - 0835db67c110
    - - 430
      - 430
      - 831b27e90909
  OR215:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md
    version: 10d0cab62e60
    five:
    - 53787
    - 493
    - 0
    - 0
    - 6157cb915525
    blob: 270de851754f
    line_count: 493
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 493
    - 493
    - f5d13492ba92
    windows:
    - - 1
      - 94
      - 673f7adf3bc3
    - - 95
      - 493
      - f32bd6017059
    - - 103
      - 103
      - 57a49a018288
    - - 170
      - 170
      - e1cb3e1afd2c
    - - 301
      - 301
      - f3d70f07312c
    - - 303
      - 303
      - ca5c342c28a8
    - - 305
      - 305
      - df738465767f
    - - 307
      - 307
      - 036e46a32931
    - - 493
      - 493
      - f5d13492ba92
  OR216:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
    version: fb4ade2a42e6
    five:
    - 42797
    - 477
    - 0
    - 0
    - 4a9b0044ed38
    blob: 5d0b2f18055f
    line_count: 477
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 477
    - 477
    - 8ba3fb029ff1
    windows:
    - - 1
      - 92
      - c2450b47581a
    - - 93
      - 477
      - 3a80aea1dbf5
    - - 101
      - 101
      - 8cd4fdbd0201
    - - 158
      - 158
      - 31e1eb0d5b57
    - - 159
      - 159
      - 55b1cb8e3719
    - - 280
      - 280
      - 1e7a30c90db5
    - - 282
      - 282
      - b2f2c7ebb4de
    - - 477
      - 477
      - 8ba3fb029ff1
  OR217:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
    version: 9f65da6ac127
    five:
    - 45670
    - 470
    - 0
    - 0
    - da68b0cb4214
    blob: 9121304edeb8
    line_count: 470
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 470
    - 470
    - a30828a307cc
    windows:
    - - 1
      - 91
      - f39a61be9140
    - - 92
      - 470
      - e323736c187a
    - - 100
      - 100
      - 7e016b4c3002
    - - 185
      - 185
      - 8d5890c7c544
    - - 272
      - 272
      - 29fee60cecc9
    - - 274
      - 274
      - d5f59ce6774b
    - - 276
      - 276
      - 103cf0d73b21
    - - 470
      - 470
      - a30828a307cc
  OR218:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
    version: 4efb1ded810c
    five:
    - 46482
    - 496
    - 0
    - 0
    - b7edced5fecf
    blob: 436d056b89aa
    line_count: 496
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 496
    - 496
    - eb031003a0d9
    windows:
    - - 1
      - 90
      - 0a9b3dccace1
    - - 91
      - 496
      - f5b4c63283e7
    - - 99
      - 99
      - 11d5fbd03ad3
    - - 293
      - 293
      - 6a3115fd872f
    - - 297
      - 297
      - 9ef82aeeafc4
    - - 299
      - 299
      - cfd32a3ebf4c
    - - 496
      - 496
      - eb031003a0d9
  OR219:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
    version: 4b8a76aaa23b
    five:
    - 51617
    - 432
    - 0
    - 0
    - a7a79ac7fb59
    blob: f2c41e3637b9
    line_count: 432
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 432
    - 432
    - 5b574924bdc6
    windows:
    - - 1
      - 90
      - bf84ec855e8d
    - - 91
      - 432
      - 656f7706c54e
    - - 98
      - 98
      - 01b53831d873
    - - 99
      - 99
      - 25396b5a9800
    - - 161
      - 161
      - b9f18ce24761
    - - 238
      - 238
      - f6c6ad8a273f
    - - 240
      - 240
      - b02fcf1d181e
    - - 242
      - 242
      - 421ece9462c8
    - - 432
      - 432
      - 5b574924bdc6
  OR220:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md
    version: 0de5284423b3
    five:
    - 60123
    - 557
    - 0
    - 0
    - 8367dae23244
    blob: 64be0b268f72
    line_count: 557
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 557
    - 557
    - b16489ed874c
    windows:
    - - 1
      - 90
      - e5cf392d7126
    - - 91
      - 557
      - 04db3f37d1dc
    - - 98
      - 98
      - 5b529eed450c
    - - 99
      - 99
      - 0fa0284ffde7
    - - 256
      - 256
      - e044ee5b6bb2
    - - 347
      - 347
      - 67516b299f9a
    - - 349
      - 349
      - 7b1b5b105f54
    - - 351
      - 351
      - cc207fb15896
    - - 557
      - 557
      - b16489ed874c
  OR221:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md
    version: 2fd93f4a9be7
    five:
    - 80930
    - 562
    - 0
    - 0
    - e645cd2bb246
    blob: 263cbabaad1c
    line_count: 562
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 562
    - 562
    - 47544d5e6d73
    windows:
    - - 1
      - 90
      - bfee3e5fb6a6
    - - 91
      - 562
      - 6f5976eb51bf
    - - 98
      - 98
      - 9223a6e949ca
    - - 99
      - 99
      - 89772de74f31
    - - 239
      - 239
      - e6ac3e492435
    - - 338
      - 338
      - 54e4a67a5d8b
    - - 344
      - 344
      - 1d77cc601441
    - - 562
      - 562
      - 47544d5e6d73
  OR222:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md
    version: d5076b113920
    five:
    - 125652
    - 738
    - 0
    - 0
    - 2d680b93b7bb
    blob: be1000e11558
    line_count: 738
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 738
    - 738
    - 14905e338469
    windows:
    - - 1
      - 86
      - 1813f95de329
    - - 87
      - 738
      - 2a33ce521b1c
    - - 94
      - 94
      - 7de244e4911a
    - - 95
      - 95
      - d9185ec5ae5e
    - - 237
      - 237
      - 461c83fc62bc
    - - 237
      - 239
      - da571303de76
    - - 312
      - 312
      - 7fc3f96e585e
    - - 738
      - 738
      - 14905e338469
  OR223:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md
    version: 030112e58c5a
    five:
    - 139816
    - 747
    - 0
    - 0
    - 634155be48f0
    blob: 5e9a02bd6940
    line_count: 747
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 747
    - 747
    - 4f71a7882651
    windows:
    - - 1
      - 85
      - d756304d0654
    - - 86
      - 747
      - 66d7db4ed521
    - - 94
      - 94
      - 7013db056d79
    - - 131
      - 131
      - 76ad4acbca60
    - - 235
      - 235
      - 01ac9dea09d4
    - - 235
      - 237
      - 3238be2c1c4a
    - - 312
      - 312
      - ef34153fd3d1
    - - 747
      - 747
      - 4f71a7882651
  OR224:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md
    version: f7e839029ad0
    five:
    - 108295
    - 790
    - 0
    - 0
    - a47587bce2f0
    blob: 720915410e09
    line_count: 790
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 790
    - 790
    - a8f1f213ebec
    windows:
    - - 1
      - 85
      - d85952e47b9f
    - - 86
      - 790
      - ad0304d79eaf
    - - 94
      - 94
      - ddb53530db0a
    - - 129
      - 129
      - cdabd7f3b3b3
    - - 316
      - 316
      - aaef8157cfc4
    - - 790
      - 790
      - a8f1f213ebec
  OR225:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md
    version: 189fa8eb9d48
    five:
    - 115277
    - 763
    - 0
    - 0
    - bd0f20c8d539
    blob: 5e72aa415134
    line_count: 763
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 763
    - 763
    - 11fb54909172
    windows:
    - - 1
      - 84
      - afd6ffe58c2d
    - - 85
      - 763
      - 860d2d1093a2
    - - 93
      - 93
      - c2990be61a87
    - - 130
      - 130
      - 1c974034cf49
    - - 327
      - 327
      - c6d0fe0b0893
    - - 327
      - 329
      - 44f789e363f7
    - - 356
      - 356
      - fe7e0652cb43
    - - 763
      - 763
      - 11fb54909172
  OR226:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md
    version: f136ed264db4
    five:
    - 99768
    - 772
    - 0
    - 0
    - eadfdf86a37e
    blob: c1926bb0d6ab
    line_count: 772
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 772
    - 772
    - e41921add542
    windows:
    - - 1
      - 87
      - b4c2e21b53de
    - - 88
      - 772
      - d5b0b7eaff65
    - - 96
      - 96
      - 731c308ed7ad
    - - 131
      - 131
      - 4f531ce44809
    - - 272
      - 272
      - 0e179ef0052e
    - - 315
      - 315
      - bb8cf887cee8
    - - 325
      - 325
      - 143b8f31d06b
    - - 335
      - 335
      - 83f7d7486c76
    - - 772
      - 772
      - e41921add542
  OR227:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md
    version: 9f45df56fa73
    five:
    - 116733
    - 765
    - 0
    - 0
    - 523d7c2a97a5
    blob: be16a45c9bb1
    line_count: 765
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 765
    - 765
    - 3b412a4eab3a
    windows:
    - - 1
      - 85
      - 0962d3b3d2d9
    - - 86
      - 765
      - b82777a8f338
    - - 94
      - 94
      - 287106c25aa2
    - - 277
      - 286
      - f13018491258
    - - 286
      - 286
      - abc5f09a9170
    - - 765
      - 765
      - 3b412a4eab3a
  OR228:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md
    version: 4ebd588472de
    five:
    - 120484
    - 868
    - 0
    - 0
    - 72cf842b7267
    blob: 06d5971f2012
    line_count: 868
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 868
    - 868
    - 19849ea51747
    windows:
    - - 1
      - 88
      - 7bf724e4eadc
    - - 89
      - 868
      - 8c174a1b815b
    - - 97
      - 97
      - 973a3650c862
    - - 132
      - 132
      - 5e814c3f1796
    - - 335
      - 335
      - ccab1745561d
    - - 339
      - 339
      - 3f962ccb981c
    - - 341
      - 341
      - f3b708bd47e0
    - - 343
      - 343
      - 1c41aa18a4a5
    - - 868
      - 868
      - 19849ea51747
  OR229:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md
    version: 4196f1a33f6c
    five:
    - 100194
    - 868
    - 0
    - 0
    - 75a5be18c328
    blob: 2258dbcbfac9
    line_count: 868
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 868
    - 868
    - f2a5b1209873
    windows:
    - - 1
      - 86
      - b99710d203aa
    - - 87
      - 868
      - bf3a63f294f9
    - - 97
      - 97
      - 6fcef2805339
    - - 373
      - 373
      - 3349431ea37a
    - - 375
      - 375
      - 4be5691ebe90
    - - 868
      - 868
      - f2a5b1209873
  OR230:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md
    version: cc53830f3725
    five:
    - 89696
    - 761
    - 0
    - 0
    - 314c8cd5b532
    blob: b8d5866bdd9f
    line_count: 761
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 761
    - 761
    - 4d4e54965a32
    windows:
    - - 1
      - 84
      - d01aefb7d121
    - - 85
      - 761
      - 14c1d321eb04
    - - 95
      - 95
      - cf4fdf56191c
    - - 132
      - 132
      - ce9e909184f7
    - - 666
      - 666
      - c580d5753e5d
    - - 761
      - 761
      - 4d4e54965a32
  OR231:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md
    version: eedaccd8a4c3
    five:
    - 122642
    - 884
    - 0
    - 0
    - 810d0b96f0c7
    blob: d450540538dd
    line_count: 884
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 884
    - 884
    - 834a12ce24c9
    windows:
    - - 1
      - 85
      - b7f6d58f303d
    - - 86
      - 884
      - ea0b80afdeaf
    - - 96
      - 96
      - 0457a3f733b1
    - - 133
      - 135
      - 57baea905937
    - - 153
      - 153
      - aa8a272fabd6
    - - 884
      - 884
      - 834a12ce24c9
  OR232:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md
    version: 54addc3422bf
    five:
    - 114375
    - 1044
    - 0
    - 0
    - f29d138e9572
    blob: f4a36b28a065
    line_count: 1044
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 1044
    - 1044
    - 15873018067c
    windows:
    - - 1
      - 86
      - 2e8a4f332ae2
    - - 87
      - 1044
      - 2c769b4ee5fa
    - - 97
      - 97
      - 7644ff511c35
    - - 127
      - 127
      - 07ec85adcd63
    - - 162
      - 162
      - 71bd8bc7a4b3
    - - 162
      - 164
      - ce0667f3cd1a
    - - 280
      - 282
      - 072c8fda31ca
    - - 1044
      - 1044
      - 15873018067c
  OR233:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md
    version: 32f69d0dab5a
    five:
    - 111331
    - 983
    - 0
    - 0
    - 0e9dc9ff6c2b
    blob: 21670cf4c61f
    line_count: 983
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 983
    - 983
    - 98229210bda6
    windows:
    - - 1
      - 87
      - 4112b34d6d2a
    - - 88
      - 983
      - 93ca053352bc
    - - 98
      - 98
      - ec6e372a49be
    - - 127
      - 127
      - cb6744d2bfd3
    - - 163
      - 165
      - eb0daa5cfdde
    - - 217
      - 217
      - d15aa008ceca
    - - 983
      - 983
      - 98229210bda6
  OR234:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md
    version: 5921852b2a59
    five:
    - 90544
    - 872
    - 0
    - 0
    - 7936936712d2
    blob: 0f10930d4173
    line_count: 872
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 872
    - 872
    - c6b2a8f7bfc2
    windows:
    - - 1
      - 85
      - 9ea8391ae5c7
    - - 86
      - 872
      - 77d35209fa8d
    - - 96
      - 96
      - 2c5db1d7431b
    - - 159
      - 161
      - cd7d52e3f634
    - - 175
      - 175
      - 1b50408e40bc
    - - 872
      - 872
      - c6b2a8f7bfc2
  OR236:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md
    version: 1746af8b7482
    five:
    - 80297
    - 847
    - 0
    - 0
    - 8234ecd09581
    blob: a7d12dd6dbc3
    line_count: 847
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 847
    - 847
    - fb54b3b359fb
    windows:
    - - 1
      - 83
      - 78e79c4f5b2a
    - - 84
      - 847
      - a0c478fcb06e
    - - 94
      - 94
      - 835034d706b9
    - - 153
      - 153
      - b8aed4c5a0ee
    - - 153
      - 155
      - c8695fc94e83
    - - 351
      - 351
      - 3cbf240a2128
    - - 847
      - 847
      - fb54b3b359fb
  OR237:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md
    version: 5c0d1e365d34
    five:
    - 87918
    - 898
    - 0
    - 0
    - 5f09cb55c94c
    blob: 32db96860460
    line_count: 898
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 898
    - 898
    - 6489d207d4a3
    windows:
    - - 1
      - 86
      - 1448896a0348
    - - 87
      - 898
      - 785b89570ade
    - - 97
      - 97
      - 1006233ee5c8
    - - 177
      - 177
      - c14d1b809db3
    - - 177
      - 179
      - 764bb8e008b8
    - - 209
      - 209
      - c62d07ae3a5a
    - - 209
      - 211
      - 7fc166ba3af2
    - - 898
      - 898
      - 6489d207d4a3
  OR239:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md
    version: 66a504e80238
    five:
    - 100382
    - 890
    - 0
    - 0
    - 61e043d68efb
    blob: 72ff0816e4c4
    line_count: 890
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 890
    - 890
    - 6c3bd7a94cd8
    windows:
    - - 1
      - 85
      - b764d47b4ea4
    - - 86
      - 890
      - 695621c57499
    - - 96
      - 96
      - d361eacda4a1
    - - 163
      - 163
      - e57bd06da93d
    - - 167
      - 169
      - f829f264a33b
    - - 169
      - 169
      - 22f01f2bbdd6
    - - 890
      - 890
      - 6c3bd7a94cd8
  OR241:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
    version: 552830d984fc
    five:
    - 95197
    - 912
    - 0
    - 0
    - 2d8be96b1aea
    blob: ab2c0aa2b58f
    line_count: 912
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 912
    - 912
    - 25544a03d0f5
    windows:
    - - 1
      - 86
      - bf7a2c6baf63
    - - 87
      - 912
      - 48100fbcfb90
    - - 97
      - 97
      - 7f7adc96597c
    - - 164
      - 164
      - 6d65b85ab3a3
    - - 184
      - 184
      - a527c6dad99b
    - - 912
      - 912
      - 25544a03d0f5
  OR242:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
    version: 06253f424db5
    five:
    - 94739
    - 747
    - 0
    - 0
    - 58875d795a02
    blob: 88e127c54bf8
    line_count: 747
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 747
    - 747
    - 5314f607ffe3
    windows:
    - - 1
      - 85
      - 78864d59df27
    - - 86
      - 747
      - c5228d82c802
    - - 88
      - 88
      - 9f65262dfc3a
    - - 230
      - 230
      - c6c664524fb8
    - - 747
      - 747
      - 5314f607ffe3
  OR243:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
    version: 041d0332cc3b
    five:
    - 98320
    - 611
    - 0
    - 0
    - 0419094cfe15
    blob: e3fec1f57ba6
    line_count: 611
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 611
    - 611
    - 0a3221cc08a6
    windows:
    - - 1
      - 85
      - 23de641d1552
    - - 86
      - 611
      - 29ac49105174
    - - 90
      - 90
      - 73cf7daf0ff8
    - - 229
      - 231
      - 0b2c3de738df
    - - 231
      - 231
      - f2996061b16f
    - - 611
      - 611
      - 0a3221cc08a6
  OR244:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md
    version: 4909d7899add
    five:
    - 119780
    - 592
    - 0
    - 0
    - 96552e505a6c
    blob: bee5d0f4515a
    line_count: 592
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 592
    - 592
    - fbca3834dbeb
    windows:
    - - 1
      - 85
      - e7fdb80a8212
    - - 86
      - 592
      - d77eb8a0ac11
    - - 92
      - 92
      - 34c0931766c1
    - - 255
      - 255
      - aa24ef05ade7
    - - 592
      - 592
      - fbca3834dbeb
  FIRST236:
    named_artifact: FIRST236 具名留存原件
    version: 29d5bcfe6825
    public_location_kind: named_private_original
    five:
    - 321452
    - 11744
    - 0
    - 0
    - 29d5bcfe6825
    blob: 5b91821db318
    line_count: 11744
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 11744
    - 11744
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - ebce322950eb
    - - 4
      - 4
      - fc689ecd74c0
    - - 5
      - 5
      - 456df2096f11
    - - 6
      - 6
      - 3b31b0050010
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - df1ca182a941
    - - 12
      - 12
      - a77107324168
    - - 11734
      - 11743
      - 9161eff944cd
  FIRST237:
    named_artifact: FIRST237 具名留存原件
    version: e4b038cbe22c
    public_location_kind: named_private_original
    five:
    - 503633
    - 19152
    - 0
    - 0
    - e4b038cbe22c
    blob: 78cdf224d9f2
    line_count: 19152
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 19152
    - 19152
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 69f41f20df9d
    - - 4
      - 4
      - fc689ecd74c0
    - - 5
      - 5
      - f1c0b4b5b612
    - - 6
      - 6
      - f7c92027a6cc
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - 396b74c5e2ac
    - - 12
      - 12
      - d615572cf590
    - - 19142
      - 19151
      - 42baa108f29f
  FIRST238:
    named_artifact: FIRST238 具名留存原件
    version: 15009b4020b9
    public_location_kind: named_private_original
    five:
    - 430310
    - 15224
    - 0
    - 0
    - 15009b4020b9
    blob: e77e19cc022f
    line_count: 15224
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 15224
    - 15224
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - d55f57b52828
    - - 4
      - 4
      - fc689ecd74c0
    - - 5
      - 5
      - 78ee3dd31287
    - - 6
      - 6
      - 647a811e8dc6
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - 0aedd46eefef
    - - 12
      - 12
      - e2475c6d4e5f
    - - 15214
      - 15223
      - d2dfb0483f47
  FIRST239:
    named_artifact: FIRST239 具名留存原件
    version: 458ff75dbc2d
    public_location_kind: named_private_original
    five:
    - 395888
    - 20207
    - 0
    - 0
    - 458ff75dbc2d
    blob: 461ffe8a34ce
    line_count: 20207
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 20207
    - 20207
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 69f2d77e2a93
    - - 4
      - 4
      - ac2d9c8748d0
    - - 5
      - 5
      - c0ba051ae228
    - - 6
      - 6
      - c95af97c6d51
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - f78405bfc614
    - - 12
      - 12
      - fe9c0aaf562c
    - - 20197
      - 20206
      - 4080d4ff9df2
  FIRST240:
    named_artifact: FIRST240 具名留存原件
    version: d1ed6f76cd45
    public_location_kind: named_private_original
    five:
    - 399230
    - 17886
    - 0
    - 0
    - d1ed6f76cd45
    blob: e12024f37c5f
    line_count: 17886
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 17886
    - 17886
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 91b3f3cb3286
    - - 4
      - 4
      - 8d9f74307c91
    - - 5
      - 5
      - 948c063d545b
    - - 6
      - 6
      - 45f90c0bd912
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - b4a91ddd2be7
    - - 12
      - 12
      - 6bd5cdb50972
    - - 17876
      - 17885
      - 62971e98faa3
  FIRST241:
    named_artifact: FIRST241 具名留存原件
    version: 5f18bb03f56b
    public_location_kind: named_private_original
    five:
    - 834797
    - 31715
    - 0
    - 0
    - 5f18bb03f56b
    blob: 9a05a8409ffb
    line_count: 31715
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 31715
    - 31715
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - a18c20db158b
    - - 4
      - 4
      - 8d9f74307c91
    - - 5
      - 5
      - 35d777860765
    - - 6
      - 6
      - b200a9e1195c
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - 18553c839e35
    - - 12
      - 12
      - c59275359303
    - - 31705
      - 31714
      - 858ff7509ebf
  FIRST242:
    named_artifact: FIRST242 具名留存原件
    version: 00afe38a196b
    public_location_kind: named_private_original
    five:
    - 606675
    - 20961
    - 0
    - 0
    - 00afe38a196b
    blob: 0eb5a0e364f5
    line_count: 20961
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 20961
    - 20961
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 6023ea9f700f
    - - 4
      - 4
      - e5bb4cd04ff6
    - - 5
      - 5
      - f9aac1f99178
    - - 6
      - 6
      - 8c8a8e2c9150
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - 6f068bfa1caf
    - - 12
      - 12
      - 3b9d9dee95a4
    - - 20951
      - 20960
      - f3cde1f04391
  FIRST243:
    named_artifact: FIRST243 具名留存原件
    version: 9b2b685e07c7
    public_location_kind: named_private_original
    five:
    - 229679
    - 8012
    - 0
    - 0
    - 9b2b685e07c7
    blob: cd33e0bb0add
    line_count: 8012
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 8012
    - 8012
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - f1c87c9c8891
    - - 4
      - 4
      - fcb377bbd117
    - - 5
      - 5
      - c3414dfada56
    - - 6
      - 6
      - 6794f8860089
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - 87f1723b27af
    - - 12
      - 12
      - 95a0beb13399
    - - 7985
      - 7985
      - 49486aa5c736
    - - 8002
      - 8011
      - 67e2ae535550
  FIRST244:
    named_artifact: FIRST244 具名留存原件
    version: 5af4a351fbc1
    public_location_kind: named_private_original
    five:
    - 154026
    - 8024
    - 0
    - 0
    - 5af4a351fbc1
    blob: 1e2bf51677c6
    line_count: 8024
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 8024
    - 8024
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 3fb4215244f7
    - - 4
      - 4
      - b8d2092f3d73
    - - 5
      - 5
      - 7bbd4a85842b
    - - 6
      - 6
      - fa6e2df0a619
    - - 7
      - 7
      - eb23ea54ea8c
    - - 9
      - 9
      - 8ce44c13b7a4
    - - 10
      - 10
      - cccc22827520
    - - 12
      - 12
      - 50117e1c6027
    - - 679
      - 7974
      - 03145e383eac
  DS244:
    named_artifact: DS244 具名留存原件
    version: a1d186aefbcb
    public_location_kind: named_private_original
    five:
    - 126382
    - 7296
    - 0
    - 0
    - a1d186aefbcb
    blob: 04edef38cdbb
    line_count: 7296
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 7296
    - 7296
    - 412ca345ccf7
    windows:
    - - 3
      - 3648
      - a41ef654dbf1
    - - 3649
      - 7294
      - b7efba9bddee
  TS244:
    named_artifact: TS244 具名留存原件
    version: 0dec8eea4c36
    public_location_kind: named_private_original
    five:
    - 126382
    - 7296
    - 0
    - 0
    - 0dec8eea4c36
    blob: bc8656e80301
    line_count: 7296
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 7296
    - 7296
    - 412ca345ccf7
    windows:
    - - 3
      - 3648
      - a41ef654dbf1
    - - 3649
      - 7294
      - b7efba9bddee
  ES244:
    named_artifact: ES244 具名留存原件
    version: 023b713e0f0c
    public_location_kind: named_private_original
    five:
    - 126382
    - 7296
    - 0
    - 0
    - 023b713e0f0c
    blob: 7a5ff9f4065e
    line_count: 7296
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 7296
    - 7296
    - 412ca345ccf7
    windows:
    - - 3
      - 3648
      - a41ef654dbf1
    - - 3649
      - 7294
      - b7efba9bddee
  MS244:
    named_artifact: MS244 具名留存原件
    version: 0447e0d499f8
    public_location_kind: named_private_original
    five:
    - 126382
    - 7296
    - 0
    - 0
    - 0447e0d499f8
    blob: e45dec678aae
    line_count: 7296
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 7296
    - 7296
    - 412ca345ccf7
    windows:
    - - 3
      - 3648
      - a41ef654dbf1
    - - 3649
      - 7294
      - b7efba9bddee
  R1:
    named_artifact: R1 具名留存原件
    version: 12b1d6bc11d9
    public_location_kind: named_private_original
    five:
    - 23872
    - 837
    - 0
    - 0
    - 12b1d6bc11d9
    blob: d705a5ae3c42
    line_count: 837
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 837
    - 837
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 46e9907010fd
    - - 3
      - 3
      - 0f651140e58a
    - - 5
      - 5
      - 4585ae798273
    - - 6
      - 6
      - d67511e08559
    - - 7
      - 7
      - f74a013624a5
    - - 8
      - 8
      - c682c60474ee
    - - 10
      - 10
      - 8ce44c13b7a4
    - - 17
      - 17
      - 3ea59b2f194e
  R2:
    named_artifact: R2 具名留存原件
    version: cc74f873e796
    public_location_kind: named_private_original
    five:
    - 7699
    - 245
    - 0
    - 0
    - cc74f873e796
    blob: 859a5413192e
    line_count: 245
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 245
    - 245
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - e3b31dff1e89
    - - 3
      - 3
      - fc37f1d89cfa
    - - 5
      - 5
      - 4585ae798273
    - - 6
      - 6
      - d67511e08559
    - - 7
      - 7
      - f74a013624a5
    - - 8
      - 8
      - c682c60474ee
    - - 10
      - 10
      - 8ce44c13b7a4
    - - 17
      - 17
      - c729819cfe09
  RET241_1:
    named_artifact: RET241_1 具名留存原件
    version: 25526c1f7cda
    public_location_kind: named_private_original
    five:
    - 2119
    - 65
    - 0
    - 0
    - 25526c1f7cda
    blob: db84cd1af773
    line_count: 65
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 65
    - 65
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - e4f7ec09f848
    - - 4
      - 4
      - 19b284713318
    - - 5
      - 5
      - 0217f8e0eb9f
    - - 6
      - 6
      - 703ca99d90b9
    - - 7
      - 7
      - 8270944c4400
    - - 8
      - 8
      - c682c60474ee
    - - 10
      - 10
      - 8ce44c13b7a4
    - - 11
      - 11
      - 8a722fdb4cda
  COMPARE241:
    named_artifact: COMPARE241 具名留存原件
    version: f68734be332c
    public_location_kind: named_private_original
    five:
    - 644191
    - 24662
    - 0
    - 0
    - f68734be332c
    blob: 53b5438c9cf9
    line_count: 24662
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 24662
    - 24662
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 5f17ee2a6702
  RET241_2:
    named_artifact: RET241_2 具名留存原件
    version: aabd5f005ee0
    public_location_kind: named_private_original
    five:
    - 5206
    - 167
    - 0
    - 0
    - aabd5f005ee0
    blob: c02bad5aebed
    line_count: 167
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 167
    - 167
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - c78b455f8af3
    - - 4
      - 4
      - 19b284713318
    - - 5
      - 5
      - 0217f8e0eb9f
    - - 6
      - 6
      - 703ca99d90b9
    - - 7
      - 7
      - 8270944c4400
    - - 8
      - 8
      - c682c60474ee
    - - 10
      - 10
      - 8ce44c13b7a4
    - - 11
      - 11
      - 9140ab90ef46
    - - 99
      - 99
      - cf2055ac3f1e
  R234FIRST:
    named_artifact: R234FIRST 具名留存原件
    version: 23e6d2b65c72
    public_location_kind: named_private_original
    five:
    - 4758
    - 174
    - 0
    - 0
    - 23e6d2b65c72
    blob: ebcdb4e30273
    line_count: 174
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 174
    - 174
    - 412ca345ccf7
    windows:
    - - 5
      - 5
      - 5316d68582c6
    - - 6
      - 6
      - 1f716ebab728
    - - 173
      - 173
      - 39262e193836
  ASC242:
    named_artifact: ASC242 具名留存原件
    version: 2bb934a5aafa
    public_location_kind: named_private_original
    five:
    - 20430
    - 1117
    - 0
    - 0
    - 2bb934a5aafa
    blob: 2ebe6174750d
    line_count: 1117
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 1117
    - 1117
    - 412ca345ccf7
    windows:
    - - 3
      - 3
      - facb496fb2a5
    - - 4
      - 4
      - 40079c490e86
    - - 6
      - 6
      - f69acc8c7c71
    - - 7
      - 7
      - 2b65f247a257
    - - 8
      - 8
      - eb23ea54ea8c
    - - 10
      - 10
      - 8ce44c13b7a4
  HB242:
    named_artifact: HB242 具名留存原件
    version: b2283c333c22
    public_location_kind: named_private_original
    five:
    - 1345
    - 24
    - 0
    - 0
    - b2283c333c22
    blob: ba29dcb69609
    line_count: 24
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 24
    - 24
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - facb496fb2a5
    - - 3
      - 3
      - 40079c490e86
    - - 17
      - 17
      - d8f6e0f0788b
    - - 21
      - 21
      - eb23ea54ea8c
    - - 23
      - 23
      - 7a7a186dccea
  STOP242:
    named_artifact: STOP242 具名留存原件
    version: 6d01f7e1e05c
    public_location_kind: named_private_original
    five:
    - 2905
    - 114
    - 0
    - 0
    - 6d01f7e1e05c
    blob: c950ebbcd34d
    line_count: 114
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 114
    - 114
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - facb496fb2a5
    - - 3
      - 3
      - bae5d7dd5f6c
    - - 4
      - 4
      - eb23ea54ea8c
    - - 6
      - 6
      - 8ce44c13b7a4
    - - 9
      - 13
      - 764fe93aff69
    - - 112
      - 112
      - 4e6694cfff86
    - - 113
      - 113
      - 38b791b8b636
  RET242:
    named_artifact: RET242 具名留存原件
    version: e0c6349f0557
    public_location_kind: named_private_original
    five:
    - 2192
    - 76
    - 0
    - 0
    - e0c6349f0557
    blob: 2562ee1c4600
    line_count: 76
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 76
    - 76
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - b697fcf9f02f
    - - 4
      - 4
      - 0217f8e0eb9f
    - - 6
      - 6
      - 5e6e644cb99f
    - - 7
      - 7
      - 6d246470609d
    - - 8
      - 8
      - c682c60474ee
    - - 10
      - 10
      - 8ce44c13b7a4
    - - 11
      - 11
      - b184bd2a83b4
  ADOPTION242:
    named_artifact: ADOPTION242 具名留存原件
    version: ec1b39d9b35d
    public_location_kind: named_private_original
    five:
    - 1828
    - 29
    - 0
    - 0
    - ec1b39d9b35d
    blob: 843ebc4103d3
    line_count: 29
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 29
    - 29
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - 2facfcaa27f5
    - - 4
      - 4
      - 19b284713318
    - - 5
      - 5
      - 91928179e1c1
  READBACK242:
    named_artifact: READBACK242 具名留存原件
    version: 55aa7327b7cf
    public_location_kind: named_private_original
    five:
    - 5584
    - 312
    - 0
    - 0
    - 55aa7327b7cf
    blob: a73ff29739bc
    line_count: 312
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 312
    - 312
    - 412ca345ccf7
    windows:
    - - 2
      - 2
      - c7992b8a086c
    - - 4
      - 9
      - 5dfb28f3f0ec
  REVIEW245:
    named_artifact: 具名独审自检原件
    version: 89a565e76992
    public_location_kind: named_private_original
    five:
    - 769145
    - 22203
    - 0
    - 0
    - 89a565e76992
    blob: 15565eba43b9
    line_count: 22203
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 22203
    - 22203
    - 412ca345ccf7
    windows:
    - - 2
      - 181
      - 375e17f3948b
    - - 182
      - 439
      - f84b50fe3dc6
    - - 3196
      - 4678
      - 21f5960c4a6b
    - - 5044
      - 5084
      - fa8fa9576ede
  I245:
    repository_path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md
    version: 05c34fc66ec7
    embedded_in: AD245
    outer:
    - 90
    - 613
    five:
    - 139082
    - 524
    - 0
    - 0
    - 1efef241212e
    blob: 82dd5aed816b
    line_count: 524
    first_line:
    - 1
    - 1
    - 2d5d1d3265a3
    last_line:
    - 524
    - 524
    - 4607c9e16687
    windows:
    - - 133
      - 133
      - 85dc8282f7fb
    - - 134
      - 134
      - 7a9b984d61a6
    - - 135
      - 135
      - dab6a9e5ef19
    - - 136
      - 136
      - a31118302884
  REVIEW246:
    named_artifact: 具名独审自检原件
    version: dded733db092
    public_location_kind: named_private_original
    five:
    - 177169
    - 9045
    - 0
    - 0
    - dded733db092
    blob: 28d53b0f2c3e
    line_count: 9045
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 9045
    - 9045
    - 412ca345ccf7
    windows:
    - - 491
      - 628
      - 665effcbd27a
    - - 629
      - 862
      - ea9519cbfc45
    - - 863
      - 933
      - 4ae4ebda4667
    - - 2601
      - 2630
      - e7d4c97dd4d2
    - - 2631
      - 2662
      - 2e523ac10342
    - - 8500
      - 8547
      - e0ecd0a5d6c4
    - - 8808
      - 8831
      - 45f7623f23c8
  A246:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/facts-and-boundaries.yaml
    version: ac55374e0122
    five:
    - 343660
    - 496
    - 0
    - 0
    - 1a3bb5f99dab
    blob: 3934e7562507
    line_count: 496
    first_line:
    - 1
    - 1
    - 3f65aa666cb8
    last_line:
    - 496
    - 496
    - b8815433681d
    windows:
    - - 137
      - 137
      - 7caf3f1f6732
    - - 150
      - 184
      - 825c04b31c43
  B246:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds-paths.dot
    version: ac55374e0122
    five:
    - 401531
    - 503
    - 0
    - 0
    - 509892844e01
    blob: c7cc573ecb31
    line_count: 503
    first_line:
    - 1
    - 1
    - 8732775eee77
    last_line:
    - 503
    - 503
    - 4c62a423c8c2
    windows:
    - - 139
      - 139
      - 7d06ca11ac57
    - - 152
      - 186
      - 825c04b31c43
  COMPARE246:
    named_artifact: 作者逐门比较
    version: 2909c065b66d
    public_location_kind: named_private_original
    five:
    - 1575210
    - 1
    - 0
    - 0
    - 2909c065b66d
    blob: 0b4952453711
    line_count: 1
    first_line:
    - 1
    - 1
    - 2909c065b66d
    last_line:
    - 1
    - 1
    - 2909c065b66d
    windows:
    - - 1
      - 1
      - 2909c065b66d
  FIRST246:
    named_artifact: 作者首笔
    version: 40421fa9b869
    public_location_kind: named_private_original
    five:
    - 227098
    - 9473
    - 0
    - 0
    - 40421fa9b869
    blob: 4b460f04eb79
    line_count: 9473
    first_line:
    - 1
    - 1
    - a6fb08fda1ac
    last_line:
    - 9473
    - 9473
    - 412ca345ccf7
    windows:
    - - 9407
      - 9452
      - 49d712d5ed4e
    - - 9461
      - 9461
      - 4832aecdd759
  FIRSTS246:
    named_artifact: 作者首笔样本
    version: c7241085e799
    public_location_kind: named_private_original
    five:
    - 93736
    - 1
    - 0
    - 0
    - c7241085e799
    blob: 884fe601e4fd
    line_count: 1
    first_line:
    - 1
    - 1
    - c7241085e799
    last_line:
    - 1
    - 1
    - c7241085e799
    windows:
    - - 1
      - 1
      - c7241085e799
  DS246:
    named_artifact: 作者待证件样本
    version: 665671f28d61
    public_location_kind: named_private_original
    five:
    - 93732
    - 1
    - 0
    - 0
    - 665671f28d61
    blob: 62621e155de4
    line_count: 1
    first_line:
    - 1
    - 1
    - 665671f28d61
    last_line:
    - 1
    - 1
    - 665671f28d61
    windows:
    - - 1
      - 1
      - 665671f28d61
  TS246:
    named_artifact: 作者主件样本
    version: e57f07f23112
    public_location_kind: named_private_original
    five:
    - 93732
    - 1
    - 0
    - 0
    - e57f07f23112
    blob: a91cde0c9ab2
    line_count: 1
    first_line:
    - 1
    - 1
    - e57f07f23112
    last_line:
    - 1
    - 1
    - e57f07f23112
    windows:
    - - 1
      - 1
      - e57f07f23112
  ES246:
    named_artifact: 作者证据件样本
    version: 63a3a5f24402
    public_location_kind: named_private_original
    five:
    - 93732
    - 1
    - 0
    - 0
    - 63a3a5f24402
    blob: 955c030768da
    line_count: 1
    first_line:
    - 1
    - 1
    - 63a3a5f24402
    last_line:
    - 1
    - 1
    - 63a3a5f24402
    windows:
    - - 1
      - 1
      - 63a3a5f24402
  M246:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/MANIFEST.md
    version: ac55374e0122
    five:
    - 121993
    - 82
    - 0
    - 0
    - '996969677510'
    blob: ecd55c1d6b9d
    line_count: 82
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 82
    - 82
    - a520642f2c2c
    windows:
    - - 26
      - 26
      - 1e33cc836827
    - - 39
      - 39
      - 1062162dbee7
    - - 71
      - 78
      - 93e1f28383b9
  MS246:
    named_artifact: 作者清单样本
    version: c7f328a5a2fb
    public_location_kind: named_private_original
    five:
    - 93732
    - 1
    - 0
    - 0
    - c7f328a5a2fb
    blob: 4ad8e4504cb6
    line_count: 1
    first_line:
    - 1
    - 1
    - c7f328a5a2fb
    last_line:
    - 1
    - 1
    - c7f328a5a2fb
    windows:
    - - 1
      - 1
      - c7f328a5a2fb
  P:
    repository_path: mykernel/include/linux/device/pci.h
    version: a039d9803ade
    five:
    - 105777
    - 2815
    - 0
    - 5672
    - 775cc51862f7
    blob: ea7f708f9879
    line_count: 2815
    first_line:
    - 1
    - 1
    - 8e13fa8ac739
    last_line:
    - 2815
    - 2815
    - 7ca1a1370ee2
    windows:
    - - 1913
      - 1922
      - 1834dff26a8e
    - - 1924
      - 1942
      - 395ab7e8f54c
  E245:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md
    version: 65de55f7a5ef
    five:
    - 80703
    - 249
    - 0
    - 54
    - 2631aa958e1e
    blob: 63135f1fc8f7
    line_count: 249
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 249
    - 249
    - a5ec9ac86894
    windows:
    - - 14
      - 16
      - ee6e137a4d9b
  T245:
    repository_path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md
    version: 65de55f7a5ef
    five:
    - 66039
    - 131
    - 0
    - 0
    - b639ce3eff3b
    blob: a33aa378f59d
    line_count: 131
    first_line:
    - 1
    - 1
    - f52d711103d5
    last_line:
    - 131
    - 131
    - 96aa969267a7
    windows:
    - - 47
      - 47
      - 68817baa7010
  X:
    repository_path: mykernel/drivers/pci/access.c
    version: a039d9803ade
    five:
    - 16936
    - 588
    - 0
    - 735
    - 45685c61f76a
    blob: 155667b09528
    line_count: 588
    first_line:
    - 1
    - 1
    - 9971ef13700e
    last_line:
    - 588
    - 588
    - f81254af4d9d
    windows:
    - - 339
      - 351
      - 06d6ed4278e3
    - - 372
      - 387
      - 9fc7ea5a68e5
    - - 413
      - 422
      - 4550d6fe7570
    - - 448
      - 457
      - 3a132c344e11
  U:
    path: mykernel/include/uapi/linux/msdos_fs.h
    pin: a039d9803ade
    blob: bab4f2fcbc97
    five:
    - 7817
    - 215
    - 0
    - 949
    - fb6501783613
    ranges:
    - window:
      - 29
      - 29
      - 8abcfeabea94
      five:
      - 72
      - 1
      - 0
      - 6
      - 8abcfeabea94
    - window:
      - 55
      - 56
      - bf474ddc7a12
      five:
      - 129
      - 2
      - 0
      - 16
      - bf474ddc7a12
    - window:
      - 171
      - 194
      - 0ed85007d176
      five:
      - 855
      - 24
      - 0
      - 184
      - 0ed85007d176
    - window:
      - 197
      - 214
      - efc8a7619807
      five:
      - 659
      - 18
      - 0
      - 130
      - efc8a7619807
  F:
    path: mykernel/include/linux/fs/fat32.h
    pin: a039d9803ade
    blob: f03f3c0c1ec7
    five:
    - 4376
    - 180
    - 180
    - 315
    - 663bc705798b
    ranges:
    - window:
      - 106
      - 124
      - 2ff32eca3690
      five:
      - 478
      - 19
      - 19
      - 43
      - 2ff32eca3690
  L:
    path: mykernel/fs/fat/myos_fat32_namei.c
    pin: a039d9803ade
    blob: 9b834043d7c7
    five:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    ranges:
    - window:
      - 14
      - 33
      - a3e59465c980
      five:
      - 712
      - 20
      - 0
      - 18
      - a3e59465c980
    - window:
      - 42
      - 68
      - 94695e971966
      five:
      - 603
      - 27
      - 0
      - 48
      - 94695e971966
    - window:
      - 69
      - 95
      - cec9787c1372
      five:
      - 869
      - 27
      - 0
      - 42
      - cec9787c1372
    - window:
      - 98
      - 111
      - 479be588ffb3
      five:
      - 325
      - 14
      - 0
      - 11
      - 479be588ffb3
    - window:
      - 113
      - 125
      - d0bcc9b6f257
      five:
      - 289
      - 13
      - 0
      - 11
      - d0bcc9b6f257
    - window:
      - 199
      - 203
      - 635a3c265207
      five:
      - 116
      - 5
      - 0
      - 3
      - 635a3c265207
  V:
    path: mykernel/fs/fat/namei_vfat.c
    pin: a039d9803ade
    blob: ab8f748f3b82
    five:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    ranges:
    - window:
      - 47
      - 54
      - e4d90e19b36a
      five:
      - 185
      - 8
      - 0
      - 6
      - e4d90e19b36a
    - window:
      - 93
      - 125
      - 44ba665f66e7
      five:
      - 745
      - 33
      - 0
      - 38
      - 44ba665f66e7
    - window:
      - 136
      - 147
      - 13b7eca0d0fe
      five:
      - 356
      - 12
      - 0
      - 10
      - 13b7eca0d0fe
    - window:
      - 149
      - 155
      - b1f6f3603a55
      five:
      - 172
      - 7
      - 0
      - 11
      - b1f6f3603a55
    - window:
      - 158
      - 180
      - b8bcf7b75831
      five:
      - 650
      - 23
      - 0
      - 29
      - b8bcf7b75831
    - window:
      - 181
      - 193
      - 9791e95b5323
      five:
      - 394
      - 13
      - 0
      - 27
      - 9791e95b5323
    - window:
      - 199
      - 222
      - 19dd57e2484a
      five:
      - 551
      - 24
      - 0
      - 20
      - 19dd57e2484a
  S:
    path: mykernel/fs/fat/myos_fat32.c
    pin: a039d9803ade
    blob: 447307aaa4b1
    five:
    - 13764
    - 509
    - 509
    - 626
    - 04503a4f9a52
    ranges:
    - window:
      - 421
      - 427
      - 18ba3714d706
      five:
      - 200
      - 7
      - 7
      - 4
      - 18ba3714d706
    - window:
      - 473
      - 477
      - b29b116f1ff1
      five:
      - 198
      - 5
      - 5
      - 4
      - b29b116f1ff1
    - window:
      - 485
      - 494
      - 64362cc86970
      five:
      - 400
      - 10
      - 10
      - 10
      - 64362cc86970
  I:
    path: mykernel/fs/fat/inode.c
    pin: a039d9803ade
    blob: bd107a4e31a2
    five:
    - 16649
    - 630
    - 0
    - 716
    - df61f4e8397e
    ranges:
    - window:
      - 139
      - 145
      - 920dbf69c568
      five:
      - 168
      - 7
      - 0
      - 4
      - 920dbf69c568
    - window:
      - 151
      - 179
      - 4a3ef67604c7
      five:
      - 1099
      - 29
      - 0
      - 67
      - 4a3ef67604c7
    - window:
      - 192
      - 199
      - d4d4b2835228
      five:
      - 388
      - 8
      - 0
      - 14
      - d4d4b2835228
    - window:
      - 204
      - 219
      - 60d0fc57fa2f
      five:
      - 334
      - 16
      - 0
      - 20
      - 60d0fc57fa2f
  Y:
    path: mykernel/include/uapi/linux/types.h
    pin: a039d9803ade
    blob: a4b78ee2a072
    five:
    - 1984
    - 66
    - 0
    - 105
    - c5be57340275
    ranges:
    - window:
      - 25
      - 32
      - ceb836482b15
      five:
      - 176
      - 8
      - 0
      - 17
      - ceb836482b15
  Z:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    pin: a039d9803ade
    blob: 14802a5ae5f4
    five:
    - 874
    - 38
    - 0
    - 53
    - 99eec9bd74a3
    ranges:
    - window:
      - 20
      - 24
      - 65023a8692ae
      five:
      - 122
      - 5
      - 0
      - 13
      - 65023a8692ae
  K:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    pin: a039d9803ade
    blob: 101d49bbd30f
    five:
    - 906
    - 41
    - 0
    - 79
    - e169e4f1c4f8
    ranges:
    - window:
      - 13
      - 17
      - 1db578c441d2
      five:
      - 102
      - 5
      - 0
      - 13
      - 1db578c441d2
author_delivery_status: CANDIDATE_FROZEN
mainline_acceptance: PENDING
actual_G04: PENDING_POST_PUBLICATION
graph_signatures:
  A:
    name: facts-and-boundaries.yaml
    five:
    - 213990
    - 700
    - 0
    - 0
    - 9386eff90ef4
    blob: 72e26f6e2368
    last_line:
    - 700
    - 700
    - '515369635065'
    signed_at: '2026-12-27T21:36:08.193421+08:00'
    definitions:
      E01:
      - 444
      - 444
      - b67f5183dcd9
      E02:
      - 445
      - 445
      - f60a644ba902
      E03:
      - 446
      - 446
      - 8c56e43a56df
      E04:
      - 447
      - 447
      - d5fbead196d3
      E05:
      - 448
      - 448
      - c8893328c448
      E06:
      - 449
      - 449
      - 7c1966f1bdcb
      E07:
      - 450
      - 450
      - c8592b9051a8
      E08:
      - 451
      - 451
      - 46d5f847ccb5
      E09:
      - 452
      - 452
      - 70857abe2bd9
      E10:
      - 453
      - 453
      - 0bb73a82ccc1
      E11:
      - 454
      - 454
      - 2e702a68f9f4
      E12:
      - 455
      - 455
      - 100a5a237e0d
      E13:
      - 456
      - 456
      - e47357058e37
      E14:
      - 457
      - 457
      - b62c8da001a7
    totals:
      all:
      - 224
      - 130
      - 94
      - 130
      by_case:
        C01:
        - 14
        - 14
        - 0
        - 14
        C02:
        - 14
        - 7
        - 7
        - 7
        C03:
        - 14
        - 14
        - 0
        - 14
        C04:
        - 14
        - 11
        - 3
        - 11
        C05:
        - 14
        - 7
        - 7
        - 7
        C06:
        - 14
        - 1
        - 13
        - 1
        C07:
        - 14
        - 0
        - 14
        - 0
        C08:
        - 14
        - 0
        - 14
        - 0
        C09:
        - 14
        - 12
        - 2
        - 12
        C10:
        - 14
        - 8
        - 6
        - 8
        C11:
        - 14
        - 14
        - 0
        - 14
        C12:
        - 14
        - 14
        - 0
        - 14
        C13:
        - 14
        - 1
        - 13
        - 1
        C14:
        - 14
        - 7
        - 7
        - 7
        C15:
        - 14
        - 12
        - 2
        - 12
        C16:
        - 14
        - 8
        - 6
        - 8
      by_edge:
        E01:
        - 16
        - 11
        - 5
        - 11
        E02:
        - 16
        - 10
        - 6
        - 10
        E03:
        - 16
        - 11
        - 5
        - 11
        E04:
        - 16
        - 10
        - 6
        - 10
        E05:
        - 16
        - 11
        - 5
        - 11
        E06:
        - 16
        - 10
        - 6
        - 10
        E07:
        - 16
        - 11
        - 5
        - 11
        E08:
        - 16
        - 12
        - 4
        - 12
        E09:
        - 16
        - 6
        - 10
        - 6
        E10:
        - 16
        - 8
        - 8
        - 8
        E11:
        - 16
        - 8
        - 8
        - 8
        E12:
        - 16
        - 8
        - 8
        - 8
        E13:
        - 16
        - 8
        - 8
        - 8
        E14:
        - 16
        - 6
        - 10
        - 6
      sample:
      - 56
      - 35
      - 21
      - 35
  B:
    name: kernel-fat-directory-time-fields-paths.dot
    five:
    - 247767
    - 686
    - 0
    - 0
    - 2631bc06eb6c
    blob: 4dedc68a6a44
    last_line:
    - 686
    - 686
    - 87c7791f1a4f
    signed_at: '2026-12-27T21:36:08.207209+08:00'
    definitions:
      E01:
      - 446
      - 446
      - 62a07e6345f7
      E02:
      - 463
      - 463
      - e41831e720d4
      E03:
      - 480
      - 480
      - b806670b1a5e
      E04:
      - 497
      - 497
      - 935db1c01bab
      E05:
      - 514
      - 514
      - 7b5ef163627f
      E06:
      - 531
      - 531
      - 8fc7b21cbe8e
      E07:
      - 548
      - 548
      - 39f1321f096f
      E08:
      - 565
      - 565
      - b51dda08bcf3
      E09:
      - 582
      - 582
      - 9d2565f66d44
      E10:
      - 599
      - 599
      - 394b956cf022
      E11:
      - 616
      - 616
      - 9f58b7783b70
      E12:
      - 633
      - 633
      - 2520cd73c136
      E13:
      - 650
      - 650
      - 88d7d813c948
      E14:
      - 667
      - 667
      - 3717d9030a7c
    totals:
      all:
      - 224
      - 130
      - 94
      - 130
      by_case:
        C01:
        - 14
        - 14
        - 0
        - 14
        C02:
        - 14
        - 7
        - 7
        - 7
        C03:
        - 14
        - 14
        - 0
        - 14
        C04:
        - 14
        - 11
        - 3
        - 11
        C05:
        - 14
        - 7
        - 7
        - 7
        C06:
        - 14
        - 1
        - 13
        - 1
        C07:
        - 14
        - 0
        - 14
        - 0
        C08:
        - 14
        - 0
        - 14
        - 0
        C09:
        - 14
        - 12
        - 2
        - 12
        C10:
        - 14
        - 8
        - 6
        - 8
        C11:
        - 14
        - 14
        - 0
        - 14
        C12:
        - 14
        - 14
        - 0
        - 14
        C13:
        - 14
        - 1
        - 13
        - 1
        C14:
        - 14
        - 7
        - 7
        - 7
        C15:
        - 14
        - 12
        - 2
        - 12
        C16:
        - 14
        - 8
        - 6
        - 8
      by_edge:
        E01:
        - 16
        - 11
        - 5
        - 11
        E02:
        - 16
        - 10
        - 6
        - 10
        E03:
        - 16
        - 11
        - 5
        - 11
        E04:
        - 16
        - 10
        - 6
        - 10
        E05:
        - 16
        - 11
        - 5
        - 11
        E06:
        - 16
        - 10
        - 6
        - 10
        E07:
        - 16
        - 11
        - 5
        - 11
        E08:
        - 16
        - 12
        - 4
        - 12
        E09:
        - 16
        - 6
        - 10
        - 6
        E10:
        - 16
        - 8
        - 8
        - 8
        E11:
        - 16
        - 8
        - 8
        - 8
        E12:
        - 16
        - 8
        - 8
        - 8
        E13:
        - 16
        - 8
        - 8
        - 8
        E14:
        - 16
        - 6
        - 10
        - 6
      sample:
      - 56
      - 35
      - 21
      - 35
actual_frozen_sources:
- name: A
  blob: 72e26f6e2368
  five:
  - 213990
  - 700
  - 0
  - 0
  - 9386eff90ef4
  tail:
  - 700
  - 700
  - '515369635065'
- name: B
  blob: 4dedc68a6a44
  five:
  - 247767
  - 686
  - 0
  - 0
  - 2631bc06eb6c
  tail:
  - 686
  - 686
  - 87c7791f1a4f
- name: D
  blob: d075ff8e0d87
  five:
  - 6832823
  - 7277
  - 0
  - 0
  - f82a173b4383
  tail:
  - 7277
  - 7277
  - 6976e51813a8
- name: T
  blob: 42106b0d726d
  five:
  - 229805
  - 1192
  - 0
  - 0
  - c73378def5fe
  tail:
  - 1192
  - 1192
  - 951a88d1d0e0
source_quote_index:
  Q01:
    path: mykernel/include/uapi/linux/msdos_fs.h
    symbol: msdos_dir_entry
    branch: time
    pin: a039d9803ade
    blob: bab4f2fcbc97
    file:
    - 7817
    - 215
    - 0
    - 949
    - fb6501783613
    window:
    - 178
    - 179
    - 3bbdfc0958a1
    window_five:
    - 90
    - 2
    - 0
    - 16
    - 3bbdfc0958a1
    claim_and_typed_use: ctime_cs 声明为 __u8，注释是 0–199，槽内 +13。普通例比较原值。
    t_consumer:
    - T247
    - 1140
    - 1140
    - 40e0236f7297
    edge_definition_consumers:
      A247:
        E02: &id002
        - 445
        - 445
        - f60a644ba902
        E09: &id005
        - 452
        - 452
        - 70857abe2bd9
      B247:
        E02: &id008
        - 463
        - 463
        - e41831e720d4
        E09: &id011
        - 582
        - 582
        - 9d2565f66d44
    provenance_kind: definition_window
  Q02:
    path: mykernel/include/uapi/linux/msdos_fs.h
    symbol: msdos_dir_entry
    branch: time
    pin: a039d9803ade
    blob: bab4f2fcbc97
    file:
    - 7817
    - 215
    - 0
    - 949
    - fb6501783613
    window:
    - 180
    - 183
    - 04ff63afade3
    window_five:
    - 126
    - 4
    - 0
    - 34
    - 04ff63afade3
    claim_and_typed_use: ctime 和 cdate 均为 __le16，槽内分别 +14 与 +16。具体去向看赋值。
    t_consumer:
    - T247
    - 1141
    - 1141
    - 24c2677b498b
    edge_definition_consumers:
      A247:
        E03: &id003
        - 446
        - 446
        - 8c56e43a56df
        E04: &id004
        - 447
        - 447
        - d5fbead196d3
        E12: &id006
        - 455
        - 455
        - 100a5a237e0d
        E13: &id007
        - 456
        - 456
        - e47357058e37
      B247:
        E03: &id009
        - 480
        - 480
        - b806670b1a5e
        E04: &id010
        - 497
        - 497
        - 935db1c01bab
        E12: &id012
        - 633
        - 633
        - 2520cd73c136
        E13: &id013
        - 650
        - 650
        - 88d7d813c948
    provenance_kind: definition_window
  Q03:
    path: mykernel/include/uapi/linux/msdos_fs.h
    symbol: msdos_dir_entry
    branch: time
    pin: a039d9803ade
    blob: bab4f2fcbc97
    file:
    - 7817
    - 215
    - 0
    - 949
    - fb6501783613
    window:
    - 184
    - 185
    - 42d72355e561
    window_five:
    - 70
    - 2
    - 0
    - 17
    - 42d72355e561
    claim_and_typed_use: adate 为 __le16，槽内 +18。访问日期在两路按同名传递。
    t_consumer:
    - T247
    - 1142
    - 1142
    - 2caebe5a8fbd
    edge_definition_consumers:
      A247:
        E07: &id016
        - 450
        - 450
        - c8592b9051a8
        E14: &id019
        - 457
        - 457
        - b62c8da001a7
      B247:
        E07: &id022
        - 548
        - 548
        - 39f1321f096f
        E14: &id025
        - 667
        - 667
        - 3717d9030a7c
    provenance_kind: definition_window
  Q04:
    path: mykernel/include/uapi/linux/msdos_fs.h
    symbol: msdos_dir_entry
    branch: time
    pin: a039d9803ade
    blob: bab4f2fcbc97
    file:
    - 7817
    - 215
    - 0
    - 949
    - fb6501783613
    window:
    - 188
    - 191
    - fa6d10f0976f
    window_five:
    - 135
    - 4
    - 0
    - 34
    - fa6d10f0976f
    claim_and_typed_use: time、date、start 的同一声明和跨行注释均保留。前二者 __le16，槽内 +22 与 +24。
    t_consumer:
    - T247
    - 1143
    - 1143
    - 4fdb99e6a716
    edge_definition_consumers:
      A247:
        E05: &id014
        - 448
        - 448
        - c8893328c448
        E06: &id015
        - 449
        - 449
        - 7c1966f1bdcb
        E10: &id017
        - 453
        - 453
        - 0bb73a82ccc1
        E11: &id018
        - 454
        - 454
        - 2e702a68f9f4
      B247:
        E05: &id020
        - 514
        - 514
        - 7b5ef163627f
        E06: &id021
        - 531
        - 531
        - 8fc7b21cbe8e
        E10: &id023
        - 599
        - 599
        - 394b956cf022
        E11: &id024
        - 616
        - 616
        - 9f58b7783b70
    provenance_kind: definition_window
  Q05:
    path: mykernel/include/linux/fs/fat32.h
    symbol: FAT32_inode_info
    branch: time
    pin: a039d9803ade
    blob: f03f3c0c1ec7
    file:
    - 4376
    - 180
    - 180
    - 315
    - 663bc705798b
    window:
    - 116
    - 118
    - e2e3f2a3c935
    window_five:
    - 62
    - 3
    - 3
    - 9
    - e2e3f2a3c935
    claim_and_typed_use: 私有 create_time_cs:u8、create_date:u16、create_time:u16 按字段名定位。
    t_consumer:
    - T247
    - 1144
    - 1144
    - c6a59eb66e2d
    edge_definition_consumers:
      A247:
        E02: *id002
        E03: *id003
        E04: *id004
        E09: *id005
        E12: *id006
        E13: *id007
      B247:
        E02: *id008
        E03: *id009
        E04: *id010
        E09: *id011
        E12: *id012
        E13: *id013
    provenance_kind: definition_window
  Q06:
    path: mykernel/include/linux/fs/fat32.h
    symbol: FAT32_inode_info
    branch: time
    pin: a039d9803ade
    blob: f03f3c0c1ec7
    file:
    - 4376
    - 180
    - 180
    - 315
    - 663bc705798b
    window:
    - 120
    - 123
    - 8ec921ad2aab
    window_five:
    - 60
    - 4
    - 4
    - 9
    - 8ec921ad2aab
    claim_and_typed_use: 私有 write_date、write_time 和 access_date 均为 u16。
    t_consumer:
    - T247
    - 1145
    - 1145
    - edc2dc854858
    edge_definition_consumers:
      A247:
        E05: *id014
        E06: *id015
        E07: *id016
        E10: *id017
        E11: *id018
        E14: *id019
      B247:
        E05: *id020
        E06: *id021
        E07: *id022
        E10: *id023
        E11: *id024
        E14: *id025
    provenance_kind: definition_window
  Q07:
    path: mykernel/fs/fat/myos_fat32_namei.c
    symbol: FAT32_lookup
    branch: time
    pin: a039d9803ade
    blob: 9b834043d7c7
    file:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    window:
    - 58
    - 61
    - acb4a1dc6cd8
    window_five:
    - 67
    - 4
    - 0
    - 6
    - acb4a1dc6cd8
    claim_and_typed_use: IS_ERR(tmpde) 时置 dest_dentry 为空并转 ent_not_found。
    t_consumer:
    - T247
    - 1146
    - 1146
    - 89862c68ea66
    edge_definition_consumers:
      A247:
        E01: &id026
        - 444
        - 444
        - b67f5183dcd9
      B247:
        E01: &id027
        - 446
        - 446
        - 62a07e6345f7
    provenance_kind: definition_window
  Q08:
    path: mykernel/fs/fat/myos_fat32_namei.c
    symbol: FAT32_lookup
    branch: time
    pin: a039d9803ade
    blob: 9b834043d7c7
    file:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    window:
    - 63
    - 67
    - d46adc4972b5
    window_five:
    - 136
    - 5
    - 0
    - 7
    - d46adc4972b5
    claim_and_typed_use: 调用 fat_build_inode 后才判 IS_ERR(p)。失败置空并转 build_inode_fail。
    t_consumer:
    - T247
    - 1147
    - 1147
    - 2303b70becd6
    edge_definition_consumers:
      A247:
        E01: *id026
      B247:
        E01: *id027
    provenance_kind: definition_window
  Q09:
    path: mykernel/fs/fat/myos_fat32_namei.c
    symbol: FAT32_lookup
    branch: time
    pin: a039d9803ade
    blob: 9b834043d7c7
    file:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    window:
    - 71
    - 72
    - 7a6ccb202c6e
    window_five:
    - 103
    - 2
    - 0
    - 2
    - 7a6ccb202c6e
    claim_and_typed_use: p 的 private_idx_info 由 kzalloc 取得，再绑定给 finode。成功案假定对象可用。
    t_consumer:
    - T247
    - 1148
    - 1148
    - c3b784346dd1
    edge_definition_consumers:
      A247:
        E01: *id026
      B247:
        E01: *id027
    provenance_kind: definition_window
  Q10:
    path: mykernel/fs/fat/myos_fat32_namei.c
    symbol: FAT32_lookup
    branch: time
    pin: a039d9803ade
    blob: 9b834043d7c7
    file:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    window:
    - 78
    - 80
    - d4628c2aa429
    window_five:
    - 119
    - 3
    - 0
    - 8
    - d4628c2aa429
    claim_and_typed_use: L78–80 三次写入依次为 ctime_cs 到百分秒、ctime 到 create_date、cdate 到 create_time。
    t_consumer:
    - T247
    - 1149
    - 1149
    - 315b83618d68
    edge_definition_consumers:
      A247:
        E02: *id002
        E03: *id003
        E04: *id004
      B247:
        E02: *id008
        E03: *id009
        E04: *id010
    provenance_kind: definition_window
  Q11:
    path: mykernel/fs/fat/myos_fat32_namei.c
    symbol: FAT32_lookup
    branch: time
    pin: a039d9803ade
    blob: 9b834043d7c7
    file:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    window:
    - 81
    - 83
    - 2e51b798c529
    window_five:
    - 110
    - 3
    - 0
    - 9
    - 2e51b798c529
    claim_and_typed_use: L81–83 三次写入依次为 time 到 write_date、date 到 write_time、adate 到 access_date。
    t_consumer:
    - T247
    - 1150
    - 1150
    - 050c8636c155
    edge_definition_consumers:
      A247:
        E05: *id014
        E06: *id015
        E07: *id016
      B247:
        E05: *id020
        E06: *id021
        E07: *id022
    provenance_kind: definition_window
  Q12:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_build_slots
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 141
    - 141
    - 86c0a085d9ac
    window_five:
    - 53
    - 1
    - 0
    - 1
    - 86c0a085d9ac
    claim_and_typed_use: finode 取自传入 dir。源码先在 V141 绑定，图序表示数据依赖。
    t_consumer:
    - T247
    - 1151
    - 1151
    - 441ea68e693f
    edge_definition_consumers:
      A247:
        E09: *id005
        E10: *id017
        E11: *id018
        E12: *id006
        E13: *id007
        E14: *id019
      B247:
        E09: *id011
        E10: *id023
        E11: *id024
        E12: *id012
        E13: *id013
        E14: *id025
    provenance_kind: definition_window
  Q13:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_add_entry
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 206
    - 208
    - d3e927e2da06
    window_five:
    - 77
    - 3
    - 0
    - 4
    - d3e927e2da06
    claim_and_typed_use: 先取无符号长度，再判零长并返 -ENOENT。此时未取 slots 分配。
    t_consumer:
    - T247
    - 1152
    - 1152
    - d25f08a4dc40
    edge_definition_consumers:
      A247:
        E08: &id028
        - 451
        - 451
        - 46d5f847ccb5
      B247:
        E08: &id029
        - 565
        - 565
        - b51dda08bcf3
    provenance_kind: definition_window
  Q14:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_add_entry
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 210
    - 214
    - a4691e7cb239
    window_five:
    - 190
    - 5
    - 0
    - 5
    - a4691e7cb239
    claim_and_typed_use: 以 MSDOS_SLOTS 个短项大小分配槽。空时 -ENOMEM，成功才调构造。
    t_consumer:
    - T247
    - 1153
    - 1153
    - 442f57d08a7e
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
  Q15:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: myos_vfat_create_shortname
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 95
    - 95
    - f54f21b42178
    window_five:
    - 18
    - 1
    - 0
    - 1
    - f54f21b42178
    claim_and_typed_use: 辅助函数 ret_val 的初值为 int 0。
    t_consumer:
    - T247
    - 1154
    - 1154
    - d0044fb233f8
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
  Q16:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: myos_vfat_create_shortname
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 109
    - 113
    - a2d7f7cab826
    window_five:
    - 76
    - 5
    - 0
    - 7
    - a2d7f7cab826
    claim_and_typed_use: 短名 len<=8 仍可复制字符，ret_val=1 是注释。题给普通例使用实际 0。
    t_consumer:
    - T247
    - 1155
    - 1155
    - 6f32d2365774
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: comment_and_live_body
  Q17:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: myos_vfat_create_shortname
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 124
    - 124
    - 4ea9c726edac
    window_five:
    - 17
    - 1
    - 0
    - 1
    - 4ea9c726edac
    claim_and_typed_use: 返回原 int ret_val。E08 独立使用这个结果。
    t_consumer:
    - T247
    - 1156
    - 1156
    - abe170259a6b
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
  Q18:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_build_slots
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 149
    - 153
    - f49c20a59eda
    window_five:
    - 143
    - 5
    - 0
    - 7
    - f49c20a59eda
    claim_and_typed_use: 负返回转出，等于 1 时转短项基址。两守卫留在证据，当前例未取。
    t_consumer:
    - T247
    - 1157
    - 1157
    - 5c2e06017154
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
  Q19:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_build_slots
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 161
    - 164
    - cb6803a39d77
    window_five:
    - 166
    - 4
    - 0
    - 4
    - cb6803a39d77
    claim_and_typed_use: 成功视图的长槽计数是 (len+12)/13，ps 每长槽前进一步。
    t_consumer:
    - T247
    - 1158
    - 1158
    - 165e007b318e
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
  Q20:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_build_slots
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 176
    - 180
    - 69e3a4ac796a
    window_five:
    - 97
    - 5
    - 0
    - 3
    - 69e3a4ac796a
    claim_and_typed_use: 长槽结束后把 ps 转短项指针，计数加一。输出是零基索引及总槽。
    t_consumer:
    - T247
    - 1159
    - 1159
    - 43c489808889
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: comment_and_live_body
  Q21:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_build_slots
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 184
    - 186
    - 91039a17e99f
    window_five:
    - 106
    - 3
    - 0
    - 8
    - 91039a17e99f
    claim_and_typed_use: 新项先写 ctime_cs、time、date，右值依次是父 create_time_cs、write_time、write_date。
    t_consumer:
    - T247
    - 1160
    - 1160
    - 04e11a7d9ff1
    edge_definition_consumers:
      A247:
        E09: *id005
        E10: *id017
        E11: *id018
      B247:
        E09: *id011
        E10: *id023
        E11: *id024
    provenance_kind: definition_window
  Q22:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_build_slots
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 187
    - 189
    - a440bca8f1a4
    window_five:
    - 105
    - 3
    - 0
    - 9
    - a440bca8f1a4
    claim_and_typed_use: 其后写 ctime、cdate、adate，右值依次是父 create_time、create_date、access_date。
    t_consumer:
    - T247
    - 1161
    - 1161
    - e80cdb0cba5c
    edge_definition_consumers:
      A247:
        E12: *id006
        E13: *id007
        E14: *id019
      B247:
        E12: *id012
        E13: *id013
        E14: *id025
    provenance_kind: definition_window
  Q23:
    path: mykernel/fs/fat/myos_fat32.c
    symbol: read_fat32_superblock
    branch: time
    pin: a039d9803ade
    blob: 447307aaa4b1
    file:
    - 13764
    - 509
    - 509
    - 626
    - 04503a4f9a52
    window:
    - 491
    - 494
    - bc08f4ddcc7b
    window_five:
    - 106
    - 4
    - 4
    - 4
    - bc08f4ddcc7b
    claim_and_typed_use: 根这段给 create_date、create_time、write_date、write_time 四个 u16 零。另两个无局部值。
    t_consumer:
    - T247
    - 1162
    - 1162
    - 378df3eb6466
    edge_definition_consumers:
      A247:
        E09: *id005
        E10: *id017
        E11: *id018
        E12: *id006
        E13: *id007
        E14: *id019
      B247:
        E09: *id011
        E10: *id023
        E11: *id024
        E12: *id012
        E13: *id013
        E14: *id025
    provenance_kind: definition_window
  Q24:
    path: mykernel/fs/fat/inode.c
    symbol: fat_fill_inode
    branch: time
    pin: a039d9803ade
    blob: bd107a4e31a2
    file:
    - 16649
    - 630
    - 0
    - 716
    - df61f4e8397e
    window:
    - 192
    - 196
    - 2b021b8bb5a0
    window_five:
    - 278
    - 5
    - 0
    - 7
    - 2b021b8bb5a0
    claim_and_typed_use: Unix inode 换时行全是注释。I192–199 界定未导出活动换时结果。
    t_consumer:
    - T247
    - 1163
    - 1163
    - 8b25cd66a119
    edge_definition_consumers:
      A247: {}
      B247: {}
    provenance_kind: comment_inside_definition
  Q25:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_striptail_len
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 49
    - 53
    - f1e788f07620
    window_five:
    - 127
    - 5
    - 0
    - 6
    - f1e788f07620
    claim_and_typed_use: 从 qname->len 开始逐个剪尾点，内部点保留。题给是 ASCII。
    t_consumer:
    - T247
    - 1164
    - 1164
    - c2ba753a670c
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
  Q26:
    path: mykernel/include/uapi/linux/msdos_fs.h
    symbol: msdos_dir_entry
    branch: time
    pin: a039d9803ade
    blob: bab4f2fcbc97
    file:
    - 7817
    - 215
    - 0
    - 949
    - fb6501783613
    window:
    - 192
    - 194
    - 5f23dec0f944
    window_five:
    - 112
    - 3
    - 0
    - 18
    - 5f23dec0f944
    claim_and_typed_use: size 的 __le32 成员及 packed 收束给出 32 字节，size 无本期模型事件。
    t_consumer:
    - T247
    - 1165
    - 1165
    - af93d8e5f976
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
  Q27:
    path: mykernel/fs/fat/myos_fat32_namei.c
    symbol: vfat_dir_inode_operations
    branch: time
    pin: a039d9803ade
    blob: 9b834043d7c7
    file:
    - 5258
    - 208
    - 0
    - 210
    - 0101e46d0637
    window:
    - 199
    - 203
    - 635a3c265207
    window_five:
    - 116
    - 5
    - 0
    - 3
    - 635a3c265207
    claim_and_typed_use: 目录操作表初始化同时绑定 create、lookup、mkdir，保留三入口身份。
    t_consumer:
    - T247
    - 1166
    - 1166
    - c4479b0d2209
    edge_definition_consumers:
      A247: {}
      B247: {}
    provenance_kind: initialized_struct_object_definition
  Q28:
    path: mykernel/fs/fat/myos_fat32.c
    symbol: read_fat32_superblock
    branch: time
    pin: a039d9803ade
    blob: 447307aaa4b1
    file:
    - 13764
    - 509
    - 509
    - 626
    - 04503a4f9a52
    window:
    - 485
    - 487
    - 6802d6de241b
    window_five:
    - 186
    - 3
    - 3
    - 3
    - 6802d6de241b
    claim_and_typed_use: 根项 private_idx_info 用 kmalloc，finode 指向根 inode 的该私有对象。
    t_consumer:
    - T247
    - 1167
    - 1167
    - 4b8ca5b9a019
    edge_definition_consumers:
      A247:
        E09: *id005
        E10: *id017
        E11: *id018
        E12: *id006
        E13: *id007
        E14: *id019
      B247:
        E09: *id011
        E10: *id023
        E11: *id024
        E12: *id012
        E13: *id013
        E14: *id025
    provenance_kind: comment_and_live_body
  Q29:
    path: mykernel/fs/fat/namei_vfat.c
    symbol: vfat_add_entry
    branch: time
    pin: a039d9803ade
    blob: ab8f748f3b82
    file:
    - 7966
    - 322
    - 0
    - 298
    - 6542e80090fd
    window:
    - 214
    - 218
    - 54b23c8bcbe0
    window_five:
    - 156
    - 5
    - 0
    - 5
    - 54b23c8bcbe0
    claim_and_typed_use: 构造成功后把 dir、slots、nr_slots 交 fat_add_entries，界定缓冲区交接。
    t_consumer:
    - T247
    - 1168
    - 1168
    - 6cd2a776590b
    edge_definition_consumers:
      A247:
        E08: *id028
      B247:
        E08: *id029
    provenance_kind: definition_window
direct_repair_input_return:
  ordinal: 652
  physical: 653
  utc: '2026-12-27T13:56:37.583Z'
  sha256_short12: f3d2bebba240
formal_P6_slots: 29
---

# 固定原证与独立补证

源码版本、各原行的含尾字节、T 的有型用处及 A/B 两图的真实边在本件头和以下窗口逐项对应。直接 master 与 time 的六份主要源对象相同，以实际 ref 和提交区别。历史 master 只作留存对照。

Q24 对应函数内注释，说明该窗口无活动换时。Q16 含未启用的 ret_val 注释。Q18 保留源码守卫，题给成功路径取实际 0。Q27 包含结构对象操作表的定义首行和已初始化成员。

## 29 个固定原窗

### Q01

[VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]
```c
		__u8	ctime_cs;			/* Creation time, centiseconds (0-199)
										-DIR_CrtTimeTenth- */
```

含尾五数 [90,2,0,16,"3bbdfc0958a1"]。ctime_cs 声明为 __u8，注释是 0–199，槽内 +13。普通例比较原值。 T 的消费位置为 T247.L1140/40e0236f7297。

### Q02

[VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]
```c
		__le16	ctime;				/* Creation time
										-DIR_CrtTime- */
		__le16	cdate;				/* Creation date
										-DIR_CrtDate- */
```

含尾五数 [126,4,0,34,"04ff63afade3"]。ctime 和 cdate 均为 __le16，槽内分别 +14 与 +16。具体去向看赋值。 T 的消费位置为 T247.L1141/24c2677b498b。

### Q03

[VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]
```c
		__le16	adate;				/* Last access date
										-DIR_LastAccDate- */
```

含尾五数 [70,2,0,17,"42d72355e561"]。adate 为 __le16，槽内 +18。访问日期在两路按同名传递。 T 的消费位置为 T247.L1142/2caebe5a8fbd。

### Q04

[VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]
```c
		__le16	time,date,start;	/* time, date and first cluster
										-DIR_WrtTime-
										-DIR_WrtDate-
										-DIR_FstClusLO- */
```

含尾五数 [135,4,0,34,"fa6d10f0976f"]。time、date、start 的同一声明和跨行注释均保留。前二者 __le16，槽内 +22 与 +24。 T 的消费位置为 T247.L1143/4fdb99e6a716。

### Q05

[VERIFIED mykernel/include/linux/fs/fat32.h::FAT32_inode_info]
```c
		u8	create_time_cs;
		u16	create_date;
		u16	create_time;
```

含尾五数 [62,3,3,9,"e2e3f2a3c935"]。私有 create_time_cs:u8、create_date:u16、create_time:u16 按字段名定位。 T 的消费位置为 T247.L1144/c6a59eb66e2d。

### Q06

[VERIFIED mykernel/include/linux/fs/fat32.h::FAT32_inode_info]
```c
		u16	write_date;
		u16	write_time;

		u16	access_date;
```

含尾五数 [60,4,4,9,"8ec921ad2aab"]。私有 write_date、write_time 和 access_date 均为 u16。 T 的消费位置为 T247.L1145/edc2dc854858。

### Q07

[VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]
```c
	if (IS_ERR(tmpde))
	{
		dest_dentry = NULL;
		goto ent_not_found;
```

含尾五数 [67,4,0,6,"acb4a1dc6cd8"]。IS_ERR(tmpde) 时置 dest_dentry 为空并转 ent_not_found。 T 的消费位置为 T247.L1146/89862c68ea66。

### Q08

[VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]
```c
	p = fat_build_inode(parent_inode->i_sb, (msdos_dirent_s *)tmpde, 0);
	if (IS_ERR(p))
	{
		dest_dentry = NULL;
		goto build_inode_fail;
```

含尾五数 [136,5,0,7,"d46adc4972b5"]。调用 fat_build_inode 后才判 IS_ERR(p)。失败置空并转 build_inode_fail。 T 的消费位置为 T247.L1147/2303b70becd6。

### Q09

[VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]
```c
	p->private_idx_info = kzalloc(sizeof(FAT32_inode_info_s), GFP_KERNEL);
	finode = p->private_idx_info;
```

含尾五数 [103,2,0,2,"7a6ccb202c6e"]。p 的 private_idx_info 由 kzalloc 取得，再绑定给 finode。成功案假定对象可用。 T 的消费位置为 T247.L1148/c3b784346dd1。

### Q10

[VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]
```c
	finode->create_time_cs	= tmpde->ctime_cs;
	finode->create_date		= tmpde->ctime;
	finode->create_time		= tmpde->cdate;
```

含尾五数 [119,3,0,8,"d4628c2aa429"]。L78–80 三次写入依次为 ctime_cs 到百分秒、ctime 到 create_date、cdate 到 create_time。 T 的消费位置为 T247.L1149/315b83618d68。

### Q11

[VERIFIED mykernel/fs/fat/myos_fat32_namei.c::FAT32_lookup]
```c
	finode->write_date		= tmpde->time;
	finode->write_time		= tmpde->date;
	finode->access_date		= tmpde->adate;
```

含尾五数 [110,3,0,9,"2e51b798c529"]。L81–83 三次写入依次为 time 到 write_date、date 到 write_time、adate 到 access_date。 T 的消费位置为 T247.L1150/050c8636c155。

### Q12

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	FAT32_inode_info_s *finode = dir->private_idx_info;
```

含尾五数 [53,1,0,1,"86c0a085d9ac"]。finode 取自传入 dir。源码先在 V141 绑定，图序表示数据依赖。 T 的消费位置为 T247.L1151/441ea68e693f。

### Q13

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_add_entry]
```c
	len = vfat_striptail_len((qstr_s *)qname);
	if (len == 0)
		return -ENOENT;
```

含尾五数 [77,3,0,4,"d3e927e2da06"]。先取无符号长度，再判零长并返 -ENOENT。此时未取 slots 分配。 T 的消费位置为 T247.L1152/d25f08a4dc40。

### Q14

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_add_entry]
```c
	slots = kzalloc(MSDOS_SLOTS * sizeof(msdos_dirent_s), GFP_KERNEL);
	if (slots == NULL)
		return -ENOMEM;

	err = vfat_build_slots(dir, qname->name, len, is_dir, cluster, slots, &nr_slots);
```

含尾五数 [190,5,0,5,"a4691e7cb239"]。以 MSDOS_SLOTS 个短项大小分配槽。空时 -ENOMEM，成功才调构造。 T 的消费位置为 T247.L1153/442f57d08a7e。

### Q15

[VERIFIED mykernel/fs/fat/namei_vfat.c::myos_vfat_create_shortname]
```c
	int ret_val = 0;
```

含尾五数 [18,1,0,1,"f54f21b42178"]。辅助函数 ret_val 的初值为 int 0。 T 的消费位置为 T247.L1154/d0044fb233f8。

### Q16

[VERIFIED mykernel/fs/fat/namei_vfat.c::myos_vfat_create_shortname]
```c
	if (len <= 8)
	{
		memcpy(name_res, name_upper, len);
		// ret_val = 1;
	}
```

含尾五数 [76,5,0,7,"a2d7f7cab826"]。短名 len<=8 仍可复制字符，ret_val=1 是注释。题给普通例使用实际 0。 T 的消费位置为 T247.L1155/6f32d2365774。

### Q17

[VERIFIED mykernel/fs/fat/namei_vfat.c::myos_vfat_create_shortname]
```c
	return ret_val;
```

含尾五数 [17,1,0,1,"4ea9c726edac"]。返回原 int ret_val。E08 独立使用这个结果。 T 的消费位置为 T247.L1156/abe170259a6b。

### Q18

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	err = myos_vfat_create_shortname(name, len, msdos_name);
	if (err < 0)
		goto out_free;
	else if (err == 1) {
		de = (msdos_dirent_s *)slots;
```

含尾五数 [143,5,0,7,"f49c20a59eda"]。负返回转出，等于 1 时转短项基址。两守卫留在证据，当前例未取。 T 的消费位置为 T247.L1157/5c2e06017154。

### Q19

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	*nr_slots = (len + 12) / 13;
	char *namebuf = kzalloc(*nr_slots * 13, GFP_KERNEL);
	memcpy(namebuf, name, len);
	for (ps = slots, i = *nr_slots; i > 0; i--, ps++) {
```

含尾五数 [166,4,0,4,"cb6803a39d77"]。成功视图的长槽计数是 (len+12)/13，ps 每长槽前进一步。 T 的消费位置为 T247.L1158/165e007b318e。

### Q20

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	de = (msdos_dirent_s *)ps;

shortname:
	/* build the entry of 8.3 alias name */
	(*nr_slots)++;
```

含尾五数 [97,5,0,3,"69e3a4ac796a"]。长槽结束后把 ps 转短项指针，计数加一。输出是零基索引及总槽。 T 的消费位置为 T247.L1159/43c489808889。

### Q21

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	de->ctime_cs	= finode->create_time_cs;
	de->time		= finode->write_time;
	de->date		= finode->write_date;
```

含尾五数 [106,3,0,8,"91039a17e99f"]。新项先写 ctime_cs、time、date，右值依次是父 create_time_cs、write_time、write_date。 T 的消费位置为 T247.L1160/04e11a7d9ff1。

### Q22

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	de->ctime		= finode->create_time;
	de->cdate		= finode->create_date;
	de->adate		= finode->access_date;
```

含尾五数 [105,3,0,9,"a440bca8f1a4"]。其后写 ctime、cdate、adate，右值依次是父 create_time、create_date、access_date。 T 的消费位置为 T247.L1161/e80cdb0cba5c。

### Q23

[VERIFIED mykernel/fs/fat/myos_fat32.c::read_fat32_superblock]
```c
	finode->create_date = 0;
	finode->create_time = 0;
	finode->write_date = 0;
	finode->write_time = 0;
```

含尾五数 [106,4,4,4,"bc08f4ddcc7b"]。根这段给 create_date、create_time、write_date、write_time 四个 u16 零。另两个无局部值。 T 的消费位置为 T247.L1162/378df3eb6466。

### Q24

[VERIFIED mykernel/fs/fat/inode.c::fat_fill_inode]
```c
	// fat_time_fat2unix(sbi, &inode->i_mtime, de->time, de->date, 0);
	// inode_set_ctime_to_ts(inode, inode->i_mtime);
	// if (sbi->options.isvfat) {
	// 	fat_time_fat2unix(sbi, &inode->i_atime, 0, de->adate, 0);
	// 	fat_time_fat2unix(sbi, &MSDOS_I(inode)->i_crtime, de->ctime,
```

含尾五数 [278,5,0,7,"2b021b8bb5a0"]。Unix inode 换时行全是注释。I192–199 界定未导出活动换时结果。 T 的消费位置为 T247.L1163/8b25cd66a119。

### Q25

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_striptail_len]
```c
	size_t len = qname->len;
	const unsigned char *name = qname->name;
	while (len && name[len - 1] == '.')
		len--;
	return len;
```

含尾五数 [127,5,0,6,"f1e788f07620"]。从 qname->len 开始逐个剪尾点，内部点保留。题给是 ASCII。 T 的消费位置为 T247.L1164/c2ba753a670c。

### Q26

[VERIFIED mykernel/include/uapi/linux/msdos_fs.h::msdos_dir_entry]
```c
		__le32	size;				/* file size (in bytes)
										-DIR_FileSize- */
	}__attribute__((packed)) msdos_dirent_s;
```

含尾五数 [112,3,0,18,"5f23dec0f944"]。size 的 __le32 成员及 packed 收束给出 32 字节，size 无本期模型事件。 T 的消费位置为 T247.L1165/af93d8e5f976。

### Q27

[VERIFIED mykernel/fs/fat/myos_fat32_namei.c::vfat_dir_inode_operations]
```c
inode_ops_s vfat_dir_inode_operations = 
{
	.create = FAT32_create,
	.lookup = FAT32_lookup,
	.mkdir = FAT32_mkdir,
```

含尾五数 [116,5,0,3,"635a3c265207"]。目录操作表初始化同时绑定 create、lookup、mkdir，保留三入口身份。 T 的消费位置为 T247.L1166/c4479b0d2209。

### Q28

[VERIFIED mykernel/fs/fat/myos_fat32.c::read_fat32_superblock]
```c
	//fat32 root inode
	sbp->s_root->d_inode->private_idx_info = kmalloc(sizeof(FAT32_inode_info_s), GFP_KERNEL);
	finode = (FAT32_inode_info_s *)sbp->s_root->d_inode->private_idx_info;
```

含尾五数 [186,3,3,3,"6802d6de241b"]。根项 private_idx_info 用 kmalloc，finode 指向根 inode 的该私有对象。 T 的消费位置为 T247.L1167/4b8ca5b9a019。

### Q29

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_add_entry]
```c
	err = vfat_build_slots(dir, qname->name, len, is_dir, cluster, slots, &nr_slots);
	if (err)
		goto cleanup;

	err = fat_add_entries(dir, slots, nr_slots);
```

含尾五数 [156,5,0,5,"54b23c8bcbe0"]。构造成功后把 dir、slots、nr_slots 交 fat_add_entries，界定缓冲区交接。 T 的消费位置为 T247.L1168/6cd2a776590b。

## 两图定义、位置及源码版本

```json
{"fixed_sources":{"U":{"time":{"path":"mykernel/include/uapi/linux/msdos_fs.h","pin":"a039d9803ade","blob":"bab4f2fcbc97","five":[7817,215,0,949,"fb6501783613"],"ranges":[{"window":[29,29,"8abcfeabea94"],"five":[72,1,0,6,"8abcfeabea94"]},{"window":[55,56,"bf474ddc7a12"],"five":[129,2,0,16,"bf474ddc7a12"]},{"window":[171,194,"0ed85007d176"],"five":[855,24,0,184,"0ed85007d176"]},{"window":[197,214,"efc8a7619807"],"five":[659,18,0,130,"efc8a7619807"]}]},"direct_master":{"path":"mykernel/include/uapi/linux/msdos_fs.h","pin":"265f8a5a04cd","blob":"bab4f2fcbc97","five":[7817,215,0,949,"fb6501783613"],"ranges":[{"window":[29,29,"8abcfeabea94"],"five":[72,1,0,6,"8abcfeabea94"]},{"window":[55,56,"bf474ddc7a12"],"five":[129,2,0,16,"bf474ddc7a12"]},{"window":[171,194,"0ed85007d176"],"five":[855,24,0,184,"0ed85007d176"]},{"window":[197,214,"efc8a7619807"],"five":[659,18,0,130,"efc8a7619807"]}]},"historical_master":{"path":"mykernel/include/uapi/linux/msdos_fs.h","pin":"e8e60cd19540","blob":"bab4f2fcbc97","five":[7817,215,0,949,"fb6501783613"],"ranges":[{"window":[29,29,"8abcfeabea94"],"five":[72,1,0,6,"8abcfeabea94"]},{"window":[55,56,"bf474ddc7a12"],"five":[129,2,0,16,"bf474ddc7a12"]},{"window":[171,194,"0ed85007d176"],"five":[855,24,0,184,"0ed85007d176"]},{"window":[197,214,"efc8a7619807"],"five":[659,18,0,130,"efc8a7619807"]}]}},"F":{"time":{"path":"mykernel/include/linux/fs/fat32.h","pin":"a039d9803ade","blob":"f03f3c0c1ec7","five":[4376,180,180,315,"663bc705798b"],"ranges":[{"window":[106,124,"2ff32eca3690"],"five":[478,19,19,43,"2ff32eca3690"]}]},"direct_master":{"path":"mykernel/include/linux/fs/fat32.h","pin":"265f8a5a04cd","blob":"f03f3c0c1ec7","five":[4376,180,180,315,"663bc705798b"],"ranges":[{"window":[106,124,"2ff32eca3690"],"five":[478,19,19,43,"2ff32eca3690"]}]},"historical_master":{"path":"mykernel/include/linux/fs/fat32.h","pin":"e8e60cd19540","blob":"f03f3c0c1ec7","five":[4376,180,180,315,"663bc705798b"],"ranges":[{"window":[106,124,"2ff32eca3690"],"five":[478,19,19,43,"2ff32eca3690"]}]}},"L":{"time":{"path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","five":[5258,208,0,210,"0101e46d0637"],"ranges":[{"window":[14,33,"a3e59465c980"],"five":[712,20,0,18,"a3e59465c980"]},{"window":[42,68,"94695e971966"],"five":[603,27,0,48,"94695e971966"]},{"window":[69,95,"cec9787c1372"],"five":[869,27,0,42,"cec9787c1372"]},{"window":[98,111,"479be588ffb3"],"five":[325,14,0,11,"479be588ffb3"]},{"window":[113,125,"d0bcc9b6f257"],"five":[289,13,0,11,"d0bcc9b6f257"]},{"window":[199,203,"635a3c265207"],"five":[116,5,0,3,"635a3c265207"]}]},"direct_master":{"path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"265f8a5a04cd","blob":"9b834043d7c7","five":[5258,208,0,210,"0101e46d0637"],"ranges":[{"window":[14,33,"a3e59465c980"],"five":[712,20,0,18,"a3e59465c980"]},{"window":[42,68,"94695e971966"],"five":[603,27,0,48,"94695e971966"]},{"window":[69,95,"cec9787c1372"],"five":[869,27,0,42,"cec9787c1372"]},{"window":[98,111,"479be588ffb3"],"five":[325,14,0,11,"479be588ffb3"]},{"window":[113,125,"d0bcc9b6f257"],"five":[289,13,0,11,"d0bcc9b6f257"]},{"window":[199,203,"635a3c265207"],"five":[116,5,0,3,"635a3c265207"]}]},"historical_master":{"path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"e8e60cd19540","blob":"9b834043d7c7","five":[5258,208,0,210,"0101e46d0637"],"ranges":[{"window":[14,33,"a3e59465c980"],"five":[712,20,0,18,"a3e59465c980"]},{"window":[42,68,"94695e971966"],"five":[603,27,0,48,"94695e971966"]},{"window":[69,95,"cec9787c1372"],"five":[869,27,0,42,"cec9787c1372"]},{"window":[98,111,"479be588ffb3"],"five":[325,14,0,11,"479be588ffb3"]},{"window":[113,125,"d0bcc9b6f257"],"five":[289,13,0,11,"d0bcc9b6f257"]},{"window":[199,203,"635a3c265207"],"five":[116,5,0,3,"635a3c265207"]}]}},"V":{"time":{"path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","five":[7966,322,0,298,"6542e80090fd"],"ranges":[{"window":[47,54,"e4d90e19b36a"],"five":[185,8,0,6,"e4d90e19b36a"]},{"window":[93,125,"44ba665f66e7"],"five":[745,33,0,38,"44ba665f66e7"]},{"window":[136,147,"13b7eca0d0fe"],"five":[356,12,0,10,"13b7eca0d0fe"]},{"window":[149,155,"b1f6f3603a55"],"five":[172,7,0,11,"b1f6f3603a55"]},{"window":[158,180,"b8bcf7b75831"],"five":[650,23,0,29,"b8bcf7b75831"]},{"window":[181,193,"9791e95b5323"],"five":[394,13,0,27,"9791e95b5323"]},{"window":[199,222,"19dd57e2484a"],"five":[551,24,0,20,"19dd57e2484a"]}]},"direct_master":{"path":"mykernel/fs/fat/namei_vfat.c","pin":"265f8a5a04cd","blob":"ab8f748f3b82","five":[7966,322,0,298,"6542e80090fd"],"ranges":[{"window":[47,54,"e4d90e19b36a"],"five":[185,8,0,6,"e4d90e19b36a"]},{"window":[93,125,"44ba665f66e7"],"five":[745,33,0,38,"44ba665f66e7"]},{"window":[136,147,"13b7eca0d0fe"],"five":[356,12,0,10,"13b7eca0d0fe"]},{"window":[149,155,"b1f6f3603a55"],"five":[172,7,0,11,"b1f6f3603a55"]},{"window":[158,180,"b8bcf7b75831"],"five":[650,23,0,29,"b8bcf7b75831"]},{"window":[181,193,"9791e95b5323"],"five":[394,13,0,27,"9791e95b5323"]},{"window":[199,222,"19dd57e2484a"],"five":[551,24,0,20,"19dd57e2484a"]}]},"historical_master":{"path":"mykernel/fs/fat/namei_vfat.c","pin":"e8e60cd19540","blob":"ab8f748f3b82","five":[7966,322,0,298,"6542e80090fd"],"ranges":[{"window":[47,54,"e4d90e19b36a"],"five":[185,8,0,6,"e4d90e19b36a"]},{"window":[93,125,"44ba665f66e7"],"five":[745,33,0,38,"44ba665f66e7"]},{"window":[136,147,"13b7eca0d0fe"],"five":[356,12,0,10,"13b7eca0d0fe"]},{"window":[149,155,"b1f6f3603a55"],"five":[172,7,0,11,"b1f6f3603a55"]},{"window":[158,180,"b8bcf7b75831"],"five":[650,23,0,29,"b8bcf7b75831"]},{"window":[181,193,"9791e95b5323"],"five":[394,13,0,27,"9791e95b5323"]},{"window":[199,222,"19dd57e2484a"],"five":[551,24,0,20,"19dd57e2484a"]}]}},"S":{"time":{"path":"mykernel/fs/fat/myos_fat32.c","pin":"a039d9803ade","blob":"447307aaa4b1","five":[13764,509,509,626,"04503a4f9a52"],"ranges":[{"window":[421,427,"18ba3714d706"],"five":[200,7,7,4,"18ba3714d706"]},{"window":[473,477,"b29b116f1ff1"],"five":[198,5,5,4,"b29b116f1ff1"]},{"window":[485,494,"64362cc86970"],"five":[400,10,10,10,"64362cc86970"]}]},"direct_master":{"path":"mykernel/fs/fat/myos_fat32.c","pin":"265f8a5a04cd","blob":"447307aaa4b1","five":[13764,509,509,626,"04503a4f9a52"],"ranges":[{"window":[421,427,"18ba3714d706"],"five":[200,7,7,4,"18ba3714d706"]},{"window":[473,477,"b29b116f1ff1"],"five":[198,5,5,4,"b29b116f1ff1"]},{"window":[485,494,"64362cc86970"],"five":[400,10,10,10,"64362cc86970"]}]},"historical_master":{"path":"mykernel/fs/fat/myos_fat32.c","pin":"e8e60cd19540","blob":"6224f1561032","five":[13867,502,502,625,"995e7f5367ea"],"ranges":[{"window":[484,487,"bc08f4ddcc7b"],"five":[106,4,4,4,"bc08f4ddcc7b"]}]}},"I":{"time":{"path":"mykernel/fs/fat/inode.c","pin":"a039d9803ade","blob":"bd107a4e31a2","five":[16649,630,0,716,"df61f4e8397e"],"ranges":[{"window":[139,145,"920dbf69c568"],"five":[168,7,0,4,"920dbf69c568"]},{"window":[151,179,"4a3ef67604c7"],"five":[1099,29,0,67,"4a3ef67604c7"]},{"window":[192,199,"d4d4b2835228"],"five":[388,8,0,14,"d4d4b2835228"]},{"window":[204,219,"60d0fc57fa2f"],"five":[334,16,0,20,"60d0fc57fa2f"]}]},"direct_master":{"path":"mykernel/fs/fat/inode.c","pin":"265f8a5a04cd","blob":"bd107a4e31a2","five":[16649,630,0,716,"df61f4e8397e"],"ranges":[{"window":[139,145,"920dbf69c568"],"five":[168,7,0,4,"920dbf69c568"]},{"window":[151,179,"4a3ef67604c7"],"five":[1099,29,0,67,"4a3ef67604c7"]},{"window":[192,199,"d4d4b2835228"],"five":[388,8,0,14,"d4d4b2835228"]},{"window":[204,219,"60d0fc57fa2f"],"five":[334,16,0,20,"60d0fc57fa2f"]}]},"historical_master":{"path":"mykernel/fs/fat/inode.c","pin":"e8e60cd19540","blob":"bd107a4e31a2","five":[16649,630,0,716,"df61f4e8397e"],"ranges":[{"window":[139,145,"920dbf69c568"],"five":[168,7,0,4,"920dbf69c568"]},{"window":[151,179,"4a3ef67604c7"],"five":[1099,29,0,67,"4a3ef67604c7"]},{"window":[192,199,"d4d4b2835228"],"five":[388,8,0,14,"d4d4b2835228"]},{"window":[204,219,"60d0fc57fa2f"],"five":[334,16,0,20,"60d0fc57fa2f"]}]}},"Y":{"time":{"path":"mykernel/include/uapi/linux/types.h","pin":"a039d9803ade","blob":"a4b78ee2a072","five":[1984,66,0,105,"c5be57340275"],"ranges":[{"window":[25,32,"ceb836482b15"],"five":[176,8,0,17,"ceb836482b15"]}]},"direct_master":{"path":"mykernel/include/uapi/linux/types.h","pin":"265f8a5a04cd","blob":"a4b78ee2a072","five":[1984,66,0,105,"c5be57340275"],"ranges":[{"window":[25,32,"ceb836482b15"],"five":[176,8,0,17,"ceb836482b15"]}]},"historical_master":{"path":"mykernel/include/uapi/linux/types.h","pin":"e8e60cd19540","blob":"a4b78ee2a072","five":[1984,66,0,105,"c5be57340275"],"ranges":[{"window":[25,32,"ceb836482b15"],"five":[176,8,0,17,"ceb836482b15"]}]}},"Z":{"time":{"path":"mykernel/include/uapi/asm-generic/int-ll64.h","pin":"a039d9803ade","blob":"14802a5ae5f4","five":[874,38,0,53,"99eec9bd74a3"],"ranges":[{"window":[20,24,"65023a8692ae"],"five":[122,5,0,13,"65023a8692ae"]}]},"direct_master":{"path":"mykernel/include/uapi/asm-generic/int-ll64.h","pin":"265f8a5a04cd","blob":"14802a5ae5f4","five":[874,38,0,53,"99eec9bd74a3"],"ranges":[{"window":[20,24,"65023a8692ae"],"five":[122,5,0,13,"65023a8692ae"]}]},"historical_master":{"path":"mykernel/include/uapi/asm-generic/int-ll64.h","pin":"e8e60cd19540","blob":"14802a5ae5f4","five":[874,38,0,53,"99eec9bd74a3"],"ranges":[{"window":[20,24,"65023a8692ae"],"five":[122,5,0,13,"65023a8692ae"]}]}},"K":{"time":{"path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","pin":"a039d9803ade","blob":"101d49bbd30f","five":[906,41,0,79,"e169e4f1c4f8"],"ranges":[{"window":[13,17,"1db578c441d2"],"five":[102,5,0,13,"1db578c441d2"]}]},"direct_master":{"path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","pin":"265f8a5a04cd","blob":"101d49bbd30f","five":[906,41,0,79,"e169e4f1c4f8"],"ranges":[{"window":[13,17,"1db578c441d2"],"five":[102,5,0,13,"1db578c441d2"]}]},"historical_master":{"path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","pin":"e8e60cd19540","blob":"101d49bbd30f","five":[906,41,0,79,"e169e4f1c4f8"],"ranges":[{"window":[13,17,"1db578c441d2"],"five":[102,5,0,13,"1db578c441d2"]}]}}},"all_case_consumers":{"C01":{"A247":{"E01":[460,460,"8af5ff60e4f2"],"E02":[461,461,"6ffcdda7de97"],"E03":[462,462,"a3270152d630"],"E04":[463,463,"b18ded35575e"],"E05":[464,464,"08391a2b24c2"],"E06":[465,465,"d801e31c61eb"],"E07":[466,466,"bd6669edac10"],"E08":[467,467,"35301eacaba3"],"E09":[468,468,"cfdd1e2c4784"],"E10":[469,469,"b7457a80fb3a"],"E11":[470,470,"08f17f640cb2"],"E12":[471,471,"41cb3707ecb5"],"E13":[472,472,"72888f6f8f66"],"E14":[473,473,"1f609c49ce45"]},"B247":{"E01":[447,447,"af34690cc19c"],"E02":[464,464,"ef1fd7f58265"],"E03":[481,481,"3f4b6fb8ff1c"],"E04":[498,498,"30d596da551d"],"E05":[515,515,"3ae261d80abe"],"E06":[532,532,"8b13da12b8e5"],"E07":[549,549,"43c7e887cf8a"],"E08":[566,566,"89d0d87d7ad4"],"E09":[583,583,"6f949d7de98d"],"E10":[600,600,"96549417fb3d"],"E11":[617,617,"bb9a727e5b3d"],"E12":[634,634,"51356aa55daf"],"E13":[651,651,"c470158e9c6d"],"E14":[668,668,"9fbfd0062dc0"]}},"C02":{"A247":{"E01":[475,475,"32fd5dc50a36"],"E02":[476,476,"bc1f3562fa52"],"E03":[477,477,"da5305a6ea2a"],"E04":[478,478,"2b91452584ab"],"E05":[479,479,"6079f715bf44"],"E06":[480,480,"2f1a0a618419"],"E07":[481,481,"2927e420ce1b"],"E08":[482,482,"5573bb2fa4d8"],"E09":[483,483,"943e87c55171"],"E10":[484,484,"3a446ad90e41"],"E11":[485,485,"2c9f4eb68a3b"],"E12":[486,486,"67de0945a6e3"],"E13":[487,487,"33c1fedb90da"],"E14":[488,488,"d73dd8326c0a"]},"B247":{"E01":[448,448,"9b20b0c220a1"],"E02":[465,465,"ebf20132520c"],"E03":[482,482,"a56cbee71587"],"E04":[499,499,"1235682e9655"],"E05":[516,516,"f147a551326c"],"E06":[533,533,"044fb27d2123"],"E07":[550,550,"7dfa07cd3e20"],"E08":[567,567,"e3fedd3b6d14"],"E09":[584,584,"527770a032c9"],"E10":[601,601,"5d66d7a55e7b"],"E11":[618,618,"4c4d3381aaa7"],"E12":[635,635,"570f608a6f7f"],"E13":[652,652,"72f082dfee52"],"E14":[669,669,"4ca2a70ea87b"]}},"C03":{"A247":{"E01":[490,490,"81b2edb88924"],"E02":[491,491,"e4ee88aa7b9f"],"E03":[492,492,"7d336c1e3c88"],"E04":[493,493,"0911d9da031a"],"E05":[494,494,"8c4f21f90f38"],"E06":[495,495,"f375b19c8205"],"E07":[496,496,"51992a1bb9ad"],"E08":[497,497,"d6d7ee612beb"],"E09":[498,498,"274543734a78"],"E10":[499,499,"a6b51374b770"],"E11":[500,500,"cf1dd689d61f"],"E12":[501,501,"90ea927c6696"],"E13":[502,502,"e805ea462ff9"],"E14":[503,503,"faca68f94d7b"]},"B247":{"E01":[449,449,"2881a3b3bfe6"],"E02":[466,466,"b4dfeab2c8c3"],"E03":[483,483,"aa458ad9f849"],"E04":[500,500,"d803fc84ced5"],"E05":[517,517,"49a366f92e51"],"E06":[534,534,"33302e8796eb"],"E07":[551,551,"8b0f98bf2209"],"E08":[568,568,"ec774e67c128"],"E09":[585,585,"4ebd035c13fe"],"E10":[602,602,"64603805ca4c"],"E11":[619,619,"448b57d07f5e"],"E12":[636,636,"889ed3520b9a"],"E13":[653,653,"158b1e1a29da"],"E14":[670,670,"8b0414408c26"]}},"C04":{"A247":{"E01":[505,505,"738b5c9acba9"],"E02":[506,506,"7d87b6ab24f0"],"E03":[507,507,"62b411aa1a99"],"E04":[508,508,"e244b591aa7c"],"E05":[509,509,"b3a51fe72028"],"E06":[510,510,"a06dc7cf2425"],"E07":[511,511,"ab653a3797ac"],"E08":[512,512,"91198f0ff267"],"E09":[513,513,"9779b9cd42df"],"E10":[514,514,"cda0712672ac"],"E11":[515,515,"f1def01db63f"],"E12":[516,516,"3ac8de27b34f"],"E13":[517,517,"b1772e6116f0"],"E14":[518,518,"051b2161e07b"]},"B247":{"E01":[450,450,"b3c262c756e2"],"E02":[467,467,"bbb46db3fc62"],"E03":[484,484,"0281d700fcaa"],"E04":[501,501,"c79e5dd4ef86"],"E05":[518,518,"3966cf6384de"],"E06":[535,535,"5c3800c88b6a"],"E07":[552,552,"af6e44bdf66e"],"E08":[569,569,"18a56ad15411"],"E09":[586,586,"d1887d17c7cf"],"E10":[603,603,"43756b9033fd"],"E11":[620,620,"d642e94a4c02"],"E12":[637,637,"e0e00e027e26"],"E13":[654,654,"453abb0a14e8"],"E14":[671,671,"2a1497e7804b"]}},"C05":{"A247":{"E01":[520,520,"8153148c1d0e"],"E02":[521,521,"94daf14b948d"],"E03":[522,522,"be08bec3b399"],"E04":[523,523,"d568957acb5f"],"E05":[524,524,"0616068e0e9d"],"E06":[525,525,"7e8f25f775aa"],"E07":[526,526,"05edee385f8b"],"E08":[527,527,"d7c0f6b65344"],"E09":[528,528,"6e83932c809e"],"E10":[529,529,"ed17f24b49be"],"E11":[530,530,"c560243241a6"],"E12":[531,531,"b3815cd46f49"],"E13":[532,532,"e52ec9b59f1a"],"E14":[533,533,"bc6e1747d8cd"]},"B247":{"E01":[451,451,"a49b3fe2aa54"],"E02":[468,468,"7ab1bbf1c168"],"E03":[485,485,"2f6097974b9e"],"E04":[502,502,"023b143b7bd0"],"E05":[519,519,"0b422fb233fc"],"E06":[536,536,"9d00e14d90b8"],"E07":[553,553,"f61da24752a6"],"E08":[570,570,"c72cf33a7539"],"E09":[587,587,"47b5897c7a09"],"E10":[604,604,"496ec027de3a"],"E11":[621,621,"8c29d8e2c381"],"E12":[638,638,"b50ae7dc42a0"],"E13":[655,655,"12905f7164e9"],"E14":[672,672,"e3627a994ebf"]}},"C06":{"A247":{"E01":[535,535,"55e54f0eccb6"],"E02":[536,536,"758fd9de1244"],"E03":[537,537,"6ceecdbe1b19"],"E04":[538,538,"9079e9b3a4ac"],"E05":[539,539,"837ee935f646"],"E06":[540,540,"1a77ad985814"],"E07":[541,541,"4a1a0f3ac3f8"],"E08":[542,542,"c61de5edda7c"],"E09":[543,543,"3ac70d5eb5e8"],"E10":[544,544,"df85a243f644"],"E11":[545,545,"486c65f14dfa"],"E12":[546,546,"68c19090de56"],"E13":[547,547,"ae034e7ae800"],"E14":[548,548,"808f967e1673"]},"B247":{"E01":[452,452,"580f035cf5ba"],"E02":[469,469,"05851e6df137"],"E03":[486,486,"886014cbf1a3"],"E04":[503,503,"92c99b5175c1"],"E05":[520,520,"245307c9d6d1"],"E06":[537,537,"727a5113aa0e"],"E07":[554,554,"9c64bb23f2a5"],"E08":[571,571,"5644e8147037"],"E09":[588,588,"1b4a07e88fb4"],"E10":[605,605,"2098a85966fd"],"E11":[622,622,"bcf1193a3c0a"],"E12":[639,639,"30bd0fdc5ba2"],"E13":[656,656,"40c073d0c628"],"E14":[673,673,"4b2d972e7923"]}},"C07":{"A247":{"E01":[550,550,"01e6e4fd5879"],"E02":[551,551,"7ad5f72c5b30"],"E03":[552,552,"45dbd547b5d1"],"E04":[553,553,"eceaf0af3e08"],"E05":[554,554,"e36dab2f9b37"],"E06":[555,555,"24cf091b1ff2"],"E07":[556,556,"1588d55aba5a"],"E08":[557,557,"c4a357f82ede"],"E09":[558,558,"c3f9c46d9732"],"E10":[559,559,"8336dbe19e20"],"E11":[560,560,"5abbcb9fd883"],"E12":[561,561,"6d972157e095"],"E13":[562,562,"9c3887c642aa"],"E14":[563,563,"eac7160613c8"]},"B247":{"E01":[453,453,"88bd73f7cccb"],"E02":[470,470,"9afed53199b1"],"E03":[487,487,"b92bf61489f4"],"E04":[504,504,"96131e38dceb"],"E05":[521,521,"2ee17cf10530"],"E06":[538,538,"5646e52ae205"],"E07":[555,555,"daac27d54e65"],"E08":[572,572,"5554d15e16fc"],"E09":[589,589,"cc11ae0c3523"],"E10":[606,606,"ad4038a2f25f"],"E11":[623,623,"34a28e30a0cd"],"E12":[640,640,"b9a370455e0c"],"E13":[657,657,"e60c59dfa485"],"E14":[674,674,"1dfa3f1a78a2"]}},"C08":{"A247":{"E01":[565,565,"ac770fd53301"],"E02":[566,566,"381c9f0208b1"],"E03":[567,567,"4b4d9ce89a5b"],"E04":[568,568,"4da41cdce0f7"],"E05":[569,569,"c737e077a739"],"E06":[570,570,"2bbd30c5303b"],"E07":[571,571,"2832a75f6397"],"E08":[572,572,"71f4f73d5e18"],"E09":[573,573,"970f17de97fd"],"E10":[574,574,"0b4c942426b1"],"E11":[575,575,"d5258f7f63e7"],"E12":[576,576,"a1d9518a6027"],"E13":[577,577,"0b79cf85d183"],"E14":[578,578,"886970789f95"]},"B247":{"E01":[454,454,"b3d42a0c04a0"],"E02":[471,471,"a7933380914c"],"E03":[488,488,"f8ef43a75a96"],"E04":[505,505,"184c6f121a48"],"E05":[522,522,"cea6b0f67550"],"E06":[539,539,"40b0c4897409"],"E07":[556,556,"fcba5714ce68"],"E08":[573,573,"fd8c280fc919"],"E09":[590,590,"773400a14806"],"E10":[607,607,"4eb9018ad821"],"E11":[624,624,"7608e5fb42d4"],"E12":[641,641,"a5c8edb75276"],"E13":[658,658,"2eb8fca11086"],"E14":[675,675,"4378612d5d76"]}},"C09":{"A247":{"E01":[580,580,"58e3a464c5ec"],"E02":[581,581,"18e7566a5283"],"E03":[582,582,"ce4159af311e"],"E04":[583,583,"385b4f51e797"],"E05":[584,584,"130c6e9e4be3"],"E06":[585,585,"aea4d242786b"],"E07":[586,586,"94114327a078"],"E08":[587,587,"b10e6d5b7cc4"],"E09":[588,588,"34db6d3a91c5"],"E10":[589,589,"637296604821"],"E11":[590,590,"8155304bbe22"],"E12":[591,591,"9d8f29fe423e"],"E13":[592,592,"bbd4cd61c2c2"],"E14":[593,593,"7d75624aaa33"]},"B247":{"E01":[455,455,"5aec9d155ef2"],"E02":[472,472,"1a6b14cc8bf8"],"E03":[489,489,"46f072dea4f5"],"E04":[506,506,"8807132f2cd9"],"E05":[523,523,"6f1fdf03cf0b"],"E06":[540,540,"06b6ebff8cef"],"E07":[557,557,"616702675c29"],"E08":[574,574,"7e49a70f6f25"],"E09":[591,591,"e6f9de262208"],"E10":[608,608,"8b4abdc10082"],"E11":[625,625,"999853bb1d79"],"E12":[642,642,"a806866535f7"],"E13":[659,659,"ddfc20f262a1"],"E14":[676,676,"69b1337317d7"]}},"C10":{"A247":{"E01":[595,595,"b4de1d23050f"],"E02":[596,596,"73e639e15207"],"E03":[597,597,"0da71babfa78"],"E04":[598,598,"790b2bb14500"],"E05":[599,599,"dc379c216d18"],"E06":[600,600,"3c634981dc42"],"E07":[601,601,"ef4634b67955"],"E08":[602,602,"b0d416a680cd"],"E09":[603,603,"7efc7cf147f1"],"E10":[604,604,"ce8c614b5dee"],"E11":[605,605,"959531911798"],"E12":[606,606,"9b50ed1e2bdf"],"E13":[607,607,"7ded99a86dd8"],"E14":[608,608,"571e3e0b3cce"]},"B247":{"E01":[456,456,"6c81e337adb2"],"E02":[473,473,"6d311d36d4af"],"E03":[490,490,"f3a10f0eff78"],"E04":[507,507,"f75cdab9bf3e"],"E05":[524,524,"ca98526c65e5"],"E06":[541,541,"8de1707802d5"],"E07":[558,558,"a3b5a3f089c0"],"E08":[575,575,"3078f926e3b4"],"E09":[592,592,"62e2dfd6eb30"],"E10":[609,609,"b7bf843baa2f"],"E11":[626,626,"3b6f19aadff1"],"E12":[643,643,"9fc62d2ad0f9"],"E13":[660,660,"0707866bcaed"],"E14":[677,677,"1e2445e11feb"]}},"C11":{"A247":{"E01":[610,610,"aeba5edecba7"],"E02":[611,611,"e826a8c7e840"],"E03":[612,612,"38888739888c"],"E04":[613,613,"8bb0a6130252"],"E05":[614,614,"3ef40806ea82"],"E06":[615,615,"3e90685f4187"],"E07":[616,616,"9b2d97fa8ce0"],"E08":[617,617,"5f5904a050ba"],"E09":[618,618,"b248c8f1e2fc"],"E10":[619,619,"76b3db020f2e"],"E11":[620,620,"4ef355528cb0"],"E12":[621,621,"73a40657d2a1"],"E13":[622,622,"71f02fb15b42"],"E14":[623,623,"5dd7f25f641d"]},"B247":{"E01":[457,457,"e589c9f37b33"],"E02":[474,474,"5b2523159cac"],"E03":[491,491,"9a45769ad71e"],"E04":[508,508,"01200c949f2e"],"E05":[525,525,"cd5bd0263713"],"E06":[542,542,"3b793edf34cd"],"E07":[559,559,"761961f17eb3"],"E08":[576,576,"9436f6f4e0c1"],"E09":[593,593,"66167d6af87c"],"E10":[610,610,"57542c326998"],"E11":[627,627,"32bbd8d6e12f"],"E12":[644,644,"90dd5c619148"],"E13":[661,661,"f90fb4e69879"],"E14":[678,678,"56b69b0c3ea8"]}},"C12":{"A247":{"E01":[625,625,"cb1ecded564a"],"E02":[626,626,"e3d467224708"],"E03":[627,627,"920f3c057acb"],"E04":[628,628,"2cf46f88e872"],"E05":[629,629,"f32244eef10d"],"E06":[630,630,"882bc48f9faf"],"E07":[631,631,"d07d5779ace0"],"E08":[632,632,"3000f89460b4"],"E09":[633,633,"e786624aec11"],"E10":[634,634,"05a180d36a1b"],"E11":[635,635,"6e115e2b1243"],"E12":[636,636,"10288e682648"],"E13":[637,637,"00c749de683f"],"E14":[638,638,"14aff32caf30"]},"B247":{"E01":[458,458,"37d427b2dc4c"],"E02":[475,475,"e1c5f569fa30"],"E03":[492,492,"824a6231e809"],"E04":[509,509,"b3af0d13d661"],"E05":[526,526,"d6d413387e98"],"E06":[543,543,"1d7c0719bd26"],"E07":[560,560,"c5e1571c1e3d"],"E08":[577,577,"21aadde9b106"],"E09":[594,594,"084319c2ab0e"],"E10":[611,611,"54101dcb1f04"],"E11":[628,628,"67e4fb6af3c0"],"E12":[645,645,"794e8c12d9f1"],"E13":[662,662,"ad7273ceb19d"],"E14":[679,679,"180a6b840152"]}},"C13":{"A247":{"E01":[640,640,"48629b766d63"],"E02":[641,641,"67efafd2a076"],"E03":[642,642,"c7792b3813be"],"E04":[643,643,"6ae271297892"],"E05":[644,644,"08fe4211d35a"],"E06":[645,645,"6c4e948d7642"],"E07":[646,646,"45381a026c04"],"E08":[647,647,"aed1b4b68a71"],"E09":[648,648,"d45bbc31d243"],"E10":[649,649,"e31afef07e16"],"E11":[650,650,"5fbbb73ffb2e"],"E12":[651,651,"d0ad6505b29e"],"E13":[652,652,"ae313b987ab8"],"E14":[653,653,"077b42087d9e"]},"B247":{"E01":[459,459,"f80aaa921c06"],"E02":[476,476,"02ee80f57e31"],"E03":[493,493,"b1234b014688"],"E04":[510,510,"b0361704bb89"],"E05":[527,527,"e75a57ef05ea"],"E06":[544,544,"a52065605087"],"E07":[561,561,"ab223fd9ee31"],"E08":[578,578,"fb2cc1d1bd98"],"E09":[595,595,"31f27664db41"],"E10":[612,612,"61174be18afc"],"E11":[629,629,"f2e20455d9be"],"E12":[646,646,"e76c3dc2a372"],"E13":[663,663,"842096350a9c"],"E14":[680,680,"3688d5855d0a"]}},"C14":{"A247":{"E01":[655,655,"e6a12dae2260"],"E02":[656,656,"630ea084cf91"],"E03":[657,657,"5058eb019f57"],"E04":[658,658,"b607daab2b43"],"E05":[659,659,"49ed82474c4a"],"E06":[660,660,"c98e6d48f8d3"],"E07":[661,661,"f7def16b4c10"],"E08":[662,662,"03d87995b7a1"],"E09":[663,663,"0b8b5ab79c25"],"E10":[664,664,"4a5c7a50526c"],"E11":[665,665,"fc24bd741a9a"],"E12":[666,666,"aace879bea24"],"E13":[667,667,"7dc1bb117b55"],"E14":[668,668,"3c366ce93e66"]},"B247":{"E01":[460,460,"f95d3f1373ac"],"E02":[477,477,"df174f9d5dad"],"E03":[494,494,"36f2f111f970"],"E04":[511,511,"3ef4b40208c9"],"E05":[528,528,"8c2c6998009c"],"E06":[545,545,"3421916dae73"],"E07":[562,562,"2a53350b29d1"],"E08":[579,579,"e01eaa67a72a"],"E09":[596,596,"937e1c9e6b1b"],"E10":[613,613,"a64f650184bc"],"E11":[630,630,"3e6eaa28c501"],"E12":[647,647,"44ab3ddd96fc"],"E13":[664,664,"386a01bea38b"],"E14":[681,681,"c4a50f513ed9"]}},"C15":{"A247":{"E01":[670,670,"289580e9b9bb"],"E02":[671,671,"d93453f7bf9a"],"E03":[672,672,"a77929692c1b"],"E04":[673,673,"87d9140ae164"],"E05":[674,674,"38c4473bf958"],"E06":[675,675,"9a054d2a7bf9"],"E07":[676,676,"30ea3d51cffc"],"E08":[677,677,"2f2f09942989"],"E09":[678,678,"59e1690f60c9"],"E10":[679,679,"37ca9f3dc8fd"],"E11":[680,680,"1fdb742c1fb8"],"E12":[681,681,"e869f196a8fc"],"E13":[682,682,"36152da35ba7"],"E14":[683,683,"8c0d5af6bb5c"]},"B247":{"E01":[461,461,"3f210979e701"],"E02":[478,478,"638fce2b743f"],"E03":[495,495,"7fac9d633a30"],"E04":[512,512,"735aec6a7c83"],"E05":[529,529,"e2b4be07e778"],"E06":[546,546,"b66e8ee14b4d"],"E07":[563,563,"322a9adc1311"],"E08":[580,580,"36143855ea3a"],"E09":[597,597,"fb66ccf88448"],"E10":[614,614,"dd537c81393f"],"E11":[631,631,"6afc113d9e58"],"E12":[648,648,"87868f66d8ec"],"E13":[665,665,"aacbb4ec317c"],"E14":[682,682,"e5f058ba977d"]}},"C16":{"A247":{"E01":[685,685,"480bf32452b6"],"E02":[686,686,"53d8db9bb345"],"E03":[687,687,"470e73c08ef8"],"E04":[688,688,"b166dae24521"],"E05":[689,689,"9c62919317d6"],"E06":[690,690,"5ccf88feaaf6"],"E07":[691,691,"18c59f1351e2"],"E08":[692,692,"7508dd63e941"],"E09":[693,693,"3f478dae1302"],"E10":[694,694,"646486a53ae7"],"E11":[695,695,"f8ddad376dde"],"E12":[696,696,"c3e4a29bc7e6"],"E13":[697,697,"30e31de1b4ed"],"E14":[698,698,"1d0e1c04d93e"]},"B247":{"E01":[462,462,"41678213009f"],"E02":[479,479,"89041474f148"],"E03":[496,496,"7a6bc6f21f6f"],"E04":[513,513,"7219b613a4f3"],"E05":[530,530,"eef2ff2ce43c"],"E06":[547,547,"ee48c3639b3b"],"E07":[564,564,"9f5be2b7082b"],"E08":[581,581,"6105cde98a6c"],"E09":[598,598,"bdfd82e5de3f"],"E10":[615,615,"8e6029d29bad"],"E11":[632,632,"93f9901834c2"],"E12":[649,649,"01a07bfce9e5"],"E13":[666,666,"71258d55ba39"],"E14":[683,683,"241dee7f1858"]}}},"current_counts":{"all":[224,130,94,130],"by_case":{"C01":[14,14,0,14],"C02":[14,7,7,7],"C03":[14,14,0,14],"C04":[14,11,3,11],"C05":[14,7,7,7],"C06":[14,1,13,1],"C07":[14,0,14,0],"C08":[14,0,14,0],"C09":[14,12,2,12],"C10":[14,8,6,8],"C11":[14,14,0,14],"C12":[14,14,0,14],"C13":[14,1,13,1],"C14":[14,7,7,7],"C15":[14,12,2,12],"C16":[14,8,6,8]},"by_edge":{"E01":[16,11,5,11],"E02":[16,10,6,10],"E03":[16,11,5,11],"E04":[16,10,6,10],"E05":[16,11,5,11],"E06":[16,10,6,10],"E07":[16,11,5,11],"E08":[16,12,4,12],"E09":[16,6,10,6],"E10":[16,8,8,8],"E11":[16,8,8,8],"E12":[16,8,8,8],"E13":[16,8,8,8],"E14":[16,6,10,6]},"sample":[56,35,21,35]},"source_hash":"aa9e300adaf4"}
```

每个整词命中按定义、声明、操作表绑定、调用、条件性使用及注释分列，字段按所属声明或成员左右值归档。三版分别取自各自提交对象。

```json
{"time":{"pin":"a039d9803ade","symbols":{"FAT32_lookup":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":14,"blob":"9b834043d7c7","five":[91,1,0,0,"6eaef4c3086c"],"definition_use":"definition","original":"dentry_s *FAT32_lookup(inode_s * parent_inode, dentry_s * dest_dentry, unsigned int flags)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":202,"blob":"9b834043d7c7","five":[25,1,0,1,"d4914881db53"],"definition_use":"operation_table_binding","original":"\t.lookup = FAT32_lookup,"}]},"FAT32_create":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":100,"blob":"9b834043d7c7","five":[65,1,0,0,"406febccd8ae"],"definition_use":"definition","original":"int FAT32_create(inode_s * dir, dentry_s * dentry, umode_t mode)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":201,"blob":"9b834043d7c7","five":[25,1,0,1,"4dd6514c1877"],"definition_use":"operation_table_binding","original":"\t.create = FAT32_create,"}]},"FAT32_mkdir":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":113,"blob":"9b834043d7c7","five":[64,1,0,0,"a0fdc171fcba"],"definition_use":"definition","original":"int FAT32_mkdir(inode_s * dir, dentry_s * dentry, umode_t mode)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":203,"blob":"9b834043d7c7","five":[23,1,0,1,"35fece42edec"],"definition_use":"operation_table_binding","original":"\t.mkdir = FAT32_mkdir,"}]},"vfat_add_entry":{"files":2,"matching_lines":5,"occurrences":5,"classifications":{"declaration":1,"call":2,"comment":1,"definition":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":98,"blob":"9b834043d7c7","five":[61,1,0,0,"6b6be480f144"],"definition_use":"declaration","original":"extern int vfat_add_entry(inode_s *dir, const qstr_s *qname,"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":105,"blob":"9b834043d7c7","five":[63,1,0,1,"edf284a165fb"],"definition_use":"call","original":"\terr = vfat_add_entry(dir, &dentry->d_name, false, 0, &sinfo);"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":123,"blob":"9b834043d7c7","five":[68,1,0,1,"b2e04a727553"],"definition_use":"call","original":"\terr = vfat_add_entry(dir, &dentry->d_name, true, cluster, &sinfo);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":196,"blob":"ab8f748f3b82","five":[69,1,0,0,"f2bb0f0cb663"],"definition_use":"comment","original":"// static int vfat_add_entry(inode_s *dir, const struct qstr *qname,"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":199,"blob":"ab8f748f3b82","five":[54,1,0,0,"6ae4479d99e7"],"definition_use":"definition","original":"int vfat_add_entry(inode_s *dir, const qstr_s *qname,"}]},"vfat_build_slots":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":136,"blob":"ab8f748f3b82","five":[78,1,0,0,"cebca648a366"],"definition_use":"definition","original":"static int vfat_build_slots(inode_s *dir, const unsigned char *name, int len,"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":214,"blob":"ab8f748f3b82","five":[83,1,0,1,"acf3e59d516c"],"definition_use":"call","original":"\terr = vfat_build_slots(dir, qname->name, len, is_dir, cluster, slots, &nr_slots);"}]},"myos_vfat_create_shortname":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":93,"blob":"ab8f748f3b82","five":[81,1,0,0,"2ca11efd2cb3"],"definition_use":"definition","original":"static int myos_vfat_create_shortname(const char *name, int len, char *name_res)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":149,"blob":"ab8f748f3b82","five":[58,1,0,1,"01d83ac9432d"],"definition_use":"call","original":"\terr = myos_vfat_create_shortname(name, len, msdos_name);"}]},"vfat_striptail_len":{"files":1,"matching_lines":5,"occurrences":5,"classifications":{"definition":1,"comment":3,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":47,"blob":"ab8f748f3b82","five":[54,1,0,0,"32f58255c288"],"definition_use":"definition","original":"static unsigned int vfat_striptail_len(qstr_s *qname)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":64,"blob":"ab8f748f3b82","five":[79,1,0,1,"270847afe3ab"],"definition_use":"comment","original":"\t// qstr->hash = full_name_hash(dentry, qstr->name, vfat_striptail_len(qstr));"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":77,"blob":"ab8f748f3b82","five":[37,1,0,1,"2de38d67c612"],"definition_use":"comment","original":"\t// alen = vfat_striptail_len(name);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":206,"blob":"ab8f748f3b82","five":[44,1,0,1,"da619b2fd887"],"definition_use":"call","original":"\tlen = vfat_striptail_len((qstr_s *)qname);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":228,"blob":"ab8f748f3b82","five":[50,1,0,1,"bffe5082df15"],"definition_use":"comment","original":"\t// unsigned int len = vfat_striptail_len(qname);"}]},"fat_add_entries":{"files":3,"matching_lines":4,"occurrences":4,"classifications":{"definition":1,"call":1,"comment":1,"declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_dir.c","physical":157,"blob":"a6ef65d326d2","five":[61,1,0,0,"2011735e3f26"],"definition_use":"definition","original":"int fat_add_entries(inode_s *dir, void *slots, int nr_slots)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":218,"blob":"ab8f748f3b82","five":[46,1,0,1,"f0ef8a12cdf8"],"definition_use":"call","original":"\terr = fat_add_entries(dir, slots, nr_slots);"},{"path":"mykernel/include/linux/fs/fat.h","physical":330,"blob":"2e27019fd65d","five":[72,1,0,1,"a74368480eb4"],"definition_use":"comment","original":"\t// extern int fat_add_entries(inode_s *dir, void *slots, int nr_slots,"},{"path":"mykernel/include/linux/fs/fat.h","physical":332,"blob":"2e27019fd65d","five":[70,1,0,1,"96c0794c4c2a"],"definition_use":"declaration","original":"\textern int fat_add_entries(inode_s *dir, void *slots, int nr_slots);"}]},"vfat_dir_inode_operations":{"files":5,"matching_lines":6,"occurrences":6,"classifications":{"value_reference":4,"initialized_object_definition":1,"declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":156,"blob":"bd107a4e31a2","five":[45,1,0,4,"17bf585827ec"],"definition_use":"value_reference","original":"\t\tinode->i_op\t\t= &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/inode.c","physical":178,"blob":"bd107a4e31a2","five":[45,1,0,4,"17bf585827ec"],"definition_use":"value_reference","original":"\t\tinode->i_op\t\t= &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/myos_fat32.c","physical":476,"blob":"447307aaa4b1","five":[59,1,1,1,"4e781fb15b67"],"definition_use":"value_reference","original":"\tsbp->s_root->d_inode->i_op = &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":199,"blob":"9b834043d7c7","five":[41,1,0,0,"ccfef797badf"],"definition_use":"initialized_object_definition","original":"inode_ops_s vfat_dir_inode_operations = "},{"path":"mykernel/fs/fat/namei_vfat.c","physical":290,"blob":"ab8f748f3b82","five":[53,1,0,1,"ecf2d973a4b1"],"definition_use":"value_reference","original":"\tMSDOS_SB(sb)->dir_ops = &vfat_dir_inode_operations;"},{"path":"mykernel/include/linux/fs/fat.h","physical":458,"blob":"2e27019fd65d","five":[47,1,0,2,"ee5c39779158"],"definition_use":"declaration","original":"\textern inode_ops_s\tvfat_dir_inode_operations;"}]},"fat_time_fat2unix":{"files":2,"matching_lines":4,"occurrences":4,"classifications":{"comment":4},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"definition_use":"comment","original":"\t// fat_time_fat2unix(sbi, &inode->i_mtime, de->time, de->date, 0);"},{"path":"mykernel/fs/fat/inode.c","physical":195,"blob":"bd107a4e31a2","five":[63,1,0,2,"b9fcf7d09a9a"],"definition_use":"comment","original":"\t// \tfat_time_fat2unix(sbi, &inode->i_atime, 0, de->adate, 0);"},{"path":"mykernel/fs/fat/inode.c","physical":196,"blob":"bd107a4e31a2","five":[66,1,0,2,"adc020a1fc2c"],"definition_use":"comment","original":"\t// \tfat_time_fat2unix(sbi, &MSDOS_I(inode)->i_crtime, de->ctime,"},{"path":"mykernel/include/linux/fs/fat.h","physical":438,"blob":"2e27019fd65d","five":[79,1,0,1,"eb597e7f12d9"],"definition_use":"comment","original":"\t// extern void fat_time_fat2unix(struct msdos_sb_info *sbi, timespec64_s *ts,"}]}},"members":{"ctime_cs":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":197,"blob":"bd107a4e31a2","five":[35,1,0,4,"fc745a8b9631"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":78,"blob":"9b834043d7c7","five":[43,1,0,2,"86c6ce22007a"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":184,"blob":"ab8f748f3b82","five":[40,1,0,2,"5b52cf80bddc"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":178,"declaration_continuation_end":179,"blob":"bab4f2fcbc97","five":[90,2,0,16,"3bbdfc0958a1"],"base":"msdos_dir_entry","category":"member_declaration"}]},"ctime":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":196,"blob":"bd107a4e31a2","five":[66,1,0,2,"adc020a1fc2c"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":79,"blob":"9b834043d7c7","five":[38,1,0,3,"0762bda4209b"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":187,"blob":"ab8f748f3b82","five":[35,1,0,3,"8338e294aac6"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":180,"declaration_continuation_end":181,"blob":"bab4f2fcbc97","five":[63,2,0,17,"6de9b2c7069f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"cdate":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":197,"blob":"bd107a4e31a2","five":[35,1,0,4,"fc745a8b9631"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":80,"blob":"9b834043d7c7","five":[38,1,0,3,"6846c3532f58"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":188,"blob":"ab8f748f3b82","five":[35,1,0,3,"21d82491e8f4"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":182,"declaration_continuation_end":183,"blob":"bab4f2fcbc97","five":[63,2,0,17,"5b4302bf65f4"],"base":"msdos_dir_entry","category":"member_declaration"}]},"time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":81,"blob":"9b834043d7c7","five":[36,1,0,3,"c64ac6823af3"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":185,"blob":"ab8f748f3b82","five":[33,1,0,3,"061e9498367d"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":188,"declaration_continuation_end":191,"blob":"bab4f2fcbc97","five":[135,4,0,34,"fa6d10f0976f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":82,"blob":"9b834043d7c7","five":[36,1,0,3,"664c73eae8fe"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":186,"blob":"ab8f748f3b82","five":[33,1,0,3,"e0ba1deded74"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":188,"declaration_continuation_end":191,"blob":"bab4f2fcbc97","five":[135,4,0,34,"fa6d10f0976f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"adate":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":195,"blob":"bd107a4e31a2","five":[63,1,0,2,"b9fcf7d09a9a"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":83,"blob":"9b834043d7c7","five":[38,1,0,3,"fa26d1eb8c4d"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":189,"blob":"ab8f748f3b82","five":[35,1,0,3,"b9e4c060a3d2"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":184,"declaration_continuation_end":185,"blob":"bab4f2fcbc97","five":[70,2,0,17,"42d72355e561"],"base":"msdos_dir_entry","category":"member_declaration"}]},"create_time_cs":{"files":3,"matching_lines":3,"occurrences":3,"classifications":{"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":78,"blob":"9b834043d7c7","five":[43,1,0,2,"86c6ce22007a"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":184,"blob":"ab8f748f3b82","five":[40,1,0,2,"5b52cf80bddc"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":116,"declaration_continuation_end":116,"blob":"f03f3c0c1ec7","five":[22,1,1,3,"7fb10040fd90"],"base":"FAT32_inode_info","category":"member_declaration"}]},"create_date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":491,"blob":"447307aaa4b1","five":[27,1,1,1,"a2bc7efff546"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":79,"blob":"9b834043d7c7","five":[38,1,0,3,"0762bda4209b"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":188,"blob":"ab8f748f3b82","five":[35,1,0,3,"21d82491e8f4"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":117,"declaration_continuation_end":117,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"975fa9abf5b2"],"base":"FAT32_inode_info","category":"member_declaration"}]},"create_time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":492,"blob":"447307aaa4b1","five":[27,1,1,1,"b263e620c7a7"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":80,"blob":"9b834043d7c7","five":[38,1,0,3,"6846c3532f58"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":187,"blob":"ab8f748f3b82","five":[35,1,0,3,"8338e294aac6"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":118,"declaration_continuation_end":118,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"efa849b5d356"],"base":"FAT32_inode_info","category":"member_declaration"}]},"write_date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":493,"blob":"447307aaa4b1","five":[26,1,1,1,"dd9db0f2d14b"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":81,"blob":"9b834043d7c7","five":[36,1,0,3,"c64ac6823af3"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":186,"blob":"ab8f748f3b82","five":[33,1,0,3,"e0ba1deded74"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":120,"declaration_continuation_end":120,"blob":"f03f3c0c1ec7","five":[19,1,1,3,"e89614693051"],"base":"FAT32_inode_info","category":"member_declaration"}]},"write_time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":494,"blob":"447307aaa4b1","five":[26,1,1,1,"2cd52ef2b4f2"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":82,"blob":"9b834043d7c7","five":[36,1,0,3,"664c73eae8fe"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":185,"blob":"ab8f748f3b82","five":[33,1,0,3,"061e9498367d"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":121,"declaration_continuation_end":121,"blob":"f03f3c0c1ec7","five":[19,1,1,3,"8f72ffb7469f"],"base":"FAT32_inode_info","category":"member_declaration"}]},"access_date":{"files":3,"matching_lines":3,"occurrences":3,"classifications":{"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":83,"blob":"9b834043d7c7","five":[38,1,0,3,"fa26d1eb8c4d"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":189,"blob":"ab8f748f3b82","five":[35,1,0,3,"b9e4c060a3d2"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":123,"declaration_continuation_end":123,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"6225b6e5e6d8"],"base":"FAT32_inode_info","category":"member_declaration"}]}}}}
{"direct_master":{"pin":"265f8a5a04cd","symbols":{"FAT32_lookup":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":14,"blob":"9b834043d7c7","five":[91,1,0,0,"6eaef4c3086c"],"definition_use":"definition","original":"dentry_s *FAT32_lookup(inode_s * parent_inode, dentry_s * dest_dentry, unsigned int flags)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":202,"blob":"9b834043d7c7","five":[25,1,0,1,"d4914881db53"],"definition_use":"operation_table_binding","original":"\t.lookup = FAT32_lookup,"}]},"FAT32_create":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":100,"blob":"9b834043d7c7","five":[65,1,0,0,"406febccd8ae"],"definition_use":"definition","original":"int FAT32_create(inode_s * dir, dentry_s * dentry, umode_t mode)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":201,"blob":"9b834043d7c7","five":[25,1,0,1,"4dd6514c1877"],"definition_use":"operation_table_binding","original":"\t.create = FAT32_create,"}]},"FAT32_mkdir":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":113,"blob":"9b834043d7c7","five":[64,1,0,0,"a0fdc171fcba"],"definition_use":"definition","original":"int FAT32_mkdir(inode_s * dir, dentry_s * dentry, umode_t mode)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":203,"blob":"9b834043d7c7","five":[23,1,0,1,"35fece42edec"],"definition_use":"operation_table_binding","original":"\t.mkdir = FAT32_mkdir,"}]},"vfat_add_entry":{"files":2,"matching_lines":5,"occurrences":5,"classifications":{"declaration":1,"call":2,"comment":1,"definition":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":98,"blob":"9b834043d7c7","five":[61,1,0,0,"6b6be480f144"],"definition_use":"declaration","original":"extern int vfat_add_entry(inode_s *dir, const qstr_s *qname,"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":105,"blob":"9b834043d7c7","five":[63,1,0,1,"edf284a165fb"],"definition_use":"call","original":"\terr = vfat_add_entry(dir, &dentry->d_name, false, 0, &sinfo);"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":123,"blob":"9b834043d7c7","five":[68,1,0,1,"b2e04a727553"],"definition_use":"call","original":"\terr = vfat_add_entry(dir, &dentry->d_name, true, cluster, &sinfo);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":196,"blob":"ab8f748f3b82","five":[69,1,0,0,"f2bb0f0cb663"],"definition_use":"comment","original":"// static int vfat_add_entry(inode_s *dir, const struct qstr *qname,"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":199,"blob":"ab8f748f3b82","five":[54,1,0,0,"6ae4479d99e7"],"definition_use":"definition","original":"int vfat_add_entry(inode_s *dir, const qstr_s *qname,"}]},"vfat_build_slots":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":136,"blob":"ab8f748f3b82","five":[78,1,0,0,"cebca648a366"],"definition_use":"definition","original":"static int vfat_build_slots(inode_s *dir, const unsigned char *name, int len,"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":214,"blob":"ab8f748f3b82","five":[83,1,0,1,"acf3e59d516c"],"definition_use":"call","original":"\terr = vfat_build_slots(dir, qname->name, len, is_dir, cluster, slots, &nr_slots);"}]},"myos_vfat_create_shortname":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":93,"blob":"ab8f748f3b82","five":[81,1,0,0,"2ca11efd2cb3"],"definition_use":"definition","original":"static int myos_vfat_create_shortname(const char *name, int len, char *name_res)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":149,"blob":"ab8f748f3b82","five":[58,1,0,1,"01d83ac9432d"],"definition_use":"call","original":"\terr = myos_vfat_create_shortname(name, len, msdos_name);"}]},"vfat_striptail_len":{"files":1,"matching_lines":5,"occurrences":5,"classifications":{"definition":1,"comment":3,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":47,"blob":"ab8f748f3b82","five":[54,1,0,0,"32f58255c288"],"definition_use":"definition","original":"static unsigned int vfat_striptail_len(qstr_s *qname)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":64,"blob":"ab8f748f3b82","five":[79,1,0,1,"270847afe3ab"],"definition_use":"comment","original":"\t// qstr->hash = full_name_hash(dentry, qstr->name, vfat_striptail_len(qstr));"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":77,"blob":"ab8f748f3b82","five":[37,1,0,1,"2de38d67c612"],"definition_use":"comment","original":"\t// alen = vfat_striptail_len(name);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":206,"blob":"ab8f748f3b82","five":[44,1,0,1,"da619b2fd887"],"definition_use":"call","original":"\tlen = vfat_striptail_len((qstr_s *)qname);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":228,"blob":"ab8f748f3b82","five":[50,1,0,1,"bffe5082df15"],"definition_use":"comment","original":"\t// unsigned int len = vfat_striptail_len(qname);"}]},"fat_add_entries":{"files":3,"matching_lines":4,"occurrences":4,"classifications":{"definition":1,"call":1,"comment":1,"declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_dir.c","physical":157,"blob":"a6ef65d326d2","five":[61,1,0,0,"2011735e3f26"],"definition_use":"definition","original":"int fat_add_entries(inode_s *dir, void *slots, int nr_slots)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":218,"blob":"ab8f748f3b82","five":[46,1,0,1,"f0ef8a12cdf8"],"definition_use":"call","original":"\terr = fat_add_entries(dir, slots, nr_slots);"},{"path":"mykernel/include/linux/fs/fat.h","physical":330,"blob":"2e27019fd65d","five":[72,1,0,1,"a74368480eb4"],"definition_use":"comment","original":"\t// extern int fat_add_entries(inode_s *dir, void *slots, int nr_slots,"},{"path":"mykernel/include/linux/fs/fat.h","physical":332,"blob":"2e27019fd65d","five":[70,1,0,1,"96c0794c4c2a"],"definition_use":"declaration","original":"\textern int fat_add_entries(inode_s *dir, void *slots, int nr_slots);"}]},"vfat_dir_inode_operations":{"files":5,"matching_lines":6,"occurrences":6,"classifications":{"value_reference":4,"initialized_object_definition":1,"declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":156,"blob":"bd107a4e31a2","five":[45,1,0,4,"17bf585827ec"],"definition_use":"value_reference","original":"\t\tinode->i_op\t\t= &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/inode.c","physical":178,"blob":"bd107a4e31a2","five":[45,1,0,4,"17bf585827ec"],"definition_use":"value_reference","original":"\t\tinode->i_op\t\t= &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/myos_fat32.c","physical":476,"blob":"447307aaa4b1","five":[59,1,1,1,"4e781fb15b67"],"definition_use":"value_reference","original":"\tsbp->s_root->d_inode->i_op = &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":199,"blob":"9b834043d7c7","five":[41,1,0,0,"ccfef797badf"],"definition_use":"initialized_object_definition","original":"inode_ops_s vfat_dir_inode_operations = "},{"path":"mykernel/fs/fat/namei_vfat.c","physical":290,"blob":"ab8f748f3b82","five":[53,1,0,1,"ecf2d973a4b1"],"definition_use":"value_reference","original":"\tMSDOS_SB(sb)->dir_ops = &vfat_dir_inode_operations;"},{"path":"mykernel/include/linux/fs/fat.h","physical":458,"blob":"2e27019fd65d","five":[47,1,0,2,"ee5c39779158"],"definition_use":"declaration","original":"\textern inode_ops_s\tvfat_dir_inode_operations;"}]},"fat_time_fat2unix":{"files":2,"matching_lines":4,"occurrences":4,"classifications":{"comment":4},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"definition_use":"comment","original":"\t// fat_time_fat2unix(sbi, &inode->i_mtime, de->time, de->date, 0);"},{"path":"mykernel/fs/fat/inode.c","physical":195,"blob":"bd107a4e31a2","five":[63,1,0,2,"b9fcf7d09a9a"],"definition_use":"comment","original":"\t// \tfat_time_fat2unix(sbi, &inode->i_atime, 0, de->adate, 0);"},{"path":"mykernel/fs/fat/inode.c","physical":196,"blob":"bd107a4e31a2","five":[66,1,0,2,"adc020a1fc2c"],"definition_use":"comment","original":"\t// \tfat_time_fat2unix(sbi, &MSDOS_I(inode)->i_crtime, de->ctime,"},{"path":"mykernel/include/linux/fs/fat.h","physical":438,"blob":"2e27019fd65d","five":[79,1,0,1,"eb597e7f12d9"],"definition_use":"comment","original":"\t// extern void fat_time_fat2unix(struct msdos_sb_info *sbi, timespec64_s *ts,"}]}},"members":{"ctime_cs":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":197,"blob":"bd107a4e31a2","five":[35,1,0,4,"fc745a8b9631"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":78,"blob":"9b834043d7c7","five":[43,1,0,2,"86c6ce22007a"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":184,"blob":"ab8f748f3b82","five":[40,1,0,2,"5b52cf80bddc"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":178,"declaration_continuation_end":179,"blob":"bab4f2fcbc97","five":[90,2,0,16,"3bbdfc0958a1"],"base":"msdos_dir_entry","category":"member_declaration"}]},"ctime":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":196,"blob":"bd107a4e31a2","five":[66,1,0,2,"adc020a1fc2c"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":79,"blob":"9b834043d7c7","five":[38,1,0,3,"0762bda4209b"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":187,"blob":"ab8f748f3b82","five":[35,1,0,3,"8338e294aac6"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":180,"declaration_continuation_end":181,"blob":"bab4f2fcbc97","five":[63,2,0,17,"6de9b2c7069f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"cdate":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":197,"blob":"bd107a4e31a2","five":[35,1,0,4,"fc745a8b9631"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":80,"blob":"9b834043d7c7","five":[38,1,0,3,"6846c3532f58"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":188,"blob":"ab8f748f3b82","five":[35,1,0,3,"21d82491e8f4"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":182,"declaration_continuation_end":183,"blob":"bab4f2fcbc97","five":[63,2,0,17,"5b4302bf65f4"],"base":"msdos_dir_entry","category":"member_declaration"}]},"time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":81,"blob":"9b834043d7c7","five":[36,1,0,3,"c64ac6823af3"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":185,"blob":"ab8f748f3b82","five":[33,1,0,3,"061e9498367d"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":188,"declaration_continuation_end":191,"blob":"bab4f2fcbc97","five":[135,4,0,34,"fa6d10f0976f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":82,"blob":"9b834043d7c7","five":[36,1,0,3,"664c73eae8fe"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":186,"blob":"ab8f748f3b82","five":[33,1,0,3,"e0ba1deded74"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":188,"declaration_continuation_end":191,"blob":"bab4f2fcbc97","five":[135,4,0,34,"fa6d10f0976f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"adate":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":195,"blob":"bd107a4e31a2","five":[63,1,0,2,"b9fcf7d09a9a"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":83,"blob":"9b834043d7c7","five":[38,1,0,3,"fa26d1eb8c4d"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":189,"blob":"ab8f748f3b82","five":[35,1,0,3,"b9e4c060a3d2"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":184,"declaration_continuation_end":185,"blob":"bab4f2fcbc97","five":[70,2,0,17,"42d72355e561"],"base":"msdos_dir_entry","category":"member_declaration"}]},"create_time_cs":{"files":3,"matching_lines":3,"occurrences":3,"classifications":{"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":78,"blob":"9b834043d7c7","five":[43,1,0,2,"86c6ce22007a"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":184,"blob":"ab8f748f3b82","five":[40,1,0,2,"5b52cf80bddc"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":116,"declaration_continuation_end":116,"blob":"f03f3c0c1ec7","five":[22,1,1,3,"7fb10040fd90"],"base":"FAT32_inode_info","category":"member_declaration"}]},"create_date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":491,"blob":"447307aaa4b1","five":[27,1,1,1,"a2bc7efff546"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":79,"blob":"9b834043d7c7","five":[38,1,0,3,"0762bda4209b"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":188,"blob":"ab8f748f3b82","five":[35,1,0,3,"21d82491e8f4"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":117,"declaration_continuation_end":117,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"975fa9abf5b2"],"base":"FAT32_inode_info","category":"member_declaration"}]},"create_time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":492,"blob":"447307aaa4b1","five":[27,1,1,1,"b263e620c7a7"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":80,"blob":"9b834043d7c7","five":[38,1,0,3,"6846c3532f58"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":187,"blob":"ab8f748f3b82","five":[35,1,0,3,"8338e294aac6"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":118,"declaration_continuation_end":118,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"efa849b5d356"],"base":"FAT32_inode_info","category":"member_declaration"}]},"write_date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":493,"blob":"447307aaa4b1","five":[26,1,1,1,"dd9db0f2d14b"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":81,"blob":"9b834043d7c7","five":[36,1,0,3,"c64ac6823af3"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":186,"blob":"ab8f748f3b82","five":[33,1,0,3,"e0ba1deded74"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":120,"declaration_continuation_end":120,"blob":"f03f3c0c1ec7","five":[19,1,1,3,"e89614693051"],"base":"FAT32_inode_info","category":"member_declaration"}]},"write_time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":494,"blob":"447307aaa4b1","five":[26,1,1,1,"2cd52ef2b4f2"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":82,"blob":"9b834043d7c7","five":[36,1,0,3,"664c73eae8fe"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":185,"blob":"ab8f748f3b82","five":[33,1,0,3,"061e9498367d"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":121,"declaration_continuation_end":121,"blob":"f03f3c0c1ec7","five":[19,1,1,3,"8f72ffb7469f"],"base":"FAT32_inode_info","category":"member_declaration"}]},"access_date":{"files":3,"matching_lines":3,"occurrences":3,"classifications":{"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":83,"blob":"9b834043d7c7","five":[38,1,0,3,"fa26d1eb8c4d"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":189,"blob":"ab8f748f3b82","five":[35,1,0,3,"b9e4c060a3d2"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":123,"declaration_continuation_end":123,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"6225b6e5e6d8"],"base":"FAT32_inode_info","category":"member_declaration"}]}}}}
{"historical_master":{"pin":"e8e60cd19540","symbols":{"FAT32_lookup":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":14,"blob":"9b834043d7c7","five":[91,1,0,0,"6eaef4c3086c"],"definition_use":"definition","original":"dentry_s *FAT32_lookup(inode_s * parent_inode, dentry_s * dest_dentry, unsigned int flags)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":202,"blob":"9b834043d7c7","five":[25,1,0,1,"d4914881db53"],"definition_use":"operation_table_binding","original":"\t.lookup = FAT32_lookup,"}]},"FAT32_create":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":100,"blob":"9b834043d7c7","five":[65,1,0,0,"406febccd8ae"],"definition_use":"definition","original":"int FAT32_create(inode_s * dir, dentry_s * dentry, umode_t mode)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":201,"blob":"9b834043d7c7","five":[25,1,0,1,"4dd6514c1877"],"definition_use":"operation_table_binding","original":"\t.create = FAT32_create,"}]},"FAT32_mkdir":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"operation_table_binding":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":113,"blob":"9b834043d7c7","five":[64,1,0,0,"a0fdc171fcba"],"definition_use":"definition","original":"int FAT32_mkdir(inode_s * dir, dentry_s * dentry, umode_t mode)"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":203,"blob":"9b834043d7c7","five":[23,1,0,1,"35fece42edec"],"definition_use":"operation_table_binding","original":"\t.mkdir = FAT32_mkdir,"}]},"vfat_add_entry":{"files":2,"matching_lines":5,"occurrences":5,"classifications":{"declaration":1,"call":2,"comment":1,"definition":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":98,"blob":"9b834043d7c7","five":[61,1,0,0,"6b6be480f144"],"definition_use":"declaration","original":"extern int vfat_add_entry(inode_s *dir, const qstr_s *qname,"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":105,"blob":"9b834043d7c7","five":[63,1,0,1,"edf284a165fb"],"definition_use":"call","original":"\terr = vfat_add_entry(dir, &dentry->d_name, false, 0, &sinfo);"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":123,"blob":"9b834043d7c7","five":[68,1,0,1,"b2e04a727553"],"definition_use":"call","original":"\terr = vfat_add_entry(dir, &dentry->d_name, true, cluster, &sinfo);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":196,"blob":"ab8f748f3b82","five":[69,1,0,0,"f2bb0f0cb663"],"definition_use":"comment","original":"// static int vfat_add_entry(inode_s *dir, const struct qstr *qname,"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":199,"blob":"ab8f748f3b82","five":[54,1,0,0,"6ae4479d99e7"],"definition_use":"definition","original":"int vfat_add_entry(inode_s *dir, const qstr_s *qname,"}]},"vfat_build_slots":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":136,"blob":"ab8f748f3b82","five":[78,1,0,0,"cebca648a366"],"definition_use":"definition","original":"static int vfat_build_slots(inode_s *dir, const unsigned char *name, int len,"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":214,"blob":"ab8f748f3b82","five":[83,1,0,1,"acf3e59d516c"],"definition_use":"call","original":"\terr = vfat_build_slots(dir, qname->name, len, is_dir, cluster, slots, &nr_slots);"}]},"myos_vfat_create_shortname":{"files":1,"matching_lines":2,"occurrences":2,"classifications":{"definition":1,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":93,"blob":"ab8f748f3b82","five":[81,1,0,0,"2ca11efd2cb3"],"definition_use":"definition","original":"static int myos_vfat_create_shortname(const char *name, int len, char *name_res)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":149,"blob":"ab8f748f3b82","five":[58,1,0,1,"01d83ac9432d"],"definition_use":"call","original":"\terr = myos_vfat_create_shortname(name, len, msdos_name);"}]},"vfat_striptail_len":{"files":1,"matching_lines":5,"occurrences":5,"classifications":{"definition":1,"comment":3,"call":1},"hits":[{"path":"mykernel/fs/fat/namei_vfat.c","physical":47,"blob":"ab8f748f3b82","five":[54,1,0,0,"32f58255c288"],"definition_use":"definition","original":"static unsigned int vfat_striptail_len(qstr_s *qname)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":64,"blob":"ab8f748f3b82","five":[79,1,0,1,"270847afe3ab"],"definition_use":"comment","original":"\t// qstr->hash = full_name_hash(dentry, qstr->name, vfat_striptail_len(qstr));"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":77,"blob":"ab8f748f3b82","five":[37,1,0,1,"2de38d67c612"],"definition_use":"comment","original":"\t// alen = vfat_striptail_len(name);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":206,"blob":"ab8f748f3b82","five":[44,1,0,1,"da619b2fd887"],"definition_use":"call","original":"\tlen = vfat_striptail_len((qstr_s *)qname);"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":228,"blob":"ab8f748f3b82","five":[50,1,0,1,"bffe5082df15"],"definition_use":"comment","original":"\t// unsigned int len = vfat_striptail_len(qname);"}]},"fat_add_entries":{"files":3,"matching_lines":4,"occurrences":4,"classifications":{"definition":1,"call":1,"comment":1,"declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_dir.c","physical":158,"blob":"e44a99ae7c5d","five":[61,1,0,0,"2011735e3f26"],"definition_use":"definition","original":"int fat_add_entries(inode_s *dir, void *slots, int nr_slots)"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":218,"blob":"ab8f748f3b82","five":[46,1,0,1,"f0ef8a12cdf8"],"definition_use":"call","original":"\terr = fat_add_entries(dir, slots, nr_slots);"},{"path":"mykernel/include/linux/fs/fat.h","physical":330,"blob":"2e27019fd65d","five":[72,1,0,1,"a74368480eb4"],"definition_use":"comment","original":"\t// extern int fat_add_entries(inode_s *dir, void *slots, int nr_slots,"},{"path":"mykernel/include/linux/fs/fat.h","physical":332,"blob":"2e27019fd65d","five":[70,1,0,1,"96c0794c4c2a"],"definition_use":"declaration","original":"\textern int fat_add_entries(inode_s *dir, void *slots, int nr_slots);"}]},"vfat_dir_inode_operations":{"files":5,"matching_lines":6,"occurrences":6,"classifications":{"value_reference":4,"initialized_object_definition":1,"declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":156,"blob":"bd107a4e31a2","five":[45,1,0,4,"17bf585827ec"],"definition_use":"value_reference","original":"\t\tinode->i_op\t\t= &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/inode.c","physical":178,"blob":"bd107a4e31a2","five":[45,1,0,4,"17bf585827ec"],"definition_use":"value_reference","original":"\t\tinode->i_op\t\t= &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/myos_fat32.c","physical":469,"blob":"6224f1561032","five":[59,1,1,1,"4e781fb15b67"],"definition_use":"value_reference","original":"\tsbp->s_root->d_inode->i_op = &vfat_dir_inode_operations;"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":199,"blob":"9b834043d7c7","five":[41,1,0,0,"ccfef797badf"],"definition_use":"initialized_object_definition","original":"inode_ops_s vfat_dir_inode_operations = "},{"path":"mykernel/fs/fat/namei_vfat.c","physical":290,"blob":"ab8f748f3b82","five":[53,1,0,1,"ecf2d973a4b1"],"definition_use":"value_reference","original":"\tMSDOS_SB(sb)->dir_ops = &vfat_dir_inode_operations;"},{"path":"mykernel/include/linux/fs/fat.h","physical":458,"blob":"2e27019fd65d","five":[47,1,0,2,"ee5c39779158"],"definition_use":"declaration","original":"\textern inode_ops_s\tvfat_dir_inode_operations;"}]},"fat_time_fat2unix":{"files":2,"matching_lines":4,"occurrences":4,"classifications":{"comment":4},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"definition_use":"comment","original":"\t// fat_time_fat2unix(sbi, &inode->i_mtime, de->time, de->date, 0);"},{"path":"mykernel/fs/fat/inode.c","physical":195,"blob":"bd107a4e31a2","five":[63,1,0,2,"b9fcf7d09a9a"],"definition_use":"comment","original":"\t// \tfat_time_fat2unix(sbi, &inode->i_atime, 0, de->adate, 0);"},{"path":"mykernel/fs/fat/inode.c","physical":196,"blob":"bd107a4e31a2","five":[66,1,0,2,"adc020a1fc2c"],"definition_use":"comment","original":"\t// \tfat_time_fat2unix(sbi, &MSDOS_I(inode)->i_crtime, de->ctime,"},{"path":"mykernel/include/linux/fs/fat.h","physical":438,"blob":"2e27019fd65d","five":[79,1,0,1,"eb597e7f12d9"],"definition_use":"comment","original":"\t// extern void fat_time_fat2unix(struct msdos_sb_info *sbi, timespec64_s *ts,"}]}},"members":{"ctime_cs":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":197,"blob":"bd107a4e31a2","five":[35,1,0,4,"fc745a8b9631"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":78,"blob":"9b834043d7c7","five":[43,1,0,2,"86c6ce22007a"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":184,"blob":"ab8f748f3b82","five":[40,1,0,2,"5b52cf80bddc"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":178,"declaration_continuation_end":179,"blob":"bab4f2fcbc97","five":[90,2,0,16,"3bbdfc0958a1"],"base":"msdos_dir_entry","category":"member_declaration"}]},"ctime":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":196,"blob":"bd107a4e31a2","five":[66,1,0,2,"adc020a1fc2c"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":79,"blob":"9b834043d7c7","five":[38,1,0,3,"0762bda4209b"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":187,"blob":"ab8f748f3b82","five":[35,1,0,3,"8338e294aac6"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":180,"declaration_continuation_end":181,"blob":"bab4f2fcbc97","five":[63,2,0,17,"6de9b2c7069f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"cdate":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":197,"blob":"bd107a4e31a2","five":[35,1,0,4,"fc745a8b9631"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":80,"blob":"9b834043d7c7","five":[38,1,0,3,"6846c3532f58"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":188,"blob":"ab8f748f3b82","five":[35,1,0,3,"21d82491e8f4"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":182,"declaration_continuation_end":183,"blob":"bab4f2fcbc97","five":[63,2,0,17,"5b4302bf65f4"],"base":"msdos_dir_entry","category":"member_declaration"}]},"time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":81,"blob":"9b834043d7c7","five":[36,1,0,3,"c64ac6823af3"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":185,"blob":"ab8f748f3b82","five":[33,1,0,3,"061e9498367d"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":188,"declaration_continuation_end":191,"blob":"bab4f2fcbc97","five":[135,4,0,34,"fa6d10f0976f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":192,"blob":"bd107a4e31a2","five":[68,1,0,1,"b4563c6de189"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":82,"blob":"9b834043d7c7","five":[36,1,0,3,"664c73eae8fe"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":186,"blob":"ab8f748f3b82","five":[33,1,0,3,"e0ba1deded74"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":188,"declaration_continuation_end":191,"blob":"bab4f2fcbc97","five":[135,4,0,34,"fa6d10f0976f"],"base":"msdos_dir_entry","category":"member_declaration"}]},"adate":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"comment":1,"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/inode.c","physical":195,"blob":"bd107a4e31a2","five":[63,1,0,2,"b9fcf7d09a9a"],"base":"de","category":"comment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":83,"blob":"9b834043d7c7","five":[38,1,0,3,"fa26d1eb8c4d"],"base":"tmpde","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":189,"blob":"ab8f748f3b82","five":[35,1,0,3,"b9e4c060a3d2"],"base":"de","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/include/uapi/linux/msdos_fs.h","physical":184,"declaration_continuation_end":185,"blob":"bab4f2fcbc97","five":[70,2,0,17,"42d72355e561"],"base":"msdos_dir_entry","category":"member_declaration"}]},"create_time_cs":{"files":3,"matching_lines":3,"occurrences":3,"classifications":{"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":78,"blob":"9b834043d7c7","five":[43,1,0,2,"86c6ce22007a"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":184,"blob":"ab8f748f3b82","five":[40,1,0,2,"5b52cf80bddc"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":116,"declaration_continuation_end":116,"blob":"f03f3c0c1ec7","five":[22,1,1,3,"7fb10040fd90"],"base":"FAT32_inode_info","category":"member_declaration"}]},"create_date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":484,"blob":"6224f1561032","five":[27,1,1,1,"a2bc7efff546"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":79,"blob":"9b834043d7c7","five":[38,1,0,3,"0762bda4209b"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":188,"blob":"ab8f748f3b82","five":[35,1,0,3,"21d82491e8f4"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":117,"declaration_continuation_end":117,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"975fa9abf5b2"],"base":"FAT32_inode_info","category":"member_declaration"}]},"create_time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":485,"blob":"6224f1561032","five":[27,1,1,1,"b263e620c7a7"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":80,"blob":"9b834043d7c7","five":[38,1,0,3,"6846c3532f58"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":187,"blob":"ab8f748f3b82","five":[35,1,0,3,"8338e294aac6"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":118,"declaration_continuation_end":118,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"efa849b5d356"],"base":"FAT32_inode_info","category":"member_declaration"}]},"write_date":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":486,"blob":"6224f1561032","five":[26,1,1,1,"dd9db0f2d14b"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":81,"blob":"9b834043d7c7","five":[36,1,0,3,"c64ac6823af3"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":186,"blob":"ab8f748f3b82","five":[33,1,0,3,"e0ba1deded74"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":120,"declaration_continuation_end":120,"blob":"f03f3c0c1ec7","five":[19,1,1,3,"e89614693051"],"base":"FAT32_inode_info","category":"member_declaration"}]},"write_time":{"files":4,"matching_lines":4,"occurrences":4,"classifications":{"scoped_assignment":3,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32.c","physical":487,"blob":"6224f1561032","five":[26,1,1,1,"2cd52ef2b4f2"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":82,"blob":"9b834043d7c7","five":[36,1,0,3,"664c73eae8fe"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":185,"blob":"ab8f748f3b82","five":[33,1,0,3,"061e9498367d"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":121,"declaration_continuation_end":121,"blob":"f03f3c0c1ec7","five":[19,1,1,3,"8f72ffb7469f"],"base":"FAT32_inode_info","category":"member_declaration"}]},"access_date":{"files":3,"matching_lines":3,"occurrences":3,"classifications":{"scoped_assignment":2,"member_declaration":1},"hits":[{"path":"mykernel/fs/fat/myos_fat32_namei.c","physical":83,"blob":"9b834043d7c7","five":[38,1,0,3,"fa26d1eb8c4d"],"base":"finode","category":"scoped_assignment","source_target":"lvalue"},{"path":"mykernel/fs/fat/namei_vfat.c","physical":189,"blob":"ab8f748f3b82","five":[35,1,0,3,"b9e4c060a3d2"],"base":"finode","category":"scoped_assignment","source_target":"rvalue_or_use"},{"path":"mykernel/include/linux/fs/fat32.h","physical":123,"declaration_continuation_end":123,"blob":"f03f3c0c1ec7","five":[20,1,1,3,"6225b6e5e6d8"],"base":"FAT32_inode_info","category":"member_declaration"}]}}}}
{"252_contract_search":{"pin":"05c34fc66ec7","selection":"仅固定主线顶层文件名含合同编号且以 -contract.md 结尾的文件","num_files":252,"findings":{"finode->create_date":[],"finode->write_time":[],"de->ctime_cs":[],"tmpde->ctime":[],"vfat_build_slots":[["257-kernel-fat-alias-checksum-contract.md",[254,282,283,284,285]],["294-kernel-fat-first-cluster-fields-contract.md",[184,614]],["86-user-fat-directory-mutation-contract.md",[79]]],"FAT32_lookup":[["294-kernel-fat-first-cluster-fields-contract.md",[183,617]],["58-user-lookup-callback-contract.md",[59,75,77,89,99]],["59-user-fat-dir-iterator-contract.md",[57,85]],["60-user-fat-name-parse-contract.md",[57,59,83,89]],["62-user-fat-superblock-binding-contract.md",[130]]]}}}
```

## R245-01 的证据件独取

以下七项均在本件取数时直接从原作者具名日志取回。本件保存自己的 UTC 和上海时刻、原行和事件含义，也对应 D 的实用行。已知时点与完整写件边界分列。

```json
{"three_original_M_windows":[{"origin":["M245",28,28,"e072a1bd6d9e"],"key":"/signed_at","type":"str","value_short12":"8946fa4a56d3","value":"2026-12-27T19:03:23.147180+08:00"},{"origin":["M245",42,42,"ebbc422e9e32"],"key":"/P13","type":"dict","value_short12":"3be8122c366a","value":{"native":[775,"2026-12-27T11:03:23.406Z","2f2d8d2f2a86"],"field_order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[409292,403218,0,85,0,409377],"cumulative":[33190570,32778981,0,62844,11417,33253414],"maximum_observed_single_input":409292,"context_window":475000}},["M245",73,73,"66736d828e75"]],"original_author":{"origin":["M245",22,22,"2a60608e9721"],"key":"/author_task_id","type":"str","value_short12":"e8b2b87f5a62","value":"01a2b717-2832-70b0-853d-176c536013ec"},"original_turn":{"origin":["M245",23,23,"5cb1c0db20d0"],"key":"/turn","type":"str","value_short12":"79a39d4eb447","value":"01a2b717-3e6b-74c3-a4b4-b33fb4d3eb6b"},"original_claim_shanghai":"2026-12-27T19:03:23.147180+08:00","old_clock_difference_us":258820,"ordered_actual_native":[770,771,772,774,775,783,785],"bounded_peak":{"start":{"ordinal":23,"physical":24,"utc":"2026-12-27T10:41:29.473Z","sha256_short12":"00d0e0f525aa"},"through":785,"peak":409292,"native":{"ordinal":775,"physical":776,"utc":"2026-12-27T11:03:23.406Z","sha256_short12":"2f2d8d2f2a86"},"window":475000},"own_role":"E","comparison":"771 早于 M245 自报签时。775 晚 258820 微秒。783 是实际写件调用，785 是匹配的返回上界。所称微秒的落签缺单独事件。","d246_previous":[["D246",51,51,"f1d62e051000"],["E246",45,45,"4447d525fc91"],["E246",54,54,"123c260143e0"],["T246",161,161,"2373441be61a"],["I246",173,173,"a808b68d0805"]]}
{"770":{"native":{"ordinal":770,"physical":771,"utc":"2026-12-27T11:03:17.901Z","sha256_short12":"96d247f63116"},"utc":"2026-12-27T11:03:17.901Z","shanghai":"2026-12-27T19:03:17.901000+08:00","type":"custom_tool_call_output","role":"M 四案原返回","original_bytes_sha256_short12":"96d247f63116","state_key":"EXEC-105:native:770","tool_event_fields":{},"call_identity_short12":"89cf9f8ec0f3","use":"M 四案原返回","D247_actual_consumption":[6528,6528,"13f020ab75fa"]}}
{"771":{"native":{"ordinal":771,"physical":772,"utc":"2026-12-27T11:03:17.911Z","sha256_short12":"3694f32237d5"},"utc":"2026-12-27T11:03:17.911Z","shanghai":"2026-12-27T19:03:17.911000+08:00","type":"token_count","role":"声明前原计量","original_bytes_sha256_short12":"3694f32237d5","state_key":"EXEC-105:native:771","last":[403251,402723,0,125,33,403376],"total":[32781278,32375763,0,62759,11417,32844037],"window":475000,"use":"771 到达时计量实际可得","D247_actual_consumption":[6529,6529,"c32c96117d0e"]}}
{"772":{"native":{"ordinal":772,"physical":773,"utc":"2026-12-27T11:03:22.238Z","sha256_short12":"325480360f77"},"utc":"2026-12-27T11:03:22.238Z","shanghai":"2026-12-27T19:03:22.238000+08:00","type":"custom_tool_call","role":"拟稿工具调用","original_bytes_sha256_short12":"325480360f77","state_key":"EXEC-105:native:772","tool_event_fields":{"name":"exec","status":"completed"},"call_identity_short12":"a638427c59a6","use":"拟稿工具调用","D247_actual_consumption":[6530,6530,"5bcb6e448d59"]}}
{"774":{"native":{"ordinal":774,"physical":775,"utc":"2026-12-27T11:03:23.405Z","sha256_short12":"ddee46250f99"},"utc":"2026-12-27T11:03:23.405Z","shanghai":"2026-12-27T19:03:23.405000+08:00","type":"custom_tool_call_output","role":"中间原生返回","original_bytes_sha256_short12":"ddee46250f99","state_key":"EXEC-105:native:774","tool_event_fields":{},"call_identity_short12":"a638427c59a6","use":"中间原生返回","D247_actual_consumption":[6531,6531,"8aab94a5f4df"]}}
{"775":{"native":{"ordinal":775,"physical":776,"utc":"2026-12-27T11:03:23.406Z","sha256_short12":"2f2d8d2f2a86"},"utc":"2026-12-27T11:03:23.406Z","shanghai":"2026-12-27T19:03:23.406000+08:00","type":"token_count","role":"M 所引计量","original_bytes_sha256_short12":"2f2d8d2f2a86","state_key":"EXEC-105:native:775","last":[409292,403218,0,85,0,409377],"total":[33190570,32778981,0,62844,11417,33253414],"window":475000,"use":"775 到达时计量实际可得","D247_actual_consumption":[6532,6532,"fad8aae077b2"]}}
{"783":{"native":{"ordinal":783,"physical":784,"utc":"2026-12-27T11:03:34.546Z","sha256_short12":"24675bbc17bb"},"utc":"2026-12-27T11:03:34.546Z","shanghai":"2026-12-27T19:03:34.546000+08:00","type":"custom_tool_call","role":"实际写件调用","original_bytes_sha256_short12":"24675bbc17bb","state_key":"EXEC-105:native:783","tool_event_fields":{"name":"exec","status":"completed"},"call_identity_short12":"d235b5ddf3ee","use":"实际写件调用","D247_actual_consumption":[6533,6533,"d4eb6a2c3a09"]}}
{"785":{"native":{"ordinal":785,"physical":786,"utc":"2026-12-27T11:03:34.774Z","sha256_short12":"2689d0ce5977"},"utc":"2026-12-27T11:03:34.774Z","shanghai":"2026-12-27T19:03:34.774000+08:00","type":"custom_tool_call_output","role":"完整写件返回上界","original_bytes_sha256_short12":"2689d0ce5977","state_key":"EXEC-105:native:785","tool_event_fields":{},"call_identity_short12":"d235b5ddf3ee","use":"完整写件返回上界","D247_actual_consumption":[6534,6534,"87677823ea6f"]}}
```

## R245-03 的证据件独取

每项原审由首次含文件的固定提交直接取。每条附原审行及类型、D246 的旧消费位置和当前 D 中真实使用的行。首发元数据与诊断分别列，目录行仅定位。

```json
{"OR173":{"period":173,"task":"CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173","commit":"9f88faad1f52","parent":"e9f9ccd7c0fe","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md","blob":"a4396779acd4","five":[30736,287,0,0,"99f271467166"],"initial_metadata":["OR173",1,54,"dc94002c5022"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-A-X14b","first_review_native_id_candidates":[],"signed_identity_lines":[{"span":["OR173",56,56,"dff9467af756"],"value":"task_id: MYOS2-LEAD-002-CODEX-REVIEW-173"},{"span":["OR173",63,63,"1e3d9e59ddfd"],"value":"reviewer: MYOS2-A-X14b"}],"embedded":["OR173",55,287,"166997edb0d8"],"end":["OR173",287,287,"2a547796978b"],"original_end_text":"工作令第30条以 173 的实际主线裁定及同轮 174 正式入口的成功回读计满本窗口 5/5。该项正式回读归 X14。174 作者开工仍须 Owner 恢复。本报告截至 173 作者发表后的 G04，仅为主线提供本轮裁定依据。","original_set":["R173-01"],"first_issue_members":["CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01"],"real_tree_addition":true}}
{"OR174":{"period":174,"task":"CORE-KERNEL-PACKED-BCD-174","commit":"1f892c961e2c","parent":"cdd563294349","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md","blob":"0adca1c82aec","five":[37947,413,0,0,"2d037927e598"],"initial_metadata":["OR174",1,85,"5d928f40d2b6"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-174","first_review_native_id_candidates":["01a2359d-6fe3-7010-aea0-b180af5f1488","01a22f30-ddbe-7641-aeca-413102bb53f7","01a23590-9951-73b0-94e8-20bd5c556891"],"signed_identity_lines":[{"span":["OR174",87,87,"03f81e50b42f"],"value":"task_id: MYOS2-LEAD-002-CODEX-REVIEW-174"},{"span":["OR174",94,94,"bbafab16000b"],"value":"reviewer: MYOS2-LEAD-002-CODEX-REVIEW-174"},{"span":["OR174",222,222,"5f498a32391d"],"value":"本席为 `MYOS2-LEAD-002-CODEX-REVIEW-174`，实例 `01a2359d-6fe3-7010-aea0-b180af5f1488`，派单登记 `/root/reviewer_174`，选择 Astra／max。主线 X14 实例 `01a22f30-ddbe-7641-aeca-413102bb53f7`，登记选择 Astra／ultra。实际作者为 EXEC-34，实例 `01a23590-9951-73b0-94e8-20bd5c556891`，登记选择 Sol／max。写入者为 X14。244 末段记载旧席预派，现行工作令第 31 条、此次真实派单及作者回执确定本批署名。后台真实模型与推理档均 `UNATTESTED`。本席独立于作者和设计席位，本报告交 X14 作流程裁定。"}],"embedded":["OR174",86,413,"f953f0327499"],"end":["OR174",413,413,"14053aa00d42"],"original_end_text":"本席使用固定 Git 对象、已保留的 API／讨论原页、普通文本解析和有限整数核算。项目程序或脚本、预处理、编译、链接、Graphviz、QEMU、实机及硬件 I/O 的本席执行次数均为零。完整本地 P9 和运行时状态均为 `NOT_RUN`。","original_set":["R174-01"],"first_issue_members":["CORE-KERNEL-PACKED-BCD-174::R174-01"],"real_tree_addition":true}}
{"OR175":{"period":175,"task":"CORE-KERNEL-RTC-CALENDAR-FIELDS-175","commit":"a2dbc69c5058","parent":"1f892c961e2c","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md","blob":"a4b8ad10abdf","five":[32604,354,0,0,"1dd07f6f2578"],"initial_metadata":["OR175",1,88,"4b91a9c83def"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-175","first_review_native_id_candidates":[],"signed_identity_lines":[{"span":["OR175",90,90,"3d42f7fafc5d"],"value":"task_id: MYOS2-LEAD-002-CODEX-REVIEW-175"}],"embedded":["OR175",89,354,"dee71269161b"],"end":["OR175",354,354,"b2ecab96bb19"],"original_end_text":"`U174-01/02` 延续原批 BCD 的工具链、设备采样、越域及副作用输入边界。`U175-01` 保留指针形参诊断及产物，`U175-02` 保留 RTC、时区、负秒、年代全域和外部状态。以上均为证据边界。技术裁定限合同的十个普通正秒、普通输出对象、零偏移和给定位宽，每个字段是源码模型值。阶段 2 仅执行本席普通文本与整数核对。项目程序／脚本、预处理、编译、链接、Graphviz、QEMU、实机及硬件 I/O 的本席执行次数为零。完整本地 P9 与实际运行均为 `NOT_RUN`。","original_set":["R175-01","R175-02"],"first_issue_members":["CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01","CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02"],"real_tree_addition":true}}
{"OR176":{"period":176,"task":"CORE-KERNEL-WIDE-PRODUCT-SCALING-176","commit":"1e1ef89a2ac8","parent":"a2dbc69c5058","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md","blob":"faa7e197ef6c","five":[29021,316,0,0,"7b714d1d926b"],"initial_metadata":["OR176",1,88,"f179f2b90426"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-176","first_review_native_id_candidates":["01a235f6-0bec-7360-90d9-df73018d2eab","01a235e6-b118-7e41-bbda-3a254d9d0298","01a235d6-f167-75e0-80a5-131c01e61762","01a22f30-ddbe-7641-aeca-413102bb53f7"],"signed_identity_lines":[{"span":["OR176",97,97,"c179d6782561"],"value":"reviewer: MYOS2-LEAD-002-CODEX-REVIEW-176"},{"span":["OR176",308,308,"4c2782c21d72"],"value":"本人是 `MYOS2-LEAD-002-CODEX-REVIEW-176`，实例 `01a235f6-0bec-7360-90d9-df73018d2eab`，派单原件短摘要 `96e9bb24add2`，本地导航名「MYOS2-A-X14-review176 宽乘积缩放独审」。176 作者 EXEC-36 为 `01a235e6-b118-7e41-bbda-3a254d9d0298`，246 设计者为 `01a235d6-f167-75e0-80a5-131c01e61762`。三席独立，本席未参与受审内容的设计、写作或修订。客户端登记依次为独审 Astra/max、作者 Sol/max、设计 Astra/max。X14 是唯一发表人，父实例 `01a22f30-ddbe-7641-aeca-413102bb53f7` 登记 Astra/ultra。实际后台模型和档位为 `UNATTESTED`。"}],"embedded":["OR176",89,316,"454de2fd7e12"],"end":["OR176",316,316,"8034b917bb36"],"original_end_text":"P9 的可读项已核真实来源通道、直接 master 公约 L6 原句、分支双向指纹及适用措辞。编译选项在 time L41 / master L40 的整行摘要为 `cbbe2a0a6613` / `c507a180ec1d`，panic 两边 L79 为 `fbc05cdd7f27` / `274d8814828a`，四行均本侧一次、对侧零次。第 9、10、12 项的代码件、补丁、聊天拆件条件均未触发。U174-01/02、U175-01/02 继续保留原工具链、设备、时区及值域边界。U176-01 记录活动覆盖门、ABI、诊断与产物待证，U176-02 记录题外位移、极值、零除数、过宽商及副作用输入待证。阶段 2 的本次工作限 Git、文本与普通整数复核。完整本地 P9、项目程序或脚本、预处理编译链接、Graphviz、QEMU、实机与真实设备 I/O 均为 `NOT_RUN`。","original_set":["R176-01","R176-02"],"first_issue_members":["CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01","CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02"],"real_tree_addition":true}}
{"OR179":{"period":179,"task":"CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179","commit":"ee2b7f4f92fc","parent":"35b0e04ffff8","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md","blob":"5b9b564cd19d","five":[27128,267,0,0,"ff4eccfe72c5"],"initial_metadata":["OR179",1,87,"fb2636c59ac4"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-179","first_review_native_id_candidates":[],"signed_identity_lines":[{"span":["OR179",101,101,"3972d5725a5b"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-179"},{"span":["OR179",267,267,"3e6b17149d33"],"value":"署名　MYOS2-LEAD-002-CODEX-REVIEW-179　·　2026-12-12　上海时间"}],"embedded":["OR179",88,267,"ff279f847f44"],"end":["OR179",267,267,"3e6b17149d33"],"original_end_text":"署名　MYOS2-LEAD-002-CODEX-REVIEW-179　·　2026-12-12　上海时间","original_set":["R179-01","R179-02"],"first_issue_members":["CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01","CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02"],"real_tree_addition":true}}
{"OR181":{"period":181,"task":"CORE-KERNEL-DEVICE-NUMBER-FIELDS-181","commit":"09e2f34ac907","parent":"19b18b7871fe","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md","blob":"35ba6a779da5","five":[27830,295,0,0,"f552f1cd32bc"],"initial_metadata":["OR181",1,87,"4a41cafe341b"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-181","first_review_native_id_candidates":["01a268c0-55bf-7612-96c7-f02098f66822"],"signed_identity_lines":[{"span":["OR181",96,96,"0d2e09d3d7d9"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-181"},{"span":["OR181",295,295,"31331478f485"],"value":"独审署名　`MYOS2-LEAD-002-CODEX-REVIEW-181`，实际实例 `01a268c0-55bf-7612-96c7-f02098f66822`。派单可见 `gpt-6.2-astra / max`，独立后台证明 `UNATTESTED`。本人按 §31 阅读 16 项项目规范全文，工作令读至 L610，另读 MA 共用 1.1-r10.359 的 01–14、16 全文与入口，以及 Mne 的项目接收／命名指定范围。28 项个人读账逐项留存。合同设计、六件作者、独审为三个不同实例。2026-12-12，上海时间。"}],"embedded":["OR181",88,295,"f5884e8ee90d"],"end":["OR181",295,295,"31331478f485"],"original_end_text":"独审署名　`MYOS2-LEAD-002-CODEX-REVIEW-181`，实际实例 `01a268c0-55bf-7612-96c7-f02098f66822`。派单可见 `gpt-6.2-astra / max`，独立后台证明 `UNATTESTED`。本人按 §31 阅读 16 项项目规范全文，工作令读至 L610，另读 MA 共用 1.1-r10.359 的 01–14、16 全文与入口，以及 Mne 的项目接收／命名指定范围。28 项个人读账逐项留存。合同设计、六件作者、独审为三个不同实例。2026-12-12，上海时间。","original_set":["R181-01","R181-02"],"first_issue_members":["CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01","CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02"],"real_tree_addition":true}}
{"OR183":{"period":183,"task":"CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183","commit":"bb6bf400ba90","parent":"3f423bc3a9b7","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md","blob":"592bce451de7","five":[32484,282,0,0,"6ae14a8366e0"],"initial_metadata":["OR183",1,84,"954927b4b837"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-183","first_review_native_id_candidates":["01a2691e-6c7a-7d21-86ba-63306ad785cd","01a26901-ae3f-7f91-a3f6-5c93dd696879","01a2690d-4b78-7e51-9a1c-1844ed3d55d6"],"signed_identity_lines":[{"span":["OR183",98,98,"ec7a16233b36"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-183"},{"span":["OR183",282,282,"5bfd99da3482"],"value":"独审 `MYOS2-LEAD-002-CODEX-REVIEW-183`，真实派单 UUID `01a2691e-6c7a-7d21-86ba-63306ad785cd`。界面配置 `gpt-6.2-astra / max`，后端独立认证 `UNATTESTED`。253 设计者 UUID `01a26901-ae3f-7f91-a3f6-5c93dd696879`，六件作者 `MYOS2-LEAD-002-CODEX-EXEC-43` 的 UUID 为 `01a2690d-4b78-7e51-9a1c-1844ed3d55d6`、界面配置 `gpt-6.2-sol / max`。三者为不同实例，本人承担本件独审。2026-12-12，上海。"}],"embedded":["OR183",85,282,"53dda0c32d53"],"end":["OR183",282,282,"5bfd99da3482"],"original_end_text":"独审 `MYOS2-LEAD-002-CODEX-REVIEW-183`，真实派单 UUID `01a2691e-6c7a-7d21-86ba-63306ad785cd`。界面配置 `gpt-6.2-astra / max`，后端独立认证 `UNATTESTED`。253 设计者 UUID `01a26901-ae3f-7f91-a3f6-5c93dd696879`，六件作者 `MYOS2-LEAD-002-CODEX-EXEC-43` 的 UUID 为 `01a2690d-4b78-7e51-9a1c-1844ed3d55d6`、界面配置 `gpt-6.2-sol / max`。三者为不同实例，本人承担本件独审。2026-12-12，上海。","original_set":["R183-01"],"first_issue_members":["CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01"],"real_tree_addition":true}}
{"OR184":{"period":184,"task":"CORE-KERNEL-TTY-POSITIONED-OUTPUT-184","commit":"ac29315d3aa9","parent":"bb6bf400ba90","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md","blob":"241be1c4ed04","five":[36099,311,0,0,"53768d6af8fa"],"initial_metadata":["OR184",1,87,"401c8f85d6e1"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-184","first_review_native_id_candidates":["01a26957-05e2-7752-aa6c-a0ec6fb35144","01a2692e-420d-7000-9c65-0f0814ac9661","01a26942-658b-7201-9e9b-aa559a90beac"],"signed_identity_lines":[{"span":["OR184",101,101,"f683d107b1b9"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-184"},{"span":["OR184",311,311,"f00c9dcdaac5"],"value":"独审 `MYOS2-LEAD-002-CODEX-REVIEW-184`，真实派单 `01a26957-05e2-7752-aa6c-a0ec6fb35144`，界面 `gpt-6.2-astra / max`，后端 `UNATTESTED`。254 设计者 `01a2692e-420d-7000-9c65-0f0814ac9661` 与六件作者 `01a26942-658b-7201-9e9b-aa559a90beac` 各有独立实例。本席按工作令 §31 实读 16 项项目规范至工作令 L610，MA 共用 1.1-r10.359 十五条全文至 L572，连同接收配套及 Mne 局部接收、命名共 28 项，个人读账见自检短摘要 `636239cc6590`。完整本地 P9、预处理、项目程序或脚本、编译链接、Graphviz、设备 I/O、VM、实机和项目运行均为 `NOT_RUN`。"}],"embedded":["OR184",88,311,"b85b924093c5"],"end":["OR184",311,311,"f00c9dcdaac5"],"original_end_text":"独审 `MYOS2-LEAD-002-CODEX-REVIEW-184`，真实派单 `01a26957-05e2-7752-aa6c-a0ec6fb35144`，界面 `gpt-6.2-astra / max`，后端 `UNATTESTED`。254 设计者 `01a2692e-420d-7000-9c65-0f0814ac9661` 与六件作者 `01a26942-658b-7201-9e9b-aa559a90beac` 各有独立实例。本席按工作令 §31 实读 16 项项目规范至工作令 L610，MA 共用 1.1-r10.359 十五条全文至 L572，连同接收配套及 Mne 局部接收、命名共 28 项，个人读账见自检短摘要 `636239cc6590`。完整本地 P9、预处理、项目程序或脚本、编译链接、Graphviz、设备 I/O、VM、实机和项目运行均为 `NOT_RUN`。","original_set":["R184-01","R184-02"],"first_issue_members":["CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01","CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02"],"real_tree_addition":true}}
{"OR185":{"period":185,"task":"CORE-KERNEL-ERRNO-NAME-LOOKUP-185","commit":"8a9405be31cf","parent":"ac29315d3aa9","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md","blob":"acac50c0ae36","five":[26236,278,0,0,"d9548bce1d82"],"initial_metadata":["OR185",1,86,"97bab04fa603"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-185","first_review_native_id_candidates":["01a26983-53ab-7113-8fae-b3f743afd342"],"signed_identity_lines":[{"span":["OR185",100,100,"9c3f07314aa0"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-185"},{"span":["OR185",278,278,"2d5376c481f9"],"value":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-185`，实际后台实例 `01a26983-53ab-7113-8fae-b3f743afd342`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。本报告交 MYOS2-A-X14 核署名、范围及发表版本。"}],"embedded":["OR185",87,278,"e9fefa43d774"],"end":["OR185",278,278,"2d5376c481f9"],"original_end_text":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-185`，实际后台实例 `01a26983-53ab-7113-8fae-b3f743afd342`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。本报告交 MYOS2-A-X14 核署名、范围及发表版本。","original_set":["R185-01"],"first_issue_members":["CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01"],"real_tree_addition":true}}
{"OR186":{"period":186,"task":"CORE-KERNEL-BITMAP-COMPLEMENT-186","commit":"0887d2907f15","parent":"8a9405be31cf","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md","blob":"2da8cfcd5815","five":[36684,326,0,0,"5d121d16803e"],"initial_metadata":["OR186",1,87,"94af4b07030a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-186","first_review_native_id_candidates":["01a269b1-a947-7551-be95-1f7eb7f950cd"],"signed_identity_lines":[{"span":["OR186",101,101,"e0bcc61a8f73"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-186"},{"span":["OR186",326,326,"2cd8fceb5cca"],"value":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-186`，实际实例 `01a269b1-a947-7551-be95-1f7eb7f950cd`。派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。"}],"embedded":["OR186",88,326,"c561cf431e62"],"end":["OR186",326,326,"2cd8fceb5cca"],"original_end_text":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-186`，实际实例 `01a269b1-a947-7551-be95-1f7eb7f950cd`。派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。","original_set":["R186-01","R186-02"],"first_issue_members":["CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01","CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02"],"real_tree_addition":true}}
{"OR187":{"period":187,"task":"CORE-KERNEL-FAT-ALIAS-CHECKSUM-187","commit":"831878d0be43","parent":"0887d2907f15","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md","blob":"d8acff64ffe7","five":[28932,285,0,0,"f42f2a1dc6b8"],"initial_metadata":["OR187",1,87,"70094acea2f6"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-187","first_review_native_id_candidates":["01a269e0-a7dd-7bf1-a386-f262c0cb1e1b"],"signed_identity_lines":[{"span":["OR187",94,94,"e807acaf2327"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-187"},{"span":["OR187",285,285,"22b14ca9d2d8"],"value":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-187`，实际实例 `01a269e0-a7dd-7bf1-a386-f262c0cb1e1b`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。"}],"embedded":["OR187",88,285,"add4ad286260"],"end":["OR187",285,285,"22b14ca9d2d8"],"original_end_text":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-187`，实际实例 `01a269e0-a7dd-7bf1-a386-f262c0cb1e1b`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。","original_set":["R187-01"],"first_issue_members":["CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01"],"real_tree_addition":true}}
{"OR188":{"period":188,"task":"CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188","commit":"476080339aea","parent":"831878d0be43","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md","blob":"a3f3d9e92faf","five":[29181,271,0,0,"3aaa10cfa317"],"initial_metadata":["OR188",1,90,"6d37050aec6c"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-188","first_review_native_id_candidates":["01a26a0e-6e34-7b51-a745-1ab2ffef9412"],"signed_identity_lines":[{"span":["OR188",97,97,"c258677fac79"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-188"},{"span":["OR188",271,271,"21b879b66c71"],"value":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-188`，实际实例 `01a26a0e-6e34-7b51-a745-1ab2ffef9412`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。"}],"embedded":["OR188",91,271,"c2eb61aee662"],"end":["OR188",271,271,"21b879b66c71"],"original_end_text":"独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-188`，实际实例 `01a26a0e-6e34-7b51-a745-1ab2ffef9412`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。","original_set":["R188-01","R188-02","R188-03"],"first_issue_members":["CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01","CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02","CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03"],"real_tree_addition":true}}
{"OR190":{"period":190,"task":"CORE-KERNEL-ATA-SECTOR-GEOMETRY-190","commit":"fd514e880535","parent":"ff3b64b53be0","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md","blob":"5c9b2e4223ce","five":[28564,272,0,0,"a7b09902a249"],"initial_metadata":["OR190",1,86,"fe1fba49905a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-190","first_review_native_id_candidates":["01a26a65-68bf-7fe1-8771-9bab23abefda"],"signed_identity_lines":[{"span":["OR190",93,93,"8047195a1615"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-190"},{"span":["OR190",253,253,"c6b4ef7aca0f"],"value":"17 笔继承文档签闭逐项对回 189 的原状态、裁定人和重开条件。另三笔的 189 作者旧态均为 OPEN。189 具名原稿共 22607 字节，SHA-256 短 12 为 ed6f944b806e。发表版从 L87 嵌入。R188-01、R188-02、R188-03 的原稿 L141、L143、L152 分别对应发表 L227、L229、L238，签署者为 MYOS2-LEAD-002-CODEX-REVIEW-189。逐笔核了原判闭条件、实际签署、适用对象及重开证据。历史签闭共 20 笔，本批新增的三个退回项纳入本次裁定的 D00。 [历史文档明细](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml#L405-L614) · [189 具名裁定](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DISK-NAMING-189-review.md#L225-L244)"},{"span":["OR190",272,272,"9dca2792a0f9"],"value":"独审署名 MYOS2-LEAD-002-CODEX-REVIEW-190，实例 01a26a65-68bf-7fe1-8771-9bab23abefda。派单可见 gpt-6.2-astra / max，后台认证 UNATTESTED。"}],"embedded":["OR190",87,272,"8a71f009927e"],"end":["OR190",272,272,"9dca2792a0f9"],"original_end_text":"独审署名 MYOS2-LEAD-002-CODEX-REVIEW-190，实例 01a26a65-68bf-7fe1-8771-9bab23abefda。派单可见 gpt-6.2-astra / max，后台认证 UNATTESTED。","original_set":["R190-01","R190-02","R190-03"],"first_issue_members":["CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01","CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02","CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03"],"real_tree_addition":true}}
{"OR191":{"period":191,"task":"CORE-KERNEL-ATA-MULTIPLE-COUNT-191","commit":"5390b44ae1b7","parent":"fd514e880535","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md","blob":"293a5dd82c8a","five":[34989,277,0,0,"8dcfdb09a4ed"],"initial_metadata":["OR191",1,88,"44af25a4e037"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-191","first_review_native_id_candidates":["01a26f2c-6447-7380-8146-0994b018ce37"],"signed_identity_lines":[{"span":["OR191",95,95,"4eda9199aff8"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-191"},{"span":["OR191",200,200,"3c9ca149dc9e"],"value":"本席从固定 Git 对象取回 `fd514e880535` 的 261 合同、190 主审与检查点，并逐件比较原发表回读留存的固定 Contents。三件依次为 44,228、28,564、7,974 字节，Git Blob 短 12 为 `45ea815d69e5`、`5c9b2e4223ce`、`d428ac464ce3`。190 独审原稿由 MYOS2-LEAD-002-CODEX-REVIEW-190 签署，发表版从 L87 逐字嵌入原稿 24,390 字节，SHA-256 短 12 为 `8a71f009927e`。原稿 L153–155、157–159、161–163 对应发表 L239–241、243–245、247–249。其三笔 OPEN 已由 X14 在 190 采纳。261 和原七批停点保留历史署名，本窗由 X15 承接唯一协调与发表。[261 的身份和原停点](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L7-L49) · [190 采纳和原稿入口](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L77-L94) · [190 的三项原裁定](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L239-L249) · [原检查点](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md#L77-L99)"},{"span":["OR191",277,277,"3b0a40c3390c"],"value":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-191，后台实例 `01a26f2c-6447-7380-8146-0994b018ce37`。派单显示 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。"}],"embedded":["OR191",89,277,"bf5ccb9b97eb"],"end":["OR191",277,277,"3b0a40c3390c"],"original_end_text":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-191，后台实例 `01a26f2c-6447-7380-8146-0994b018ce37`。派单显示 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。","original_set":["R191-01","R191-02"],"first_issue_members":["CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01","CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02"],"real_tree_addition":true}}
{"OR192":{"period":192,"task":"CORE-KERNEL-ATA-TASKFILE-ADDRESS-192","commit":"6187c9b07a86","parent":"5390b44ae1b7","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md","blob":"a2be7b9cf7eb","five":[34246,283,0,0,"a64aa6298d20"],"initial_metadata":["OR192",1,87,"b251fa0323c2"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-192","first_review_native_id_candidates":["01a26f69-5f9c-7860-a97c-b8207344094a","01a26f3c-2ed9-79c0-9638-60cf9c5fa448","01a26f49-2347-79e3-813d-87c9c78b30a9"],"signed_identity_lines":[{"span":["OR192",94,94,"49b53aa02442"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-192"},{"span":["OR192",200,200,"55dbd7442a05"],"value":"本席为 MYOS2-LEAD-002-CODEX-REVIEW-192，实例 `01a26f69-5f9c-7860-a97c-b8207344094a`。派单显示 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。262 设计实例为 `01a26f3c-2ed9-79c0-9638-60cf9c5fa448`。作者 MYOS2-LEAD-002-CODEX-EXEC-52，实例 `01a26f49-2347-79e3-813d-87c9c78b30a9`，派单显示 `gpt-6.2-sol / max`。MYOS2-A-X15 统一协调和发表。[合同指定的职责及回避](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L280-L283)"},{"span":["OR192",283,283,"4a7cd33becda"],"value":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-192，实例 `01a26f69-5f9c-7860-a97c-b8207344094a`。可见配置 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。"}],"embedded":["OR192",88,283,"4c038717dc43"],"end":["OR192",283,283,"4a7cd33becda"],"original_end_text":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-192，实例 `01a26f69-5f9c-7860-a97c-b8207344094a`。可见配置 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。","original_set":["R192-01","R192-02"],"first_issue_members":["CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01","CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02"],"real_tree_addition":true}}
{"OR193":{"period":193,"task":"CORE-KERNEL-ATA-FLUSH-CAPABILITY-193","commit":"9fd9d54f51f3","parent":"6187c9b07a86","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md","blob":"ad3a61f8b018","five":[30168,268,0,0,"e45b0c7f9ca5"],"initial_metadata":["OR193",1,85,"421190623f81"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-193","first_review_native_id_candidates":["01a26f9d-59ae-7452-b80a-e823c05e2214","01a26f88-aeea-7cc2-85c2-c59ab2e87268","01a26f78-b716-7290-8332-534424e56db2"],"signed_identity_lines":[{"span":["OR193",92,92,"d733b3cba4af"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-193"},{"span":["OR193",191,191,"4ed3852841bf"],"value":"独审人 MYOS2-LEAD-002-CODEX-REVIEW-193，实例 01a26f9d-59ae-7452-b80a-e823c05e2214，可见配置 gpt-6.2-astra / max。作者 MYOS2-LEAD-002-CODEX-EXEC-53，实例 01a26f88-aeea-7cc2-85c2-c59ab2e87268，可见配置 gpt-6.2-sol / max。263 的设计实例为 01a26f78-b716-7290-8332-534424e56db2。后台认证 UNATTESTED。MYOS2-A-X15 协调和发表。[263 的回避、分工与工作边界](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L638-L644)"},{"span":["OR193",268,268,"3faaedaa2c6d"],"value":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-193，实例 01a26f9d-59ae-7452-b80a-e823c05e2214。"}],"embedded":["OR193",86,268,"0769a9790356"],"end":["OR193",268,268,"3faaedaa2c6d"],"original_end_text":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-193，实例 01a26f9d-59ae-7452-b80a-e823c05e2214。","original_set":["R193-01"],"first_issue_members":["CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01"],"real_tree_addition":true}}
{"OR194":{"period":194,"task":"CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194","commit":"8ee2bf4e7572","parent":"9fd9d54f51f3","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md","blob":"6a34321756c6","five":[34389,265,0,0,"1b847d51aea8"],"initial_metadata":["OR194",1,85,"eda0074b908a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-194","first_review_native_id_candidates":["01a26fcd-55f3-7f20-8346-2abc908003e7","01a26fa9-f977-7bf1-9d3b-65731e08617c","01a26fb9-7420-7490-866e-7b90cf8c630b"],"signed_identity_lines":[{"span":["OR194",93,93,"a414193dcbdd"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-194"},{"span":["OR194",197,197,"d3b75fefd6e3"],"value":"独审人 MYOS2-LEAD-002-CODEX-REVIEW-194，实例 01a26fcd-55f3-7f20-8346-2abc908003e7，可见配置 gpt-6.2-astra / max。264 设计者 MYOS2-LEAD-002-CODEX-DESIGN-194，实例 01a26fa9-f977-7bf1-9d3b-65731e08617c，配置 gpt-6.2-astra / max。194 作者 MYOS2-LEAD-002-CODEX-EXEC-54，实例 01a26fb9-7420-7490-866e-7b90cf8c630b，配置 gpt-6.2-sol / max。三席实例各异。MYOS2-A-X15 负责协调、采纳和发表。后台认证 UNATTESTED。[264 的签署人与发表人](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L688) · [作者署名与实例](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/MANIFEST.md#L8-L16) · [独审职责与回避](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L680-L684)"},{"span":["OR194",265,265,"873efd308737"],"value":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-194，实例 01a26fcd-55f3-7f20-8346-2abc908003e7。"}],"embedded":["OR194",86,265,"21d2e37ea505"],"end":["OR194",265,265,"873efd308737"],"original_end_text":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-194，实例 01a26fcd-55f3-7f20-8346-2abc908003e7。","original_set":["R194-01","R194-02"],"first_issue_members":["CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01","CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02"],"real_tree_addition":true}}
{"OR195":{"period":195,"task":"CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195","commit":"caebeb9420c1","parent":"8ee2bf4e7572","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md","blob":"38d8dbf8de5a","five":[38115,310,0,0,"589288f04086"],"initial_metadata":["OR195",1,86,"b925475a32bb"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-195","first_review_native_id_candidates":["01a27003-8a57-7c43-a6d6-c8528b55a03d","01a26fda-5de1-7910-a605-3f96257f0cbe","01a26fe9-6bf9-7d92-a158-51e536c09183"],"signed_identity_lines":[{"span":["OR195",94,94,"434063477a03"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-195"},{"span":["OR195",202,202,"fda702646282"],"value":"我以 MYOS2-LEAD-002-CODEX-REVIEW-195 签署，实例为 `01a27003-8a57-7c43-a6d6-c8528b55a03d`，可见配置为 `gpt-6.2-astra / max`，后台认证为 `UNATTESTED`。265 设计者为实例 `01a26fda-5de1-7910-a605-3f96257f0cbe`，执行作者 MYOS2-LEAD-002-CODEX-EXEC-55 为实例 `01a26fe9-6bf9-7d92-a158-51e536c09183`。X15 承担流程核验、采纳及发表。[265 的角色与回避规定](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1260-L1261) · [265 设计者签署](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1268) · [195 作者与可见配置](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/MANIFEST.md#L7-L14)"},{"span":["OR195",310,310,"656c67717d43"],"value":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-195，实例 `01a27003-8a57-7c43-a6d6-c8528b55a03d`。"}],"embedded":["OR195",87,310,"8a29c2de3e27"],"end":["OR195",310,310,"656c67717d43"],"original_end_text":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-195，实例 `01a27003-8a57-7c43-a6d6-c8528b55a03d`。","original_set":["R195-01","R195-02"],"first_issue_members":["CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01","CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02"],"real_tree_addition":true}}
{"OR196":{"period":196,"task":"CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196","commit":"5b549d906a7a","parent":"caebeb9420c1","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md","blob":"8c744286ab5f","five":[39623,319,0,0,"4e2d62127368"],"initial_metadata":["OR196",1,87,"d4a6adb7f618"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-196","first_review_native_id_candidates":["01a27459-d5c3-7740-8624-20601ec38321"],"signed_identity_lines":[{"span":["OR196",95,95,"3f1d6b90e0fb"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-196"},{"span":["OR196",319,319,"340292cf5f79"],"value":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-196，实例 `01a27459-d5c3-7740-8624-20601ec38321`，可见配置 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。"}],"embedded":["OR196",88,319,"480d6a22d0da"],"end":["OR196",319,319,"340292cf5f79"],"original_end_text":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-196，实例 `01a27459-d5c3-7740-8624-20601ec38321`，可见配置 `gpt-6.2-astra / max`，后台认证 `UNATTESTED`。","original_set":["R196-01","R196-02","R196-03"],"first_issue_members":["CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01","CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02","CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03"],"real_tree_addition":true}}
{"OR197":{"period":197,"task":"CORE-KERNEL-ATA-SCT-CAPABILITIES-197","commit":"dcf12cf07ceb","parent":"5b549d906a7a","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md","blob":"7ed0cf7a9c5f","five":[32813,240,0,0,"844a9f031de7"],"initial_metadata":["OR197",1,90,"f63bbd8fac92"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-197","first_review_native_id_candidates":["01a2748b-fad1-7221-8aff-01d774b53b07"],"signed_identity_lines":[{"span":["OR197",97,97,"d3705f892be8"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-197"},{"span":["OR197",193,193,"3acf1ddc57b6"],"value":"本人以 MYOS2-LEAD-002-CODEX-REVIEW-197 接收审阅，实例 01a2748b-fad1-7221-8aff-01d774b53b07，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。作者 EXEC-57 于上海时间 20:33:15 完成本人 G04 并停笔。本人 20:37:13 至 20:37:29 用 GitHub GET 核回四个完整 ref 与提交树、正式 267 同轮三件的固定 Contents。执行六件逐件比对固定 Contents、活动 Contents 和 API Blob。PR16 顶评、评审、行评为 34/1/0，PR17 为 396/30/0，六组分页均至空页。作者正式交付标记命中一次。 [唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698981335) · [实际发表的合同](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L330-L342) · [同轮检查点](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L76-L100)"},{"span":["OR197",240,240,"40ad56cc8ceb"],"value":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-197，实例 01a2748b-fad1-7221-8aff-01d774b53b07，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。"}],"embedded":["OR197",91,240,"f5bc8b5821d8"],"end":["OR197",240,240,"40ad56cc8ceb"],"original_end_text":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-197，实例 01a2748b-fad1-7221-8aff-01d774b53b07，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。","original_set":["R197-01","R197-02","R197-03","R197-04","R197-05"],"first_issue_members":["CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01","CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02","CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03","CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04","CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05"],"real_tree_addition":true}}
{"OR198":{"period":198,"task":"CORE-KERNEL-ATA-STATUS-RETURNS-198","commit":"5777d7682374","parent":"dcf12cf07ceb","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md","blob":"18f5b80a8c95","five":[34505,276,0,0,"699d84687090"],"initial_metadata":["OR198",1,91,"239e53a4ff9a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-198","first_review_native_id_candidates":["01a274c4-dbc2-7223-9015-50c1890aca9d"],"signed_identity_lines":[{"span":["OR198",98,98,"1b0bc2961187"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-198"},{"span":["OR198",276,276,"d9b93e67ea72"],"value":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-198，实例 01a274c4-dbc2-7223-9015-50c1890aca9d，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表归 MYOS2-A-X15。"}],"embedded":["OR198",92,276,"9e7147d8928e"],"end":["OR198",276,276,"d9b93e67ea72"],"original_end_text":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-198，实例 01a274c4-dbc2-7223-9015-50c1890aca9d，客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表归 MYOS2-A-X15。","original_set":["R198-01","R198-02","R198-03","R198-04"],"first_issue_members":["CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01","CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02","CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03","CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04"],"real_tree_addition":true}}
{"OR199":{"period":199,"task":"CORE-KERNEL-ATA-CACHE-SETTINGS-199","commit":"42ee771ca3c9","parent":"5777d7682374","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md","blob":"c3d3ef903e06","five":[36974,261,0,0,"dc14274d3983"],"initial_metadata":["OR199",1,91,"79d8e6e74f81"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-199","first_review_native_id_candidates":["01a27504-9368-78f2-941d-2faac1e90976"],"signed_identity_lines":[{"span":["OR199",98,98,"f5ce80ecf8fb"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-199"},{"span":["OR199",187,187,"f08dedd0eeea"],"value":"MYOS2-LEAD-002-CODEX-REVIEW-199 本人从 lead@5777d7682374 取 269、198 具名裁定及同轮检查点，从 exec@e0e958f2f59d 取 199 六件，从 time@a039d9803ade 取源码。269 的 Git Blob 短 12 为 4b04094514dd。198 独审原件占发表件 L92–276，30,212 字节、185 LF，SHA-256 短 12 为 9e7147d8928e。本人按 28 项规定范围读取项目 16 份规则、MyOS2 已采用的 MA 1.1-r10.359 共用全文与接收配套、Mne 指定局部。本人派单与 199 作者、269 设计者分别绑定。[269 合同 L7–25](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/269-kernel-ata-cache-settings-contract.md#L7-L25) [198 具名裁定 L82–106](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md#L82-L106) [198 检查点 L83–89](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-status-returns198-reviewed-ata-cache-settings199.md#L83-L89) [工作令 L604–607](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L604-L607)"},{"span":["OR199",247,247,"be0f57610416"],"value":"以上四项分别由 MYOS2-LEAD-002-CODEX-REVIEW-199 签闭。逐全 ID 对回延期件 35 项旧文档闭项、5 项 REVIEW-198 具名签闭、4 项在本次独审前开放的 R198、48 项继承技术待证以及新增 MyOS2:199:U199-01。新增待证的两个见证原字、三列和组数已核。重审设备主张须有相应分析权限、同设备同次 IDENTIFY 的原四字及配对装入对象、相关函数的当次消费和返回、同期实际缓存状态记录。[199 延期账 L67–73](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L67-L73) [199 延期账 L109–120](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L109-L120) [199 延期账 L168–170](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L168-L170) [269 合同 L295](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/269-kernel-ata-cache-settings-contract.md#L295)"},{"span":["OR199",261,261,"ebaf6bc75761"],"value":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-199，实例 01a27504-9368-78f2-941d-2faac1e90976。客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表归 MYOS2-A-X15。"}],"embedded":["OR199",92,261,"ca42d132c2fd"],"end":["OR199",261,261,"ebaf6bc75761"],"original_end_text":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-199，实例 01a27504-9368-78f2-941d-2faac1e90976。客户端登记 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表归 MYOS2-A-X15。","original_set":["R199-01","R199-02","R199-03","R199-04","R199-05"],"first_issue_members":["CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01","CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02","CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03","CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04","CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05"],"real_tree_addition":true}}
{"OR200":{"period":200,"task":"CORE-KERNEL-BYTE-CASE-MAPPING-200","commit":"d2e3f4811b40","parent":"42ee771ca3c9","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md","blob":"9371b610718c","five":[30060,241,0,0,"6690f2d0078e"],"initial_metadata":["OR200",1,91,"150d68f6f44c"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-200","first_review_native_id_candidates":["01a2753b-2e7b-7a52-a445-60eeeda75e12"],"signed_identity_lines":[{"span":["OR200",98,98,"f514536f60c9"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-200"},{"span":["OR200",223,223,"7cf59044b081"],"value":"以下由 MYOS2-LEAD-002-CODEX-REVIEW-200 就每个全 ID 分别签闭。199 作者时 40/4/49，经 199 独审为 44/5/49，本批作者冻结为 44/5/50。旧五组 93 个唯一 ID 与四处 R198 原签闭均已核回。[原裁定的签闭和开放项](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md#L239-L259) [本批五组账与状态](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml#L54-L114)"},{"span":["OR200",241,241,"30038388e512"],"value":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-200。实例 01a2753b-2e7b-7a52-a445-60eeeda75e12，客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表责任归 MYOS2-A-X15。"}],"embedded":["OR200",92,241,"44b52e167054"],"end":["OR200",241,241,"30038388e512"],"original_end_text":"独立签署人 MYOS2-LEAD-002-CODEX-REVIEW-200。实例 01a2753b-2e7b-7a52-a445-60eeeda75e12，客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。协调发表责任归 MYOS2-A-X15。","original_set":["R200-01","R200-02","R200-03","R200-04"],"first_issue_members":["CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01","CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02","CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03","CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04"],"real_tree_addition":true}}
{"OR201":{"period":201,"task":"CORE-KERNEL-COUNT-PAGE-ORDERS-201","commit":"17cb6029fc54","parent":"d2e3f4811b40","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md","blob":"6be8f1f700b3","five":[36767,257,0,0,"dfb6d3732ffb"],"initial_metadata":["OR201",1,91,"f24e83432659"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-201","first_review_native_id_candidates":["01a277ce-2241-7f71-bf0a-d403b175abce"],"signed_identity_lines":[{"span":["OR201",98,98,"65cdb06b9173"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-201"},{"span":["OR201",257,257,"cfc2c26da74e"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-201，实例 01a277ce-2241-7f71-bf0a-d403b175abce，客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。协调、采纳与发表　MYOS2-A-X16。"}],"embedded":["OR201",92,257,"a57734828cdd"],"end":["OR201",257,257,"cfc2c26da74e"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-201，实例 01a277ce-2241-7f71-bf0a-d403b175abce，客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。协调、采纳与发表　MYOS2-A-X16。","original_set":["R201-01","R201-02","R201-03","R201-04","R201-05"],"first_issue_members":["CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01","CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02","CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03","CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04","CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05"],"real_tree_addition":true}}
{"OR202":{"period":202,"task":"CORE-KERNEL-CPU-IDENTITY-FIELDS-202","commit":"76ec37945991","parent":"17cb6029fc54","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md","blob":"ef0476943f59","five":[41035,285,0,0,"e629b6ee3c5d"],"initial_metadata":["OR202",1,90,"73142f49f12a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-202","first_review_native_id_candidates":["01a2780d-73f5-7270-b39c-360f2ad25f71","01a277f5-aa41-7012-ab6e-276e0d768b68","01a2774a-a608-7312-9911-47c115a34886"],"signed_identity_lines":[{"span":["OR202",97,97,"740dc77e6c6b"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-202"},{"span":["OR202",285,285,"8acf2a6372a0"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-202，实例 `01a2780d-73f5-7270-b39c-360f2ad25f71`，客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。执行作者 MYOS2-LEAD-002-CODEX-EXEC-62，实例 `01a277f5-aa41-7012-ab6e-276e0d768b68`。协调、采纳与发表由 MYOS2-A-X16，实例 `01a2774a-a608-7312-9911-47c115a34886`，依其本人回读办理。"}],"embedded":["OR202",91,285,"901fc5f289b5"],"end":["OR202",285,285,"8acf2a6372a0"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-202，实例 `01a2780d-73f5-7270-b39c-360f2ad25f71`，客户端 gpt-6.2-astra / max，后台认证 UNATTESTED。执行作者 MYOS2-LEAD-002-CODEX-EXEC-62，实例 `01a277f5-aa41-7012-ab6e-276e0d768b68`。协调、采纳与发表由 MYOS2-A-X16，实例 `01a2774a-a608-7312-9911-47c115a34886`，依其本人回读办理。","original_set":["R202-01","R202-02","R202-03"],"first_issue_members":["CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01","CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02","CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03"],"real_tree_addition":true}}
{"OR203":{"period":203,"task":"CORE-KERNEL-CPU-CACHE-GEOMETRY-203","commit":"966254729c45","parent":"76ec37945991","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md","blob":"011774eefa07","five":[45260,273,0,0,"3f312ed175c3"],"initial_metadata":["OR203",1,94,"5028cf4909c1"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-203","first_review_native_id_candidates":["01a27848-459e-7531-8729-f056a4824803"],"signed_identity_lines":[{"span":["OR203",101,101,"e5de12bd7b67"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-203"},{"span":["OR203",273,273,"a1b9cfeac7a4"],"value":"由 MYOS2-LEAD-002-CODEX-REVIEW-203 签署，原生实例 01a27848-459e-7531-8729-f056a4824803，gpt-6.2-astra / max，后台认证 UNATTESTED。主线采纳与发表责任人 MYOS2-A-X16。"}],"embedded":["OR203",95,273,"faa0515f82b9"],"end":["OR203",273,273,"a1b9cfeac7a4"],"original_end_text":"由 MYOS2-LEAD-002-CODEX-REVIEW-203 签署，原生实例 01a27848-459e-7531-8729-f056a4824803，gpt-6.2-astra / max，后台认证 UNATTESTED。主线采纳与发表责任人 MYOS2-A-X16。","original_set":["R203-01","R203-02","R203-03","R203-04","R203-05"],"first_issue_members":["CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01","CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02","CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03","CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04","CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05"],"real_tree_addition":true}}
{"OR204":{"period":204,"task":"CORE-KERNEL-CPU-CAPABILITY-WORDS-204","commit":"53e9f690119e","parent":"966254729c45","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md","blob":"c3b0f8cdbf09","five":[44838,395,0,0,"e4804767d7a2"],"initial_metadata":["OR204",1,88,"fcf54a90be74"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-204","first_review_native_id_candidates":["01a2788d-d435-7351-be26-848a5491338e"],"signed_identity_lines":[{"span":["OR204",96,96,"e1a553246056"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-204"},{"span":["OR204",207,207,"c90f6cc0bd63"],"value":"**CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01　OPEN，签署人 MYOS2-LEAD-002-CODEX-REVIEW-204。** 证据件 L34 的 /frozen_graph_versions/B/reading_zones 有两个首末原格定位，L197–241 的 45 个 B 样本各有一个 origin.pointer。47 笔均写 /graph_edges/<边号>/coordinates/<案>。冻结 B 头部有 cases，无 graph_edges；每条边的 record 解码后直接有 edge、source_node、target_node、condition、contract、coordinates。全文无该逻辑根的声明或边 ID 到该根的映射。从这两个实存根逐笔解析，47 笔均失败。依 id 选实际边记录并从 /coordinates/<案> 取值，47 笔均成功。A 的对应 47 笔从实际事实件根均能直接解析。B 的 /cases 操作数指针、物理行及字节摘要均能复算。 [首末定位](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L34) [45 个 B 原指针](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L197-L241) [B 原边](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot#L1237-L1251)"},{"span":["OR204",223,223,"e249c27e4fe6"],"value":"以下各项均由 MYOS2-LEAD-002-CODEX-REVIEW-204 独立签闭。每个结论保留 203 作者冻结时的状态、原具名独审以及现行重开条件。若出现与原件、证据内容、作用时点或所据范围冲突的新证据，按相应 ID 重开。 [203 独审原签](https://github.com/08822407d/MyOS2/blob/966254729c45/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md#L265-L271) [204 作者待判五行](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L98-L102)"},{"span":["OR204",395,395,"1e00c1cbc889"],"value":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-204，原生实例 01a2788d-d435-7351-be26-848a5491338e，gpt-6.2-astra / max。独审具名原件交 MYOS2-A-X16 核验、采纳及发表。"}],"embedded":["OR204",89,395,"f998758c71dc"],"end":["OR204",395,395,"1e00c1cbc889"],"original_end_text":"签署人 MYOS2-LEAD-002-CODEX-REVIEW-204，原生实例 01a2788d-d435-7351-be26-848a5491338e，gpt-6.2-astra / max。独审具名原件交 MYOS2-A-X16 核验、采纳及发表。","original_set":["R204-01"],"first_issue_members":["CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01"],"real_tree_addition":true}}
{"OR205":{"period":205,"task":"CORE-KERNEL-DENTRY-TYPE-STATE-205","commit":"ab7c231e3cc5","parent":"53e9f690119e","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md","blob":"3c65bd5eecca","five":[49339,494,0,0,"8a90d44d82a4"],"initial_metadata":["OR205",1,86,"7141e03ccdf6"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-205","first_review_native_id_candidates":["01a278cd-8f9a-7543-be37-4a50658e4211","01a278a5-8c04-7480-974d-95d277d88bc5","01a278b6-dda2-71e3-8d50-73e80e06f6b5","01a2774a-a608-7312-9911-47c115a34886"],"signed_identity_lines":[{"span":["OR205",94,94,"e23427560464"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-205"},{"span":["OR205",174,174,"129f1414d6d6"],"value":"本人 MYOS2-LEAD-002-CODEX-REVIEW-205（01a278cd-8f9a-7543-be37-4a50658e4211），可见客户端 gpt-6.2-astra / max。275 合同原署 MYOS2-LEAD-002-CODEX-DESIGN-205（01a278a5-8c04-7480-974d-95d277d88bc5），客户端 gpt-6.2-astra / max。执行六件原署 MYOS2-LEAD-002-CODEX-EXEC-65（01a278b6-dda2-71e3-8d50-73e80e06f6b5），客户端 gpt-6.2-sol / max。三席后台认证均为 UNATTESTED。MyOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886）负责核同、采纳与发表，可见客户端 gpt-6.3-astra / ultra。"},{"span":["OR205",494,494,"8d666c000e53"],"value":"具名签署　MYOS2-LEAD-002-CODEX-REVIEW-205 · 01a278cd-8f9a-7543-be37-4a50658e4211 · gpt-6.2-astra / max · UNATTESTED · 2026-12-15T16:44:53+08:00。"}],"embedded":["OR205",87,494,"3536dbbc42e1"],"end":["OR205",494,494,"8d666c000e53"],"original_end_text":"具名签署　MYOS2-LEAD-002-CODEX-REVIEW-205 · 01a278cd-8f9a-7543-be37-4a50658e4211 · gpt-6.2-astra / max · UNATTESTED · 2026-12-15T16:44:53+08:00。","original_set":["R205-01","R205-02"],"first_issue_members":["CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02"],"real_tree_addition":true}}
{"OR207":{"period":207,"task":"CORE-KERNEL-SUPERBLOCK-STATFS-207","commit":"f29e226b2445","parent":"70b7e93051d2","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md","blob":"3056d3feb7d0","five":[38266,408,0,0,"cee02cbdfbc7"],"initial_metadata":["OR207",1,86,"74b6666265d9"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-207","first_review_native_id_candidates":["01a28cd1-dd99-7df1-92c3-947883907685"],"signed_identity_lines":[{"span":["OR207",95,95,"3ee30a3d255a"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-207"},{"span":["OR207",408,408,"97e998753a23"],"value":"MYOS2-LEAD-002-CODEX-REVIEW-207 · 01a28cd1-dd99-7df1-92c3-947883907685 · gpt-6.2-astra / max · UNATTESTED · 2026-12-19T13:56:56+08:00"}],"embedded":["OR207",87,408,"643094b06afe"],"end":["OR207",408,408,"97e998753a23"],"original_end_text":"MYOS2-LEAD-002-CODEX-REVIEW-207 · 01a28cd1-dd99-7df1-92c3-947883907685 · gpt-6.2-astra / max · UNATTESTED · 2026-12-19T13:56:56+08:00","original_set":["R207-01","R207-02","R207-03"],"first_issue_members":["CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01","CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02","CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03"],"real_tree_addition":true}}
{"OR208":{"period":208,"task":"CORE-KERNEL-TMPFS-INODE-CREATION-208","commit":"e3dbed8061ab","parent":"f29e226b2445","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md","blob":"dea239f9cca0","five":[54606,484,0,0,"a23cde6b624c"],"initial_metadata":["OR208",1,89,"39b9a0e1edf6"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-208","first_review_native_id_candidates":["01a28d11-c3a2-72a3-8ba8-3ef88130a94c"],"signed_identity_lines":[{"span":["OR208",98,98,"8a823dc01e83"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-208"},{"span":["OR208",484,484,"a3b63fcfcef3"],"value":"MYOS2-LEAD-002-CODEX-REVIEW-208 · 01a28d11-c3a2-72a3-8ba8-3ef88130a94c · gpt-6.2-astra / max · UNATTESTED · 2026-12-19T15:12:23+08:00"}],"embedded":["OR208",90,484,"25fe0e8a833b"],"end":["OR208",484,484,"a3b63fcfcef3"],"original_end_text":"MYOS2-LEAD-002-CODEX-REVIEW-208 · 01a28d11-c3a2-72a3-8ba8-3ef88130a94c · gpt-6.2-astra / max · UNATTESTED · 2026-12-19T15:12:23+08:00","original_set":["R208-01","R208-02","R208-03"],"first_issue_members":["CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01","CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02","CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03"],"real_tree_addition":true}}
{"OR209":{"period":209,"task":"CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209","commit":"c851c1021562","parent":"e3dbed8061ab","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md","blob":"79ffcaaee10b","five":[50092,498,0,0,"2110fc9c618d"],"initial_metadata":["OR209",1,88,"9d92a1d06353"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-209","first_review_native_id_candidates":["01a28d53-1a81-7ec0-bedc-baffdc73a40f"],"signed_identity_lines":[{"span":["OR209",97,97,"631b304febdf"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-209"},{"span":["OR209",498,498,"f607d20d32a5"],"value":"独立签署　MYOS2-LEAD-002-CODEX-REVIEW-209　01a28d53-1a81-7ec0-bedc-baffdc73a40f　gpt-6.2-astra / max　UNATTESTED　2026-12-19T16:23:01+08:00"}],"embedded":["OR209",89,498,"1821dd9c383f"],"end":["OR209",498,498,"f607d20d32a5"],"original_end_text":"独立签署　MYOS2-LEAD-002-CODEX-REVIEW-209　01a28d53-1a81-7ec0-bedc-baffdc73a40f　gpt-6.2-astra / max　UNATTESTED　2026-12-19T16:23:01+08:00","original_set":["R209-01","R209-02"],"first_issue_members":["CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01","CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02"],"real_tree_addition":true}}
{"OR210":{"period":210,"task":"CORE-KERNEL-MOUNT-TREE-PATHWALK-210","commit":"5e5f8bf45a27","parent":"c851c1021562","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md","blob":"ebb1b27b39db","five":[58267,498,0,0,"cc288591642e"],"initial_metadata":["OR210",1,89,"e76df4daa103"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-210","first_review_native_id_candidates":["01a28d98-b018-7c02-ab4e-7d11f628096f"],"signed_identity_lines":[{"span":["OR210",98,98,"6880f8ee14ea"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-210"},{"span":["OR210",498,498,"867296ee2a8b"],"value":"签署 MYOS2-LEAD-002-CODEX-REVIEW-210，原生任务 01a28d98-b018-7c02-ab4e-7d11f628096f，gpt-6.2-astra / max，后台认证 UNATTESTED。上海时间 2026-12-19T17:37:23+08:00。"}],"embedded":["OR210",90,498,"9e7c827d35ab"],"end":["OR210",498,498,"867296ee2a8b"],"original_end_text":"签署 MYOS2-LEAD-002-CODEX-REVIEW-210，原生任务 01a28d98-b018-7c02-ab4e-7d11f628096f，gpt-6.2-astra / max，后台认证 UNATTESTED。上海时间 2026-12-19T17:37:23+08:00。","original_set":["R210-01","R210-02","R210-03"],"first_issue_members":["CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01","CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02","CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03"],"real_tree_addition":true}}
{"OR211":{"period":211,"task":"CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211","commit":"435d601a7cec","parent":"5e5f8bf45a27","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","blob":"e4ba0b1ba871","five":[62364,447,0,0,"830506b93c13"],"initial_metadata":["OR211",1,91,"e0977ccac800"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-211","first_review_native_id_candidates":["01a28dcf-94d1-7d00-987b-78285a7fb6d7","01a28dbd-86f2-7950-9888-5d223099585b","01a2774a-a608-7312-9911-47c115a34886","01a28d98-b018-7c02-ab4e-7d11f628096f","01a28c94-b819-7bc0-8a53-d0896face415"],"signed_identity_lines":[{"span":["OR211",100,100,"58327b2750b3"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-211"},{"span":["OR211",167,167,"001730035964"],"value":"独审由 MYOS2-LEAD-002-CODEX-REVIEW-211（01a28dcf-94d1-7d00-987b-78285a7fb6d7，gpt-6.2-astra / max，后台认证 UNATTESTED）签署。作者为 MYOS2-LEAD-002-CODEX-EXEC-71（01a28dbd-86f2-7950-9888-5d223099585b，gpt-6.2-sol / max）。主线由 MYOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）协调、采纳和发表。281 合同的设计者为 MYOS2-LEAD-002-CODEX-DESIGN-211。规范、配套及本人角色读账为 28 项、13 段，末项读至第 572 行。原令和同轮发表的 210 裁定、检查点、281 合同构成本次依据。"},{"span":["OR211",169,169,"86d6fad42ff2"],"value":"合同、210 裁定、检查点同在 5e5f8bf45a27，SHA-256 短 12 依次为 dc5544fabf08、cc288591642e、2e4a0b359df8。210 独审原稿 9e7c827d35ab 在外层裁定仅出现一次，原稿第 1 行对应外层第 90 行。其签署人是 MYOS2-LEAD-002-CODEX-REVIEW-210（01a28d98-b018-7c02-ab4e-7d11f628096f）。210 的实际已采纳状态为有界技术通过、文档退回、77/3/60。[C281 L895-909](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L895-L909) [AD210 L80-98](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md#L80-L98) [K210 L58-83](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-mount-tree-pathwalk210-reviewed-devtmpfs-mount-context211.md#L58-L83)"},{"span":["OR211",266,266,"e889ad3f8d62"],"value":"**R211-03　R205 两笔历史裁定的结论字面。** D211 L193、194 的 decision 都写“本席签闭”，两行短摘要 fc1013f7ed12、c2cff3ad8f51。I206 L318、319 的结论列原字都是“本次签闭”，各 86 字节/1 LF，短摘要依次 8aa5b77c299b、5e783c903696。AD206 L403、404 与对应 I206 原行逐字节相等。D206 L624、625 为作者冻结时待审格，I206 是 MYOS2-LEAD-002-CODEX-REVIEW-206（01a28c94-b819-7bc0-8a53-d0896face415）的后判，外层由 X16 发表。D211 正确保留了结论方向、原行指纹和各自时点，但展示的决定词发生替换。**判闭门**为两项分别按来源保留 decision 的原字段和值、待审冻结格、I206 原签署和 AD206 发表处。包括 D210 L184 的中间转述须按其自身实有键值对照。复查其他历史决定的字面及签名归属，本席已核的 I210 140 行原结论不得混入新时点。[C281 L988-990](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L988-L990) [D206 L624-625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) [AD206 L403-404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [AD206 L468](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L468) [D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) [D211 L193-194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194)"},{"span":["OR211",447,447,"60e6073c842a"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-211　01a28dcf-94d1-7d00-987b-78285a7fb6d7　gpt-6.2-astra / max　UNATTESTED　2026-12-19T18:32:03+08:00"}],"embedded":["OR211",92,447,"71fd23fdcca5"],"end":["OR211",447,447,"60e6073c842a"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-211　01a28dcf-94d1-7d00-987b-78285a7fb6d7　gpt-6.2-astra / max　UNATTESTED　2026-12-19T18:32:03+08:00","original_set":["R210-03","R211-01","R211-02","R211-03"],"first_issue_members":["CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01","CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02","CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03"],"real_tree_addition":true}}
{"OR212":{"period":212,"task":"CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212","commit":"c65c97b5e1a8","parent":"435d601a7cec","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","blob":"4a910f0ea337","five":[69325,479,0,0,"39e48f098e2b"],"initial_metadata":["OR212",1,93,"80710342c4d5"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-212","first_review_native_id_candidates":["01a28e01-7fa4-7250-822c-ebcd50017cb9"],"signed_identity_lines":[{"span":["OR212",102,102,"eff19b767fa0"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-212"},{"span":["OR212",171,171,"02e2943c1ee6"],"value":"MYOS2-LEAD-002-CODEX-REVIEW-212（01a28e01-7fa4-7250-822c-ebcd50017cb9）依第 31 条独立签署。派单登记 gpt-6.2-astra / max，后台认证 UNATTESTED。只用现有订阅。当前业务指令是本窗 Owner 直接决定和现行工作令，212 主题取自已发表的 C282。本窗截至本次独审的正式进度为 1/5，X16 累计 11，换代 11/20。下一格以本轮裁定、检查点和 213 合同真正发表回读为条件。 [C282 L376–387](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L376-L387)"},{"span":["OR212",479,479,"f88535bcf92d"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-212　01a28e01-7fa4-7250-822c-ebcd50017cb9　gpt-6.2-astra / max　UNATTESTED　2026-12-19T19:26:51+08:00"}],"embedded":["OR212",94,479,"9d4655d36cee"],"end":["OR212",479,479,"f88535bcf92d"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-212　01a28e01-7fa4-7250-822c-ebcd50017cb9　gpt-6.2-astra / max　UNATTESTED　2026-12-19T19:26:51+08:00","original_set":["R211-02","R211-03","R212-01","R212-02","R212-03"],"first_issue_members":["CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01","CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02","CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03"],"real_tree_addition":true}}
{"OR213":{"period":213,"task":"CORE-KERNEL-CDEV-RANGE-MAP-213","commit":"00e629e46a3a","parent":"c65c97b5e1a8","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","blob":"e1447e2002b2","five":[52911,433,0,0,"8527c1edda2a"],"initial_metadata":["OR213",1,94,"225ccd288cff"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-213","first_review_native_id_candidates":["01a28dbb-f36d-7af1-837b-1b74b87df415","01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f","01a28e1c-d423-7c00-af14-65f2901bced6"],"signed_identity_lines":[{"span":["OR213",103,103,"8e1a2d789bb8"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-213"},{"span":["OR213",174,174,"3cfcd362acd7"],"value":"Owner 在 X16 原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 授权本窗。本人为独审 MYOS2-LEAD-002-CODEX-REVIEW-213，原生任务 01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f，客户端登记 gpt-6.2-astra / max，后台 UNATTESTED，仅现有订阅。执行作者为 MYOS2-LEAD-002-CODEX-EXEC-73，原生任务 01a28e1c-d423-7c00-af14-65f2901bced6，gpt-6.2-sol / max。MYOS2-A-X16 独占协调与发表。原件依据为工作令、Owner 现决定、283 正式合同、同提交的 212 裁定和检查点。[WO L598–610](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L598-L610) [C283 L469–477](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L469-L477) [AD212 L77–90](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md#L77-L90) [CP212 L76–82](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md#L76-L82)"},{"span":["OR213",433,433,"0b053e48baae"],"value":"独审署名　MYOS2-LEAD-002-CODEX-REVIEW-213　01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f　gpt-6.2-astra / max　UNATTESTED　2026-12-19T20:23:32+08:00"}],"embedded":["OR213",95,433,"ca7d5728b991"],"end":["OR213",433,433,"0b053e48baae"],"original_end_text":"独审署名　MYOS2-LEAD-002-CODEX-REVIEW-213　01a28e2e-69cc-7c33-9e6c-43c3a0a7f83f　gpt-6.2-astra / max　UNATTESTED　2026-12-19T20:23:32+08:00","original_set":["R211-02","R211-03","R213-01","R213-02","R213-03"],"first_issue_members":["CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01","CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02","CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03"],"real_tree_addition":true}}
{"OR214":{"period":214,"task":"CORE-KERNEL-HLIST-MEMBERSHIP-214","commit":"37b5348b63c1","parent":"00e629e46a3a","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md","blob":"31535ef4d036","five":[50279,430,0,0,"1048e946d243"],"initial_metadata":["OR214",1,91,"c4b6cecd76c7"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-214","first_review_native_id_candidates":["01a28dbb-f36d-7af1-837b-1b74b87df415","01a28e76-6090-7291-be9b-20c05c4c1000","01a28e56-26c6-7781-b55a-d5eaf5d757d1","01a28e42-e5e9-79f2-b699-4da7d97afbea","01a2774a-a608-7312-9911-47c115a34886"],"signed_identity_lines":[{"span":["OR214",100,100,"d3e088617376"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-214"},{"span":["OR214",173,173,"f073d3bca978"],"value":"Owner 在 X16 的原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 授权 211–215。执行源为现行工作令、Owner 本窗决定及正式 284。本人 MYOS2-LEAD-002-CODEX-REVIEW-214，原生任务 01a28e76-6090-7291-be9b-20c05c4c1000，可见 gpt-6.2-astra / max。作者 MYOS2-LEAD-002-CODEX-EXEC-74，原生任务 01a28e56-26c6-7781-b55a-d5eaf5d757d1，gpt-6.2-sol / max。设计席 DESIGN-214 另有原生任务 01a28e42-e5e9-79f2-b699-4da7d97afbea。三席分开。X16 原生任务 01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra，独占发表。本人使用既有订阅，后台 UNATTESTED。28 项分 13 段亲读，并独立确认末段至末件 L572。[WO L598–610](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L598-L610) [C284 L1188–1198](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1188-L1198) [CP213 L86–109](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md#L86-L109)"},{"span":["OR214",430,430,"831b27e90909"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-214　01a28e76-6090-7291-be9b-20c05c4c1000　gpt-6.2-astra / max　UNATTESTED　2026-12-19T21:41:16+08:00。"}],"embedded":["OR214",92,430,"d3e6b8bd40ba"],"end":["OR214",430,430,"831b27e90909"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-214　01a28e76-6090-7291-be9b-20c05c4c1000　gpt-6.2-astra / max　UNATTESTED　2026-12-19T21:41:16+08:00。","original_set":["R211-02","R214-01","R214-02"],"first_issue_members":["CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01","CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02"],"real_tree_addition":true}}
{"OR215":{"period":215,"task":"CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215","commit":"10d0cab62e60","parent":"37b5348b63c1","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","blob":"270de851754f","five":[53787,493,0,0,"6157cb915525"],"initial_metadata":["OR215",1,94,"673f7adf3bc3"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-215","first_review_native_id_candidates":["01a28dbb-f36d-7af1-837b-1b74b87df415","01a28eb9-aac8-7c22-9a5c-09bd0269b5f1","01a28e9e-51c4-7ad3-951b-80f1fa028263"],"signed_identity_lines":[{"span":["OR215",103,103,"57a49a018288"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-215"},{"span":["OR215",170,170,"e1cb3e1afd2c"],"value":"Owner 在 X16 的原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415 恢复本窗口。本人按工作令第 31 条接受第 215 批独审，实际派单绑定 MYOS2-LEAD-002-CODEX-REVIEW-215，原生任务 01a28eb9-aac8-7c22-9a5c-09bd0269b5f1，可见 gpt-6.2-astra / max，后端 UNATTESTED。作者 MYOS2-LEAD-002-CODEX-EXEC-75 的独立原生任务为 01a28e9e-51c4-7ad3-951b-80f1fa028263，可见 gpt-6.2-sol / max。主线 X16 负责采纳和远端发表。本审亲读 28 项规约、13 段，逐段确认至末段。本人只在独审私有区留下签署与复核凭据。"},{"span":["OR215",493,493,"f5d13492ba92"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-215　01a28eb9-aac8-7c22-9a5c-09bd0269b5f1　gpt-6.2-astra / max　UNATTESTED　2026-12-19T22:58:44+08:00。"}],"embedded":["OR215",95,493,"f32bd6017059"],"end":["OR215",493,493,"f5d13492ba92"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-215　01a28eb9-aac8-7c22-9a5c-09bd0269b5f1　gpt-6.2-astra / max　UNATTESTED　2026-12-19T22:58:44+08:00。","original_set":["R214-01","R214-02","R215-01","R215-02","R215-03","R215-04"],"first_issue_members":["CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01","CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02","CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03","CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04"],"real_tree_addition":true}}
{"OR216":{"period":216,"task":"CORE-KERNEL-LIST-RANGE-DEQUEUE-216","commit":"fb4ade2a42e6","parent":"10d0cab62e60","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md","blob":"5d0b2f18055f","five":[42797,477,0,0,"4a9b0044ed38"],"initial_metadata":["OR216",1,92,"c2450b47581a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-216","first_review_native_id_candidates":["01a28fad-39db-7711-809f-7c671135caf1"],"signed_identity_lines":[{"span":["OR216",101,101,"8cd4fdbd0201"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-216"},{"span":["OR216",477,477,"8ba3fb029ff1"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-216　01a28fad-39db-7711-809f-7c671135caf1　gpt-6.2-astra / max　UNATTESTED　2026-12-20T03:20:23+08:00。"}],"embedded":["OR216",93,477,"3a80aea1dbf5"],"end":["OR216",477,477,"8ba3fb029ff1"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-216　01a28fad-39db-7711-809f-7c671135caf1　gpt-6.2-astra / max　UNATTESTED　2026-12-20T03:20:23+08:00。","original_set":["R215-04","R216-01","R216-02"],"first_issue_members":["CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01","CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02"],"real_tree_addition":true}}
{"OR217":{"period":217,"task":"CORE-KERNEL-PCI-HEADER-FIELDS-217","commit":"9f65da6ac127","parent":"fb4ade2a42e6","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md","blob":"9121304edeb8","five":[45670,470,0,0,"da68b0cb4214"],"initial_metadata":["OR217",1,91,"f39a61be9140"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-217","first_review_native_id_candidates":["01a28f8f-9d6b-75d3-944c-69430bd76e48","01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf","01a28fc0-f28c-7801-91ec-1c60e0709296","01a28fe9-4cf1-7fc2-8541-2a74bdca7854"],"signed_identity_lines":[{"span":["OR217",100,100,"7e016b4c3002"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-217"},{"span":["OR217",185,185,"8d5890c7c544"],"value":"Owner 于 X16 原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48 恢复 216–220。工作令第 30、31 条和 Owner 现行决定为执行源，项目采用 MA 1.1-r10.359。MYOS2-A-X16 为唯一协调及发表人，客户端 gpt-6.3-astra / ultra。作者 MYOS2-LEAD-002-CODEX-EXEC-77，实例 01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf，客户端 gpt-6.2-sol / max。287 设计实例 01a28fc0-f28c-7801-91ec-1c60e0709296。本席 MYOS2-LEAD-002-CODEX-REVIEW-217，实例 01a28fe9-4cf1-7fc2-8541-2a74bdca7854，客户端 gpt-6.2-astra / max。各席实际后台认证均为 UNATTESTED。本人 28 项实读的 13 次完整原生返回与本人派单一致，末次原生序号 102，读至第 28 项 L572。订阅额度中断后，沿用此原笔与实读，仅续做尚缺工作。"},{"span":["OR217",470,470,"a30828a307cc"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-217　01a28fe9-4cf1-7fc2-8541-2a74bdca7854　gpt-6.2-astra / max　UNATTESTED　2026-12-20T09:40:06+08:00。"}],"embedded":["OR217",92,470,"e323736c187a"],"end":["OR217",470,470,"a30828a307cc"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-217　01a28fe9-4cf1-7fc2-8541-2a74bdca7854　gpt-6.2-astra / max　UNATTESTED　2026-12-20T09:40:06+08:00。","original_set":["R217-01","R217-02","R217-03"],"first_issue_members":["CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01","CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02","CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03"],"real_tree_addition":true}}
{"OR218":{"period":218,"task":"CORE-KERNEL-FAT-MODE-ATTRS-218","commit":"4efb1ded810c","parent":"9f65da6ac127","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md","blob":"436d056b89aa","five":[46482,496,0,0,"b7edced5fecf"],"initial_metadata":["OR218",1,90,"0a9b3dccace1"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-218","first_review_native_id_candidates":["01a29147-c70d-79c1-b131-26758a83ae33"],"signed_identity_lines":[{"span":["OR218",99,99,"11d5fbd03ad3"],"value":"authored_by: MYOS2-LEAD-002-CODEX-REVIEW-218"},{"span":["OR218",496,496,"eb031003a0d9"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-218　01a29147-c70d-79c1-b131-26758a83ae33　gpt-6.2-astra / max　UNATTESTED　2026-12-20T10:48:08+08:00。"}],"embedded":["OR218",91,496,"f5b4c63283e7"],"end":["OR218",496,496,"eb031003a0d9"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-218　01a29147-c70d-79c1-b131-26758a83ae33　gpt-6.2-astra / max　UNATTESTED　2026-12-20T10:48:08+08:00。","original_set":["R218-01","R218-02","R218-03"],"first_issue_members":["CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01","CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02","CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03"],"real_tree_addition":true}}
{"OR219":{"period":219,"task":"CORE-KERNEL-UID-GID-PROJECTIONS-219","commit":"4b8a76aaa23b","parent":"4efb1ded810c","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md","blob":"f2c41e3637b9","five":[51617,432,0,0,"a7a79ac7fb59"],"initial_metadata":["OR219",1,90,"bf84ec855e8d"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-219","first_review_native_id_candidates":["01a28f8f-9d6b-75d3-944c-69430bd76e48","01a2910c-366d-7f42-937a-4dc6a165447b","01a2774a-a608-7312-9911-47c115a34886","01a2915a-81aa-7c10-a5fc-e24cb7d30762","01a2916a-8273-7bd1-96cc-515c57a033bf","01a29183-134b-7ea0-a363-0e6c762cbf00"],"signed_identity_lines":[{"span":["OR219",98,98,"01b53831d873"],"value":"produced_by: MYOS2-LEAD-002-CODEX-REVIEW-219"},{"span":["OR219",99,99,"25396b5a9800"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-219"},{"span":["OR219",161,161,"b9f18ce24761"],"value":"工作令第 30、31 条及 Owner 在 X16 原处的决定给出本轮执行范围。恢复 216–220 的原生轮为 01a28f8f-9d6b-75d3-944c-69430bd76e48，01a2910c-366d-7f42-937a-4dc6a165447b 接续 217 原独审。遵循项目现行 MA 1.1-r10.359。X16 为唯一协调、发表人。其身份为 MYOS2-A-X16，01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra。C289 设计席 MYOS2-LEAD-002-CODEX-DESIGN-219，01a2915a-81aa-7c10-a5fc-e24cb7d30762，gpt-6.2-astra / max。执行席 MYOS2-LEAD-002-CODEX-EXEC-79，01a2916a-8273-7bd1-96cc-515c57a033bf，gpt-6.2-sol / max。本席 MYOS2-LEAD-002-CODEX-REVIEW-219　01a29183-134b-7ea0-a363-0e6c762cbf00　gpt-6.2-astra / max　UNATTESTED。各席使用现有订阅，可见型号来自派单绑定。后台认证 UNATTESTED。[C289 L259](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L259)"},{"span":["OR219",432,432,"5b574924bdc6"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-219　01a29183-134b-7ea0-a363-0e6c762cbf00　gpt-6.2-astra / max　UNATTESTED　2026-12-20T11:50:30+08:00。"}],"embedded":["OR219",91,432,"656f7706c54e"],"end":["OR219",432,432,"5b574924bdc6"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-219　01a29183-134b-7ea0-a363-0e6c762cbf00　gpt-6.2-astra / max　UNATTESTED　2026-12-20T11:50:30+08:00。","original_set":["R219-01","R219-02","R219-03"],"first_issue_members":["CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01","CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02","CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03"],"real_tree_addition":true}}
{"OR220":{"period":220,"task":"CORE-KERNEL-NICE-PRIORITY-SCALES-220","commit":"0de5284423b3","parent":"4b8a76aaa23b","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md","blob":"64be0b268f72","five":[60123,557,0,0,"8367dae23244"],"initial_metadata":["OR220",1,90,"e5cf392d7126"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-220","first_review_native_id_candidates":["01a28f8f-9d6b-75d3-944c-69430bd76e48","01a291be-2b85-7f01-a924-69858d19dd32","01a29193-6e73-7063-ae2a-759f998c83e1","01a291a4-5121-7301-941f-41590d706d24"],"signed_identity_lines":[{"span":["OR220",98,98,"5b529eed450c"],"value":"produced_by: MYOS2-LEAD-002-CODEX-REVIEW-220"},{"span":["OR220",99,99,"0fa0284ffde7"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-220"},{"span":["OR220",256,256,"e044ee5b6bb2"],"value":"执行依据为 MyOS2 工作令第 30、31 条和 MYOS2-A-X16 原处 Owner 恢复 216–220 的决定，原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48。217 的续令及自 218 生效的先读后取首门规则沿用。本人 MYOS2-LEAD-002-CODEX-REVIEW-220，实例 01a291be-2b85-7f01-a924-69858d19dd32，按派单 gpt-6.2-astra / max，在既有订阅上独审，后台型号认证 UNATTESTED。X16 协调并发表。C290 设计由 DESIGN-220（01a29193-6e73-7063-ae2a-759f998c83e1）完成，六件作者为 EXEC-80（01a291a4-5121-7301-941f-41590d706d24）。"},{"span":["OR220",557,557,"b16489ed874c"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-220　01a291be-2b85-7f01-a924-69858d19dd32　gpt-6.2-astra / max　UNATTESTED　2026-12-20T12:56:28+08:00。"}],"embedded":["OR220",91,557,"04db3f37d1dc"],"end":["OR220",557,557,"b16489ed874c"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-220　01a291be-2b85-7f01-a924-69858d19dd32　gpt-6.2-astra / max　UNATTESTED　2026-12-20T12:56:28+08:00。","original_set":["R220-01","R220-02","R220-03"],"first_issue_members":["CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01","CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02","CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03"],"real_tree_addition":true}}
{"OR221":{"period":221,"task":"CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221","commit":"2fd93f4a9be7","parent":"0de5284423b3","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md","blob":"263cbabaad1c","five":[80930,562,0,0,"e645cd2bb246"],"initial_metadata":["OR221",1,90,"bfee3e5fb6a6"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-221","first_review_native_id_candidates":["01a29326-03e4-7ec2-8229-83337870442e","01a29312-a14a-72e3-9ca0-8627791b6056","01a291cf-dfaf-78e0-9222-d140969b6d69","01a291e4-a608-7b33-b178-45ff34624829"],"signed_identity_lines":[{"span":["OR221",98,98,"9223a6e949ca"],"value":"produced_by: MYOS2-LEAD-002-CODEX-REVIEW-221"},{"span":["OR221",99,99,"89772de74f31"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-221"},{"span":["OR221",239,239,"e6ac3e492435"],"value":"本人 MYOS2-LEAD-002-CODEX-REVIEW-221，原生实例 01a29326-03e4-7ec2-8229-83337870442e，客户端 gpt-6.2-astra / max，后台 UNATTESTED。作者 MYOS2-LEAD-002-CODEX-EXEC-81，原生实例 01a29312-a14a-72e3-9ca0-8627791b6056，gpt-6.2-sol / max。291 号合同由 MYOS2-LEAD-002-CODEX-DESIGN-221（01a291cf-dfaf-78e0-9222-d140969b6d69）设计。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调和发表。本人绑定派单与状态同一实例，作者停笔后进入独审。采用现有订阅。"},{"span":["OR221",562,562,"47544d5e6d73"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-221　01a29326-03e4-7ec2-8229-83337870442e　gpt-6.2-astra / max　UNATTESTED　2026-12-20T19:23:54.406+08:00（上海）。"}],"embedded":["OR221",91,562,"6f5976eb51bf"],"end":["OR221",562,562,"47544d5e6d73"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-221　01a29326-03e4-7ec2-8229-83337870442e　gpt-6.2-astra / max　UNATTESTED　2026-12-20T19:23:54.406+08:00（上海）。","original_set":["R221-01","R221-02"],"first_issue_members":["CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01","CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02"],"real_tree_addition":true}}
{"OR222":{"period":222,"task":"CORE-KERNEL-PCI-FUNCTION-COORDINATES-222","commit":"d5076b113920","parent":"2fd93f4a9be7","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md","blob":"be1000e11558","five":[125652,738,0,0,"2d680b93b7bb"],"initial_metadata":["OR222",1,86,"1813f95de329"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-222","first_review_native_id_candidates":["01a29326-03e4-7ec2-8229-83337870442e","01a29356-b07e-7b93-a524-53bd4e871786"],"signed_identity_lines":[{"span":["OR222",94,94,"7de244e4911a"],"value":"produced_by: \"MYOS2-LEAD-002-CODEX-REVIEW-222\""},{"span":["OR222",95,95,"d9185ec5ae5e"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-222\""},{"span":["OR222",312,312,"7fc3f96e585e"],"value":"221 原独审人为 MYOS2-LEAD-002-CODEX-REVIEW-221，01a29326-03e4-7ec2-8229-83337870442e，gpt-6.2-astra / max，上海 19:23:54.406。原审 76431 B、472 LF、SHA-256 短12 6f5976eb51bf，仅一次逐字嵌入 AD221，零起第 4499 字节，行偏移 90。六列表头内 L281–282、外 L371–372，摘要 a1d99ed6750a。182 个唯一限定 ID 在内 L283–464、外 L373–554，23510 B，摘要 b7ded3b833b3。原签内 L472、外 L562，摘要 47544d5e6d73。D222 L98–279 与每一原行六列、顺序、原词、具名定位、含 LF 短指纹均核同。 [AD221 L371–372](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L371-L372) [AD221 L373–554](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L373-L554) [AD221 L562](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md#L562) [D L97–279](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml#L97-L279)"},{"span":["OR222",738,738,"14905e338469"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-222　01a29356-b07e-7b93-a524-53bd4e871786　gpt-6.2-astra / max　UNATTESTED　2026-12-20T20:17:57.450+08:00（上海）。"}],"embedded":["OR222",87,738,"2a33ce521b1c"],"end":["OR222",738,738,"14905e338469"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-222　01a29356-b07e-7b93-a524-53bd4e871786　gpt-6.2-astra / max　UNATTESTED　2026-12-20T20:17:57.450+08:00（上海）。","original_set":["R222-01"],"first_issue_members":["CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01"],"real_tree_addition":true}}
{"OR223":{"period":223,"task":"CORE-KERNEL-PENDING-SIGNAL-SELECTION-223","commit":"030112e58c5a","parent":"d5076b113920","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md","blob":"5e9a02bd6940","five":[139816,747,0,0,"634155be48f0"],"initial_metadata":["OR223",1,85,"d756304d0654"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-223","first_review_native_id_candidates":["01a29243-74e3-7e83-8d01-99d330fcbf12","01a291e4-a608-7b33-b178-45ff34624829","01a29364-1c2d-7560-9baf-96bdd661d854","01a29372-96a7-74a2-855e-ebb2352adf91","01a29388-0050-7c21-9f0f-dfa86ec67c02","01a29356-b07e-7b93-a524-53bd4e871786"],"signed_identity_lines":[{"span":["OR223",94,94,"7013db056d79"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-223\""},{"span":["OR223",131,131,"76ad4acbca60"],"value":"Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权连续推进 221–230，后决核至已登记的命名要求。工作令第 31 条适用，配额限现有订阅。X17（01a291e4-a608-7b33-b178-45ff34624829，可见 gpt-6.3-astra / ultra）唯一协调和发表。293 设计人为 MYOS2-LEAD-002-CODEX-DESIGN-223（01a29364-1c2d-7560-9baf-96bdd661d854），可见 gpt-6.2-astra / max。执行人为 MYOS2-LEAD-002-CODEX-EXEC-83（01a29372-96a7-74a2-855e-ebb2352adf91），可见 gpt-6.2-sol / max。本席规范身份为 MYOS2-LEAD-002-CODEX-REVIEW-223（01a29388-0050-7c21-9f0f-dfa86ec67c02），可见 gpt-6.2-astra / max，后台 UNATTESTED。 [G01 L577–610](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610) [C293 L178–186](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L178-L186) [C293 L887–889](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L887-L889)"},{"span":["OR223",312,312,"ef34153fd3d1"],"value":"I222 由 MYOS2-LEAD-002-CODEX-REVIEW-222（01a29356-b07e-7b93-a524-53bd4e871786，gpt-6.2-astra / max，UNATTESTED）于上海 20:17:57.450 签署。原件 121574 B、652 LF，短摘要 2a33ce521b1c，AD222 从零起字节 4078、行偏移 86 处唯一逐字嵌入。内表头 L317–318 对外 L403–404，短摘要 243203fbdeea。184 条原签位于内 L319–502、外 L405–588，24555 B，短摘要 f5293da3885f。签名内 L652、外 L738，短摘要 14905e338469。逐个限定 ID 与 C293 附表、D223 L107–290 对六个原列、顺序、两个行号和行尾指纹。 [AD222 L403–404](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L403-L404) [AD222 L405–588](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L405-L588) [AD222 L738](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md#L738) [C293 L349–538](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L349-L538) [D L107–290](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml#L107-L290)"},{"span":["OR223",747,747,"4f71a7882651"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-223　01a29388-0050-7c21-9f0f-dfa86ec67c02　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:11:26.229+08:00（上海）。"}],"embedded":["OR223",86,747,"66d7db4ed521"],"end":["OR223",747,747,"4f71a7882651"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-223　01a29388-0050-7c21-9f0f-dfa86ec67c02　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:11:26.229+08:00（上海）。","original_set":["R223-01"],"first_issue_members":["CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01"],"real_tree_addition":true}}
{"OR224":{"period":224,"task":"CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224","commit":"f7e839029ad0","parent":"030112e58c5a","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md","blob":"720915410e09","five":[108295,790,0,0,"a47587bce2f0"],"initial_metadata":["OR224",1,85,"d85952e47b9f"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-224","first_review_native_id_candidates":["01a29243-74e3-7e83-8d01-99d330fcbf12","01a292e0-9c08-7712-8a1e-d523b46a25ff","01a291e4-a608-7b33-b178-45ff34624829","01a29395-398c-7671-835b-46c6983bcd6b","01a293a2-fa5b-78f0-974c-870a76ac0865","01a293b4-afe2-7703-b02f-032955559976"],"signed_identity_lines":[{"span":["OR224",94,94,"ddb53530db0a"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-224\""},{"span":["OR224",129,129,"cdabd7f3b3b3"],"value":"Owner 在 X17 原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权 221–230，后决核至 01a292e0-9c08-7712-8a1e-d523b46a25ff。工作令第 31 条适用。MYOS2-A-X17（01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra）唯一协调及发表。294 合同设计 MYOS2-LEAD-002-CODEX-DESIGN-224，01a29395-398c-7671-835b-46c6983bcd6b，gpt-6.2-astra / max。EXEC-84 为 01a293a2-fa5b-78f0-974c-870a76ac0865，gpt-6.2-sol / max。本人 MYOS2-LEAD-002-CODEX-REVIEW-224，01a293b4-afe2-7703-b02f-032955559976，gpt-6.2-astra / max，各席后台 UNATTESTED。本人派单摘要 83fb0506d0c0。"},{"span":["OR224",790,790,"a8f1f213ebec"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-224　01a293b4-afe2-7703-b02f-032955559976　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:59:10.227+08:00（上海）。"}],"embedded":["OR224",86,790,"ad0304d79eaf"],"end":["OR224",790,790,"a8f1f213ebec"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-224　01a293b4-afe2-7703-b02f-032955559976　gpt-6.2-astra / max　UNATTESTED　2026-12-20T21:59:10.227+08:00（上海）。","original_set":["R224-01"],"first_issue_members":["CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01"],"real_tree_addition":true}}
{"OR225":{"period":225,"task":"CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225","commit":"189fa8eb9d48","parent":"f7e839029ad0","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md","blob":"5e72aa415134","five":[115277,763,0,0,"bd0f20c8d539"],"initial_metadata":["OR225",1,84,"afd6ffe58c2d"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-225","first_review_native_id_candidates":["01a293df-315e-7132-9b55-152343c92dfa","01a293b4-afe2-7703-b02f-032955559976"],"signed_identity_lines":[{"span":["OR225",93,93,"c2990be61a87"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-225\""},{"span":["OR225",130,130,"1c974034cf49"],"value":"本人 MYOS2-LEAD-002-CODEX-REVIEW-225（01a293df-315e-7132-9b55-152343c92dfa）亲读 28 项共 13 段。末段原生返回 103，另次确认 108，个人读账短摘要 87187842af49。同一实发 lead f7e839029ad0 上的三件逐行读至末行，数字为本人和作者实际完整返回事件。"},{"span":["OR225",356,356,"fe7e0652cb43"],"value":"AD224 的实发体 108295 B、790 LF、SHA 短12 a47587bce2f0，内嵌 I224 独审原件 104160 B、705 LF、SHA 短12 ad0304d79eaf。逐原字节唯一匹配，起点从零计 4135 B，外行=内行+85。I224 L338–339 的六列表头 147 B、2feb449037e1，L340–527 的 188 行为 26184 B、7849ca1a2208，末签 L705 为 168 B、a8f1f213ebec。I224 规范身份 MYOS2-LEAD-002-CODEX-REVIEW-224，UUID 01a293b4-afe2-7703-b02f-032955559976，gpt-6.2-astra / max，UNATTESTED。"},{"span":["OR225",763,763,"11fb54909172"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-225　01a293df-315e-7132-9b55-152343c92dfa　gpt-6.2-astra / max　UNATTESTED　2026-12-20T22:46:44.195+08:00（上海）。"}],"embedded":["OR225",85,763,"860d2d1093a2"],"end":["OR225",763,763,"11fb54909172"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-225　01a293df-315e-7132-9b55-152343c92dfa　gpt-6.2-astra / max　UNATTESTED　2026-12-20T22:46:44.195+08:00（上海）。","original_set":["R225-01"],"first_issue_members":["CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01"],"real_tree_addition":true}}
{"OR226":{"period":226,"task":"CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226","commit":"f136ed264db4","parent":"189fa8eb9d48","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md","blob":"c1926bb0d6ab","five":[99768,772,0,0,"eadfdf86a37e"],"initial_metadata":["OR226",1,87,"b4c2e21b53de"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-226","first_review_native_id_candidates":["01a29243-74e3-7e83-8d01-99d330fcbf12","01a292e0-9c08-7712-8a1e-d523b46a25ff","01a291e4-a608-7b33-b178-45ff34624829","01a293fc-6e9b-7443-966d-da8e495a920c","01a29411-bec4-7130-8899-755562716f67","01a293df-315e-7132-9b55-152343c92dfa"],"signed_identity_lines":[{"span":["OR226",96,96,"731c308ed7ad"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-226\""},{"span":["OR226",131,131,"4f531ce44809"],"value":"Owner 在 MYOS2-A-X17 用户轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权 221–230，五批一次封账。已绑定后决轮 01a292e0-9c08-7712-8a1e-d523b46a25ff 涉及命名。工作令第 31 条以现有订阅办理。X17 为唯一协调及发表人，实例 01a291e4-a608-7b33-b178-45ff34624829，可见 gpt-6.3-astra / ultra。作者 MYOS2-LEAD-002-CODEX-EXEC-86 的实例 01a293fc-6e9b-7443-966d-da8e495a920c，可见 gpt-6.2-sol / max。本席 MYOS2-LEAD-002-CODEX-REVIEW-226 的实例 01a29411-bec4-7130-8899-755562716f67，可见 gpt-6.2-astra / max。三席后台认证均记 UNATTESTED。"},{"span":["OR226",272,272,"0e179ef0052e"],"value":"第 225 批实发六件固定在 edd14796a535，前任独审为 MYOS2-LEAD-002-CODEX-REVIEW-225，实例 01a293df-315e-7132-9b55-152343c92dfa，gpt-6.2-astra / max，UNATTESTED。I225 的 111151 B、679 LF 在 AD225 中只出现一次，起始字节偏移 4126，内行加 84 得发表行。I225 L243–269 的退回、L574 的登记、L679 的签署对应 AD225 L327–353、658、763。作者原补正在两个新增消费件就地完成。本席在 C296 L214 的全数核同条件下签闭 R225-01 与 D00-225。"},{"span":["OR226",772,772,"e41921add542"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-226　01a29411-bec4-7130-8899-755562716f67　gpt-6.2-astra / max　UNATTESTED　2026-12-20T23:44:52.419+08:00（上海）。"}],"embedded":["OR226",88,772,"d5b0b7eaff65"],"end":["OR226",772,772,"e41921add542"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-226　01a29411-bec4-7130-8899-755562716f67　gpt-6.2-astra / max　UNATTESTED　2026-12-20T23:44:52.419+08:00（上海）。","original_set":["R226-01","R226-02"],"first_issue_members":["CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01","CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02"],"real_tree_addition":true}}
{"OR227":{"period":227,"task":"CORE-KERNEL-E820-MAP-LABELS-227","commit":"9f45df56fa73","parent":"f136ed264db4","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md","blob":"be16a45c9bb1","five":[116733,765,0,0,"523d7c2a97a5"],"initial_metadata":["OR227",1,85,"0962d3b3d2d9"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-227","first_review_native_id_candidates":["01a29442-8771-7ca1-9855-47910cbf057e"],"signed_identity_lines":[{"span":["OR227",94,94,"287106c25aa2"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-227\""},{"span":["OR227",765,765,"3b412a4eab3a"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-227　01a29442-8771-7ca1-9855-47910cbf057e　gpt-6.2-astra / max　UNATTESTED　2026-12-21T00:35:24.641+08:00（上海）。"}],"embedded":["OR227",86,765,"b82777a8f338"],"end":["OR227",765,765,"3b412a4eab3a"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-227　01a29442-8771-7ca1-9855-47910cbf057e　gpt-6.2-astra / max　UNATTESTED　2026-12-21T00:35:24.641+08:00（上海）。","original_set":["R227-01"],"first_issue_members":["CORE-KERNEL-E820-MAP-LABELS-227::R227-01"],"real_tree_addition":true}}
{"OR228":{"period":228,"task":"CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228","commit":"4ebd588472de","parent":"9f45df56fa73","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md","blob":"06d5971f2012","five":[120484,868,0,0,"72cf842b7267"],"initial_metadata":["OR228",1,88,"7bf724e4eadc"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-228","first_review_native_id_candidates":["01a29474-dbe7-7302-97fe-c183f274476b","01a29243-74e3-7e83-8d01-99d330fcbf12","01a292e0-9c08-7712-8a1e-d523b46a25ff","01a2945f-02de-7380-96ba-63797f59c4c8"],"signed_identity_lines":[{"span":["OR228",97,97,"973a3650c862"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-228\""},{"span":["OR228",132,132,"5e814c3f1796"],"value":"本人 MYOS2-LEAD-002-CODEX-REVIEW-228（01a29474-dbe7-7302-97fe-c183f274476b），由 MYOS2-A-X17 派为独审。可见配置 gpt-6.2-astra / max，后端 UNATTESTED。Owner 于新端原生轮 01a29243-74e3-7e83-8d01-99d330fcbf12 授权接续十批，后续 01a292e0-9c08-7712-8a1e-d523b46a25ff 办理名称。阶段 2 以既有订阅承办。作者为 MYOS2-LEAD-002-CODEX-EXEC-88（01a2945f-02de-7380-96ba-63797f59c4c8），可见 gpt-6.2-sol / max、UNATTESTED。第 298 号合同、227 裁定及检查点同属 lead 9f45df56fa73。"},{"span":["OR228",868,868,"19849ea51747"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-228　01a29474-dbe7-7302-97fe-c183f274476b　gpt-6.2-astra / max　UNATTESTED　2026-12-21T01:30:00.136+08:00（上海）。"}],"embedded":["OR228",89,868,"8c174a1b815b"],"end":["OR228",868,868,"19849ea51747"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-228　01a29474-dbe7-7302-97fe-c183f274476b　gpt-6.2-astra / max　UNATTESTED　2026-12-21T01:30:00.136+08:00（上海）。","original_set":["R228-01","R228-02","R228-03"],"first_issue_members":["CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01","CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02","CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03"],"real_tree_addition":true}}
{"OR229":{"period":229,"task":"CORE-KERNEL-KTIME-ORDER-PREDICATES-229","commit":"4196f1a33f6c","parent":"4ebd588472de","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md","blob":"2258dbcbfac9","five":[100194,868,0,0,"75a5be18c328"],"initial_metadata":["OR229",1,86,"b99710d203aa"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-229","first_review_native_id_candidates":["01a294a7-a7c7-7360-a04a-958b422c9835"],"signed_identity_lines":[{"span":["OR229",97,97,"6fcef2805339"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-229\""},{"span":["OR229",868,868,"f2a5b1209873"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-229　01a294a7-a7c7-7360-a04a-958b422c9835　gpt-6.2-astra / max　UNATTESTED　2026-12-21T02:25:53.957+08:00（上海）。"}],"embedded":["OR229",87,868,"bf3a63f294f9"],"end":["OR229",868,868,"f2a5b1209873"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-229　01a294a7-a7c7-7360-a04a-958b422c9835　gpt-6.2-astra / max　UNATTESTED　2026-12-21T02:25:53.957+08:00（上海）。","original_set":["R229-01"],"first_issue_members":["CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01"],"real_tree_addition":true}}
{"OR230":{"period":230,"task":"CORE-KERNEL-FAT-ENTRY-CURSOR-230","commit":"cc53830f3725","parent":"4196f1a33f6c","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md","blob":"b8d5866bdd9f","five":[89696,761,0,0,"314c8cd5b532"],"initial_metadata":["OR230",1,84,"d01aefb7d121"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-230","first_review_native_id_candidates":["01a294d0-e160-7513-9ed7-da2d0ee67d63"],"signed_identity_lines":[{"span":["OR230",95,95,"cf4fdf56191c"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-230\""},{"span":["OR230",761,761,"4d4e54965a32"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-230　01a294d0-e160-7513-9ed7-da2d0ee67d63　gpt-6.2-astra / max　UNATTESTED　2026-12-21T03:08:36.961+08:00（上海）。"}],"embedded":["OR230",85,761,"14c1d321eb04"],"end":["OR230",761,761,"4d4e54965a32"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-230　01a294d0-e160-7513-9ed7-da2d0ee67d63　gpt-6.2-astra / max　UNATTESTED　2026-12-21T03:08:36.961+08:00（上海）。","original_set":["R230-01"],"first_issue_members":["CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01"],"real_tree_addition":true}}
{"OR231":{"period":231,"task":"CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231","commit":"eedaccd8a4c3","parent":"cc53830f3725","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md","blob":"d450540538dd","five":[122642,884,0,0,"810d0b96f0c7"],"initial_metadata":["OR231",1,85,"b7f6d58f303d"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-231","first_review_native_id_candidates":["01a2afef-fc1d-7303-889c-5a2e5740414a"],"signed_identity_lines":[{"span":["OR231",96,96,"0457a3f733b1"],"value":"reviewed_by: \"MYOS2-LEAD-002-CODEX-REVIEW-231\""},{"span":["OR231",884,884,"834a12ce24c9"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-231　01a2afef-fc1d-7303-889c-5a2e5740414a　gpt-6.2-astra / max　UNATTESTED　2026-12-26T09:34:04.655+08:00（上海）。"}],"embedded":["OR231",86,884,"ea0b80afdeaf"],"end":["OR231",884,884,"834a12ce24c9"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-231　01a2afef-fc1d-7303-889c-5a2e5740414a　gpt-6.2-astra / max　UNATTESTED　2026-12-26T09:34:04.655+08:00（上海）。","original_set":["R231-01"],"first_issue_members":["CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01"],"real_tree_addition":true}}
{"OR232":{"period":232,"task":"CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232","commit":"54addc3422bf","parent":"eedaccd8a4c3","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md","blob":"f4a36b28a065","five":[114375,1044,0,0,"f29d138e9572"],"initial_metadata":["OR232",1,86,"2e8a4f332ae2"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-232","first_review_native_id_candidates":["01a2b020-a6d0-7a31-8e63-39cfcc561dd4"],"signed_identity_lines":[{"span":["OR232",97,97,"7644ff511c35"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-232"},{"span":["OR232",1044,1044,"15873018067c"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-232　01a2b020-a6d0-7a31-8e63-39cfcc561dd4　gpt-6.2-astra / max　UNATTESTED　2026-12-26T10:28:28.128+08:00（上海）。"}],"embedded":["OR232",87,1044,"2c769b4ee5fa"],"end":["OR232",1044,1044,"15873018067c"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-232　01a2b020-a6d0-7a31-8e63-39cfcc561dd4　gpt-6.2-astra / max　UNATTESTED　2026-12-26T10:28:28.128+08:00（上海）。","original_set":["R232-01","R232-02"],"first_issue_members":["CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01","CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02"],"real_tree_addition":true}}
{"OR233":{"period":233,"task":"CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233","commit":"32f69d0dab5a","parent":"54addc3422bf","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md","blob":"21670cf4c61f","five":[111331,983,0,0,"0e9dc9ff6c2b"],"initial_metadata":["OR233",1,87,"4112b34d6d2a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-233","first_review_native_id_candidates":["01a2afdb-b5a9-7420-8285-46916593c667","01a2b054-b787-7681-81ab-3d1056f227a6","01a2b03f-69ca-7831-80fd-d47814ffd893","01a291e4-a608-7b33-b178-45ff34624829"],"signed_identity_lines":[{"span":["OR233",98,98,"ec6e372a49be"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-233"},{"span":["OR233",217,217,"d15aa008ceca"],"value":"Owner 在 X17 原生轮 01a2afdb-b5a9-7420-8285-46916593c667 授第 231–235 批，核至本席签前后决 0。工作令 §31 实派 MYOS2-LEAD-002-CODEX-REVIEW-233，实例 01a2b054-b787-7681-81ab-3d1056f227a6，gpt-6.2-astra / max，UNATTESTED。作者 MYOS2-LEAD-002-CODEX-EXEC-93，实例 01a2b03f-69ca-7831-80fd-d47814ffd893，gpt-6.2-sol / max，UNATTESTED。唯一协调及发表 MYOS2-A-X17，实例 01a291e4-a608-7b33-b178-45ff34624829，gpt-6.3-astra / ultra，UNATTESTED。"},{"span":["OR233",983,983,"98229210bda6"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-233　01a2b054-b787-7681-81ab-3d1056f227a6　gpt-6.2-astra / max　UNATTESTED　2026-12-26T11:25:34.542+08:00（上海）。"}],"embedded":["OR233",88,983,"93ca053352bc"],"end":["OR233",983,983,"98229210bda6"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-233　01a2b054-b787-7681-81ab-3d1056f227a6　gpt-6.2-astra / max　UNATTESTED　2026-12-26T11:25:34.542+08:00（上海）。","original_set":["R233-01"],"first_issue_members":["CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01"],"real_tree_addition":true}}
{"OR234":{"period":234,"task":"CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234","commit":"5921852b2a59","parent":"32f69d0dab5a","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md","blob":"0f10930d4173","five":[90544,872,0,0,"7936936712d2"],"initial_metadata":["OR234",1,85,"9ea8391ae5c7"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-234","first_review_native_id_candidates":["01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0"],"signed_identity_lines":[{"span":["OR234",96,96,"2c5db1d7431b"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-234"},{"span":["OR234",872,872,"c6b2a8f7bfc2"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-234　01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0　gpt-6.2-astra / max　UNATTESTED　2026-12-26T12:19:26.415+08:00（上海）。"}],"embedded":["OR234",86,872,"77d35209fa8d"],"end":["OR234",872,872,"c6b2a8f7bfc2"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-234　01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0　gpt-6.2-astra / max　UNATTESTED　2026-12-26T12:19:26.415+08:00（上海）。","original_set":["R234-01"],"first_issue_members":["CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01"],"real_tree_addition":true}}
{"OR236":{"period":236,"task":"CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236","commit":"1746af8b7482","parent":"1f153e2b6b2f","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md","blob":"a7d12dd6dbc3","five":[80297,847,0,0,"8234ecd09581"],"initial_metadata":["OR236",1,83,"78e79c4f5b2a"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-236","first_review_native_id_candidates":["01a2b0c5-60f3-7630-8219-5d6d95684ac8","01a2b203-d90b-73c1-b5e8-184a87518297"],"signed_identity_lines":[{"span":["OR236",94,94,"835034d706b9"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-236"},{"span":["OR236",351,351,"3cbf240a2128"],"value":"I235 在 AD235.L84–834 唯一逐字出现，零起始字节 3743，I235 整件短12 b31bf20164ce。I235.L751 与 AD235.L834 是同一末签，签者 MYOS2-LEAD-002-CODEX-REVIEW-235，01a2b0c5-60f3-7630-8219-5d6d95684ac8，gpt-6.2-astra / max，UNATTESTED，上海 2026-12-26T13:33:38.629+08:00。213 条前签在 I235.L469–681，原窗短12 b2544505da29。每条都核过六列与外层对应行。"},{"span":["OR236",847,847,"fb54b3b359fb"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-236　01a2b203-d90b-73c1-b5e8-184a87518297　gpt-6.2-astra / max　UNATTESTED　2026-12-26T19:19:16.089+08:00（上海）。"}],"embedded":["OR236",84,847,"a0c478fcb06e"],"end":["OR236",847,847,"fb54b3b359fb"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-236　01a2b203-d90b-73c1-b5e8-184a87518297　gpt-6.2-astra / max　UNATTESTED　2026-12-26T19:19:16.089+08:00（上海）。","original_set":["R236-01"],"first_issue_members":["CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01"],"real_tree_addition":true}}
{"OR237":{"period":237,"task":"CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237","commit":"5c0d1e365d34","parent":"1746af8b7482","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md","blob":"32db96860460","five":[87918,898,0,0,"5f09cb55c94c"],"initial_metadata":["OR237",1,86,"1448896a0348"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-237","first_review_native_id_candidates":["01a2b23d-9e86-71f3-b040-87aeb5fbc3d0"],"signed_identity_lines":[{"span":["OR237",97,97,"1006233ee5c8"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-237"},{"span":["OR237",898,898,"6489d207d4a3"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-237　01a2b23d-9e86-71f3-b040-87aeb5fbc3d0　gpt-6.2-astra / max　UNATTESTED　2026-12-26T20:23:10.660+08:00（上海）。"}],"embedded":["OR237",87,898,"785b89570ade"],"end":["OR237",898,898,"6489d207d4a3"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-237　01a2b23d-9e86-71f3-b040-87aeb5fbc3d0　gpt-6.2-astra / max　UNATTESTED　2026-12-26T20:23:10.660+08:00（上海）。","original_set":["R237-01","R237-02"],"first_issue_members":["CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01","CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02"],"real_tree_addition":true}}
{"OR239":{"period":239,"task":"CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239","commit":"66a504e80238","parent":"cbee12f2797d","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md","blob":"72ff0816e4c4","five":[100382,890,0,0,"61e043d68efb"],"initial_metadata":["OR239",1,85,"b764d47b4ea4"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-239","first_review_native_id_candidates":["01a2b2bf-6693-7d20-8b71-b98ad239c7ac"],"signed_identity_lines":[{"span":["OR239",96,96,"d361eacda4a1"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-239"},{"span":["OR239",890,890,"6c3bd7a94cd8"],"value":"独立审查签署　MYOS2-LEAD-002-CODEX-REVIEW-239　01a2b2bf-6693-7d20-8b71-b98ad239c7ac　gpt-6.2-astra / max　UNATTESTED　2026-12-26T22:44:57.831098+08:00（上海）。"}],"embedded":["OR239",86,890,"695621c57499"],"end":["OR239",890,890,"6c3bd7a94cd8"],"original_end_text":"独立审查签署　MYOS2-LEAD-002-CODEX-REVIEW-239　01a2b2bf-6693-7d20-8b71-b98ad239c7ac　gpt-6.2-astra / max　UNATTESTED　2026-12-26T22:44:57.831098+08:00（上海）。","original_set":["R239-01","R239-02"],"first_issue_members":["CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01","CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02"],"real_tree_addition":true}}
{"OR241":{"period":241,"task":"CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241","commit":"552830d984fc","parent":"286e07656387","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md","blob":"ab2c0aa2b58f","five":[95197,912,0,0,"2d8be96b1aea"],"initial_metadata":["OR241",1,86,"bf7a2c6baf63"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-241","first_review_native_id_candidates":["01a2b5fa-316f-70d1-8cc0-061cea8dc10a"],"signed_identity_lines":[{"span":["OR241",97,97,"7f7adc96597c"],"value":"reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-241"},{"span":["OR241",912,912,"25544a03d0f5"],"value":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-241　01a2b5fa-316f-70d1-8cc0-061cea8dc10a　gpt-6.2-astra / max　UNATTESTED　2026-12-27T13:53:39.967838+08:00（上海）。"}],"embedded":["OR241",87,912,"48100fbcfb90"],"end":["OR241",912,912,"25544a03d0f5"],"original_end_text":"独审签署　MYOS2-LEAD-002-CODEX-REVIEW-241　01a2b5fa-316f-70d1-8cc0-061cea8dc10a　gpt-6.2-astra / max　UNATTESTED　2026-12-27T13:53:39.967838+08:00（上海）。","original_set":["R241-01","R241-02"],"first_issue_members":["CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01","CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02"],"real_tree_addition":true}}
{"OR242":{"period":242,"task":"CORE-KERNEL-FAT32-FSINFO-VIEWS-242","commit":"06253f424db5","parent":"552830d984fc","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md","blob":"88e127c54bf8","five":[94739,747,0,0,"58875d795a02"],"initial_metadata":["OR242",1,85,"78864d59df27"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-242","first_review_native_id_candidates":["01a2b649-8c17-7002-baba-86b5e82018f4"],"signed_identity_lines":[{"span":["OR242",88,88,"9f65262dfc3a"],"value":"具名独审 MYOS2-LEAD-002-CODEX-REVIEW-242，原生实例 01a2b649-8c17-7002-baba-86b5e82018f4。工作令 §31 绑定 gpt-6.2-astra / max，后台认证 UNATTESTED，仅现有订阅。任务 MYOS2-LEAD-002-CORE-CHECK-01，主题 CORE-KERNEL-FAT32-FSINFO-VIEWS-242。固定执行 5df11af3e106，单父 3dbc6507b24f，合同、前批裁定和检查点同发于 552830d984fc。"},{"span":["OR242",747,747,"5314f607ffe3"],"value":"独立审阅签署　MYOS2-LEAD-002-CODEX-REVIEW-242　01a2b649-8c17-7002-baba-86b5e82018f4　gpt-6.2-astra / max　UNATTESTED　2026-12-27T15:21:24.560323+08:00（上海）。"}],"embedded":["OR242",86,747,"c5228d82c802"],"end":["OR242",747,747,"5314f607ffe3"],"original_end_text":"独立审阅签署　MYOS2-LEAD-002-CODEX-REVIEW-242　01a2b649-8c17-7002-baba-86b5e82018f4　gpt-6.2-astra / max　UNATTESTED　2026-12-27T15:21:24.560323+08:00（上海）。","original_set":["R242-01"],"first_issue_members":["CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01"],"real_tree_addition":true}}
{"OR243":{"period":243,"task":"CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243","commit":"041d0332cc3b","parent":"06253f424db5","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md","blob":"e3fec1f57ba6","five":[98320,611,0,0,"0419094cfe15"],"initial_metadata":["OR243",1,85,"23de641d1552"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-243","first_review_native_id_candidates":["01a2b695-bf7d-77a1-b86c-208bd2eac294","01a2b5da-6da0-7641-858a-1e63906db850"],"signed_identity_lines":[{"span":["OR243",90,90,"73cf7daf0ff8"],"value":"具名独审 MYOS2-LEAD-002-CODEX-REVIEW-243，原生任务 01a2b695-bf7d-77a1-b86c-208bd2eac294，原生轮 auto-compact-0。本机可见 gpt-6.2-astra / max，后台认证 UNATTESTED，仅现有订阅。Owner 原令轮 01a2b5da-6da0-7641-858a-1e63906db850 覆盖 241–250，复核时最新直接用户轮仍为该轮。时点均取上海时区，原生序号从零起。"},{"span":["OR243",611,611,"0a3221cc08a6"],"value":"独立审查署名　MYOS2-LEAD-002-CODEX-REVIEW-243　01a2b695-bf7d-77a1-b86c-208bd2eac294　gpt-6.2-astra / max　UNATTESTED　2026-12-27T16:41:46.210754+08:00（上海）。"}],"embedded":["OR243",86,611,"29ac49105174"],"end":["OR243",611,611,"0a3221cc08a6"],"original_end_text":"独立审查署名　MYOS2-LEAD-002-CODEX-REVIEW-243　01a2b695-bf7d-77a1-b86c-208bd2eac294　gpt-6.2-astra / max　UNATTESTED　2026-12-27T16:41:46.210754+08:00（上海）。","original_set":["R242-01","R243-01"],"first_issue_members":["CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01"],"real_tree_addition":true}}
{"OR244":{"period":244,"task":"CORE-KERNEL-PCIE-REPORTING-FIELDS-244","commit":"4909d7899add","parent":"041d0332cc3b","repository_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md","blob":"bee5d0f4515a","five":[119780,592,0,0,"96552e505a6c"],"initial_metadata":["OR244",1,85,"e7fdb80a8212"],"initial_disposition":"RETURN_DOCUMENTATION","first_review_signer":"MYOS2-LEAD-002-CODEX-REVIEW-244","first_review_native_id_candidates":["01a2b6e2-89e8-79c1-837a-4b1c26d9ac98","01a2b6e2-951b-7fb1-aea5-2049ce1953b6","01a2b5da-6da0-7641-858a-1e63906db850"],"signed_identity_lines":[{"span":["OR244",92,92,"34c0931766c1"],"value":"本席 MYOS2-LEAD-002-CODEX-REVIEW-244，原生任务 01a2b6e2-89e8-79c1-837a-4b1c26d9ac98，轮 01a2b6e2-951b-7fb1-aea5-2049ce1953b6。客户端 gpt-6.2-astra / max，现有订阅，后端认证 UNATTESTED。Owner 原生轮 01a2b5da-6da0-7641-858a-1e63906db850。执行冻结提交 2e03e7f85cb8，前父 248f7d64c185。合同、前裁定和检查点取同一已发表主线 041d0332cc3b。"},{"span":["OR244",592,592,"fbca3834dbeb"],"value":"独立审查署名　MYOS2-LEAD-002-CODEX-REVIEW-244　01a2b6e2-89e8-79c1-837a-4b1c26d9ac98　原生轮 01a2b6e2-951b-7fb1-aea5-2049ce1953b6　gpt-6.2-astra / max　UNATTESTED　2026-12-27T18:10:19.919866+08:00（上海）。"}],"embedded":["OR244",86,592,"d77eb8a0ac11"],"end":["OR244",592,592,"fbca3834dbeb"],"original_end_text":"独立审查署名　MYOS2-LEAD-002-CODEX-REVIEW-244　01a2b6e2-89e8-79c1-837a-4b1c26d9ac98　原生轮 01a2b6e2-951b-7fb1-aea5-2049ce1953b6　gpt-6.2-astra / max　UNATTESTED　2026-12-27T18:10:19.919866+08:00（上海）。","original_set":["R244-01"],"first_issue_members":["CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01"],"real_tree_addition":true}}
{"CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01":{"filed_from":"OR173","primary":["OR173",244,246,"6dbe76ac132d"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"b142e59bc5c5","value":"## R173-01 · 宏展开、实参取值与分支返回\n\n**建议正式退回的范围是事实图与 DOT 中十五条值关系的类型，以及两条结果或返回边的分支条件。** 合同 L66 要求两份表示区分源码调用、宏替换、条件选路、值返回、元素赋值。MANIFEST L742–743 明示可据图确定词法路线并按 guard 消费。我把 DOT 全文解析为 134 节点、228 边、16 种边类型，与事实 L2851–5437 的节点、边 ID、两端、种类、标签、guard 与定位逐项比较，一一相同。问题在两份表示共同的含义。"},"original_key":"R173-01 首笔实质诊断","within_original":[190,192],"navigation":["OR173",244,244,"6708e689d57f"],"original_ledger_d245":{"origin":["D245",135,135,"c00257cf1d9b"],"key":"/historical_signed_rows/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01","type":"dict","value_short12":"e83dccfc1f25"},"predecessor_d246_diagnostic":{"origin":["D246",458,458,"7c832b2cc96a"],"key":"/document_first_diagnostics/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01","type":"dict","value_short12":"03e58a50452a"},"predecessor_i246_current":["I246",290,290,"73f8c9a655a9"],"current_status":"维持已闭","original_members_key":"OR173/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01","D247_actual_consumption":[6603,6603,"1b852355d165","27c133a909fc"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PACKED-BCD-174::R174-01":{"filed_from":"OR174","primary":["OR174",243,243,"aec66a272b0d"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"c7a6d0aa60cd","value":"**R174-01 · 待证清单自身漏列两份类型来源。** 244 L68 要求逐件来源表与实际消费路径相合，公约 L20 将 `inputs_read` 定义为实际读过的仓库路径。`deferred-findings.yaml` L22–29 明列七项。L54–61 在 U174-01 的 `source_ref.locators_174` 中引用 E01、E02、O05、O06。前两项在已列的 BCD 头。后两项在不同的类型头，清单里均缺。事实件 O05／O06 见 L2641／2658 起，作者总清单 L259–260 已确认本人读过这两件。 [待证清单来源头](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L22) [同件实际引用](https://github.com/08822407d/MyOS2/blob/b1399c949365/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml#L54) [244 原约定](https://github.com/08822407d/MyOS2/blob/cdd563294349/agent-workspace/lead/MYOS2-LEAD-002/244-kernel-packed-bcd-contract.md#L68)"},"original_key":"R174-01 首笔实质诊断","within_original":[158,158],"navigation":["OR174",243,243,"aec66a272b0d"],"original_ledger_d245":{"origin":["D245",136,136,"6ae1a8f4846d"],"key":"/historical_signed_rows/CORE-KERNEL-PACKED-BCD-174::R174-01","type":"dict","value_short12":"db239b6de406"},"predecessor_d246_diagnostic":{"origin":["D246",459,459,"d810b2d83b2f"],"key":"/document_first_diagnostics/CORE-KERNEL-PACKED-BCD-174::R174-01","type":"dict","value_short12":"15643358f578"},"predecessor_i246_current":["I246",291,291,"b627be7778c4"],"current_status":"维持已闭","original_members_key":"OR174/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PACKED-BCD-174::R174-01","D247_actual_consumption":[6604,6604,"4586ef52e4e1","f177086cebdf"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01":{"filed_from":"OR175","primary":["OR175",257,257,"f83df07467eb"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"dba947dc1f86","value":"**R175-01 · 局部闰年标志漏写余数等零。** 正文 L215 说标志在世纪内年非零时取其模 4，否则取世纪号模 4。事实件的图记录 L1517–1532 与 DOT L208–209 的 `year.leap_yoc`、`year.leap_century` 也将“模四”直接连到局部 `bool`。固定 R L111–112 在两支都比较 `% 4 == 0`。若直接把余数转 `_Bool`，则 99、20、21 模四的余数 3、0、1 将给出真、假、真。源码给出假、真、假。T04、T07、T10 的 `tm_yday` 会由正确的 365、61、60 变成 366、60、61。事实件六例的 `local_leap_rule`、正文结果表与 E08 引文本身均正确。闭合条件是在正文及两份图的对应值边都能独立读出完整谓词，用这三例复核两个守卫和取值。 [正文争点](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields.md#L215) [事实件两边](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml#L1517) [DOT 两边](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot#L208) [闰年谓词](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L111)"},"original_key":"R175-01 首笔实质诊断","within_original":[169,169],"navigation":["OR175",257,257,"f83df07467eb"],"original_ledger_d245":{"origin":["D245",137,137,"46cd614f9599"],"key":"/historical_signed_rows/CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01","type":"dict","value_short12":"56ea6e21decf"},"predecessor_d246_diagnostic":{"origin":["D246",460,460,"b424dbc1b966"],"key":"/document_first_diagnostics/CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01","type":"dict","value_short12":"8674753eaca2"},"predecessor_i246_current":["I246",292,292,"4db6fa59d69f"],"current_status":"维持已闭","original_members_key":"OR175/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01","D247_actual_consumption":[6605,6605,"36de270b56d4","f80bf0cdb683"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02":{"filed_from":"OR175","primary":["OR175",259,259,"5b982096b2eb"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"43ae2e34dcc5","value":"**R175-02 · 年份重标的加数被记作控制边。** `normalize.year_guard` 在事实件 L1567–1575 和 DOT L214 都是 `GUARD_CONTROL`，标签声称按 `is_Jan_or_Feb` 选择表达式。R L125 每次都求同一加法，布尔量作为第二个操作数。R L126 与 L129–130 才用条件运算符分别选月份、年内日表达式。T04 和 T05 的计算年同为 1999，一例加 0，一例加 1，结果 1999 和 2000 都正确。现有两条 `normalize.year_*` 的“加零／加一”可作数值分情况说明。闭合条件是两份图均能沿数值边从该布尔量到年份加法，并将等价的分情况说明与源码中的条件选择区分开。此项仅裁定源文本关系，机器指令未查。 [事实件类别和标签](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/facts-and-boundaries.yaml#L1567) [DOT 类别和标签](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/kernel-rtc-calendar-fields-paths.dot#L214) [年、月、日重标的原式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/rtc/lib.c#L125)"},"original_key":"R175-02 首笔实质诊断","within_original":[171,171],"navigation":["OR175",259,259,"5b982096b2eb"],"original_ledger_d245":{"origin":["D245",138,138,"d78b3d764a30"],"key":"/historical_signed_rows/CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02","type":"dict","value_short12":"1d6458cb085d"},"predecessor_d246_diagnostic":{"origin":["D246",461,461,"af0f7184071a"],"key":"/document_first_diagnostics/CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02","type":"dict","value_short12":"44b642bee870"},"predecessor_i246_current":["I246",293,293,"35530e898900"],"current_status":"维持已闭","original_members_key":"OR175/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02","D247_actual_consumption":[6606,6606,"0afeaf14adee","60b99dfdc022"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01":{"filed_from":"OR176","primary":["OR176",220,220,"0143815deb74"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"67bd8c7de141","value":"**R176-01 · 证据件的逐边提取记录缺字段值。** 246 合同 L170、258 要求证据件记录从两种载体各自提取的五条旧边字段及复算差量。冻结的证据件 L598–615 给出字段名、每份 5/5、数值复算和差量。五条 ID 只见于头部的旧对象定位。以 `normalize.year_guard` 为例，单读该件无法提取新边的 `rtc.jan_feb → gregorian.year`、`VALUE_FLOW`、`always`、布尔加数及所用旧窗这一条记录。另两条月份、日序控制边也无对应的完整记录。两张原图确实具有这些字段，独取结果列在下表。补正的判据是在证据件的定点补录中，可将每条实取的 ID、端点、边种、值式、守卫、加数角色和定位分别回指冻结事实件与 DOT。相同字段可共用一行，保留两份来源和已有数值差量即可。 [246 合同要求](https://github.com/08822407d/MyOS2/blob/a2dbc69c5058/agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md#L170) [176 证据件原段](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/evidence.md#L596)"},"original_key":"R176-01 首笔实质诊断","within_original":[132,132],"navigation":["OR176",220,220,"0143815deb74"],"original_ledger_d245":{"origin":["D245",139,139,"04d85ba37753"],"key":"/historical_signed_rows/CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01","type":"dict","value_short12":"9068a75a505f"},"predecessor_d246_diagnostic":{"origin":["D246",462,462,"e5654b6f1fe3"],"key":"/document_first_diagnostics/CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01","type":"dict","value_short12":"c31de748ba60"},"predecessor_i246_current":["I246",294,294,"118dd6ff4b4e"],"current_status":"维持已闭","original_members_key":"OR176/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01","D247_actual_consumption":[6607,6607,"b0d61b482c65","201b92e7f3ec"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02":{"filed_from":"OR176","primary":["OR176",222,222,"b20f3387abd8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"8ee6e69ecb95","value":"**R176-02 · 待证件的来源行段有两处缺口。** 一处在 `inherited_closed_items`。该件 L360–369 点用 175 主审 L226–228 说明 R173-01 已闭，但同一件顶部 L50–63 对同一 Blob `a4b8ad10abdf` 所列四段没有这三行。另一处在 `U175-02`。L434 的 `supporting_evidence` 回指 L118–129，其旧证据件 `795418c125bc` 的三段为 L232–256、323–397、433–459。L463–464 明列的旧 E14、E15 分别在该旧件 L399–408、410–419，标签行是 L405、416。两窗均落在所列范围之外。上述三个原位置确实存在，继承的四条 U 项字段、适用范围和重启条件也与原件相合。补正的判据是待证件的逐件来源能覆盖 R173-01 的实际取证位置，U175-02 的支持段能提取 E14 和 E15，并保留其余已列范围。旧裁定与待证事项各守原范围。 [176 待证件来源](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L50) [U175-02 引用](https://github.com/08822407d/MyOS2/blob/bebc77514916/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml#L456) [旧 E14、E15](https://github.com/08822407d/MyOS2/blob/3221fd6694e9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/evidence.md#L399)"},"original_key":"R176-02 首笔实质诊断","within_original":[134,134],"navigation":["OR176",222,222,"b20f3387abd8"],"original_ledger_d245":{"origin":["D245",140,140,"f2f02612bfe1"],"key":"/historical_signed_rows/CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02","type":"dict","value_short12":"33cf8fafe561"},"predecessor_d246_diagnostic":{"origin":["D246",463,463,"479f900d4949"],"key":"/document_first_diagnostics/CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02","type":"dict","value_short12":"42508d1a1058"},"predecessor_i246_current":["I246",295,295,"031cf549f1fc"],"current_status":"维持已闭","original_members_key":"OR176/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02","D247_actual_consumption":[6608,6608,"e33586f05412","3091bc7613d6"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01":{"filed_from":"OR179","primary":["OR179",193,193,"27b00f6dd0ab"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"201824541bf9","value":"**R179-01　主件承接了三项历史待证，缺逐项标识。** 正文 L226 写“负值转换、负右移与活动工具链边界沿原条目”。同件的 `review178` 实际指向正确主审，L54–84 也可证 178 的总裁定和 D00。三个历史标识在该段及 179 主件全文中均为零命中。178 主审 L367 给出映射，活动工具链为 `MyOS2:178:U178-01`，超范围有符号转换为 `MyOS2:178:U178-02`，负值右移为 `MyOS2:178:U178-03`。在主件勘误中把三种含义分别连到这些标识及此固定主审行，或连到 178 待证件 `c55110b0bba0` 的 L472–506、507–540、541–569，即可复验。合同 L180 要求消费历史结论的文件自己给出固定出处与条目 ID。[179 主件 L226](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/kernel-uuid-guid-field-layout.md#L226) · [178 主审 L367](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md#L367) · [合同 L180](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md#L180)"},"original_key":"R179-01 首笔实质诊断","within_original":[106,106],"navigation":["OR179",193,193,"27b00f6dd0ab"],"original_ledger_d245":{"origin":["D245",141,141,"2796afff78e2"],"key":"/historical_signed_rows/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01","type":"dict","value_short12":"c09ead4da548"},"predecessor_d246_diagnostic":{"origin":["D246",464,464,"0fccb259f4dc"],"key":"/document_first_diagnostics/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01","type":"dict","value_short12":"4a177063c157"},"predecessor_i246_current":["I246",296,296,"748a5b836570"],"current_status":"维持已闭","original_members_key":"OR179/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01","D247_actual_consumption":[6609,6609,"a7d5aad68eb0","676158da2938"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02":{"filed_from":"OR179","primary":["OR179",195,195,"9890ed8282d7"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"31246d4d396e","value":"**R179-02　证据件的来源头缺少实际解析的两份图。** 证据件 L637 明列取数文件，L670、695、720、747 的两侧文件名和示例行界都准确。该件 L13–30 的 `inputs_read` 与 L50 起的对象表均未登记这两份输入，本件也没有二者冻结摘要。合同 L247、249 的逐件来源要求仍有缺口。在该证据件的勘误中登记以下两份实际输入及取数范围，再用同一组四个示例复核即可。现已发表的文件都可直接取自 `exec@6ffe327fdab7`，同期候选亦可由同一 Blob 的原字节认定。[证据件来源头](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md#L13) · [本件实际解析说明及示例](https://github.com/08822407d/MyOS2/blob/6ffe327fdab7/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/evidence.md#L635) · [合同对证据件的要求](https://github.com/08822407d/MyOS2/blob/35b0e04ffff8/agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md#L247)"},"original_key":"R179-02 首笔实质诊断","within_original":[108,108],"navigation":["OR179",195,195,"9890ed8282d7"],"original_ledger_d245":{"origin":["D245",142,142,"073ceb04b01f"],"key":"/historical_signed_rows/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02","type":"dict","value_short12":"0782678c9662"},"predecessor_d246_diagnostic":{"origin":["D246",465,465,"32f3b97c7254"],"key":"/document_first_diagnostics/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02","type":"dict","value_short12":"5a35acd0dce9"},"predecessor_i246_current":["I246",297,297,"f098f8fd0d2a"],"current_status":"维持已闭","original_members_key":"OR179/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02","D247_actual_consumption":[6610,6610,"1b72e5ad4b9e","ca3f438c8362"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01":{"filed_from":"OR181","primary":["OR181",192,192,"2644d8b50cdb"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"e1d5dc0b4658","value":"**R181-01　C04 的独立区间量，OPEN。** 固定首号 1048560 距独占上界 1048576 确有 16 个号位。合同要求第二路先判非零，再取有效量检验区间。初数为 0，两路都在数量检查停止。事实件 L962 单列了题给字段的数学和，L963–967 却在 `arithmetic_independent.remaining_capacity` 输出 16，同组的有效量与余量比较均标“不求值”。证据件 L456 给同一例填“余量 未到达”，主件 L329、332 也给出先拒绝的次序。请在后续补正中统一这一列。若保留数值 16，把它单列为“从题给首号静态可算”，两份成品对未进入的余量检验采用同一标记。判闭依据是能从补正记录分别读出题给数学量、两路早返及求值范围。L86 的返回值、未赋号和未调用的结论成立。[事实件](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/facts-and-boundaries.yaml#L957) · [证据表 C04 行](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/evidence.md#L456) · [合同的求值顺序](https://github.com/08822407d/MyOS2/blob/19b18b7871fe/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L285)"},"original_key":"R181-01 首笔实质诊断","within_original":[105,105],"navigation":["OR181",192,192,"2644d8b50cdb"],"original_ledger_d245":{"origin":["D245",133,133,"caa30e1d1cbc"],"key":"/historical_signed_rows/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01","type":"dict","value_short12":"35d0772f13b1"},"predecessor_d246_diagnostic":{"origin":["D246",456,456,"c6c66364db30"],"key":"/document_first_diagnostics/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01","type":"dict","value_short12":"c97e6ef977cc"},"predecessor_i246_current":["I246",288,288,"16d7f8adacae"],"current_status":"维持已闭","original_members_key":"OR181/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01","D247_actual_consumption":[6611,6611,"016ed50186bf","d7e1b3f6942c"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02":{"filed_from":"OR181","primary":["OR181",194,194,"d519e98273f2"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"9284b48d021d","value":"**R181-02　三处历史身份的原文定位，OPEN。** 主件 L346、348、349 的三个全限定历史标识均与原件相符，现有正文范围也能复核历史重合。逐件按该主件自己的来源索引，三个头部行均未取到所用的 `followup_id`。把下表的标识行补入相应输入，保留原有内容行，即可据同一份补正逐项复审。H54 已含 L4。H115E 的五个 `MD115` 条目标识在其各自证据段内。[181 主件来源索引](https://github.com/08822407d/MyOS2/blob/f604678d9ef1/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/kernel-device-number-fields.md#L174) · [逐件来源要求](https://github.com/08822407d/MyOS2/blob/19b18b7871fe/agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md#L372)"},"original_key":"R181-02 首笔实质诊断","within_original":[107,107],"navigation":["OR181",194,194,"d519e98273f2"],"original_ledger_d245":{"origin":["D245",134,134,"b508839e9b7b"],"key":"/historical_signed_rows/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02","type":"dict","value_short12":"06317e13d991"},"predecessor_d246_diagnostic":{"origin":["D246",457,457,"b5a8331e4684"],"key":"/document_first_diagnostics/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02","type":"dict","value_short12":"164b5006d369"},"predecessor_i246_current":["I246",289,289,"ec8ab328d625"],"current_status":"维持已闭","original_members_key":"OR181/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02","D247_actual_consumption":[6612,6612,"6427b06dc447","4aa3df5a674a"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01":{"filed_from":"OR183","primary":["OR183",195,197,"47c4e5449bd0"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"71db2acac5ae","value":"### R183-01　通用边的行起始偏移与专例边的行号，OPEN\n\n`k.guard_zero.value_expr` 把 `(x & 0x7f)*2` 命名为 `row`。对 K02 第四次解析的 `x=02`，代入得到 4。`k02.next_column.value_expr` 在同一对图中写 `row=0x02; column=1; flat_index=5`。这里的行号为 2。两图均包含这对表达式，逐字段比较可以为零差异，同时这两个 `row` 仍不能按同一个量使用。源码将乘积用于 `keyrow` 的数组起始偏移。事实件该次调用的明细已经分别写出 `row_number_zero_based=2`、`row_start=4` 和 `flat_index=5`。若把通用边的 4 代作零基行号再乘 2，会查到下标 9。 [普通表起点与列选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L241) · [K02 明细](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L529) · [事实通用边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L2162) · [事实专例边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L2291) · [DOT 通用边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot#L153) · [DOT 专例边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot#L167)"},"original_key":"R183-01 首笔实质诊断","within_original":[111,113],"navigation":["OR183",195,195,"74f2e936028d"],"original_ledger_d245":{"origin":["D245",143,143,"a069535569a6"],"key":"/historical_signed_rows/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01","type":"dict","value_short12":"ffe31264690c"},"predecessor_d246_diagnostic":{"origin":["D246",466,466,"db420cf62b39"],"key":"/document_first_diagnostics/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01","type":"dict","value_short12":"3bf7fb46cf5a"},"predecessor_i246_current":["I246",298,298,"3736d9a4d957"],"current_status":"维持已闭","original_members_key":"OR183/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01","D247_actual_consumption":[6613,6613,"fb047dff8125","a04af983556b"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01":{"filed_from":"OR184","primary":["OR184",228,228,"ba8038c65042"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"8af3d2c9d27e","value":"**R184-01，OPEN。** 主件 L298–304 的末列和事实件 `terminal_FG_BG_initial` 在 L1864、1882、1900、1918、1934、1952、1970 都是 `0/0/0`。T01 的初值数因此少了 6,144，T07 的显示又与该件 `last_counts` 及主件 L311 的格内末色冲突。事实件的 `last_counts` 按整数色值解回上表，七组均与作者停笔所报相符。读者直接消费命名汇总字段会取得错误结果，有界技术通过限于可重建的轨迹和像素明细。[主件七个错误单元](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md#L298) · [事实件首例](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml#L1852) · [事实件末例](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml#L1954)"},"original_key":"R184-01 首笔实质诊断","within_original":[141,141],"navigation":["OR184",230,230,"a86447ce40ff"],"original_ledger_d245":{"origin":["D245",144,144,"da52dc3b2919"],"key":"/historical_signed_rows/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01","type":"dict","value_short12":"2abf371a2868"},"predecessor_d246_diagnostic":{"origin":["D246",467,467,"fefa5e56df0c"],"key":"/document_first_diagnostics/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01","type":"dict","value_short12":"9eb6acebb730"},"predecessor_i246_current":["I246",299,299,"11e892585aba"],"current_status":"维持已闭","original_members_key":"OR184/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01","D247_actual_consumption":[6614,6614,"dee957a67d30","d6ef5871573c"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02":{"filed_from":"OR184","primary":["OR184",238,238,"309ba8d25122"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a6febd981208","value":"**R184-02，OPEN。** 主件 L311 明说每个字形两色都写入。两图 `t07.last_owner.condition` 的英文把三次调用和两色合在一句，既可理解为三次合计，也容易被逐次理解。证据件 L751、759、1112 如实摘录了这个条件。逐笔核 A 为 34 前景／94 背景，空格为 0／128，`1` 为 19／109。三笔合计 53／331，共 384 次赋值，覆盖同一 128 个元素。末写者是第三笔，格内 19／109，格外 6,016 个初值。元素 3219 依次为前景、背景、背景，3220 依次为前景、背景、前景。两图的 `value_expr` 与末写者计数正确。[主件原句](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output.md#L311) · [事实图条件](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml#L2560) · [DOT 条件](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot#L596) · [空格字模](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/klib/font.c#L44)"},"original_key":"R184-02 首笔实质诊断","within_original":[151,151],"navigation":["OR184",240,240,"e5e9f583c0d8"],"original_ledger_d245":{"origin":["D245",145,145,"32ea62055137"],"key":"/historical_signed_rows/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02","type":"dict","value_short12":"cb3e3b698a77"},"predecessor_d246_diagnostic":{"origin":["D246",468,468,"054532abef22"],"key":"/document_first_diagnostics/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02","type":"dict","value_short12":"255ce3af387a"},"predecessor_i246_current":["I246",300,300,"c8ed449b41b1"],"current_status":"维持已闭","original_members_key":"OR184/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02","D247_actual_consumption":[6615,6615,"12bb50ddf3df","9d55c5b681ab"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01":{"filed_from":"OR185","primary":["OR185",262,264,"103667144fc6"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"db5d29422921","value":"### R185-01　消费主表和证据摘录的两件缺少原位版本，OPEN\n\n255 L315 要求每项输入在实际消费它的文件中给出仓库相对路径、固定版本、原物理行和用途。发表证据件 L704–712、718–746 明说从本批最终主表读取七组末色、两张表的长度和十三个结果。对整份证据件重查，主表文件名、仓库相对路径、短 Blob `342949f418a7` 和短 SHA-256 `2a922aecd6c1` 均为零命中。其 L612–667 的两项冻结登记覆盖事实件和 DOT。延期件 L656、748 仅给主表文件名，L659、749 仅以本目录链接指向证据摘录，L660、750 则声明实际复读。延期件中两个被消费文件的仓库相对路径及相应 Blob／SHA-256 也均为零命中。MANIFEST 的全套索引可在取回整包后恢复版本。[合同逐件出处要求](https://github.com/08822407d/MyOS2/blob/ac29315d3aa9/agent-workspace/lead/MYOS2-LEAD-002/255-kernel-errno-name-lookup-contract.md#L315) · [证据件的实际取数](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) · [延期件的两项自检](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L641)"},"original_key":"R185-01 首笔实质诊断","within_original":[176,178],"navigation":["OR185",262,262,"22102fc210b1"],"original_ledger_d245":{"origin":["D245",146,146,"b8f129449dcf"],"key":"/historical_signed_rows/CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01","type":"dict","value_short12":"ba902deed9b1"},"predecessor_d246_diagnostic":{"origin":["D246",469,469,"f6d855055f12"],"key":"/document_first_diagnostics/CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01","type":"dict","value_short12":"fedaa1895783"},"predecessor_i246_current":["I246",301,301,"2f95de034b78"],"current_status":"维持已闭","original_members_key":"OR185/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01","D247_actual_consumption":[6616,6616,"a1dd7f2af8b6","5e7dbc9d4edd"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01":{"filed_from":"OR186","primary":["OR186",308,310,"3828d51bb025"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"e8236b093d9f","value":"### R186-01　证据正文取数段缺少主表版本入口，OPEN\n\n合同 L330 要求在证据头部和实际读数段各自能定位主表及两图。证据头部 L525–553、611–639 已准确登记主表完整路径、Blob `1b9eac4cf2ee`、SHA-256 短 12 `be7bb96aa731` 及取数行。正文 L806–835 的版本表有两条图文件链接及对应双摘要。紧接的八案及三态表只标“主件行”，缺少主表的文件名、链接、双摘要或可直达该头部登记的标识。把摘录扩大到 L806–1153，主表文件名和双摘要仍分别为零命中。数据本身可从同文件头部另行回查，八案、合计和三态的数值差异为零。[合同取数段要求](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md#L330) · [证据头的主表登记](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md#L611) · [证据实际取数段](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md#L806) · [主表三态](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md#L707)"},"original_key":"R186-01 首笔实质诊断","within_original":[221,223],"navigation":["OR186",308,308,"dd82f4e47f49"],"original_ledger_d245":{"origin":["D245",147,147,"59516bf1cbee"],"key":"/historical_signed_rows/CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01","type":"dict","value_short12":"2094bc59f40e"},"predecessor_d246_diagnostic":{"origin":["D246",470,470,"6b67b6501c54"],"key":"/document_first_diagnostics/CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01","type":"dict","value_short12":"c990873ec380"},"predecessor_i246_current":["I246",302,302,"f04e07dffdb1"],"current_status":"维持已闭","original_members_key":"OR186/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01","D247_actual_consumption":[6617,6617,"7953b5799419","f6e87c2d15cd"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02":{"filed_from":"OR186","primary":["OR186",314,316,"93f95bc5d0b8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"0878daf4527c","value":"### R186-02　索引所列原行未覆盖其声明的三处导航，OPEN\n\n索引 L438–458 的 `M186` 记录绑定了正确的主表和版本。其用途及 L736 的索引说明均列有“三处出处导航”。登记的四个主表区间合起来是 L661–712。第 186 批主表的三处导航实在 L651–660，三行关系为 L655、656、657，登记区间覆盖 0/3。完整文件可取，三个链接所指的 185 原件亦与第一至三项补正相符。缺口在索引的“用途对应原行”这一列。[合同逐件原数据行段要求](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md#L327) · [索引 M186 记录](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md#L438) · [索引用途](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md#L733) · [主表三行导航](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md#L651)"},"original_key":"R186-02 首笔实质诊断","within_original":[227,229],"navigation":["OR186",314,314,"40e6dd393a07"],"original_ledger_d245":{"origin":["D245",148,148,"23ea2152bb83"],"key":"/historical_signed_rows/CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02","type":"dict","value_short12":"7e03b964c93a"},"predecessor_d246_diagnostic":{"origin":["D246",471,471,"057bfbe3e41b"],"key":"/document_first_diagnostics/CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02","type":"dict","value_short12":"77f4012371cb"},"predecessor_i246_current":["I246",303,303,"3673159eb034"],"current_status":"维持已闭","original_members_key":"OR186/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02","D247_actual_consumption":[6618,6618,"15feb1038a4b","2edf8b6372a4"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01":{"filed_from":"OR187","primary":["OR187",206,208,"0dee064b8889"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"14da1d1bad2f","value":"### R187-01　两张维护表的事实件原行\n\n合同 L302 要求在主件相应表旁登记原行。主件 L308 给出 `facts-and-boundaries.yaml` 和 `cases, totals, comparisons` 三个键，行段统一指向文件头。逐行检查从 L308 到 L333 的七案表、表前后说明和汇总表，事实件的逐案原行与汇总原行在两处均未列出。文件头 L216–232 有正确的 Blob `9b85d338e083`、SHA-256 短 12 `0f882f9f65e0` 和行段。历史导航表 L336、340–342 则已在表处给出三条 186 原行，覆盖 3/3。[主件取数说明](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L308) · [头部事实件登记](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L216) · [有原行的历史导航](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L336)"},"original_key":"R187-01 首笔实质诊断","within_original":[119,121],"navigation":["OR187",191,191,"96686a5dffcc"],"original_ledger_d245":{"origin":["D245",149,149,"b3fdf2d2e3fd"],"key":"/historical_signed_rows/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01","type":"dict","value_short12":"bd74b68e2483"},"predecessor_d246_diagnostic":{"origin":["D246",472,472,"901aa86e895a"],"key":"/document_first_diagnostics/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01","type":"dict","value_short12":"21266a2275c3"},"predecessor_i246_current":["I246",304,304,"70ec5888ac8b"],"current_status":"维持已闭","original_members_key":"OR187/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01","D247_actual_consumption":[6619,6619,"2c165550c1b2","d0cbc3f9691b"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01":{"filed_from":"OR188","primary":["OR188",251,251,"340d89fd0581"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"aad6198ffe27","value":"**R188-01 OPEN。证据件与索引遗漏图证据键表的取数行。** 两件分别报告“未解证据键”为零。25 条边有 76 次引用，使用 13 个不同键。键的定义在事实件 `evidence_index` L193–241。证据件 L108–120 对事实件只登记节点与边，索引 L437–451 和 L585–588 登记案例、合计、节点及边。在两个消费者各自的已登记范围内，键定义覆盖都是 **0/13**。从事实件原表核回后是 13/13。只在内存副本中删掉 E09，原来的节点、边、案集仍相同，键解析能指出六条边引用了缺失的 E09。[合同取数规则](https://github.com/08822407d/MyOS2/blob/831878d0be43/agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md#L231-L244) · [13 个键的定义](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/facts-and-boundaries.yaml#L193-L241) · [证据来源登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/evidence.md#L108-L120) · [索引登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L437-L451) · [索引读数](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L598-L602)"},"original_key":"R188-01 首笔实质诊断","within_original":[161,161],"navigation":["OR188",251,251,"340d89fd0581"],"original_ledger_d245":{"origin":["D245",150,150,"02371026db10"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01","type":"dict","value_short12":"8c35823cf310"},"predecessor_d246_diagnostic":{"origin":["D246",473,473,"8afda9b3516d"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01","type":"dict","value_short12":"c9c3f90c100b"},"predecessor_i246_current":["I246",305,305,"8f73573769cc"],"current_status":"维持已闭","original_members_key":"OR188/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01","D247_actual_consumption":[6620,6620,"9f46aeccf749","ccc6af4d7090"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02":{"filed_from":"OR188","primary":["OR188",255,255,"5fbc4cbd9cff"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"9a35b0ebf1f1","value":"**R188-02 OPEN。两份历史来源的版本记录有值，读账漏列了提供这些值的原行。** 本批延期件 L396–418 复用了 187 延期件头部的 `A186` L137–149 和 `Deferred186` L158–166。两组各含路径、提交、Blob、SHA-256、字节数、原身份六类字段，值与原件 2/2 相符。当前延期件 L71–85 给 187 延期件列出的 L277–304、306–939 对这两组覆盖为 0/2。索引对历史延期件只列 L277–940，对本批延期件也未列 L396–418。43 条原定位复用 `Deferred186`，1 条复用 `A186`。当前 16 项签闭及 32 条继承技术待证均能沿实际固定文件恢复。[旧署名来源记录](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L137-L149) · [旧延期来源记录](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L158-L166) · [本批复用的两笔](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L396-L418) · [延期件登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L71-L85) · [索引对旧件的登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L162-L175) · [索引对本批延期件的登记](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/MANIFEST.md#L478-L492)"},"original_key":"R188-02 首笔实质诊断","within_original":[165,165],"navigation":["OR188",255,255,"5fbc4cbd9cff"],"original_ledger_d245":{"origin":["D245",151,151,"05b2c46e6a87"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02","type":"dict","value_short12":"7199ba5594ed"},"predecessor_d246_diagnostic":{"origin":["D246",474,474,"f98d15aa1243"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02","type":"dict","value_short12":"6cc48ee7d9c9"},"predecessor_i246_current":["I246",306,306,"174f134a9fcb"],"current_status":"维持已闭","original_members_key":"OR188/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02","D247_actual_consumption":[6621,6621,"fbc18bdfd041","8d7cb1affad1"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03":{"filed_from":"OR188","primary":["OR188",259,259,"399550f4bbdc"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"9118996fecec","value":"**R188-03 OPEN。三条历史签闭把当时的判闭检查放在重开栏。** 本批延期件 L340、350、360 延续 187 原文。R184-01 和 R184-02 两条，在 185 延期件 L661、751 明确叫 `independent_close_when`。R183-01 在 184 延期件 L450 原用合并字段 `reopen_or_close_when`，正文要求复演两次见证。183 具名裁定 L199 明定为判闭条件，184 具名裁定 L244 已据此签闭。三条当前值均说明怎样复核当时修正，未指出签闭后何种新证据触发重开。其余 13 笔的重开栏均写明新证据或适用范围改变。[258 的历史重开要求](https://github.com/08822407d/MyOS2/blob/831878d0be43/agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md#L246) · [当前三条记录](https://github.com/08822407d/MyOS2/blob/40460128d004/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml#L333-L363) · [187 的原文](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L408-L438) · [R183-01 的判闭依据](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md#L195-L199) · [原合并字段](https://github.com/08822407d/MyOS2/blob/2c5f2b3a0c4c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml#L450) · [R184-01 原判闭字段](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L661) · [R184-02 原判闭字段](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L751)"},"original_key":"R188-03 首笔实质诊断","within_original":[169,169],"navigation":["OR188",259,259,"399550f4bbdc"],"original_ledger_d245":{"origin":["D245",152,152,"767a6b070969"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03","type":"dict","value_short12":"60a2a4df92fd"},"predecessor_d246_diagnostic":{"origin":["D246",475,475,"6c135562d0d7"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03","type":"dict","value_short12":"2b34fd060af3"},"predecessor_i246_current":["I246",307,307,"768e80730a06"],"current_status":"维持已闭","original_members_key":"OR188/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03","D247_actual_consumption":[6622,6622,"a4892e3e841d","dc46f1c7b002"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01":{"filed_from":"OR190","primary":["OR190",239,239,"35c0d1313273"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"0c3ddb98afb2","value":"**R190-01 OPEN。事实件的原字表示在两种实际读取器间有差异。** PyYAML 6.0.3 将 G02、G03、G04、G08 的 W117 读为字符串 0800，G05 读为字符串 0080。本席另用本机 yaml 2.8.3 的 YAML 1.2 Core 设置，从同一固定文件直接读得数字 800、80。五处原行依次为 L325、384、443、502、679。其余 27 格原字类型和值一致。若数字按读取出的值参与运算，G02 和 G04 均得 1600 B 的逻辑扇区，G04 的物理扇区得 12800 B。原合同在这两案给定的 W117 为十六进制 0800，即十进制 2048。另三处原字也须恢复，尽管相应大小门走默认分支。 [260 号合同](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L195-L208) · [G02 的 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L325-L335) · [G03 的 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L384) · [G04 的 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L443) · [G05 的 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L502) · [G08 的 W117](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L679)"},"original_key":"R190-01 首笔实质诊断","within_original":[153,153],"navigation":["OR190",239,239,"35c0d1313273"],"original_ledger_d245":{"origin":["D245",153,153,"8bc44bfe7b82"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01","type":"dict","value_short12":"7012de1ab1fb"},"predecessor_d246_diagnostic":{"origin":["D246",476,476,"642f046bc012"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01","type":"dict","value_short12":"0391b50d188a"},"predecessor_i246_current":["I246",308,308,"3a42c08dd827"],"current_status":"维持已闭","original_members_key":"OR190/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01","D247_actual_consumption":[6623,6623,"95863d46bda3","47ec8bc91ce1"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02":{"filed_from":"OR190","primary":["OR190",243,243,"ee80a424f084"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a4b5484f3093","value":"**R190-02 OPEN。证据键 C_ID 的用途把调用写为“三个参数”。** 实际语句的四个实参按序为 dev、&tf、(void *)id、SECTOR_SIZE。事实命令表和图边保留了原语句。范围问题出在该键的说明。它被 C01、C03 两行和 cmd.call_identify、cmd.resume_fields 两边使用。 [C_ID 的用途](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L257) · [原调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [命令行的键引用](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L741-L777) · [两条图边](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/facts-and-boundaries.yaml#L878-L885)"},"original_key":"R190-02 首笔实质诊断","within_original":[157,157],"navigation":["OR190",243,243,"ee80a424f084"],"original_ledger_d245":{"origin":["D245",154,154,"39ef2dd28130"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02","type":"dict","value_short12":"c06993d4d93b"},"predecessor_d246_diagnostic":{"origin":["D246",477,477,"4493fb88a5b9"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02","type":"dict","value_short12":"f42faa668705"},"predecessor_i246_current":["I246",309,309,"6d7d75a31e33"],"current_status":"维持已闭","original_members_key":"OR190/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02","D247_actual_consumption":[6624,6624,"39dece5df880","db2cb422437d"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03":{"filed_from":"OR190","primary":["OR190",247,247,"770699ad6b2a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fe19417099e1","value":"**R190-03 OPEN。索引的两项具名取数区间缺少所称数据。** 第一项在索引 L94–95 将“六件规格、独审核法和发表回读边界”一并指向合同 L259–270。该段含发表规定，独立截取后六个成品名命中 0/6，八案及逐边复核的专段在 L258，六件规格在 L247–256。第二项在索引 L322–323、L679 将“双图版本、三类区间与两条抽查边”指向证据 L300–314。该段确有区间和边，L307 指示去头部读版本。单独截取该段，四个图摘要命中 0/4。两组实测版本实际位于证据 L46–51、L70–75。 [合同取数登记](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L94-L95) · [260 号合同](https://github.com/08822407d/MyOS2/blob/ff3b64b53be0/agent-workspace/lead/MYOS2-LEAD-002/260-kernel-ata-sector-geometry-contract.md#L247-L258) · [双图取数登记](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L319-L325) · [索引正文入口](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/MANIFEST.md#L679) · [两图实际版本](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L46-L75) · [两边与区间](https://github.com/08822407d/MyOS2/blob/06c13a4e7176/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/evidence.md#L300-L314)"},"original_key":"R190-03 首笔实质诊断","within_original":[161,161],"navigation":["OR190",247,247,"770699ad6b2a"],"original_ledger_d245":{"origin":["D245",155,155,"7617782465e4"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03","type":"dict","value_short12":"1403b92153bc"},"predecessor_d246_diagnostic":{"origin":["D246",478,478,"0e53d47cbadf"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03","type":"dict","value_short12":"fcff2e44dc14"},"predecessor_i246_current":["I246",310,310,"602e75dd9c08"],"current_status":"维持已闭","original_members_key":"OR190/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03","D247_actual_consumption":[6625,6625,"c68a32534ac8","840c6a7594b0"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01":{"filed_from":"OR191","primary":["OR191",263,263,"a8f5ccd426d9"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a864426138f6","value":"**R191-01 OPEN。本批索引对双图版本的取数入口缺失版本行。** `MANIFEST.md` L184 的来源登记和 L743 的正文入口均将“双图实测版本、取数范围及示例边”指向 `evidence.md` L449–463。单独裁取该区间，范围和两条边可复得，两图四个版本摘要命中 0/4，两个字节数命中 0/2。YAML 的版本与字节数在证据 L265–269，DOT 在 L279–283。索引五件版本表中的实测数字正确。[索引来源登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L179-L184) · [索引正文入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L741-L743) · [入口所取内容](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463) · [两图的实际版本和字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L264-L291)"},"original_key":"R191-01 首笔实质诊断","within_original":[175,175],"navigation":["OR191",263,263,"a8f5ccd426d9"],"original_ledger_d245":{"origin":["D245",156,156,"addcac1b67d9"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01","type":"dict","value_short12":"f31c90102714"},"predecessor_d246_diagnostic":{"origin":["D246",479,479,"7f78229cb7d0"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01","type":"dict","value_short12":"a68aded9ef8c"},"predecessor_i246_current":["I246",311,311,"fd0d70d90c43"],"current_status":"维持已闭","original_members_key":"OR191/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01","D247_actual_consumption":[6626,6626,"fe361821aba7","8249fa093315"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02":{"filed_from":"OR191","primary":["OR191",267,267,"1408b3e48fef"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"18f53cb44832","value":"**R191-02 OPEN。本批事实件把七个不同源码区间的用途登记为同一组数据。** `facts-and-boundaries.yaml` L198–201、L261–262、L277 的七条 `uses.data` 均写“四实参、参数方向和命令重置前后固定文本”。逐段裁取，两个 core 区间含四实参调用，一个含重置返回后的三次写入。libata.h L587–613 提供命令结构字段声明，L1772–1788 给出重置体。blk_types.h L32–37 只有两个条件缺省宏。七处各自有所贡献，该用途说明无法指出每处实际消费的内容。四实参交叉核单和 R190-02 的原判闭条件均已通过。[core 的四条登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L195-L205) · [结构、重置及宏的三条登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L249-L278) · [实际命令字段声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) · [实际重置体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) · [实际条件宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37)"},"original_key":"R191-02 首笔实质诊断","within_original":[179,179],"navigation":["OR191",267,267,"1408b3e48fef"],"original_ledger_d245":{"origin":["D245",157,157,"7387acbb8180"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02","type":"dict","value_short12":"c514539cfe2c"},"predecessor_d246_diagnostic":{"origin":["D246",480,480,"b7af558c1382"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02","type":"dict","value_short12":"0e8eeb5209ec"},"predecessor_i246_current":["I246",312,312,"c22f18865d1c"],"current_status":"维持已闭","original_members_key":"OR191/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02","D247_actual_consumption":[6627,6627,"f4a473d9130a","c7f592e5ee27"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01":{"filed_from":"OR192","primary":["OR192",268,268,"aab82aa92b57"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"b35fbf3bf69d","value":"**R192-01 OPEN。索引把四条具体取数用途登记到单行标题、输入或部分计数。** 本席分别从 `input_versions.*.uses` 和索引 L1419–1423 表内尝试，只裁取所登记区间。四条在两个起点都能打开相应文件，取回内容如下。第五条 DOT 入口在 L203 命中第一个图节点，图版本和完整范围已在专节独立通过。[五件目录的链接文字与目标](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1416-L1423) · [每项用途的行段规则](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L261-L272)"},"original_key":"R192-01 首笔实质诊断","within_original":[181,181],"navigation":["OR192",268,268,"aab82aa92b57"],"original_ledger_d245":{"origin":["D245",158,158,"2946dc58b250"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01","type":"dict","value_short12":"62c41817eb91"},"predecessor_d246_diagnostic":{"origin":["D246",481,481,"b091b6487b6a"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01","type":"dict","value_short12":"b08bf499ab53"},"predecessor_i246_current":["I246",313,313,"f6774db5b1d1"],"current_status":"维持已闭","original_members_key":"OR192/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01","D247_actual_consumption":[6628,6628,"febef7ff8b96","c8a0b90c44a0"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02":{"filed_from":"OR192","primary":["OR192",279,279,"06f0c3cdbc7f"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"4a0ac3399636","value":"**R192-02 OPEN。作者的正文链接复核少计了证据 L1498 的第二个链接。** 作者冻结自检短摘要为 `cfa956678f68`，索引、主表、证据所报链接数为 83、67、159。本席以 markdown-it-py 3.0.0 的 CommonMark 模式解析三份成品去除元数据头后的完整正文，按链接出现次数重数，得 **83、67、160**。证据 L1498 可解析出三个目标，依次为 191 事实 L198、固定 core L110–117、192 事实 L938。中间标签含 `ap->qcmd[ATA_TAG_INTERNAL]`。按作者自检的方括号匹配式复算，该行只识别第一和第三个链接。中间目标在证据正文仅出现一次，在证据来源登记中另有记录。本席已独立核回这个有效链接和源码内容，R191-02 的七项技术核单全部通过。[原始三链接行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1498) · [漏计链接实际打开的源窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) · [该行对应的七项核单](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L937-L944) · [正文链接逐项复核要求](https://github.com/08822407d/MyOS2/blob/5390b44ae1b7/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L272)"},"original_key":"R192-02 首笔实质诊断","within_original":[192,192],"navigation":["OR192",279,279,"06f0c3cdbc7f"],"original_ledger_d245":{"origin":["D245",159,159,"84f8528cec7b"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02","type":"dict","value_short12":"345ac256b1d6"},"predecessor_d246_diagnostic":{"origin":["D246",482,482,"1507bb9f056f"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02","type":"dict","value_short12":"8b1a0ab649da"},"predecessor_i246_current":["I246",314,314,"40a71c96e994"],"current_status":"维持已闭","original_members_key":"OR192/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02","D247_actual_consumption":[6629,6629,"0c16a1aac084","c396ce3417a0"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01":{"filed_from":"OR193","primary":["OR193",264,264,"6eddc732473b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"22d7cbf8cfeb","value":"**R193-01 OPEN。** 全 ID 为 CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01。两图的 CAPACITY 键和证据的低阈值样例都把“选 W100–W103 或 W60–W61 容量路径”列为固定源用途。事实件 L117、469，DOT L64、96，证据件 L250、438，六处指向同一 core L66–73。原窗能复得 LBA48 分支选择 ata_id_u64 与 ATA_ID_LBA_CAPACITY_2，另一支选择 ata_id_u32 与 ATA_ID_LBA_CAPACITY。它把起点写成枚举名，偏移在两个宏的定义中。DOT 和证据件各自登记的 ata.h 区间均未包含两个枚举值和取字宏。事实件另有正确的字段来源，六处 CAPACITY 用途仍各自只给 core 一窗。[事实件 CAPACITY 键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/facts-and-boundaries.yaml#L469) · [DOT 的 CAPACITY 键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/kernel-ata-flush-capability-paths.dot#L96) · [证据的图键来源](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L250) · [低阈值样例的有序键](https://github.com/08822407d/MyOS2/blob/6d5a42f56122/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/evidence.md#L437-L438) · [分支实际可取的两个符号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73)"},"original_key":"R193-01 首笔实质诊断","within_original":[179,179],"navigation":["OR193",264,264,"6eddc732473b"],"original_ledger_d245":{"origin":["D245",160,160,"a709e8f16bf6"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01","type":"dict","value_short12":"47445fa6e0da"},"predecessor_d246_diagnostic":{"origin":["D246",483,483,"3bf631aaf16a"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01","type":"dict","value_short12":"3ece1af56da9"},"predecessor_i246_current":["I246",315,315,"98d990d57637"],"current_status":"维持已闭","original_members_key":"OR193/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01","D247_actual_consumption":[6630,6630,"2bc3b04b44dd","41cc9e53bd5a"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01":{"filed_from":"OR194","primary":["OR194",255,255,"0aceca4ee197"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"2f30a8dee6d9","value":"**R194-01 OPEN。** 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01。194 证据头 input_versions.C.uses 的 L90–94 另列一项现行用途，原话为“LBA 下按 LBA48 条件选 W100–W103 或 W60–W61 容量路径”。该项只有行段、用途和 URL，指向 core L66–73。此窗给出 LBA 守卫、两种取字宏及枚举名。起点 60 和 100 来自 ata.h 的两个枚举行，偏移来自两个宏定义。证据正文的两条指定补正均已具备这些来源。头部这条新增的现行用途仍将具体字号单独归给 core，与同头 L73–78 的符号层登记可分别定位。[194 活动来源表的两条容量用途](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L72-L94) · [固定 core 的实际分支与符号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [正确的两处证据正文登记](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/evidence.md#L1194-L1198)"},"original_key":"R194-01 首笔实质诊断","within_original":[170,170],"navigation":["OR194",255,255,"0aceca4ee197"],"original_ledger_d245":{"origin":["D245",161,161,"5c58c53c6f1f"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01","type":"dict","value_short12":"9492ae7f353a"},"predecessor_d246_diagnostic":{"origin":["D246",484,484,"40e8ee9ba92e"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01","type":"dict","value_short12":"61d281f54eb7"},"predecessor_i246_current":["I246",316,316,"255100d53eef"],"current_status":"维持已闭","original_members_key":"OR194/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01","D247_actual_consumption":[6631,6631,"89f565f39a38","b58f9db743b4"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02":{"filed_from":"OR194","primary":["OR194",259,259,"ae2d3adaa11c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"9caeb02f111d","value":"**R194-02 OPEN。** 完整 ID 为 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02。264 L638 要求“事实件和主表保留三组实测合计及各自的来源行”。主表“计数来源”三格及其头部登记分别指向事实件 L463、464、465。三个目标行各含已算出的八个整数。A、B 的八行普通值分别位于事实件 L432–439、443–450，主表的 62 个正文链接及其头部用途都未指到这两组明细。最终八行可以由主表 L585–592 的逐案链接取得。索引另有两路明细入口。本席从三份各自的逐案行重数均与两个文件中的三组汇总相合。[合同对来源行的要求](https://github.com/08822407d/MyOS2/blob/9fd9d54f51f3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L638) · [主表头部的三格来源登记](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L523-L536) · [主表三格实际链接](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/kernel-ata-protocol-classification.md#L599-L603) · [链接实际取得的三行汇总](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/facts-and-boundaries.yaml#L461-L465) · [索引另列的两路明细](https://github.com/08822407d/MyOS2/blob/1c334a46913b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/MANIFEST.md#L1292)"},"original_key":"R194-02 首笔实质诊断","within_original":[174,174],"navigation":["OR194",259,259,"ae2d3adaa11c"],"original_ledger_d245":{"origin":["D245",162,162,"335c2087865b"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02","type":"dict","value_short12":"81f0da406b5c"},"predecessor_d246_diagnostic":{"origin":["D246",485,485,"f0ddb12ffacf"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02","type":"dict","value_short12":"d3d154398009"},"predecessor_i246_current":["I246",317,317,"e7ae69aeb7a7"],"current_status":"维持已闭","original_members_key":"OR194/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02","D247_actual_consumption":[6632,6632,"7c3a2afda2df","38e05071ddbf"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01":{"filed_from":"OR195","primary":["OR195",294,294,"c619a0a8b31a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"7d58e877210f","value":"**CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 OPEN。** 五件内共有 14 处活动来源登记把具体字号归给只含符号的函数行段。`OR` 的六处登记均声明 W119、W120，自己的链接止于 `ata.h` L749–751，可读到 `ATA_ID_COMMAND_SET_3`、`ATA_ID_COMMAND_SET_4`、掩码、次序与命中返回。其余八处为四个文件各自的 `supported_definition`、`enabled_definition`，两类分别承诺 W119、W120，链接到 L756–760、L762–766。这些函数行段直接给出具名索引和第 6 位表达式。字号 119、120 的直接赋值在 L86、87。这 14 处登记各给一个函数行段，对应枚举在同件其他键中另列。两图边上按合同组合的有序键和其他位置已有的枚举登记可分别核回。[按条登记与重复用途要求](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1252-L1254) · [图键各自能取的数据](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226) · [字号直接赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L86-L87) · [原 OR 窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L749-L751) · [原支持与启用定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L756-L766)"},"original_key":"R195-01 首笔实质诊断","within_original":[208,208],"navigation":["OR195",183,183,"971a9920fc0a"],"original_ledger_d245":{"origin":["D245",163,163,"8d95b206c9d0"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01","type":"dict","value_short12":"0cbe77005675"},"predecessor_d246_diagnostic":{"origin":["D246",486,486,"375d9db22c5b"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01","type":"dict","value_short12":"98633cb148bd"},"predecessor_i246_current":["I246",318,318,"9e062faace2e"],"current_status":"维持已闭","original_members_key":"OR195/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01","D247_actual_consumption":[6633,6633,"cae16b263cfd","e338b9fe4472"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02":{"filed_from":"OR195","primary":["OR195",306,306,"4eea4d1e264f"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"5faf5d6c5998","value":"**CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 OPEN。** 事实件 L64 的 `source_uses.graph_fields.data` 写“七节点、六个端点及每条边的完整键顺序”。所引合同给出六条有向边。逐边各取 source、target，合计十二次端点出现，去重后有七个节点。仅对 target 去重时得到六个目标节点，四个终止节点另由 kind 确认。L64 将计数对象统称为“端点”。图结构及两份图的字段本身已经相合。判闭时从原行、合同边表和两份图重取六个有序端点对，核补正用语是否准确说明所计集合。[需补正的原用途](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L64) · [合同的六个有序端点对](https://github.com/08822407d/MyOS2/blob/8ee2bf4e7572/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1226-L1235) · [事实图端点与节点种类](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/facts-and-boundaries.yaml#L172-L185) · [DOT 端点与节点种类](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities-paths.dot#L78-L92)"},"original_key":"R195-02 首笔实质诊断","within_original":[220,220],"navigation":["OR195",184,184,"f0b8c80d40de"],"original_ledger_d245":{"origin":["D245",164,164,"c2376ab4df62"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02","type":"dict","value_short12":"446dd289a229"},"predecessor_d246_diagnostic":{"origin":["D246",487,487,"318745b2611b"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02","type":"dict","value_short12":"792f0dfeb8e3"},"predecessor_i246_current":["I246",319,319,"24bebca1ca6b"],"current_status":"维持已闭","original_members_key":"OR195/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02","D247_actual_consumption":[6634,6634,"debaddc9c4b7","cdfbb151e601"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01":{"filed_from":"OR196","primary":["OR196",289,289,"7a151b149eee"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"b8265c1c9ca3","value":"**CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 OPEN。** 索引 L41–55、延期件 L33 和证据件 L34 共 17 笔规范版本登记把 `identity_lines` 指向原件 L1。其中 14 次得到 YAML 起始行 `---`，3 次得到文档标题。这些规范的原字节给出了制作人、起草人、对话名或其已知状态。266 要求登记实际消费来源的署名与实例行。17 笔版本摘要和范围摘要都可重得，登记的身份行未覆盖这些原有字段。 [来源署名与行段要求](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L498) · [索引的 15 笔](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/MANIFEST.md#L41-L55) · [延期件的 P04](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L33) · [证据件的 P03](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/evidence.md#L34)"},"original_key":"R196-01 首笔实质诊断","within_original":[202,202],"navigation":["OR196",182,182,"81608a1affa2"],"original_ledger_d245":{"origin":["D245",165,165,"c2e1d23bbbb6"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01","type":"dict","value_short12":"2ef48dd85876"},"predecessor_d246_diagnostic":{"origin":["D246",488,488,"092f1c95c0f5"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01","type":"dict","value_short12":"cc63244401c2"},"predecessor_i246_current":["I246",320,320,"d163ef3c9775"],"current_status":"维持已闭","original_members_key":"OR196/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01","D247_actual_consumption":[6635,6635,"d95120d7ad9e","39c237df8e01"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02":{"filed_from":"OR196","primary":["OR196",313,313,"5f0f6d86a26b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"0d307d4795ba","value":"**CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 OPEN。** 延期件 L57 的 `adopted_closures.data` 把两个带 `CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::` 前缀的全 ID 归到 195 裁定 L67–69。该窗实际是 `closed_items`、`R194-01`、`R194-02` 三行。两个带完整前缀的签闭分别在同一文件 L282、284。延期件 L61、62 及 L123、124 已保存两条签闭的其他有效入口。判闭时从 L57 的独立补正核回短号列表，再逐条取实际全 ID 与签闭原行，检查这笔用途和其全部直接来源相符。 [当前登记和两笔具名原件入口](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L57-L62) · [两条已闭历史项](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml#L123-L124) · [采纳短号原文](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L67-L69) · [两条完整 ID 和签闭](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md#L282-L284)"},"original_key":"R196-02 首笔实质诊断","within_original":[226,226],"navigation":["OR196",183,183,"724e06683400"],"original_ledger_d245":{"origin":["D245",166,166,"76dc24435d99"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02","type":"dict","value_short12":"a695fa8ded03"},"predecessor_d246_diagnostic":{"origin":["D246",489,489,"d86910ec3b82"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02","type":"dict","value_short12":"3ca0a1dc1ed6"},"predecessor_i246_current":["I246",321,321,"de2f1d53c939"],"current_status":"维持已闭","original_members_key":"OR196/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02","D247_actual_consumption":[6636,6636,"3d2256f11ab0","6312c48f3c53"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03":{"filed_from":"OR196","primary":["OR196",315,315,"8534fba0b001"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"16612d574478","value":"**CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 OPEN。** 主表 L182 的 `body_108.data` 同时声称旧范围指向函数以及“具体字号由新登记在同笔补齐”。唯一目标是 195 主表 L68–73，给出旧 OR、支持与启用三笔及各自的函数窗。196 新补正位于本主表 L184–186，正文 L272 已指向其记录名。新补正的实质已通过 R195-01 验收。判闭时从 L182 这笔用途复取旧登记及其实际字段，凡该笔同时承诺新补正，还须由本笔得到三条新登记和所用枚举。也可把旧用途限定于原窗，并将新补正的用途明确登记在其直接来源上。 [当前用途和三笔新补正](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L182-L186) · [本件补正说明](https://github.com/08822407d/MyOS2/blob/c1f4a50dcee0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/kernel-ata-sata-feature-validity.md#L270-L272) · [唯一目标的三条旧登记](https://github.com/08822407d/MyOS2/blob/5609a30d6b6b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/kernel-ata-diagnostic-capabilities.md#L68-L73) · [每处所称数据和直接来源](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L498-L500)"},"original_key":"R196-03 首笔实质诊断","within_original":[228,228],"navigation":["OR196",184,184,"dfef80870240"],"original_ledger_d245":{"origin":["D245",167,167,"34c6542aa431"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03","type":"dict","value_short12":"d68d126f1a3e"},"predecessor_d246_diagnostic":{"origin":["D246",490,490,"50fc16bd99e1"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03","type":"dict","value_short12":"df8bacc4cd78"},"predecessor_i246_current":["I246",322,322,"1167f31fed04"],"current_status":"维持已闭","original_members_key":"OR196/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03","D247_actual_consumption":[6637,6637,"f81f3f379ff3","d9092cf0c2c7"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01":{"filed_from":"OR197","primary":["OR197",228,228,"b02dc2a4692c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"f966243af2b1","value":"**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 OPEN。六件的阶段和发表实例。** 六件各自的 author_scope 写入 phase=2，唯一取数窗为 267 L441–456，其中规定六件分工。author_boundary 写入发表人实例，取数窗 L464–466 载有 X15 和阶段要求。实际阶段在 267 L19，发表人全名与 UUID 的绑定在 L14–16。逐件两笔原行为索引 60/61、主表 37/38、事实 33/34、DOT 35/36、延期 32/33、证据 36/37。判闭须从这 12 笔各复得所称字段及其原值，同时保留原窗所支持的职责和运行边界。 [索引](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L60-L61) · [主表](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities.md#L37-L38) · [事实](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L33-L34) · [DOT](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/kernel-ata-sct-capabilities-paths.dot#L35-L36) · [延期](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L32-L33) · [证据](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L36-L37) · [发表身份及阶段原字段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L14-L19)"},"original_key":"R197-01 首笔实质诊断","within_original":[138,138],"navigation":["OR197",173,173,"623074807bc2"],"original_ledger_d245":{"origin":["D245",168,168,"ec738bd6327c"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01","type":"dict","value_short12":"1e6fd5305440"},"predecessor_d246_diagnostic":{"origin":["D246",491,491,"92939683a981"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01","type":"dict","value_short12":"34dfa186f75e"},"predecessor_i246_current":["I246",323,323,"02f96d649245"],"current_status":"维持已闭","original_members_key":"OR197/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01","D247_actual_consumption":[6638,6638,"c8e190400795","94febcf0b3ac"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02":{"filed_from":"OR197","primary":["OR197",230,230,"9828cfdc55eb"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"abca5e1d6d4c","value":"**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 OPEN。索引三笔历史状态的直接出处。** 索引 L63 的 actual_contract 写入 D00 三个短号，所指合同 L330–342 概括了三项补正，实际短号表在合同 L84–87。L64 的 prior_adoption 同时写入 196 作者和独审 P6，所指采纳段 L78–86 给出独审数。作者和独审两项分别在同一发表件 L60、61。L68 的 actual_checkpoint 登记 RELEASED_AND_READ_BACK、1/5，而检查点 L76–96 在发令前记载计数条件，原头 L74 标记当时主线 G04 待办。本人另从第 196 批实际 G04 及四 ref、对象回读核得 20:10:01 通过。判闭须从三笔分别复取短号原表、两席 P6、发表时点与完成回读时点的各自证据。 [索引三笔](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L63-L68) · [正式 D00 三个短号](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L84-L87) · [两席原始 P6](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L60-L61) · [所引采纳段](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md#L78-L86) · [发表状态和当时的计数条件](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sata-feature-validity196-reviewed-ata-sct-capabilities197.md#L73-L100) · [267 正式发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7698282868)"},"original_key":"R197-02 首笔实质诊断","within_original":[140,140],"navigation":["OR197",174,174,"b2122e97c176"],"original_ledger_d245":{"origin":["D245",169,169,"a7d96053821f"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02","type":"dict","value_short12":"f2109658bc85"},"predecessor_d246_diagnostic":{"origin":["D246",492,492,"b537a3898a95"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02","type":"dict","value_short12":"d728385c655b"},"predecessor_i246_current":["I246",324,324,"257b212435b9"],"current_status":"维持已闭","original_members_key":"OR197/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02","D247_actual_consumption":[6639,6639,"ca63cfb05517","4ce5fe371e11"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03":{"filed_from":"OR197","primary":["OR197",232,232,"4e27f3507e26"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"840c4ee0729e","value":"**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 OPEN。两笔本轮 P6 实测值的出处。** 索引 P03_P6 与证据件 measured_P6 的 data 均填入 5/5/0，两笔各自唯一目标为协议 L55–65。该窗给出 n、m、k 的模板及等式。本批的 5 个标签和逐字引文在证据件正文，本人的复数为 5/5/0。判闭须在两笔分别给出规约和本轮冻结取数，或把仅引用规约的 data 限定为规则，再独立重数标签、引文与降级数。 [索引 P03_P6](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L73) · [证据 measured_P6](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L77) · [协议的原模板](https://github.com/08822407d/MyOS2/blob/caebeb9420c1/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) · [冻结索引实测字段](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L214) · [五个标签与引文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L193-L241)"},"original_key":"R197-03 首笔实质诊断","within_original":[142,142],"navigation":["OR197",175,175,"b720cd1fc66c"],"original_ledger_d245":{"origin":["D245",170,170,"2122c5ee5f7b"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03","type":"dict","value_short12":"d92ce161ee61"},"predecessor_d246_diagnostic":{"origin":["D246",493,493,"a449ef7d0afc"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03","type":"dict","value_short12":"82ca57c3e74c"},"predecessor_i246_current":["I246",325,325,"a30ee6b37563"],"current_status":"维持已闭","original_members_key":"OR197/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03","D247_actual_consumption":[6640,6640,"f78faa7752c4","65ac8f4d7dbe"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04":{"filed_from":"OR197","primary":["OR197",234,234,"446f578ce899"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"c14ccf97a71d","value":"**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 OPEN。索引第 11 次正文链接缺少双图取数。** 索引 L376 的标签为“五个源码短窗及独立图取数”，L256 将该次链接绑定 formal_sources，目标为证据 L125–130。此窗有五个引文登记。YAML 与 DOT 的 20 笔实际样例在证据 L122–124，正文在 L247–279。L380 再次引用相同 URL，标签为“五个实际短窗”。判闭须在第 11 次正文链接所处位置复得标签承诺的两类记录，并分别核两次标签、物理行和去向。 [索引正文的两次使用](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L374-L380) · [两次登记](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/MANIFEST.md#L256-L259) · [两种数据的原行](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L122-L130) · [两图样例正文](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/evidence.md#L247-L279)"},"original_key":"R197-04 首笔实质诊断","within_original":[144,144],"navigation":["OR197",176,176,"b9fdddd9c64a"],"original_ledger_d245":{"origin":["D245",171,171,"58fffd311451"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04","type":"dict","value_short12":"efe1d624a32d"},"predecessor_d246_diagnostic":{"origin":["D246",494,494,"ec59fea69375"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04","type":"dict","value_short12":"1e5bc75918cc"},"predecessor_i246_current":["I246",326,326,"ea655a30e413"],"current_status":"维持已闭","original_members_key":"OR197/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04","D247_actual_consumption":[6641,6641,"676a4feb44aa","0456b7e5be78"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05":{"filed_from":"OR197","primary":["OR197",236,236,"e3d3042929af"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"e903aacea97d","value":"**CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 OPEN。U197-01 的题域、已知结果和重开条件。** 延期件 L252 的 premises 保存 256 个无符号 16 位字、W206 可变、其余 255 字为零，known 记录五个定义的两路全域映射。这一笔的 source_use 指到 L40 的 new_gap_contract，再到 267 L342。该窗支持技术项 ID 与重开条件。题域在合同 L392，实际映射见事实件的定义、全域统计和 32 类明细。判闭须从 L252 的独立入口分别取得 premises、known 和 reopen_when 的直接依据，并保留技术项原 ID、待证状态及重开权限要求。 [技术待证原笔](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L251-L252) · [已有题域及缺口的用途](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L34-L40) · [技术项及重开条件](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L342) · [实际题域](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L392) · [两路定义与汇总](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L79-L86) · [32 个类别](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/facts-and-boundaries.yaml#L110-L142)"},"original_key":"R197-05 首笔实质诊断","within_original":[146,146],"navigation":["OR197",177,177,"7482f4b70f07"],"original_ledger_d245":{"origin":["D245",172,172,"04ae6ed39aca"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05","type":"dict","value_short12":"a7273a47d292"},"predecessor_d246_diagnostic":{"origin":["D246",495,495,"4e1c3e470f3e"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05","type":"dict","value_short12":"3abb6ee90177"},"predecessor_i246_current":["I246",327,327,"c52f04b79657"],"current_status":"维持已闭","original_members_key":"OR197/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05","D247_actual_consumption":[6642,6642,"3ced529d1efe","e202b8464eb5"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01":{"filed_from":"OR198","primary":["OR198",266,266,"5fc3247752f4"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"8c29104f70cb","value":"**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 OPEN。主表首段的类型与逐位实数出处。** 主表 L349 的第 1 个链接“定型与全域实数”仅到事实件 L432。该行确有每路 256、768 项比较、五类与两路各 1,024 对，未列三列 C 类型或逐位变化数。段内还给出了掩码受 bit 0/3/5/7 影响和就绪 128 对／其余每位 1 对。判闭时从这一次使用分别取回三列类型、全域实数和两路逐位变化／FF 明细，或将其可见标签和文案准确收窄并给其余字段各自的直接出处。[主表原用途及其唯一目标](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md#L349) · [原目标整行](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L432) · [返回列与原签名键](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L252-L261) · [逐位实数](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L454-L462)"},"original_key":"R198-01 首笔实质诊断","within_original":[175,175],"navigation":["OR198",136,136,"83739dedeebe"],"original_ledger_d245":{"origin":["D245",173,173,"aa53cf386dfd"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01","type":"dict","value_short12":"72313de4e980"},"predecessor_d246_diagnostic":{"origin":["D246",496,496,"47927ff1c7f3"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01","type":"dict","value_short12":"7d2b12b83d78"},"predecessor_i246_current":["I246",328,328,"ed06068fbd80"],"current_status":"维持已闭","original_members_key":"OR198/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01","D247_actual_consumption":[6643,6643,"1b37499ea962","c5463f5d565f"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02":{"filed_from":"OR198","primary":["OR198",268,268,"556d6ecfc2ee"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a43c6ec8b731","value":"**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 OPEN。事实件 B 路五个分区的源码依据。** B_FF、B_BUSY、B_DRQ、B_DEV、B_ZERO 的三列实值复算正确。L398–407 的 basis 给三行签名、状态位、三个错误常量、正值 ENODEV 以及与 FF 的比较。依这九键无法取到主掩码优先顺序、包装的零值替换和保留、就绪返回的 1、0 及负号。例如 ND 提供 19，R_ff 提供相等判断，负值来自 libata.h L1822。判闭须从 B 路本处的键独立复得五分区的分支和三个带类型结果，保留 B 按位向量自身求值。[五分区原值及九个依据键](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L351-L408) · [本件已经登记的完整定义与明细键](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L42-L74) · [两种掩码的返回次序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1796-L1810) · [就绪实际返回行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1816-L1825)"},"original_key":"R198-02 首笔实质诊断","within_original":[177,177],"navigation":["OR198",137,137,"d97c7b88bea0"],"original_ledger_d245":{"origin":["D245",174,174,"5ccc2b6f72d0"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02","type":"dict","value_short12":"e04fc8a47255"},"predecessor_d246_diagnostic":{"origin":["D246",497,497,"82848616693b"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02","type":"dict","value_short12":"55f13f49ef9f"},"predecessor_i246_current":["I246",329,329,"0be71340d35c"],"current_status":"维持已闭","original_members_key":"OR198/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02","D247_actual_consumption":[6644,6644,"6ea603fb7769","c9e5fe2ad687"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03":{"filed_from":"OR198","primary":["OR198",270,270,"962c9803f48a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"7bbfc0807bd5","value":"**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 OPEN。索引所报 197 回读完成时点和计数。** 索引 L347–357 报 21:04:17、RELEASED_AND_READ_BACK、完成 2 和 X15 累计 7，L2192 重述 2/5 与 7。其固定检查点 L77 是发表时 PENDING_POST_PUBLICATION，L103 写经 G04 后计 2/5。所引发令实际在 21:03:41。独立回读后确认这四个完成值均正确。判闭时从同一笔追到发表原件与独立的完成凭据，分别核同一提交、发令、实际 G04 时间、接续状态、窗口计数及 X15 累计。窗口内 〔受限原值见原键与短签〕state.json 的短摘要 da21969c3d48，safe-point-after-197.json 的短摘要 2f192cc2c9a1。[索引四个完成字段](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L347-L357) · [正文原用途](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/MANIFEST.md#L2192) · [发表时状态](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L77) · [条件式计数](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-14-ata-sct-capabilities197-reviewed-ata-status-returns198.md#L103) · [197 裁定与 268 发令](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7699804926)"},"original_key":"R198-03 首笔实质诊断","within_original":[179,179],"navigation":["OR198",138,138,"c0a61107992b"],"original_ledger_d245":{"origin":["D245",175,175,"180e265be634"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03","type":"dict","value_short12":"bbb8f2cbd724"},"predecessor_d246_diagnostic":{"origin":["D246",498,498,"eb5e1a3112ea"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03","type":"dict","value_short12":"92d11ce8af99"},"predecessor_i246_current":["I246",330,330,"d8748ae7129c"],"current_status":"维持已闭","original_members_key":"OR198/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03","D247_actual_consumption":[6645,6645,"a97297a17055","131c89b3a99f"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04":{"filed_from":"OR198","primary":["OR198",272,272,"368d6258130e"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"bd88b0dc2ebf","value":"**CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 OPEN。四件对 libata.h 的原署登记。** 主表 L31、事实 L30、DOT L32、证据 L31 的 LIB 登记各给出正确的文件、提交、Blob、行数和摘要，身份说明均只写固定源码与符号。该源码 L3–4 明列 2003–2005 年 Red Hat, Inc. 与 Jeff Garzik 两行文件版权。268 的逐件来源条款承接了 267 对有署名原件的字段和物理行要求。判闭时从四件各自的 LIB 使用记录复得同一文件的这两行，并以文件版权标注其性质。[主表 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns.md#L31) · [事实件 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/facts-and-boundaries.yaml#L30) · [DOT 的 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/kernel-ata-status-returns-paths.dot#L32) · [证据件 LIB](https://github.com/08822407d/MyOS2/blob/b726e21576be/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/evidence.md#L31) · [源文件版权原行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L3-L4) · [本批逐件来源规定](https://github.com/08822407d/MyOS2/blob/dcf12cf07ceb/agent-workspace/lead/MYOS2-LEAD-002/268-kernel-ata-status-returns-contract.md#L322) · [署名字段和源码定位规定](https://github.com/08822407d/MyOS2/blob/5b549d906a7a/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L454)"},"original_key":"R198-04 首笔实质诊断","within_original":[181,181],"navigation":["OR198",139,139,"c5f4dd7473aa"],"original_ledger_d245":{"origin":["D245",176,176,"11d6a28d3899"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04","type":"dict","value_short12":"2e823e8b020a"},"predecessor_d246_diagnostic":{"origin":["D246",499,499,"e10f4a769623"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04","type":"dict","value_short12":"0c7e19d7839d"},"predecessor_i246_current":["I246",331,331,"a7315a694aa1"],"current_status":"维持已闭","original_members_key":"OR198/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04","D247_actual_consumption":[6646,6646,"1b6880112214","e3eaa04f3020"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01":{"filed_from":"OR199","primary":["OR199",251,251,"19fc0df4c88a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"67d7fb8adff5","value":"**CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 OPEN。六件的两种 master 来源。** 六件的 phase_and_pin 分别位于索引 L94、主表 L54、事实 L52、DOT L51、延期 L47、证据 L51，均把“历史、实时 master 辨别”登记到 269 L19–23。五行实际给出阶段、time、设计基线及执行父。历史 e8e60cd19540 和实时 265f8a5a04cd 在 L24、25，两行短摘要为 458dad4874a8。判闭要求从六处各自按公开用途取回相应的固定行，准确区分两种 master 的身份与 time 来源。[199 索引 L94](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L94) [199 主表 L54](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings.md#L54) [199 事实 L52](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/facts-and-boundaries.yaml#L52) [199 DOT L51](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings-paths.dot#L51) [199 延期账 L47](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L47) [199 证据 L51](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/evidence.md#L51) [269 合同 L19–25](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/269-kernel-ata-cache-settings-contract.md#L19-L25)"},"original_key":"R199-01 首笔实质诊断","within_original":[160,160],"navigation":["OR199",136,136,"c64913321c1e"],"original_ledger_d245":{"origin":["D245",177,177,"e65dfcc260f5"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01","type":"dict","value_short12":"0b65b2132497"},"predecessor_d246_diagnostic":{"origin":["D246",500,500,"4e3dad10c6e9"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01","type":"dict","value_short12":"254d50e758bb"},"predecessor_i246_current":["I246",332,332,"f53edddc919a"],"current_status":"维持已闭","original_members_key":"OR199/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01","D247_actual_consumption":[6647,6647,"fdb2261f8a2d","a250f2d6aa15"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02":{"filed_from":"OR199","primary":["OR199",253,253,"4bedbf211227"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"cacd8c40924d","value":"**CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 OPEN。索引的合同授权窗与条件式累计。** 索引 L147 的 C269_RELEASE_IDENTITY 登记授权窗，所引 269 L7–34 结在 authorized_window 字段名，五个成员在 L35–39。L148 的 C269_DESIGN_COUNTS 登记“设计时进度及条件式 X15 累计”，所引 L37–47 可得冻结时 2/5、X15=7，条件式的 X15=8 和 10 在 L48–49。判闭要求从两个原键分别取到承诺的成员和条件数，保留各数适用的时点。[199 索引 L147–148](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L147-L148) [269 合同 L33–49](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/269-kernel-ata-cache-settings-contract.md#L33-L49)"},"original_key":"R199-02 首笔实质诊断","within_original":[162,162],"navigation":["OR199",137,137,"22e368408737"],"original_ledger_d245":{"origin":["D245",178,178,"230fd7c260f9"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02","type":"dict","value_short12":"602e3ce7d225"},"predecessor_d246_diagnostic":{"origin":["D246",501,501,"d25d69e789b9"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02","type":"dict","value_short12":"f521ef73390a"},"predecessor_i246_current":["I246",333,333,"a2551e6e9c04"],"current_status":"维持已闭","original_members_key":"OR199/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02","D247_actual_consumption":[6648,6648,"39a3ea4fcc16","ccd75d3fffc0"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03":{"filed_from":"OR199","primary":["OR199",255,255,"d36c5c539f34"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"c8f4a6f43d20","value":"**CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 OPEN。索引首次 G00 的四树、PR 状态与三个标记。** L238 及 L280–292 给四个树短号、PR16 Ready / PR17 Draft、本人交付零次与两个既有标记各一次。L145、146 登记的 G00 摘要 L10–64、164–184 给两 PR 分页指纹、累计正负计数、工作树名和锁。本人从四个固定提交的 tree 字段复得 21672e922b82、5cb301371742、fa8d26ffa2cf、6573fbc8756d。首次 G00 两份 pull.json 的 L15、350 给出 open 及 false/true，文件短摘要各为 79f409020372、a52de503de32。标记账 marker-ledger.json 短摘要 6b7445d79fb7，L365、378 把两个正项绑定到评论 7701811396，L848 为旧负项。本人对首次 PR17 的 399 条顶评原文精确重数，得 1、1、0。判闭要求分别从这次 G00 的使用处复得四个提交与树、两个 PR 状态和三个指定标记命中数，并指出对应快照及字段。[199 索引 L144–148](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L144-L148) [199 索引 L177–180](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L177-L180) [199 索引 L238](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L238) [199 索引 L276–292](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L276-L292) [两个正标记的原评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7701811396)"},"original_key":"R199-03 首笔实质诊断","within_original":[164,164],"navigation":["OR199",138,138,"4343548b2427"],"original_ledger_d245":{"origin":["D245",179,179,"19138e0eea51"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03","type":"dict","value_short12":"3670e1cdeada"},"predecessor_d246_diagnostic":{"origin":["D246",502,502,"55a99b90b3b9"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03","type":"dict","value_short12":"8fc1ee057612"},"predecessor_i246_current":["I246",334,334,"565db1e50361"],"current_status":"维持已闭","original_members_key":"OR199/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03","D247_actual_consumption":[6649,6649,"932805ed49d4","ba350c831496"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04":{"filed_from":"OR199","primary":["OR199",257,257,"4a9f6234642b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"896e730f2850","value":"**CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 OPEN。索引的延期明细及两图取数。** 索引 L274 第 14 个可见链接“逐条延期与实际账组”经 L172 的 CURRENT_LEDGER 直达延期件 L67。该行仅列三个时点的合计，93 个带全 ID 的记录在 L73–170 各组。索引 L246 还报两图各 30 笔。其四个指向证据件的登记为三个 P6 代码窗及文件首行导航。两组各 30 笔的实际取数在证据 L170–199、210–239。判闭时以原标签和字段为入口，分别复得所称账组与逐条记录，以及每张图 2×15 笔的独立实数。标签可按它实际覆盖的内容收窄。[199 索引 L172](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L172) [199 索引 L246–252](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L246-L252) [199 索引 L274](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L274) [199 延期账 L67–74](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L67-L74) [199 延期账 L109–121](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L109-L121) [199 延期账 L169–170](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L169-L170) [199 证据 L170–199](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/evidence.md#L170-L199) [199 证据 L210–239](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/evidence.md#L210-L239)"},"original_key":"R199-04 首笔实质诊断","within_original":[166,166],"navigation":["OR199",139,139,"a1d130891aca"],"original_ledger_d245":{"origin":["D245",180,180,"4f0f60a30242"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04","type":"dict","value_short12":"0680cb422c5a"},"predecessor_d246_diagnostic":{"origin":["D246",503,503,"eb9a73183758"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04","type":"dict","value_short12":"39212e32a05f"},"predecessor_i246_current":["I246",335,335,"ab9f2a691b3f"],"current_status":"维持已闭","original_members_key":"OR199/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04","D247_actual_consumption":[6650,6650,"3e2e2060fbe7","184912c831ee"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05":{"filed_from":"OR199","primary":["OR199",259,259,"c384d04ec58e"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"d3dea25b51da","value":"**CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 OPEN。主表和延期件消费同批成品的版本与物理行。** 主表 L150–155 的六个 RESULT 键和延期 L60–66 的七个 U199 键均读取本批事实件。各键给相对文件、行段和行段摘要，两件各自的版本登记均缺这份事实件的成品记录。重取同批事实件为 Blob c0d6a4862263、SHA-256 短 12 为 970ab5dea301，331,251 字节、808 LF。延期 L116–119 的七笔当批补正入口还有两笔仅写文件名和字段名，分别是 R198-03 的索引 R198_03 和 R198-04 的证据 R198_04。实物为索引 L239、证据 L107，原行摘要分别为 7b66ad02d52b、49d6b61f5ec1。判闭要求从主表、延期件分别复得所用事实成品的版本、原署与十三处实际字段，再从七笔补正各自定位实际成品原行，保留已核的四项 R198 签闭。[199 主表 L37–53](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings.md#L37-L53) [199 主表 L150–155](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/kernel-ata-cache-settings.md#L150-L155) [199 延期账 L36–46](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L36-L46) [199 延期账 L60–66](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L60-L66) [199 延期账 L116–119](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml#L116-L119) [199 索引 L239](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/MANIFEST.md#L239) [199 证据 L107](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/evidence.md#L107) [199 事实 L7–15](https://github.com/08822407d/MyOS2/blob/e0e958f2f59d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/facts-and-boundaries.yaml#L7-L15) [269 合同 L282–295](https://github.com/08822407d/MyOS2/blob/5777d7682374/agent-workspace/lead/MYOS2-LEAD-002/269-kernel-ata-cache-settings-contract.md#L282-L295)"},"original_key":"R199-05 首笔实质诊断","within_original":[168,168],"navigation":["OR199",140,140,"7fd6ba58db07"],"original_ledger_d245":{"origin":["D245",181,181,"1f4ff153f42a"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05","type":"dict","value_short12":"92e2dc6c7b36"},"predecessor_d246_diagnostic":{"origin":["D246",504,504,"8686466e1011"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05","type":"dict","value_short12":"5e838a8843df"},"predecessor_i246_current":["I246",336,336,"6416c94d1091"],"current_status":"维持已闭","original_members_key":"OR199/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05","D247_actual_consumption":[6651,6651,"854734053cec","1875ed59b715"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01":{"filed_from":"OR200","primary":["OR200",233,233,"d9d6df141e07"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"6fd444a79d52","value":"**CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 OPEN。两路槽位的字段说明。** 事实 L55 的 source_slot 说明把字面原表达式和定义行都归入本路线槽位明细。A 的 256 行均有 syntax，B 的 256 行均只有 b、mask、table_line_slot、definition_lines。例如 41 的 A 行直接给出 _U|_X，B 行给出掩码 65、表 L20 槽 2 及定义 L12、18。两路均可复算。判闭时从各路线的说明和同一槽位读出该路线实际保存的字段，并可凭 B 的位置取回该字面表达式。[字段说明](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L55) [A 的 41](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L141) [B 的 41](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml#L689) [原表 L20 槽 2](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/ctype.c#L20)"},"original_key":"R200-01 首笔实质诊断","within_original":[142,142],"navigation":["OR200",138,138,"fd149786d0aa"],"original_ledger_d245":{"origin":["D245",182,182,"ed7e056fe72b"],"key":"/historical_signed_rows/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01","type":"dict","value_short12":"37a73b1a4bdb"},"predecessor_d246_diagnostic":{"origin":["D246",505,505,"e584e8ef1892"],"key":"/document_first_diagnostics/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01","type":"dict","value_short12":"46e6f595f1cf"},"predecessor_i246_current":["I246",337,337,"6182396b9585"],"current_status":"维持已闭","original_members_key":"OR200/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01","D247_actual_consumption":[6652,6652,"931cf9599f6b","3144a051a005"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02":{"filed_from":"OR200","primary":["OR200",235,235,"705bfad82f4c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"8216b36096e8","value":"**CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 OPEN。索引实测 P6 的依据。** 索引 L48 记录正确的 4/4/0，L49 的 P6_basis 只列协议 L55–65 的计数规则。索引列出的证据版本和文件导航可定位整件，按行登记的两个证据数据块各指向图的 32 笔。四个实际标签位于证据 L66、76、86、97，原窗各在 L68–69、78–79、88–90、99–101。判闭时从本批索引的 P6 位置可取得全六件的标签数、该四窗在冻结证据件的位置及对照的固定源码，经同一规则复得 4/4/0。[实测与规则](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L48-L49) [证据版本和图取数入口](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L209-L223) [四个标签与原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L62-L102)"},"original_key":"R200-02 首笔实质诊断","within_original":[144,144],"navigation":["OR200",139,139,"f6847ec59796"],"original_ledger_d245":{"origin":["D245",183,183,"ed5c55d7d245"],"key":"/historical_signed_rows/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02","type":"dict","value_short12":"905d7eb15222"},"predecessor_d246_diagnostic":{"origin":["D246",506,506,"d338f3d0b71c"],"key":"/document_first_diagnostics/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02","type":"dict","value_short12":"104d2cd4f789"},"predecessor_i246_current":["I246",338,338,"e60a66b0d55f"],"current_status":"维持已闭","original_members_key":"OR200/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02","D247_actual_consumption":[6653,6653,"f1bb9ef399f2","2f49108fba71"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03":{"filed_from":"OR200","primary":["OR200",237,237,"63295df35f57"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"5954f48c8741","value":"**CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 OPEN。作者实读账的原笔。** 索引 L50 的 personal_guidance 给出 read-ledger.json 和 28、16、工作令 L1–610、MA 及 Mne 范围。在本处及索引的版本登记中，缺少该私有收据的摘要、时点与取值行。本人核到当时收据短摘要 d6d728783ccd，共 21,743 字节、581 LF。L7–18 给 28 及工作令范围，L8–317 是 28 个带序号的条目，L318–391 给九组回读的时间和摘要，L580 给项目规范范围。判闭时从索引的原用途按逻辑名、短摘要、原字段行与组时点重取 16 项、28 项、工作令及采用范围。[索引的实读账字段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L48-L54) [私有收据定位要求](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L345)"},"original_key":"R200-03 首笔实质诊断","within_original":[146,146],"navigation":["OR200",140,140,"2f662d66c765"],"original_ledger_d245":{"origin":["D245",184,184,"37721b3e63b8"],"key":"/historical_signed_rows/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03","type":"dict","value_short12":"90f1902f8bcf"},"predecessor_d246_diagnostic":{"origin":["D246",507,507,"b915bdb600af"],"key":"/document_first_diagnostics/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03","type":"dict","value_short12":"f8e605c5fa88"},"predecessor_i246_current":["I246",339,339,"1303cbff8cbe"],"current_status":"维持已闭","original_members_key":"OR200/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03","D247_actual_consumption":[6654,6654,"76a8fb0228cc","fcaa1504b7f5"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04":{"filed_from":"OR200","primary":["OR200",239,239,"f7e70c22ec6f"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"2e7d433f5d77","value":"**CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 OPEN。Q1、Q2 说明中返回类型的出处。** 证据 L64、74 除算术和返回动作外还声明 unsigned char。两处“原函数体物理行”分别只取 ctype.h L57–58、51–52，能直接重做代码窗，返回类型和参数声明在 L55–56、49–50，两个声明段的短摘要分别为 4aedb7d54620、66a46e2482bb。判闭时分别由 Q1、Q2 的类型说明复取声明，再由各自原窗复取算术和返回动作。四个正式引文各自的内容及实测 P6 已通过。[Q1、Q2 的说明与原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L62-L80) [upper 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L55-L56) [lower 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L49-L50) [逐处声明与使用的出处](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L334)"},"original_key":"R200-04 首笔实质诊断","within_original":[148,148],"navigation":["OR200",141,141,"0a3003decf0f"],"original_ledger_d245":{"origin":["D245",185,185,"7e089b705125"],"key":"/historical_signed_rows/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04","type":"dict","value_short12":"1d3d1c6eeede"},"predecessor_d246_diagnostic":{"origin":["D246",508,508,"974881829685"],"key":"/document_first_diagnostics/CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04","type":"dict","value_short12":"a544d0ad0e56"},"predecessor_i246_current":["I246",340,340,"1c7e9ebc6518"],"current_status":"维持已闭","original_members_key":"OR200/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04","D247_actual_consumption":[6655,6655,"b39ddf359139","bd43bafa5733"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01":{"filed_from":"OR201","primary":["OR201",231,231,"57aae903829b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"b11599167ddf","value":"1. **CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01　OPEN。** 事实 L29 以“域外各字段为空”说明两路窄入口，L32 泛述每入口的推导。实物 C11 两个窄入口在 A 行保留域与原因，源形参、操作和结果为空。B 行保留 `source_domain_max=4294967295` 和原因，`result=null`，该行没有 `source_input` 或 `mathematical_derivation` 键。C11–C14 的八个域外入口格均如此。修订须分列 A、B 的实际键，区分空值、未设键、保留的数域上界和顶层原输入，再逐格回查。[字段说明](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L29-L32) [C11 的 A 原行](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L189) [C11 的 B 原行](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L204) [逐路字段要求](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L398-L401)"},"original_key":"R201-01 首笔实质诊断","within_original":[140,140],"navigation":["OR201",162,162,"3a52510fce96"],"original_ledger_d245":{"origin":["D245",186,186,"04cb4b0ec003"],"key":"/historical_signed_rows/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01","type":"dict","value_short12":"8e45d9ca9fb9"},"predecessor_d246_diagnostic":{"origin":["D246",509,509,"db1cf623408a"],"key":"/document_first_diagnostics/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01","type":"dict","value_short12":"c5256a4b4a02"},"predecessor_i246_current":["I246",341,341,"9d8c92e7edf3"],"current_status":"维持已闭","original_members_key":"OR201/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01","D247_actual_consumption":[6656,6656,"d697e71f22d3","147bd9722a0b"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02":{"filed_from":"OR201","primary":["OR201",232,232,"d7aacfdbccdd"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"cf1b69c4fdd1","value":"2. **CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02　OPEN。** 主表 L228 报告 K 外层及内层取真、V 外层取假。该段可见合同链接 L358–360 给出 B 的容量与统计口径。全件已登记的合同片段均未含直接规定 K/V 的 L354。同段 getorder.h L35–38 从小值比较开始，外层谓词在 L31。应从这一用途直达合同 L354、外层 L31 和原有 ilog2 内层选择行，独立核实两种假设及各自守卫。K、V 实数均已复得。[主表使用处](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders.md#L228) [两模式题设](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L354) [外层谓词](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L31) [内层选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L149-L152)"},"original_key":"R201-02 首笔实质诊断","within_original":[141,141],"navigation":["OR201",232,232,"d7aacfdbccdd"],"original_ledger_d245":{"origin":["D245",187,187,"61e0aa0f7686"],"key":"/historical_signed_rows/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02","type":"dict","value_short12":"6d551f8b2a48"},"predecessor_d246_diagnostic":{"origin":["D246",510,510,"50ad2e3164d3"],"key":"/document_first_diagnostics/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02","type":"dict","value_short12":"f38e59f96229"},"predecessor_i246_current":["I246",342,342,"6150676925dd"],"current_status":"维持已闭","original_members_key":"OR201/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02","D247_actual_consumption":[6657,6657,"157ca12cba70","9ff815dd88ce"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03":{"filed_from":"OR201","primary":["OR201",233,233,"e875bbd4dd30"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"45edcb0446fa","value":"3. **CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03　OPEN。** 索引 L36 的 first_G00 和 L39 的 personal_guidance 对本轮本机原笔的取数定位不完整。前者仅给主收据 `00a99436de32`，该件可得 refs、标记与目录状态，取不到其所列执行父树的非树项 2,530。实际补据 g00-supplement.json 为 `7249bb0a79d2`、4,774 字节、190 LF，四条树与对象数在 L7–8、16–17、25–26、34–35。后者给本轮 read-ledger.json 的摘要及首末时点，缺对应的原字段及物理行。本人核原账 `ce080d616577`、45,808 字节、1,126 LF，L8 给范围，L9–234 为条目，L12–15 为工作令范围，L1113 为要求 28 项，36 段实收的首末 returned_at 在 L250、880。应在两处取数用途分别登记可披露的逻辑名、摘要、字段、原行及相应时点，再从原笔回取。R200-03 已按其旧账独立签闭。[索引的两处取数](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/MANIFEST.md#L36-L39) [本地收据的字段与原行](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L345) [本轮索引要求](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L394-L398)"},"original_key":"R201-03 首笔实质诊断","within_original":[142,142],"navigation":["OR201",233,233,"e875bbd4dd30"],"original_ledger_d245":{"origin":["D245",188,188,"d1098905c4af"],"key":"/historical_signed_rows/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03","type":"dict","value_short12":"e3907e69ea78"},"predecessor_d246_diagnostic":{"origin":["D246",511,511,"ff0a3edf2e31"],"key":"/document_first_diagnostics/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03","type":"dict","value_short12":"e821895d2964"},"predecessor_i246_current":["I246",343,343,"0cdd86793d64"],"current_status":"维持已闭","original_members_key":"OR201/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03","D247_actual_consumption":[6658,6658,"97738d4f9d31","113945e561f2"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04":{"filed_from":"OR201","primary":["OR201",234,234,"79b10483344c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"30b895020ba5","value":"4. **CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04　OPEN。** 主表 L39、事实 L47、延期 L36 对实际消费点 `slab_common.c` 的版本均可复得，但各件 USE 的身份定位只取 L1–3、用 SPDX 许可证作为提示。可取得的文件版权原署在固定源码 L5，为 2012 Christoph Lameter，该行短摘要 `af94b108a821`。在这三件的勘误中分别登记可取的版权原行，并保留独立的使用依据 L265、268，再逐件查原版本与署名。这个原署只指固定源文件。[主表来源](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders.md#L39) [事实来源](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L47) [延期来源](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml#L36) [源文件头](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slab_common.c#L1-L6) [来源登记要求](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L334)"},"original_key":"R201-04 首笔实质诊断","within_original":[143,143],"navigation":["OR201",234,234,"79b10483344c"],"original_ledger_d245":{"origin":["D245",189,189,"5af376e641a0"],"key":"/historical_signed_rows/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04","type":"dict","value_short12":"4b529c454827"},"predecessor_d246_diagnostic":{"origin":["D246",512,512,"d30108fdfa74"],"key":"/document_first_diagnostics/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04","type":"dict","value_short12":"eff6c3e25d8e"},"predecessor_i246_current":["I246",344,344,"9a89a30196eb"],"current_status":"维持已闭","original_members_key":"OR201/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04","D247_actual_consumption":[6659,6659,"f750c967ef5c","a5510cb3a0df"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05":{"filed_from":"OR201","primary":["OR201",235,235,"be9e03c2b5d6"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fd349ff2a7a6","value":"5. **CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05　OPEN。** 事实的 11 个 KLOG 案均把整个 `ilog2` 宏结果记作 int。以 P04 为例，前导零计算得到 11 的宏结果，随后减 12 加 1 得 int 0。固定宏 L149–156 是嵌套条件表达式。L153–155 可定位另两臂的调用，调用名本身不提供返回声明。C 条件表达式的算术结果类型也取决于未选臂的类型。事实已登记 L149–156，缺固定 `__ilog2_u32` L21–22 和 `__ilog2_u64` L26–27 的 int 声明，短摘要 `bbf1611b2e03`、`2baa2c737477`。须把两处声明连到该字段，标清 K 实际取值的臂与仅供静态类型判断的臂，并复核 11 行的类型和值。[事实依据字段](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L30) [P04 KLOG 见证](https://github.com/08822407d/MyOS2/blob/98129d5da5ed/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml#L227) [宏完整表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L149-L156) [两个被引入口声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L21-L27) [类型与中间值要求](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L354-L356)"},"original_key":"R201-05 首笔实质诊断","within_original":[144,144],"navigation":["OR201",235,235,"be9e03c2b5d6"],"original_ledger_d245":{"origin":["D245",190,190,"a0020f54452e"],"key":"/historical_signed_rows/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05","type":"dict","value_short12":"9d0a4c68fd59"},"predecessor_d246_diagnostic":{"origin":["D246",513,513,"da5c653f806e"],"key":"/document_first_diagnostics/CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05","type":"dict","value_short12":"21115d3533e0"},"predecessor_i246_current":["I246",345,345,"da659058d032"],"current_status":"维持已闭","original_members_key":"OR201/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05","D247_actual_consumption":[6660,6660,"a45519c3c42c","4b6303776ff4"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01":{"filed_from":"OR202","primary":["OR202",264,264,"4b134f3834d2"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"361d53fb48ce","value":"1. **CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01　OPEN。** 成品事实图的 `case_field` 使用 `source_A.extended_cpuid_level`，DOT 使用 `slice_B.extended_cpuid_level`。事实案行实际将级别保存在各自 `input.extended_cpuid_level.value`。每图 e01、e02 各九案共 18 处，另有早退 B01 的 e03–e12 十处，合计每图 28 处失配。证据的每组四案样本照录其中 18 处。例如 B01/e01 的原比较为 2147483651 < 2147483652，边 G→X 次数 1，YAML L151 与 DOT L47 的原路径均取不到第一个操作数。补正须列出各图原行和实际路线键，解析全 108 个坐标的证据路径，再分别核四案十二边的每组 48 笔，具名裁定其字段、条件、端点及次数。[B01 实际层级](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L45) [事实图原键](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L151-L162) [DOT 原键](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L47-L58) [第一图早退样本](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/evidence.md#L113-L124) [第二图早退样本](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/evidence.md#L168-L179) [原案字段验收条件](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L329)"},"original_key":"R202-01 首笔实质诊断","within_original":[174,174],"navigation":["OR202",264,264,"4b134f3834d2"],"original_ledger_d245":{"origin":["D245",191,191,"44f61926a2a4"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01","type":"dict","value_short12":"fee1d7669081"},"predecessor_d246_diagnostic":{"origin":["D246",514,514,"b81d8145e556"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01","type":"dict","value_short12":"8c9c9e954a40"},"predecessor_i246_current":["I246",346,346,"d890312dea71"],"current_status":"维持已闭","original_members_key":"OR202/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01","D247_actual_consumption":[6661,6661,"52a41bfdb396","f4b858a07ef9"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02":{"filed_from":"OR202","primary":["OR202",265,265,"6af74244276b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"0c209ea2933c","value":"2. **CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02　OPEN。** 索引 L158 用“原账与重开条件”指向延期 L30，且本件 L50 的 current_counts 对 D202 也仅取 L30。该行可核 53/5/52，只含分组表头与三个时点计数。该段同时使用的 MyOS2:202:U202-01、A07/B08 见证、权限、需取证据及重开条件在延期 L148，行短摘要 `871cf9a129ed`。本人从 L148 再回取事实 L42、L52，见证数值成立。补正须从索引本用途分别直达原账和技术项实际行，并沿技术项的两条见证重取数据、依据原条件判定可重开范围。[索引原用途](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/MANIFEST.md#L158) [冻结账](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L30) [技术项原件](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml#L148) [A07](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L42) [B08](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/facts-and-boundaries.yaml#L52) [每件来源与技术续账要求](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L343-L354)"},"original_key":"R202-02 首笔实质诊断","within_original":[175,175],"navigation":["OR202",265,265,"6af74244276b"],"original_ledger_d245":{"origin":["D245",192,192,"33a1f59a767b"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02","type":"dict","value_short12":"864c73579120"},"predecessor_d246_diagnostic":{"origin":["D246",515,515,"f442f5855190"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02","type":"dict","value_short12":"d3464a27fbf2"},"predecessor_i246_current":["I246",347,347,"deb604d3b5cd"],"current_status":"维持已闭","original_members_key":"OR202/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02","D247_actual_consumption":[6662,6662,"f2ea8e29b85a","7d0183b8c035"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03":{"filed_from":"OR202","primary":["OR202",266,266,"e04a468f53a0"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"f92294b34d78","value":"3. **CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03　OPEN。** DOT 的 `brand_cases.original_words_seeds_and_storage` 直接取 `processor_arch.h` L168–174 的有条件包装器定义。DOT 的 PR 版本头只取 L1–5，整件用途表中该文件只有 L168–174，没有 DEBUG 区的声明 L32–35 及其 L13 守卫，也没有实际定义守卫 L68。L68 的表达式为 `defined(ARCH_PROCESSOR_DEFINATION) || !(DEBUG)`。这三处在主表和事实件另有登记。DOT 的 W 节点仍可由三条固定调用和合同题值独立计算。补正须把 DOT 的这项直接用途接回声明、定义及各自条件，再核 common.c L63–65 的十二参数槽和 272 L292–304 原题，分清完成的普通输出字与待证构建分支。[DOT 的方法与逐件来源](https://github.com/08822407d/MyOS2/blob/477102a8ac40/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/kernel-cpu-identity-fields-paths.dot#L30-L35) [声明所在条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L13-L35) [定义守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L68) [四槽定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L166-L174) [三叶调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L63-L65) [输出字入口与分列要求](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L269) [逐件条件定义要求](https://github.com/08822407d/MyOS2/blob/17cb6029fc54/agent-workspace/lead/MYOS2-LEAD-002/272-kernel-cpu-identity-fields-contract.md#L343)"},"original_key":"R202-03 首笔实质诊断","within_original":[176,176],"navigation":["OR202",266,266,"e04a468f53a0"],"original_ledger_d245":{"origin":["D245",193,193,"8bbd5b889f46"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03","type":"dict","value_short12":"217e3fe32ab3"},"predecessor_d246_diagnostic":{"origin":["D246",516,516,"0cb832c99cfa"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03","type":"dict","value_short12":"82fadb7fb000"},"predecessor_i246_current":["I246",348,348,"2106e60c96aa"],"current_status":"维持已闭","original_members_key":"OR202/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03","D247_actual_consumption":[6663,6663,"471a5f15c895","81990f1f0ca3"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01":{"filed_from":"OR203","primary":["OR203",265,265,"b33eaca2c8a9"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"5ca4aeb8b5f1","value":"1. **CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01　OPEN。** F203 L74 的 /cases/P02/A/events/5 和 L82 的 /cases/P04/A/events/5 同时写 before=null、changed=true，并称即时旧值未建模。两处写后数都是 0x11223344。P02 的早期清能力数组在 L313–314 为注释，题面只给五字段和原扩展级别；就该投影而言，旧槽等于 0x11223344 或等于 0 都能满足题值，改变标志的结论不同。P04 的原路径有 L401 全数组清零。枚举 L9–33 使目标槽下标为 13，L189–247 中写入的其他能力槽不含 13，可从源句补出 0→0x11223344。补正应为两个普通案分别留下可证的旧值或未知、写后数、是否发生写入，以及改变标志的证据；逐案重核能力旁证和截点字段。L249 的赋值、P02/P04 的位宽和四个截点的末字段仍按上表成立。[P02 原记录](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L74) [P04 原记录](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L82) [题面已给的字](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L206-L219) [早期数组注释](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L309-L321) [完整入口清零](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L384-L406) [前序槽与本次写入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/kernel/cpu/common.c#L189-L250) [槽枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L7-L36)"},"original_key":"R203-01 首笔实质诊断","within_original":[171,171],"navigation":["OR203",265,265,"b33eaca2c8a9"],"original_ledger_d245":{"origin":["D245",194,194,"28af36e1dfc6"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01","type":"dict","value_short12":"46d1b0090312"},"predecessor_d246_diagnostic":{"origin":["D246",517,517,"b91cacc5e7b9"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01","type":"dict","value_short12":"2f8129c3392e"},"predecessor_i246_current":["I246",349,349,"90e6004f0aab"],"current_status":"维持已闭","original_members_key":"OR203/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01","D247_actual_consumption":[6664,6664,"818ce385b6d3","efb43c5f3538"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02":{"filed_from":"OR203","primary":["OR203",266,266,"cb4debd6c601"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fedc427e9631","value":"2. **CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02　OPEN。** 索引 L38、L40 使用首次 G00 的四 ref/commit/tree/非树数、PR 状态与分页、六路径、标记数。G00X（4,889 字节、215 LF、4bdf409e2e46）的用途行中 L21 仅开启 independent_commit_tree_check，L68 开启 repo_readback，L199 开启六路径数组，L210 开启旧标记数组。四 ref 的实值分别在 L22–32、33–43、44–54、55–66；例如 L33–43 行摘要 608452890958，exec 的 tree 3552b8904f2e、非树 2,542。两 PR 的实值在 L70–87、132–153，六名在 L200–205（764a3c578479），436/615 在 L211–212（80b330c7d3c0）。另一处索引 L33 将三条评论、四份 ref、两份 PR 及标记原账共十笔 credit_lines 各指 JSON L1 的左花括号，行摘要一律 a6fb08fda1ac。三条评论的 L3、5 有链接和 ID，L8 是 API 账户，L31 给正文；三笔正文行摘要依次为 72f82156db73、bac5562f5e2b、552a3183b961。直接用途里的正文行正确。补正须按原值指到字段所在物理行和行摘要。API 回包身份、席位原署、代发表和导航链接按实际可证明的层次逐笔标明。首次 G00 和 G04 的不同分页见前述原笔。[索引版本及 G00 用途](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L33-L40) [首次 G00 验收条款](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L245-L249) [字段级定位条款](https://github.com/08822407d/MyOS2/blob/76ec37945991/agent-workspace/lead/MYOS2-LEAD-002/273-kernel-cpu-cache-geometry-contract.md#L279) [旧交付评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7723966447) [新发令评论](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7724767467) [导航评论](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7724770169)"},"original_key":"R203-02 首笔实质诊断","within_original":[172,172],"navigation":["OR203",266,266,"cb4debd6c601"],"original_ledger_d245":{"origin":["D245",195,195,"4cf0e61142a5"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02","type":"dict","value_short12":"f3d0ca799c09"},"predecessor_d246_diagnostic":{"origin":["D246",518,518,"11d6a7ef6ea6"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02","type":"dict","value_short12":"6efe6fb354e0"},"predecessor_i246_current":["I246",350,350,"a7590282c342"],"current_status":"维持已闭","original_members_key":"OR203/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02","D247_actual_consumption":[6665,6665,"38a29b6cd549","aee2f93c5e8b"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03":{"filed_from":"OR203","primary":["OR203",267,267,"af2795739b19"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"3621ea869e55","value":"3. **CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03　OPEN。** I203 L42 的 /counts_from_frozen_artifacts/human_tables 只给 M203 L40，行摘要 49bc231080cf，内容为“八个普通值案例”标题。两张表的 12 条实值在 L44–51（95300bcbd971）与 L61–64（4ca09492cf4c）。M203 L74 的“实际证据计量”落 E203 L316 的节名，其结构化用途有较宽的 L316–327，实际八行总数在 L320–327（4c98bd02c623）。同句的“旧项状态和重开规则”链接与主表 L31 的 ledger 都仅指 D203 L32，即三组计数。三项原 R202 的状态和重开规则在 D203 L95–97（0463318dc635）。补正应在索引、主表的结构化用途及可见段内，分别把 G/P 表、全图/样本数、三列总账与逐项状态/条件定位到保存各自实值的行，并据两路和两图重核。上述值和三个旧签闭裁定都有各自的原证。[索引合计](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/MANIFEST.md#L42) [主表头](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L40) [八案实值](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L44-L51) [四案实值](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L61-L64) [主表末段](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L72-L74) [八行计量](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L320-L327) [冻结三列](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L32) [三项原条件](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L95-L97)"},"original_key":"R203-03 首笔实质诊断","within_original":[173,173],"navigation":["OR203",267,267,"af2795739b19"],"original_ledger_d245":{"origin":["D245",196,196,"c12fda2efaa5"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03","type":"dict","value_short12":"c6a2263ad901"},"predecessor_d246_diagnostic":{"origin":["D246",519,519,"1107e8badf12"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03","type":"dict","value_short12":"1b74dfe73253"},"predecessor_i246_current":["I246",351,351,"27047778b158"],"current_status":"维持已闭","original_members_key":"OR203/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03","D247_actual_consumption":[6666,6666,"e36edaffb7be","dcbf269498a3"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04":{"filed_from":"OR203","primary":["OR203",268,268,"67becfce931b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"c04cb7ac6adb","value":"4. **CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04　OPEN。** D203 L152 的 /new_technical_gaps/0/ordinary_P02/calls 有四处使用 PR 别名，D203 的两个本件版本表 L29–30 均未定义它。level00.wrapper_declaration 取包装器 L42–43（5f50fd7fa0ae），level00.wrapper_body 取 L190–196（bd648ad81684），cap08 与 width08 各自的 wrapper_input.source 都取 L171–173（54a57aa7aeac）。本人从固定源码追回同一 processor_arch.h，Blob 8bd348b75ba8、短 SHA-256 b12d01c02c01、6,112 字节、280 LF，四笔摘要全部一致。补正应使读者从延期件本身定位上述原型、单字返回和两次普通调用输入，再回核对应 P02 案行、见证单位及取证条件。MyOS2:203:U203-01 对实际对象的要求继续有效。[延期件版本表](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L29-L31) [待证原记录](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml#L152) [单字原型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L42-L43) [四槽包装器](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L166-L174) [单字助手](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/processor/processor_arch.h#L190-L196) [P02 成品](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L74-L75)"},"original_key":"R203-04 首笔实质诊断","within_original":[174,174],"navigation":["OR203",268,268,"67becfce931b"],"original_ledger_d245":{"origin":["D245",197,197,"10f2d20c9ab4"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04","type":"dict","value_short12":"610e993b0d66"},"predecessor_d246_diagnostic":{"origin":["D246",520,520,"42d83f162ea2"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04","type":"dict","value_short12":"09f4c4fc783e"},"predecessor_i246_current":["I246",352,352,"2d9f776ed510"],"current_status":"维持已闭","original_members_key":"OR203/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04","D247_actual_consumption":[6667,6667,"2a3c19c2e76f","7d7a677ee2fb"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05":{"filed_from":"OR203","primary":["OR203",269,269,"a67025239f9b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"65d21fcd0eb8","value":"5. **CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05　OPEN。** 主表 L30、事实件 L29、证据件 L30 的 /source_versions/FEAT/identity_or_credit 均把文件头许可证写作 GPL-2.0-only。三件指向同一 cpufeatures.h，固定 Blob 914664240c15，短 SHA-256 77169b8cc87f，49,741 字节、911 LF。L1–5 的行摘要均为 d9a6965520e6，L3 字面为 `/* SPDX-License-Identifier: GPL-2.0 */`，行摘要 8e13fa8ac739。L1 的 Linux 6.4.9 来源注与 L7–22 的能力槽枚举均已复得。补正应在三件的来源头各自照录原标识，分别重取对应行摘要及枚举使用处。本项裁定范围是源文件原署的文字记录。 [能力头原文及槽枚举](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/asm/cpufeatures.h#L1-L22) [主表来源头](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/kernel-cpu-cache-geometry.md#L30) [事实件来源头](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/facts-and-boundaries.yaml#L29) [证据件来源头](https://github.com/08822407d/MyOS2/blob/a057d8d960e4/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/evidence.md#L30)"},"original_key":"R203-05 首笔实质诊断","within_original":[175,175],"navigation":["OR203",269,269,"a67025239f9b"],"original_ledger_d245":{"origin":["D245",198,198,"57176c85da7b"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05","type":"dict","value_short12":"9c964fb17b28"},"predecessor_d246_diagnostic":{"origin":["D246",521,521,"4ddf09ab958e"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05","type":"dict","value_short12":"7f8b9a00d0c2"},"predecessor_i246_current":["I246",353,353,"0971a36bede4"],"current_status":"维持已闭","original_members_key":"OR203/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05","D247_actual_consumption":[6668,6668,"5395ee206c4c","f2a0115843dd"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01":{"filed_from":"OR204","primary":["OR204",207,207,"c90f6cc0bd63"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"b833cfdf5220","value":"**CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01　OPEN，签署人 MYOS2-LEAD-002-CODEX-REVIEW-204。** 证据件 L34 的 /frozen_graph_versions/B/reading_zones 有两个首末原格定位，L197–241 的 45 个 B 样本各有一个 origin.pointer。47 笔均写 /graph_edges/<边号>/coordinates/<案>。冻结 B 头部有 cases，无 graph_edges；每条边的 record 解码后直接有 edge、source_node、target_node、condition、contract、coordinates。全文无该逻辑根的声明或边 ID 到该根的映射。从这两个实存根逐笔解析，47 笔均失败。依 id 选实际边记录并从 /coordinates/<案> 取值，47 笔均成功。A 的对应 47 笔从实际事实件根均能直接解析。B 的 /cases 操作数指针、物理行及字节摘要均能复算。 [首末定位](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L34) [45 个 B 原指针](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/evidence.md#L197-L241) [B 原边](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/kernel-cpu-capability-words-paths.dot#L1237-L1251)"},"original_key":"R204-01 首笔实质诊断","within_original":[119,119],"navigation":["OR204",207,207,"c90f6cc0bd63"],"original_ledger_d245":{"origin":["D245",199,199,"9970085637b8"],"key":"/historical_signed_rows/CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01","type":"dict","value_short12":"1193c91e76ad"},"predecessor_d246_diagnostic":{"origin":["D246",522,522,"5d58bffb1786"],"key":"/document_first_diagnostics/CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01","type":"dict","value_short12":"5da7405e6bf0"},"predecessor_i246_current":["I246",354,354,"577f95b00e6a"],"current_status":"维持已闭","original_members_key":"OR204/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01","D247_actual_consumption":[6669,6669,"74cb903ad37f","30b5150c3569"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01":{"filed_from":"OR205","primary":["OR205",285,285,"fc8014fa84b9"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"580701936974","value":"**CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01　OPEN**。275 L362 要求每件给实际使用的固定源、版本、行段、含行尾摘要及用途。H L69 引用 inode 字段、L71 引用 lookup 成员，E L242 引用 204 采纳内的具名退回与判据。三个外链均可打开且支持所述内容，但在消费件内，登记于同一来源名下的行段均未覆盖这些原行。H 的 FS 版本和文件摘要齐全，登记的五组 FS 行为 532–535、1413、2027、2033、2084。E 有独审原笔 117–123 及嵌入偏移，并有 AD204 L77–87；消费的 AD204 L207–209 仍缺该外层源的本件行段摘要。五个强制窗全部逐字相同。 [本件来源要求](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L362) · [H 的来源登记](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/kernel-dentry-type-state.md#L38-L40) · [E 的来源登记](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/evidence.md#L40-L45)。"},"original_key":"R205-01 首笔实质诊断","within_original":[199,199],"navigation":["OR205",341,341,"7316ae793714"],"original_ledger_d245":{"origin":["D245",200,200,"ba42f06e38dc"],"key":"/historical_signed_rows/CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","type":"dict","value_short12":"b27b2d6b8edc"},"predecessor_d246_diagnostic":{"origin":["D246",523,523,"1051acf5acb4"],"key":"/document_first_diagnostics/CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","type":"dict","value_short12":"cbfb989a1585"},"predecessor_i246_current":["I246",355,355,"9e00ce74e181"],"current_status":"维持已闭","original_members_key":"OR205/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01","D247_actual_consumption":[6670,6670,"5d28e9f7d5c1","a64b1de5ff81"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02":{"filed_from":"OR205","primary":["OR205",303,303,"5066e4cd8fba"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"11fe5f4ae3cc","value":"**CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02　OPEN**。D205 L45–52 的 state_at_204_freeze 八处均写 CLOSED。各行给出的 D204 指针和摘要确实指向正确全 ID，但 D204 的 status 字段有五种更具体的原字面值。D205 同行的 status 保存了这些原值，后决仍把八笔计入已闭。需要界定的是专门标作上批冻结状态的字段。 [逐项绑定旧状态](https://github.com/08822407d/MyOS2/blob/53e9f690119e/agent-workspace/lead/MYOS2-LEAD-002/275-kernel-dentry-type-state-contract.md#L356) · [D205 八行](https://github.com/08822407d/MyOS2/blob/8a36a195b4bd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml#L45-L52) · [D204 八行](https://github.com/08822407d/MyOS2/blob/37f4f7283f87/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml#L38-L45)。"},"original_key":"R205-02 首笔实质诊断","within_original":[217,217],"navigation":["OR205",303,303,"5066e4cd8fba"],"original_ledger_d245":{"origin":["D245",201,201,"4e95f0bb8141"],"key":"/historical_signed_rows/CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","type":"dict","value_short12":"36868de878fb"},"predecessor_d246_diagnostic":{"origin":["D246",524,524,"ffb4ff8cd075"],"key":"/document_first_diagnostics/CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","type":"dict","value_short12":"e2bb249698ea"},"predecessor_i246_current":["I246",356,356,"a072f541a2e8"],"current_status":"维持已闭","original_members_key":"OR205/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02","D247_actual_consumption":[6671,6671,"9afcf7f51e4a","d8630905d467"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01":{"filed_from":"OR207","primary":["OR207",161,161,"3bfd5f5acb41"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"797c006578bf","value":"**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 · 两张文件系统类型表漏列成员。** C277 L434 要求完整列出未指定成员。FS L2313 定义活动函数指针 `read_super`，BD L99–104 与 SH L431–437 都未初始化它。按合同约定的普通静态聚合规则，两表该槽均为空指针。A、B 的 bd_type 与 shmem_fs_type 成员清单均遗漏该槽，正文及两图只为这类成员登记 FS L2316–2331。该类型有 8 个活动成员。两表各有 4 个显式成员，各有 4 个未指定成员。bdev 的统计槽属于另一张 bdev_sops 表，仍止于 NO_CALLBACK。 [C277 L434](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434) [FS L2312–2331](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L2312-L2331) [BD L99–104](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L99-L104) [SH L431–437](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L431-L437) [A 两表](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2164-L2208) [B 两表](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2167-L2211)"},"original_key":"R207-01 首笔实质诊断","within_original":[75,75],"navigation":["OR207",266,266,"a53f82ead219"],"original_ledger_d245":{"origin":["D245",259,259,"102f7315e529"],"key":"/historical_signed_rows/CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01","type":"dict","value_short12":"b604adf07e22"},"predecessor_d246_diagnostic":{"origin":["D246",525,525,"1ae7307569c5"],"key":"/document_first_diagnostics/CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01","type":"dict","value_short12":"85c65d5d5f46"},"predecessor_i246_current":["I246",414,414,"1acb076c46cd"],"current_status":"维持已闭","original_members_key":"OR207/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01","D247_actual_consumption":[6672,6672,"66e696eead76","706e70beacf3"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02":{"filed_from":"OR207","primary":["OR207",165,165,"01ddc03e3429"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"7342c84b58e3","value":"**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 · 三例根模式赋值的前值未知。** C277 L436 给有效 inode，L448 把 new_inode 的内部效果交给夹具。题设对未触及字段给可辨初值，inode.i_mode 却是 LIB L60 直接写的对象。A 的 F01、F02、F03 和 B 的对应三记录都把 `before` 写作“题设有效 inode 的原 mode”，把 `after` 写为 16768，却填入 `changed: true`。若原 umode_t 为八进制 040600，则等值写。若原值为 0，则写后改变。两个前值均满足该夹具。每例直接写 1 次、结果为 040600，F 组 81 笔及报告组的 47 次变化均可复现。 [C277 L434–448](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L434-L448) [LIB L50–62](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L50-L62) [A 三例](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/facts-and-boundaries.yaml#L2377-L2379) [B 三例](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/kernel-superblock-statfs-paths.dot#L2344-L2346)"},"original_key":"R207-02 首笔实质诊断","within_original":[79,79],"navigation":["OR207",165,165,"01ddc03e3429"],"original_ledger_d245":{"origin":["D245",260,260,"43c87fcd0e38"],"key":"/historical_signed_rows/CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02","type":"dict","value_short12":"7a421be84d8a"},"predecessor_d246_diagnostic":{"origin":["D246",526,526,"71d4343a8885"],"key":"/document_first_diagnostics/CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02","type":"dict","value_short12":"41bc8de3f320"},"predecessor_i246_current":["I246",415,415,"9f3446d751dc"],"current_status":"维持已闭","original_members_key":"OR207/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02","D247_actual_consumption":[6673,6673,"0a647d18deae","4c822d782f5b"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03":{"filed_from":"OR207","primary":["OR207",169,169,"d92700f9962d"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"3cb0ce18c863","value":"**CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 · MANIFEST 的 P4 填成 P9 第 4 条。** P4 在协议 L44–46 规定否定断言前的配置来源、原文与快照范围。MANIFEST L849 写的是物理行端点、摘要和长度，适用于 P9 第 4 条。其协议原文使用点只列 L14–32、55–95、97–113，跨过了 L34–54 的 P3、P4、P5。三分支金丝雀与选项原行在成品中能够复开。F03 的 NO_CALLBACK 有表定义和静态初始化规则支持。当前缺口在协议适用性、原文来源与否定性表述的范围。 [PRO L34–54](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L34-L54) [PRO L79–85](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L79-L85) [C277 L483](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/277-kernel-superblock-statfs-contract.md#L483) [协议使用点](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L340-L366) [P3–P5 对照](https://github.com/08822407d/MyOS2/blob/b95a7b943914/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/MANIFEST.md#L846-L851)"},"original_key":"R207-03 首笔实质诊断","within_original":[83,83],"navigation":["OR207",266,266,"a53f82ead219"],"original_ledger_d245":{"origin":["D245",261,261,"e826c6d6dc22"],"key":"/historical_signed_rows/CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03","type":"dict","value_short12":"5219e8d0dc1c"},"predecessor_d246_diagnostic":{"origin":["D246",527,527,"d239075314e2"],"key":"/document_first_diagnostics/CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03","type":"dict","value_short12":"d176217c9234"},"predecessor_i246_current":["I246",416,416,"6333de74572f"],"current_status":"维持已闭","original_members_key":"OR207/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03","D247_actual_consumption":[6674,6674,"11a552b7c639","85d284f10184"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01":{"filed_from":"OR208","primary":["OR208",318,318,"d05ef54bc05c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fe313830d4df","value":"**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01　P7 的使用点漏掉规则正文。** M 的 source_ranges、P1_to_P13.P7.original 与正文索引实际给 PRO L66–68。该片段为一个标题和两行空行，36 字节、3 LF、4afb877c4b54。读不到输入、找不到证据或出处时记录 open_questions 或停报，以及伪造会使整份作废的规则在 L69，144 字节、1 LF、c7c06dcaf4b5。M 其余 PRO 区间也没有覆盖 L69。规则含义可从固定原件核出，现有使用点缺了它。[M L641–649](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md#L641-L649) [M L1218–1220](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md#L1218-L1220) [M L1830](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/MANIFEST.md#L1830) [PRO L66–69](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L66-L69) [C278 L473–475](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L473-L475)"},"original_key":"R208-01 首笔实质诊断","within_original":[229,229],"navigation":["OR208",157,157,"532112340cfe"],"original_ledger_d245":{"origin":["D245",263,263,"ed8fff373b6a"],"key":"/historical_signed_rows/CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01","type":"dict","value_short12":"c725389bb478"},"predecessor_d246_diagnostic":{"origin":["D246",528,528,"9a31b2ef9025"],"key":"/document_first_diagnostics/CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01","type":"dict","value_short12":"4869adb78885"},"predecessor_i246_current":["I246",418,418,"d201e09af4f3"],"current_status":"维持已闭","original_members_key":"OR208/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01","D247_actual_consumption":[6675,6675,"a6192cc551e5","7153a1ecbc67"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02":{"filed_from":"OR208","primary":["OR208",322,322,"ca807cc7ce1c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"4255488389ee","value":"**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02　两份图件的 F03 历史行缺本件局部摘要。** A、B 的 qualification_source 在物理 L1879–1880 均实际指向 I207:128、AD207:214。已逐字核，这正是 F03 的 bd_init_fs_context、bdev_sops 和 NO_CALLBACK 原段。两件有 I207/AD207 的整件版本，但其 I207 范围只含 L71–85、314–316，AD207 只含 L77–83、161–171、400–402。于是两件均缺这两个实际引用坐标的本件局部字节记录。I207 L128 与外层 L214 含原 LF 同为 1,011 字节、1 LF、fdf1529a3983。T 的另处已载 I207 L128–130。[A L1875–1881](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml#L1875-L1881) [B L1875–1881](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot#L1875-L1881) [AD207 L214](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md#L214) [C278 L467–469](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L467-L469)"},"original_key":"R208-02 首笔实质诊断","within_original":[233,233],"navigation":["OR208",322,322,"ca807cc7ce1c"],"original_ledger_d245":{"origin":["D245",264,264,"e866e07d21fc"],"key":"/historical_signed_rows/CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02","type":"dict","value_short12":"a23c837e67c6"},"predecessor_d246_diagnostic":{"origin":["D246",529,529,"fe7fde5cbc02"],"key":"/document_first_diagnostics/CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02","type":"dict","value_short12":"8fa677bfdb6a"},"predecessor_i246_current":["I246",419,419,"c64beb9915ce"],"current_status":"维持已闭","original_members_key":"OR208/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02","D247_actual_consumption":[6676,6676,"6255660c5851","7aa868cddc7c"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03":{"filed_from":"OR208","primary":["OR208",326,326,"7992ece20ab8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"e4734adb3d4b","value":"**CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03　图的终点动作来源合写了不同入口。** A 与 DOT 本体各有六个到达终点的坐标。四个成功格都在 action_source 填 SH:195,204-205,210，两个失败格都填 SH:154-156,185,195,204-205,210。例如 W03/E5 的实际入口是 mknod，目录方法在 SH L195 返回，L204–205 是 mkdir 调用及返回，L210 是 create 的返回。W01/E5、W02/E5 两格的实际外层分别是 L210、L205。失败的 W05/E8、W06/E7 也各自只有一个外层入口。这个栏可作节点共用导航，但无法单凭该格区分当案实际返回行。单案 returns.directory_method 与 call_order 已能复其实际返回，图中六个 int 返回、零格理由及穿越数均已签实。[A L2525–2572](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/facts-and-boundaries.yaml#L2525-L2572) [B L2564–2591](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/kernel-tmpfs-inode-creation-paths.dot#L2564-L2591) [E L4213–4237](https://github.com/08822407d/MyOS2/blob/00c3e397cfe8/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/evidence.md#L4213-L4237) [SH L181–211](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/shmem.c#L181-L211) [C278 L443–447](https://github.com/08822407d/MyOS2/blob/f29e226b2445/agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md#L443-L447)"},"original_key":"R208-03 首笔实质诊断","within_original":[237,237],"navigation":["OR208",326,326,"7992ece20ab8"],"original_ledger_d245":{"origin":["D245",265,265,"0b01ec4e6ac9"],"key":"/historical_signed_rows/CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03","type":"dict","value_short12":"6ce1daaf8d46"},"predecessor_d246_diagnostic":{"origin":["D246",530,530,"36903dbfa2d5"],"key":"/document_first_diagnostics/CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03","type":"dict","value_short12":"5f42cd7a093e"},"predecessor_i246_current":["I246",420,420,"c8fe5e70ea1a"],"current_status":"维持已闭","original_members_key":"OR208/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03","D247_actual_consumption":[6677,6677,"6f42f7ab68cc","c31c056ea366"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01":{"filed_from":"OR209","primary":["OR209",299,299,"92561c08ad87"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"02c7efc436ef","value":"**CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01　W01 的有序事件在拒单点之后虚列第二次条件判断。** 两图明细行均为 L645，A 行短摘要 54697e4e7a1d，B 行短摘要 07a34f0c6e29。两行在 offer 0、FS L3458 后列出 dot test 1、FS L3462，然后才列 false、FS L3459。该案位置 0、K=0，第一次回调返回 int 7，源码立即在 L3459 返回 false。第二个 if 未被求值。本案 A/B L634 的第二条 dot_checks.evaluated=false、L636 的返回位置、T L291 及 E1 的单格终点均吻合源码。独立推演的时间顺序为 RE L45 种入、FS L3457 判定、L3458 投递、L3459 早返、LIB L236、RE L48 等值回写、RE L51 返回。 [FS L3457–3465](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fs.h#L3457-L3465) [A L634–645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L634-L645) [B L634–645](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L634-L645) [T L291](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor.md#L291)"},"original_key":"R209-01 首笔实质诊断","within_original":[211,211],"navigation":["OR209",301,301,"05bd903c103f"],"original_ledger_d245":{"origin":["D245",267,267,"d4f59a5836c4"],"key":"/historical_signed_rows/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01","type":"dict","value_short12":"ce10773975fb"},"predecessor_d246_diagnostic":{"origin":["D246",531,531,"b76173412279"],"key":"/document_first_diagnostics/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01","type":"dict","value_short12":"55c5a19757b4"},"predecessor_i246_current":["I246",422,422,"7bf9d0dd2c0e"],"current_status":"维持已闭","original_members_key":"OR209/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01","D247_actual_consumption":[6678,6678,"607bbeb07baa","45c11d5a7ad5"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02":{"filed_from":"OR209","primary":["OR209",303,303,"76154929a59a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a71187bd2f9c","value":"**CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02　部分逐案实到来源及 W07 的终点动作源混入未达分支。** A/B L617 的 source_by_case 和本件 source_ranges 把 LIB L238–243、LIST L430–432 作为 W01、W02 的实到语句。两案实际均在 LIB L236 返回。W01 另把 FS L3462 标为实际到达。W03、W04、W08、S1、S2、S4 的点项结果为 true 且 pos=2，从 L239 选 H，跳过 list_is_empty_entry。这六案加 W01/W02 共八案，各图却按案列 LIST L430–432 为“实到语句与值”。例如 A/B L114–115、398、538–539、617 可对读；L637 的 W01 selection 和各案的选择实参可反证。其余七案才执行空判，其中 W07、S7 各得 true，另外五次为 false。逐案 index 和导航表用途不同。 [A L114–115](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L114-L115) [A L538–539](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/facts-and-boundaries.yaml#L538-L539) [B L617](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/kernel-dcache-directory-cursor-paths.dot#L617) [LIB L235–245](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/libfs.c#L235-L245) [LIST L430–432](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L430-L432)"},"original_key":"R209-02 首笔实质诊断","within_original":[215,215],"navigation":["OR209",307,307,"bfb83861a1dd"],"original_ledger_d245":{"origin":["D245",268,268,"ce820dd88c66"],"key":"/historical_signed_rows/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02","type":"dict","value_short12":"3628c5a8eb19"},"predecessor_d246_diagnostic":{"origin":["D246",532,532,"4a86533c0b0f"],"key":"/document_first_diagnostics/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02","type":"dict","value_short12":"aee4ea2b5f61"},"predecessor_i246_current":["I246",423,423,"737af78dce12"],"current_status":"维持已闭","original_members_key":"OR209/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02","D247_actual_consumption":[6679,6679,"eab99e1dccb5","d9c73ac0b194"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01":{"filed_from":"OR210","primary":["OR210",297,297,"62100499cb14"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"2e63ca037c2f","value":"**R210-01 · 链头、锚和首结点的取值出处。** A/B 全部 W/L/Y 共 29 轮的 probes[].casts.anchor 把 &父.mnt_mounts.anchor 指给 NS L63。W 的 14 次 E2 又把同一标注写在 action.parent_cast.anchor，E 两组样本各复制六次。L62 从 vfsmount 的 mnt 恢复父 mount。L63 取得的是 &p->mnt_mounts，局部变量 child_lhdr 的类型是 List_hdr_s *。L66 才由 child_lhdr->anchor.next 读取 List_s * 首结点，并在循环条件中使用 &child_lhdr->anchor。LT L14 的首成员位置不足以把两种原语句和对象类型合成同一条来源。两路的 probe_cursor_or_anchor、first_candidate_or_anchor 值正确。七次非锚 E2 的 candidate_node 和 candidate_mount 均为空。首个链节点已经记录在 probe_cursor_or_anchor 及 first_candidate_or_anchor，所属 mount 随后才由 L68 恢复。14 次首结点的实际值见上表。A 的 W03/E2 L132 为 91ae7af3b4bb，B 的 L124 为 672990b62ea4。W06/E2 分别为 A L156 45255fd3c28f 与 B L127 e722d2447fdd，三次实际为 C.child、D.child、D.锚。该问题影响有界证据的取值归因。 [NS L62–68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L62-L68) [LT L12–16](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list_types.h#L12-L16) [A L132](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L132) [B L124](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L124) [A L156](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L156) [B L127](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L127) [E L209](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L209) [E L238](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L238)"},"original_key":"R210-01 首笔实质诊断","within_original":[208,208],"navigation":["OR210",299,299,"19066db19e7c"],"original_ledger_d245":{"origin":["D245",270,270,"f575b2050e87"],"key":"/historical_signed_rows/CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01","type":"dict","value_short12":"499496521ed3"},"predecessor_d246_diagnostic":{"origin":["D246",533,533,"39f2e7c515dc"],"key":"/document_first_diagnostics/CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01","type":"dict","value_short12":"35b1d9dfbdee"},"predecessor_i246_current":["I246",425,425,"d96e77daa82c"],"current_status":"维持已闭","original_members_key":"OR210/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01","D247_actual_consumption":[6680,6680,"1d386734bb81","312b24e0d5b6"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02":{"filed_from":"OR210","primary":["OR210",301,301,"bc979a4145b3"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"16c9a79dca0c","value":"**R210-02 · E5 把局部赋值计入函数返回。** 两图在实际走 E5 时，action.returns 顺列 NS L70 的 mount_s *、L97 的 vfsmount_s *、L99 的 vfsmount_s *。固定 L97 只有 m = &child_mnt->mnt，含行尾 23 字节、短摘要 4c8f0620a391。L99 的 return m 为 11 字节、e936510a825d。内层 L70 和外层 L99 共两个函数返回，L96 判断真后 L97 给局部变量赋值一次。两路详细 probe 的 lookup_mnt_set、lookup_mnt 列可反证该角色差异。W02/03/05/06/08 的 E5 分别实际走 1/1/1/2/1 次。W03/E5 的 A L135 为 9c2d75f210f3，B L151 为 c086dfe5fb50。W06/E5 的 A L159 为 91b65dbf3903，B L154 为 a70089d6ba0e。E L47–48 的头及 L204、212、233、241 的正文照录了三项 returns。实际命中、值和穿越计数成立。 [NS L66–72](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L66-L72) [NS L94–99](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/namespace.c#L94-L99) [A L135](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L135) [B L151](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L151) [A L159](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/facts-and-boundaries.yaml#L159) [B L154](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk-paths.dot#L154) [E L204](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L204) [E L233](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/evidence.md#L233)"},"original_key":"R210-02 首笔实质诊断","within_original":[212,212],"navigation":["OR210",303,303,"492b4f374e4a"],"original_ledger_d245":{"origin":["D245",271,271,"febf87aa4d18"],"key":"/historical_signed_rows/CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02","type":"dict","value_short12":"871b959da6a0"},"predecessor_d246_diagnostic":{"origin":["D246",534,534,"965352e17e8e"],"key":"/document_first_diagnostics/CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02","type":"dict","value_short12":"5cccf9e68f37"},"predecessor_i246_current":["I246",426,426,"d653610e210d"],"current_status":"维持已闭","original_members_key":"OR210/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02","D247_actual_consumption":[6681,6681,"265dd56679e5","cc5cdefb0e4e"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03":{"filed_from":"OR210","primary":["OR210",305,305,"82257232c17f"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"977fb95852ba","value":"**R210-03 · M、T 的直接消费点缺本件行证。** T L64 直接声明 Debug 分支使用 -DDEBUG 并链接 TIME_OPT L16–23。T 的 L32–34 三份清单均未登记该路径，其余内嵌字段也没有该来源。原窗为 04510170d75f、242 字节、8 LF，T L64 本身短摘要 169cad34033c。T L53 用 NS L345、374 证明调用和实参次序，L62 用 NS L349 及 LIST L222 证明返回和尾插参数，L85 用 ERR 的 IS_ERR 实现，L122 引旧 E 头 L645–646。这些用途在 T 的现有 NS、LIST、ERR、E209 窗中各有缺口，ERR 仅登记 L26–29，旧 E 仅登记正文 L784、831。M L47–48 及 L92–93 列 A/B 成品的组计数、逐案/逐边与穿越结果，但 M 的版本、范围及内嵌记录中均无这两份成品的冻结摘要与取数行。M L46 的文件路径可导航。对各固定文本的独立回切支持这些数值与原命题。 [T L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L32-L34) [T L53–64](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L53-L64) [T L85](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L85) [T L122](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/kernel-mount-tree-pathwalk.md#L122) [TIME_OPT L16–23](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) [M L32–34](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L32-L34) [M L46–48](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L46-L48) [M L92–93](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/MANIFEST.md#L92-L93)"},"original_key":"R210-03 首笔实质诊断","within_original":[216,216],"navigation":["OR210",307,307,"7cb94ea2b546"],"original_ledger_d245":{"origin":["D245",272,272,"959dcdd98788"],"key":"/historical_signed_rows/CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03","type":"dict","value_short12":"03ecdb073d46"},"predecessor_d246_diagnostic":{"origin":["D246",535,535,"110555322e64"],"key":"/document_first_diagnostics/CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03","type":"dict","value_short12":"06481336a04f"},"predecessor_i246_current":["I246",427,427,"2aafdae858b3"],"current_status":"维持已闭","original_members_key":"OR210/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03","D247_actual_consumption":[6682,6682,"b0eba61ad5e9","7bd326a462f0"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01":{"filed_from":"OR211","primary":["OR211",258,258,"a94f7b55a98a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"d1b12205dac9","value":"**R211-01　自动变量的赋值与右值读取。** 两份模型在五条实际赋值处只给 kind=read。FC L141 由 fc->fs_private 初始化局部 ctx，DEV L65 由全局挂载的 mnt_sb 初始化局部 s，FC L150 由 root->d_sb 给局部 sb 赋值。W06、W08、S2、S3 各遇这三处。SU L446 与 FC L116 分别给两个不同栈帧的 sb 赋值，W05–W08 及 S1–S3 共七次成功路径各遇这两处。每路共 4+4+4+7+7=26 个局部赋值未单列。以 W06 为例，A211 L58 和 B211 L62 均把 FC L116 记成 read sb，同时写明 receiver=r、field=d_sb；源行为 sb = fc->root->d_sb，23 字节/1 LF/102e6c124eef。现有模型能给出 S 这个值，事件统计仅归入 read。FC L141、DEV L65、FC L150、SU L446 单行短摘要依次为 f460b8cf344e、c1508978ae13、0290d32cdd87、c7fa0d9cc208。W06 的 A/E6、E9 在 L205/208，B 的同格在 L200/227，E 双份抽样也应随两路核。另在 FC L65 首次写刚声明的自动变量 fc 时，before:null 与真正零分配的指针成员共用表示，FC L62 本无初值。[C281 L917-922](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L917-L922) [FC L61-65](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L61-L65) [FC L115-118](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L115-L118) [FC L139-153](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/fs_context.c#L139-L153) [DEV L65-68](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/devtmpfs.c#L65-L68) [SU L446](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/super.c#L446) [A211 L58](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L58) [B211 L62](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L62) [A211 L205](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L205) [A211 L208](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L208) [B211 L200](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L200) [B211 L227](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L227)"},"original_key":"R211-01 首笔实质诊断","within_original":[167,167],"navigation":["OR211",260,260,"c0c734d9cc1e"],"original_ledger_d245":{"origin":["D245",274,274,"a0a837c03d35"],"key":"/historical_signed_rows/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01","type":"dict","value_short12":"6a7611e81f98"},"predecessor_d246_diagnostic":{"origin":["D246",536,536,"36fbb96e153c"],"key":"/document_first_diagnostics/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01","type":"dict","value_short12":"43fac7897e82"},"predecessor_i246_current":["I246",429,429,"c574b87a1e36"],"current_status":"维持已闭","original_members_key":"OR211/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01","D247_actual_consumption":[6683,6683,"9ec5b04921a6","69eed031c5ca"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02":{"filed_from":"OR211","primary":["OR211",262,262,"1c7c6fb34f9a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"205d5b897ea8","value":"**R211-02　当批消费件的直接出处和可逆取数。** A211 和 B211 各自的 24 个版本清单都没有 ENO，但 W01/02/03/04、C01/C03 的实格使用 −22、−12、−16。源码位点使用宏名，ERR 仅定义编码转换。T211 已独立登记 ENO L18、22、28，三窗分别为 40/1/5ad3c59b34cb、49/1/9f55e9d072e9、43/1/e4a274862462。另核 3408 个当批登记窗，字节与摘要一致。有五条消费角色冲突：A211 L48 及 B211 L52 对 DC L108–129，A211 L123、B211 L127、E211 L219 对 LT L14，在消费索引记 actual_input，在源窗记 navigation。两份 E 样本头的 54 个 origin.pointer 都用 /coordinates/W案/E边。A 是数组，例如 W03/E1 的实际位置为 /coordinates/18（A211 L173）；B 是 TYPE → BAD_TYPE 的 E1 边中 W03 属性（B211 L152）。两份物理行及摘要正确，逻辑字段不能直接按所写路径取回。[C281 L939](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L939) [C281 L961](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L961) [C281 L998](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L998) [A211 L32-48](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L32-L48) [B211 L33-52](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L33-L52) [E211 L46-47](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/evidence.md#L46-L47) [A211 L173](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/facts-and-boundaries.yaml#L173) [B211 L152](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context-paths.dot#L152) [T211 L34-36](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/kernel-devtmpfs-mount-context.md#L34-L36) [ENO L18](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L18) [ENO L22](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L22) [ENO L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28)"},"original_key":"R211-02 首笔实质诊断","within_original":[171,171],"navigation":["OR211",262,262,"1c7c6fb34f9a"],"original_ledger_d245":{"origin":["D245",275,275,"990f28101801"],"key":"/historical_signed_rows/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02","type":"dict","value_short12":"e136b5469b9e"},"predecessor_d246_diagnostic":{"origin":["D246",537,537,"559ba4409319"],"key":"/document_first_diagnostics/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02","type":"dict","value_short12":"07fae9656141"},"predecessor_i246_current":["I246",430,430,"efa99863a84c"],"current_status":"维持已闭","original_members_key":"OR211/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02","D247_actual_consumption":[6684,6684,"32a400f68b66","83fc8b4f3c28"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03":{"filed_from":"OR211","primary":["OR211",266,266,"e889ad3f8d62"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"dd29738c83bf","value":"**R211-03　R205 两笔历史裁定的结论字面。** D211 L193、194 的 decision 都写“本席签闭”，两行短摘要 fc1013f7ed12、c2cff3ad8f51。I206 L318、319 的结论列原字都是“本次签闭”，各 86 字节/1 LF，短摘要依次 8aa5b77c299b、5e783c903696。AD206 L403、404 与对应 I206 原行逐字节相等。D206 L624、625 为作者冻结时待审格，I206 是 MYOS2-LEAD-002-CODEX-REVIEW-206（01a28c94-b819-7bc0-8a53-d0896face415）的后判，外层由 X16 发表。D211 正确保留了结论方向、原行指纹和各自时点，但展示的决定词发生替换。**判闭门**为两项分别按来源保留 decision 的原字段和值、待审冻结格、I206 原签署和 AD206 发表处。包括 D210 L184 的中间转述须按其自身实有键值对照。复查其他历史决定的字面及签名归属，本席已核的 I210 140 行原结论不得混入新时点。[C281 L988-990](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md#L988-L990) [D206 L624-625](https://github.com/08822407d/MyOS2/blob/f0a53e9be8cc/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml#L624-L625) [AD206 L403-404](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L403-L404) [AD206 L468](https://github.com/08822407d/MyOS2/blob/70b7e93051d2/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FS-TYPE-REGISTRY-206-review.md#L468) [D210 L184](https://github.com/08822407d/MyOS2/blob/70ec23a6e021/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml#L184) [D211 L193-194](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L193-L194)"},"original_key":"R211-03 首笔实质诊断","within_original":[175,175],"navigation":["OR211",266,266,"e889ad3f8d62"],"original_ledger_d245":{"origin":["D245",276,276,"755f7c2d3665"],"key":"/historical_signed_rows/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03","type":"dict","value_short12":"de893ffd55a5"},"predecessor_d246_diagnostic":{"origin":["D246",538,538,"f2a5778f89c9"],"key":"/document_first_diagnostics/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03","type":"dict","value_short12":"aba23d2b39ac"},"predecessor_i246_current":["I246",431,431,"f0dbb43c6c77"],"current_status":"维持已闭","original_members_key":"OR211/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03","D247_actual_consumption":[6685,6685,"bc43a5d09a4f","d5f6be8cd8e5"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01":{"filed_from":"OR212","primary":["OR212",272,272,"5e7eb91df8b1"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"6bc1cd057bfc","value":"**R212-01 本批新增开放文档。** 合同 E2/E7 要求 find_inode_fast 的实际返回分别落在锚终止或归属命中的边上。两图的逐案事件有正确的 IN L259 或 L257 返回，但现在全部被划给其后的 E10 或 E9。例如 W01 的 E2 仅覆盖事件 20，事件 23 才从 find_inode_fast 返 NULL，落入 E10 的 21–28。W04 的 E7 覆盖 30–31，返回 I1 的事件 32 落入 E9 的 32–45。下表给出全量实取，表内的 A、B 两个行号分别为合同应属边和冻稿实载返回的边。 [C282 L445–454](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L445-L454) [IN L257–259](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/vfs/inode.c#L257-L259) [A212 L1658](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1658) [A212 L1666](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1666) [B212 L1689](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1689) [B212 L1761](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1761)"},"original_key":"R212-01 首笔实质诊断","within_original":[179,179],"navigation":["OR212",272,272,"5e7eb91df8b1"],"original_ledger_d245":{"origin":["D245",278,278,"1a503f19b380"],"key":"/historical_signed_rows/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01","type":"dict","value_short12":"8e043f3aac71"},"predecessor_d246_diagnostic":{"origin":["D246",539,539,"74a0f205d103"],"key":"/document_first_diagnostics/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01","type":"dict","value_short12":"4ab99279b77d"},"predecessor_i246_current":["I246",433,433,"ebe00b1e9f8c"],"current_status":"维持已闭","original_members_key":"OR212/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01","D247_actual_consumption":[6686,6686,"20a36c45f962","e453b0f48b79"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02":{"filed_from":"OR212","primary":["OR212",287,287,"7a8082bfae7c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"ba1a7a887f9d","value":"**R212-02 本批新增开放文档。** C01、C02、C03 都是合同直接调用。冻结 C 组的四个 call 行为两次 find_inode_fast、一次在 direct 帧进入 I_BDEV、一次在 I_BDEV 内调 BDEV_I。前三案各有一次顶层返回，实际内部返回三次。C01/C02 从 ilookup 参数开始计，C03 却把夹具调用入口也计作 call。因此四为原稿 call 行数，同一列混合了一个入口与三个内部调用。A、B 的 C 标签与 M L179/183、T L194/198 均带这份口径。 [C282 L399–400](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L399-L400) [C282 L433–439](https://github.com/08822407d/MyOS2/blob/435d601a7cec/agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md#L433-L439) [A212 L1607–1613](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1607-L1613) [A212 L1624–1629](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1624-L1629) [A212 L1643–1652](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1643-L1652) [B212 L1655–1664](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1655-L1664) [M212 L179–183](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md#L179-L183) [T212 L194–198](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L194-L198)"},"original_key":"R212-02 首笔实质诊断","within_original":[194,194],"navigation":["OR212",287,287,"7a8082bfae7c"],"original_ledger_d245":{"origin":["D245",279,279,"26d0eab05091"],"key":"/historical_signed_rows/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02","type":"dict","value_short12":"d752e6c0dc5d"},"predecessor_d246_diagnostic":{"origin":["D246",540,540,"2ea246367b6f"],"key":"/document_first_diagnostics/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02","type":"dict","value_short12":"aae82f9458b4"},"predecessor_i246_current":["I246",434,434,"cdc79b8c4342"],"current_status":"维持已闭","original_members_key":"OR212/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02","D247_actual_consumption":[6687,6687,"4e97209df20e","00f1f3ea0ce2"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03":{"filed_from":"OR212","primary":["OR212",291,291,"c977d8e5341c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"cfa21a720774","value":"**R212-03 本批新增开放文档。** T212 L149 先列 i_ino、i_rdev、bd_dev，紧接着称 bdev_add “依次写这三处号码”。按这个指代，首尾次序与真实 BD L153–155 相反。真实顺序是 Aᵢ.bd_dev、Iᵢ.i_rdev、Iᵢ.i_ino，最后一写才将设备号转换为 inode 的 ulong。两图 S3/S5/S7 的事件、结果及 P2 Q4 的字节均给出正确顺序。判闭须在正文独立列出三字段的写序、各自前后值和类型，分开分配后仍为零的三字段与发布的三步，逐案对回两图三段和 Q4。 [T212 L149–154](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md#L149-L154) [BD L151–157](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/bdev.c#L151-L157) [A212 L1028–1039](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1028-L1039) [A212 L1130–1141](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1130-L1141) [A212 L1232–1243](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml#L1232-L1243) [B212 L1040–1051](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1040-L1051) [B212 L1142–1153](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1142-L1153) [B212 L1244–1255](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot#L1244-L1255) [E212 L721–728](https://github.com/08822407d/MyOS2/blob/3c125777367a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md#L721-L728)"},"original_key":"R212-03 首笔实质诊断","within_original":[198,198],"navigation":["OR212",291,291,"c977d8e5341c"],"original_ledger_d245":{"origin":["D245",280,280,"6cc6944c2093"],"key":"/historical_signed_rows/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03","type":"dict","value_short12":"4110fe25925c"},"predecessor_d246_diagnostic":{"origin":["D246",541,541,"a967f848f409"],"key":"/document_first_diagnostics/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03","type":"dict","value_short12":"2ba7c4bfe617"},"predecessor_i246_current":["I246",435,435,"6238ff77de2c"],"current_status":"维持已闭","original_members_key":"OR212/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03","D247_actual_consumption":[6688,6688,"c00b4e9b6adc","77bcc57eec1f"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01":{"filed_from":"OR213","primary":["OR213",264,264,"2a996c00091b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"135c6403aab4","value":"**R213-01 本次新增开放文档。** W08 在 MAP L116 见 p=NULL，E2 从事件 13 负责至事件 14 的顶层返回。A L2963、B L2943 的末行均明确给出 kobj_s * NULL。但 A L3065、B L2991 该格第二次 SCAN 到达、全路径第 4 实次的 top_return 为 NOT_RETURNED。两行短值 79165422a10d、fef72e706371。E L1345、1375 原样投影，短值 f1cadfa04b02、727e82c1e8c3。D L1976 的 W08 结果正确，并引用了这两格。另一条实际空出口 W06 E6 已给 NULL。后继独审须各自从 MAP L116/137、两份事件尾、两图 E2/E6/E7/E8/E9 的实际区间和有类型返回核回，并同步核满两份 27 格的头/原格/正文和 D 的见证，再签闭。原 72/43/29/68 与 27/17/10/39 分母保留。[MAP L132–138](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L132-L138) [A L2962–2963](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2962-L2963) [B L2942–2943](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2942-L2943) [A L3065](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L3065) [B L2991](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2991) [E L1345](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1345) [E L1375](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md#L1375) [D L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976)"},"original_key":"R213-01 首笔实质诊断","within_original":[170,170],"navigation":["OR213",264,264,"2a996c00091b"],"original_ledger_d245":{"origin":["D245",282,282,"a50bfbec4be1"],"key":"/historical_signed_rows/CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01","type":"dict","value_short12":"8a1ae13f700d"},"predecessor_d246_diagnostic":{"origin":["D246",542,542,"a901659a6444"],"key":"/document_first_diagnostics/CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01","type":"dict","value_short12":"f7f66fb763c7"},"predecessor_i246_current":["I246",437,437,"c4e189d99599"],"current_status":"维持已闭","original_members_key":"OR213/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01","D247_actual_consumption":[6689,6689,"6b0a089cb57e","2e3718ae57a4"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02":{"filed_from":"OR213","primary":["OR213",266,266,"49438d40a6d0"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"c829d6aa9f41","value":"**R213-02 本次新增开放文档。** 两图每一笔 write 都用了布尔 equal。S1 事件 17 的 P(Wide,0).get 明记原值为 UNSPECIFIED_KMALLOC_BYTES，却与已知值相异的一笔写共用 equal=false。固定 MAP L54 的 kmalloc 未给旧字节赋值。两图各自共有 25 笔这种写，另有 70 笔 NOT_ASSIGNED 局部首次赋值。说明只说按事件行计算，M/T 的等值写总数没有说明可比旧值的分母。已给定旧值而可比较的 S/W/C 分别为 562/29/4，已知同值均为 0。S 有 25 笔分配旧字节未指定及 24 笔局部首次赋值，W/C 的首次赋值为 43/3。这不影响已知字段的后值、登记和查找结果。判闭须将已知同值、已知异值、未指定前态和首次赋值分列，或明确定义旧布尔为“已证同值”并给出可比/不可比分母。复算两图、M/T 所用统计，使四种口径可以按行重开。[MAP L54–63](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/base/map.c#L54-L63) [A L1608](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L1608) [A L2418](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2418) [B L1607](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L1607) [B L2420](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2420) [M L257–264](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md#L257-L264) [T L527–534](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md#L527-L534)"},"original_key":"R213-02 首笔实质诊断","within_original":[172,172],"navigation":["OR213",266,266,"49438d40a6d0"],"original_ledger_d245":{"origin":["D245",283,283,"47f77f63eb55"],"key":"/historical_signed_rows/CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02","type":"dict","value_short12":"205797844914"},"predecessor_d246_diagnostic":{"origin":["D246",543,543,"e4cb713a562a"],"key":"/document_first_diagnostics/CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02","type":"dict","value_short12":"a3d801ad855e"},"predecessor_i246_current":["I246",438,438,"2976ccbad255"],"current_status":"维持已闭","original_members_key":"OR213/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02","D247_actual_consumption":[6690,6690,"ef3d5c7f025c","1fb66e5b0071"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03":{"filed_from":"OR213","primary":["OR213",268,268,"28e11067c637"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"72149299203b","value":"**R213-03 本次新增开放文档。** D L1976 的 U213-01 静态见证给两路 W01、W02、W04、W05、W07 都写入 examined=[]。逐案回到它自身标明的 A L2609/2642/2708/2763/2915 与 B L2604/2635/2697/2750/2898，真实检查结点分别为 1、1、4、3、1 个。W05 确实先查 console、tty，才到 Alias。D 的同名字段在 W06、W08 则完整保存 10、1 笔，没有标明其他五案省略该字段。两个来源各有 10 笔实查在 D 的五个空数组中丢失。D 的 selected、out、顶层返回、桶、终点、S1 插入与所引实取边均已核准。判闭须从两份冻结原图逐案还原，完整列出实际 examined，或将省略字段与实查为空明确区分，并核所有实际消费。U213-01 的运行观察门仍为 needs_evidence。 [D L1976](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml#L1976) [A L2708](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2708) [A L2763](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml#L2763) [B L2697](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2697) [B L2750](https://github.com/08822407d/MyOS2/blob/ec37b2660cd3/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot#L2750) [C283 L429](https://github.com/08822407d/MyOS2/blob/c65c97b5e1a8/agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md#L429)"},"original_key":"R213-03 首笔实质诊断","within_original":[174,174],"navigation":["OR213",268,268,"28e11067c637"],"original_ledger_d245":{"origin":["D245",284,284,"135d45ed20ed"],"key":"/historical_signed_rows/CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03","type":"dict","value_short12":"4f5af3c86cf9"},"predecessor_d246_diagnostic":{"origin":["D246",544,544,"d1d25bfbd140"],"key":"/document_first_diagnostics/CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03","type":"dict","value_short12":"7bc7aca72435"},"predecessor_i246_current":["I246",439,439,"79e5a001e662"],"current_status":"维持已闭","original_members_key":"OR213/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03","D247_actual_consumption":[6691,6691,"b0ffc45ce919","ecff4cb00a57"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01":{"filed_from":"OR214","primary":["OR214",262,262,"1b30894f23d3"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"36854bdaebef","value":"**R214-01 本批新增开放文档。** T L1169、1170、1176、1177 把宏实参写成 READ_ONCE(&J.first) 或 READ_ONCE(&K.first)。HL L120 实际传入 h->first，RO L45–52 的原语对这个左值取地址。应分别记录字段左值 J.first/K.first、槽地址 &J.first/&K.first、读取的 HList_s * 及取反后的 int。迁移前从 J、K 读 &C、NULL，返回 0、1；迁移后读 NULL、&C，返回 1、0。两图相应读为 A L920/923/957/960、B L886/889/923/926，数据和 int 正确。判闭需逐字核四个操作数及返回；复核正文和任何实际复述处与 HL/RO 一致。[T L1169–1177](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md#L1169-L1177) [HL L119–121](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/hash_list.h#L119-L121) [RO L45–52](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/rwonce.h#L45-L52) [A L919–924](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L919-L924) [A L956–961](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L956-L961) [B L885–890](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L885-L890) [B L922–927](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L922-L927)"},"original_key":"R214-01 首笔实质诊断","within_original":[171,171],"navigation":["OR214",262,262,"1b30894f23d3"],"original_ledger_d245":{"origin":["D245",286,286,"7fe8b09f902f"],"key":"/historical_signed_rows/CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01","type":"dict","value_short12":"851f6cb69e83"},"predecessor_d246_diagnostic":{"origin":["D246",545,545,"c194764ea4d5"],"key":"/document_first_diagnostics/CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01","type":"dict","value_short12":"bc97404bd35f"},"predecessor_i246_current":["I246",441,441,"a28e3e5f185b"],"current_status":"维持已闭","original_members_key":"OR214/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01","D247_actual_consumption":[6692,6692,"bf3ab7bbc8fa","3205900dc446"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02":{"filed_from":"OR214","primary":["OR214",264,264,"0835db67c110"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"93e8c650dc17","value":"**R214-02 本批新增开放文档。** C284 L970 要求 D 在静态见证只留部分步骤时提供 omitted_fields 与完整实物的键。D L3202–3213 每路 S3/S4/S5/W04/W06/W07 共六案，ordered_actions 从 9/9/10/19/19/19 步中分别只列 6/7/8/11/11/11 步，十二个见证均缺 omitted_fields。每路真实 85 步，摘录 54 步。例如 W04 摘录 3、4、7、9、11、13、14、16、17、18、19，另有入口 1、内部调用 2/6/15、测试 5/12、局部保存 8/10。D 的 result 定位到状态行；完整事件另在 A L758–776、B L736–754。W 见证给出全部七个图格，可分别看见五实取和两零格。判闭需对十二个见证给出真实收录与省略字段/步骤以及完整事件位置，或改为完整逐步投影后明确无省略。按每路每案复查操作数、次序、条件、图格以及返回。U214-01 保留原技术观察门。[C284 L970](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L970) [D L3200–3213](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml#L3200-L3213) [A L756–776](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml#L756-L776) [B L735–754](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot#L735-L754) [C284 L1149](https://github.com/08822407d/MyOS2/blob/00e629e46a3a/agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md#L1149)"},"original_key":"R214-02 首笔实质诊断","within_original":[173,173],"navigation":["OR214",264,264,"0835db67c110"],"original_ledger_d245":{"origin":["D245",287,287,"6ee76af49872"],"key":"/historical_signed_rows/CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02","type":"dict","value_short12":"4a05086a7f25"},"predecessor_d246_diagnostic":{"origin":["D246",546,546,"76aec5b41cc7"],"key":"/document_first_diagnostics/CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02","type":"dict","value_short12":"eb18a30a6048"},"predecessor_i246_current":["I246",442,442,"f3e86c65c76b"],"current_status":"维持已闭","original_members_key":"OR214/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02","D247_actual_consumption":[6693,6693,"41895337bf22","8397efb2f912"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01":{"filed_from":"OR215","primary":["OR215",301,301,"f3d70f07312c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"90ae130c16bf","value":"**R215-01 本批新增开放文档。** 两图把 IS_ERR_VALUE 的 macro_result 类型填 bool。A 的直接位置为 L602、667、706、779、823、870、986，B 为 L590、647、682、747、787、830、955。每图六个非零 W 案和独立 C02 共七处。ERR L18–20 展开为两个 size_t 的关系比较 >=，C 关系运算结果为 int 0 或 1。ERR L36–39 的 IS_ERR 才按函数返回类型转换为 bool，TYP L46 将 bool 定义为 _Bool。普通 &Q 与错误指针两条分支的真值正确，long −6 和包装器 int −6 也正确。签闭须从两份冻结事件逐项分开比较结果与函数返回，核普通、错误、独立 C02 的索引与实际复述。[ERR 比较与函数返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/err.h#L15-L39) [bool 定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/types.h#L46-L46) [A 普通分支实例](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L601-L604) [B 独立 C02 实例](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L954-L957)"},"original_key":"R215-01 首笔实质诊断","within_original":[207,207],"navigation":["OR215",301,301,"f3d70f07312c"],"original_ledger_d245":{"origin":["D245",289,289,"d6820b3041a1"],"key":"/historical_signed_rows/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01","type":"dict","value_short12":"f17d46d74dc5"},"predecessor_d246_diagnostic":{"origin":["D246",547,547,"b92c7bc8ffbf"],"key":"/document_first_diagnostics/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01","type":"dict","value_short12":"e66d4f487882"},"predecessor_i246_current":["I246",444,444,"3ef3621e414c"],"current_status":"维持已闭","original_members_key":"OR215/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01","D247_actual_consumption":[6694,6694,"922ba35f865c","ab8aa3e1bc62"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02":{"filed_from":"OR215","primary":["OR215",303,303,"ca5c342c28a8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"46e8fff882ff","value":"**R215-02 本批新增开放文档。** T L350 把 dev_t 8388611、fmode_t 1 写成 C02 调用 disk_scan_partitions 的实参。GH L46 的第一个形参是 gendisk_s *disk，C285 L838 给出 &G；到 GH L56 才以 disk_devt(disk)、mode 调 blkdev_get_by_dev。A L978/L982、B L947/L951 分别载有外层调用和内层查询的实际参数。签闭须逐行区分包装器的 &G/1、查询的 8388611/1、查询指针、long 和两层 int，继续保留 C02 无登记返回、W02 未调用。[T 的 C02 陈述](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L349-L350) [两层不同的调用签名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/block/genhd.c#L46-L58) [A 的两次调用](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml#L977-L983) [B 的两次调用](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot#L946-L952)"},"original_key":"R215-02 首笔实质诊断","within_original":[209,209],"navigation":["OR215",303,303,"ca5c342c28a8"],"original_ledger_d245":{"origin":["D245",290,290,"9feeda80a39f"],"key":"/historical_signed_rows/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02","type":"dict","value_short12":"9d06f4a7e518"},"predecessor_d246_diagnostic":{"origin":["D246",548,548,"63db03eaf170"],"key":"/document_first_diagnostics/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02","type":"dict","value_short12":"8b2d4ca5c3a1"},"predecessor_i246_current":["I246",445,445,"0abfb35f7375"],"current_status":"维持已闭","original_members_key":"OR215/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02","D247_actual_consumption":[6695,6695,"59778d41f24a","862f4298fe71"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03":{"filed_from":"OR215","primary":["OR215",305,305,"df738465767f"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"8dd96ea82d38","value":"**R215-03 本批新增开放文档。** 旧 64 个技术 ID 已逐项重新打开。U197-01 的 D L4797 与 E L4732 都把 OD197 L40 指作原技术待证，路径是 source_uses/new_gap_contract/data。L40 的 592 字节内嵌的是合同数据，其中只有 qualified_id 与 reopen_when。实际冻结登记在 197 原 D L251–252 的 new_technical_gaps[0]，L252 为 974 字节、1 LF、SHA-256 短 12 为 44a31fb5f001，登记了 12 个字段，含 status、current_disposition、premises、known、unknown、impact 和两个阻断布尔值。另有 U209-01 的 D L4815 把见证内 H_and_cursor_neighbors.C.next（值 a）列入 individual_gate_fields，漏列原根字段 authority 和两个运行/有界推断的阻断字段。其余原字节保全不消除指定索引的归属缺口。签闭须逐个从 64 个旧 ID 实际技术登记提取原键，分层注明授权、证据、阻断、重开与见证，记录真实缺键及物理行，对 D 与 E 各自重开。计数与原技术门继续有效。[197 合同摘录](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L40-L40) [197 原始技术登记](https://github.com/08822407d/MyOS2/blob/cc6afad68774/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml#L251-L252) [209 的根授权与见证](https://github.com/08822407d/MyOS2/blob/c1aa06f3db5c/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml#L1210-L1210) [D 的 197 指针](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4797-L4797) [E 的 197 指针](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4732-L4732)"},"original_key":"R215-03 首笔实质诊断","within_original":[211,211],"navigation":["OR215",305,305,"df738465767f"],"original_ledger_d245":{"origin":["D245",291,291,"b6019a77eb84"],"key":"/historical_signed_rows/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03","type":"dict","value_short12":"75078625eab4"},"predecessor_d246_diagnostic":{"origin":["D246",549,549,"788822050e90"],"key":"/document_first_diagnostics/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03","type":"dict","value_short12":"86d7dbba70ae"},"predecessor_i246_current":["I246",446,446,"168d109bd869"],"current_status":"维持已闭","original_members_key":"OR215/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03","D247_actual_consumption":[6696,6696,"c84a34add1ad","971623daa6f1"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04":{"filed_from":"OR215","primary":["OR215",307,307,"036e46a32931"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"10b8ad8a5cba","value":"**R215-04 本批新增开放文档。** T L363 陈述当批已分别取案名、结果、十五个调用、十二个完整动作补正，并陈述新增 U215-01。T L308 的 historic_items 只列 C285 L859–977、I214 L143–147/L171–179 和 E L4172–4175 的四个宏记录。对来源用途查得前者是“历史状态与判闭条件”，后者是“本次四次宏实参的实物与值”。历史合同与上一批裁定可证要求，四个宏记录可证该四次读取。本轮的 37+37 条有值关系、十五个调用、十二个补正及 U215 门各有不同的已冻实物，T 的这个消费位置缺它们的当批来源和用途。签闭须给各个断言补现行冻结对象键及实际范围，分开历史条件、当批数据与交叉核对。[T 的消费索引](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L308-L308) [T 的复述](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L361-L363) [当批 D 的实际对象](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4845-L4917) [E 的逐处证据](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4106-L4194)"},"original_key":"R215-04 首笔实质诊断","within_original":[213,213],"navigation":["OR215",307,307,"036e46a32931"],"original_ledger_d245":{"origin":["D245",292,292,"90e167b1f31f"],"key":"/historical_signed_rows/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04","type":"dict","value_short12":"a23adf227610"},"predecessor_d246_diagnostic":{"origin":["D246",550,550,"63943455ec98"],"key":"/document_first_diagnostics/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04","type":"dict","value_short12":"d9d827570d97"},"predecessor_i246_current":["I246",447,447,"473c4c226e6e"],"current_status":"维持已闭","original_members_key":"OR215/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04","D247_actual_consumption":[6697,6697,"096392548319","ae8dfe088aa6"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01":{"filed_from":"OR216","primary":["OR216",280,280,"1e7a30c90db5"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"3438daaa0b55","value":"CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01　本批新增开放文档。S1、C01/range/op1、C02/tail_head/op1、C02/head_tail/op1 的 v001 在两图都把夹具入口写为 C286 L751–766。这段给 W 的输入和六笔准备写。S1 实参 B..C 来自 L770，C01 和 C02 的两个独立副本来自 L772。A216 原事件行依次 731、1003、1169、1263；B216 为 700、951、1106、1193。两图总计八条错引，实际轨迹与指针值已经通过。T216 L1085–1091 的七行 W 汇报准备写数及同值数，但行末“两图操作键”各只给删除窗。例如 W03 给 A216 L219–272、B216 L271–322，准备六笔分别在 A216 L206–218、B216 L260–270。头部总表有这些准备窗。具名判闭需逐案区分夹具身份与 DL 的实现行，核两图八个 v001 的实参和真实来源，然后将七个 W 行各自的准备/删除数字与两份冻结图的正确操作窗一一对应。"},"original_key":"R216-01 首笔实质诊断","within_original":[188,188],"navigation":["OR216",158,158,"31e1eb0d5b57"],"original_ledger_d245":{"origin":["D245",294,294,"ccb4563b9b6e"],"key":"/historical_signed_rows/CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01","type":"dict","value_short12":"102209021e53"},"predecessor_d246_diagnostic":{"origin":["D246",551,551,"492fae59358b"],"key":"/document_first_diagnostics/CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01","type":"dict","value_short12":"c350fc7fad42"},"predecessor_i246_current":["I246",449,449,"42ace5cf0617"],"current_status":"维持已闭","original_members_key":"OR216/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01","D247_actual_consumption":[6698,6698,"faaf5487a2ee","dfc6f76925b7"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02":{"filed_from":"OR216","primary":["OR216",282,282,"b2f2c7ebb4de"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"79f87bb7d33d","value":"CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02　本批新增开放文档。C286 L885 允许 U216-01 使用摘要及全件键，并要求准确列出省略字段和步骤。D216 L3737–3764 两图各 14 案，共 42 个操作摘要。每项保留 before、after、return、事件编号与真实来源，keys 中列 operation_result；omitted_fields 却仅列“各事件的完整载荷，按事件键读回冻结图”。原 operation_result 的 operation、args 在 42 项中均未展开。12 次 bulk 的 partition_order、10 次 delete 的 visited/traversal/terminal 也未在各自的摘要操作对象展开，14 次 pop 与 6 次 move 同样漏列省略的实参。"},"original_key":"R216-02 首笔实质诊断","within_original":[190,190],"navigation":["OR216",159,159,"55b1cb8e3719"],"original_ledger_d245":{"origin":["D245",295,295,"23e4995d61d6"],"key":"/historical_signed_rows/CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02","type":"dict","value_short12":"3abb0f1431fb"},"predecessor_d246_diagnostic":{"origin":["D246",552,552,"98ffe54522fc"],"key":"/document_first_diagnostics/CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02","type":"dict","value_short12":"fa0e51424292"},"predecessor_i246_current":["I246",450,450,"355c3303514a"],"current_status":"维持已闭","original_members_key":"OR216/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02","D247_actual_consumption":[6699,6699,"880ebd3f4524","5e00a37fcc82"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01":{"filed_from":"OR217","primary":["OR217",272,272,"29fee60cecc9"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"56c3c8cde19c","value":"**R217-01 本批新增开放文档。** C287 L334 要求各件的实际用途有本件固定行窗。A217 的八案 E5/E6 在 L43–44、58–59、73–74、88–89、103–104、118–119、133–134、148–149 都把 P:87-91,189-196 列为 implementation。B217 L88–95、98–105 的 16 个案属性同样引用。A 的来源表 L26–28 和 B 的 L27–29 只登记该段的 P196，缺少 P189–195 的 239 B、7 LF、6a007a496377。该段含注释 switch、case、桥条件及空行，L196 才是活动调用。T 的来源登记无法给两份图各自补齐。签闭时须按两图各 8 × 2 处回查，给实际依据登记对应物理窗与用途，或把活动语句与注释导航明确拆分。八案的厂商、设备数值与活动路径已核回。"},"original_key":"R217-01 首笔实质诊断","within_original":[181,181],"navigation":["OR217",272,272,"29fee60cecc9"],"original_ledger_d245":{"origin":["D245",297,297,"b463ca2079a5"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01","type":"dict","value_short12":"e6812729933d"},"predecessor_d246_diagnostic":{"origin":["D246",553,553,"9ebdab7ed5e3"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01","type":"dict","value_short12":"6df1d9128a8e"},"predecessor_i246_current":["I246",452,452,"60fe4401a00f"],"current_status":"维持已闭","original_members_key":"OR217/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01","D247_actual_consumption":[6700,6700,"0e417975ff9e","6336bc2f394b"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02":{"filed_from":"OR217","primary":["OR217",274,274,"d5f59ce6774b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"e97b49ab6d1e","value":"**R217-02 本批新增开放文档。** E217 L332 主张 I216 整件在 AD216 唯一嵌入，以 I216 L219–381 和 AD216 L311–473 支持 163 项索引。E 本件 L27–31 未列 I216，AD216 仅列 L264–265、274–284、288–305、462–477。索引的 L311–461 未登记，计 15161 B、151 LF、e360a8925f36。E 也没有把这段声明的来源指向 D217 L32 的 review_base，自己的 D217 来源窗不含该行。原签唯一性与数字经本席直接核实。签闭时为 E 本次用途注明整件比对与实际签行，或准确标明据 D217 的具名转引及所取原行，并单列本文导航用途。"},"original_key":"R217-02 首笔实质诊断","within_original":[183,183],"navigation":["OR217",274,274,"d5f59ce6774b"],"original_ledger_d245":{"origin":["D245",298,298,"05fd0f6a4ec0"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02","type":"dict","value_short12":"b29400e5e361"},"predecessor_d246_diagnostic":{"origin":["D246",554,554,"bd178a71ce09"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02","type":"dict","value_short12":"3bb2e85b5890"},"predecessor_i246_current":["I246",453,453,"c28c5d48c606"],"current_status":"维持已闭","original_members_key":"OR217/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02","D247_actual_consumption":[6701,6701,"bbbe8752be41","ca91ade02648"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03":{"filed_from":"OR217","primary":["OR217",276,276,"103cf0d73b21"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"ef955fc76a48","value":"**R217-03 本批新增开放文档。** C287 L330 要求 D 的两图六份静态见证按实际写明展示、定位及省略的内容。D217 L120–125 都给出 S 八字段、S/X 返回、X 状态与选支和八个有类型格，也列出逐读、初值/写事件、Xword 与包装器。原图另有 S.helper_returns 的四个有类型条目（含 void 的 no_value）、X.uses_output_word_for_length=false 及每个格的 implementation。六份样本自己的省略说明未覆盖这些字段。以 W02 为例，A217 L51–52、54–61，B217 L128 与 L49、59、69、79、89、99、109、119 均可直接取到。六个样本内 48 个 case_input 确实取自冻结图，分别指合同 L252、255、258。D 的合同登记在 L277–330，不能把图内转携的地址当作 D 直接重开的夹具。签闭只需按六份样本核明哪些值实际显示、哪些端点与行是导航、哪些关键字段留在图中，保留原值或确定的取回位置。U217-01 的技术门与静态数值成立。"},"original_key":"R217-03 首笔实质诊断","within_original":[185,185],"navigation":["OR217",276,276,"103cf0d73b21"],"original_ledger_d245":{"origin":["D245",299,299,"828570bad37d"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03","type":"dict","value_short12":"147241e5e2ef"},"predecessor_d246_diagnostic":{"origin":["D246",555,555,"cfb1bda19e35"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03","type":"dict","value_short12":"e6181e272d1c"},"predecessor_i246_current":["I246",454,454,"d68beb13133c"],"current_status":"维持已闭","original_members_key":"OR217/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03","D247_actual_consumption":[6702,6702,"333fef32f09f","d8c22ad252c1"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01":{"filed_from":"OR218","primary":["OR218",293,293,"6a3115fd872f"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"cd19e9333f5f","value":"**R218-01 本批新增开放文档。** E218 L248、251 报告 216、217 各由原作者和 X16 两套留件回读。L251 是 3422 B、1 LF、225d3f1743a2，列出了 24 个对象/经办组合。E218 L25、27–54、55–82、83–110 仅为 216 的 D/E 登记固定成品。216 的 M/T/A/B 在两套矩阵中占八格，却没有四件的固定路径、Blob、范围和摘要。渠道名加 active-0.json 等叶名也不能在本件内唯一确定两套留件的根；G04216 与 G04217 指向同轮 lead 的回读。此缺口独立于已签闭的 I216 嵌入问题。"},"original_key":"R218-01 首笔实质诊断","within_original":[203,203],"navigation":["OR218",293,293,"6a3115fd872f"],"original_ledger_d245":{"origin":["D245",301,301,"d46f29b0bf92"],"key":"/historical_signed_rows/CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01","type":"dict","value_short12":"e5e6d74ba79d"},"predecessor_d246_diagnostic":{"origin":["D246",556,556,"313b9e9c93f1"],"key":"/document_first_diagnostics/CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01","type":"dict","value_short12":"72881e164f06"},"predecessor_i246_current":["I246",456,456,"6e5acc3fde8e"],"current_status":"维持已闭","original_members_key":"OR218/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01","D247_actual_consumption":[6703,6703,"de36969c8e77","9a25c6f88204"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02":{"filed_from":"OR218","primary":["OR218",297,297,"9ef82aeeafc4"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a7a52efb8b07","value":"**R218-02 本批新增开放文档。** M218 L265 落款上海 10:23:55，原行短摘要 00006d0b5f04。L192 纳入同日 10:23:58.852 的原生用量样本，原行 359b72a17eed。作者原生零起 478 的 token_count 与该样本数值相符。485 于 10:24:15.116 返回六件已生成，501 于 10:24:40.681 返回交回复查通过。作者 G04 已验明这份同一成品。落款时刻早于其中所载的实取样本，不能据该时刻定位完整 M 的最终签署。判闭门为按原生资料分列原落款、用量样本、实际成品生成和具名确认的先后与各自含义，在后件保存更正。[用量](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md#L192) [落款](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/MANIFEST.md#L265)"},"original_key":"R218-02 首笔实质诊断","within_original":[207,207],"navigation":["OR218",297,297,"9ef82aeeafc4"],"original_ledger_d245":{"origin":["D245",302,302,"12e73c25f741"],"key":"/historical_signed_rows/CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02","type":"dict","value_short12":"bd6d1f478251"},"predecessor_d246_diagnostic":{"origin":["D246",557,557,"b3c1f8810478"],"key":"/document_first_diagnostics/CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02","type":"dict","value_short12":"cc11b49d08a3"},"predecessor_i246_current":["I246",457,457,"8489a45dc487"],"current_status":"维持已闭","original_members_key":"OR218/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02","D247_actual_consumption":[6704,6704,"7dca6af372fb","6bea1c557635"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03":{"filed_from":"OR218","primary":["OR218",299,299,"cfd32a3ebf4c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"66f570e69140","value":"**R218-03 本批新增开放文档。** D218 L436 的 U211-01 条目可回开 OD211 L201 /new_technical_gap。该行 27090 B、1 LF、21e8c5561356。原门中 A211、B211 的 C01 分别在 static_witnesses 的索引 6、13。每份 context/source_text 及 modeled_mount/mnt_devname/selected_text 都是实际存在的 str 空串，合计四处。D218 的 explicit_null_boolean_empty 列出了这两份的 copied_octets 空列表及 owned_separately=true，却没有这四个空串，也未说明 empty 所涵盖的类型。原门指针有效，四个值均可取回。判闭门限本条，明确这个摘录的类型范围并给四个空串的原键和值，或将四键列入摘录，再区分 null、空容器、空字符串与缺键。U211-01 技术状态保持。[本批摘录](https://github.com/08822407d/MyOS2/blob/de0a3519c60a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml#L436) [原门](https://github.com/08822407d/MyOS2/blob/65bdd0f9361d/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml#L201)"},"original_key":"R218-03 首笔实质诊断","within_original":[209,209],"navigation":["OR218",299,299,"cfd32a3ebf4c"],"original_ledger_d245":{"origin":["D245",303,303,"bd3ebe6aab37"],"key":"/historical_signed_rows/CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03","type":"dict","value_short12":"1cd987d53b47"},"predecessor_d246_diagnostic":{"origin":["D246",558,558,"3f76296e453b"],"key":"/document_first_diagnostics/CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03","type":"dict","value_short12":"127ba2824b9a"},"predecessor_i246_current":["I246",458,458,"a828c4e9541b"],"current_status":"维持已闭","original_members_key":"OR218/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03","D247_actual_consumption":[6705,6705,"4449d6f58d0b","7ff7a9fb5526"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01":{"filed_from":"OR219","primary":["OR219",238,238,"f6c6ad8a273f"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"f0e6756e0145","value":"**R219-01 本批新增开放文档。** EXEC-79 交回单 public_summary（整单 SHA 短12 0e7c19d6817e）和 PR17 唯一原评 7879771399 都写“三个样本各 24/18/6/18”。每图 W02、W05、W08 各自实际都是 8/6/2/6，将三案合在一张图才有 24/18/6/18。原评在 G00 后唯一新增，六件数据与两图样本本身正确。判闭需在后件具名指回同一单和原评，分别写出两图逐案与三案合计，由独审从两图冻结明细核两遍，不编辑或重发历史原评。[A L124](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml#L124) [B L139](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot#L139) [T L120](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md#L120) [原作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7879771399)"},"original_key":"R219-01 首笔实质诊断","within_original":[148,148],"navigation":["OR219",238,238,"f6c6ad8a273f"],"original_ledger_d245":{"origin":["D245",305,305,"68d24c96b662"],"key":"/historical_signed_rows/CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01","type":"dict","value_short12":"6e2e8e1a118f"},"predecessor_d246_diagnostic":{"origin":["D246",559,559,"8b60f87d2a8a"],"key":"/document_first_diagnostics/CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01","type":"dict","value_short12":"6bc817c6f9b6"},"predecessor_i246_current":["I246",460,460,"903dabafc24e"],"current_status":"维持已闭","original_members_key":"OR219/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01","D247_actual_consumption":[6706,6706,"e7d8708c7eb4","8241be85f8b6"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02":{"filed_from":"OR219","primary":["OR219",240,240,"b02fcf1d181e"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"d57f95c038bb","value":"**R219-02 本批新增开放文档。** M219 L195 对整词查询作出“仅指 U L32”的断言，本件 L27–63 的出典表未绑定 U。L202 将 C278/C281/C288 列为导航，三别名同样未在 M 内列为直接来源。可从本席重开的 T219 L83、129 及其来源头复核原义。M219 L96–98 对 T/D/E 只列全件，L133–135 的使用说明只指六件清单和图汇总。M219 L179 提到原作者签署时序，也只给出 E 整件身份，C289 L358 要求 M 按实际用途引用这项补正。E219 L268、271 已有相应具名见证。判闭需按 M 的三类用处逐点给出原行和冻结版本，直接取件时登记直接出处，转引时标明 T219 或 E219 的实际窗口、符号/查询范围、证明到哪一层。重开 U、三个旧合同、T219/E219 后可逐点复现即可。[M L96](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L96) [M L133](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L133) [M L195](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L195) [T L83](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections.md#L83) [E L268](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/evidence.md#L268) [C289 L358](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L358)"},"original_key":"R219-02 首笔实质诊断","within_original":[150,150],"navigation":["OR219",240,240,"b02fcf1d181e"],"original_ledger_d245":{"origin":["D245",306,306,"f5fa37fcc67a"],"key":"/historical_signed_rows/CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02","type":"dict","value_short12":"a6c4064e21e6"},"predecessor_d246_diagnostic":{"origin":["D246",560,560,"a61bc9aaa0ef"],"key":"/document_first_diagnostics/CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02","type":"dict","value_short12":"0016f75c7b36"},"predecessor_i246_current":["I246",461,461,"71c95864bffb"],"current_status":"维持已闭","original_members_key":"OR219/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02","D247_actual_consumption":[6707,6707,"bd89deca0c75","013eb6aa8d46"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03":{"filed_from":"OR219","primary":["OR219",242,242,"421ece9462c8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"1402c8df35c8","value":"**R219-03 本批新增开放文档。** M219 L206 把六件核回与交回实刻指向作者交回凭据。该单 L21、22 分别载 candidate_prepared_at 11:29:25.736、candidate_readback_at 11:29:25.731，L26 载 receipt_checked_at 11:29:25.737。绑定的 EXEC-79 原生 440 显示，.736 取时在六件核回并保存 selfcheck 后，开始组装交回字典。.737 在检查六件、selfcheck 后取得，随后才保存交回单并重新打开。该数不能定位已保存交回单的独立回读。原生 451 于 11:29:11.915 已返回当前六件的文件名和尺寸，466 于 11:29:28.174 返回冻结 772124 B、交回摘要 0e7c19d6817e，475 于 11:29:49.440 返回独立重开结果，内载实际读取时标 11:29:49.429 和相同摘要。原生 440/451/466/475 原行 SHA 分别 1e1b1a204e64、490ea1121aca、7ebd7791e09a、59653ce2c1ba。判闭需后件引用这一笔原单和原生结果，分别标明六件已备、六件核回、组包取时、交回单生成与已写单回读的观察边界。按实际返回定位可复核时序即可，不从工具返回虚构精确写盘瞬间。[M L206](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/MANIFEST.md#L206) [C289 L358](https://github.com/08822407d/MyOS2/blob/4efb1ded810c/agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md#L358)"},"original_key":"R219-03 首笔实质诊断","within_original":[152,152],"navigation":["OR219",242,242,"421ece9462c8"],"original_ledger_d245":{"origin":["D245",307,307,"0a4f3e758a56"],"key":"/historical_signed_rows/CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03","type":"dict","value_short12":"45b77a948ad7"},"predecessor_d246_diagnostic":{"origin":["D246",561,561,"02923f3738a2"],"key":"/document_first_diagnostics/CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03","type":"dict","value_short12":"8d29ad111d39"},"predecessor_i246_current":["I246",462,462,"bbba42233b40"],"current_status":"维持已闭","original_members_key":"OR219/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03","D247_actual_consumption":[6708,6708,"ad2c64126398","43588ece5284"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01":{"filed_from":"OR220","primary":["OR220",347,347,"67516b299f9a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"6f55a6ba0b31","value":"**R220-01 本批新增开放文档。** T220 L66（2780d44f4fac）称“L705 先把格式传入 format_worker_id”。WQ L652–654 声明接收缓冲、尺寸、worker、pool，L705 实际给它 id_buf、sizeof(id_buf)、worker、pool（5dd15e5e4561）。WQ L656–660 由 helper 在非负 CPU 分支给 scnprintf 格式串及 CPU、worker ID、后缀（7bd1db004351）。另在 L706–707，kthread_create_on_node 收到自身的 \"%s\" 和 id_buf（f1713f0a8ba4）。三处的调用层和参数都能从源码区分。A/B 的 H6 后缀及 H7 请求值已核正确。判闭要在后继具名补正中同时绑定原断言、两层格式调用和各实参，独审按固定 WQ 对回 T220 及两图至少一个 CPU 案。T 头列的 WQ L725 单行是 LF，不能单独支持格式传参。[T220 L66](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/kernel-nice-priority-scales.md#L66) · [WQ L653](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L653) · [WQ L705](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/kactive/workqueue/workqueue.c#L705)"},"original_key":"R220-01 首笔实质诊断","within_original":[257,257],"navigation":["OR220",347,347,"67516b299f9a"],"original_ledger_d245":{"origin":["D245",309,309,"60936ab4adf5"],"key":"/historical_signed_rows/CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01","type":"dict","value_short12":"5aa80bbd8385"},"predecessor_d246_diagnostic":{"origin":["D246",562,562,"e83053e959f1"],"key":"/document_first_diagnostics/CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01","type":"dict","value_short12":"882a0bb74fac"},"predecessor_i246_current":["I246",464,464,"aaabd89a0112"],"current_status":"维持已闭","original_members_key":"OR220/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01","D247_actual_consumption":[6709,6709,"6f0021321a33","41f3ea06f3a0"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02":{"filed_from":"OR220","primary":["OR220",349,349,"7b1b5b105f54"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a911f02e1cac","value":"**R220-02 本批新增开放文档。** D220 L38（c3df84e8d81c）的 old_proof_preserved.original_R218_03 将历史签闭指到“I219 L144、L335”。L144 是具名签闭说明（866148268c63），实际 R218-03 的表项在 L334（fe1e63975b14），对应 AD219 L424。L335（040cbb8eccc1）是独立条目 MyOS2:219:U219-01 的本批新增技术待证，对应 AD219 L425。D220 L36 的逐行 ID 映射正确。判闭要将历史说明 L144 / AD219 L234 和签词 L334 / AD219 L424 成对核回，并单列 L335 / AD219 L425 的真归属。R218-03 的原签闭、U211-01 与 U219-01 自身的技术门分别维持。[D220 L38](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L38) · [AD219 L424](https://github.com/08822407d/MyOS2/blob/4b8a76aaa23b/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md#L424)"},"original_key":"R220-02 首笔实质诊断","within_original":[259,259],"navigation":["OR220",349,349,"7b1b5b105f54"],"original_ledger_d245":{"origin":["D245",310,310,"602f92ca6620"],"key":"/historical_signed_rows/CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02","type":"dict","value_short12":"a9438d515463"},"predecessor_d246_diagnostic":{"origin":["D246",563,563,"a962a46a707a"],"key":"/document_first_diagnostics/CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02","type":"dict","value_short12":"d53c8b48689c"},"predecessor_i246_current":["I246",465,465,"59561feeff0b"],"current_status":"维持已闭","original_members_key":"OR220/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02","D247_actual_consumption":[6710,6710,"c0b247921684","84f282ca1f49"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03":{"filed_from":"OR220","primary":["OR220",351,351,"cc207fb15896"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"19a4f5fe31ef","value":"**R220-03 本批新增开放文档。** D220 L37（6358f908f24e）把 historical_root_anchors 记为 69，同行 roots_per_alias 只有 45 个别名、值之和为 68。逐行重开 D220 L42–110 的 original.source 得到 46 个别名、和为 69。唯一差项是 D219 计 1，来自 D220 L110（78a2530300f8）指向 10f03c00a907 的 D219 L469（c4fbd28055fc）/new_technical_gap 里的 MyOS2:219:U219-01。此行可解，同级六个见证可解，缺口在来源直方计数。判闭要从 69 个独立限定 ID 重取各 original.source，给出修正分组、45→46 与 68→69 的原因，核 D219:1、各组、组和及全表根数相等，分别对照原汇总和首登原文。[D220 L37](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L37) · [D220 L110](https://github.com/08822407d/MyOS2/blob/b66fb134d84a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml#L110) · [D219 L469](https://github.com/08822407d/MyOS2/blob/10f03c00a907/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml#L469)"},"original_key":"R220-03 首笔实质诊断","within_original":[261,261],"navigation":["OR220",351,351,"cc207fb15896"],"original_ledger_d245":{"origin":["D245",311,311,"bee2c197bb8c"],"key":"/historical_signed_rows/CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03","type":"dict","value_short12":"23c4a0f27e8a"},"predecessor_d246_diagnostic":{"origin":["D246",564,564,"eeb8b4605a03"],"key":"/document_first_diagnostics/CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03","type":"dict","value_short12":"be549888e7f4"},"predecessor_i246_current":["I246",466,466,"7768883f01fe"],"current_status":"维持已闭","original_members_key":"OR220/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03","D247_actual_consumption":[6711,6711,"b42545f0a5d6","0081e43706a9"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01":{"filed_from":"OR221","primary":["OR221",338,338,"54e4a67a5d8b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"1cf33aac8c25","value":"**R221-01 本批新增开放文档。** 两图 H1 在第四个 operation 把位号和地址登记为 enum pageflags、ulong *，并把整个条件式结果登记为 bool。图 A 的 H1 在 L47、56、65、74、83、92、101、110，图 B 的真箭头在 L63，八案属性在 L64–71。以 F01 为例，A L47（d4119b5c8ea1）、B L64（a0409474a17f）均如此。六份 D221 L296–301 与 E221 L105、123、141、159、177、195 的 H1 转录同样的类型字段。两张图自己的来源表没有位测试原型。[A L47](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/facts-and-boundaries.yaml#L47) [B L63–71](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/kernel-folio-extent-geometry-paths.dot#L63-L71) [D L296–301](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L296-L301) [E L105](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L105) [E L195](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/evidence.md#L195) [PF L375–382](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/page_alloc/page-flags.h#L375-L382)"},"original_key":"R221-01 首笔实质诊断","within_original":[248,248],"navigation":["OR221",338,338,"54e4a67a5d8b"],"original_ledger_d245":{"origin":["D245",313,313,"fd1f28391327"],"key":"/historical_signed_rows/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01","type":"dict","value_short12":"ee4ae2c2fc5b"},"predecessor_d246_diagnostic":{"origin":["D246",565,565,"6ce89af5718e"],"key":"/document_first_diagnostics/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01","type":"dict","value_short12":"b5096ef62ba9"},"predecessor_i246_current":["I246",468,468,"49af400f0ee6"],"current_status":"维持已闭","original_members_key":"OR221/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01","D247_actual_consumption":[6712,6712,"559ce5091796","621699636f4a"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02":{"filed_from":"OR221","primary":["OR221",344,344,"1d77cc601441"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"ae646321cb93","value":"**R221-02 本批新增开放文档。** 冻结 D221 L302 的 /new_technical_gap/first_recorded_at 为上海 19:04:58.793（该行 f2f9f8742b97），下一行 author_signature 却署 19:04:58.742（4c0c411e2459）。相差 51 毫秒。M221 L33 已列含该首登的 D 的字节数、Blob 和摘要，L100 同署 .742。可回开的较晚凭据为作者成品自检 19:05:02.306、留存候选回读 19:05:20.085、实际发表及本人 G04。它们可以证实最终字节，仅凭 .742 的署时无法给 .793 的新增字段作同时点认证。U221-01 的首登人、原门、真实后到发表与停笔均有原笔，本项只退回成品署时的表述。[D L302–303](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml#L302-L303) [M L33](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L33) [M L100](https://github.com/08822407d/MyOS2/blob/9810123f7254/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/MANIFEST.md#L100) [较晚的发表回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7885551075)"},"original_key":"R221-02 首笔实质诊断","within_original":[254,254],"navigation":["OR221",344,344,"1d77cc601441"],"original_ledger_d245":{"origin":["D245",314,314,"1afc6af5505b"],"key":"/historical_signed_rows/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02","type":"dict","value_short12":"ab8c7e3cd3d7"},"predecessor_d246_diagnostic":{"origin":["D246",566,566,"92db76572d6e"],"key":"/document_first_diagnostics/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02","type":"dict","value_short12":"3dd22689eba7"},"predecessor_i246_current":["I246",469,469,"e551a2897c50"],"current_status":"维持已闭","original_members_key":"OR221/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02","D247_actual_consumption":[6713,6713,"6c9eb01a152a","fa68c34ccdbf"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01":{"filed_from":"OR222","primary":["OR222",237,239,"da571303de76"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"9f0f9c4e6430","value":"### R222-01 · C3 的实际来源混入注释导航\n\nP L143–145 的三行均是行注释，使用域号和带点号的另一格式模板。该窗 157 B、3 LF、5 TAB，摘要 3d7c927a21f7。A/B 自己的 source_ranges.P 均标 navigation，T L72 亦准确说明它是注释。然而每个实取 C3 的 actual_source_lines 都含有 P L143–145。这个可机读的实际来源清单会把注释当作前缀投影的取数证据。八案的 actual_source 端点、S L28 三个真实参数、前缀数值和逐字节结果均核同。 [C292 L213–215](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L213-L215) [C292 L228–234](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L228-L234) [C292 L312–325](https://github.com/08822407d/MyOS2/blob/2fd93f4a9be7/agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md#L312-L325) [P L143–145](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L143-L145) [S L25–30](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/MineOS_PCI.c#L25-L30) [T L72](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates.md#L72) [A L32](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/facts-and-boundaries.yaml#L32) [B L32](https://github.com/08822407d/MyOS2/blob/bff88e261b48/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/kernel-pci-function-coordinates-paths.dot#L32)"},"original_key":"R222-01 首笔实质诊断","within_original":[151,153],"navigation":["OR222",237,237,"461c83fc62bc"],"original_ledger_d245":{"origin":["D245",316,316,"6ab3af86fdf5"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01","type":"dict","value_short12":"b03c26f6fd46"},"predecessor_d246_diagnostic":{"origin":["D246",567,567,"cbfe48f85c85"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01","type":"dict","value_short12":"7b72766adacb"},"predecessor_i246_current":["I246",471,471,"4d34fca6a85b"],"current_status":"维持已闭","original_members_key":"OR222/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01","D247_actual_consumption":[6714,6714,"aea2666e31dd","7fe2b4cd5bef"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01":{"filed_from":"OR223","primary":["OR223",235,237,"3238be2c1c4a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"29481239990d","value":"## R223-01 · 入口格的初值、局部类型与读字出处\n\n293 要求把内层初始 int 0、两个原字及过滤逐层追踪，并逐格区分定义和实际消费。A、B 均在八个实取 L1 和四个实取 L4 的 value.next_signal_initial 写入 int 0，且将首字结果标为 ulong。逐一打开这些格的 condition_from、definition_lines、actual_source_lines，均未覆盖 S L120 的局部声明或 L121 的初始化。其中 S L123–124 的用途统一写成“取两个原始 64 位首字并过滤”。该处把两个数组的地址分别赋给 s、m，两个首字的解引用和按位过滤发生在 L130。 [C293 L223](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L223) [C293 L243](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L243) [C293 L311](https://github.com/08822407d/MyOS2/blob/d5076b113920/agent-workspace/lead/MYOS2-LEAD-002/293-kernel-pending-signal-selection-contract.md#L311) [S L118–135](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lock_IPC/signal/signal.c#L118-L135) [A L48](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml#L48) [B L57–58](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot#L57-L58)"},"original_key":"R223-01 首笔实质诊断","within_original":[150,152],"navigation":["OR223",235,235,"01ac9dea09d4"],"original_ledger_d245":{"origin":["D245",318,318,"44d2a35f5589"],"key":"/historical_signed_rows/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01","type":"dict","value_short12":"0ea7a661f6f9"},"predecessor_d246_diagnostic":{"origin":["D246",568,568,"48d4df09e6e7"],"key":"/document_first_diagnostics/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01","type":"dict","value_short12":"9c0be294ab84"},"predecessor_i246_current":["I246",473,473,"485ba123d634"],"current_status":"维持已闭","original_members_key":"OR223/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01","D247_actual_consumption":[6715,6715,"f95640d9404d","14872c546bcd"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01":{"filed_from":"OR224","primary":["OR224",316,316,"aaef8157cfc4"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"8b9d4bd1943e","value":"R224-01（本席首登，OPEN）限于报告对前件已签时刻的出典。T L38 给出 D_frozen_at，T L33 的 D 项仅登记 L42 的 R223_01_status。该原行没有冻结时标。E L36–37 分别给出 D_frozen_at、T_frozen_at，L408 复述两时标，E 的 inputs_read、source_versions、source_ranges（L31–33）均无 D224、T224 的版本和签名行。FIRST224 的时间早于 D、T。T L181 对后成形 E 的指引只能作为同套导航。[T L31–39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L31-L39) [T L181](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields.md#L181) [D L42](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml#L42) [E L31–39](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L31-L39) [E L408](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/evidence.md#L408) [C294 L594–598](https://github.com/08822407d/MyOS2/blob/030112e58c5a/agent-workspace/lead/MYOS2-LEAD-002/294-kernel-fat-first-cluster-fields-contract.md#L594-L598)"},"original_key":"R224-01 首笔实质诊断","within_original":[231,231],"navigation":["OR224",316,316,"aaef8157cfc4"],"original_ledger_d245":{"origin":["D245",320,320,"ad02f75c8417"],"key":"/historical_signed_rows/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01","type":"dict","value_short12":"8e3407cfda4c"},"predecessor_d246_diagnostic":{"origin":["D246",569,569,"63bef7246501"],"key":"/document_first_diagnostics/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01","type":"dict","value_short12":"ab13eee83ffa"},"predecessor_i246_current":["I246",475,475,"c3347930df82"],"current_status":"维持已闭","original_members_key":"OR224/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01","D247_actual_consumption":[6716,6716,"7f78ee67f491","17b3788579f0"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01":{"filed_from":"OR225","primary":["OR225",327,329,"44f789e363f7"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"4d6e6ce42bf5","value":"## R225-01 · M、T 的 U225 实际登记出处\n\n**本批新增开放文档。** 固定 exec edd14796a535 的 M L43 将本批作者冻结账列为 113/1/75/189，M L119 断言作者已首登 U225-01、签闭数为零，并给出新技术门的内容。T L47 把指定二进制的实际选体归入 U225 的待证范围。这些事实经 D 和首次原笔独立复核成立。C295 L500 要求各消费件能以确切取数键、实物行和含尾摘要重新定位所用事实。 [M L43](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L43) [M L119](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/MANIFEST.md#L119) [T L47](https://github.com/08822407d/MyOS2/blob/edd14796a535/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits.md#L47) [C295 L496–505](https://github.com/08822407d/MyOS2/blob/f7e839029ad0/agent-workspace/lead/MYOS2-LEAD-002/295-kernel-signal-mask-word-edits-contract.md#L496-L505)。"},"original_key":"R225-01 首笔实质诊断","within_original":[243,245],"navigation":["OR225",327,327,"c6d0fe0b0893"],"original_ledger_d245":{"origin":["D245",322,322,"591c1aeb5b28"],"key":"/historical_signed_rows/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01","type":"dict","value_short12":"5f447e670155"},"predecessor_d246_diagnostic":{"origin":["D246",570,570,"fa146b1a957b"],"key":"/document_first_diagnostics/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01","type":"dict","value_short12":"80a6d4a3c8c0"},"predecessor_i246_current":["I246",477,477,"8bf0f8ad5bbd"],"current_status":"维持已闭","original_members_key":"OR225/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01","D247_actual_consumption":[6717,6717,"5b7f07d8da5e","bab6e2fe5689"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01":{"filed_from":"OR226","primary":["OR226",315,315,"bb8cf887cee8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"85dd7e8ae4ca","value":"**R226-01 · 两个首登引注把全文摘要配给了局部行窗。** M226 L63 与 T226 L121 均在本批 U226-01 登记事实旁写 FIRST226 L2–22 f87e69af1a46。分别从各自的消费索引取原字节后，L2–22 为 1813 B、21 LF、0 CR、0 TAB，含尾 SHA 为 9b2c4bd0c77a。f87e69af1a46 属于整份 L1–2191（55719 B、2191 LF、0 CR、0 TAB，Blob 0b2f0e2d837e）。M 与 T 的头部 L27–28 给了正确行窗值，E L322 给了正确全文引用。正文消费点与本件索引所列摘要互相冲突。"},"original_key":"R226-01 首笔实质诊断","within_original":[228,228],"navigation":["OR226",335,335,"83f7d7486c76"],"original_ledger_d245":{"origin":["D245",324,324,"d047261caf99"],"key":"/historical_signed_rows/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01","type":"dict","value_short12":"271bfa1c8a1f"},"predecessor_d246_diagnostic":{"origin":["D246",571,571,"9480e8b581e8"],"key":"/document_first_diagnostics/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01","type":"dict","value_short12":"bc0896f1ec3f"},"predecessor_i246_current":["I246",479,479,"b884caff8727"],"current_status":"维持已闭","original_members_key":"OR226/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01","D247_actual_consumption":[6718,6718,"c0312c69a56d","7c3cbc8d8aaa"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02":{"filed_from":"OR226","primary":["OR226",325,325,"143b8f31d06b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"a65f563fec92","value":"**R226-02 · 历史签署索引的精确键解析为不同类型。** D226 L49 的 /original_source_signatures/D225/signature_fields/0 把 key 写为 /author_signature，original_type 为 dict，size 为 7，value_sha256_short12 为 d64b1e65133e。同一记录的 /original/kind 为 exact_key，/original/key 却为 /author_signature/signed_at。解引用后只有字符串 2026-12-20T22:27:19.401+08:00，其值摘要为 305092582883。两个值来自 D225 同一物理行，整行摘要相同。按标出的确切键复开原签对象时会丢失身份、配置、认证及文件名。"},"original_key":"R226-02 首笔实质诊断","within_original":[238,238],"navigation":["OR226",325,325,"143b8f31d06b"],"original_ledger_d245":{"origin":["D245",325,325,"2446a408022e"],"key":"/historical_signed_rows/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02","type":"dict","value_short12":"c86fc445b5e7"},"predecessor_d246_diagnostic":{"origin":["D246",572,572,"bc04115ea930"],"key":"/document_first_diagnostics/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02","type":"dict","value_short12":"c2685145c253"},"predecessor_i246_current":["I246",480,480,"627677698b9c"],"current_status":"维持已闭","original_members_key":"OR226/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02","D247_actual_consumption":[6719,6719,"d3c27fde9c80","3735e5db475c"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-E820-MAP-LABELS-227::R227-01":{"filed_from":"OR227","primary":["OR227",277,286,"f13018491258"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fe91880beaf0","value":"CORE-KERNEL-E820-MAP-LABELS-227::R227-01　开放。U227-01 的专题范围与准入条件有文字依据，其中一个标为实际合同依据的行窗只含 LF。固定合同 f136ed264db4 的 C297 L545 为 1/1/0/0，SHA 01ba4719c80b。该字节与索引摘要一致，原行没有 G00 或技术门条文。\n\n| 实有消费位置 | 原键与用途 | 物理 SHA |\n| --- | --- | --- |\n| T227 L28、29 | /source_ranges/C297.L545 标注“实际 G00/门作用”。/consumption_index/scope_delta/current/1 用该行说明当前门。 | 228a477d8bf8 / 5f8d985d1aad |\n| D227 L27、41 | /source_ranges/C297.L545 标注“本席首次原笔实取来源”。/new_technical_gap/related_batch80/current/1 指向同一行。 | 3d5a57fa687c / 5a277a45ec9c |\n| D227 L42 | /new_technical_first_original/ranges/C297.L545 留下首登导航。 | b1321e3cea61 |\n| FIRST227 L55、3743–3760 | /related_batch80/current/1 与 /source_ranges/C297.L545。原笔的用途为“实际 G00/门作用”。 | d9d2150594a9 / 4a328d991b83 |\n\n判闭须由后继新增的 T 和 D 补正分别重开上述消费位置、固定合同和未改的 FIRST227。把首次实际留下的空行保作历史原证。以 C297 L538 bb5260a501f6 登记技术门、实证与 Owner 另授条件，以 C297 L540 befe43f226a0 登记 G00 预检要求。引用本批实际 G00 时应指向已发生的 227 作者 G00 时标与原件，涉及当前阶段和发表后停点时可重开 C297 L544 f03ff230418e。下一具名独审从新增的两个消费件逐笔核真实文字、用途、键、原行、摘要及原首时后裁定 R227-01 与 D00-227。新文档项独立于 U227-01 的技术证据门。"},"original_key":"R227-01 首笔实质诊断","within_original":[192,201],"navigation":["OR227",286,286,"abc5f09a9170"],"original_ledger_d245":{"origin":["D245",327,327,"4e0759761e74"],"key":"/historical_signed_rows/CORE-KERNEL-E820-MAP-LABELS-227::R227-01","type":"dict","value_short12":"2b118f05b4fc"},"predecessor_d246_diagnostic":{"origin":["D246",573,573,"93568c8535c9"],"key":"/document_first_diagnostics/CORE-KERNEL-E820-MAP-LABELS-227::R227-01","type":"dict","value_short12":"fb16a532d430"},"predecessor_i246_current":["I246",482,482,"f4df26fb5b54"],"current_status":"维持已闭","original_members_key":"OR227/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-E820-MAP-LABELS-227::R227-01","D247_actual_consumption":[6720,6720,"430b11a1468a","38ae715eae42"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01":{"filed_from":"OR228","primary":["OR228",335,335,"ccab1745561d"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"7ef2090a191c","value":"**CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 · 构建条件的两处行窗。** T L28–29 的 /source_ranges/CY.L23-26、/source_ranges/TIME_FLAGS.L13-18，连到 /consumption_index/source_model 的 7、15；E L28–29 对应 /consumption_index/technical 的 7、15。D L27 登记同两张出处卡，L28、44 引 FIRST228。首笔 /first_entry_source_index/context 的 15、23 对应 L1193、1201，两张 /source_ranges 标卡在 L6060–6077、6204–6221。使用值分别写为“DEBUG 条件范围内的内层函数外部声明。”和“固定配置文字选择发行／DEBUG 标记，此窗仅支撑文本范围。”"},"original_key":"R228-01 首笔实质诊断","within_original":[247,247],"navigation":["OR228",343,343,"1c41aa18a4a5"],"original_ledger_d245":{"origin":["D245",329,329,"37873f386baf"],"key":"/historical_signed_rows/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01","type":"dict","value_short12":"c0460dd60ce8"},"predecessor_d246_diagnostic":{"origin":["D246",574,574,"2eeb604d7a95"],"key":"/document_first_diagnostics/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01","type":"dict","value_short12":"4e17995f154e"},"predecessor_i246_current":["I246",484,484,"91a1124f4bc2"],"current_status":"维持已闭","original_members_key":"OR228/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01","D247_actual_consumption":[6721,6721,"0f82b22d6a88","d4fb724921b3"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02":{"filed_from":"OR228","primary":["OR228",339,339,"3f962ccb981c"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fceaee87bb2b","value":"**CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 · 16 项项目规范的完整 ref。** M L26（d110e4c83fe6）/source_versions/RULE01/ref 至 /source_versions/RULE16/ref 全为字符串 9f45df56fa73，与各自 /version 相同。M L28 的逐窗与 L29 /consumption_index/personal_guidance 的前 16 项已能定位字节，另行实取 16 个项目路径均属该固定 lead。C298 L663 要求对实际 Git 来源给仓库相对路径、完整 ref 与固定提交。M 对 C298 给出全名，规则项的 ref 字段却仅存短提交。判闭需逐项恢复原键、真实路径、refs/remotes/origin/agent/MYOS2-LEAD-002、9f45df56fa73、Blob、含尾源窗及实际读取条目；可在本件用一个明示公共映射再逐键引用。其余外部规约按各自已冻逻辑原件核明来源。"},"original_key":"R228-02 首笔实质诊断","within_original":[251,251],"navigation":["OR228",343,343,"1c41aa18a4a5"],"original_ledger_d245":{"origin":["D245",330,330,"05766249affb"],"key":"/historical_signed_rows/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02","type":"dict","value_short12":"fefa6ab72fd5"},"predecessor_d246_diagnostic":{"origin":["D246",575,575,"f2754aa67f09"],"key":"/document_first_diagnostics/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02","type":"dict","value_short12":"25e32faf1828"},"predecessor_i246_current":["I246",485,485,"8f72c11e4f2c"],"current_status":"维持已闭","original_members_key":"OR228/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02","D247_actual_consumption":[6722,6722,"43b8af425659","aca4afd13f65"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03":{"filed_from":"OR228","primary":["OR228",341,341,"f3b708bd47e0"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"ad0535aae01b","value":"**CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 · 六条金丝雀原行的比较时点。** C298 L281（a61ea0916e08）要求登记实际比较时间。M L28–29 的六窗、/consumption_index/canaries 与 L32 /branch_canary_quotes 给出分支、原行和字节；T L28–29 /consumption_index/source_model 的 24–29、E L28–29 /consumption_index/technical 的 24–29 及 E L41 给出实际比较结论。六件中该比较没有具名操作时点或指向当时事件的对应键。M L18 的文档签时、L39 的首次 G00 和 L47 的实读／用量事件各有自己的用途。判闭需从 M、T、E 各个实际入口核对完整 ref、对象、两个同侧命中和双向零命中，并给可复开的比较人、真实比较时刻及证据。旧比较有原始时标则按原笔登记；若原时缺失，明确该缺口并署另次比较时点。上段已给本席的独立实测时间。"},"original_key":"R228-03 首笔实质诊断","within_original":[253,253],"navigation":["OR228",341,341,"f3b708bd47e0"],"original_ledger_d245":{"origin":["D245",331,331,"1a8cde3820f2"],"key":"/historical_signed_rows/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03","type":"dict","value_short12":"3b8b8894bda7"},"predecessor_d246_diagnostic":{"origin":["D246",576,576,"834c78d954bf"],"key":"/document_first_diagnostics/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03","type":"dict","value_short12":"6af00fa35fa7"},"predecessor_i246_current":["I246",486,486,"81100a564117"],"current_status":"维持已闭","original_members_key":"OR228/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03","D247_actual_consumption":[6723,6723,"2335ba1b34b6","762891a8c68b"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01":{"filed_from":"OR229","primary":["OR229",375,375,"4be5691ebe90"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"da86a7b7c35e","value":"本席首次登记 CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01，签为本批新增开放文档。D229 L44 的 /new_technical_gap/related_prior_scope/common_evidence 和 FIRST229 L686 的 /related_prior_scope/common_evidence 都给出 C299.L817-824。D229 L26 与 FIRST229 L46450–46464 将用途写为“技术门新旧差异及实际调用前提”。两件原卡均可复切，引用窗口停在第 824 行。"},"original_key":"R229-01 首笔实质诊断","within_original":[289,289],"navigation":["OR229",373,373,"3349431ea37a"],"original_ledger_d245":{"origin":["D245",333,333,"37695d2ffe3d"],"key":"/historical_signed_rows/CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01","type":"dict","value_short12":"c6e429fb8d9c"},"predecessor_d246_diagnostic":{"origin":["D246",577,577,"d319ea9ce1dd"],"key":"/document_first_diagnostics/CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01","type":"dict","value_short12":"77894aa00fe1"},"predecessor_i246_current":["I246",488,488,"dbc900072fdd"],"current_status":"维持已闭","original_members_key":"OR229/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01","D247_actual_consumption":[6724,6724,"3f1e5065421a","938e3b5ac538"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01":{"filed_from":"OR230","primary":["OR230",132,132,"ce9e909184f7"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fb45bbf878fd","value":"本席首次登记 CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01。C300 L408 明定“D229 自身以 /author_signature 与实头各键独立登记。”D230 L384 的 /original_source_signatures/D229/signature_fields 是两项列表，值摘要 9ac562890ca4。它登记 /author_signature（dict，7 键，80c457f9760e）及 /author_signature/signed_at（str，4e4fb3e1c14b）。两项都指 D229 L397。逐项检索 D230 对 D229 的所有消费指针和登记窗，以下十个真实头键没有独立出处。"},"original_key":"R230-01 首笔实质诊断","within_original":[48,48],"navigation":["OR230",666,666,"c580d5753e5d"],"original_ledger_d245":{"origin":["D245",335,335,"e37fedc250b8"],"key":"/historical_signed_rows/CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01","type":"dict","value_short12":"f7676d667791"},"predecessor_d246_diagnostic":{"origin":["D246",578,578,"3a43e02a4915"],"key":"/document_first_diagnostics/CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01","type":"dict","value_short12":"cac7d2151c6f"},"predecessor_i246_current":["I246",490,490,"baea6008abc8"],"current_status":"维持已闭","original_members_key":"OR230/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01","D247_actual_consumption":[6725,6725,"3b0caad67215","402422d86512"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01":{"filed_from":"OR231","primary":["OR231",133,135,"57baea905937"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"fe1985ea627d","value":"## R231-01　D231 三处历史图来源窗缺五格\n\nD231 L408 的三个 /retained_historical_graphs/A/original_N/range 原样承接 D230 L400 的 origin。D231 L27 将它们登记为历史成品图的真实范围。按各案实际 YAML 坐标重切，并并入本件已列的同源样本窗后，仍有下列五格没有任何已列物理窗覆盖。C301 要求读者能从每件实际消费的原窗核各历史图全量与样本。[C301 L299–305](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md#L299-L305) [C301 L334–349](https://github.com/08822407d/MyOS2/blob/cc53830f3725/agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md#L334-L349)"},"original_key":"R231-01 首笔实质诊断","within_original":[48,50],"navigation":["OR231",153,153,"aa8a272fabd6"],"original_ledger_d245":{"origin":["D245",337,337,"183cf8938b80"],"key":"/historical_signed_rows/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01","type":"dict","value_short12":"e6473d101658"},"predecessor_d246_diagnostic":{"origin":["D246",579,579,"b485d6d8132b"],"key":"/document_first_diagnostics/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01","type":"dict","value_short12":"b3a8dcbea499"},"predecessor_i246_current":["I246",492,492,"f13b44a69cee"],"current_status":"维持已闭","original_members_key":"OR231/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01","D247_actual_consumption":[6726,6726,"618229db87b1","f9f746f7491f"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01":{"filed_from":"OR232","primary":["OR232",162,164,"ce0667f3cd1a"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"bf4c6d2c8019","value":"## R232-01 的原笔与 100 个实际属性键\n\nD232 L4120 的 /retained_historical_graphs/B 整行含尾为 74583/1/0/0，SHA 68c7a6896299。逐行解析固定 B223、B224、B226 后，在四组样本的 100 个 key 中发现同一差异。每个登记名的属性部分多出 case_。实际属性名从对应真实箭头下该行第一个等号左侧取出。原文件、箭头、行数、属性右值、方向及经过数均可复开，按公布的键名精确取值时这 100 个属性缺失。C302 L435–458、521 要求按原边及实用键登记。"},"original_key":"R232-01 首笔实质诊断","within_original":[76,78],"navigation":["OR232",162,162,"71bd8bc7a4b3"],"original_ledger_d245":{"origin":["D245",339,339,"beb9cd857d00"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01","type":"dict","value_short12":"5bbc2d956550"},"predecessor_d246_diagnostic":{"origin":["D246",580,580,"d8593849d4d4"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01","type":"dict","value_short12":"be6372b6021a"},"predecessor_i246_current":["I246",494,494,"06925f775413"],"current_status":"维持已闭","original_members_key":"OR232/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01","D247_actual_consumption":[6727,6727,"6d9ac9ef53d3","34c954712bae"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02":{"filed_from":"OR232","primary":["OR232",280,282,"072c8fda31ca"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"39efdcd65e10","value":"## R232-02 的授权原句与首笔\n\nC302 L433 明列“引用上段须切实质句及含尾指纹”。上段 L431 是一条完整的授权与同次证据条件，L432 是空行，L433 有独立的作者办理要求。单独切 C302 L431 得 280/1/0/0、SHA d5f2a330a267。D232 和 FIRST232 登记的 C302.L431-433 为 844/3/0/0、SHA 22437da444a2。两份原件的 source_ranges 中均只有这个三行键覆盖 L431，全文均没有前一个单行指纹。"},"original_key":"R232-02 首笔实质诊断","within_original":[194,196],"navigation":["OR232",127,127,"07ec85adcd63"],"original_ledger_d245":{"origin":["D245",340,340,"a06697f50397"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02","type":"dict","value_short12":"4a33a99df1d0"},"predecessor_d246_diagnostic":{"origin":["D246",581,581,"3d7e83a5d366"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02","type":"dict","value_short12":"b10a8eaec1b7"},"predecessor_i246_current":["I246",495,495,"028607600176"],"current_status":"维持已闭","original_members_key":"OR232/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02","D247_actual_consumption":[6728,6728,"43b78ee4e33d","d52d4dcdefc2"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01":{"filed_from":"OR233","primary":["OR233",163,165,"eb0daa5cfdde"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"08f4939cb0df","value":"## R233-01 首登与独立复现\n\nD233 L332、333 将第 226、227 批的原关联分别指向 D231 L328、329 的 related_original_fields。两组原数据均含以外层 key 和 original.range 配对的描述。D233 L26 的版本表没有 FIRST226、FIRST227。L27 的范围表没有下列 28 个原窗。L343 实记 verified_related_descriptors = 1484，物理行 39/1/0/0 · d8383840fae0。逐项直接解出 1518 个有类型的关联，1484 个原窗引用可在本件范围表查到，另外 34 个关联落在这两份首笔。"},"original_key":"R233-01 首笔实质诊断","within_original":[76,78],"navigation":["OR233",127,127,"cb6744d2bfd3"],"original_ledger_d245":{"origin":["D245",342,342,"cfea64feae98"],"key":"/historical_signed_rows/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01","type":"dict","value_short12":"1a9754123364"},"predecessor_d246_diagnostic":{"origin":["D246",582,582,"b93d4b4c3e14"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01","type":"dict","value_short12":"ad3f1ed7887c"},"predecessor_i246_current":["I246",497,497,"f47ca39c2bdd"],"current_status":"维持已闭","original_members_key":"OR233/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233::R233-01","D247_actual_consumption":[6729,6729,"eb63ee7a8514","ab91ecc26fe9"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01":{"filed_from":"OR234","primary":["OR234",159,161,"cd7d52e3f634"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"e5e1a88bbd69","value":"## R234-01　五个旧图格的前审行错位\n\nD234.L423 的 /retained_closed/R231_01/remap 含五个 cell 和五组 review。该整行 2026/1/0/0 · 142d3a45fca2。本席在 2026-12-26T12:12:35.502+08:00（上海）首登，原证短12 23e6d2b65c72。合同 C304.L522 指定逐格审阅切片及原签。"},"original_key":"R234-01 首笔实质诊断","within_original":[74,76],"navigation":["OR234",175,175,"1b50408e40bc"],"original_ledger_d245":{"origin":["D245",344,344,"976dc8b8b7c7"],"key":"/historical_signed_rows/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01","type":"dict","value_short12":"3915d45549fd"},"predecessor_d246_diagnostic":{"origin":["D246",583,583,"9f6d7ccb428d"],"key":"/document_first_diagnostics/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01","type":"dict","value_short12":"3022b2f1387d"},"predecessor_i246_current":["I246",499,499,"cfc76f5d8f18"],"current_status":"维持已闭","original_members_key":"OR234/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234::R234-01","D247_actual_consumption":[6730,6730,"6462cddf8ef9","4cd793a563aa"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01":{"filed_from":"OR236","primary":["OR236",153,155,"c8695fc94e83"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"9facfd746acf","value":"## R236-01　D 的第 450 行出典缺项\n\nD 的新技术门使用四个不同位置。D236.L459 的 /new_technical_gap/related_prior_scope/implementation_rule 是字符串 C306.L450，D236.L27 的 /source_ranges 有 6416 个键。逐键取值时 /source_ranges/C306.L450 缺席。D236.L26 已登记合同固定版 1f153e2b6b2f、Blob 6e4015e08eef、整件短12 58e0008adf07。实发 D 的版本为 360b02f915bb，Blob 4ec1186c6baf，整件短12 639257b28dd8。"},"original_key":"R236-01 首笔实质诊断","within_original":[70,72],"navigation":["OR236",153,153,"b8aed4c5a0ee"],"original_ledger_d245":{"origin":["D245",347,347,"a29ca65ade84"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01","type":"dict","value_short12":"8e8b78b828aa"},"predecessor_d246_diagnostic":{"origin":["D246",584,584,"7866cc9a87b1"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01","type":"dict","value_short12":"df988e2d4ee9"},"predecessor_i246_current":["I246",502,502,"f0085ee75b8e"],"current_status":"维持已闭","original_members_key":"OR236/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236::R236-01","D247_actual_consumption":[6731,6731,"dd9fb72418ac","8c01f478e5fc"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01":{"filed_from":"OR237","primary":["OR237",177,179,"764bb8e008b8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"48ab8af03475","value":"## R237-01　符号命中没有完整的本件单行出处\n\nE237.L28 的 /consumption_index/symbol_search 给出 12 个符号在三个版本的文件数、行数及 definition_path_matches。独立按固定提交在 mykernel 中逐词复搜，三版各有 15 处，计数均相合。E237.L26 的 18 个版本和 L27 的 178 个原窗中，同版单行只能查回 10/45 处。42 个明列的定义文件行号中 32 个缺本版精确原窗。每版另有一处参与计数的驱动私有头声明，位于 mykernel/drivers/pci/pci.h 第 243 行。C307.L348 要求实际消费的原文件、固定版本、精确源窗、含尾摘要及用途。"},"original_key":"R237-01 首笔实质诊断","within_original":[91,93],"navigation":["OR237",177,177,"c14d1b809db3"],"original_ledger_d245":{"origin":["D245",349,349,"0ae92e9b920b"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01","type":"dict","value_short12":"40cd27a6a94f"},"predecessor_d246_diagnostic":{"origin":["D246",585,585,"826c6f15b1a7"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01","type":"dict","value_short12":"b28f2d48ed71"},"predecessor_i246_current":["I246",504,504,"ced7628dac70"],"current_status":"维持已闭","original_members_key":"OR237/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01","D247_actual_consumption":[6732,6732,"9dc7a336df36","8ca1c76dad3a"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02":{"filed_from":"OR237","primary":["OR237",209,211,"7fc166ba3af2"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"d63bd0a913be","value":"## R237-02　U236-01 的判据索引与冻结位置\n\nFIRST237.L5264 的 /first_comparison/MyOS2:236:U236-01/original_criteria_index 是 C307.L320。D237.L27 及 FIRST237 的原窗表都把这一行登记为“第236批门初发对象及原根”。它只有一个换行。D237.L342 的 /technical_gates/MyOS2:236:U236-01/frozen_index 另指 D236.L255–340，该窗含前 85 门，按限定 ID 查 U236-01 得零项。同一条记录的 original 根仍可正确复开。"},"original_key":"R237-02 首笔实质诊断","within_original":[123,125],"navigation":["OR237",209,209,"c62d07ae3a5a"],"original_ledger_d245":{"origin":["D245",350,350,"661198b1fff1"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02","type":"dict","value_short12":"6f2641a8ee1a"},"predecessor_d246_diagnostic":{"origin":["D246",586,586,"914e62a2ab13"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02","type":"dict","value_short12":"219e8c3dd791"},"predecessor_i246_current":["I246",505,505,"fefa9b10f9e7"],"current_status":"维持已闭","original_members_key":"OR237/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02","D247_actual_consumption":[6733,6733,"36d3ed2c23fa","84a5f95a6d62"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01":{"filed_from":"OR239","primary":["OR239",163,163,"e57bd06da93d"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"ed2324a3c8e6","value":"R239-01 · 原件 2ad44456e4cf。A239.L25、B239.L25 均把限定 ID MyOS2:239:U239-01 直接写为待证。两行含尾 SHA 分别为 de09331fa20d、c5928b196c6e；各自 L83 署时 22:06:00.280840、22:06:00.315382。作者原生 263 同时返回两图，380 返回首笔。FIRST239.L2、L10、L20197–20206 的首次具名登记为 22:13:13.491278，原件 SHA 458ff75dbc2d。C309.L401、403、405、425 先给观察条件，要求先签两图、用 88 门实比，再决定复用原 ID 或新登。两图已将尚待决定的新编号列实。R239-01 本席首签 2026-12-26T22:32:21.950+08:00。"},"original_key":"R239-01 首笔实质诊断","within_original":[78,78],"navigation":["OR239",163,163,"e57bd06da93d"],"original_ledger_d245":{"origin":["D245",353,353,"6a367ae51451"],"key":"/historical_signed_rows/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01","type":"dict","value_short12":"eccad1eb5771"},"predecessor_d246_diagnostic":{"origin":["D246",587,587,"9a649632e535"],"key":"/document_first_diagnostics/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01","type":"dict","value_short12":"bb6a7f9105b3"},"predecessor_i246_current":["I246",508,508,"37295016a5fd"],"current_status":"维持已闭","original_members_key":"OR239/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-01","D247_actual_consumption":[6734,6734,"8602531d54fa","d01cbd30b683"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02":{"filed_from":"OR239","primary":["OR239",167,169,"f829f264a33b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"5aa4580c4722","value":"R239-02 · 原件 d1877042545e。C309.L152 要求对每一槽列出后签消费。E239.L94 的 /consumption_index/quotes/Q01 至 Q19 均给出定义、原窗、命题、符号、合同、链接六键。E239.L159–328 的十九个原块可以逐字重取，E239.L105 是三数总计。T239.L52 有十九个实际命题消费，E239 未在各槽列出它们，自己的来源目录也未登记 T239。E239.L93 的图样本定位服务于两图 72 格。独审已从 T 的已签原键逐槽重建对照，保留下表 19 项 VERIFIED。R239-02 本席首签 2026-12-26T22:38:31.780+08:00。\n\nR239-02 补判条件。后继用独立另件逐槽连接原 E 的索引、标签、逐字原窗，T 的 /consumption_index/technical_source_windows/Qxx 及 T239.L58 原签，再列实际使用同一原窗的图、假设或边定义。各项给用途、分支、原型键/物理行、含尾摘要、引文复核裁定；Q19 留在结构声明和三位缓存形状。原有十九个引用均继续成立，由后继独审对关联合同项签判。"},"original_key":"R239-02 首笔实质诊断","within_original":[82,84],"navigation":["OR239",169,169,"22f01f2bbdd6"],"original_ledger_d245":{"origin":["D245",354,354,"e7d5ff14b9a8"],"key":"/historical_signed_rows/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02","type":"dict","value_short12":"5ec1237cd884"},"predecessor_d246_diagnostic":{"origin":["D246",588,588,"ae4116fcb828"],"key":"/document_first_diagnostics/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02","type":"dict","value_short12":"52fad786fac4"},"predecessor_i246_current":["I246",509,509,"3563b609cef4"],"current_status":"维持已闭","original_members_key":"OR239/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239::R239-02","D247_actual_consumption":[6735,6735,"cccdfb2a6175","64483f01db16"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01":{"filed_from":"OR241","primary":["OR241",164,164,"6d65b85ab3a3"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"7d1bc49ef9ed","value":"**R241-01 签 OPEN。** 上海 2026-12-27T13:37:52.853344+08:00，首退原件短 SHA 25526c1f7cda。作者认定 U222「该门只凭坐标与访问轨迹可满足」。在初发 D222.L367 的原序映射中，scope 要求实际选择字及显示前缀归属，authorization_needed 要求另授指定构建，evidence_needed 逐笔要求活动源定义、宏与调用分支，同一实例的 b/d/f、寄存器编号、读取来源与时序，以及实际表示、前缀参数和字节。reopen_when 还要求另一具名实例复核字段、分支、表示、字节和先后。只给坐标与访问轨迹仍缺这些证据。"},"original_key":"R241-01 首笔实质诊断","within_original":[78,78],"navigation":["OR241",164,164,"6d65b85ab3a3"],"original_ledger_d245":{"origin":["D245",357,357,"9465272bcaeb"],"key":"/historical_signed_rows/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01","type":"dict","value_short12":"e42746f601e7"},"predecessor_d246_diagnostic":{"origin":["D246",589,589,"a8ab1c72dcce"],"key":"/document_first_diagnostics/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01","type":"dict","value_short12":"278ac8115f47"},"predecessor_i246_current":["I246",512,512,"a6db995c0d4f"],"current_status":"维持已闭","original_members_key":"OR241/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01","D247_actual_consumption":[6736,6736,"bdd5477179a2","171ac04a2d79"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02":{"filed_from":"OR241","primary":["OR241",184,184,"a527c6dad99b"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"98009f10318e","value":"**R241-02 签 OPEN。** 上海 2026-12-27T13:47:22.852370+08:00，首退原件短 SHA aabd5f005ee0。C311.L447 要求把旧门的对象、授权、待补证据、阻断和重开条件与本门直接对照，给逐项理由。D241 的 78 条 DISTINCT 均保存了原比较值。其 overlap 全同，difference 去掉原文件名后也全同。对同一旧批里的不同技术门，连文件名都相同。签词只说旧门约束它自己的对象和重开规则，然后重述新门的通用条件。"},"original_key":"R241-02 首笔实质诊断","within_original":[98,98],"navigation":["OR241",184,184,"a527c6dad99b"],"original_ledger_d245":{"origin":["D245",358,358,"8a5717f60036"],"key":"/historical_signed_rows/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02","type":"dict","value_short12":"c9c7a467183c"},"predecessor_d246_diagnostic":{"origin":["D246",590,590,"6ca7847a0f9b"],"key":"/document_first_diagnostics/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02","type":"dict","value_short12":"31d207093015"},"predecessor_i246_current":["I246",513,513,"f96bfac0689a"],"current_status":"维持已闭","original_members_key":"OR241/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02","D247_actual_consumption":[6737,6737,"57308edd2cba","3ecac9c9d17a"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01":{"filed_from":"OR242","primary":["OR242",230,230,"c6c664524fb8"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"baceda8e3636","value":"**R242-01 OPEN。** M.L499–505 原窗 7d9b6c799d51，M.L501–503 原行 f6245b6a45a9。fs_type_s FAT32_fs_type = 开始一个已有类型的对象定义，花括号给该对象的成员初值。这里的 .name 与 .read_super 可靠地给出名称与回调指向。协议 P2 第 4 款列的是函数体、宏定义、结构体定义。此窗没有定义结构类型。Q17 则位于 vfat_fill_super 真正函数体内，两项的形式资格分别核定。 [M.L499](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/myos_fat32.c#L499) · [PROTO.L28](https://github.com/08822407d/MyOS2/blob/286e07656387/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L28) · [RULE01.L543](https://github.com/08822407d/MyOS2/blob/552830d984fc/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L543)"},"original_key":"R242-01 首笔实质诊断","within_original":[145,145],"navigation":["OR242",230,230,"c6c664524fb8"],"original_ledger_d245":{"origin":["D245",360,360,"2c625dfedb51"],"key":"/historical_signed_rows/CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01","type":"dict","value_short12":"5e32509653c1"},"predecessor_d246_diagnostic":{"origin":["D246",591,591,"d5c5658a874a"],"key":"/document_first_diagnostics/CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01","type":"dict","value_short12":"c2a34288408a"},"predecessor_i246_current":["I246",515,515,"908ea5c4f3f3"],"current_status":"维持已闭","original_members_key":"OR242/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01","D247_actual_consumption":[6738,6738,"b86d15fd829f","b45c595f136e"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01":{"filed_from":"OR243","primary":["OR243",229,231,"0b2c3de738df"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"86e64bf916b4","value":"## 本席首退 R243-01 与 D00-243\n\nR243-01 在本席原生轮首次登记于 2026-12-27T16:32:00.091344+08:00，本人自检首退条目按紧凑 JSON 的短签 910f24eff91c。C313.L117（be604ddef028）要求 R 指定范围的常数及精确槽语义逐项绑定到 T 的有型用途。R.L233 的 PCI_CAP_SIZEOF 为整数 4、公共传统能力头大小，含尾签 4027cf4ec16c。R.L312 的 PCI_MSI_RFU 为整数 3、能力 flags 剩余部分的位置，含尾签 9c0d575e5907。"},"original_key":"R243-01 首笔实质诊断","within_original":[144,146],"navigation":["OR243",231,231,"f2996061b16f"],"original_ledger_d245":{"origin":["D245",362,362,"24cfc09c3f42"],"key":"/historical_signed_rows/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01","type":"dict","value_short12":"2e75f2f0e4bf"},"predecessor_d246_diagnostic":{"origin":["D246",592,592,"f37841dbaa67"],"key":"/document_first_diagnostics/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01","type":"dict","value_short12":"460348c1c689"},"predecessor_i246_current":["I246",517,517,"44320deb8c24"],"current_status":"维持已闭","original_members_key":"OR243/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243::R243-01","D247_actual_consumption":[6739,6739,"79cd42cce342","ad722cb50371"],"E247_independent_result_type":"str"}}
{"CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01":{"filed_from":"OR244","primary":["OR244",255,255,"aa24ef05ade7"],"typed_use":{"type":"str","meaning":"按首审原诊断判同项缺口与原判","content_sha256_short12":"d4c8ce20cdbe","value":"**R244-01 OPEN，正式文档首退。** D244.L1047（含尾 5e38ef5bd1cd）的 /first_signature_and_sample/sample_references_literal 指向 D 本件 /new_technical_gap/graph_origins。打开 L1044 的目标，只含两图各自文件名、五数、签时、末行、汇总，逐格样本数为 0，紧凑值签 88ee4f36473b。同一 L1047 给的 sample_record_short12 为 45d589d09e1d。它实际匹配 FIRST244 的 /sample_reopen（L679–7974，含尾窗签 03145e383eac），其中 A、B 各 52 格，并有首笔采样的开始、结束。D244 对 FIRST244 的 source_ranges 登记全件及末行，未给出这个实际消费键。D244.L1048 起的 104 格属于 D 自己在 17:31 的重开。"},"original_key":"R244-01 首笔实质诊断","within_original":[170,170],"navigation":["OR244",255,255,"aa24ef05ade7"],"original_ledger_d245":{"origin":["D245",364,364,"fc157e97c23b"],"key":"/historical_signed_rows/CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01","type":"dict","value_short12":"c6edd2b6251c"},"predecessor_d246_diagnostic":{"origin":["D246",593,593,"79bc72fa5786"],"key":"/document_first_diagnostics/CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01","type":"dict","value_short12":"804ffa895621"},"predecessor_i246_current":["I246",519,519,"3c4fbaa38b96"],"current_status":"维持已闭","original_members_key":"OR244/first_issue_members","independent_consumer_key":"诊断 CORE-KERNEL-PCIE-REPORTING-FIELDS-244::R244-01","D247_actual_consumption":[6740,6740,"767f6fd1d97b","f16119046ece"],"E247_independent_result_type":"str"}}
```

## R246-01 与两类补充位置

25 个子键在本件重新打开原件，记录键窗、五数和原具名角色。另开的 R198-03 实质诊断仅保留安全语义，十二条规约用原项次和版本定位。三条可直接取得是十二条内部的子集。

```json
{"FIRST236":{"batch":236,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST236/snapshot","type":"str","value_short12":"3b1745a7b347"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:236:U236-01","status":"DEFERRED_TECHNICAL","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-96","first_recorded_task_id":"01a2b1e9-05f3-7bf2-a8ed-0aac9b4e4b00","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-26T18:45:51.761595+08:00"},"short_name":"FIRST236","safe_locator":"236 作者首笔证据 FIRST236 原键 snapshot 29d5bcfe6825","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST236 具名留存原件","version":"29d5bcfe6825","public_location_kind":"named_private_original","five":[321452,11744,0,0,"29d5bcfe6825"],"blob":"5b91821db318","line_count":11744,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[11744,11744,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST236",2,2,"ebce322950eb"],"key":"/qualified_id","type":"str","value_short12":"7a2b70133f3a"},"status":{"origin":["FIRST236",4,4,"fc689ecd74c0"],"key":"/status","type":"str","value_short12":"6f73d6d0d3a9"},"first_recorded_by":{"origin":["FIRST236",5,5,"456df2096f11"],"key":"/first_recorded_by","type":"str","value_short12":"fe026a89f5b5"},"first_recorded_task_id":{"origin":["FIRST236",6,6,"3b31b0050010"],"key":"/first_recorded_task_id","type":"str","value_short12":"c2e85a5a9aec"},"client_model":{"origin":["FIRST236",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST236",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST236",10,10,"df1ca182a941"],"key":"/first_recorded_at","type":"str","value_short12":"282225f89334"},"scope":{"origin":["FIRST236",12,12,"a77107324168"],"key":"/scope","type":"str","value_short12":"079ef68c538a"},"signature":{"origin":["FIRST236",11734,11743,"9161eff944cd"],"key":"/signature","type":"dict","value_short12":"ed8286024d84"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6742,6742,"bc4383f187b8"]}}
{"FIRST237":{"batch":237,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST237/snapshot","type":"str","value_short12":"73fb8cf93313"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:237:U237-01","status":"DEFERRED_TECHNICAL","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-97","first_recorded_task_id":"01a2b226-d91e-7e12-a78e-161d168dae67","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-26T19:50:16.641381+08:00"},"short_name":"FIRST237","safe_locator":"237 作者首笔证据 FIRST237 原键 snapshot e4b038cbe22c","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST237 具名留存原件","version":"e4b038cbe22c","public_location_kind":"named_private_original","five":[503633,19152,0,0,"e4b038cbe22c"],"blob":"78cdf224d9f2","line_count":19152,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[19152,19152,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST237",2,2,"69f41f20df9d"],"key":"/qualified_id","type":"str","value_short12":"299b0b3fede0"},"status":{"origin":["FIRST237",4,4,"fc689ecd74c0"],"key":"/status","type":"str","value_short12":"6f73d6d0d3a9"},"first_recorded_by":{"origin":["FIRST237",5,5,"f1c0b4b5b612"],"key":"/first_recorded_by","type":"str","value_short12":"b5254cc6159a"},"first_recorded_task_id":{"origin":["FIRST237",6,6,"f7c92027a6cc"],"key":"/first_recorded_task_id","type":"str","value_short12":"baaaa43b87dc"},"client_model":{"origin":["FIRST237",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST237",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST237",10,10,"396b74c5e2ac"],"key":"/first_recorded_at","type":"str","value_short12":"1c63c219ca67"},"scope":{"origin":["FIRST237",12,12,"d615572cf590"],"key":"/scope","type":"str","value_short12":"9d0b4a87f76b"},"signature":{"origin":["FIRST237",19142,19151,"42baa108f29f"],"key":"/signature","type":"dict","value_short12":"65fefa7526ed"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6743,6743,"3da6010d75bb"]}}
{"FIRST238":{"batch":238,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST238/snapshot","type":"str","value_short12":"b0115f174fd8"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:238:U238-01","status":"DEFERRED_TECHNICAL","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-98","first_recorded_task_id":"01a2b263-b3d8-7ff0-8187-4702f0dd1a2d","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-26T20:58:40.191626+08:00"},"short_name":"FIRST238","safe_locator":"238 作者首笔证据 FIRST238 原键 snapshot 15009b4020b9","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST238 具名留存原件","version":"15009b4020b9","public_location_kind":"named_private_original","five":[430310,15224,0,0,"15009b4020b9"],"blob":"e77e19cc022f","line_count":15224,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[15224,15224,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST238",2,2,"d55f57b52828"],"key":"/qualified_id","type":"str","value_short12":"0cb045bd025b"},"status":{"origin":["FIRST238",4,4,"fc689ecd74c0"],"key":"/status","type":"str","value_short12":"6f73d6d0d3a9"},"first_recorded_by":{"origin":["FIRST238",5,5,"78ee3dd31287"],"key":"/first_recorded_by","type":"str","value_short12":"1ef42c5231a0"},"first_recorded_task_id":{"origin":["FIRST238",6,6,"647a811e8dc6"],"key":"/first_recorded_task_id","type":"str","value_short12":"bcbc743a84a1"},"client_model":{"origin":["FIRST238",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST238",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST238",10,10,"0aedd46eefef"],"key":"/first_recorded_at","type":"str","value_short12":"01af3ebd61bc"},"scope":{"origin":["FIRST238",12,12,"e2475c6d4e5f"],"key":"/scope","type":"str","value_short12":"0841a4375f86"},"signature":{"origin":["FIRST238",15214,15223,"d2dfb0483f47"],"key":"/signature","type":"dict","value_short12":"97cdc59c2dbd"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6744,6744,"f0afcdadf29a"]}}
{"FIRST239":{"batch":239,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST239/snapshot","type":"str","value_short12":"42a458547dae"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:239:U239-01","status":"DEFERRED_WAITING_OWNER_AND_ORIGINAL_EVIDENCE","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-99","first_recorded_task_id":"01a2b2a5-35a5-77d3-b84c-e9d409838023","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-26T22:13:13.491278+08:00"},"short_name":"FIRST239","safe_locator":"239 作者首笔证据 FIRST239 原键 snapshot 458ff75dbc2d","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST239 具名留存原件","version":"458ff75dbc2d","public_location_kind":"named_private_original","five":[395888,20207,0,0,"458ff75dbc2d"],"blob":"461ffe8a34ce","line_count":20207,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[20207,20207,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST239",2,2,"69f2d77e2a93"],"key":"/qualified_id","type":"str","value_short12":"ed13d65de38b"},"status":{"origin":["FIRST239",4,4,"ac2d9c8748d0"],"key":"/status","type":"str","value_short12":"44c13fb0657d"},"first_recorded_by":{"origin":["FIRST239",5,5,"c0ba051ae228"],"key":"/first_recorded_by","type":"str","value_short12":"f61480439ce8"},"first_recorded_task_id":{"origin":["FIRST239",6,6,"c95af97c6d51"],"key":"/first_recorded_task_id","type":"str","value_short12":"5756d309fb7d"},"client_model":{"origin":["FIRST239",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST239",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST239",10,10,"f78405bfc614"],"key":"/first_recorded_at","type":"str","value_short12":"2aec219b89ac"},"scope":{"origin":["FIRST239",12,12,"fe9c0aaf562c"],"key":"/scope","type":"str","value_short12":"0f97a7cf8834"},"signature":{"origin":["FIRST239",20197,20206,"4080d4ff9df2"],"key":"/signature","type":"dict","value_short12":"254e58f72c22"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6745,6745,"01e47a5fd424"]}}
{"FIRST240":{"batch":240,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST240/snapshot","type":"str","value_short12":"40875315a12c"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:240:U240-01","status":"DEFERRED_NO_AUTHORIZED_OBSERVATION","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-100","first_recorded_task_id":"01a2b2eb-6e12-7411-99e1-63f165ffdbac","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-26T23:24:36.764624+08:00"},"short_name":"FIRST240","safe_locator":"240 作者首笔证据 FIRST240 原键 snapshot d1ed6f76cd45","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST240 具名留存原件","version":"d1ed6f76cd45","public_location_kind":"named_private_original","five":[399230,17886,0,0,"d1ed6f76cd45"],"blob":"e12024f37c5f","line_count":17886,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[17886,17886,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST240",2,2,"91b3f3cb3286"],"key":"/qualified_id","type":"str","value_short12":"4e8691ef6683"},"status":{"origin":["FIRST240",4,4,"8d9f74307c91"],"key":"/status","type":"str","value_short12":"75dd5f3d5b4a"},"first_recorded_by":{"origin":["FIRST240",5,5,"948c063d545b"],"key":"/first_recorded_by","type":"str","value_short12":"3218444a7467"},"first_recorded_task_id":{"origin":["FIRST240",6,6,"45f90c0bd912"],"key":"/first_recorded_task_id","type":"str","value_short12":"1dd2f67d2fd6"},"client_model":{"origin":["FIRST240",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST240",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST240",10,10,"b4a91ddd2be7"],"key":"/first_recorded_at","type":"str","value_short12":"1b231ed03e67"},"scope":{"origin":["FIRST240",12,12,"6bd5cdb50972"],"key":"/scope","type":"str","value_short12":"aa726fe48176"},"signature":{"origin":["FIRST240",17876,17885,"62971e98faa3"],"key":"/signature","type":"dict","value_short12":"cc08e4372c11"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6746,6746,"79cf02bbfa1e"]}}
{"FIRST241":{"batch":241,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST241/snapshot","type":"str","value_short12":"d782bd96fd60"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:241:U241-01","status":"DEFERRED_NO_AUTHORIZED_OBSERVATION","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-101","first_recorded_task_id":"01a2b5dd-f094-7cb2-a7c6-f4b6d058f47d","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-27T13:09:41.582692+08:00"},"short_name":"FIRST241","safe_locator":"241 作者首笔证据 FIRST241 原键 snapshot 5f18bb03f56b","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST241 具名留存原件","version":"5f18bb03f56b","public_location_kind":"named_private_original","five":[834797,31715,0,0,"5f18bb03f56b"],"blob":"9a05a8409ffb","line_count":31715,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[31715,31715,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST241",2,2,"a18c20db158b"],"key":"/qualified_id","type":"str","value_short12":"10df7cc48b6d"},"status":{"origin":["FIRST241",4,4,"8d9f74307c91"],"key":"/status","type":"str","value_short12":"75dd5f3d5b4a"},"first_recorded_by":{"origin":["FIRST241",5,5,"35d777860765"],"key":"/first_recorded_by","type":"str","value_short12":"f01422c0fed8"},"first_recorded_task_id":{"origin":["FIRST241",6,6,"b200a9e1195c"],"key":"/first_recorded_task_id","type":"str","value_short12":"e52d749375c4"},"client_model":{"origin":["FIRST241",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST241",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST241",10,10,"18553c839e35"],"key":"/first_recorded_at","type":"str","value_short12":"a0de88a12e9c"},"scope":{"origin":["FIRST241",12,12,"c59275359303"],"key":"/scope","type":"str","value_short12":"95035f7036bb"},"signature":{"origin":["FIRST241",31705,31714,"858ff7509ebf"],"key":"/signature","type":"dict","value_short12":"17f6089d4396"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6747,6747,"00e08239b761"]}}
{"FIRST242":{"batch":242,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST242/snapshot","type":"str","value_short12":"7232cc8c1ded"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:242:U242-01","status":"needs_evidence","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-102","first_recorded_task_id":"01a2b626-4a23-7f73-85c6-e1a08bb4b93e","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-27T14:37:12.645596+08:00"},"short_name":"FIRST242","safe_locator":"242 作者首笔证据 FIRST242 原键 snapshot 00afe38a196b","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST242 具名留存原件","version":"00afe38a196b","public_location_kind":"named_private_original","five":[606675,20961,0,0,"00afe38a196b"],"blob":"0eb5a0e364f5","line_count":20961,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[20961,20961,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST242",2,2,"6023ea9f700f"],"key":"/qualified_id","type":"str","value_short12":"53c2b8d8278c"},"status":{"origin":["FIRST242",4,4,"e5bb4cd04ff6"],"key":"/status","type":"str","value_short12":"0246baef5688"},"first_recorded_by":{"origin":["FIRST242",5,5,"f9aac1f99178"],"key":"/first_recorded_by","type":"str","value_short12":"569363226b73"},"first_recorded_task_id":{"origin":["FIRST242",6,6,"8c8a8e2c9150"],"key":"/first_recorded_task_id","type":"str","value_short12":"d2076a642b02"},"client_model":{"origin":["FIRST242",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST242",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST242",10,10,"6f068bfa1caf"],"key":"/first_recorded_at","type":"str","value_short12":"75c76476535f"},"scope":{"origin":["FIRST242",12,12,"3b9d9dee95a4"],"key":"/scope","type":"str","value_short12":"f65c62410dfc"},"signature":{"origin":["FIRST242",20951,20960,"f3cde1f04391"],"key":"/signature","type":"dict","value_short12":"aa15a3abc8c7"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6748,6748,"30efd8403bed"]}}
{"FIRST243":{"batch":243,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST243/snapshot","type":"str","value_short12":"60ac1640410f"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:243:U243-01","status":"DEFERRED_NEEDS_AUTHORIZED_EVIDENCE","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-103","first_recorded_task_id":"01a2b676-c112-7bb0-9b8d-e752b02c0a46","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-27T15:59:36.399239+08:00","turn_id":"01a2b676-ccf0-7ea0-9736-b2a404d111fb"},"short_name":"FIRST243","safe_locator":"243 作者首笔证据 FIRST243 原键 snapshot 9b2b685e07c7","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST243 具名留存原件","version":"9b2b685e07c7","public_location_kind":"named_private_original","five":[229679,8012,0,0,"9b2b685e07c7"],"blob":"cd33e0bb0add","line_count":8012,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[8012,8012,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST243",2,2,"f1c87c9c8891"],"key":"/qualified_id","type":"str","value_short12":"7b7138469979"},"status":{"origin":["FIRST243",4,4,"fcb377bbd117"],"key":"/status","type":"str","value_short12":"62ddd220c1af"},"first_recorded_by":{"origin":["FIRST243",5,5,"c3414dfada56"],"key":"/first_recorded_by","type":"str","value_short12":"7e53d899d31f"},"first_recorded_task_id":{"origin":["FIRST243",6,6,"6794f8860089"],"key":"/first_recorded_task_id","type":"str","value_short12":"b5077a9447a9"},"client_model":{"origin":["FIRST243",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST243",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST243",10,10,"87f1723b27af"],"key":"/first_recorded_at","type":"str","value_short12":"8fc13de683be"},"scope":{"origin":["FIRST243",12,12,"95a0beb13399"],"key":"/scope","type":"str","value_short12":"4596050abbb6"},"turn_id":{"origin":["FIRST243",7985,7985,"49486aa5c736"],"key":"/turn_id","type":"str","value_short12":"ddf3c0ceb396"},"signature":{"origin":["FIRST243",8002,8011,"67e2ae535550"],"key":"/signature","type":"dict","value_short12":"dc105a2cb6a0"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6749,6749,"cfc424548edd"]}}
{"FIRST244":{"batch":244,"named_artifact":"作者首笔证据","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/FIRST244/snapshot","type":"str","value_short12":"b15da273fa5c"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"MyOS2:244:U244-01","status":"DEFERRED_OWNER_AUTHORIZATION","first_recorded_by":"MYOS2-LEAD-002-CODEX-EXEC-104","first_recorded_task_id":"01a2b6c2-286b-78e2-b766-5aea96113753","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","first_recorded_at":"2026-12-27T17:19:14.366661+08:00"},"short_name":"FIRST244","safe_locator":"244 作者首笔证据 FIRST244 原键 snapshot 5af4a351fbc1","private_raw_preserved":true,"metadata":{"named_artifact":"FIRST244 具名留存原件","version":"5af4a351fbc1","public_location_kind":"named_private_original","five":[154026,8024,0,0,"5af4a351fbc1"],"blob":"1e2bf51677c6","line_count":8024,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[8024,8024,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["FIRST244",2,2,"3fb4215244f7"],"key":"/qualified_id","type":"str","value_short12":"942ffaae979b"},"status":{"origin":["FIRST244",4,4,"b8d2092f3d73"],"key":"/status","type":"str","value_short12":"fd1a543369e8"},"first_recorded_by":{"origin":["FIRST244",5,5,"7bbd4a85842b"],"key":"/first_recorded_by","type":"str","value_short12":"420c412e9dc7"},"first_recorded_task_id":{"origin":["FIRST244",6,6,"fa6e2df0a619"],"key":"/first_recorded_task_id","type":"str","value_short12":"09846d345a8b"},"client_model":{"origin":["FIRST244",7,7,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["FIRST244",9,9,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"first_recorded_at":{"origin":["FIRST244",10,10,"cccc22827520"],"key":"/first_recorded_at","type":"str","value_short12":"1801c7a1fcfd"},"scope":{"origin":["FIRST244",12,12,"50117e1c6027"],"key":"/scope","type":"str","value_short12":"bb9be6e1d984"},"sample_reopen":{"origin":["FIRST244",679,7974,"03145e383eac"],"key":"/sample_reopen","type":"dict","value_short12":"45d589d09e1d"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6750,6750,"42cea650a518"]}}
{"DS244":{"batch":244,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/DS244/snapshot","type":"str","value_short12":"11139e385932"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{},"short_name":"DS244","safe_locator":"244 作者取数、交回或独立回读原件 DS244 原键 snapshot a1d186aefbcb","private_raw_preserved":true,"metadata":{"named_artifact":"DS244 具名留存原件","version":"a1d186aefbcb","public_location_kind":"named_private_original","five":[126382,7296,0,0,"a1d186aefbcb"],"blob":"04edef38cdbb","line_count":7296,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[7296,7296,"412ca345ccf7"]},"original_key_uses":{"A":{"origin":["DS244",3,3648,"a41ef654dbf1"],"key":"/A","type":"dict","value_short12":"4ff786aa5b1d"},"B":{"origin":["DS244",3649,7294,"b7efba9bddee"],"key":"/B","type":"dict","value_short12":"4cc1eb4c457c"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6751,6751,"bc88f4e9d27e"]}}
{"TS244":{"batch":244,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/TS244/snapshot","type":"str","value_short12":"b93259fd33c3"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{},"short_name":"TS244","safe_locator":"244 作者取数、交回或独立回读原件 TS244 原键 snapshot 0dec8eea4c36","private_raw_preserved":true,"metadata":{"named_artifact":"TS244 具名留存原件","version":"0dec8eea4c36","public_location_kind":"named_private_original","five":[126382,7296,0,0,"0dec8eea4c36"],"blob":"bc8656e80301","line_count":7296,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[7296,7296,"412ca345ccf7"]},"original_key_uses":{"A":{"origin":["TS244",3,3648,"a41ef654dbf1"],"key":"/A","type":"dict","value_short12":"4ff786aa5b1d"},"B":{"origin":["TS244",3649,7294,"b7efba9bddee"],"key":"/B","type":"dict","value_short12":"4cc1eb4c457c"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6752,6752,"cf276569e577"]}}
{"ES244":{"batch":244,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/ES244/snapshot","type":"str","value_short12":"85d3591d34ce"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{},"short_name":"ES244","safe_locator":"244 作者取数、交回或独立回读原件 ES244 原键 snapshot 023b713e0f0c","private_raw_preserved":true,"metadata":{"named_artifact":"ES244 具名留存原件","version":"023b713e0f0c","public_location_kind":"named_private_original","five":[126382,7296,0,0,"023b713e0f0c"],"blob":"7a5ff9f4065e","line_count":7296,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[7296,7296,"412ca345ccf7"]},"original_key_uses":{"A":{"origin":["ES244",3,3648,"a41ef654dbf1"],"key":"/A","type":"dict","value_short12":"4ff786aa5b1d"},"B":{"origin":["ES244",3649,7294,"b7efba9bddee"],"key":"/B","type":"dict","value_short12":"4cc1eb4c457c"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6753,6753,"5ad08cfb457a"]}}
{"MS244":{"batch":244,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/MS244/snapshot","type":"str","value_short12":"d231d39a00b5"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{},"short_name":"MS244","safe_locator":"244 作者取数、交回或独立回读原件 MS244 原键 snapshot 0447e0d499f8","private_raw_preserved":true,"metadata":{"named_artifact":"MS244 具名留存原件","version":"0447e0d499f8","public_location_kind":"named_private_original","five":[126382,7296,0,0,"0447e0d499f8"],"blob":"e45dec678aae","line_count":7296,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[7296,7296,"412ca345ccf7"]},"original_key_uses":{"A":{"origin":["MS244",3,3648,"a41ef654dbf1"],"key":"/A","type":"dict","value_short12":"4ff786aa5b1d"},"B":{"origin":["MS244",3649,7294,"b7efba9bddee"],"key":"/B","type":"dict","value_short12":"4cc1eb4c457c"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6754,6754,"232d7802760c"]}}
{"R1":{"batch":237,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/R1/snapshot","type":"str","value_short12":"cf29b31ff683"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-01","id":"R237-01","status":"RETURN_DOCUMENTATION","reviewed_by":"MYOS2-LEAD-002-CODEX-REVIEW-237","reviewer_task_id":"01a2b23d-9e86-71f3-b040-87aeb5fbc3d0","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-26T20:16:59.027+08:00"},"short_name":"R1","safe_locator":"237 具名独审原件 R1 原键 snapshot 12b1d6bc11d9","private_raw_preserved":true,"metadata":{"named_artifact":"R1 具名留存原件","version":"12b1d6bc11d9","public_location_kind":"named_private_original","five":[23872,837,0,0,"12b1d6bc11d9"],"blob":"d705a5ae3c42","line_count":837,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[837,837,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["R1",2,2,"46e9907010fd"],"key":"/qualified_id","type":"str","value_short12":"372e8b87d222"},"id":{"origin":["R1",3,3,"0f651140e58a"],"key":"/id","type":"str","value_short12":"9f7ef24eb240"},"status":{"origin":["R1",5,5,"4585ae798273"],"key":"/status","type":"str","value_short12":"1bcbb8fad0fd"},"reviewed_by":{"origin":["R1",6,6,"d67511e08559"],"key":"/reviewed_by","type":"str","value_short12":"a72cd2bab942"},"reviewer_task_id":{"origin":["R1",7,7,"f74a013624a5"],"key":"/reviewer_task_id","type":"str","value_short12":"2e42c0855205"},"client_model":{"origin":["R1",8,8,"c682c60474ee"],"key":"/client_model","type":"str","value_short12":"226ea3c8be70"},"backend_attestation":{"origin":["R1",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"signed_at":{"origin":["R1",17,17,"3ea59b2f194e"],"key":"/signed_at","type":"str","value_short12":"91a6b75ba053"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6755,6755,"419579a81438"]}}
{"R2":{"batch":237,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/R2/snapshot","type":"str","value_short12":"be62383e8719"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237::R237-02","id":"R237-02","status":"RETURN_DOCUMENTATION","reviewed_by":"MYOS2-LEAD-002-CODEX-REVIEW-237","reviewer_task_id":"01a2b23d-9e86-71f3-b040-87aeb5fbc3d0","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-26T20:16:59.427+08:00"},"short_name":"R2","safe_locator":"237 具名独审原件 R2 原键 snapshot cc74f873e796","private_raw_preserved":true,"metadata":{"named_artifact":"R2 具名留存原件","version":"cc74f873e796","public_location_kind":"named_private_original","five":[7699,245,0,0,"cc74f873e796"],"blob":"859a5413192e","line_count":245,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[245,245,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["R2",2,2,"e3b31dff1e89"],"key":"/qualified_id","type":"str","value_short12":"f4ad702d5b5c"},"id":{"origin":["R2",3,3,"fc37f1d89cfa"],"key":"/id","type":"str","value_short12":"096b8e618b71"},"status":{"origin":["R2",5,5,"4585ae798273"],"key":"/status","type":"str","value_short12":"1bcbb8fad0fd"},"reviewed_by":{"origin":["R2",6,6,"d67511e08559"],"key":"/reviewed_by","type":"str","value_short12":"a72cd2bab942"},"reviewer_task_id":{"origin":["R2",7,7,"f74a013624a5"],"key":"/reviewer_task_id","type":"str","value_short12":"2e42c0855205"},"client_model":{"origin":["R2",8,8,"c682c60474ee"],"key":"/client_model","type":"str","value_short12":"226ea3c8be70"},"backend_attestation":{"origin":["R2",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"signed_at":{"origin":["R2",17,17,"c729819cfe09"],"key":"/signed_at","type":"str","value_short12":"1214b0bed1f9"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6756,6756,"75b1d925cc27"]}}
{"RET241_1":{"batch":241,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/RET241_1/snapshot","type":"str","value_short12":"d936ca107b80"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-01","decision":"RETURN_DOCUMENTATION","status":"OPEN","reviewed_by":"MYOS2-LEAD-002-CODEX-REVIEW-241","reviewer_task_id":"01a2b5fa-316f-70d1-8cc0-061cea8dc10a","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-27T13:37:52.853344+08:00"},"short_name":"RET241_1","safe_locator":"241 具名独审原件 RET241_1 原键 snapshot 25526c1f7cda","private_raw_preserved":true,"metadata":{"named_artifact":"RET241_1 具名留存原件","version":"25526c1f7cda","public_location_kind":"named_private_original","five":[2119,65,0,0,"25526c1f7cda"],"blob":"db84cd1af773","line_count":65,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[65,65,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["RET241_1",2,2,"e4f7ec09f848"],"key":"/qualified_id","type":"str","value_short12":"694f3fdb2245"},"decision":{"origin":["RET241_1",4,4,"19b284713318"],"key":"/decision","type":"str","value_short12":"1bcbb8fad0fd"},"status":{"origin":["RET241_1",5,5,"0217f8e0eb9f"],"key":"/status","type":"str","value_short12":"be0a10fd9736"},"reviewed_by":{"origin":["RET241_1",6,6,"703ca99d90b9"],"key":"/reviewed_by","type":"str","value_short12":"b11c48b51cf9"},"reviewer_task_id":{"origin":["RET241_1",7,7,"8270944c4400"],"key":"/reviewer_task_id","type":"str","value_short12":"8c2140c57df5"},"client_model":{"origin":["RET241_1",8,8,"c682c60474ee"],"key":"/client_model","type":"str","value_short12":"226ea3c8be70"},"backend_attestation":{"origin":["RET241_1",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"signed_at":{"origin":["RET241_1",11,11,"8a722fdb4cda"],"key":"/signed_at","type":"str","value_short12":"463ee2d37e5a"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6757,6757,"f2a4e439b20c"]}}
{"COMPARE241":{"batch":241,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/COMPARE241/snapshot","type":"str","value_short12":"f827d6ebd5e0"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"at":"2026-12-27T13:08:38.030849+08:00"},"short_name":"COMPARE241","safe_locator":"241 作者取数、交回或独立回读原件 COMPARE241 原键 snapshot f68734be332c","private_raw_preserved":true,"metadata":{"named_artifact":"COMPARE241 具名留存原件","version":"f68734be332c","public_location_kind":"named_private_original","five":[644191,24662,0,0,"f68734be332c"],"blob":"53b5438c9cf9","line_count":24662,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[24662,24662,"412ca345ccf7"]},"original_key_uses":{"at":{"origin":["COMPARE241",2,2,"5f17ee2a6702"],"key":"/at","type":"str","value_short12":"e4e6c24d6793"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6758,6758,"75d2f9f39bb3"]}}
{"RET241_2":{"batch":241,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/RET241_2/snapshot","type":"str","value_short12":"5d2837d971f3"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241::R241-02","decision":"RETURN_DOCUMENTATION","status":"OPEN","reviewed_by":"MYOS2-LEAD-002-CODEX-REVIEW-241","reviewer_task_id":"01a2b5fa-316f-70d1-8cc0-061cea8dc10a","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-27T13:47:22.852370+08:00"},"short_name":"RET241_2","safe_locator":"241 具名独审原件 RET241_2 原键 snapshot aabd5f005ee0","private_raw_preserved":true,"metadata":{"named_artifact":"RET241_2 具名留存原件","version":"aabd5f005ee0","public_location_kind":"named_private_original","five":[5206,167,0,0,"aabd5f005ee0"],"blob":"c02bad5aebed","line_count":167,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[167,167,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["RET241_2",2,2,"c78b455f8af3"],"key":"/qualified_id","type":"str","value_short12":"59f5aabfc2a0"},"decision":{"origin":["RET241_2",4,4,"19b284713318"],"key":"/decision","type":"str","value_short12":"1bcbb8fad0fd"},"status":{"origin":["RET241_2",5,5,"0217f8e0eb9f"],"key":"/status","type":"str","value_short12":"be0a10fd9736"},"reviewed_by":{"origin":["RET241_2",6,6,"703ca99d90b9"],"key":"/reviewed_by","type":"str","value_short12":"b11c48b51cf9"},"reviewer_task_id":{"origin":["RET241_2",7,7,"8270944c4400"],"key":"/reviewer_task_id","type":"str","value_short12":"8c2140c57df5"},"client_model":{"origin":["RET241_2",8,8,"c682c60474ee"],"key":"/client_model","type":"str","value_short12":"226ea3c8be70"},"backend_attestation":{"origin":["RET241_2",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"signed_at":{"origin":["RET241_2",11,11,"9140ab90ef46"],"key":"/signed_at","type":"str","value_short12":"cf4ce3126791"},"scope":{"origin":["RET241_2",99,99,"cf2055ac3f1e"],"key":"/scope","type":"int","value_short12":"349c41201b62"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6759,6759,"3cd9db86f2c6"]}}
{"R234FIRST":{"batch":234,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/R234FIRST/snapshot","type":"str","value_short12":"734eae8ebc25"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"reviewer":"MYOS2-LEAD-002-CODEX-REVIEW-234","task_id":"01a2b085-2ab8-73d3-b1fd-e3be9fefe1e0"},"short_name":"R234FIRST","safe_locator":"234 具名独审原件 R234FIRST 原键 snapshot 23e6d2b65c72","private_raw_preserved":true,"metadata":{"named_artifact":"R234FIRST 具名留存原件","version":"23e6d2b65c72","public_location_kind":"named_private_original","five":[4758,174,0,0,"23e6d2b65c72"],"blob":"ebcdb4e30273","line_count":174,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[174,174,"412ca345ccf7"]},"original_key_uses":{"reviewer":{"origin":["R234FIRST",5,5,"5316d68582c6"],"key":"/reviewer","type":"str","value_short12":"adf44fb5a594"},"task_id":{"origin":["R234FIRST",6,6,"1f716ebab728"],"key":"/task_id","type":"str","value_short12":"2228d4c76aa0"},"scope":{"origin":["R234FIRST",173,173,"39262e193836"],"key":"/scope","type":"str","value_short12":"b7afa9dff273"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6760,6760,"c9aed3870d08"]}}
{"ASC242":{"batch":242,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/ASC242/snapshot","type":"str","value_short12":"96551d457b9d"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"task_id":"01a2b626-4a23-7f73-85c6-e1a08bb4b93e","canonical":"MYOS2-LEAD-002-CODEX-EXEC-102","authored_by":"MYOS2-LEAD-002-CODEX-EXEC-102","author_task_id":"01a2b626-4a23-7f73-85c6-e1a08bb4b93e","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED"},"short_name":"ASC242","safe_locator":"242 作者取数、交回或独立回读原件 ASC242 原键 snapshot 2bb934a5aafa","private_raw_preserved":true,"metadata":{"named_artifact":"ASC242 具名留存原件","version":"2bb934a5aafa","public_location_kind":"named_private_original","five":[20430,1117,0,0,"2bb934a5aafa"],"blob":"2ebe6174750d","line_count":1117,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[1117,1117,"412ca345ccf7"]},"original_key_uses":{"task_id":{"origin":["ASC242",3,3,"facb496fb2a5"],"key":"/task_id","type":"str","value_short12":"d2076a642b02"},"canonical":{"origin":["ASC242",4,4,"40079c490e86"],"key":"/canonical","type":"str","value_short12":"569363226b73"},"authored_by":{"origin":["ASC242",6,6,"f69acc8c7c71"],"key":"/authored_by","type":"str","value_short12":"569363226b73"},"author_task_id":{"origin":["ASC242",7,7,"2b65f247a257"],"key":"/author_task_id","type":"str","value_short12":"d2076a642b02"},"client_model":{"origin":["ASC242",8,8,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["ASC242",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6761,6761,"df0dfa99d60c"]}}
{"HB242":{"batch":242,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/HB242/snapshot","type":"str","value_short12":"9936ebbd69c9"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"task_id":"01a2b626-4a23-7f73-85c6-e1a08bb4b93e","canonical":"MYOS2-LEAD-002-CODEX-EXEC-102","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED"},"short_name":"HB242","safe_locator":"242 作者取数、交回或独立回读原件 HB242 原键 snapshot b2283c333c22","private_raw_preserved":true,"metadata":{"named_artifact":"HB242 具名留存原件","version":"b2283c333c22","public_location_kind":"named_private_original","five":[1345,24,0,0,"b2283c333c22"],"blob":"ba29dcb69609","line_count":24,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[24,24,"412ca345ccf7"]},"original_key_uses":{"task_id":{"origin":["HB242",2,2,"facb496fb2a5"],"key":"/task_id","type":"str","value_short12":"d2076a642b02"},"canonical":{"origin":["HB242",3,3,"40079c490e86"],"key":"/canonical","type":"str","value_short12":"569363226b73"},"p6":{"origin":["HB242",17,17,"d8f6e0f0788b"],"key":"/p6","type":"str","value_short12":"ded030953f4e"},"client_model":{"origin":["HB242",21,21,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["HB242",23,23,"7a7a186dccea"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6762,6762,"039fedaa7009"]}}
{"STOP242":{"batch":242,"named_artifact":"作者取数、交回或独立回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/STOP242/snapshot","type":"str","value_short12":"c1e1c7062add"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"task_id":"01a2b626-4a23-7f73-85c6-e1a08bb4b93e","author":"MYOS2-LEAD-002-CODEX-EXEC-102","client_model":"gpt-6.2-sol","backend_attestation":"UNATTESTED","state":"READY_FOR_MAINLINE_REVIEW / STOP_WRITING","signed_at":"2026-12-27T14:56:14+08:00"},"short_name":"STOP242","safe_locator":"242 作者取数、交回或独立回读原件 STOP242 原键 snapshot 6d01f7e1e05c","private_raw_preserved":true,"metadata":{"named_artifact":"STOP242 具名留存原件","version":"6d01f7e1e05c","public_location_kind":"named_private_original","five":[2905,114,0,0,"6d01f7e1e05c"],"blob":"c950ebbcd34d","line_count":114,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[114,114,"412ca345ccf7"]},"original_key_uses":{"task_id":{"origin":["STOP242",2,2,"facb496fb2a5"],"key":"/task_id","type":"str","value_short12":"d2076a642b02"},"author":{"origin":["STOP242",3,3,"bae5d7dd5f6c"],"key":"/author","type":"str","value_short12":"569363226b73"},"client_model":{"origin":["STOP242",4,4,"eb23ea54ea8c"],"key":"/client_model","type":"str","value_short12":"b6e3e7135ae9"},"backend_attestation":{"origin":["STOP242",6,6,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"author_G04_native":{"origin":["STOP242",9,13,"764fe93aff69"],"key":"/author_G04_native","type":"dict","value_short12":"e90ec5030b59"},"state":{"origin":["STOP242",112,112,"4e6694cfff86"],"key":"/state","type":"str","value_short12":"307899f6ae29"},"signed_at":{"origin":["STOP242",113,113,"38b791b8b636"],"key":"/signed_at","type":"str","value_short12":"1269801a162c"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6763,6763,"8183cc9c4d37"]}}
{"RET242":{"batch":242,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/RET242/snapshot","type":"str","value_short12":"ed595fb53cbd"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"qualified_id":"CORE-KERNEL-FAT32-FSINFO-VIEWS-242::R242-01","status":"OPEN","reviewed_by":"MYOS2-LEAD-002-CODEX-REVIEW-242","reviewer_task_id":"01a2b649-8c17-7002-baba-86b5e82018f4","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-27T15:14:37.897073+08:00"},"short_name":"RET242","safe_locator":"242 具名独审原件 RET242 原键 snapshot e0c6349f0557","private_raw_preserved":true,"metadata":{"named_artifact":"RET242 具名留存原件","version":"e0c6349f0557","public_location_kind":"named_private_original","five":[2192,76,0,0,"e0c6349f0557"],"blob":"2562ee1c4600","line_count":76,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[76,76,"412ca345ccf7"]},"original_key_uses":{"qualified_id":{"origin":["RET242",2,2,"b697fcf9f02f"],"key":"/qualified_id","type":"str","value_short12":"2a8b3cf6c4ae"},"status":{"origin":["RET242",4,4,"0217f8e0eb9f"],"key":"/status","type":"str","value_short12":"be0a10fd9736"},"reviewed_by":{"origin":["RET242",6,6,"5e6e644cb99f"],"key":"/reviewed_by","type":"str","value_short12":"776095a4e7bb"},"reviewer_task_id":{"origin":["RET242",7,7,"6d246470609d"],"key":"/reviewer_task_id","type":"str","value_short12":"99318ea0ee14"},"client_model":{"origin":["RET242",8,8,"c682c60474ee"],"key":"/client_model","type":"str","value_short12":"226ea3c8be70"},"backend_attestation":{"origin":["RET242",10,10,"8ce44c13b7a4"],"key":"/backend_attestation","type":"str","value_short12":"b34aae2a3a1a"},"signed_at":{"origin":["RET242",11,11,"b184bd2a83b4"],"key":"/signed_at","type":"str","value_short12":"d6128ec8199e"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6764,6764,"e2393f112fc6"]}}
{"ADOPTION242":{"batch":242,"named_artifact":"具名独审原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/ADOPTION242/snapshot","type":"str","value_short12":"5e9f555d5b50"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"task_id":"01a2b649-8c17-7002-baba-86b5e82018f4","decision":"RETURN_DOCUMENTATION"},"short_name":"ADOPTION242","safe_locator":"242 具名独审原件 ADOPTION242 原键 snapshot ec1b39d9b35d","private_raw_preserved":true,"metadata":{"named_artifact":"ADOPTION242 具名留存原件","version":"ec1b39d9b35d","public_location_kind":"named_private_original","five":[1828,29,0,0,"ec1b39d9b35d"],"blob":"843ebc4103d3","line_count":29,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[29,29,"412ca345ccf7"]},"original_key_uses":{"task_id":{"origin":["ADOPTION242",2,2,"2facfcaa27f5"],"key":"/task_id","type":"str","value_short12":"99318ea0ee14"},"decision":{"origin":["ADOPTION242",4,4,"19b284713318"],"key":"/decision","type":"str","value_short12":"1bcbb8fad0fd"},"bounded_technical":{"origin":["ADOPTION242",5,5,"91928179e1c1"],"key":"/bounded_technical","type":"str","value_short12":"1d016cde7733"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6765,6765,"3c403c86955c"]}}
{"READBACK242":{"batch":242,"named_artifact":"主线采纳或回读原件","original_key":{"origin":["D246",12,12,"5ba38ef7250b"],"key":"/source_versions/READBACK242/snapshot","type":"str","value_short12":"53f0dbf0490d"},"source_field":["D246",12,12,"5ba38ef7250b"],"signature_or_origin":{"at":"2026-12-27T15:45:44+08:00"},"short_name":"READBACK242","safe_locator":"242 主线采纳或回读原件 READBACK242 原键 snapshot 55aa7327b7cf","private_raw_preserved":true,"metadata":{"named_artifact":"READBACK242 具名留存原件","version":"55aa7327b7cf","public_location_kind":"named_private_original","five":[5584,312,0,0,"55aa7327b7cf"],"blob":"a73ff29739bc","line_count":312,"first_line":[1,1,"a6fb08fda1ac"],"last_line":[312,312,"412ca345ccf7"]},"original_key_uses":{"at":{"origin":["READBACK242",2,2,"c7992b8a086c"],"key":"/at","type":"str","value_short12":"405f8312c035"},"refs":{"origin":["READBACK242",4,9,"5dfb28f3f0ec"],"key":"/refs","type":"dict","value_short12":"fe9e679eb5b1"}},"predecessor_actual_use":["D246",13,13,"0ee51607d991"],"git_tree_entries":{"exec":false,"lead":false},"D247_actual_consumption":[6766,6766,"c92c0b492c1a"]}}
{"separate_boundaries":{"R198_03":{"primary":["OR198",270,270,"962c9803f48a"],"inner_line":179,"diagnostic_key":{"origin":["D246",498,498,"eb5e1a3112ea"],"key":"/document_first_diagnostics/CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03/diagnostic/original_diagnosis","type":"str","value_short12":"7bbfc0807bd5"},"safe_meaning":"审查原件用短相对写法指出本地证据素材的来源。247 只保留原键、初发表件、实质窗和短签。","result":"同类公开边界核对。历史判闭维持，独审另判本批补证。"},"M245_rule_ranges":[{"original_index":17,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/16","type":"dict","value_short12":"cb73f997d65e"},"version":"MA 1.1-r10.359","confirmed_source_name":"49-common-guidance-1.1-r10.359-release.md","source_sha256_short12":"747381e11a89","source_five":[3703,17,0,0,"747381e11a89"],"physical_window":[1,17,"747381e11a89"],"window_five":[3703,17,0,0,"747381e11a89"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 17 项 49-common-guidance-1.1-r10.359-release.md 747381e11a89 固定窗 1–17"},{"original_index":18,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/17","type":"dict","value_short12":"33ad99a08894"},"version":"MA 1.1-r10.359","confirmed_source_name":"04-pack.md","source_sha256_short12":"d93ef66c34dc","source_five":[8179,35,0,0,"d93ef66c34dc"],"physical_window":[1,35,"d93ef66c34dc"],"window_five":[8179,35,0,0,"d93ef66c34dc"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 18 项 04-pack.md d93ef66c34dc 固定窗 1–35"},{"original_index":19,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/18","type":"dict","value_short12":"0ec5b6617855"},"version":"MA 1.1-r10.359","confirmed_source_name":"05-distribution.md","source_sha256_short12":"2895ff5b585b","source_five":[4787,33,0,0,"2895ff5b585b"],"physical_window":[1,33,"2895ff5b585b"],"window_five":[4787,33,0,0,"2895ff5b585b"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 19 项 05-distribution.md 2895ff5b585b 固定窗 1–33"},{"original_index":20,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/19","type":"dict","value_short12":"85e0bb0d57bd"},"version":"MA fixed navigation","confirmed_source_name":"behavior-guidance-entry.md","source_sha256_short12":"b6f90a7ded46","source_five":[5777,49,0,0,"b6f90a7ded46"],"physical_window":[1,49,"b6f90a7ded46"],"window_five":[5777,49,0,0,"b6f90a7ded46"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 20 项 behavior-guidance-entry.md b6f90a7ded46 固定窗 1–49"},{"original_index":21,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/20","type":"dict","value_short12":"8127146ea89f"},"version":"MA fixed navigation","confirmed_source_name":"model-registry.md","source_sha256_short12":"d028276fd654","source_five":[18054,94,0,0,"d028276fd654"],"physical_window":[1,94,"d028276fd654"],"window_five":[18054,94,0,0,"d028276fd654"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 21 项 model-registry.md d028276fd654 固定窗 1–94"},{"original_index":22,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/21","type":"dict","value_short12":"8b0792021136"},"version":"Mne task-local","confirmed_source_name":"README.md","source_sha256_short12":"6470d9888f7e","source_five":[9030,44,0,0,"6470d9888f7e"],"physical_window":[1,44,"6470d9888f7e"],"window_five":[9030,44,0,0,"6470d9888f7e"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 22 项 README.md 6470d9888f7e 固定窗 1–44"},{"original_index":23,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/22","type":"dict","value_short12":"8cfd9d99130d"},"version":"Mne task-local","confirmed_source_name":"receive-mnemosyne-handoff.md","source_sha256_short12":"27c9c8ae49f3","source_five":[5563,86,0,0,"27c9c8ae49f3"],"physical_window":[1,86,"27c9c8ae49f3"],"window_five":[5563,86,0,0,"27c9c8ae49f3"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 23 项 receive-mnemosyne-handoff.md 27c9c8ae49f3 固定窗 1–86"},{"original_index":24,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/23","type":"dict","value_short12":"ae7c5fd4d6a7"},"version":"Mne task-local","confirmed_source_name":"human-approved-spec.md","source_sha256_short12":"6565dda20b88","source_five":[26857,272,0,0,"6565dda20b88"],"physical_window":[186,205,"2bdde7d5727a"],"window_five":[3366,20,0,0,"2bdde7d5727a"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 24 项 human-approved-spec.md 6565dda20b88 固定窗 186–205"},{"original_index":25,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/24","type":"dict","value_short12":"1a3ce6667973"},"version":"Mne task-local","confirmed_source_name":"project-research-display-name-registry-v0.1.md","source_sha256_short12":"44623fc0b5cd","source_five":[58846,595,0,0,"44623fc0b5cd"],"physical_window":[445,595,"cac638b16b60"],"window_five":[14228,151,0,0,"cac638b16b60"],"available_by_literal":false,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 25 项 project-research-display-name-registry-v0.1.md 44623fc0b5cd 固定窗 445–595"},{"original_index":26,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/25","type":"dict","value_short12":"d9ab8033cc05"},"version":"MA 1.1-r10.359","confirmed_source_name":"README.md","source_sha256_short12":"2022395d8ee4","source_five":[2607,19,0,0,"2022395d8ee4"],"physical_window":[1,19,"2022395d8ee4"],"window_five":[2607,19,0,0,"2022395d8ee4"],"available_by_literal":true,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 26 项 README.md 2022395d8ee4 固定窗 1–19"},{"original_index":27,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/26","type":"dict","value_short12":"51c52ef5a234"},"version":"MA 1.1-r10.359","confirmed_source_name":"README.md","source_sha256_short12":"8a04c2610fe0","source_five":[7073,94,0,0,"8a04c2610fe0"],"physical_window":[1,94,"8a04c2610fe0"],"window_five":[7073,94,0,0,"8a04c2610fe0"],"available_by_literal":true,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 27 项 README.md 8a04c2610fe0 固定窗 1–94"},{"original_index":28,"original_key":{"origin":["M245",40,40,"d0392d405513"],"key":"/read_ledger/rule_ranges/27","type":"dict","value_short12":"cf768b03ff7c"},"version":"MA 1.1-r10.359","confirmed_source_name":"FULL-RULES.md","source_sha256_short12":"c875594cc212","source_five":[103946,572,0,0,"c875594cc212"],"physical_window":[1,572,"c875594cc212"],"window_five":[103946,572,0,0,"c875594cc212"],"available_by_literal":true,"private_raw_preserved":true,"safe_locator":"M245 规约索引第 28 项 FULL-RULES.md c875594cc212 固定窗 1–572"}],"counts":{"source_version_snapshots":25,"historical_diagnosis":1,"rule_ranges":12,"direct_among_rule_ranges":3},"D_own_actual_consumer":{"R198_03":[6767,6767,"102fb8d8ca51"],"M245_rule_ranges":[6768,6768,"a7b33fce1aaa"]}},"old_signed_reviews":{"245::R245-01_first_review":{"original":{"origin":["REVIEW245",2,181,"375e17f3948b"],"key":"/R245-01_first_review","type":"dict","value_short12":"8b1bf384741b"},"original_selected_fields":{"qualified_id":"CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-01","state":"OPEN","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-245","task_id":"01a2b733-7b61-71a2-94b7-8c681afc1d9d","turn_id":"01a2b733-965c-7480-ad9f-7c1eb662dd7c","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-27T19:26:18.287257+08:00"},"published_window":["I245",133,133,"85dc8282f7fb"]},"245::R245-02_first_review":{"original":{"origin":["REVIEW245",182,439,"f84b50fe3dc6"],"key":"/R245-02_first_review","type":"dict","value_short12":"02506e3f5705"},"original_selected_fields":{"qualified_id":"CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-02","state":"OPEN","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-245","task_id":"01a2b733-7b61-71a2-94b7-8c681afc1d9d","turn_id":"01a2b733-965c-7480-ad9f-7c1eb662dd7c","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-27T19:28:04.538877+08:00"},"published_window":["I245",134,134,"7a9b984d61a6"]},"245::R245-03_first_review":{"original":{"origin":["REVIEW245",3196,4678,"21f5960c4a6b"],"key":"/R245-03_first_review","type":"dict","value_short12":"6a341ef06e5e"},"original_selected_fields":{"qualified_id":"CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-03","state":"OPEN","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-245","task_id":"01a2b733-7b61-71a2-94b7-8c681afc1d9d","turn_id":"01a2b733-965c-7480-ad9f-7c1eb662dd7c","client_model":"gpt-6.2-astra","backend_attestation":"UNATTESTED","signed_at":"2026-12-27T19:31:40.621903+08:00"},"published_window":["I245",135,135,"dab6a9e5ef19"]},"245::D00_245_decision":{"original":{"origin":["REVIEW245",5044,5084,"fa8fa9576ede"],"key":"/D00_245_decision","type":"dict","value_short12":"3c535819d78d"},"original_selected_fields":{"id":"D00-245","signed_by":"MYOS2-LEAD-002-CODEX-REVIEW-245","task_id":"01a2b733-7b61-71a2-94b7-8c681afc1d9d","turn_id":"01a2b733-965c-7480-ad9f-7c1eb662dd7c","signed_at":"2026-12-27T19:32:02.455154+08:00","decision":"OPEN","author_frozen_members":[],"independent_members":{"R245-01":["2026-12-27T19:26:18.287257+08:00","OPEN","8b1bf384741b"],"R245-02":["2026-12-27T19:28:04.538877+08:00","OPEN","02506e3f5705"],"R245-03":["2026-12-27T19:31:40.621903+08:00","OPEN","6a341ef06e5e"]},"all_closed":false},"published_window":["I245",136,136,"a31118302884"]},"246::R245_01_substantive_time_check":{"original":{"origin":["REVIEW246",629,862,"ea9519cbfc45"],"key":"/R245_01_substantive_time_check","type":"dict","value_short12":"3df06c5dc7bc"},"original_selected_fields":{"signer":"MYOS2-LEAD-002-CODEX-REVIEW-246","task_id":"01a2b782-6621-7d71-a196-566d105685f5","turn_id":"01a2b782-7516-7d72-9a5f-68df69063bcb","verdict":"CLOSED","qualified_id":"CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-01","signed_at":"2026-12-27T20:45:20.378055+08:00"},"published_window":["I246",173,173,"a808b68d0805"]},"246::R245_01_decision":{"original":{"origin":["REVIEW246",863,933,"4ae4ebda4667"],"key":"/R245_01_decision","type":"dict","value_short12":"58dbe6b419c6"},"original_selected_fields":{"signer":"MYOS2-LEAD-002-CODEX-REVIEW-246","task_id":"01a2b782-6621-7d71-a196-566d105685f5","turn_id":"01a2b782-7516-7d72-9a5f-68df69063bcb","verdict":"OPEN","qualified_id":"CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-01","signed_at":"2026-12-27T20:47:50.717831+08:00"},"published_window":["I246",173,173,"a808b68d0805"]},"246::R245_02_decision":{"original":{"origin":["REVIEW246",491,628,"665effcbd27a"],"key":"/R245_02_decision","type":"dict","value_short12":"4a3807479ea6"},"original_selected_fields":{"signer":"MYOS2-LEAD-002-CODEX-REVIEW-246","task_id":"01a2b782-6621-7d71-a196-566d105685f5","turn_id":"01a2b782-7516-7d72-9a5f-68df69063bcb","verdict":"CLOSED","qualified_id":"CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-02","signed_at":"2026-12-27T20:47:50.715194+08:00"},"published_window":["I246",175,175,"dd5177e01647"]},"246::R245_03_decision":{"original":{"origin":["REVIEW246",2601,2630,"e7d4c97dd4d2"],"key":"/R245_03_decision","type":"dict","value_short12":"d74547d8890c"},"original_selected_fields":{"signer":"MYOS2-LEAD-002-CODEX-REVIEW-246","task_id":"01a2b782-6621-7d71-a196-566d105685f5","turn_id":"01a2b782-7516-7d72-9a5f-68df69063bcb","verdict":"OPEN","qualified_id":"CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245::R245-03","signed_at":"2026-12-27T20:48:41.131577+08:00"},"published_window":["I246",189,189,"01ba4719c80b"]},"246::D00_245_decision":{"original":{"origin":["REVIEW246",2631,2662,"2e523ac10342"],"key":"/D00_245_decision","type":"dict","value_short12":"c99105373544"},"original_selected_fields":{"signer":"MYOS2-LEAD-002-CODEX-REVIEW-246","task_id":"01a2b782-6621-7d71-a196-566d105685f5","turn_id":"01a2b782-7516-7d72-9a5f-68df69063bcb","verdict":"OPEN","members":["R245-01","R245-02","R245-03"],"all_closed":false,"signed_at":"2026-12-27T20:48:50.865447+08:00"},"published_window":["I246",191,191,"01ba4719c80b"]},"246::R246-01_first_review":{"original":{"origin":["REVIEW246",8500,8547,"e0ecd0a5d6c4"],"key":"/R246-01_first_review","type":"dict","value_short12":"b62368f8dbac"},"original_selected_fields":{"signer":"MYOS2-LEAD-002-CODEX-REVIEW-246","task_id":"01a2b782-6621-7d71-a196-566d105685f5","turn_id":"01a2b782-7516-7d72-9a5f-68df69063bcb","verdict":"OPEN","qualified_id":"CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246::R246-01","first_evidence_sha256_short12":"e6a0bfb3ba8c","signed_at":"2026-12-27T20:52:44.829711+08:00"},"published_window":["I246",194,194,"bc610a471189"]},"246::D00_246_decision":{"original":{"origin":["REVIEW246",8808,8831,"45f7623f23c8"],"key":"/D00_246_decision","type":"dict","value_short12":"81e69b10c879"},"original_selected_fields":{"signer":"MYOS2-LEAD-002-CODEX-REVIEW-246","task_id":"01a2b782-6621-7d71-a196-566d105685f5","turn_id":"01a2b782-7516-7d72-9a5f-68df69063bcb","verdict":"OPEN","members":["R246-01"],"all_closed":false,"signed_at":"2026-12-27T20:54:30.559017+08:00"},"published_window":["I246",198,198,"4102f21551a1"]}},"already_closed_R245_02":[{"source":[["P",1913,1922,"1834dff26a8e"],[494,10,0,34,"1834dff26a8e"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",58,58,"a54f6e1c7f75"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["P",1924,1942,"395ab7e8f54c"],[825,19,0,18,"395ab7e8f54c"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",59,59,"e3e10577698f"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",339,351,"06d6ed4278e3"],[397,13,0,14,"06d6ed4278e3"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",60,60,"26d2f387903d"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",372,387,"9fc7ea5a68e5"],[396,16,0,17,"9fc7ea5a68e5"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",61,61,"4b4476e4c61e"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",413,422,"4550d6fe7570"],[286,10,0,8,"4550d6fe7570"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",62,62,"7b2b4d9df3bc"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",448,457,"3a132c344e11"],[288,10,0,8,"3a132c344e11"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",63,63,"404a985f137b"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["P",1913,1922,"1834dff26a8e"],[494,10,0,34,"1834dff26a8e"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",64,64,"0ef178f871ac"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["P",1924,1942,"395ab7e8f54c"],[825,19,0,18,"395ab7e8f54c"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",65,65,"ddc569af6c3c"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",339,351,"06d6ed4278e3"],[397,13,0,14,"06d6ed4278e3"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",66,66,"afe3b5c94bc1"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",372,387,"9fc7ea5a68e5"],[396,16,0,17,"9fc7ea5a68e5"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",67,67,"b72396a81a3a"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",413,422,"4550d6fe7570"],[286,10,0,8,"4550d6fe7570"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",68,68,"7c57aca7f22c"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",448,457,"3a132c344e11"],[288,10,0,8,"3a132c344e11"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",69,69,"42387091c90c"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]}],"old_D00":{"D00-245":{"author_frozen":[],"members":{"R245-01":false,"R245-02":true,"R245-03":false},"previous_set":"OPEN","new_reporting":"PENDING_INDEPENDENT_SET_SIGNATURE"},"D00-246":{"author_frozen":[],"members":{"R246-01":false},"previous_set":"OPEN","new_reporting":"PENDING_INDEPENDENT_SET_SIGNATURE"},"D00-247":{"author_frozen":[],"expected_reviewer_only":true}},"D247_source":{"path":"deferred-findings.yaml","five":[6832823,7277,0,0,"f82a173b4383"],"blob":"d075ff8e0d87","tail":[7277,7277,"6976e51813a8"]},"previous_stage_timing_246":{"A":{"signed":{"origin":["A246",137,137,"7caf3f1f6732"],"key":"/signed_at","type":"str","value_short12":"cb3d11b50f95","value":"2026-12-27T20:12:39.563089+08:00"},"native_p13":{"ordinal":343,"physical":344,"utc":"2026-12-27T12:12:35.233Z","sha256_short12":"758e9e74eb64"},"last":[292107,287540,0,7757,18,299864],"total":[12040580,11747237,0,15021,1029,12055601],"sample":null,"sample_native":null},"B":{"signed":{"origin":["B246",139,139,"7d06ca11ac57"],"key":"/signed_at","type":"str","value_short12":"0226bf4299f8","value":"2026-12-27T20:12:39.650157+08:00"},"native_p13":{"ordinal":343,"physical":344,"utc":"2026-12-27T12:12:35.233Z","sha256_short12":"758e9e74eb64"},"last":[292107,287540,0,7757,18,299864],"total":[12040580,11747237,0,15021,1029,12055601],"sample":null,"sample_native":null},"COMPARE":{"signed":{"origin":["COMPARE246",1,1,"2909c065b66d"],"key":"/signature/signed_at","type":"str","value_short12":"3bc6be8fa2fb","value":"2026-12-27T20:15:53.769169+08:00"},"native_p13":{"ordinal":370,"physical":371,"utc":"2026-12-27T12:14:17.834Z","sha256_short12":"fd60724b5877"},"last":[313977,302022,0,3846,510,317823],"total":[13256992,12941767,0,21131,1613,13278123],"sample":null,"sample_native":null},"FIRST":{"signed":{"origin":["FIRST246",9461,9461,"4832aecdd759"],"key":"/first_signature/signed_at","type":"str","value_short12":"6fcf4cf58075","value":"2026-12-27T20:16:04.779651+08:00"},"native_p13":{"ordinal":384,"physical":385,"utc":"2026-12-27T12:16:01.177Z","sha256_short12":"a88c3cccd253"},"last":[331034,324444,0,409,129,331443],"total":[13912473,13580185,0,28042,2143,13940515],"sample":["FIRSTS246",1,1,"c7241085e799"],"sample_native":{"ordinal":383,"physical":384,"utc":"2026-12-27T12:16:01.176Z","sha256_short12":"ba7ffb131500"}},"D":{"signed":{"origin":["D246",25,25,"8c17d2399222"],"key":"/signed_at","type":"str","value_short12":"9a689fffea9b","value":"2026-12-27T20:29:15.695743+08:00"},"native_p13":{"ordinal":798,"physical":799,"utc":"2026-12-27T12:29:09.852Z","sha256_short12":"7ad3ef4b3d91"},"last":[420452,419377,0,879,351,421331],"total":[34855454,34432852,0,73034,9854,34928488],"sample":["DS246",1,1,"665671f28d61"],"sample_native":{"ordinal":797,"physical":798,"utc":"2026-12-27T12:29:09.852Z","sha256_short12":"49e6319ae7f8"}},"T":{"signed":{"origin":["T246",26,26,"fdbdc8916804"],"key":"/signed_at","type":"str","value_short12":"fa74635cb691","value":"2026-12-27T20:29:20.334523+08:00"},"native_p13":{"ordinal":805,"physical":806,"utc":"2026-12-27T12:29:16.279Z","sha256_short12":"f5c872b318bd"},"last":[423494,420428,0,202,102,423696],"total":[35278948,34853280,0,73236,9956,35352184],"sample":["TS246",1,1,"e57f07f23112"],"sample_native":{"ordinal":804,"physical":805,"utc":"2026-12-27T12:29:16.278Z","sha256_short12":"9352593176f9"}},"E":{"signed":{"origin":["E246",26,26,"e978e0207462"],"key":"/signed_at","type":"str","value_short12":"1708c98f6b8d","value":"2026-12-27T20:29:25.460501+08:00"},"native_p13":{"ordinal":810,"physical":811,"utc":"2026-12-27T12:29:20.515Z","sha256_short12":"39a58d4681bd"},"last":[425847,423491,0,98,0,425945],"total":[35704795,35276771,0,73334,9956,35778129],"sample":["ES246",1,1,"63a3a5f24402"],"sample_native":{"ordinal":809,"physical":810,"utc":"2026-12-27T12:29:20.514Z","sha256_short12":"6a6db47188a3"}},"M":{"signed":{"origin":["M246",26,26,"1e33cc836827"],"key":"/signed_at","type":"str","value_short12":"0329de4137f5","value":"2026-12-27T20:29:31.533273+08:00"},"native_p13":{"ordinal":819,"physical":820,"utc":"2026-12-27T12:29:29.774Z","sha256_short12":"a855c2da63b7"},"last":[430348,428095,0,103,0,430451],"total":[36563241,36130710,0,73535,9956,36636776],"sample":["MS246",1,1,"c7f328a5a2fb"],"sample_native":{"ordinal":814,"physical":815,"utc":"2026-12-27T12:29:25.640Z","sha256_short12":"cdf672772a0e"}}}}
```

## 本件两图独立取数

各自从两图实读 C03、C06、C09、C10。每格保留消费键、实值、停点、事件及含尾原窗。

```json
{"native_full_return":{"ordinal":652,"physical":653,"utc":"2026-12-27T13:56:37.583Z","sha256_short12":"f3d2bebba240"},"own_sample_short12":"27f9d09fd948","started":"2026-12-27T21:56:29.671091+08:00","completed":"2026-12-27T21:56:29.711837+08:00","selected_cases":["C03","C06","C09","C10"],"count":112,"graph_files":{"A":{"name":"facts-and-boundaries.yaml","five":[213990,700,0,0,"9386eff90ef4"],"blob":"72e26f6e2368","last_line":[700,700,"515369635065"],"signed_at":"2026-12-27T21:36:08.193421+08:00","definitions":{"E01":[444,444,"b67f5183dcd9"],"E02":[445,445,"f60a644ba902"],"E03":[446,446,"8c56e43a56df"],"E04":[447,447,"d5fbead196d3"],"E05":[448,448,"c8893328c448"],"E06":[449,449,"7c1966f1bdcb"],"E07":[450,450,"c8592b9051a8"],"E08":[451,451,"46d5f847ccb5"],"E09":[452,452,"70857abe2bd9"],"E10":[453,453,"0bb73a82ccc1"],"E11":[454,454,"2e702a68f9f4"],"E12":[455,455,"100a5a237e0d"],"E13":[456,456,"e47357058e37"],"E14":[457,457,"b62c8da001a7"]},"totals":{"all":[224,130,94,130],"by_case":{"C01":[14,14,0,14],"C02":[14,7,7,7],"C03":[14,14,0,14],"C04":[14,11,3,11],"C05":[14,7,7,7],"C06":[14,1,13,1],"C07":[14,0,14,0],"C08":[14,0,14,0],"C09":[14,12,2,12],"C10":[14,8,6,8],"C11":[14,14,0,14],"C12":[14,14,0,14],"C13":[14,1,13,1],"C14":[14,7,7,7],"C15":[14,12,2,12],"C16":[14,8,6,8]},"by_edge":{"E01":[16,11,5,11],"E02":[16,10,6,10],"E03":[16,11,5,11],"E04":[16,10,6,10],"E05":[16,11,5,11],"E06":[16,10,6,10],"E07":[16,11,5,11],"E08":[16,12,4,12],"E09":[16,6,10,6],"E10":[16,8,8,8],"E11":[16,8,8,8],"E12":[16,8,8,8],"E13":[16,8,8,8],"E14":[16,6,10,6]},"sample":[56,35,21,35]}},"B":{"name":"kernel-fat-directory-time-fields-paths.dot","five":[247767,686,0,0,"2631bc06eb6c"],"blob":"4dedc68a6a44","last_line":[686,686,"87c7791f1a4f"],"signed_at":"2026-12-27T21:36:08.207209+08:00","definitions":{"E01":[446,446,"62a07e6345f7"],"E02":[463,463,"e41831e720d4"],"E03":[480,480,"b806670b1a5e"],"E04":[497,497,"935db1c01bab"],"E05":[514,514,"7b5ef163627f"],"E06":[531,531,"8fc7b21cbe8e"],"E07":[548,548,"39f1321f096f"],"E08":[565,565,"b51dda08bcf3"],"E09":[582,582,"9d2565f66d44"],"E10":[599,599,"394b956cf022"],"E11":[616,616,"9f58b7783b70"],"E12":[633,633,"2520cd73c136"],"E13":[650,650,"88d7d813c948"],"E14":[667,667,"3717d9030a7c"]},"totals":{"all":[224,130,94,130],"by_case":{"C01":[14,14,0,14],"C02":[14,7,7,7],"C03":[14,14,0,14],"C04":[14,11,3,11],"C05":[14,7,7,7],"C06":[14,1,13,1],"C07":[14,0,14,0],"C08":[14,0,14,0],"C09":[14,12,2,12],"C10":[14,8,6,8],"C11":[14,14,0,14],"C12":[14,14,0,14],"C13":[14,1,13,1],"C14":[14,7,7,7],"C15":[14,12,2,12],"C16":[14,8,6,8]},"by_edge":{"E01":[16,11,5,11],"E02":[16,10,6,10],"E03":[16,11,5,11],"E04":[16,10,6,10],"E05":[16,11,5,11],"E06":[16,10,6,10],"E07":[16,11,5,11],"E08":[16,12,4,12],"E09":[16,6,10,6],"E10":[16,8,8,8],"E11":[16,8,8,8],"E12":[16,8,8,8],"E13":[16,8,8,8],"E14":[16,6,10,6]},"sample":[56,35,21,35]}}},"drawn":[{"side":"A","key":"/cells/C03/E01","source_cell":[490,490,"81b2edb88924"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C03","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C03/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C03/E02","C03/E03","C03/E04","C03/E05","C03/E06","C03/E07"]},"payload_sha256_short12":"7273e3834704","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E02","source_cell":[491,491,"e4ee88aa7b9f"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C03","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C03/E09"]},"payload_sha256_short12":"30a6e6eb2416","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E03","source_cell":[492,492,"7d336c1e3c88"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C03","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C03/E13"]},"payload_sha256_short12":"41e8436c96e8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E04","source_cell":[493,493,"0911d9da031a"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C03","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C03/E12"]},"payload_sha256_short12":"f720fb02b101","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E05","source_cell":[494,494,"8c4f21f90f38"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C03","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C03/E11"]},"payload_sha256_short12":"f99a117140ee","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E06","source_cell":[495,495,"f375b19c8205"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C03","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C03/E10"]},"payload_sha256_short12":"069ca0e3aac0","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E07","source_cell":[496,496,"51992a1bb9ad"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C03","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C03/E14"]},"payload_sha256_short12":"291321bd0d6c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E08","source_cell":[497,497,"d6d7ee612beb"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C03","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C03/E09","C03/E10","C03/E11","C03/E12","C03/E13","C03/E14"]},"payload_sha256_short12":"71331f6ff6f7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E09","source_cell":[498,498,"274543734a78"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C03","edge":"E09","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"unvisited":[],"selected_rhs_origin":"G::create_time_cs","first_stop":null,"byte_position":45,"little_endian_bytes":[88],"output":88,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E09/new_short_ctime_cs","value":88,"type":"u8"}],"type":"u8","downstream":[]},"payload_sha256_short12":"f9c6efe7e4bb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E10","source_cell":[499,499,"a6b51374b770"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C03","edge":"E10","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"unvisited":[],"selected_rhs_origin":"G::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[68,64],"output":16452,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E10/new_short_time","value":16452,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"df3e97745fda","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E11","source_cell":[500,500,"cf1dd689d61f"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C03","edge":"E11","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"unvisited":[],"selected_rhs_origin":"G::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[51,48],"output":12339,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E11/new_short_date","value":12339,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"21bc83ea34c6","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E12","source_cell":[501,501,"90ea927c6696"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C03","edge":"E12","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"unvisited":[],"selected_rhs_origin":"G::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[34,32],"output":8226,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E12/new_short_ctime","value":8226,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"18af9b90965c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E13","source_cell":[502,502,"e805ea462ff9"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C03","edge":"E13","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"unvisited":[],"selected_rhs_origin":"G::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[17,16],"output":4113,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E13/new_short_cdate","value":4113,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"e4cce187d1ab","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C03/E14","source_cell":[503,503,"faca68f94d7b"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C03","edge":"E14","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"unvisited":[],"selected_rhs_origin":"G::access_date","first_stop":null,"byte_position":50,"little_endian_bytes":[85,80],"output":20565,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E14/new_short_adate","value":20565,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"88fe6aa2d8a9","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E01","source_cell":[535,535,"55e54f0eccb6"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C06","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":{"at":"inode","cause":"BUILD_INODE_ERROR"},"byte_position":null,"little_endian_bytes":null,"output":null,"events":[],"type":"identity","downstream":["C06/E02","C06/E03","C06/E04","C06/E05","C06/E06","C06/E07"]},"payload_sha256_short12":"64c6837d25aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E02","source_cell":[536,536,"758fd9de1244"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C06","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime_cs"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C06/E09"]},"payload_sha256_short12":"f16e473bce43","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E03","source_cell":[537,537,"6ceecdbe1b19"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C06","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":14,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E13"]},"payload_sha256_short12":"af9dc41225cf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E04","source_cell":[538,538,"9079e9b3a4ac"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C06","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["cdate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E12"]},"payload_sha256_short12":"afcf64cfbb11","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E05","source_cell":[539,539,"837ee935f646"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C06","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["time"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":22,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E11"]},"payload_sha256_short12":"abd364e365fd","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E06","source_cell":[540,540,"1a77ad985814"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C06","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["date"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E10"]},"payload_sha256_short12":"32eb6cb2f4bf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E07","source_cell":[541,541,"4a1a0f3ac3f8"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C06","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["adate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":18,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E14"]},"payload_sha256_short12":"8ea60086fbd8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E08","source_cell":[542,542,"c61de5edda7c"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C06","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C06/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C06/E09","C06/E10","C06/E11","C06/E12","C06/E13","C06/E14"]},"payload_sha256_short12":"16cfe8c66493","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E09","source_cell":[543,543,"3ac70d5eb5e8"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C06","edge":"E09","typed_payload":{"source":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"BUILD_INODE_ERROR"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"1e6029070abc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E10","source_cell":[544,544,"df85a243f644"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C06","edge":"E10","typed_payload":{"source":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"BUILD_INODE_ERROR"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"818e20465981","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E11","source_cell":[545,545,"486c65f14dfa"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C06","edge":"E11","typed_payload":{"source":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":{"at":"write_date","cause":"BUILD_INODE_ERROR"},"byte_position":56,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"a52d8a109326","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E12","source_cell":[546,546,"68c19090de56"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C06","edge":"E12","typed_payload":{"source":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"BUILD_INODE_ERROR"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"1db7c65923aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E13","source_cell":[547,547,"ae034e7ae800"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C06","edge":"E13","typed_payload":{"source":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":{"at":"create_date","cause":"BUILD_INODE_ERROR"},"byte_position":48,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"dad73554d6c7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C06/E14","source_cell":[548,548,"808f967e1673"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C06","edge":"E14","typed_payload":{"source":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":{"at":"access_date","cause":"BUILD_INODE_ERROR"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"d264a37e0c65","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E01","source_cell":[580,580,"58e3a464c5ec"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C09","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C09/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C09/E02","C09/E03","C09/E04","C09/E05","C09/E06","C09/E07"]},"payload_sha256_short12":"55e3820ed7a4","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E02","source_cell":[581,581,"18e7566a5283"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C09","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C09/E09"]},"payload_sha256_short12":"685e4c612e2f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E03","source_cell":[582,582,"ce4159af311e"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C09","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C09/E13"]},"payload_sha256_short12":"2f8382caac53","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E04","source_cell":[583,583,"385b4f51e797"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C09","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C09/E12"]},"payload_sha256_short12":"d29dcde36413","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E05","source_cell":[584,584,"130c6e9e4be3"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C09","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C09/E11"]},"payload_sha256_short12":"188946a2d0c1","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E06","source_cell":[585,585,"aea4d242786b"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C09","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C09/E10"]},"payload_sha256_short12":"8773661bef86","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E07","source_cell":[586,586,"94114327a078"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C09","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C09/E14"]},"payload_sha256_short12":"ec26e2fa3618","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E08","source_cell":[587,587,"b10e6d5b7cc4"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C09","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C09/E09","C09/E10","C09/E11","C09/E12","C09/E13","C09/E14"]},"payload_sha256_short12":"850aae2a7464","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E09","source_cell":[588,588,"34db6d3a91c5"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C09","edge":"E09","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::create_time_cs","first_stop":{"at":"create_time_cs","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"33acbd92ca56","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E10","source_cell":[589,589,"637296604821"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C09","edge":"E10","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E10/new_short_time","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"7df3964b0eed","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E11","source_cell":[590,590,"8155304bbe22"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C09","edge":"E11","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E11/new_short_date","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"2bb0d9f7caeb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E12","source_cell":[591,591,"9d8f29fe423e"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C09","edge":"E12","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E12/new_short_ctime","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"351d04b6ac5f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E13","source_cell":[592,592,"bbd4cd61c2c2"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C09","edge":"E13","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"c0d591e45ebc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C09/E14","source_cell":[593,593,"7d75624aaa33"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C09","edge":"E14","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::access_date","first_stop":{"at":"access_date","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"e58918f31bbc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E01","source_cell":[595,595,"b4de1d23050f"],"edge_definition":[444,444,"b67f5183dcd9"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C10","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C10/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C10/E02","C10/E03","C10/E04","C10/E05","C10/E06","C10/E07"]},"payload_sha256_short12":"9d297308f721","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E02","source_cell":[596,596,"73e639e15207"],"edge_definition":[445,445,"f60a644ba902"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C10","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"ctime_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C10/E09"]},"payload_sha256_short12":"56f111065581","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E03","source_cell":[597,597,"0da71babfa78"],"edge_definition":[446,446,"8c56e43a56df"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C10","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E03/looked_private_create_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E13"]},"payload_sha256_short12":"e86dd6975c32","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E04","source_cell":[598,598,"790b2bb14500"],"edge_definition":[447,447,"d5fbead196d3"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C10","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"cdate","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E12"]},"payload_sha256_short12":"168eac2cd573","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E05","source_cell":[599,599,"dc379c216d18"],"edge_definition":[448,448,"c8893328c448"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C10","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E05/looked_private_write_date","value":256,"type":"u16"}],"type":"u16","downstream":["C10/E11"]},"payload_sha256_short12":"733bc3c5aefb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E06","source_cell":[600,600,"3c634981dc42"],"edge_definition":[449,449,"7c1966f1bdcb"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C10","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"date","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E10"]},"payload_sha256_short12":"6a13552e2291","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E07","source_cell":[601,601,"ef4634b67955"],"edge_definition":[450,450,"c8592b9051a8"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C10","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E07/looked_private_access_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E14"]},"payload_sha256_short12":"756b9b2c17c5","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E08","source_cell":[602,602,"b0d416a680cd"],"edge_definition":[451,451,"46d5f847ccb5"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C10","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C10/E09","C10/E10","C10/E11","C10/E12","C10/E13","C10/E14"]},"payload_sha256_short12":"aa510196649f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E09","source_cell":[603,603,"7efc7cf147f1"],"edge_definition":[452,452,"70857abe2bd9"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C10","edge":"E09","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"36107f9029fa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E10","source_cell":[604,604,"ce8c614b5dee"],"edge_definition":[453,453,"0bb73a82ccc1"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C10","edge":"E10","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"b8a857116b9c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E11","source_cell":[605,605,"959531911798"],"edge_definition":[454,454,"2e702a68f9f4"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C10","edge":"E11","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":null,"byte_position":56,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E11/new_short_date","value":256,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"32d7483e0332","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E12","source_cell":[606,606,"9b50ed1e2bdf"],"edge_definition":[455,455,"100a5a237e0d"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C10","edge":"E12","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"fc944c156f8e","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E13","source_cell":[607,607,"7ded99a86dd8"],"edge_definition":[456,456,"e47357058e37"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C10","edge":"E13","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"67d36fc9cb07","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"A","key":"/cells/C10/E14","source_cell":[608,608,"571e3e0b3cce"],"edge_definition":[457,457,"b62c8da001a7"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C10","edge":"E14","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":null,"byte_position":50,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E14/new_short_adate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"5b95fe445f51","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C03","source_cell":[449,449,"2881a3b3bfe6"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C03","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C03/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C03/E02","C03/E03","C03/E04","C03/E05","C03/E06","C03/E07"]},"payload_sha256_short12":"7273e3834704","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C03","source_cell":[466,466,"b4dfeab2c8c3"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C03","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C03/E09"]},"payload_sha256_short12":"30a6e6eb2416","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C03","source_cell":[483,483,"aa458ad9f849"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C03","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C03/E13"]},"payload_sha256_short12":"41e8436c96e8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C03","source_cell":[500,500,"d803fc84ced5"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C03","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C03/E12"]},"payload_sha256_short12":"f720fb02b101","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C03","source_cell":[517,517,"49a366f92e51"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C03","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C03/E11"]},"payload_sha256_short12":"f99a117140ee","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C03","source_cell":[534,534,"33302e8796eb"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C03","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C03/E10"]},"payload_sha256_short12":"069ca0e3aac0","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C03","source_cell":[551,551,"8b0f98bf2209"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C03","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C03/E14"]},"payload_sha256_short12":"291321bd0d6c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C03","source_cell":[568,568,"ec774e67c128"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C03","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ABCDEFGHIJKLM.","trimmed_length":13}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C03/E09","C03/E10","C03/E11","C03/E12","C03/E13","C03/E14"]},"payload_sha256_short12":"71331f6ff6f7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C03","source_cell":[585,585,"4ebd035c13fe"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C03","edge":"E09","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time_cs","value":88}],"unvisited":[],"selected_rhs_origin":"G::create_time_cs","first_stop":null,"byte_position":45,"little_endian_bytes":[88],"output":88,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E09/new_short_ctime_cs","value":88,"type":"u8"}],"type":"u8","downstream":[]},"payload_sha256_short12":"f9c6efe7e4bb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C03","source_cell":[602,602,"64603805ca4c"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C03","edge":"E10","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_time","value":16452}],"unvisited":[],"selected_rhs_origin":"G::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[68,64],"output":16452,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E10/new_short_time","value":16452,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"df3e97745fda","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C03","source_cell":[619,619,"448b57d07f5e"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C03","edge":"E11","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"write_date","value":12339}],"unvisited":[],"selected_rhs_origin":"G::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[51,48],"output":12339,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E11/new_short_date","value":12339,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"21bc83ea34c6","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C03","source_cell":[636,636,"889ed3520b9a"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C03","edge":"E12","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_time","value":8226}],"unvisited":[],"selected_rhs_origin":"G::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[34,32],"output":8226,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E12/new_short_ctime","value":8226,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"18af9b90965c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C03","source_cell":[653,653,"158b1e1a29da"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C03","edge":"E13","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"create_date","value":4113}],"unvisited":[],"selected_rhs_origin":"G::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[17,16],"output":4113,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E13/new_short_cdate","value":4113,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"e4cce187d1ab","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C03","source_cell":[670,670,"8b0414408c26"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C03","edge":"E14","typed_payload":{"source":{"object":"OTHER_G.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"G"},{"key":"access_date","value":20565}],"unvisited":[],"selected_rhs_origin":"G::access_date","first_stop":null,"byte_position":50,"little_endian_bytes":[85,80],"output":20565,"events":[{"kind":"MODEL_RESULT","coordinate":"C03/E14/new_short_adate","value":20565,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"88fe6aa2d8a9","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C06","source_cell":[452,452,"580f035cf5ba"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C06","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"E"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":{"at":"inode","cause":"BUILD_INODE_ERROR"},"byte_position":null,"little_endian_bytes":null,"output":null,"events":[],"type":"identity","downstream":["C06/E02","C06/E03","C06/E04","C06/E05","C06/E06","C06/E07"]},"payload_sha256_short12":"64c6837d25aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C06","source_cell":[469,469,"05851e6df137"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C06","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime_cs"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C06/E09"]},"payload_sha256_short12":"f16e473bce43","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C06","source_cell":[486,486,"886014cbf1a3"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C06","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["ctime"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":14,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E13"]},"payload_sha256_short12":"af9dc41225cf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C06","source_cell":[503,503,"92c99b5175c1"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C06","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["cdate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E12"]},"payload_sha256_short12":"afcf64cfbb11","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C06","source_cell":[520,520,"245307c9d6d1"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C06","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["time"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":22,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E11"]},"payload_sha256_short12":"abd364e365fd","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C06","source_cell":[537,537,"727a5113aa0e"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C06","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["date"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E10"]},"payload_sha256_short12":"32eb6cb2f4bf","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C06","source_cell":[554,554,"9c64bb23f2a5"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C06","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":null}],"consumed_actual":[],"unvisited":["adate"],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":{"at":"E01","cause":"BUILD_INODE_ERROR"},"byte_position":18,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C06/E14"]},"payload_sha256_short12":"8ea60086fbd8","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C06","source_cell":[571,571,"5644e8147037"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C06","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"file","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C06/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C06/E09","C06/E10","C06/E11","C06/E12","C06/E13","C06/E14"]},"payload_sha256_short12":"16cfe8c66493","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C06","source_cell":[588,588,"1b4a07e88fb4"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C06","edge":"E09","typed_payload":{"source":{"object":null,"field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"BUILD_INODE_ERROR"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"1e6029070abc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C06","source_cell":[605,605,"2098a85966fd"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C06","edge":"E10","typed_payload":{"source":{"object":null,"field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"BUILD_INODE_ERROR"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"818e20465981","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C06","source_cell":[622,622,"bcf1193a3c0a"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C06","edge":"E11","typed_payload":{"source":{"object":null,"field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":{"at":"write_date","cause":"BUILD_INODE_ERROR"},"byte_position":56,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"a52d8a109326","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C06","source_cell":[639,639,"30bd0fdc5ba2"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C06","edge":"E12","typed_payload":{"source":{"object":null,"field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"BUILD_INODE_ERROR"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"1db7c65923aa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C06","source_cell":[656,656,"40c073d0c628"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C06","edge":"E13","typed_payload":{"source":{"object":null,"field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":{"at":"create_date","cause":"BUILD_INODE_ERROR"},"byte_position":48,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"dad73554d6c7","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C06","source_cell":[673,673,"4b2d972e7923"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C06","edge":"E14","typed_payload":{"source":{"object":null,"field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":{"at":"access_date","cause":"BUILD_INODE_ERROR"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"d264a37e0c65","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C09","source_cell":[455,455,"5aec9d155ef2"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C09","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C09/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C09/E02","C09/E03","C09/E04","C09/E05","C09/E06","C09/E07"]},"payload_sha256_short12":"55e3820ed7a4","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C09","source_cell":[472,472,"1a6b14cc8bf8"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C09","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":7}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":null,"byte_position":13,"little_endian_bytes":[7],"output":7,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E02/looked_private_create_time_cs","value":7,"type":"u8"}],"type":"u8","downstream":["C09/E09"]},"payload_sha256_short12":"685e4c612e2f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C09","source_cell":[489,489,"46f072dea4f5"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C09","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":4386}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[34,17],"output":4386,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E03/looked_private_create_date","value":4386,"type":"u16"}],"type":"u16","downstream":["C09/E13"]},"payload_sha256_short12":"2f8382caac53","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C09","source_cell":[506,506,"8807132f2cd9"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C09","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":13124}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":null,"byte_position":16,"little_endian_bytes":[68,51],"output":13124,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E04/looked_private_create_time","value":13124,"type":"u16"}],"type":"u16","downstream":["C09/E12"]},"payload_sha256_short12":"d29dcde36413","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C09","source_cell":[523,523,"6f1fdf03cf0b"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C09","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":21862}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[102,85],"output":21862,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E05/looked_private_write_date","value":21862,"type":"u16"}],"type":"u16","downstream":["C09/E11"]},"payload_sha256_short12":"188946a2d0c1","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C09","source_cell":[540,540,"06b6ebff8cef"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C09","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":30600}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":null,"byte_position":24,"little_endian_bytes":[136,119],"output":30600,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E06/looked_private_write_time","value":30600,"type":"u16"}],"type":"u16","downstream":["C09/E10"]},"payload_sha256_short12":"8773661bef86","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C09","source_cell":[557,557,"616702675c29"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C09","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":39338}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[170,153],"output":39338,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E07/looked_private_access_date","value":39338,"type":"u16"}],"type":"u16","downstream":["C09/E14"]},"payload_sha256_short12":"ec26e2fa3618","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C09","source_cell":[574,574,"7e49a70f6f25"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C09","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"ROOT.","trimmed_length":4}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C09/E09","C09/E10","C09/E11","C09/E12","C09/E13","C09/E14"]},"payload_sha256_short12":"850aae2a7464","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C09","source_cell":[591,591,"e6f9de262208"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C09","edge":"E09","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::create_time_cs","first_stop":{"at":"create_time_cs","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"33acbd92ca56","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C09","source_cell":[608,608,"8b4abdc10082"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C09","edge":"E10","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_time","first_stop":null,"byte_position":54,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E10/new_short_time","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"7df3964b0eed","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C09","source_cell":[625,625,"999853bb1d79"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C09","edge":"E11","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"write_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::write_date","first_stop":null,"byte_position":56,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E11/new_short_date","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"2bb0d9f7caeb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C09","source_cell":[642,642,"a806866535f7"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C09","edge":"E12","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_time","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_time","first_stop":null,"byte_position":46,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E12/new_short_ctime","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"351d04b6ac5f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C09","source_cell":[659,659,"ddfc20f262a1"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C09","edge":"E13","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"R::create_date","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C09/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"c0d591e45ebc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C09","source_cell":[676,676,"69b1337317d7"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C09","edge":"E14","typed_payload":{"source":{"object":"ROOT_D_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"},{"key":"access_date","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"R"}],"unvisited":[],"selected_rhs_origin":"R::access_date","first_stop":{"at":"access_date","cause":"ROOT_LOCAL_ASSIGNMENT_NOT_IN_VIEW"},"byte_position":50,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"e58918f31bbc","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E01 case_C10","source_cell":[456,456,"6c81e337adb2"],"edge_definition":[446,446,"62a07e6345f7"],"direction":["lookup_attempt","looked_inode"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[58,72,"66c5ab93a813"],"window_five":[394,15,0,19,"66c5ab93a813"]}],"case":"C10","edge":"E01","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"entry guard","slot_relative":null,"byte_width":null},"destination":{"object":"FAT32_lookup","field":"p and p->private_idx_info","slot_relative":null,"byte_width":null},"ordered":["entry","inode"],"visited":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"consumed_actual":[{"key":"entry","value":"Y"},{"key":"inode","value":"Y"}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":"LOOKED_INODE","events":[{"kind":"MODEL_RESULT","coordinate":"C10/E01/looked_inode","value":"LOOKED_INODE","type":"identity"}],"type":"identity","downstream":["C10/E02","C10/E03","C10/E04","C10/E05","C10/E06","C10/E07"]},"payload_sha256_short12":"9d297308f721","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E02 case_C10","source_cell":[473,473,"6d311d36d4af"],"edge_definition":[463,463,"e41831e720d4"],"direction":["tmpde_ctime_cs","looked_private_create_time_cs"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[78,78,"86c6ce22007a"],"window_five":[43,1,0,2,"86c6ce22007a"]}],"case":"C10","edge":"E02","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime_cs","slot_relative":13,"byte_width":1},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"ordered":["E01","ctime_cs"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime_cs","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime_cs","first_stop":{"at":"ctime_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":13,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":["C10/E09"]},"payload_sha256_short12":"56f111065581","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E03 case_C10","source_cell":[490,490,"f3a10f0eff78"],"edge_definition":[480,480,"b806670b1a5e"],"direction":["tmpde_ctime","looked_private_create_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[79,79,"0762bda4209b"],"window_five":[38,1,0,3,"0762bda4209b"]}],"case":"C10","edge":"E03","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"ctime","slot_relative":14,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"ordered":["E01","ctime"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"ctime","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::ctime","first_stop":null,"byte_position":14,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E03/looked_private_create_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E13"]},"payload_sha256_short12":"e86dd6975c32","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E04 case_C10","source_cell":[507,507,"f75cdab9bf3e"],"edge_definition":[497,497,"935db1c01bab"],"direction":["tmpde_cdate","looked_private_create_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[80,80,"6846c3532f58"],"window_five":[38,1,0,3,"6846c3532f58"]}],"case":"C10","edge":"E04","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"cdate","slot_relative":16,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"ordered":["E01","cdate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"cdate","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::cdate","first_stop":{"at":"cdate","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":16,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E12"]},"payload_sha256_short12":"168eac2cd573","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E05 case_C10","source_cell":[524,524,"ca98526c65e5"],"edge_definition":[514,514,"7b5ef163627f"],"direction":["tmpde_time","looked_private_write_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[81,81,"c64ac6823af3"],"window_five":[36,1,0,3,"c64ac6823af3"]}],"case":"C10","edge":"E05","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"time","slot_relative":22,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"ordered":["E01","time"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"time","value":256}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::time","first_stop":null,"byte_position":22,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E05/looked_private_write_date","value":256,"type":"u16"}],"type":"u16","downstream":["C10/E11"]},"payload_sha256_short12":"733bc3c5aefb","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E06 case_C10","source_cell":[541,541,"8de1707802d5"],"edge_definition":[531,531,"8fc7b21cbe8e"],"direction":["tmpde_date","looked_private_write_time"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[82,82,"664c73eae8fe"],"window_five":[36,1,0,3,"664c73eae8fe"]}],"case":"C10","edge":"E06","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"date","slot_relative":24,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"ordered":["E01","date"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"date","value":null}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::date","first_stop":{"at":"date","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":24,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":["C10/E10"]},"payload_sha256_short12":"6a13552e2291","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E07 case_C10","source_cell":[558,558,"a3b5a3f089c0"],"edge_definition":[548,548,"39f1321f096f"],"direction":["tmpde_adate","looked_private_access_date"],"fixed_source":[{"source":"L","path":"mykernel/fs/fat/myos_fat32_namei.c","pin":"a039d9803ade","blob":"9b834043d7c7","file":[5258,208,0,210,"0101e46d0637"],"window":[83,83,"fa26d1eb8c4d"],"window_five":[38,1,0,3,"fa26d1eb8c4d"]}],"case":"C10","edge":"E07","typed_payload":{"source":{"object":"TMPDE_SHORT_ENTRY","field":"adate","slot_relative":18,"byte_width":2},"destination":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"ordered":["E01","adate"],"visited":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"consumed_actual":[{"key":"E01","value":"LOOKED_INODE"},{"key":"adate","value":0}],"unvisited":[],"selected_rhs_origin":"TMPDE_SHORT_ENTRY::adate","first_stop":null,"byte_position":18,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E07/looked_private_access_date","value":0,"type":"u16"}],"type":"u16","downstream":["C10/E14"]},"payload_sha256_short12":"756b9b2c17c5","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E08 case_C10","source_cell":[575,575,"3078f926e3b4"],"edge_definition":[565,565,"b51dda08bcf3"],"direction":["trimmed_name_and_allocation","short_slot"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[49,53,"f1e788f07620"],"window_five":[127,5,0,6,"f1e788f07620"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[149,180,"f68f61b44c4a"],"window_five":[826,32,0,41,"f68f61b44c4a"]},{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[206,214,"2cfc17d393a0"],"window_five":[268,9,0,9,"2cfc17d393a0"]}],"case":"C10","edge":"E08","typed_payload":{"source":{"object":"VFat input name","field":"qname and slots allocation","slot_relative":null,"byte_width":null},"destination":{"object":"SLOT_BUFFER","field":"short slot index, total slots","slot_relative":null,"byte_width":null},"ordered":["name_and_trim_length","allocation","shortname_and_walk"],"visited":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"consumed_actual":[{"key":"name_and_trim_length","value":{"ascii_name":"m.","trimmed_length":1}},{"key":"allocation","value":"Y"},{"key":"shortname_and_walk","value":{"shortname_ret":0,"long_slots":1,"advances":1}}],"unvisited":[],"selected_rhs_origin":null,"first_stop":null,"byte_position":null,"little_endian_bytes":null,"output":[1,2],"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E08/short_slot","value":[1,2],"type":"tuple<int,int>"}],"type":"tuple<int,int>","downstream":["C10/E09","C10/E10","C10/E11","C10/E12","C10/E13","C10/E14"]},"payload_sha256_short12":"aa510196649f","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E09 case_C10","source_cell":[592,592,"62e2dfd6eb30"],"edge_definition":[582,582,"9d2565f66d44"],"direction":["parent_private_create_time_cs","new_short_ctime_cs"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[184,184,"5b52cf80bddc"],"window_five":[40,1,0,2,"5b52cf80bddc"]}],"case":"C10","edge":"E09","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time_cs","slot_relative":null,"byte_width":1},"destination":{"object":"SLOT_BUFFER","field":"ctime_cs","slot_relative":13,"byte_width":1},"ordered":["E08","parent_source","create_time_cs"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time_cs","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E02","first_stop":{"at":"create_time_cs","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":45,"little_endian_bytes":null,"output":null,"events":[],"type":"u8","downstream":[]},"payload_sha256_short12":"36107f9029fa","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E10 case_C10","source_cell":[609,609,"b7bf843baa2f"],"edge_definition":[599,599,"394b956cf022"],"direction":["parent_private_write_time","new_short_time"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[185,185,"061e9498367d"],"window_five":[33,1,0,3,"061e9498367d"]}],"case":"C10","edge":"E10","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"time","slot_relative":22,"byte_width":2},"ordered":["E08","parent_source","write_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E06","first_stop":{"at":"write_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":54,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"b8a857116b9c","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E11 case_C10","source_cell":[626,626,"3b6f19aadff1"],"edge_definition":[616,616,"9f58b7783b70"],"direction":["parent_private_write_date","new_short_date"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[186,186,"e0ba1deded74"],"window_five":[33,1,0,3,"e0ba1deded74"]}],"case":"C10","edge":"E11","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"write_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"date","slot_relative":24,"byte_width":2},"ordered":["E08","parent_source","write_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"write_date","value":256}],"unvisited":[],"selected_rhs_origin":"E05","first_stop":null,"byte_position":56,"little_endian_bytes":[0,1],"output":256,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E11/new_short_date","value":256,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"32d7483e0332","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E12 case_C10","source_cell":[643,643,"9fc62d2ad0f9"],"edge_definition":[633,633,"2520cd73c136"],"direction":["parent_private_create_time","new_short_ctime"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[187,187,"8338e294aac6"],"window_five":[35,1,0,3,"8338e294aac6"]}],"case":"C10","edge":"E12","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_time","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"ctime","slot_relative":14,"byte_width":2},"ordered":["E08","parent_source","create_time"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_time","value":null}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"}],"unvisited":[],"selected_rhs_origin":"E04","first_stop":{"at":"create_time","cause":"RAW_FIELD_WITNESS_MISSING"},"byte_position":46,"little_endian_bytes":null,"output":null,"events":[],"type":"u16","downstream":[]},"payload_sha256_short12":"fc944c156f8e","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E13 case_C10","source_cell":[660,660,"0707866bcaed"],"edge_definition":[650,650,"88d7d813c948"],"direction":["parent_private_create_date","new_short_cdate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[188,188,"21d82491e8f4"],"window_five":[35,1,0,3,"21d82491e8f4"]}],"case":"C10","edge":"E13","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"create_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"cdate","slot_relative":16,"byte_width":2},"ordered":["E08","parent_source","create_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"create_date","value":0}],"unvisited":[],"selected_rhs_origin":"E03","first_stop":null,"byte_position":48,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E13/new_short_cdate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"67d36fc9cb07","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]},{"side":"B","key":"E14 case_C10","source_cell":[677,677,"1e2445e11feb"],"edge_definition":[667,667,"3717d9030a7c"],"direction":["parent_private_access_date","new_short_adate"],"fixed_source":[{"source":"V","path":"mykernel/fs/fat/namei_vfat.c","pin":"a039d9803ade","blob":"ab8f748f3b82","file":[7966,322,0,298,"6542e80090fd"],"window":[189,189,"b9e4c060a3d2"],"window_five":[35,1,0,3,"b9e4c060a3d2"]}],"case":"C10","edge":"E14","typed_payload":{"source":{"object":"LOOKED_INODE.private_idx_info","field":"access_date","slot_relative":null,"byte_width":2},"destination":{"object":"SLOT_BUFFER","field":"adate","slot_relative":18,"byte_width":2},"ordered":["E08","parent_source","access_date"],"visited":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"consumed_actual":[{"key":"E08","value":[1,2]},{"key":"parent_source","value":"S"},{"key":"access_date","value":0}],"unvisited":[],"selected_rhs_origin":"E07","first_stop":null,"byte_position":50,"little_endian_bytes":[0,0],"output":0,"events":[{"kind":"MODEL_RESULT","coordinate":"C10/E14/new_short_adate","value":0,"type":"u16"}],"type":"u16","downstream":[]},"payload_sha256_short12":"5b95fe445f51","represented_fields":["source","destination","ordered","visited","consumed_actual","unvisited","selected_rhs_origin","first_stop","byte_position","little_endian_bytes","output","events","type","downstream"],"locator_fields":["side","key","source_cell","edge_definition"],"omitted_payload_fields":["case","consumer","contract_case","direction","edge","fixed_windows"]}]}
```

具名作者 MYOS2-LEAD-002-CODEX-EXEC-107　01a2b7af-860a-73c1-9329-14e0f02293ca　01a2b7af-959c-7213-9462-6988be66937b　gpt-6.2-sol / max　UNATTESTED　2026-12-27T22:00:27.301896+08:00。
