---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-MODE-ATTRS-218
batch: 218
packet: 288
record_type: successor_contract
evidence_class: 固定源码、普通有类型值与具名文档裁定
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-218
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-218
design_task_id: 01a2911c-8217-7c52-9ff3-4d550a4b96cf
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
coordination_and_publication: MYOS2-A-X16
parent_thread: 01a2774a-a608-7312-9911-47c115a34886
subscription: existing_only
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: aac6ed240413
previous_lead_short12: fb4ade2a42e6
adopted_independent_original_sha256_short12: e323736c187a
phase: 2
status: frozen_designer_original
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_publication_commit: PENDING_X16_PUBLICATION
actual_lead_G04: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/
six:
- MANIFEST.md
- kernel-fat-mode-attrs.md
- facts-and-boundaries.yaml
- kernel-fat-mode-attrs-paths.dot
- deferred-findings.yaml
- evidence.md
next_release_inputs:
- agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-pci-header-fields217-reviewed-fat-mode-attrs218.md
inputs_read:
- mykernel/include/linux/fs/fat.h
- mykernel/include/linux/fs/msdos_fs.h
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/kernel/stat.h
- mykernel/include/uapi/linux/stat.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/fs/fs.h
- mykernel/fs/fat/inode.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/62-user-fat-superblock-binding-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/84-user-fat-allocation-geometry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md
- snapshots/window-211-215/round-215/reviewer-notes/original.md
- snapshots/window-216-220/round-216/reviewer-notes/original.md
- snapshots/window-216-220/round-217/reviewer-notes/original.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- snapshots/window-216-220/owner-resume.bound.json
- snapshots/window-216-220/continue-217.json
- snapshots/window-216-220/g00-order.json
- snapshots/window-216-220/roles-from-218.md
- snapshots/window-216-220/resume-check.json
- snapshots/window-216-220/round-217/review-handback.json
- snapshots/window-216-220/round-217/dispatches/design.json
- snapshots/window-216-220/round-216/comment-lead-17-response.json
- snapshots/window-216-220/round-216/after-lead/verified.json
- snapshots/window-216-220/guidance.json
- snapshots/window-216-220/round-217/state.json
- snapshots/window-216-220/round-217/package.json
- snapshots/window-216-220/round-217/author-stop.json
- snapshots/window-216-220/round-217/after-exec/objects/verified.json
- snapshots/window-216-220/work-217/author/author-g04-raw/objects/verified.json
- snapshots/window-216-220/ops/packets.py
- snapshots/window-216-220/ops/verify_receipt.py
open_questions:
- CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 两图的 32 个历史用途逐图补正待审。
- CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 旧证据声称的原签索引、历史计数和嵌入须落实本件出处。
- CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 六份见证及 48 格的展示、定位和省略须逐原图核对。
- 67 项既有技术待证各按原门重开。FAT 真实同实例归属待另授、待原始观察。
source_key_format: 版本 | 路径 | Git Blob 短12 | SHA-256 短12 | 字节 | LF。下栏各窗依次为 原始字节/LF/TAB/SHA-256短12，保留行尾。local 与 signed-local 按整物短摘要固定。
source_versions:
  F: a039d9803ade | mykernel/include/linux/fs/fat.h | 2e27019fd65d | 14bde1c6a4a9 | 15739 | 463
  FM: a039d9803ade | mykernel/include/linux/fs/msdos_fs.h | 92f00aea9803 | bb8ed7308dc4 | 279 | 12
  AT: a039d9803ade | mykernel/include/uapi/linux/msdos_fs.h | bab4f2fcbc97 | fb6501783613 | 7817 | 215
  S: a039d9803ade | mykernel/include/linux/kernel/stat.h | e88b4aadd1dc | 7bf3f7360c7f | 1299 | 50
  SM: a039d9803ade | mykernel/include/uapi/linux/stat.h | b5e64e382942 | 87110b99a8a1 | 7595 | 188
  TY: a039d9803ade | mykernel/include/linux/kernel/types.h | ef531baa8317 | 455ddf978d1c | 6524 | 240
  U: a039d9803ade | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f | e169e4f1c4f8 | 906 | 41
  UC: a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 | 99eec9bd74a3 | 874 | 38
  FS: a039d9803ade | mykernel/include/linux/fs/fs.h | fe527991618b | a05313d1cfc5 | 121597 | 3508
  CALL: a039d9803ade | mykernel/fs/fat/inode.c | bd107a4e31a2 | df61f4e8397e | 16649 | 630
  E34: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md | 6365f2bc7d32 | 14d21ff3a81b | 20263 | 767
  C62: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/62-user-fat-superblock-binding-contract.md | b88c1bc519fe | 1792812f16f2 | 10496 | 173
  C84: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/84-user-fat-allocation-geometry-contract.md | 712012b95448 | 6540a089ccd2 | 11758 | 105
  C257: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md | bac242a091f9 | 9dac460c2c29 | 43920 | 324
  P: a039d9803ade | mykernel/drivers/pci/probe.c | e808a2e9aa98 | 95278ad0ab1f | 8664 | 301
  H: a039d9803ade | mykernel/include/linux/device/pci.h | ea7f708f9879 | 775cc51862f7 | 105777 | 2815
  R: a039d9803ade | mykernel/include/uapi/asm-generic/pci_regs.h | c94ea649681d | 2b63a298f700 | 61841 | 1136
  C287: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md | dc995d8c48d3 | 71b935743999 | 53800 | 368
  AD216: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | 5d0b2f18055f | 4a9b0044ed38 | 42797 | 477
  K216: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md | 1399987c97bc | 25d352c4a96f | 11268 | 185
  I215: signed-local | snapshots/window-211-215/round-215/reviewer-notes/original.md | fded31217f65 | f32bd6017059 | 49396 | 399
  I216: signed-local | snapshots/window-216-220/round-216/reviewer-notes/original.md | 9f281ada2bb2 | 3a80aea1dbf5 | 38794 | 385
  I217: signed-local | snapshots/window-216-220/round-217/reviewer-notes/original.md | fbb95d5c49c6 | e323736c187a | 41584 | 379
  M217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/MANIFEST.md | 6dc405f0b7d2 | 599020354568 | 24224 | 85
  T217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields.md | 70f2df89b50a | a50448dcd1d6 | 98838 | 164
  A217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/facts-and-boundaries.yaml | c8f07db2a477 | db3a18602a57 | 71315 | 154
  B217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/kernel-pci-header-fields-paths.dot | d37746cafb00 | 278b6ba40a14 | 76293 | 138
  D217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 | c3314f23ade2 | 514834 | 127
  E217: aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md | d9642d3fdce2 | 477d24be7737 | 162086 | 336
  WO: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 | 199d80aca4e3 | 90690 | 610
  PRO: fb4ade2a42e6 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 | 3a38f239f4a8 | 10239 | 117
  CONV: fb4ade2a42e6 | agent-workspace/conventions.md | ca21465d1319 | 78cf52c177ed | 6041 | 63
  RETRY: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b | a60f26834a71 | 6281 | 79
  COMPACT: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 | 078c013e797e | 4714 | 59
  DEFER: fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e | 87611ad53e68 | 9294 | 108
  OPT_TIME: a039d9803ade | mykernel/scripts/options_flags.cmake | 6019436417ad | 67d64e8ae02f | 2658 | 84
  PAN_TIME: a039d9803ade | mykernel/debug/panic.c | 2e9d5b195559 | 08104a5fa836 | 6472 | 213
  OPT_LIVE: 265f8a5a04cd | mykernel/scripts/options_flags.cmake | 6019436417ad | 67d64e8ae02f | 2658 | 84
  PAN_LIVE: 265f8a5a04cd | mykernel/debug/panic.c | 2e9d5b195559 | 08104a5fa836 | 6472 | 213
  OPT_HIST: e8e60cd19540 | mykernel/scripts/options_flags.cmake | 69f129d529fe | fb42dce04a4a | 2546 | 78
  PAN_HIST: e8e60cd19540 | mykernel/debug/panic.c | a66882bf491d | 45f2862ffa29 | 6476 | 213
  OWNER: local | snapshots/window-216-220/owner-resume.bound.json | 19c701a9dd06 | 6e0f403ec199 | 1723 | 42
  CONT: local | snapshots/window-216-220/continue-217.json | 6bd7459bf1e3 | 7a5942a72251 | 616 | 12
  ORDER: local | snapshots/window-216-220/g00-order.json | 17f905878f87 | 415860656e02 | 635 | 12
  ROLES: local | snapshots/window-216-220/roles-from-218.md | 06c7372de0df | 7c4b1f8c2384 | 7069 | 24
  RESUME: local | snapshots/window-216-220/resume-check.json | 0b2b677d5f6c | 7dabc7171739 | 3346 | 77
  REVIEW: local | snapshots/window-216-220/round-217/review-handback.json | 50054115e977 | d65bc7223959 | 1719 | 30
  DESIGN: local | snapshots/window-216-220/round-217/dispatches/design.json | 528496e4cbb4 | ca8f9565fd43 | 548 | 16
  REL216: local | snapshots/window-216-220/round-216/comment-lead-17-response.json | 4655d4d10dad | 719925d8c096 | 4362 | 47
  G04216: local | snapshots/window-216-220/round-216/after-lead/verified.json | 2c7a4fb117db | f508477b289b | 4336 | 234
source_ranges:
  F: 9=32/1/1/4e8922aadef2 28-32=128/5/17/2dea91a45849 41=71/1/9/3d2c3d2b71ed 53=53/1/11/816da3e5cee7 64=32/1/1/963b03f34442 83=31/1/3/8641f8ac74c9 125=46/1/7/29542665effd 130-131=44/2/3/e331f2748198 141-144=91/4/5/ebf18d134480 174-177=127/4/5/c23d5092f875 179-185=234/7/7/b9f6843fd99e 186-232=1257/47/81/e097afa3b0dd 186-189=123/4/6/02cbd1dcf076 191-194=108/4/12/ad867a40d3ad 195-196=43/2/5/39e3aa7fcbd3 198-200=50/3/7/f1a883776d84 204-205=86/2/2/ed1fbb3344c2 206-207=92/2/5/bf46bcf5f176 209-212=137/4/10/e719347f848b 215-224=326/10/18/3921fbf85682 226-227=64/2/2/33861a69442c 228-231=154/4/10/5cfebeb9bc6d
  FM: 5=34/1/1/726d81377ac2
  AT: 36-44=366/9/48/0e50c87c7da0 36-41=245/6/43/5c1f363b0623 43-44=120/2/5/878670af9f1b
  S: 5-6=66/2/2/1f19c0125d36 9=45/1/2/2c0852f9329a 12=44/1/3/8043207d5133
  SM: 7-42=1620/36/160/cb27199608df 7-13=385/7/36/3586d275c6ed 20-22=147/3/9/28c3e7d0d836 28-42=622/15/73/651a30b2841d
  TY: 35=33/1/4/1a5635b751cd
  U: 11-15=100/5/7/317eb3f03553
  UC: 20-21=59/2/7/fe9f89030706
  FS: 549=21/1/6/3d76c861ebf5 561=24/1/4/8e29a6b20c06 1383=51/1/6/7d17dcdb8033
  CALL: 151-155=227/5/12/f0d740e67cc8 167-172=265/6/14/14c5bd32199a 187=37/1/1/ac9f89a0c5c0 326=58/1/1/cd701d7993db 329-337=244/9/16/d5f16a4cf86b 343=34/1/1/29ff7c5b9bdb
  E34: 122=62/1/3/cb29d60f1d7c 213=58/1/1/cd701d7993db
  C62: 53=67/1/0/fbd23632e5d6
  C84: 47=89/1/0/b5311434d92a
  C257: 217=81/1/0/1ddc0bcfc301
  P: 87-91=191/5/2/8d7e5f379f2d 89=61/1/1/5f5a292f126f 90=54/1/1/780bd2346510 189-195=239/7/15/6a007a496377 196=74/1/2/cfa77bbed29e
  H: 512-513=70/2/6/38d6c1d3eab0 2804-2805=117/2/6/5d2fcd75f942
  R: 115-116=72/2/7/bf0ed0d392b6
  C287: 249-258=441/10/0/e12c69bf8ff4 252=40/1/0/759695031f7a 255=40/1/0/ca47e193ced5 258=40/1/0/63d7ed5f2089 277-330=11906/54/0/ddd6a471c220 330=1115/1/0/43f7917400d8 334=778/1/0/11edd659df36 360=1265/1/0/2decce43659e
  AD216: 1-477=42797/477/0/4a9b0044ed38 81-92=785/12/0/a3e2c0268ea8 93-477=38794/385/0/3a80aea1dbf5 288-305=1445/18/0/a6f5820a9233 311-461=15161/151/0/e360a8925f36 311-473=16440/163/0/30fd0336eb30 453=108/1/0/85dd3f875477 477=152/1/0/8ba3fb029ff1
  K216: 78-79=72/2/0/ee0b86aa3dc0 88-90=329/3/0/600acecf130f 104-105=201/2/0/882ec608cd14
  I215: 72=531/1/0/2713c3e08ebc 138=532/1/0/9bf230e5d9e9 378=114/1/0/5247f0203af0 399=152/1/0/f5d13492ba92
  I216: 1-385=38794/385/0/3a80aea1dbf5 196=380/1/0/3604038826aa 212-213=82/2/0/1ef6d4e12168 219-381=16440/163/0/30fd0336eb30 361=108/1/0/85dd3f875477 385=152/1/0/8ba3fb029ff1
  I217: 34-61=445/28/0/1e7cb6299b02 90-105=4480/16/0/2e159c9b34a5 179-189=3007/11/0/4fafeb2f992b 191-193=1027/3/0/45bfa8d5908a 195-205=466/11/0/2feff0dafc7c 209-375=18574/167/0/f311df14a706 372-375=448/4/0/fde61e0a1994 379=152/1/0/a30828a307cc
  M217: 61-65=1493/5/0/8c8294bf141b
  T217: 26-29=60610/4/0/9c97e219c7d4
  A217: 26-28=2468/3/0/b546f6688874 43-44=738/2/0/aee18cb510f0 58-59=738/2/0/04188a07a749 73-74=740/2/0/201c783023a3 88-89=740/2/0/f571a30b56e2 103-104=728/2/0/ecbaf4ef2cae 118-119=728/2/0/90328bd19edb 133-134=732/2/0/7e47f6f00182 148-149=732/2/0/68e3f74776a3 51-52=5533/2/0/1abbe58a2f6f 54-61=2746/8/0/6d4aac4ceb52 96-97=5529/2/0/a640987616df 99-106=2735/8/0/9c809a545ede 141-142=5529/2/0/207c8a0083f0 144-151=2757/8/0/1048be5dcf33
  B217: 27-29=2468/3/0/b546f6688874 47=45/1/0/31a2fbb77506 57=50/1/0/4c5b11d70b7c 67=64/1/0/c4faf7baacc6 77=54/1/0/8b41236948e4 87=63/1/0/53fa157c9782 97=63/1/0/3b5ae0363321 107=53/1/0/c970ba3feec3 117=54/1/0/8be1681634c1 88-95=3415/8/0/55e84e83d611 98-105=3403/8/0/9d1c7709ce61 49=362/1/0/4c29db0a09c9 59=387/1/0/1d965e8123b0 69=500/1/0/3ced53e705b8 79=400/1/0/6bc76a732bbe 89=427/1/0/ace2cf286200 99=429/1/0/e7cd98117b5c 109=361/1/0/b9926b82a009 119=348/1/0/a9ee93f7ce24 52=360/1/0/1aaa86b57d28 62=385/1/0/af1817fe535c 72=503/1/0/7e60ff81384f 82=400/1/0/f0c14f9324de 92=423/1/0/4605269bba30 102=423/1/0/585f7529a078 112=361/1/0/63cb95e928ee 122=348/1/0/c292fdd47c6a 55=361/1/0/7f005e16a7fe 65=386/1/0/cda039115ad7 75=500/1/0/049add92b0f1 85=399/1/0/85664e5b54df 95=428/1/0/92223d303990 105=420/1/0/14e08fa4c07c 115=357/1/0/8b0d85987401 125=366/1/0/4c85164f06d0 128=5621/1/0/d22d2b49c019 131=5617/1/0/bbc5426f7249 134=5617/1/0/08f928cc61b5
  D217: 27-32=128477/6/0/7f573cf9149d 32=3023/1/0/8ae9ab5567c8 117=1164/1/0/7bfa733e546e 120-125=23781/6/0/b7aa8adb6a49
  E217: 27-31=98758/5/0/c34a35ab8046 332=296/1/0/68a3c2cb3e3e
  WO: 577-610=6559/34/0/c6043d57407f
  PRO: 22=61/1/0/face5cd8d85d 1-117=10239/117/0/3a38f239f4a8
  CONV: 6=196/1/0/35a326e1d050
  RETRY: 71-76=669/6/0/515496a50341
  COMPACT: 34-59=2560/26/0/21fb344ce1ea
  DEFER: 1-108=9294/108/0/87611ad53e68
  OPT_TIME: 41=42/1/1/cbbe2a0a6613
  PAN_TIME: 79=32/1/1/fbc05cdd7f27
  OPT_LIVE: 41=42/1/1/cbbe2a0a6613
  PAN_LIVE: 79=32/1/1/fbc05cdd7f27
  OPT_HIST: 40=29/1/1/c507a180ec1d
  PAN_HIST: 79=36/1/1/274d8814828a
source_uses:
  F: §2 三体、选项、容器、条件、写值和各终点，215–224 仅注释导航。§5 六个 P2 窗。
  FM: §2 属性定义的 include 导航。
  AT: §2 属性位含义及 ATTR_UNUSED。
  S: §2 模式宏的导入、S_IRWXUGO 和 S_IWUGO。
  SM: §2 按头中宏分支查类型、S_ISDIR 和三组低位。
  TY: §2 umode_t 的声明。
  U: §2 u8 的别名。
  UC: §2 __u8 的基础类型。
  FS: §2 i_mode、i_sb、s_fs_info 字段。
  CALL: §2 有条件到达的根目录调用导航和旧注释。
  E34: §2 旧批引用的注释与活动调用。
  C62: §2 历史任务题界。
  C84: §2 历史任务题界。
  C257: §2 历史任务题界。
  P: §3.1 两静态 word 输出与设置函数的调用、注释导航。
  H: §3.1 两字段声明与 2 字节包装器。
  R: §3.1 厂商与设备 word 各自的 offset。
  C287: §1 首次门顺序，§3 图内旧地址、旧件实际声明与旧合同条件。
  AD216: §1、§3.2 旧外层裁定与 I216 嵌入、索引、R211-02 的原签行和末签。
  K216: §1 上次发令阶段，§3.2 当次检查点与回读时点的区别。
  I215: §3.2 R211-02 首次签闭及具名。
  I216: §3.2 唯一嵌入比对、计数、163 项原签索引和历史闭项。
  I217: §1 顺序与采纳依据，§3 三个原判、§4 167 项账和技术门，末行内签。
  M217: §1 作者实序。
  T217: §3.1 仅交叉导航，不能代替来源表。
  A217: §3.1、3.3 按案原格及 S/X。
  B217: §3.1、3.3 实际有向端点、案属性与 S/X 对象。
  D217: §3.2 review_base 交叉核对，§3.3 旧合同登记、原见证和 §4 技术门初登。
  E217: §3.2 原作者声明及其来源表，保留原字。
  WO: §1、§5 正式执行源和角色。
  PRO: §5 P1–P13，自检、引文与交付。
  CONV: §5 启动原句。
  RETRY: §5 失败回查与交付条款。
  COMPACT: §5 交付、G04 和短通知。
  DEFER: §4 原登记、阻断、权限、证据和重开。
  OPT_TIME: §5 三组分支哨兵，分别从各自提交读取。
  PAN_TIME: §5 各自分支的第二处哨兵。
  OPT_LIVE: §5 三组分支哨兵，分别从各自提交读取。
  PAN_LIVE: §5 各自分支的第二处哨兵。
  OPT_HIST: §5 三组分支哨兵，分别从各自提交读取。
  PAN_HIST: §5 各自分支的第二处哨兵。
  OWNER: §1 本窗授权、当次角色/顺序或原件绑定。以完整对象的固定摘要定位。
  CONT: §1 本窗授权、当次角色/顺序或原件绑定。以完整对象的固定摘要定位。
  ORDER: §1 本窗授权、当次角色/顺序或原件绑定。以完整对象的固定摘要定位。
  ROLES: §1 本窗授权、当次角色/顺序或原件绑定。以完整对象的固定摘要定位。
  RESUME: §1 本窗授权、当次角色/顺序或原件绑定。以完整对象的固定摘要定位。
  REVIEW: §1 本窗授权、当次角色/顺序或原件绑定。以完整对象的固定摘要定位。
  DESIGN: §1 本窗授权、当次角色/顺序或原件绑定。以完整对象的固定摘要定位。
  REL216: §1、§3.2 216 外层采纳发表的真实时点。
  G04216: §1、§3.2 216 发令的后续实际 G04 及其原收据位置。
---

# 288 号合同　FAT 属性、inode 模式与内存属性保存

## 1　授权、前批裁定与生效点

工作令第 30、31 条及 Owner 在 X16 原处的现行决定为执行源。原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48 于上海时间 2026-12-20 02:28:03.631 恢复 216–220，五批和换代节拍沿用轮 01a277b3-3e3d-7212-8fe0-8889d75dea13。项目采用 MA 1.1-r10.359，仅使用现有订阅。MYOS2-A-X16（01a2774a-a608-7312-9911-47c115a34886，gpt-6.3-astra / ultra）唯一协调和发表。本席 MYOS2-LEAD-002-CODEX-DESIGN-218 亲读 28 项规定资料，13 段均已在本人任务逐段确认，末段读至第 28 项 L572。后台认证 UNATTESTED。[工作令第 30、31 条](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L577-L610)

217 作者 MYOS2-LEAD-002-CODEX-EXEC-77（01a28fd0-6d31-7fa1-9d33-2f8b44a87cdf，gpt-6.2-sol / max）于 04:01:03 署六件。exec@aac6ed240413 的唯一父为 d4b4805b5cd6，旧 2626 个非树对象保留，新增 6 件、947590 B。X16 于 04:03:30 完成 G04，原作者于 04:04:28 完成本人 G04，04:05:17 停笔，凭据短摘要 9fa00fe4e1b3。本席对回两套留存的活动 Contents、固定 Contents 和独立 API Blob，每套六件均与该提交字节相同。M/T/A/B/D/E 的版本见表头各自记录。原冻结中的待发表和待采纳保留原时点。[217 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7873814458)

217 具名独审 MYOS2-LEAD-002-CODEX-REVIEW-217（01a28fe9-4cf1-7fc2-8541-2a74bdca7854，gpt-6.2-astra / max）于 09:40:06 签 I217，41584 B、379 LF、SHA-256 短 12 为 e323736c187a。X16 已采纳有界技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。217 每图 64 格、56 实、8 未取、56 次，样本 24/21/3/21。作者与独审 P6 各 6/6/0。R215-04、R216-01、R216-02 由 217 独审签闭，D00-215 和 D00-216 结清。R217-01、R217-02、R217-03 为新开文档问题。

I217 L98 及 M217 L63 留存原次序。作者于 03:39:15.469 发起首次 G00，03:39:48.520 收全首段，03:39:51 得 G00 收据，03:40:36.534 收全末段，03:40:40 确认。首次门的内容证据成立，C287 L360 的先读后取顺序未达。原派单要求先取门，后来的 Continue 仅接续独审。原次序与原收据原样保留。自 218 起按 §5 的先读后取办理。[217 原合同](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md#L360) [217 作者原记](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/MANIFEST.md#L63)

前次发令 C287、AD216、K216 均取 lead@fb4ade2a42e6。I216 内签 03:20:23，X16 外层采纳发表 03:37:50，发令 G04 03:38:34。本合同的当前依据是本次已采纳的 I217。218 受派作者须在同一个实际新 lead 提交重开 C288、AD217、K217，核 I217 整件在 AD217 的唯一嵌入、实际偏移和内签，分别记外层采纳、检查点在发表时的原状态以及真实 G04。新提交、偏移和 G04 由发表后实取。[前次采纳](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md) [前次检查点](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md) [同轮 217 裁定](reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md) [同轮检查点](checkpoints/2026-12-20-pci-header-fields217-reviewed-fat-mode-attrs218.md)

|计数时点|216–220 窗|X16 累计|换代进度|
|---|---|---|---|
|217 裁定、检查点、288 尚待发表回读|1/5|16|16/20|
|X16 实际发表并回读三件|2/5|17|17/20|
|220 裁定、检查点、221 合同发表回读且全席收尾|5/5|20|20/20|

历史 C12=9、C13=1、X14=22、X15=10。218 无五批暂停，作者和独审均未派，首次 G00 未取，结果目录未建。220 收尾后停在 221 作者实派之前，若仍有任务才办理换代。201–300 按五批推进，在 220、240、260、280 的角色收尾与发表回读后按令交接，300 或提前完成全部分析时停止。个人授权按各自新令办理。

## 2　一次普通属性转换从输入到内存写点

本题回答一组工程问题。FAT 属性与目录/文件掩码怎样生成 VFS 模式，哪一条分支决定该模式能否承载只读位，最后哪几位写入私有 inode 的 i_attrs。固定 lead 合同及 exec 结果的三个函数名检索中，34 批 E34 L122、213 引过调用处。62 号讲超级块与 inode 分配，84 号讲簇链和几何，257 号讲短别名校验字节。这里合读同一头文件的三个函数体、一个嵌套调用与两个内存字段。既有调用导航可沿用。[34 批证据](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-lookup-callback-34/evidence.md#L213) [三个函数体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L186-L232)

每案独立起步。给定同一普通 sbi，其 options 为表中 fs_fmask、fs_dmask（unsigned short）、rodir（unsigned 单比特）。inode 的 i_sb 对应此 sbi，vfs_inode 位于同一私有 msdos_inode_info_s。初始 i_mode 为 umode_t 0，i_attrs 为 int 0x22。attrs 是 u8，mode 是 umode_t，在指定头中 typedef 为 unsigned int。仅使用表内低位和给定哨兵，不假定本机编译宽度。F L141–144、174–177 与 FS 的实际字段支持两处容器归属。属性位取 AT L36–41、43–44。类型与写位取 S L12 和 SM L7–13、20–22、28–42 所列宏分支。[FAT 属性](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/msdos_fs.h#L36-L44) [模式与写位](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/stat.h#L7-L42)

|案|attrs（十六进制）|请求 mode（八进制）|fs_fmask（八进制）|fs_dmask（八进制）|rodir|
|---|---|---|---|---|---|
|W01|0x22|0777|0022|0007|0|
|W02|0x23|0777|0022|0007|0|
|W03|0x23|0777|0222|0007|0|
|W04|0x33|0777|0022|0007|0|
|W05|0x33|0777|0022|0007|1|
|W06|0x33|0777|0022|0222|1|
|W07|0x05|0444|0000|0007|0|
|W08|0x05|0444|0222|0007|0|

每案按下列三步核算。写明每个输入的合同物理行和每个活动运算的定义体原行。AT、S、SM 的宏和 FS 的字段分别登记声明或取值用途。

1. 取 fat_make_mode(sbi, attrs, mode)。记录 ATTR_RO、ATTR_DIR、rodir 在实际短路次序中是否被求值、条件真假、清除 S_IWUGO 前后、选中哪一掩码，以及加类型位以后返回的 umode_t。清位支发生与模式数值发生变化分别记。此函数改局部形参。随后由夹具把返回值赋给同一 inode.i_mode，一笔写入。F 的定义体没有这个字段写点。CALL L326 是根目录具体调用的参照，使用固定 ATTR_DIR 和 S_IRWXUGO。CALL L329–337 包含提前返回，L343 是可到达的后续调用。八个案子的通用连接来自此合同。CALL L151–155、167–172、187 与 F L215–224 是注释导航。
2. 给 fat_save_attrs(inode, 同一 attrs)。只在 F L228 发生一次嵌套 fat_mode_can_hold_ro，记录其 int 返回类型、值、实际终点行、是否实际给局部 mask 赋值。S_ISDIR 检查已经写入的 i_mode。目录且 rodir=0 的提前返回、目录其余情况取 fs_dmask、普通文件取 fs_fmask 分开。后两者按相应掩码补值与 S_IWUGO 的交集判定仍可表达的写位。只展示夹具用到的低位与声明的转换，提前返回时记录未产生 mask。把本案 i_mode 的实际写位和掩码允许的写位各列一栏。
3. 按上述返回选择 ATTR_UNUSED 或 ATTR_UNUSED|ATTR_RO，核 ATTR_UNUSED 的全部成分和本案实际留下的位。列每案 i_attrs 写入的对象、int 前值、后值、是否同值，保存函数以 void 到达终点，返回值状态 no_value。明确 ATTR_DIR 的去处、RO 在两种掩码下的去处及保留普通位的来源。W01↔02 只改 RO，W02↔03 改文件掩码，W04↔05 改 rodir，W05↔06 改目录掩码，W07↔08 在请求模式无写位条件下改文件掩码。逐对给出变化和同值的实际字段、分支及写点。覆盖限静态普通值和内存归属，磁盘更新、权限裁决和实际执行归属均在题界以外。

A 图用冻结 YAML 按源码顺序演算。B 图用独立的逐位真值表从所选类型、写位和保留属性还原终点，再以 DOT 的实际有向边表达来源至去处。B 的输入来自同一合同和源码，两图独自算值、独自冻结。B 逐个列所用类型分支、各组低位是否保留。两图都给 make 的输入/输出、夹具赋值、can_hold 的输入/结果、save 的写事件和 void 终点。A 与 B 可用不同数据结构，归一键为（图、案、G），次序用上述三步。F 的布尔求值及具体分支另记，八种边的 takes 仅计表内事件。

|边|有向端点与成立条件|目标和核对口径|
|---|---|---|
|G1|普通文件模式分支 → make_return|F L212 的模式及类型，umode_t|
|G2|目录模式分支 → make_return|F L210 的模式及类型，umode_t|
|G3|目录且 rodir=0 → hold_return|F L193 提前返回 int 0，局部 mask 未赋值|
|G4|已选掩码无可表达写位 → hold_return|F L199 的 int 0，记录掩码来源与其低位交集|
|G5|已选掩码有可表达写位 → hold_return|F L200 的 int 1，记录掩码来源与其低位交集|
|G6|ATTR_UNUSED 投影 → private_i_attrs|F L229 的 int 存入值，附原字节、所用掩码和前值|
|G7|ATTR_UNUSED 加 RO 投影 → private_i_attrs|F L231 的 int 存入值，附同上有值字段|
|G8|make_return → inode_i_mode|本合同场景赋值的 umode_t，附该案行。CALL L326 单列为调用导航|

G1/G2、G3/G4/G5、G6/G7 各择一，G8 每案一次。每图分母是 8 案 × 8 格，64 格中选择 32、未选 32，次数之和 32。E 与 D 的取样均为 W02、W04、W08，每图 24 格、12 选、12 未选、12 次。独审逐格从两图实际字节复核每边各自的案集和次数，不止核总数。每格写源节点、终点、选择理由、0 或 1 次、可得的有类型源值、该边单独产出或未产出的目标、案输入与实现行。场景赋值用合同原行。未选边的目标状态显式写未由此边产出。其他选中边产生的最终字段仍保留在案级记录。数值零、无值返回、未赋值、未选边及同值赋值各有自己的状态。

## 3　三项原签开放文档的增补及独立判闭

三个限定 ID 的前缀都是 CORE-KERNEL-PCI-HEADER-FIELDS-217::。I217 L181、183、185 是首开原笔，对应 L373、374、375。受派作者在 218 的 T、D、E 各按本件用途留下更正，不更改 217 冻结字节。可以由 T 保存明细、D 保存待审项和确定定位、E 独立复开取样或核算。每份有值声明均在本件登实取对象及其行窗，交叉引用标清谁直接取值。两幅 218 业务图仅承载 §2。只由后来的另一位具名独审逐项判闭。[217 作者六件](https://github.com/08822407d/MyOS2/tree/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217) [217 采纳原件](reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md)

### R217-01　逐图拆开活动调用与导航

C287 L334 要求本件有每个实际用途的行窗。A217 的 E5/E6 在 L43–44、58–59、73–74、88–89、103–104、118–119、133–134、148–149。B217 两个实际箭头在 L87、97，各自的案属性在 L88–95、98–105。两图共 8×2×2=32 个消费点，旧 implementation 都把 P L87–91、189–196 连用。A217 L26–28 与 B217 L27–29 在 189–196 这一段仅登记了 P196。欠记的 P189–195 有 239 B、7 LF、6a007a496377，前六行是注释，第七行空白。T217 的来源记在 T 自己的表里。

每图各自据冻结字节给 16 个原键、物理行、旧 implementation、实际方向/端点、源与目标类型和值、takes、题面来源。对 W01–W08，E5 按 P196 的厂商输出槽追至 P89、R115、H512，E6 按设备槽追至 P90、R116、H513。word 包装器 H2804–2805，每次宽 2，两地址分别 0x2c、0x2e。P87–91 是被调函数范围，分开指出每边真正取值行。P189–195 只记为上文导航。可用每图一张案/边索引加本图共用的两个行窗映射，保留各格独立来源，特别保留 W05、W06 中相同的两个数仍占两条输出。独审须从 A 的实际格、B 的实际箭头及属性分别取满 16/16，再核两源表的原缺窗、活动代码与注释职责、所有有值端点和次数。另图或 T 的声明不能代替任一图的 16 处。[PCI 活动调用与导航](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L189-L196)

### R217-02　为旧证据声明逐项给出实际出典

原声明在 E217 L332。E217 L27–31 没有 I216，AD216 的登记仅 L264–265、274–284、288–305、462–477，未覆盖索引中的 L311–461（15161 B、151 LF、e360a8925f36），也未把该声明指向 D217 L32 的 review_base。保留 E217 原件的声明及原来源表，两者只证明作者当时写了什么。

218 E 采用直接复开。① 从具名 I216 的全件原字节与固定 lead@fb4ade2a42e6 的 AD216 全件查出现次数、物理起止、偏移、内签时间/末行、外层采纳和其后实际发令 G04 的各自原件。I216 是 38794 B、385 LF、3a80aea1dbf5，在 AD216 L93–477 完整出现一次，偏移 +92。② I216 L219–381 ↔ AD216 L311–473，分别按原行重取 163 个互异限定 ID 和签署词，保留有序一一对应。③ 用 I216 L212–213 的两行与其外层对应行核 216 作者 89/6/66 共 161、独审 94/3/66 共 163。另核 E217 当时仅为三项作者补正，签闭零项。④ 历史 R211-02 从 I215 L138、378 的本次签闭回到 I216 L196、361 的维持已闭，AD216 L453 是后者的公开嵌入行。分别登记这些签名和归属。D217 L32 若被消费，注明 review_base 的固定有值路径和行，只就所取字段作交叉核对。K216 的待回读原状态与之后 G04 收据分开。

独审从 E218 的声明反查各自的固定源、短摘要和足够的窗口，从 I216/AD216 原字节反向查唯一嵌入和 163 行，重数冻结与审后，核 R211 两个签字时点。218 E 只需留下比对结果、来源、偏移及可展开的行区间，免去逐代复制 163 行全文。[217 旧证据声明](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/evidence.md#L332) [216 公开原签索引](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md#L311-L473)

### R217-03　六份见证区分展示、定位和留在原图中的字段

C287 L330 要求逐样本交代实际展示与省略。D217 L120–122 为 A 的 W02、W05、W08，L123–125 为 B 的同三案。每份 D 见证先核 S 八字段、S/X 的返回、X 状态和选支、八格方向/端点、次数、类型值、原因和目标状态。S_window、X_window 与各格 source 是取回位置。按各自旧原件核实既有 omitted 中所列的逐读、初值/写事件、Xword 及包装器。还须补齐下列差异。S.helper_returns 有 pci_hdr_type、pci_class、pci_cfg_space_size、pci_subsystem_ids 四个有类型条目，其中末项为 void/no_value。X.uses_output_word_for_length 的值是布尔 false。每一格还须给原 implementation。用各图实值或该图固定行、精确键与短摘要交付。保留类型、零和布尔值。

|旧样本|A 取 S、X|A 八格各自的原行|B 取 S、X 的 case 对象|B 八个案属性行|
|---|---|---|---|---|
|W02|51、52|54–61|128|49、59、69、79、89、99、109、119|
|W05|96、97|99–106|131|52、62、72、82、92、102、112、122|
|W08|141、142|144–151|134|55、65、75、85、95、105、115、125|

B 另取实际箭头 L47、57、67、77、87、97、107、117 核方向，不能只读 case 或案属性。逐图逐样本核 6 份见证的 48 格。每格 case_input 在 D 是从冻结图的 input_line 携来。三个地址分别指 C287 L252、255、258，D217 的 C287 登记在 L277–330。把「图里携带的地址」和「218 本件为校验所直接重开的固定合同物理行」分栏，免将 D 旧头补写成曾经读取。独审从六份 D 对各自的两图原行做字段差集，核每项的原值或可唯一取回位置及其归类，特别核 24 个 helper 返回、6 个 false、48 个 implementation、48 个案址以及 B 的方向。独审再回到 U217 初登，文档补正的签闭对技术门无效力。[217 冻结见证](https://github.com/08822407d/MyOS2/blob/aac6ed240413/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml#L117-L125)

## 4　延期账的原签、差量和重开条件

I217 L209–375 是 167 个不同限定 ID 的签署索引。按原物理次序保留 94 个维持已闭和 3 个本次签闭，3 个本批新增开放文档，66 个维持技术待证和 1 个本批新增技术待证。217 初入 94/3/66=163，作者冻结 94/3/67=164，具名审后 97/3/67=167。D00 是开放文档子项合计。218 D 以 AD217 实际提交/Blob、I217 的原字节/内签和有序原行构成一份可展开的基础，另存三个本次待审补正和新登记的差量。复开时既能还原每个 ID 的原签、原时点和首登，又能区分本轮变化。旧账、祖先的来源表和原事件只以固定行键定位，原证不足时只重开该项需要的原物。[217 原签](reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md)

67 项技术待证分别保留原权属、证据、阻断、重开条件、显式空值、布尔、缺键和同级见证。I217 L193、209–375 是索引，D217 L32 的 review_base 是另一路定位。U217-01 在 D217 L117 首登、L120–125 有同级见证，I217 L187、372 承继。U217 须经 Owner 另授观察范围，具同构建、配置、翻译单元、实际装入、同设备和 bus/devfn、同一设置或独立查询入口及调用、对应 offset/width 的可信输出和返回码、八字段前后值、时间顺序和实际函数返回，才由另一实例按有证范围重开。旧技术门各依自身原件。§3 三项在作者冻结时的状态均为待独审。

本合同为新题预留一个 MyOS2:218:U218-01，TECHNICAL_DEFERRED / needs_evidence，由将来实派作者首次登记。阻断某次真实调用的模式及 i_attrs 写入归属，允许有界普通值继续。门内分别填授权、证据、阻断和重开条件。重开须经 Owner 另授指定观察范围，具同一构建、配置、翻译单元、实际生效的函数或内联调用点、同一超级块和 options、同 inode 与其私有对象、输入属性/请求模式、i_mode 与 i_attrs 前后、嵌套调用的实际次序/返回分支、mode 返回与 save 的 void 终点等可信同实例资料，由另一实例按有证范围判定。D218 对已冻结 A、B 分别取 W02、W04、W08。六份各有三步的实际重要字段及八格，列清直接展示、仅给行键和留在图里的字段组，保留未产生或同值的状态。若作者按本合同冻结，预期 97/3/68=168，作者签闭零项。此处签署的是设计。

## 5　六件、固定引文和发表门

结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/。作者六件逐一登记本件实际消费的固定路径、版本、Blob、物理行段、含原行尾的字节/LF/短摘要、用途与声明位置。共同元数据含 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、inputs_read、status、open_questions，另列真实实例、可见档位、认证和阶段。每件从其正文反查来源表再回原行，活动定义、声明/宏、夹具、历史原签和导航各自标清用途。公共件只写仓库相对路径和短摘要。

|文件|必交的内容及读回方法|
|---|---|
|MANIFEST.md|逐项列六件、实际读渠道、G00、身份、P1–P13、旧树和本批新增规模、源限定、费用及读回状态。每个数从冻结成品重新求和。|
|kernel-fat-mode-attrs.md|三个函数、一个场景赋值、八案、五对控制及两种推导。按 §3 给对应消费行、旧原字和更正。|
|facts-and-boundaries.yaml|A 从有类型输入正推，写函数边界、逐案输入/状态/返回、八类边、每格计量及全组和样本汇总。|
|kernel-fat-mode-attrs-paths.dot|B 从位表独立推导，真实有向箭头和带引号的属性可按文本解析。登记每条实际起讫、每案每边的属性及三步的终点。|
|deferred-findings.yaml|167 个原签行的基础和当批差量。三个待独审补正、各自原件及判闭门。新技术门和六份本题见证按真实展示、定位及省略分开。|
|evidence.md|六个定义体断言、两张冻结图的各自短 Blob/摘要及实取行。W02、W04、W08 两路各 24 格直接重取，附三项原件补正核对。|

A、B 独立冻结之后，D、T、E、M 按真实消费关系填写引用。每处引用本件实取的成品行，避免自引用摘要或 D↔E 循环。从冻结 A 的结构和 B 的 DOT 原文分别解析实/未取/次、案级全部字段、分组与取样，复算各处最终展示的数字、布尔与状态。复查 T、M、D、E 的每一处汇总和实际提取行。旧项目硬件、内存、外设的真实状态均不成为本题输入。

P2 正式断言仅在 E，用以下六个定义体内的 1–5 行原窗，按实际 TAB、空格和 LF 复核。函数首行、宏声明、调用处及注释皆可作相应来源。计划 M/T/A/B/D/E 的正式条数为 0/0/0/0/0/6。P6 分别记 verified_claims、quotes_reconfirmed、downgraded_to_inferred，作者和独审独立核，不符原字或超出断言范围的按规降级。本合同自身为 0/0/0。[任务协议](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

|定义符号|F 的原行|B / LF / TAB / SHA-256 短 12|限定事实|
|---|---|---|---|
|fat_make_mode|[L206–207](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L206-L207)|92 / 2 / 5 / bf46bcf5f176|条件成立时清除模式参数中的三组写位。|
|fat_make_mode|[L209–212](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L209-L212)|137 / 4 / 10 / e719347f848b|按属性选择目录/普通文件的掩码和类型后返回。|
|fat_mode_can_hold_ro|[L191–194](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L191-L194)|108 / 4 / 12 / ad867a40d3ad|在目录分支内，rodir 为零即提前返回 int 0。rodir 为一时取目录掩码的补值。|
|fat_mode_can_hold_ro|[L195–196](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L195-L196)|43 / 2 / 5 / 39e3aa7fcbd3|else 分支把文件掩码的补值存入局部 mask。|
|fat_mode_can_hold_ro|[L198–200](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L198-L200)|50 / 3 / 7 / f1a883776d84|已得掩码按三组写位的交集选择 int 零或一。|
|fat_save_attrs|[L228–231](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L228-L231)|154 / 4 / 10 / 5cfebeb9bc6d|嵌套返回决定 i_attrs 唯一一次写入采用的掩码。|

P1 逐件扫描连续四十位十六进制、私人绝对路径与敏感材料。P3 查完整 ref 与提交对象。refs/remotes/origin/time 为 a039d9803ade，现场 direct refs/remotes/origin/master 为 265f8a5a04cd，历史源 refs/heads/master 为 e8e60cd19540。time 与现场 master 分别重开 options_flags.cmake L41 和 panic.c L79，两处 Blob 依次 6019436417ad、2e9d5b195559。历史配对是 L40、L79 及 69f129d529fe、a66882bf491d。PR base 元数据 de3bb1df906a 另列。启动原句按 CONV L6，P2 标题按 PRO L22。P4 将否定与配置主张限于实际固定行，P5 外部来源回到原件，P7 缺证入 open_questions，P8 保全旧树仅加六件。P9 写本地复验矩阵与各项实测/待测，P10 交文档，P11 首波为导航，P12 列旧范围、新增量与未核值，P13 实署并据实记录用量。阶段 2 仅限固定源码文本、原字节和有类型普通值。项目程序/脚本、编译预处理、链接、Graphviz、QEMU、实机、真实 I/O 与安全测试均不在授权范围。本地完整 P9 与项目运行均为 NOT_RUN。

218 的顺序是 X16 先发表并回读同轮三件，另作实际派单。实派作者本人先读完现行 28 项、确认末段，再读完同一实际发表提交的 C288、AD217、K217 并核 I217 原件。两项阅读均完成后才亲取本人首次 G00。记录原生读取和首次门的实际先后，压缩后先只读恢复、单独返回再续。G00 核 lead/exec/time/direct master 的完整 refs 与提交、历史配对、干净工作树、目标路径确未建立、无写锁与在途写，原 PR16/17 的 head/base/open/草稿与两 PR 的 issue comments、inline comments、reviews 均到空页。核所有实际历史正项在指定原评各唯一，应缺项及本次作者交付记号零次。

G01–G03 由实派作者完成六件和自检，本人停在交回。X16 是唯一远端发表者，按 expected-head、force=false 在原 PR/分支保全旧树，记录实际父和唯一新增六 Blob。X16 与原作者分别亲取 G04，对照作者冻结原件、固定及活动 Contents、独立 API Blob 和提交对象。每个 encoding=none 的 Contents 按该通道自己的 ref 再取 raw。两 PR 讨论各类至空页，回执唯一、正负标记逐项复核，维持旧树路径/模式/类型/Blob。作者签 STOP_WRITING 后才另派独审。独审重开六件和各自来源，从成品重算 §2–4，分开签技术与文档。技术上限 PASS_BOUNDED_SOURCE_MODEL，文档未过判据为 RETURN_DOCUMENTATION，其余静态门通过而完整本地 P9 未跑时正式上限 PASS_PENDING_LOCAL。198 号要求将批次、固定提交、六件、PR 回执和待审项留在原仓与原评，短通知按实际渠道和权限办理。[短通知规定](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md#L34-L59)

受派者须完整读取 63 号，实际 write_retry_log 按其字段记录。合同沿用其原文。

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

[63 号原条款](https://github.com/08822407d/MyOS2/blob/fb4ade2a42e6/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

本人原生用量样本截至 2026-12-20T01:56:38.284Z。累计输入 4899231，其中缓存 4556389，输出 34362，总量 4933593 token。可见单次输入最大 245629，记录的模型窗口 258400。实际驻留峰值、父子去重和计费未测。

设计署名　MYOS2-LEAD-002-CODEX-DESIGN-218　01a2911c-8217-7c52-9ff3-4d550a4b96cf　gpt-6.2-astra / max　UNATTESTED　2026-12-20T09:56:57+08:00（上海）。
