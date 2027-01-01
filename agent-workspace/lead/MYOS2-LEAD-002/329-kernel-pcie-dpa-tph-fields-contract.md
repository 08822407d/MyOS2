---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: pcie_dpa_tph_fields_contract
evidence_class: 固定源码及普通给值、执行定稿和具名裁定、首次公开证物
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-259
designer_task_id: 01a2c128-5b3c-7651-9ea6-fcb12eeaf2e6
designer_turn_id: 01a2c128-6338-7783-abb9-f6abce5ce2e3
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 27a59c9b4da0
previous_release_short12: 9d7768a63e9a
adopted_review_sha256_short12: 590ff8b3ff9e
followup_id: CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259
phase: 2
batch: 259
contract_number: 329
owner_order_turn: 01a2bf23-8e6e-7c83-bd01-0322ee910370
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
subscription: existing_only
status: final
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X18
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/313-kernel-pci-msi-msix-layouts-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-task-rlimit-views257-reviewed-pcie-link-target-speed258.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-CACHE-SETTINGS-199-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-FLUSH-CAPABILITY-193-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SCT-CAPABILITIES-197-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-STATUS-RETURNS-198-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-COUNT-PAGE-ORDERS-201-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CACHE-GEOMETRY-203-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-CAPABILITY-WORDS-204-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CPU-IDENTITY-FIELDS-202-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DENTRY-TYPE-STATE-205-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ALIAS-CHECKSUM-187-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-BPB-GEOMETRY-252-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-GPT-ENTRY-EXTENTS-251-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-MOUNT-TREE-PATHWALK-210-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-EXTENDED-CAPABILITY-HEADERS-234-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIX-READ-SPLIT-LIMITS-254-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SUPERBLOCK-STATFS-207-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TASK-RLIMIT-VIEWS-257-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TMPFS-INODE-CREATION-208-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-gpt-entry-extents-251/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-extended-capability-headers-234/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-speed-width-235/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
open_questions:
- R254-01 的首次独审时间归属和精度。
- R255-02 的早期阶段独立签前返回。
- R258-01 的十个历史末格端点。
- R258-02 的成功格有型值及原键。
- R258-03 的集合签、签件字节、取样和计量来源。
- D00-254、D00-255、D00-258 待独立逐组复判。
- 真实 DPA 与 TPH 采用仅在另授和具证后判断。
signed_at: '2026-12-29T17:56:38.519857+08:00'
---

# 第 259 批 PCIe 动态功率分配子状态及 TPH 请求者表字段

DPA 与 TPH 扩展能力的首个能力双字都在起点加 4 字节。相同偏移、甚至同一个普通双字，在 DPA 中给出子状态数编码，在 TPH 中给出表位置与原始表字段。交付一份能从能力 ID 分流并逐字段反查的静态说明。能力头、能力双字、给定的可见长度各自取证。

## 授权、前版和原判

Owner 在 X18 原生轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 授权 251–260 共十批。255 已封账，256、257 已各自完成三件回读。258 裁定、本合同、同期检查点须同轮正式发表并通过 G04，此后本组 3/5，X18 累计 18/20。259 正常待另派。作者、独审未派，首 G00 未取，首项未始，结果目录未建，业务写者为空。X18 唯一协调与串行发表。260 裁定和 261 合同同轮发表回读后止于派 261 作者前，等 Owner 原处另令。工作尚在时于 260、280 收尾交接，至 300 或更早全完即止。X17、X16、X15、X14、C13、C12 原计 20、20、10、22、1、9。

按现行 MA 1.1-r10.359 与工作令 30、31，X18 客户端 gpt-6.3-astra / ultra，实际作者 gpt-6.2-sol / max，独审、后继设计各 gpt-6.2-astra / max。均限现有订阅，后台 UNATTESTED。各席先按实际派单亲读 16 项现行规范、MA 全文与配套、Mne 局部等共 28 项，逐段确认至末，按实际发表提交再亲读本合同、同轮采纳裁定含具名独审原文与检查点，保留完整原生返回。恢复或压缩后的首操作只读核本人进度、最后完整返回、断点和最新后决，单独返回后续办。保留 217 的 G00 旧序。自 218 起，实派作者完成上述实读后亲取首次 G00。

设计实读 28 项、13 段，末段本人返回序 110。读账短签 13a9ba2b6f78。以下按物理行和本人原生零起序定位，三件取固定 lead 9d7768a63e9a。I258 取主线所采纳的具名原件。摘要规则为字节、LF、CR、TAB、SHA-256 前 12 位。半开区间从 0 起。

| 本人实读 | Blob | 五数 | 完整原生返回 |
| --- | --- | --- | --- |
| 合同 C328 | 0736506c3bf9 | 57007/464/0/0/5b876a84c6de | L1–399@140，L400–464@140 |
| 采纳裁定 AD257 | 3188adce5dae | 199431/655/0/0/16fb516e6b78 | L1–384@158，L385–469@158，L470–541@167，L542–597@167，L598–655@167 |
| 同期检查点 K257 | 6135e8bb4d74 | 16030/227/0/0/1f7b78c9d2e7 | L1–227@158 |
| 已采纳的独审原稿 I258 | b185d8151e59 | 295183/770/0/0/590ff8b3ff9e | L1–354@176，L355–496@176，L497–562@176，L563–622@202，L623–671@202，L672–708@202，L709–770@202 |

AD257 的 L92–655 唯一嵌入 I257，原稿 194810/564/0/0/c764ecd7f875，内 Blob d4a63b706f5a，外 Blob 3188adce5dae。259 受派后在实际同轮提交为 I258 唯一匹配另算外层路径、Blob、内层字节与物理映射。

258 执行首版 27a59c9b4da0，单父 6d8e66c01b2e。本人将六件全字节与作者冻结候选、执行检出、固定和活动 Contents、API Blob 逐件比同。大件采用同版本原始 Contents。六件共 3895484 B。

| 件 | Blob | 五数 | 此合同实际消费 |
| --- | --- | --- | --- |
| M · MANIFEST.md | e5529bfb0f6c | 40193/289/0/0/debcee44c37c | 出版前后次序、三句开工原文和五阶段签前样。 |
| T · kernel-pcie-link-target-speed.md | 4d10199c1b2b | 65337/1325/0/0/c49ca43c9d17 | 20 案原值与 12 边实际出处。 |
| A · facts-and-boundaries.yaml | 9b314b0336a5 | 246170/552/0/0/6385403f237b | YAML 的 240 个原格和四案。 |
| B · kernel-pcie-link-target-speed-paths.dot | 1e4787b3770e | 303142/796/0/0/1db96f2c8901 | 240 条原箭头及 DOT 外引号内 JSON，双解后比 A。 |
| D · deferred-findings.yaml | 2d9e4ed4b6ea | 2530439/1206/0/0/b241b6342c11 | 首诊表、历史图索引、115 阶段基线的前 110 笔、本期首门原序。 |
| E · evidence.md | 104805257a43 | 710203/1413/0/186/5630ef11ae4d | 两侧逐格回开、42 个正式槽、16 个普通定位和三版检索。 |

原作者 MYOS2-LEAD-002-CODEX-EXEC-118（01a2c0f2-d523-7770-83a3-244e801fdc89）于上海 17:01:29.197391 交回，主线 17:05:24 完成执行 G04，原作者另轮 01a2c10c-2ca1-7071-8c6f-78a5b22d3100 于 17:06:55 回读，17:07:14.961378 停写。四树非树项 lead/exec/time/直接 master 为 2163/2878/1107/1256，执行父树 2872。PR16 评论/review/行评为 95/1/0，PR17 为 518/30/0，正文 UTF-16 长度 65532 和 65507。[原执行回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8180313240)

MYOS2-LEAD-002-CODEX-REVIEW-258（任务 01a2c10e-10fd-7c21-bf21-422d3351b3af，轮 01a2c10e-26aa-7491-b808-d2193936e8ff）具名交回于上海 17:35:27.753348，X18 于 17:36:06.129840 采纳。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。首版正式签 c836645e0e7e/ffe5b170f5e4，补签 FORMAL-R2 8e78948496ad/b8a79fb60f87 有效。I258 报告规范签 701f17420c20，签件字节 be5bc15057f2，整篇见上表。两图各 240/183/57/183，C05/C12/C17/C20 各侧共 48/33/15/33。本人重新解 240 对原格，检两侧值、空因存在性与事件。作者和独审 P6 均 42/42/0，各另有 16 普通窗。258 作者冻 153/5/108/266。独审签闭三员并首退三员，审后 156/5/108/269，文档共 161，技术根 108。三开放集合另计。

## 固定源、检索和证据窗

依次分列 refs/remotes/origin/time @ a039d9803ade、refs/remotes/origin/master @ 265f8a5a04cd、refs/heads/master @ e8e60cd19540。每件按实际用途留仓库相对路径、完整 ref、版本、Blob 和窗口。作者及独审按各自时刻核 ref 所指提交、整件五数和以下窗口。

| 别名 | 仓库路径 | 三版 Blob | time 五数 |
| --- | --- | --- | --- |
| P | `mykernel/include/uapi/asm-generic/pci_regs.h` | c94ea649681d／c94ea649681d／c94ea649681d | 61841/1136/0/2973/2b63a298f700 |
| H | `mykernel/drivers/pci/probe.c` | e808a2e9aa98／e808a2e9aa98／e808a2e9aa98 | 8664/301/0/389/95278ad0ab1f |
| PC | `mykernel/include/linux/device/pci.h` | ea7f708f9879／ea7f708f9879／ea7f708f9879 | 105777/2815/0/5672/775cc51862f7 |
| I | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | 101d49bbd30f／101d49bbd30f／101d49bbd30f | 906/41/0/79/e169e4f1c4f8 |
| Y | `mykernel/include/uapi/asm-generic/int-ll64.h` | 14802a5ae5f4／14802a5ae5f4／14802a5ae5f4 | 874/38/0/53/99eec9bd74a3 |
| CF | `mykernel/scripts/options_flags.cmake` | 6019436417ad／6019436417ad／69f129d529fe | 2658/84/0/87/67d64e8ae02f |
| PN | `mykernel/debug/panic.c` | 2e9d5b195559／2e9d5b195559／a66882bf491d | 6472/213/0/210/08104a5fa836 |

CF 两个新版本均 L41/cbbe2a0a6613，历史 L40/c507a180ec1d。PN 三个版本均 L79，依次 fbc05cdd7f27、fbc05cdd7f27、274d8814828a。逐版留六次比较的当时原行、含尾指纹、原生返回和上海实刻。PC 的两项声明是行注释。H.L40–51 的扩展大小辅助体以读取结果区别 256 与 4096。H.L66–70 是已注释的调用路径，L77 的该函数活动返回是 256。本合同可见长度 N 由案表直接给定。两个设备能力的活动驱动采用仍待独立原证。

设计者对固定 lead 的 264 份顶层具名合同逐份区分大小写、按完整词检索下表 Q04–Q16 的 13 个专用名，均为 0 命中。三个 mykernel 固定树中每个名均仅 1 文件/1 行，均为 P 中下表定义。259 两席各复搜、列每版实际位置和角色。Q01–03 复用 C304 的扩展头读法。C311 的功率预算数据和比例、C313 的 MSI-X 表与向量几何、C318 的 VC 表布局、C319 的可变 BAR 数量及 C328 的链路速率各有既有题目。既有合同的范围原句可在 C304.L77/75893fa57ea9、C311.L64/2f6730736b90、C313.L72/ee763af607f8、C318.L64/aa7ec1f3367d、C319.L64/535181ac6fb8、C328.L186/4edfa616fcfa 复开。本批补同一 +4 位置的专用字段、原码与位置分类、长度证据层次，包括 CAP、MSIX、NONE 与未命名位置四种给值。不得从字段名字推出当前活动功率子状态、表项宽度、真实表长、Steering Tag、表内容、选用提示或真实性能。

P2/P6 正式槽规划 16 个，均是一行有效宏定义。E 的正式标签后紧接对应原行的逐字围栏，含原 TAB、原行尾，记录五数及物理行和半开字节。符号与消费一一落实。同一个给值引用多个定义时按真实用途列。表中给出处，双方分别从固定源码重取、实测，引文数量用实际成品核出。设计 P6 为 0/0/0。

| 槽 | P 中定义 | 含尾窗口与五数 |
| --- | --- | --- |
| Q01 | PCI_EXT_CAP_ID | L704 [38674,38729) 55/1/0/3/efa5b88867b2 |
| Q02 | PCI_EXT_CAP_VER | L705 [38729,38786) 57/1/0/3/8cda69b75d62 |
| Q03 | PCI_EXT_CAP_NEXT | L706 [38786,38845) 59/1/0/2/68b5e0b14bcd |
| Q04 | PCI_EXT_CAP_ID_DPA | L729 [40164,40228) 64/1/0/3/e9fcf9cf2671 |
| Q05 | PCI_EXT_CAP_ID_TPH | L730 [40228,40281) 53/1/0/3/26c8d970bd2f |
| Q06 | PCI_DPA_CAP | L1013 [55042,55092) 50/1/0/4/e92d19e54101 |
| Q07 | PCI_DPA_CAP_SUBSTATE_MASK | L1014 [55092,55155) 63/1/0/3/733a1017ecb0 |
| Q08 | PCI_DPA_BASE_SIZEOF | L1015 [55155,55215) 60/1/0/3/9552637e289e |
| Q09 | PCI_TPH_CAP | L1018 [55237,55287) 50/1/0/4/6c85fcc9ce1b |
| Q10 | PCI_TPH_CAP_LOC_MASK | L1019 [55287,55344) 57/1/0/3/e876e9dcadf7 |
| Q11 | PCI_TPH_LOC_NONE | L1020 [55344,55396) 52/1/0/3/097c64e50916 |
| Q12 | PCI_TPH_LOC_CAP | L1021 [55396,55449) 53/1/0/3/346165862b76 |
| Q13 | PCI_TPH_LOC_MSIX | L1022 [55449,55498) 49/1/0/3/c3f6bb39d458 |
| Q14 | PCI_TPH_CAP_ST_MASK | L1023 [55498,55558) 60/1/0/3/e4dd8f01aec5 |
| Q15 | PCI_TPH_CAP_ST_SHIFT | L1024 [55558,55612) 54/1/0/3/54d507ed1b98 |
| Q16 | PCI_TPH_BASE_SIZEOF | L1025 [55612,55673) 61/1/0/3/02041ce58d0d |

以下 15 个是选型、类型、可见长度或版本的普通定位。它们各自保留用途，在 P6 单独计数以外登记。

| 槽 | 源与含尾窗口 | 用途 |
| --- | --- | --- |
| O01 | P · L29–30 [808,880) 72/2/0/7/8dd67be98239 | 普通与扩展配置容量 |
| O02 | P · L1012 [55010,55042) 32/1/0/1/71de9a9fdd01 | DPA 标题注释 |
| O03 | P · L1017 [55216,55237) 21/1/0/1/98c5cd74732f | TPH 标题注释 |
| O04 | H · L40–46 [1161,1356) 195/7/0/5/28f354375e70 | 另函数的配置读接口和退路 |
| O05 | H · L47–51 [1356,1490) 134/5/0/4/8e991a03111c | 注释检查与长容量返回 |
| O06 | H · L66–70 [1767,1902) 135/5/0/5/c7f6d1e456f1 | 被注释的探测路径 |
| O07 | H · L73–78 [1935,2130) 195/6/0/5/15997cfc3fe4 | 普通入口实际短容量返回 |
| O08 | PC · L1344–1345 [48870,49000) 130/2/0/2/ec6e64b61b19 | 行注释声明 |
| O09 | I · L11 [225,264) 39/1/0/0/2074b91d0f6e | 引入 UAPI 别名 |
| O10 | I · L13–19 [265,409) 144/7/0/19/32898b06262b | 非汇编类型别名 |
| O11 | Y · L14 [296,318) 22/1/0/1/740c8ad71275 | 非汇编条件 |
| O12 | Y · L20–27 [442,624) 182/8/0/20/54017a85a9cc | unsigned char、short、int 基础宽度 |
| O13 | CF · L16–23 [684,926) 242/8/0/5/04510170d75f | 选项文本 |
| O14 | CF · L41 [1339,1381) 42/1/0/1/cbbe2a0a6613 | 版本区别 |
| O15 | PN · L79 [2285,2317) 32/1/0/1/fbc05cdd7f27 | 版本区别 |

## 普通给值与两份图

所有输入为固定普通值。每案给一个标为同一普通 PCI 功能的视图，无外部状态操作。B 是相对配置空间的对齐能力起点（字节），N 是从 B 起的可见字节数。H 在 B+0，W 在 B+4，均为宿主序 u32。∅ 表示该输入未提供。表中给字但长度不够时先记长度首因。8 位字节、16 位 unsigned short、32 位 int 和 unsigned int 按固定模型采用。与 u32 相与或右移后的表达式给原类型，再显式转为字段展示类型。k 是从零起的非负普通候选子状态序号。地址和长度用字节，状态数用个，位置码与 ST 字段均无单位。

| 案 | B | N | H | W | k | 每图有值数 |
| --- | ---: | ---: | --- | --- | ---: | ---: |
| C01 | 0x100 | 16 | 0x00010016 | 0x00000000 | 0 | 8 |
| C02 | 0x120 | 16 | 0x22020016 | 0x00000001 | 2 | 8 |
| C03 | 0x140 | 15 | 0x00010016 | 0xfe00000f | 15 | 8 |
| C04 | 0x160 | 8 | 0x30010016 | 0x7fffffff | 32 | 8 |
| C05 | 0x180 | 16 | 0x00010016 | ∅ | 0 | 4 |
| C06 | 0x1a0 | 7 | 0x00010016 | 0x0000001a | 10 | 4 |
| C07 | 0x1c0 | 12 | 0x00010017 | 0x00000000 | 0 | 8 |
| C08 | 0x1e0 | 12 | 0x30010017 | 0x00010200 | 0 | 8 |
| C09 | 0x200 | 12 | 0x00020017 | 0x07ff0400 | 0 | 8 |
| C10 | 0x220 | 12 | 0x00010017 | 0x00550600 | 0 | 8 |
| C11 | 0x240 | 11 | 0x00010017 | 0x00000200 | 0 | 8 |
| C12 | 0x260 | 8 | 0x00010017 | 0x80000601 | 0 | 8 |
| C13 | 0x280 | 12 | 0x00010017 | ∅ | 0 | 3 |
| C14 | 0x2a0 | 7 | 0x00010017 | 0x00123400 | 0 | 3 |
| C15 | 0x2c0 | 16 | 0x00010018 | 0x0000021f | 0 | 3 |
| C16 | 0x2e0 | 16 | ∅ | 0x0000021f | 0 | 1 |
| C17 | 0x300 | 3 | 0x00010016 | 0x00000000 | 0 | 1 |
| C18 | 0x320 | 4 | 0x00010017 | ∅ | 0 | 3 |
| C19 | 0x340 | 20 | 0x34030016 | 0xf7ff021f | 31 | 8 |
| C20 | 0x360 | 20 | 0x34030017 | 0xf7ff021f | 31 | 8 |

每图同一案恰有 12 条候选边。下表列主端点及求值次序，出现多个输入时另列有序辅助端点。每图用本图独立可逆的原键。B 必有真实起点→终点的 DOT 箭头和可解析的属性。每格登记候选输入、有序实取（上游结果、给值或题设）、已访原语、未访后继、输出或首个停止根、传播路径和结果事件。文件内图键、源码的 C 表达式及合同自定观察三个来源分别列证。多格共享原窗可用短键，保留直接原物位置。

| 边 | 主端点 | 取数与输出 |
| --- | --- | --- |
| E01 | given→view | 固定 B、N，计算半开 [B,B+N)，给可用区间。所有案满足 B 对齐且 B+N≤4096。先计算窗口，不读取 H 或 W。本表最短为 N=3。 |
| E02 | view→header | 先核 N≥4，再取 H。在首个失败处返回 LENGTH 或 VALUE_ABSENT，附绝对地址、宽 4 和实际窗口。成功给原 u32。 |
| E03 | header→identity | 依 Q01–03 求 id、ver 和 next 字节偏移。依 Q04、Q05 产出 DPA、TPH 或 OTHER。OTHER 是有值标签。next 仅为头字段。 |
| E04 | identity→dpa_word | 先核 E03，再核 id=DPA，随后用 Q06 的 +4 和宽 4 核 N≥8，最后才取 W。错族停 FAMILY。缺字、长度及上游空保持各自首因。 |
| E05 | dpa_word→minus_one | 依 Q07 求 u32 掩码结果，保留低五位原码。高位只作为被掩去的普通输入。 |
| E06 | minus_one→substates | 依 Q07 注释的编码约定以非负整数得 count=原码+1，再从本案 k 比 k<count，给 count、序号、有类型 bool。false 也产生事件。 |
| E07 | identity→dpa_prefix | 按 E03 的 DPA 分流，直接取 N 和 Q08，给空子状态布局的 16 字节基线、末界 B+16、是否完整。与 E04 是否给字独立，不推出动态条目字节。 |
| E08 | identity→tph_word | 依次取 E03、核 TPH、Q09、长度 N≥8、W。错误类别 不访 N 与 W。两个族的 W 只在各自边按条件消费。 |
| E09 | tph_word→location | 依 Q10 得原位 0、0x200、0x400、0x600，按 Q11–13 仅前三个有具名位置。给枚举符号与原位码。第四种保留 UNNAMED。 |
| E10 | tph_word→st_raw | 依 Q14–15 先 &0x07ff0000 再 >>16，给 0–2047 的原始字段。NONE、MSIX、未命名也可取该原字。字段值 0 是有效数，合同不把它解释为项数。 |
| E11 | location→placement | 先取 E09。CAP 才取 N、Q16 给 12 字节基础区间 [B,B+12) 及完整性。其余分别给 NONE、MSIX_EXTERNAL、UNNAMED 和原码，未取 CAP 基线。位置标签均保留，不读取表项。 |
| E12 | identity→observation | 先取 E03。若 DPA，依序取 E06 再 E07，给计数、k 比较与前缀。若 TPH，取 E11 再 E10，给位置及原 ST。其他停 FAMILY。某个依赖空则记录先到的原根，后继列未访。 |

A 用稀疏地址槽与有类型的掩码顺序独算。B 从本案给值独立拆成四个自低到高的八位片。头 ID 用前两片，版本用第三片低四位，next 用高 12 位再清最低两位。DPA 原码用 W 第一片低五位，TPH 位置用第二片第 1–2 位，ST 用第三片加第四片低三位乘 256。B 按自己的分支和键重建，不读 A 的载荷。两图都写明将数值拆片是模型表示，独审另从给值计算。布尔 false、0、无名码均有值。结构中某非适用列为空与整格未取不同。成功格一个 RESULT，空格零事件。实际取源、题设与标签导航分开记。

每侧候选/有值/空/事件为 240/118/122/118，双图 480/236/244/236。每侧 E01–E12 有值数依次 20、18、18、5、5、5、7、7、7、7、7、12。指定 C03、C09、C16、C20 每侧 48/25/23/25、两侧 96/50/46/50。C03 得 16 和 true，N=15 时前缀不全。C09 为 MSIX、ST=2047。C11 的 CAP 前缀不全仍有原码 0。C16 的 N 足而 H 缺，传播首因为缺 H。C17 先遇长度。C19/C20 的 W 相同，一侧得 32、k=31 命中，另一侧得 CAP 与原值 2047。C05 的 E04 缺 W 但 E07 仍有值。分别保留两图这些正、负及首因的原始载荷。

## 五个开放文档成员及具名集合

每一项保全首次诊断、I258 有效成员签、258 作者冻结与本次补证。作者在 D 逐项写候选补正及反例，状态保留待独审。259 独审用自己的物证、一次独立签前取样和署时分别判每个成员，再分别判集合。缺一项所需直接原证，给出该缺口并维持开放。旧签只作历史证据。

**R254-01　首诊人、署时及精度。** I258.L155–157、L741 的具名行记录 OPEN 96ce7482adaa/92c7f1d9ec7c，17:22:15.278810。D258.L637/7582b4588f40 给 R221-02 写入作者技术首门时刻 19:04:58.793，.742 又属该作者成品。AD221（2fd93f4a9be7/263cbabaad1c）L344 [51034,52303) 1d77cc601441、L554 [80156,80315) c813951a5de0 只支持该独审成员首次版日 2026-12-20。D258.L658/02236f03c6f6 把图 A 的 22:06:00.280840 给了 R239-01。AD239（66a504e80238/72ff0816e4c4）L163 [7582,8184) e57bd06da93d 在末句明确该成员 2026-12-26T22:32:21.950+08:00，首件 2ad44456e4cf。旧两员后来的 CLOSED 保留。

复核全部 161 笔文档 ID。取初发单父路径、原始诊断实句和成员首签分别定位，分清作者、独审、集合、报告，保存只有日、只有文档署时及真正成员精度三种情况。设计回到前 158 笔所在 75 份首版，逐窗核到 163 个实际首诊段。分别保全历史 155 的原 77/36/42、只改六例的 83/30/42、156 的 84/32/40、158 的 84/34/40。类别依次为诊断明写 OPEN、直接首退措辞、据实质推定。258 追加的三笔按 I258.L185、200、202 的 **OPEN** 及各自成员签登记，若同口径合计 87/34/40。旧六例 R181-01/02、R185-01、R186-01/02、R224-01 回首版。R243-01 成员与集合、报告分别取。R247-01 的 D257 三个空值、AD247.L187 诊断和 L581 的 22:34:41.782164/98f67052af2d 各保留所属版。R249-01、R250-01/02 均重开成员签所在真行。**判闭条件**为 161 笔各有可还原的首版语句、成员身份与可证精度、后判另列，两个错配归位，抽任一笔可从本件键反查到该成员证据，所有近似时标均标明实际来源。

**R255-02　各阶段的独立图样原返。** I258.L159、L744，17:23:42.898773 续签 OPEN d4584d14a211/d38c857bb46b。236–257 的 FIRST、D、T、E、M 合计 110 笔，五阶段 10350 格。纳入 258 实际五次各 96 格后为 115 笔、10830 格，分期去掉五次重用后为 2166 个双侧图格。74 笔公开单独原返、1 笔组合原返、40 笔公开原返未定位。每阶段按真实版本分别登记重开的图样、原字段、取数返回之序/行/UTC/有尾签（只记已发表字段）、样本内容签和随后各自实签。原生计量、整图重开、计算结束、签成品后返回各占原位。

本人以固定版本重新查过以下八期的首次六件和同期独审，直接查原文中的相关原生、取数、样本与签字字段，再回到 D252 的阶段记载。表内给检索域，不把缺号补为相邻行号。每一期五笔均保留 ORIGINAL_RETURN_UNLOCATED。259 如有新的可公开核回的原始定位，按阶段核身份和顺序后才改该笔。

| 期 | 六件提交 | 同期裁定提交／外 Blob | M、T、A、B、D、E 各原 Blob |
| --- | --- | --- | --- |
| 236 | 360b02f915bb | 1746af8b7482/a7d12dd6dbc3 | 2d3d9385af99／437f43780698／a40b19c7ed1d／1d47597772b4／4ec1186c6baf／26da79bdc339 |
| 237 | e355cab05900 | 5c0d1e365d34/32db96860460 | 245e8a5bc2e4／fe180892493f／1cabfae56530／568ccd39cf60／c0d0467dc143／2fd4bf8f37e2 |
| 238 | 4d0667cc35aa | cbee12f2797d/ed77eb4c1c32 | fb94ec6c1465／edf66abe704c／6a479e285ceb／8bedc78138a4／e52b0c25856c／fd7445ced63e |
| 239 | 543c9318f48f | 66a504e80238/72ff0816e4c4 | 160ea92f5665／7d4f9893a0dd／2e0deb527e86／fa95e1935292／89b0ab70df72／9f64ba60c289 |
| 240 | d061f4e639bd | 286e07656387/9e9a6d1b4485 | 874f031084dd／4fe1a1b10a8a／9e1a4c9d7a9c／d379ad25f384／647877a061ad／76274f752cb1 |
| 241 | 3dbc6507b24f | 552830d984fc/ab2c0aa2b58f | bd06d5199693／d907b0d7f3cf／8e2f17e67a05／470e627d9c32／797d9ad2d5f1／6c26141e9214 |
| 242 | 5df11af3e106 | 06253f424db5/88e127c54bf8 | 606f572940d1／963b7169ed38／4b059946ecca／796bbeaa1d07／b598ce42ceb0／b91310349216 |
| 243 | 248f7d64c185 | 041d0332cc3b/e3fec1f57ba6 | 97c9c6a2b254／8e9e9bd45947／6af815a11818／795e5c671be8／7f0b35cc318a／cc8ad4416725 |

M242.L171 为 P13 确认 650/06:50:33.838Z/e1ea79b4379e。243 的 native_graph_reopen、native_compare、native_first 分别说明整图重开、比较、首登。244.FIRST 在上海 17:19:14.366647 取完、17:19:14.366661 已签，287 返回在后，保留 COMBINED。245 早样 313 与首次实际用样 344 各存。D252（89d77ef909b3/e1b528266625）L1338–1342 [1940364,1941403) 154666237b60 是 251 五个原返。L1345–1349 [2131429,2342903) 2e636113df7f 是对应原图坐标。E254（bb1d67b47a45/3d3553992a45）L5187–5641 16447/455/0/192/68f559392288 是引文，41 正式、14 普通。M255.L789–793 的五个实际样与 L1223 起的早样分别留证。返号索引如下。原件若只给序号、UTC、签三元组，物理行保持未提供。

| 期 | FIRST、D、T、E、M 原返序号 |
| --- | --- |
| 244 | 287／464／488／498／508 |
| 245 | 344／561／724／748／770 |
| 246 | 383／797／804／809／814 |
| 247 | 392／422／623／652／724 |
| 248 | 360／733／745／757／769 |
| 249 | 385／435／562／588／620 |
| 250 | 317／727／763／796／823 |
| 251 | 375／504／701／734／749 |
| 252 | 429／599／618／638／681 |
| 253 | 724／729／734／739／763 |
| 254 | 561／568／607／641／679 |
| 255 | 307／420／440／454／470 |
| 256 | 489／512／536／562／596 |
| 257 | 545／655／669／683／720 |
| 258 | 526／634／662／681／698 |

258 的五个样本返回的 UTC 和有尾签在 I258.L147–151 以及 M258.L273–280，依次为 08:52:19.308Z/144b91354129、08:57:07.315Z/59ab92154705、09:00:15.118Z/99d0406bd34f、09:00:37.338Z/5c112e590bb9、09:00:51.370Z/efcdb67cf3c1。物理行 527、635、663、682、699 均有原记。五个样本物证依次为 bd20397b55bb、52a270852a4c、2d194baadddc、2d7d5070522c、be4c4f9fb951。**判闭条件**为原合同所需的每一笔阶段独立签前取样、对应真实返回、后署时、4 案有值／缺席／事件可在同一人的同阶段材料复核。缺失与组合阶段仍如实分列。仅有可重算坐标或补作一次新取样不能补成旧时独立原返。不得翻旧席私档。

**R258-01　历史末格的两端。** I258.L185–198，17:27:50.045732 首签 b7bf26dfe76c/51e31efc78cd，OPEN。十个 D258 历史 A 末格把两端记为 null。本席按各自固定 Blob 和原载荷半开段复查。定义行签含 LF，载荷签只覆盖本格指定字节。下表保留多输入的次序。

| 原图／格 | 提交／Blob | 原载荷 | 定义／端点 | D258 错行 |
| --- | --- | --- | --- | --- |
| 225 S08/E9 | edd14796a535/ac3ced3f9b49 | L123 [130881,132837) e0fa2ac9a7f4 | L123/94025608a955 · edited→observed | L958/b5086378870a |
| 227 V08/E15 | 4e2486c25b41/e68da1ed93f2 | L187 [66442,67329) ffa98d1de2fe | L58/104d90227d79 · label_done→scan | L960/46645cff3fa8 |
| 239 V12/E12 | 543c9318f48f/2e0deb527e86 | L240 [68898,69372) 8a08d74b7bbd | L52/ac0ddb983f74 · [fp,fr]→cls | L972/28abfd3d6690 |
| 240 V12/E12 | d061f4e639bd/9e1a4c9d7a9c | L240 [78171,78724) fb1a414ad4bb | L52/706767a33d1e · [current,changed]→pair | L991/c420ab708380 |
| 241 V12/E13 | 3dbc6507b24f/8e2f17e67a05 | L243 [95889,96768) efc678246125 | L243/1eb1f72d1d76 · [selected,low21,budget,same]→entry | L993/6df35591d39b |
| 242 V12/E13 | 5df11af3e106/4b059946ecca | L229 [84482,85112) 616c292d4604 | L229/61adb65f23ee · X→pairScan | L995/25ad997d23da |
| 243 V16/E13 | 248f7d64c185/6af815a11818 | L267 [153444,154406) 01c46be9c169 | L267/2e1369cc0bb0 · entry→mask_pair | L997/4f2b031dba15 |
| 252 C18/E12 | 89d77ef909b3/7664a0795ddf | L2357 [287024,288248) 26960adbe289 | L2357/31535171d1d7 · table_selection→observation_end | L1015/9fb640ef6ac1 |
| 253 C18/E12 | fdcd684858e9/006814fab794 | L1443 [209029,211095) 6c8482bc09a3 | L1208/1deca4297739 · layout→observation | L1017/895f6477ba17 |
| 254 C18/E12 | bb1d67b47a45/c27b5e21bb43 | L2803 [315091,316387) 51d8bb4f2733 | L2803/a7ec53158366 · reached_call→cfg_size | L1019/8ff68a9a184d |

**判闭条件**为十格分别由本图原定义键和本格原载荷找到真边，A225 同时核候选与实际，逐案核可能有序多输入、无值、实际未访。259 核全部 74 组的末格和指定样。两端、实际读取的键、方向、事件与首因分别实比，每个 A/B 可从自己的物理段复现。B 的真箭头独立固定，不能代填 A。端点定义存在不等于本案访问发生。

**R258-02　成功格的有型终值。** I258.L200，17:27:53.833934 首签 0961e8de91e4/e221a19ee912，OPEN。D258.L1139/e7976d71ecc6 把 A236、B236 的指定样 40 个成功格写为 38e0b9de817f（null+LF）。两图各 42/20/22/20。本席分别解开 A 的原 JSON 及 B 的 DOT 转义再解 JSON，20 个成功格各有 16 种有型值。V03.E1 的 A236（a40b19c7ed1d）L85 [42053,42654) 678a1b2bfbf1 和 B236（1d47597772b4）L43 [23985,24688) 3de9f52ac189 各有自己的 terminal.value，含 u8 0、enum label normal、bool false。对 value 本身按 UTF-8、键排序、紧凑 JSON、单 LF 得 428b6c8211cf。

**判闭条件**为上述 84 个指定原格逐侧按真实原键得出类型、值或真实首因，40 个成功值逐格可重算，并对 236–258 所有指定样验证各期实际的字段名、序列化与编码。其余历史组按各自原样补查。空的 terminal.value、没有此键、已取 false/0、真正未访分别登记。其签前阶段原返的缺口另按 R255-02。

**R258-03　历史签与计量的列义。** I258.L202，17:29:46.185617 首签 36ec74a6d7e8/f0e159ad333f，OPEN。D258.L1188/b8fa55996029 只记 D00-247 的 P13 样本行签。AD249（f21383539878/cea3062261ef）L597 [251891,252023) 8fc1e8bb7db7 明列列义，L600 [252260,252477) 8e7f2f69e973 的集合规范签为 a8b2df33a1cb，P13 为 441/442/17:48:42.829Z/58d277d789cf。D258.L1196/089bb869bcc9 把两种签混列给 R254-02。AD255（22362563ee97/f0862c177dce）L541 [148230,148370) a45205f80a7b 为表头，L542 是分隔行，L545 [148949,149210) e7d008eb349e 规范签为 1dfe4618a1e5。503/504/05:36:17.772Z/81858d479ce1 是取样返回，e8fe98308138 是其物证，504/505/05:36:17.773Z/2f7bc18973db 才是 P13。签件字节 d70542cc111e 另由 AD257（9d7768a63e9a/3188adce5dae）L323、341、346，行签 c9b522f99ee5、01be01f8242c、d7f68315361e 见证。

**判闭条件**为上述两处从具体表头到真实数据列逐一复算，各类规范签、签件字节、样本内容、返回行、P13 原行、报告行和整件 SHA 各有独立来源和编码。全查 D259 登记的同型历史签项。后版补证保留其后版属性，首次未给的列标缺。原已闭集合或成员保留原闭。对原闭的当期保全另行取样签名。

| 逐组重开 | 有效 258 版本 | 259 的判闭门 |
| --- | --- | --- |
| D00-254 | 首版空冻。R254-01 false，R254-02 true。D00-254-R2 1b3a0b3a1b86/c846f976a824，17:29:52.346559。前签 c72f8ea9e60e/ee7ecf117d94。 | R254-01 按 161 笔门实闭。重开 A248 的真实末格 L700 并对两侧各自末格核数 与原闭 1dfe4618a1e5/d70542cc111e。两成员后再单独签集合。 |
| D00-255 | 首版空冻。R255-01 true，R255-02 false。有效 8cc205c6d730/557755fde7cb，17:24:07.509213。 | 保全 R255-01 原闭 abed20e3084d/903a162601f4，按 216 对逐侧重开 73 对实首因、143 对空首因。R255-02 的各次样本及原返满足才可判集合闭。 |
| D00-258 | 作者 []。两员初签 2cdaed8c8a7a/4f4cf71bb7b4。R258-03 后成员依序 01 false、02 false、03 false。R2 d5b038c0ac7b/bc9251945c5c，17:29:55.610235。 | 十个端点、成功值与各期原键、签表列义三个门分别满足并单独签闭。以原序重读三位后再单签 R2 的后继裁定。 |
| D00-256、D00-257 | 两组已闭 800d6f24164c/02aaba84c97d、191cc40aac6d/7bfcdbb5a64e。 | 保全 R256-01 1e7522196d11/90491f070035 与 R257-01 bcb8956b0678/9c2e9c588fbc、R257-02 353d2de6e72b/b7fb425ae690 及各自真实用途。 |

245–253 的既有组成员数按期为 3、1、1、0、1、2、2、2、1。保全既有闭签、空组原判和先后版本。D00-259 由作者以 [] 冻结。独审只登记自己真实发现的当期成员。所有组保全原始冻结集合、成员初发次序、个人先签和组后签。只有全部成员满足才可闭。组签、补签、正式与技术签均不另加 R 或 U 个数。FIVE_BATCH_HOLD 本期不生效。

## 原门、逐期实物与本文的新证据门

259 的每个 U 从首次新增目标路径的固定执行提交重开，证单父同路径原缺、根键、原顺序、类型、原值、键和值的准确半开段以及全部有序实质判据。每个字段窗止于自身。物理整行与内嵌半开片段分开指纹。保全旧版带后附字段及首签前不同序列化。设计已重开 84 版、107 根，核各字段原键和值的窗口及五数。1576 个冻结字段、1570 个首笔字段、383 条有序判据。加 D258.L881–910 [1563260,1566481) 56f8a901cf95 共 85 版、108 根、1605 个冻结、1598 个首笔字段、388 条判据。U258 的 29 个键去末附 first_receipt_short12 后按原序、UTF-8、紧凑 JSON 加 LF 得 3067/1/0/0/05b933344f2a，五条判据为 authorization_needed、same_port_view、actual_reads、actual_use、reopen_when。I258 维持技术待证的成员签 5bbc25ab4600/00946ebb0fbb。U252 原序首 23 键紧凑单 LF 为 7770/1/0/0/a7b95020c19f。U253–U257 各照本人原首签顺序、缩进和 LF。不得把 U258 紧凑编码套给前五项。

逐门核全部 108 根与 388 条实质判据，依原件键表的原序实际列出“本题证据满足原门哪一条、还缺什么”和“原门现有证据证明本题哪一项、还缺什么”。旧门授权、对象/视图、取得原值、实际消费者、证据与重开限制按各自原键分别比对。区分已具物证和仅条件重合。旧 79 笔潜在身份共享属 I258 的比较。不要以同模板的 DISTINCT，或相同的否/否文字代逐门比。下表的约束是需要逐笔处理的具体近项，各自给出的区间是初发根的含尾实物，字段还须切到自己的键和值。

| 旧门 | 固定提交／Blob、根与原窗 | 与本题双向实比的具体范围 |
| --- | --- | --- |
| U234-01 | 18df5fdb3297/b7e19df11492 · /new_technical_gap L455–475 [1883133,1917964) 297e975d3efc | 同一次头可共 ID、版本和 next。0x16/0x17 的 +4 原字、两族的不同消费者仍缺。旧 C/V/D1/D2 原字各有自己的门。 |
| U236-01 | 360b02f915bb/4ec1186c6baf · /new_technical_gap L441–461 [2039092,2073066) df6bdd331424 | BAR 布局、槽和搭档只在另外主张真实 BAR 时需要。单有 TPH 的 MSIX 位置标签不能识别 BAR。 |
| U241-01 | 3dbc6507b24f/797d9ad2d5f1 · /new_technical_gap L937–957 [1183409,1252111) 627b27fbe2c7 | 预算表能力 0x04 的选择、功率三槽和预算消费者有独立身份。DPA 0x16 的子状态数原码不能代替预算条目。 |
| U243-01 | 248f7d64c185/7f0b35cc318a · /new_technical_gap L954–974 [4278371,4371031) 2258f5677dab | 同功能同视图的 MSI-X 表证据有条件共用。单有 TPH 的 0x400 只能给标签，另须关联两个能力及实际采用的表/读者。 |
| U248-01 | 773ea4f31cef/78eadfdae6f5 · /new_technical_gate L1767–2534 [50688,65626) d3e6558f2a8a | VC 的端口、资源记录和所选槽各自具证。TPH 原始 ST 字段不能替代 VC 配置。 |
| U249-01 | bd9bffee224a/80041aa1c29f · /first_technical_gate/original L5488–5650 [111502,116000) ecc9db97111c | REBAR 的第一对能力与控制字、支持位和当前大小码属于其 BAR，任一方向都缺另一方的原字与使用记录。 |
| U250-01 | 9bb78cf23db5/a4894c368943 · /first_technical_gate L914–1017 [15503,18438) fe2b1ad7e49f | SR-IOV 的 PF、VF 数量及页面选择与 DPA/TPH 原字不相同。真实身份仅在同一 PF、同次视图已证时可共用。 |
| U255-01 | b4b1e59d86a4/218fecdbb8f0 · /current_first_technical_gate L26722–26860 [476888,480246) 05d90dbaa868 | PnP 描述符的 flags 与资源消费各自归其事实。不能据其类型确定 PCIe 扩展能力。 |
| U256-01 | 4adde1f6674e/23173cb97657 · /current_first_technical_gate L26527–26670 [445745,449543) deac13f0975f | PTM 双端时钟角色及握手须同链两端。TPH 或 DPA 单端记录只可能共一端身份。 |
| U257-01 | 6d8e66c01b2e/e97715296c4f · /current_first_technical_gate L607–768 [39728,43523) ebe568e6aca1 | 任务的 signal、限额字段及调用实参有自身来源。与 PCIe 同次端口读数双向均无直接物证。 |
| U258-01 | 27a59c9b4da0/2d9e4ed4b6ea · /current_first_technical_gate L881–910 [1563260,1566481) 56f8a901cf95 | 链路 S/K/T/Z、F、端口角色、速率和 Flit 的实际消费仍需它们本身。DPA/TPH 分别需要本能力头、+4 字与本次直接采用。同功能同视图经实证时才可共用身份。 |

**259 的观察条件。** 若要把本合同的字段结论用于真实端点，应由 Owner 另授指定活动构建和该普通 PCIe 功能同一次非敏感只读既有材料的范围。需要归属同一功能、时间和配置视图的活动定义、扩展能力起点、ID/版本/next、真实长度与各自 +4 的取得状态、原字和宽度。针对主张分别给实际读者选用的 DPA 原码／数目，或 TPH 位置／原始 ST 字段。声称有实际子状态条目、选中某状态或表项、实际使用 MSI-X、提示已采用等，逐项提交同次对应条目、布局、关联和直接使用证据。另授及原证齐备后只复核相应主张。本阶段的普通数值与给定窗口只支持有界结论。

先各自签定 A/B，再从其定稿全比、逐门比较并写具体差额。若旧门涵盖则复用实际限定 ID，只有实际发现者在本时点确认独立缺口，才另取 FIRST 双图四案、登记本人 P13 和上海实刻并首次签 MyOS2:259:U259-01。设计、草图与首笔前的给值只写观察条件。六列账逐项记全 ID、首次诊断/前判/作者冻结、首发人时及精度、本次处置、原窗/前判/本件键、原判据与所具实证。作者冻结的旧账为 156/5/108/269，若真实新登一技术门才为 156/5/109/270。其后独审按真实变化计数。

216–258 共 43 期，作者冻结和同期审后值分列。核实际发表的外件路径/Blob 与唯一内稿的内容、Blob、行差。I258 原稿须待同轮发表，在实际外件中求唯一内稿映射，前序 25 份加本次预计 26 份。223 原图和 224 补正图分别保留。在至 257 的 72 组基础上按 A258/B258 原图加两组，全 74 组 12582/8154/4428/8298。指定样 3102/2058/1044/2134。245 独审实取 128 是样本。246–258 依当期原审公开全文核实取 504、448、504、432、432、432、432、432、432、432、432、576、480。247 作者 29/29/0、独审 29/28/1、正式子集 28/28/0。248–258 正式 36、22、16、9、31、19、41、53、11、43、42，普通 1、2、2、11、14、10、14、10、6、19、16。原图每侧实有源键、方向、各期事件数、首空和多事件语义单列。历史累计、作者全比、独审全比、各次签前样各记用途。

## 六件、署名和发表核回

交付目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/，设计时未创建。每件以自己的签字头列实际读取的固定版、文件、Blob、半开窗、该件具体使用点和用途。来源是间接见证时，分别固定中间版及真正直接原窗。重用原窗仅留可逆短键，不复抄历代整份索引、签件或操作账。

| 交付 | 逐件验收 |
| --- | --- |
| MANIFEST.md | 末签。重开五个成品，核物理字节、图/历史/原门数量、P6 三数，按自己的用处列三条启动依据、当前证据和签前用量。 |
| kernel-pcie-dpa-tph-fields.md | T 从各案的 H、W、N、k 复算 20×12。就每个表达式附本件实际来源。有型 0/false、CAP 窗缺、未命名位置、外表标签分别说明。 |
| facts-and-boundaries.yaml | A 用稀疏槽和掩码独立生成 240 格，含原案、原边、定义／实际两端、有序实取、单位、原值/首因及事件。 |
| kernel-pcie-dpa-tph-fields-paths.dot | B 以字节拆分独立复算 240 条真实箭头。保存箭头两端、属性原键、实际 JSON 及每个外层字节段，独立核辅助依赖。 |
| deferred-findings.yaml | D 从原版重开 161 个文档成员、108 个技术根，逐笔比较，五个开放 R 与三个开放 D00 分别补证。历史原返、原值/原端点、三类签及首登先后各守原位。 |
| evidence.md | E 重开两份定稿各 240 格，列 240 对实际 A/B 键、物理段与状态，逐对比值、方向、来源、顺序、首因和事件。16 正式定义、15 普通窗、三版整词、六次探针、逐件消费均可逆。 |

实派作者以 9d7768a63e9a 版的 conventions.md L6/35a326e1d050、00-gpt-task-protocol-v2.md L22/face5cd8d85d、63-github-write-retry-and-readback.md L74/5b7332ae86e9 作旧锚，先在当期实际发表版取三条启动原句、原字节、实际行。M 逐字登记开工自检及 P2 标题、重试核回规则，保留自己第一次 G00 返回。先取数、留完整原生返回，再取本人 P13、当前上海时刻并实签。两图独立成稿各 240 格，COMPARE 从两定稿重取 480。若新首登再取 96。D、T、E、M 每一件署名前均独立重取四案 96 格。冻后分别合计无 FIRST 864、有 FIRST 960。每次披露原序、物理行、UTC、含尾签、内容签、类型/值/事件，并能从自己的签回到当时实际读取的两图原格及两个定稿 Blob。

独审另做 480 格全比。每笔退项、旧闭复核、技术项、组、技术与正式结论、报告、交回均先独立取双图指定四案，另取自己的真实计量并实签。补签、作废早样与实际消费按时间分别登记。P13 顺序为 input_tokens、cached_input_tokens、cache_write_input_tokens、output_tokens、reasoning_output_tokens、total_tokens。近次及累计各六数，另有本人输入峰当时的近次、累计六数及上下文可见限。报告原件、交回、主线采纳为不同签。旧签、旧序号或旧用量不可借作当期实签。

P1 检查公开文件内容、摘要、供发表字段及文件名，禁本机绝对路径、本机相对前缀、凭据和连续 40 个十六进制字符。P2/P6 从真实定义内重核，按本件真用途区分直接、间接、背景和未用。P3/P4 查版本、渠道、两枚探针。P5/P7/P8 核给值、实际证据、历史保全及重开门。P10 核端点、单位、顺序和类型。P11 亲读。P12 阶段 2。P9 分项 1/2/3/4/5/7/8/9/11/13 限静态文书，6 核回执引用，10 核保旧及净增，12 按交付类别。完整本机 P9、项目程序/脚本、编译/预处理/链接、Graphviz、VM/模拟、实机、真实 I/O、安全测试及密码分析均 NOT_RUN。

作者交回后由 X18 串行发表六件，按固定与活动 Contents、API Blob、固定 Git 与检出、原树及单父净增、两 PR 三类讨论全部分页至空页、旧评论标识/作者/时间/正文、正文指纹和唯一新评取 G04。实际作者在另轮独立 G04 并停笔后才另派独审。X18 采纳原稿后按顺序同批发表独审裁定、329 合同及检查点，回读通过方可另派。258 执行后 967 正、3959 负。本次拟增 12 正（独审、技术、正式、三个首退、三个成员闭、两个集合闭、259 TASK_RELEASE），核 108 个负标，其中 7 个旧负、8 个旧负转正。去重预计 979 正、4052 负。旧 258 TASK_RELEASE 及 EXEC-118 正式交回留在原正账，均未列入本件正负增量。实际发表账以 X18 的 G04 确认。

设计署名 MYOS2-LEAD-002-CODEX-DESIGN-259，任务 01a2c128-5b3c-7651-9ea6-fcb12eeaf2e6，轮 01a2c128-6338-7783-abb9-f6abce5ce2e3。上海 2026-12-29T17:56:38.519857+08:00。签前从 258 两个固定图另取四案 96/66/30/66，物证短签 1076fc2ef645，实际返回 448/449/2026-12-29T09:56:20.815Z/3280aeca063b。P13 本人原生 449/450/2026-12-29T09:56:20.816Z/e06cb5b638c2，最近 175735/173824/0/1238/124/176973，累计 7023150/6631039/0/45167/9074/7068317，上下文可见限 258400。输入峰 177/178/2026-12-29T09:39:19.942Z/6b663bf461d8，其时最近 249585/231611/0/130/30/249715，累计 3012851/2783585/0/6427/2377/3019278。
