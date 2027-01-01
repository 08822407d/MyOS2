---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-FLUSH-CAPABILITY-193
role: author
product: evidence.md
record_type: exact_windows_graph_readback_and_link_recount
evidence_class: 固定源码字节、双图冻结成品、旧正文逐链接重数
authored_by: MYOS2-LEAD-002-CODEX-EXEC-53
author_task_id: 01a26f88-aeea-7cc2-85c2-c59ab2e87268
produced_by: gpt-6.2-sol
client_model: gpt-6.2-sol
client_reasoning_effort: max
model_per_owner: gpt-6.2-sol / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
status: final
open_questions:
- R192-01 与 R192-02 均已补正，交回时保持 OPEN，等待具名独审。
- MyOS2:193:U193-01 仍需与固定源对应的装入对象及同一设备的配置原字和标志证据。
inputs_read:
- facts-and-boundaries.yaml
- kernel-ata-flush-capability-paths.dot
- mykernel/include/linux/drivers/ata.h
- mykernel/drivers/ata/libata-core.c
- agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md
- mykernel/include/linux/drivers/libata.h
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_programs_and_scripts: NOT_RUN
preprocess: NOT_RUN
build: NOT_RUN
link: NOT_RUN
graphviz: NOT_RUN
vm: NOT_RUN
real_io: NOT_RUN
security_tests: NOT_RUN
graph_versions:
  YAML:
    path: facts-and-boundaries.yaml
    version_scope: SAME_BATCH_FROZEN_BYTES
    git_blob_short12: 435bfd9e7c58
    sha256_short12: 9d5997176a29
    bytes: 43818
    evidence_keys_lines:
    - 467
    - 474
    evidence_keys:
      source: FY
      lines:
      - 467
      - 474
      data: YAML 图的证据键定义
      url: facts-and-boundaries.yaml#L467-L474
    nodes_lines:
    - 481
    - 488
    nodes:
      source: FY
      lines:
      - 481
      - 488
      data: YAML 图的节点字段与八节点
      url: facts-and-boundaries.yaml#L481-L488
    edges_lines:
    - 490
    - 496
    edges:
      source: FY
      lines:
      - 490
      - 496
      data: YAML 图的七边及有序案序和证据键序
      url: facts-and-boundaries.yaml#L490-L496
  DOT:
    path: kernel-ata-flush-capability-paths.dot
    version_scope: SAME_BATCH_FROZEN_BYTES
    git_blob_short12: f9958b8068c4
    sha256_short12: 081def53daa8
    bytes: 10808
    evidence_keys_lines:
    - 94
    - 101
    evidence_keys:
      source: DOT
      lines:
      - 94
      - 101
      data: DOT 图的证据键定义
      url: kernel-ata-flush-capability-paths.dot#L94-L101
    nodes_lines:
    - 104
    - 111
    nodes:
      source: DOT
      lines:
      - 104
      - 111
      data: DOT 图的节点字段与八节点
      url: kernel-ata-flush-capability-paths.dot#L104-L111
    edges_lines:
    - 114
    - 120
    edges:
      source: DOT
      lines:
      - 114
      - 120
      data: DOT 图的七边及有序案序和证据键序
      url: kernel-ata-flush-capability-paths.dot#L114-L120
link_recount_tool:
  library: markdown-it-py
  version: 3.0.0
  mode: CommonMark
R192_02:
  method: markdown-it-py 3.0.0 / CommonMark; link_open; 按实际出现；正文从头闭合分隔标记下一物理行到末行。
  source_report:
    sha256_short12: cfa956678f68
    lines:
    - 6201
    - 6205
  figures:
    M:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md
      commit_short12: 5d728b2a17cd
      git_blob_short12: 5df7b98e8c1b
      sha256_short12: 7e82662d73d7
      bytes: 59579
      body_lines:
      - 1409
      - 1482
      old_reported: 83
      observed: 83
    T:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md
      commit_short12: 5d728b2a17cd
      git_blob_short12: a55c1942af6d
      sha256_short12: 992a0aa670fa
      bytes: 32369
      body_lines:
      - 616
      - 682
      old_reported: 67
      observed: 67
    E:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md
      commit_short12: 5d728b2a17cd
      git_blob_short12: 7c2c7fc9216d
      sha256_short12: f5d1535990e5
      bytes: 80650
      body_lines:
      - 1355
      - 1540
      old_reported: 159
      observed: 160
  legacy_recount:
  - 83
  - 67
  - 159
  legacy_L1498_positions:
  - 1
  - 3
  three_in_order:
  - https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L198
  - https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117
  - https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L938
  third_written_target: facts-and-boundaries.yaml#L938
  first_scope_line: 198
  source_line: 1498
  source_line_sha256_short12: cf07ed227050
  middle_key_lines:
  - 558
  - 563
  middle_use: L110 声明四个形参。L112 由 dev 取 ap，L113 取 ap->qcmd[ATA_TAG_INTERNAL]。L115–116 设置 qc->ap、qc->dev，L117 进入 ata_qc_reinit。
  middle_bytes: 215
  middle_sha256_short12: c6c7af698d54
input_versions:
  FY:
    path: "facts-and-boundaries.yaml"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "435bfd9e7c58"
    sha256_short12: "9d5997176a29"
    bytes: 43818
    source_identity_lines: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    uses:
    - {"source": "FY", "lines": [467, 474], "data": "YAML 图的证据键定义", "url": "facts-and-boundaries.yaml#L467-L474"}
    - {"source": "FY", "lines": [481, 488], "data": "YAML 图的节点字段与八节点", "url": "facts-and-boundaries.yaml#L481-L488"}
    - {"source": "FY", "lines": [490, 496], "data": "YAML 图的七边及有序案序和证据键序", "url": "facts-and-boundaries.yaml#L490-L496"}
    - {"source": "FY", "lines": [493, 493], "data": "YAML 的 cfg.below_threshold", "url": "facts-and-boundaries.yaml#L493"}
    - {"source": "FY", "lines": [496, 496], "data": "YAML 的 cfg.ext_set", "url": "facts-and-boundaries.yaml#L496"}
  DOT:
    path: "kernel-ata-flush-capability-paths.dot"
    version_scope: "SAME_BATCH_FROZEN_BYTES"
    git_blob_short12: "f9958b8068c4"
    sha256_short12: "081def53daa8"
    bytes: 10808
    source_identity_lines: [3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18]
    uses:
    - {"source": "DOT", "lines": [94, 101], "data": "DOT 图的证据键定义", "url": "kernel-ata-flush-capability-paths.dot#L94-L101"}
    - {"source": "DOT", "lines": [104, 111], "data": "DOT 图的节点字段与八节点", "url": "kernel-ata-flush-capability-paths.dot#L104-L111"}
    - {"source": "DOT", "lines": [114, 120], "data": "DOT 图的七边及有序案序和证据键序", "url": "kernel-ata-flush-capability-paths.dot#L114-L120"}
    - {"source": "DOT", "lines": [117, 117], "data": "DOT 的 cfg.below_threshold", "url": "kernel-ata-flush-capability-paths.dot#L117"}
    - {"source": "DOT", "lines": [120, 120], "data": "DOT 的 cfg.ext_set", "url": "kernel-ata-flush-capability-paths.dot#L120"}
  A:
    path: "mykernel/include/linux/drivers/ata.h"
    commit_short12: "a039d9803ade"
    git_blob_short12: "3914125da6b4"
    sha256_short12: "5a395f378934"
    bytes: 35708
    source_identity_lines: [1, 3, 4, 5]
    symbol: "ata_id_* 静态内联定义、ATA_ID 枚举和取字宏"
    uses:
    - {"source": "A", "lines": [613, 617], "data": "ata_id_has_flush 的定义定位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L613-L617"}
    - {"source": "A", "lines": [614, 616], "data": "ata_id_has_flush 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L614-L616"}
    - {"source": "A", "lines": [619, 625], "data": "ata_id_flush_enabled 的定义定位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L619-L625"}
    - {"source": "A", "lines": [620, 624], "data": "ata_id_flush_enabled 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620-L624"}
    - {"source": "A", "lines": [627, 631], "data": "ata_id_has_flush_ext 的定义定位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L627-L631"}
    - {"source": "A", "lines": [628, 630], "data": "ata_id_has_flush_ext 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L628-L630"}
    - {"source": "A", "lines": [633, 643], "data": "ata_id_flush_ext_enabled 的定义定位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L633-L643"}
    - {"source": "A", "lines": [634, 637], "data": "ata_id_flush_ext_enabled 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L634-L637"}
    - {"source": "A", "lines": [642, 642], "data": "ata_id_flush_ext_enabled 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L642"}
    - {"source": "A", "lines": [686, 692], "data": "ata_id_has_lba48 的定义定位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L686-L692"}
    - {"source": "A", "lines": [687, 691], "data": "ata_id_has_lba48 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691"}
    - {"source": "A", "lines": [628, 630], "data": "E03　ata_id_has_flush_ext。W83 的 15∶14 不为 01 时返回假。通过后以 W83 位 13 的掩码值为末行返回表达式。", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L628-L630"}
  C:
    path: "mykernel/drivers/ata/libata-core.c"
    commit_short12: "a039d9803ade"
    git_blob_short12: "7a887ba536b6"
    sha256_short12: "024bf7b1c0ed"
    bytes: 14040
    source_identity_lines: [1, 3, 5, 6]
    symbol: "ata_id_n_sectors、ata_dev_configure、ata_dev_config_lba、myos_ata_exec_internal"
    uses:
    - {"source": "C", "lines": [148, 178], "data": "ata_dev_config_lba 的定义定位", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L148-L178"}
    - {"source": "C", "lines": [155, 159], "data": "ata_dev_config_lba 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L155-L159"}
    - {"source": "C", "lines": [160, 162], "data": "ata_dev_config_lba 原字节窗", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162"}
    - {"source": "C", "lines": [160, 162], "data": "E08　ata_dev_config_lba。先比较逻辑扇区数与 2²⁸，达到阈值才求扩展支持，两个条件为真才置扩展刷新位。", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162"}
    - {"source": "C", "lines": [66, 73], "data": "CAPACITY　LBA 下按 LBA48 条件选 W100–W103 或 W60–W61 容量路径", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73"}
    - {"source": "C", "lines": [110, 117], "data": "固定 core L110–117 中的 `ap->qcmd[ATA_TAG_INTERNAL]` 和重置入口", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117"}
  I:
    path: "agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md"
    commit_short12: "6187c9b07a86"
    git_blob_short12: "3f9a4b965f09"
    sha256_short12: "225b855c0fbb"
    bytes: 57863
    source_identity_lines: [2, 4, 7, 8, 12, 13, 14]
    uses:
    - {"source": "I", "lines": [581, 592], "data": "INPUT　十案 W83、W86、W87、V 和列头", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L581-L592"}
    - {"source": "I", "lines": [563, 573], "data": "263 的版本、正文边界和判闭条件", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L563-L573"}
  H:
    path: "mykernel/include/linux/drivers/libata.h"
    commit_short12: "a039d9803ade"
    git_blob_short12: "5dc4e0c52afc"
    sha256_short12: "6f97920a0ea2"
    bytes: 72567
    source_identity_lines: [1, 2, 3, 4]
    symbol: "ATA_DFLAG 枚举、ata_dev_s 及既有注释"
    uses:
    - {"source": "H", "lines": [84, 94], "data": "FLAGS　LBA 位 0、LBA48 位 1、FLUSH_EXT 位 4 以及低 12 配置位的掩码", "url": "https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94"}
  R:
    path: "agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md"
    commit_short12: "6187c9b07a86"
    git_blob_short12: "a2be7b9cf7eb"
    sha256_short12: "a64aa6298d20"
    bytes: 34246
    source_identity_lines: [2, 5, 54, 55, 57, 94, 95, 96, 99, 100]
    uses:
    - {"source": "R", "lines": [279, 281], "data": "192 独审对旧自检及末件漏项的退回", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L279-L281"}
    - {"source": "R", "lines": [281, 281], "data": "192 独审给出的判闭条件", "url": "https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L281"}
  M:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "5df7b98e8c1b"
    sha256_short12: "7e82662d73d7"
    bytes: 59579
    source_identity_lines: [2, 4, 7, 8, 9, 12, 16]
    uses:
    - {"source": "M", "lines": [1409, 1482], "data": "MANIFEST.md 的完整正文", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1409-L1482"}
  T:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "a55c1942af6d"
    sha256_short12: "992a0aa670fa"
    bytes: 32369
    source_identity_lines: [2, 4, 7, 8, 9, 12, 16]
    uses:
    - {"source": "T", "lines": [616, 682], "data": "kernel-ata-taskfile-address.md 的完整正文", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L616-L682"}
  E:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "7c2c7fc9216d"
    sha256_short12: "f5d1535990e5"
    bytes: 80650
    source_identity_lines: [2, 4, 7, 8, 9, 12, 16]
    uses:
    - {"source": "E", "lines": [1355, 1540], "data": "evidence.md 的完整正文", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1355-L1540"}
    - {"source": "E", "lines": [1498, 1498], "data": "原证据三链接行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1498"}
    - {"source": "E", "lines": [558, 563], "data": "旧证据的中间项元数据原行", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L558-L563"}
  Y191:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml"
    commit_short12: "bca848e9ff22"
    git_blob_short12: "fb89d8504415"
    sha256_short12: "0675824dbef9"
    bytes: 112623
    source_identity_lines: [1, 7, 8, 9, 10]
    uses:
    - {"source": "Y191", "lines": [198, 198], "data": "191 事实 L198 原用途和范围", "url": "https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L198"}
  Y:
    path: "agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml"
    commit_short12: "5d728b2a17cd"
    git_blob_short12: "80fd805da469"
    sha256_short12: "51c0c356e0ed"
    bytes: 87001
    source_identity_lines: [1, 3, 6, 7, 8, 11, 15]
    uses:
    - {"source": "Y", "lines": [938, 938], "data": "192 事实 L938 补正项", "url": "https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L938"}
---

# ATA 刷新能力的证据

## 八个正式短窗

### E01

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_flush]
```c
		if ((id[ATA_ID_COMMAND_SET_2] & 0xC000) != 0x4000)
			return false;
		return id[ATA_ID_COMMAND_SET_2] & (1 << 12);
```

W83 的 15∶14 不为 01 时返回假。通过后以 W83 位 12 的掩码值为末行返回表达式。 字节／TAB／LF 为 117/7/3，SHA-256 短 12 为 `b5a6bcf22e3c`。[ata_id_has_flush 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L614-L616)

### E02

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_flush_enabled]
```c
		if (ata_id_has_flush(id) == 0)
			return false;
		if ((id[ATA_ID_CSF_DEFAULT] & 0xC000) != 0x4000)
			return false;
		return id[ATA_ID_CFS_ENABLE_2] & (1 << 12);
```

先查普通刷新支持。普通支持为真后查 W87 的 15∶14，通过后以 W86 位 12 的掩码值为末行返回表达式。 字节／TAB／LF 为 164/12/5，SHA-256 短 12 为 `b041152122c8`。[ata_id_flush_enabled 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L620-L624)

### E03

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_flush_ext]
```c
		if ((id[ATA_ID_COMMAND_SET_2] & 0xC000) != 0x4000)
			return false;
		return id[ATA_ID_COMMAND_SET_2] & (1 << 13);
```

W83 的 15∶14 不为 01 时返回假。通过后以 W83 位 13 的掩码值为末行返回表达式。 字节／TAB／LF 为 117/7/3，SHA-256 短 12 为 `249a193a4c8c`。[ata_id_has_flush_ext 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L628-L630)

### E04

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_flush_ext_enabled]
```c
		if (ata_id_has_flush_ext(id) == 0)
			return false;
		if ((id[ATA_ID_CSF_DEFAULT] & 0xC000) != 0x4000)
			return false;
```

扩展支持为假即返回。其为真时检验 W87 高两位，模式不为 01 即返回假。 字节／TAB／LF 为 122/10/4，SHA-256 短 12 为 `734f10bf65c4`。[ata_id_flush_ext_enabled 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L634-L637)

### E05

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_flush_ext_enabled]
```c
		return (id[ATA_ID_CFS_ENABLE_2] & 0x2400) == 0x2400;
```

末行同时要求 W86 的位 13 与位 10 为 1，末行返回掩码比较的结果。 字节／TAB／LF 为 55/2/1，SHA-256 短 12 为 `b781636b00fd`。[ata_id_flush_ext_enabled 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L642)

### E06

[VERIFIED mykernel/include/linux/drivers/ata.h::ata_id_has_lba48]
```c
		if ((id[ATA_ID_COMMAND_SET_2] & 0xC000) != 0x4000)
			return false;
		if (!ata_id_u64(id, ATA_ID_LBA_CAPACITY_2))
			return false;
		return id[ATA_ID_COMMAND_SET_2] & (1 << 10);
```

依次检查 W83 高两位、从容量字聚合的非零值、W83 位 10。前两项任一失败即返回假。 字节／TAB／LF 为 180/12/5，SHA-256 短 12 为 `2ba78aa07c7d`。[ata_id_has_lba48 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L687-L691)

### E07

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_dev_config_lba]
```c
	dev->flags |= ATA_DFLAG_LBA;

	if (ata_id_has_lba48(id)) {
		lba_desc = "LBA48";
		dev->flags |= ATA_DFLAG_LBA48;
```

函数先置 LBA 位，LBA48 判据为真时再置 LBA48 位。 字节／TAB／LF 为 115/6/5，SHA-256 短 12 为 `4ed67a9959a7`。[ata_dev_config_lba 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L155-L159)

### E08

[VERIFIED mykernel/drivers/ata/libata-core.c::ata_dev_config_lba]
```c
		if (dev->n_sectors >= (1UL << 28) &&
			ata_id_has_flush_ext(id))
			dev->flags |= ATA_DFLAG_FLUSH_EXT;
```

先比较逻辑扇区数与 2²⁸，达到阈值才求扩展支持，两个条件为真才置扩展刷新位。 字节／TAB／LF 为 106/8/3，SHA-256 短 12 为 `f4cf48ad9cca`。[ata_dev_config_lba 原字节窗](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162)

## 配置图逐边取数

| 冻结图 | Git Blob 短 12 | SHA-256 短 12 | 字节 | 取数位置 |
| --- | --- | --- | ---: | --- |
| YAML | `435bfd9e7c58` | `9d5997176a29` | 43818 | [YAML 图的证据键定义](facts-and-boundaries.yaml#L467-L474) · [YAML 图的节点字段与八节点](facts-and-boundaries.yaml#L481-L488) · [YAML 图的七边及有序案序和证据键序](facts-and-boundaries.yaml#L490-L496) |
| DOT | `f9958b8068c4` | `081def53daa8` | 10808 | [DOT 图的证据键定义](kernel-ata-flush-capability-paths.dot#L94-L101) · [DOT 图的节点字段与八节点](kernel-ata-flush-capability-paths.dot#L104-L111) · [DOT 图的七边及有序案序和证据键序](kernel-ata-flush-capability-paths.dot#L114-L120) |

### 两条样例边

- `cfg.below_threshold`　`drivers.ata.flush_threshold` → `drivers.ata.flush_threshold_false`。种类 `model_leaf`。条件为 n_sectors < 268435456。threshold_test 为 false，cfg_ext_support_test 为 SKIPPED，flags_after 为 3003。有序案集 F06。[YAML 的 cfg.below_threshold](facts-and-boundaries.yaml#L493) · [DOT 的 cfg.below_threshold](kernel-ata-flush-capability-paths.dot#L117)
  证据键依次为 [INPUT　十案 W83、W86、W87、V 和列头](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L581-L592) · [E08　ata_dev_config_lba。先比较逻辑扇区数与 2²⁸，达到阈值才求扩展支持，两个条件为真才置扩展刷新位。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162) · [CAPACITY　LBA 下按 LBA48 条件选 W100–W103 或 W60–W61 容量路径](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L66-L73) · [FLAGS　LBA 位 0、LBA48 位 1、FLUSH_EXT 位 4 以及低 12 配置位的掩码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94)。
- `cfg.ext_set`　`drivers.ata.flush_ext_support` → `drivers.ata.flush_ext_set`。种类 `source_assignment_and_model_leaf`。条件为 ata_id_has_flush_ext(id) 为真。cfg_ext_support_test 为 true，flags |= 0x0010，flags_after 为 3013。有序案集 F03, F04, F05, F07, F08。[YAML 的 cfg.ext_set](facts-and-boundaries.yaml#L496) · [DOT 的 cfg.ext_set](kernel-ata-flush-capability-paths.dot#L120)
  证据键依次为 [INPUT　十案 W83、W86、W87、V 和列头](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L581-L592) · [E08　ata_dev_config_lba。先比较逻辑扇区数与 2²⁸，达到阈值才求扩展支持，两个条件为真才置扩展刷新位。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L160-L162) · [E03　ata_id_has_flush_ext。W83 的 15∶14 不为 01 时返回假。通过后以 W83 位 13 的掩码值为末行返回表达式。](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L628-L630) · [FLAGS　LBA 位 0、LBA48 位 1、FLUSH_EXT 位 4 以及低 12 配置位的掩码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L84-L94)。

## R192-02　三件原正文的链接复算

用 markdown-it-py 3.0.0 的 CommonMark 模式解析原字节。正文从 YAML 元数据闭合分隔标记后一物理行到末行，逐个数解析得到的 `link_open`。重复目标按出现次数计，同一行中的多个目标分别计。旧作者冻结自检 SHA-256 短 12 为 `cfa956678f68`，L6201–6205 登记 83、67、159。[263 的版本、正文边界和判闭条件](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/263-kernel-ata-flush-capability-contract.md#L563-L573) · [192 独审对旧自检及末件漏项的退回](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L279-L281)

| 固定原件与正文 | 版本短 12 | Git Blob 短 12 | SHA-256 短 12 | 正文物理行 | 原报 | 重数 |
| --- | --- | --- | --- | --- | ---: | ---: |
| [MANIFEST.md 的完整正文](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/MANIFEST.md#L1409-L1482) | `5d728b2a17cd` | `5df7b98e8c1b` | `7e82662d73d7` | 1409–1482 | 83 | 83 |
| [kernel-ata-taskfile-address.md 的完整正文](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/kernel-ata-taskfile-address.md#L616-L682) | `5d728b2a17cd` | `a55c1942af6d` | `992a0aa670fa` | 616–682 | 67 | 67 |
| [evidence.md 的完整正文](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1355-L1540) | `5d728b2a17cd` | `7c2c7fc9216d` | `f5d1535990e5` | 1355–1540 | 159 | 160 |

### 原证据 L1498 中的三个目标

这一行的中间链接标签含 `ap->qcmd[ATA_TAG_INTERNAL]`。按旧作者的方括号匹配式复算仅得到首项和末项。三个目标有序列在下方。末项原写相对路径 `facts-and-boundaries.yaml#L938`，按 192 证据件所在目录解析。[原证据三链接行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L1498)

1. [191 事实 L198 原用途和范围](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L198)
2. [固定 core L110–117 中的 `ap->qcmd[ATA_TAG_INTERNAL]` 和重置入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117)
3. [192 事实 L938 补正项](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/facts-and-boundaries.yaml#L938)

中间目标原窗为 215 字节，SHA-256 短 12 为 `c6c7af698d54`。旧元数据登记来源键 `C`，行段 110–117，目标为同一 core 链接。用途登记为“L110 声明四个形参。L112 由 dev 取 ap，L113 取 ap->qcmd[ATA_TAG_INTERNAL]。L115–116 设置 qc->ap、qc->dev，L117 进入 ata_qc_reinit。” [旧证据的中间项元数据原行](https://github.com/08822407d/MyOS2/blob/5d728b2a17cd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/evidence.md#L558-L563)

```c
unsigned myos_ata_exec_internal(ata_dev_s *dev, ata_tf_s *tf, void *buf ,size_t len)
{
	ata_port_s *ap = dev->ap;
	ata_q_cmd_s *qc = &(ap->qcmd[ATA_TAG_INTERNAL]);

	qc->ap = ap;
	qc->dev = dev;
	ata_qc_reinit(qc);
```

R192-02 已补，状态为 `OPEN`，等待具名独审。[192 独审给出的判闭条件](https://github.com/08822407d/MyOS2/blob/6187c9b07a86/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-TASKFILE-ADDRESS-192-review.md#L281)
