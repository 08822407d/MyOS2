---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250
batch: 250
record_type: pcie_sriov_vf_geometry_manifest
evidence_class: 固定源码、普通给值及具名原件
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-28'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_short12: f21383539878
exec_parent_short12: bd9bffee224a
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/320-kernel-pcie-sriov-vf-geometry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-28-pcie-resizable-bar-sizes249-reviewed-pcie-sriov-vf-geometry250.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- kernel-pcie-sriov-vf-geometry.md
- facts-and-boundaries.yaml
- kernel-pcie-sriov-vf-geometry-paths.dot
- deferred-findings.yaml
- evidence.md
status: final
phase: 2
open_questions:
- R249-01 补正及 D00-249 的一员集合各待独立复核和具名裁定。
- 实际 PF/VF 归属、配置字段采用、启用、枚举及页映射仍须有另授权原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-110
author_task_id: 01a2ba21-d988-7300-a515-9cca04aa7079
turn_id: 01a2ba21-e1d0-7582-bf0f-d994efa536c0
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-28T09:26:07.428908+08:00'
P13:
  native:
    ordinal: 871
    physical: 872
    utc: '2026-12-28T01:26:01.848Z'
    sha256_short12: 14c871b950ca
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 208726
  - 207129
  - 0
  - 529
  - 49
  - 209255
  total:
  - 24504044
  - 23842138
  - 0
  - 80542
  - 12624
  - 24584586
  peak_input: 444762
  peak_native:
    ordinal: 408
    physical: 409
    utc: '2026-12-28T01:09:57.643Z'
    sha256_short12: 87a76ea09002
  context_window: 475000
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
read_channel: mixed
read_channel_scope: 首 G00 取只读远端回执，结论按提交用 Git 原字复取。
branch_canary_quotes:
  mykernel/scripts/options_flags.cmake: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  mykernel/debug/panic.c: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
startup_three_exact:
  conventions.md:
    path: agent-workspace/conventions.md
    version: f21383539878
    blob: ca21465d1319
    five:
    - 6041
    - 63
    - 0
    - 0
    - 78cf52c177ed
    last:
      lines:
      - 63
      - 63
      five:
      - 122
      - 1
      - 0
      - 0
      - 7165fbc7a47e
    window:
      lines:
      - 6
      - 6
      five:
      - 196
      - 1
      - 0
      - 0
      - 35a326e1d050
    body: '2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

      '
  00-gpt-task-protocol-v2.md:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    version: f21383539878
    blob: ebb0e304cf48
    five:
    - 10239
    - 117
    - 0
    - 0
    - 3a38f239f4a8
    last:
      lines:
      - 117
      - 117
      five:
      - 286
      - 1
      - 0
      - 0
      - 5c6189c05607
    window:
      lines:
      - 22
      - 22
      five:
      - 61
      - 1
      - 0
      - 0
      - face5cd8d85d
    display_segments:
    - '## P2 · 引文锚定（每条 ['
    - 'VERIFIED] 的最低要求）

      '
    inverse: 按序零分隔相接，保留末换行
  63-github-write-retry-and-readback.md:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    version: f21383539878
    blob: 2dd70d822b3b
    five:
    - 6281
    - 79
    - 0
    - 0
    - a60f26834a71
    last:
      lines:
      - 79
      - 79
      five:
      - 163
      - 1
      - 0
      - 0
      - 616473049f0d
    window:
      lines:
      - 74
      - 74
      five:
      - 289
      - 1
      - 0
      - 0
      - 5b7332ae86e9
    body: '“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

      '
branch_probe_details:
  options:
    by_version:
      a039d9803ade:
        path: mykernel/scripts/options_flags.cmake
        version: a039d9803ade
        blob: 6019436417ad
        five:
        - 2658
        - 84
        - 0
        - 87
        - 67d64e8ae02f
        last:
          lines:
          - 85
          - 85
          five:
          - 1
          - 0
          - 0
          - 0
          - ba5ec51d07a4
        body: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
        window:
          lines:
          - 41
          - 41
          five:
          - 42
          - 1
          - 0
          - 1
          - cbbe2a0a6613
      265f8a5a04cd:
        path: mykernel/scripts/options_flags.cmake
        version: 265f8a5a04cd
        blob: 6019436417ad
        five:
        - 2658
        - 84
        - 0
        - 87
        - 67d64e8ae02f
        last:
          lines:
          - 85
          - 85
          five:
          - 1
          - 0
          - 0
          - 0
          - ba5ec51d07a4
        body: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
        window:
          lines:
          - 41
          - 41
          five:
          - 42
          - 1
          - 0
          - 1
          - cbbe2a0a6613
      e8e60cd19540:
        path: mykernel/scripts/options_flags.cmake
        version: e8e60cd19540
        blob: 69f129d529fe
        five:
        - 2546
        - 78
        - 0
        - 83
        - fb42dce04a4a
        last:
          lines:
          - 79
          - 79
          five:
          - 1
          - 0
          - 0
          - 0
          - ba5ec51d07a4
        body: "\t-m64 -mcmodel=large -fPIE \\\n"
        window:
          lines:
          - 40
          - 40
          five:
          - 29
          - 1
          - 0
          - 1
          - c507a180ec1d
    cross_count:
    - 1
    - 1
    - 0
    - 0
  panic:
    by_version:
      a039d9803ade:
        path: mykernel/debug/panic.c
        version: a039d9803ade
        blob: 2e9d5b195559
        five:
        - 6472
        - 213
        - 0
        - 210
        - 08104a5fa836
        last:
          lines:
          - 214
          - 214
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        body: "\tthis_cpu = smp_processor_id();\n"
        window:
          lines:
          - 79
          - 79
          five:
          - 32
          - 1
          - 0
          - 1
          - fbc05cdd7f27
      265f8a5a04cd:
        path: mykernel/debug/panic.c
        version: 265f8a5a04cd
        blob: 2e9d5b195559
        five:
        - 6472
        - 213
        - 0
        - 210
        - 08104a5fa836
        last:
          lines:
          - 214
          - 214
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        body: "\tthis_cpu = smp_processor_id();\n"
        window:
          lines:
          - 79
          - 79
          five:
          - 32
          - 1
          - 0
          - 1
          - fbc05cdd7f27
      e8e60cd19540:
        path: mykernel/debug/panic.c
        version: e8e60cd19540
        blob: a66882bf491d
        five:
        - 6476
        - 213
        - 0
        - 210
        - 45f2862ffa29
        last:
          lines:
          - 214
          - 214
          five:
          - 1
          - 0
          - 0
          - 0
          - d10b36aa74a5
        body: "\tthis_cpu = raw_smp_processor_id();\n"
        window:
          lines:
          - 79
          - 79
          five:
          - 36
          - 1
          - 0
          - 1
          - 274d8814828a
    cross_count:
    - 1
    - 1
    - 0
    - 0
options_assignment_context:
  path: mykernel/scripts/options_flags.cmake
  version: a039d9803ade
  blob: 6019436417ad
  five:
  - 2658
  - 84
  - 0
  - 87
  - 67d64e8ae02f
  last:
    lines:
    - 85
    - 85
    five:
    - 1
    - 0
    - 0
    - 0
    - ba5ec51d07a4
  body: 'set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${UNUSED_MACRO} \

    '
  window:
    lines:
    - 58
    - 58
    five:
    - 54
    - 1
    - 0
    - 0
    - d37df831f070
source_refs:
  time:
  - refs/remotes/origin/time
  - a039d9803ade
  master:
  - refs/remotes/origin/master
  - 265f8a5a04cd
  lead:
  - refs/remotes/origin/agent/MYOS2-LEAD-002
  - f21383539878
  exec:
  - refs/remotes/origin/claude/dazzling-cori-q0dnyt
  - bd9bffee224a
source_version_survey:
  a039d9803ade:
    paths:
      mykernel/include/uapi/asm-generic/pci_regs.h:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: a039d9803ade
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
      mykernel/include/linux/device/pci.h:
        path: mykernel/include/linux/device/pci.h
        version: a039d9803ade
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
    hits:
      mykernel/include/linux/device/pci.h:
        '249':
        - 2773fb02ce1c
        - commentary
        '251':
        - 5ba63dc2cea0
        - commentary
        '864':
        - d50e8dc16ffb
        - commentary
        '2455':
        - dbba78f13711
        - commentary
        '2456':
        - 90748ac60ed1
        - commentary
        '2478':
        - b2cca2423b69
        - commentary
        '2482':
        - 381938366d6a
        - commentary
      mykernel/include/uapi/asm-generic/pci_regs.h:
        '704':
        - efa5b88867b2
        - definition
        '705':
        - 8cda69b75d62
        - definition
        '706':
        - 68b5e0b14bcd
        - definition
        '723':
        - 932d064c26ef
        - definition
        '944':
        - 6af679f53c74
        - definition
        '945':
        - d554c83dd9e1
        - definition
        '948':
        - 95635bd17cab
        - definition
        '949':
        - a21ee28c06fe
        - definition
        '952':
        - 121674dde0e9
        - definition
        '953':
        - 9438c3992ec7
        - definition
        '954':
        - d42ad54566f2
        - definition
        '956':
        - ecfb073c9c9e
        - definition
        '957':
        - 8ebfbc3c2b39
        - definition
        '958':
        - 233872b04d65
        - definition
        '959':
        - 4d94ed42c8a4
        - definition
        '960':
        - 7e9e8dd4fbc4
        - definition
    counts:
    - 2
    - 23
    - 16
    - 7
  265f8a5a04cd:
    paths:
      mykernel/include/uapi/asm-generic/pci_regs.h:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: 265f8a5a04cd
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
      mykernel/include/linux/device/pci.h:
        path: mykernel/include/linux/device/pci.h
        version: 265f8a5a04cd
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
    hits:
      mykernel/include/linux/device/pci.h:
        '249':
        - 2773fb02ce1c
        - commentary
        '251':
        - 5ba63dc2cea0
        - commentary
        '864':
        - d50e8dc16ffb
        - commentary
        '2455':
        - dbba78f13711
        - commentary
        '2456':
        - 90748ac60ed1
        - commentary
        '2478':
        - b2cca2423b69
        - commentary
        '2482':
        - 381938366d6a
        - commentary
      mykernel/include/uapi/asm-generic/pci_regs.h:
        '704':
        - efa5b88867b2
        - definition
        '705':
        - 8cda69b75d62
        - definition
        '706':
        - 68b5e0b14bcd
        - definition
        '723':
        - 932d064c26ef
        - definition
        '944':
        - 6af679f53c74
        - definition
        '945':
        - d554c83dd9e1
        - definition
        '948':
        - 95635bd17cab
        - definition
        '949':
        - a21ee28c06fe
        - definition
        '952':
        - 121674dde0e9
        - definition
        '953':
        - 9438c3992ec7
        - definition
        '954':
        - d42ad54566f2
        - definition
        '956':
        - ecfb073c9c9e
        - definition
        '957':
        - 8ebfbc3c2b39
        - definition
        '958':
        - 233872b04d65
        - definition
        '959':
        - 4d94ed42c8a4
        - definition
        '960':
        - 7e9e8dd4fbc4
        - definition
    counts:
    - 2
    - 23
    - 16
    - 7
  e8e60cd19540:
    paths:
      mykernel/include/uapi/asm-generic/pci_regs.h:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        version: e8e60cd19540
        blob: c94ea649681d
        five:
        - 61841
        - 1136
        - 0
        - 2973
        - 2b63a298f700
        last:
          lines:
          - 1136
          - 1136
          five:
          - 30
          - 1
          - 0
          - 0
          - 2b3286fedfc7
      mykernel/include/linux/device/pci.h:
        path: mykernel/include/linux/device/pci.h
        version: e8e60cd19540
        blob: ea7f708f9879
        five:
        - 105777
        - 2815
        - 0
        - 5672
        - 775cc51862f7
        last:
          lines:
          - 2815
          - 2815
          five:
          - 25
          - 1
          - 0
          - 0
          - 7ca1a1370ee2
    hits:
      mykernel/include/linux/device/pci.h:
        '249':
        - 2773fb02ce1c
        - commentary
        '251':
        - 5ba63dc2cea0
        - commentary
        '864':
        - d50e8dc16ffb
        - commentary
        '2455':
        - dbba78f13711
        - commentary
        '2456':
        - 90748ac60ed1
        - commentary
        '2478':
        - b2cca2423b69
        - commentary
        '2482':
        - 381938366d6a
        - commentary
      mykernel/include/uapi/asm-generic/pci_regs.h:
        '704':
        - efa5b88867b2
        - definition
        '705':
        - 8cda69b75d62
        - definition
        '706':
        - 68b5e0b14bcd
        - definition
        '723':
        - 932d064c26ef
        - definition
        '944':
        - 6af679f53c74
        - definition
        '945':
        - d554c83dd9e1
        - definition
        '948':
        - 95635bd17cab
        - definition
        '949':
        - a21ee28c06fe
        - definition
        '952':
        - 121674dde0e9
        - definition
        '953':
        - 9438c3992ec7
        - definition
        '954':
        - d42ad54566f2
        - definition
        '956':
        - ecfb073c9c9e
        - definition
        '957':
        - 8ebfbc3c2b39
        - definition
        '958':
        - 233872b04d65
        - definition
        '959':
        - 4d94ed42c8a4
        - definition
        '960':
        - 7e9e8dd4fbc4
        - definition
    counts:
    - 2
    - 23
    - 16
    - 7
symbols_referenced:
- PCI_EXT_CAP_ID
- PCI_EXT_CAP_VER
- PCI_EXT_CAP_NEXT
- PCI_EXT_CAP_ID_SRIOV
- PCI_SRIOV_CTRL
- PCI_SRIOV_CTRL_VFE
- PCI_SRIOV_CTRL_MSE
- PCI_SRIOV_CTRL_ARI
- PCI_SRIOV_INITIAL_VF
- PCI_SRIOV_TOTAL_VF
- PCI_SRIOV_NUM_VF
- PCI_SRIOV_VF_OFFSET
- PCI_SRIOV_VF_STRIDE
- PCI_SRIOV_VF_DID
- PCI_SRIOV_SUP_PGSIZE
- PCI_SRIOV_SYS_PGSIZE
ordinary_symbols_referenced:
- PCI_DEVID
- PCI_BUS_NUM
- pci_iov_virtfn_bus
- pci_iov_virtfn_devfn
the_traditional_id_location:
  path: mykernel/include/uapi/asm-generic/pci_regs.h
  version: a039d9803ade
  blob: c94ea649681d
  five:
  - 61841
  - 1136
  - 0
  - 2973
  - 2b63a298f700
  last:
    lines:
    - 1136
    - 1136
    five:
    - 30
    - 1
    - 0
    - 0
    - 2b3286fedfc7
  body: "\t#define  PCI_CAP_ID_EXP\t\t0x10\t/* PCI Express */\n"
  purpose: 传统能力 ID 文字定位，扩展头证据见 Q04
  window:
    lines:
    - 225
    - 225
    five:
    - 49
    - 1
    - 0
    - 4
    - 95506c036354
self_check:
  verified_claims: 16
  quotes_reconfirmed: 16
  downgraded_to_inferred: 0
P6_count_by_file:
  MANIFEST.md: 0
  kernel-pcie-sriov-vf-geometry.md: 0
  facts-and-boundaries.yaml: 0
  kernel-pcie-sriov-vf-geometry-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 16
ordinary_windows: 2
historical_p6:
  247_author:
  - 29
  - 29
  - 0
  247_review_history:
  - 29
  - 28
  - 1
  247_ratified_subset:
  - 28
  - 28
  - 0
  248_final:
  - 36
  - 36
  - 0
  248_ordinary: 1
  249_final:
  - 22
  - 22
  - 0
  249_ordinary: 2
history_counts:
  editions: 375
  windows: 18354
  old_graphs: 56
  old_graph_counts:
  - 8502
  - 5112
  - 3390
  - 5256
  old_graph_sample_counts:
  - 2238
  - 1462
  - 776
  - 1538
  signed_sample_count: 70
  sample_cells: 6510
  comparative_cells:
  - 128
  - 504
  - 448
  - 504
  - 432
  history_periods: 34
  old_book_count:
  - 143
  - 1
  - 99
  - 243
  docs_first_public: 138
  docs_first_named_245_247: 5
  docs_first_named_249: 1
  first_review_files: 63
  original_signature_counts:
    historical_fields: 450
    header: 160
    signature: 121
  checked_prior_evidence_refs: 8364
earlier_special_recheck:
  R245_01: 258820
  R245_02: 12
  R246_01: 25
  R247_01:
    D:
    - 29
    - 33
    - 414
    - 53
    E:
    - 29
    - 33
    - 414
    - 53
  original_return:
    short12: a415f6191907
    return:
      ordinal: 864
      physical: 865
      utc: '2026-12-28T01:25:48.101Z'
      sha256_short12: 17d066176403
measured_graphs:
  A:
  - 216
  - 161
  - 55
  - 161
  B:
  - 216
  - 161
  - 55
  - 161
  all:
  - 432
  - 322
  - 110
  - 322
  sample_each:
  - 48
  - 35
  - 13
  - 35
  sample_both:
  - 96
  - 70
  - 26
  - 70
  edge_nonnull_each:
  - 17
  - 16
  - 15
  - 15
  - 13
  - 14
  - 15
  - 9
  - 6
  - 14
  - 14
  - 13
independently_acquired_samples:
  COMPARE:
    short12: 05a247cb5171
    return:
      ordinal: 271
      physical: 272
      utc: '2026-12-28T01:00:36.838Z'
      sha256_short12: 31aded6ebff1
    counts:
    - 432
    - 322
    - 110
    - 322
    at: '2026-12-28T09:00:36.820214+08:00'
  FIRST:
    short12: 52bdbc7f9329
    return:
      ordinal: 317
      physical: 318
      utc: '2026-12-28T01:03:18.185Z'
      sha256_short12: 73a7855cd026
    counts:
    - 96
    - 70
    - 26
    - 70
    at: '2026-12-28T09:03:18.171641+08:00'
  D:
    short12: 26126b1bbb44
    return:
      ordinal: 727
      physical: 728
      utc: '2026-12-28T01:23:10.840Z'
      sha256_short12: 66bac9b46117
    counts:
    - 96
    - 70
    - 26
    - 70
    at: '2026-12-28T09:23:10.828373+08:00'
  T:
    short12: f8219376b847
    return:
      ordinal: 763
      physical: 764
      utc: '2026-12-28T01:23:40.245Z'
      sha256_short12: 01e043e94324
    counts:
    - 96
    - 70
    - 26
    - 70
    at: '2026-12-28T09:23:40.230187+08:00'
  E:
    short12: e0ace9b88709
    return:
      ordinal: 796
      physical: 797
      utc: '2026-12-28T01:24:07.213Z'
      sha256_short12: 9d81da38a6a5
    counts:
    - 96
    - 70
    - 26
    - 70
    at: '2026-12-28T09:24:05.850497+08:00'
  M:
    short12: 30d318b531e9
    return:
      ordinal: 823
      physical: 824
      utc: '2026-12-28T01:24:28.443Z'
      sha256_short12: 04bfb64a4164
    counts:
    - 96
    - 70
    - 26
    - 70
    at: '2026-12-28T09:24:28.430212+08:00'
sample_cell_total: 912
technical_gate_comparison:
  distinct: 81
  partial: 18
  equivalent: 0
  new: MyOS2:250:U250-01
documentary_status:
  R249-01: OPEN_PENDING_INDEPENDENT
  D00-249:
    R249-01: false
known_variation: R249-01 二十处补正及另十六处已取上游输入均逐笔著录，待独审。
historical_book:
  248_author:
  - 142
  - 1
  - 98
  - 241
  248_review:
  - 142
  - 1
  - 98
  - 241
  249_author:
  - 142
  - 1
  - 99
  - 242
  249_review:
  - 143
  - 1
  - 99
  - 243
  250_author:
  - 143
  - 1
  - 100
  - 244
  250_review: PENDING_INDEPENDENT
reading:
  count: 28
  segments:
  - segment: 1
    by_entry:
    - - 0
      - 1
      - 294
    return_record:
      ordinal: 31
      physical: 32
      utc: '2026-12-28T00:52:07.674Z'
      sha256_short12: a5d772e3cc38
    confirmed_at: '2026-12-28T08:52:10+08:00'
    tail:
      entry: 0
      line: 294
      tail: ''
  - segment: 2
    by_entry:
    - - 0
      - 295
      - 466
    return_record:
      ordinal: 36
      physical: 37
      utc: '2026-12-28T00:52:10.988Z'
      sha256_short12: b45e24f8803d
    confirmed_at: '2026-12-28T08:52:15+08:00'
    tail:
      entry: 0
      line: 466
      tail: ''
  - segment: 3
    by_entry:
    - - 0
      - 467
      - 610
    - - 1
      - 1
      - 7
    return_record:
      ordinal: 41
      physical: 42
      utc: '2026-12-28T00:52:15.028Z'
      sha256_short12: d5f96489769c
    confirmed_at: '2026-12-28T08:52:18+08:00'
    tail:
      entry: 1
      line: 7
      tail: 'created_by: claude-fable-5（Mnemosyne 主导会话，代 Owner 搭建）'
  - segment: 4
    by_entry:
    - - 1
      - 8
      - 52
    - - 2
      - 1
      - 63
    - - 3
      - 1
      - 117
    - - 4
      - 1
      - 108
    - - 5
      - 1
      - 5
    return_record:
      ordinal: 46
      physical: 47
      utc: '2026-12-28T00:52:18.414Z'
      sha256_short12: 1d20cd0bf91b
    confirmed_at: '2026-12-28T08:52:21+08:00'
    tail:
      entry: 5
      line: 5
      tail: 'conversation_display_name: "MYOS2-A-C03 内核分析主线续建"'
  - segment: 5
    by_entry:
    - - 5
      - 6
      - 41
    - - 6
      - 1
      - 45
    - - 7
      - 1
      - 79
    - - 8
      - 1
      - 68
    - - 9
      - 1
      - 58
    - - 10
      - 1
      - 65
    - - 11
      - 1
      - 14
    return_record:
      ordinal: 51
      physical: 52
      utc: '2026-12-28T00:52:21.830Z'
      sha256_short12: 989e8f6a588a
    confirmed_at: '2026-12-28T08:52:25+08:00'
    tail:
      entry: 11
      line: 14
      tail: 'scope: MYOS2-LEAD-002当前及后继主线验收与设计对话；模型分工适用于本轨道后续执行发令'
  - segment: 6
    by_entry:
    - - 11
      - 15
      - 68
    - - 12
      - 1
      - 140
    - - 13
      - 1
      - 59
    - - 14
      - 1
      - 43
    return_record:
      ordinal: 56
      physical: 57
      utc: '2026-12-28T00:52:25.159Z'
      sha256_short12: 8dbb039538d6
    confirmed_at: '2026-12-28T08:52:28+08:00'
    tail:
      entry: 14
      line: 43
      tail: behind0、三新增：独审、209合同、检查点，592新增行、零删除。PR16/17顶部导航确已指向该回执。
  - segment: 7
    by_entry:
    - - 14
      - 44
      - 67
    - - 15
      - 1
      - 122
    - - 16
      - 1
      - 17
    - - 17
      - 1
      - 26
    return_record:
      ordinal: 61
      physical: 62
      utc: '2026-12-28T00:52:29.129Z'
      sha256_short12: 3006ec34fa0c
    confirmed_at: '2026-12-28T08:52:34+08:00'
    tail:
      entry: 17
      line: 26
      tail: ''
  - segment: 8
    by_entry:
    - - 17
      - 27
      - 35
    - - 18
      - 1
      - 33
    - - 19
      - 1
      - 49
    - - 20
      - 1
      - 86
    return_record:
      ordinal: 66
      physical: 67
      utc: '2026-12-28T00:52:34.582Z'
      sha256_short12: 6d1c9ce4269c
    confirmed_at: '2026-12-28T08:52:40+08:00'
    tail:
      entry: 20
      line: 86
      tail: '- 产品事实带核实日期；登记里没有的事实，引用时带日期和出处，拿不准标"可能过时"（规范包第 11 条）。'
  - segment: 9
    by_entry:
    - - 20
      - 87
      - 94
    - - 21
      - 1
      - 44
    - - 22
      - 1
      - 86
    - - 23
      - 186
      - 205
    - - 24
      - 445
      - 586
    return_record:
      ordinal: 75
      physical: 76
      utc: '2026-12-28T00:52:40.631Z'
      sha256_short12: 2099a8ed5488
    confirmed_at: '2026-12-28T08:52:44+08:00'
    tail:
      entry: 24
      line: 586
      tail: dex、Claude Code 会话一律），默认按 §7.1 命名；不再区分“研究运行”与“普通对话/会话”。
  - segment: 10
    by_entry:
    - - 24
      - 587
      - 595
    - - 25
      - 1
      - 19
    - - 26
      - 1
      - 94
    - - 27
      - 1
      - 140
    return_record:
      ordinal: 80
      physical: 81
      utc: '2026-12-28T00:52:44.193Z'
      sha256_short12: 34d673c46a68
    confirmed_at: '2026-12-28T08:52:47+08:00'
    tail:
      entry: 27
      line: 140
      tail: ''
  - segment: 11
    by_entry:
    - - 27
      - 141
      - 289
    return_record:
      ordinal: 85
      physical: 86
      utc: '2026-12-28T00:52:47.505Z'
      sha256_short12: f0911689a0e1
    confirmed_at: '2026-12-28T08:52:50+08:00'
    tail:
      entry: 27
      line: 289
      tail: ''
  - segment: 12
    by_entry:
    - - 27
      - 290
      - 438
    return_record:
      ordinal: 90
      physical: 91
      utc: '2026-12-28T00:52:50.794Z'
      sha256_short12: 4b558a240528
    confirmed_at: '2026-12-28T08:52:54+08:00'
    tail:
      entry: 27
      line: 438
      tail: 的⑥允许在回复中要描述这些时括号中说明模型版本，但这个具体的版本只是说明用，不能作为模型版本强制性检查用；"。
  - segment: 13
    by_entry:
    - - 27
      - 439
      - 572
    return_record:
      ordinal: 95
      physical: 96
      utc: '2026-12-28T00:52:54.225Z'
      sha256_short12: 9c7846cef0b3
    confirmed_at: '2026-12-28T08:52:57+08:00'
    tail:
      entry: 27
      line: 572
      tail: '---'
  entries:
  - entry: 0
    range:
    - 1
    - 610
    short12: 199d80aca4e3
  - entry: 1
    range:
    - 1
    - 52
    short12: 3eacc59b473a
  - entry: 2
    range:
    - 1
    - 63
    short12: 78cf52c177ed
  - entry: 3
    range:
    - 1
    - 117
    short12: 3a38f239f4a8
  - entry: 4
    range:
    - 1
    - 108
    short12: 87611ad53e68
  - entry: 5
    range:
    - 1
    - 41
    short12: 9fbdaf9a174b
  - entry: 6
    range:
    - 1
    - 45
    short12: 3c4665950f27
  - entry: 7
    range:
    - 1
    - 79
    short12: a60f26834a71
  - entry: 8
    range:
    - 1
    - 68
    short12: 4170527390d2
  - entry: 9
    range:
    - 1
    - 58
    short12: e2f8e1ad062d
  - entry: 10
    range:
    - 1
    - 65
    short12: 256e51a561a5
  - entry: 11
    range:
    - 1
    - 68
    short12: 94610f2cbccc
  - entry: 12
    range:
    - 1
    - 140
    short12: b48ecd092860
  - entry: 13
    range:
    - 1
    - 59
    short12: 078c013e797e
  - entry: 14
    range:
    - 1
    - 67
    short12: 15df133f06ce
  - entry: 15
    range:
    - 1
    - 122
    short12: 5663f6a293fe
  - entry: 16
    range:
    - 1
    - 17
    short12: 747381e11a89
  - entry: 17
    range:
    - 1
    - 35
    short12: d93ef66c34dc
  - entry: 18
    range:
    - 1
    - 33
    short12: 2895ff5b585b
  - entry: 19
    range:
    - 1
    - 49
    short12: b6f90a7ded46
  - entry: 20
    range:
    - 1
    - 94
    short12: d028276fd654
  - entry: 21
    range:
    - 1
    - 44
    short12: 6470d9888f7e
  - entry: 22
    range:
    - 1
    - 86
    short12: 27c9c8ae49f3
  - entry: 23
    range:
    - 186
    - 205
    short12: 6565dda20b88
  - entry: 24
    range:
    - 445
    - 595
    short12: 44623fc0b5cd
  - entry: 25
    range:
    - 1
    - 19
    short12: 2022395d8ee4
  - entry: 26
    range:
    - 1
    - 94
    short12: 8a04c2610fe0
  - entry: 27
    range:
    - 1
    - 572
    short12: c875594cc212
  reading_ledger_short12: 5955a46f68f7
  completed:
    ordinal: 100
    physical: 101
    utc: '2026-12-28T00:52:57.418Z'
    sha256_short12: f606e27dc305
  official:
    C320:
      path: agent-workspace/lead/MYOS2-LEAD-002/320-kernel-pcie-sriov-vf-geometry-contract.md
      version: f21383539878
      blob: 8ad4ead72e32
      five:
      - 45439
      - 369
      - 0
      - 89
      - eb392cc5c594
      last:
        lines:
        - 369
        - 369
        five:
        - 389
        - 1
        - 0
        - 0
        - b5587c6b4126
      direct_parts:
      - window:
          lines:
          - 1
          - 369
          five:
          - 45439
          - 369
          - 0
          - 89
          - eb392cc5c594
        native:
        - ordinal: 114
          physical: 115
          utc: '2026-12-28T00:53:16.592Z'
          sha256_short12: 34883db904ea
    AD249:
      path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
      version: f21383539878
      blob: cea3062261ef
      five:
      - 254624
      - 612
      - 0
      - 0
      - 401ea0101c1a
      last:
        lines:
        - 612
        - 612
        five:
        - 266
        - 1
        - 0
        - 0
        - 46d7c09b0754
      direct_parts:
      - window:
          lines:
          - 1
          - 302
          five:
          - 24954
          - 302
          - 0
          - 0
          - 9f9addd89b5d
        native:
        - ordinal: 128
          physical: 129
          utc: '2026-12-28T00:53:38.630Z'
          sha256_short12: 1296bd402830
      - window:
          lines:
          - 303
          - 369
          five:
          - 24411
          - 67
          - 0
          - 0
          - 01e625ab9129
        native:
        - ordinal: 133
          physical: 134
          utc: '2026-12-28T00:53:43.140Z'
          sha256_short12: 2da9bd974723
      - window:
          lines:
          - 370
          - 401
          five:
          - 24738
          - 32
          - 0
          - 0
          - fe78e84c2a9b
        native:
        - ordinal: 138
          physical: 139
          utc: '2026-12-28T00:53:47.941Z'
          sha256_short12: 0465c236a417
      - window:
          lines:
          - 402
          - 429
          five:
          - 24316
          - 28
          - 0
          - 0
          - dac3faaaec14
        native:
        - ordinal: 143
          physical: 144
          utc: '2026-12-28T00:53:52.564Z'
          sha256_short12: 7b4085b259aa
      - window:
          lines:
          - 430
          - 453
          five:
          - 24256
          - 24
          - 0
          - 0
          - 929ee1efbebf
        native:
        - ordinal: 148
          physical: 149
          utc: '2026-12-28T00:53:57.455Z'
          sha256_short12: 4a96c6a9f472
      - window:
          lines:
          - 454
          - 478
          five:
          - 24420
          - 25
          - 0
          - 0
          - e59d9fd86d98
        native:
        - ordinal: 153
          physical: 154
          utc: '2026-12-28T00:54:02.494Z'
          sha256_short12: 59d54bdbb94f
      - window:
          lines:
          - 479
          - 507
          five:
          - 24984
          - 29
          - 0
          - 0
          - 3a02b1895c31
        native:
        - ordinal: 158
          physical: 159
          utc: '2026-12-28T00:54:07.098Z'
          sha256_short12: 2407d55d21f4
      - window:
          lines:
          - 508
          - 534
          five:
          - 24456
          - 27
          - 0
          - 0
          - fbebd555f544
        native:
        - ordinal: 163
          physical: 164
          utc: '2026-12-28T00:54:11.850Z'
          sha256_short12: 42547a51490c
      - window:
          lines:
          - 535
          - 560
          five:
          - 24650
          - 26
          - 0
          - 0
          - 95ff6e9b02c0
        native:
        - ordinal: 168
          physical: 169
          utc: '2026-12-28T00:54:16.420Z'
          sha256_short12: 2f3d2e3ece2a
      - window:
          lines:
          - 561
          - 584
          five:
          - 24485
          - 24
          - 0
          - 0
          - cf34c4b97dc1
        native:
        - ordinal: 173
          physical: 174
          utc: '2026-12-28T00:54:21.126Z'
          sha256_short12: bb596f89aca3
      - window:
          lines:
          - 585
          - 612
          five:
          - 8954
          - 28
          - 0
          - 0
          - b1bb5c756c5b
        native:
        - ordinal: 178
          physical: 179
          utc: '2026-12-28T00:54:27.265Z'
          sha256_short12: 6e2cf9ecf474
    K249:
      path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-28-pcie-resizable-bar-sizes249-reviewed-pcie-sriov-vf-geometry250.md
      version: f21383539878
      blob: db94d2a24559
      five:
      - 14095
      - 199
      - 0
      - 0
      - e4ddacb104e9
      last:
        lines:
        - 199
        - 199
        five:
        - 93
        - 1
        - 0
        - 0
        - 417afb6f5fbb
      direct_parts:
      - window:
          lines:
          - 1
          - 199
          five:
          - 14095
          - 199
          - 0
          - 0
          - e4ddacb104e9
        native:
        - ordinal: 178
          physical: 179
          utc: '2026-12-28T00:54:27.265Z'
          sha256_short12: 6e2cf9ecf474
    I249:
      container: AD249
      outer:
        lines:
        - 86
        - 612
        five:
        - 250212
        - 527
        - 0
        - 0
        - d107cb277c82
      blob: 3754b5c9bbdf
      five:
      - 250212
      - 527
      - 0
      - 0
      - d107cb277c82
      last:
        lines:
        - 527
        - 527
        five:
        - 266
        - 1
        - 0
        - 0
        - 46d7c09b0754
  G00:
    at: '2026-12-28T08:55:27+08:00'
    result: PASS
    native:
      ordinal: 209
      physical: 210
      utc: '2026-12-28T00:55:27.234Z'
      sha256_short12: 18c0a32e584d
    prs:
      '16':
        head: f21383539878
        base_metadata: de3bb1df906a
        body_utf16_length: 65532
        body_fingerprint: 3c8e3dd980873053
        pages:
          issue-comments:
          - 87
          - 0
          inline-comments:
          - 0
          reviews:
          - 1
          - 0
        counts:
          issue-comments: 87
          inline-comments: 0
          reviews: 1
        fourfield_fingerprint: 3d3a8c3ba3223b3d
      '17':
        head: bd9bffee224a
        base_metadata: de3bb1df906a
        body_utf16_length: 65507
        body_fingerprint: e242a2cbaab799f2
        pages:
          issue-comments:
          - 100
          - 100
          - 100
          - 100
          - 100
          - 1
          - 0
          inline-comments:
          - 0
          reviews:
          - 30
          - 0
        counts:
          issue-comments: 501
          inline-comments: 0
          reviews: 30
        fourfield_fingerprint: 43c7df0fd09c5d86
    markers:
    - 895
    - 3266
    empty_target: true
    publisher_lock_free: true
  owner_order: 01a2b5da-6da0-7641-858a-1e63906db850
  owner_continuation: 01a2ba09-1141-7460-97c5-10ec59e03fc6
manifest_final_five_external: 作者交回前重开原件并记录实际五数与末行
author_frozen_prior_five_bytes: 7048372
M_preflight:
  short12: e6fe825f23fa
  return:
    ordinal: 831
    physical: 832
    utc: '2026-12-28T01:24:43.693Z'
    sha256_short12: 913dc783a878
---

# 第 250 批交付清单

本批按同一 PF 的配置给值核算 VF 数量、候选路由号、DID 和页选择。A 以整字位操作与整数算式独立求值，B 以小端重组、进位和逐步倍增核对应范围。四数依次表示格、有值、缺席、结果事件。两图各 216/161/55/161，合计 432/322/110/322。四案每图 48/35/13/35，合计 96/70/26/70。

| 文件 | Blob | 字节／LF／CR／TAB／短签 | 末行短签 | 引文标签 |
| --- | --- | --- | --- | ---: |
| MANIFEST.md | 交回自检实取 | 交回自检实取 | 交回自检实取 | 0 |
| kernel-pcie-sriov-vf-geometry.md | 97266aafb9ea | 29803/542/0/0/30be28b0b81d | 8b6b3e460ffe | 0 |
| facts-and-boundaries.yaml | 8a2ac7ab3805 | 441264/715/0/0/c8a55ee8bb93 | 9d9bf7704cf8 | 0 |
| kernel-pcie-sriov-vf-geometry-paths.dot | 9bb4cda5aae6 | 524537/708/0/0/6c9a78018336 | 412ca345ccf7 | 0 |
| deferred-findings.yaml | a4894c368943 | 4863308/2609/0/0/ed62a2b04864 | 68da07de9fbe | 0 |
| evidence.md | 6c980701b741 | 1189460/1913/0/54/acf0f2cba228 | 0523478554b7 | 16 |

六件目标位于 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/`。单件署名、计量、实取窗口和用处见下。M 的实际内容、末行和签名由交回自检独立重开。

~~~yaml
previous_five_final_bytes:
  "T": {"name":"kernel-pcie-sriov-vf-geometry.md","blob":"97266aafb9ea","five":[29803,542,0,0,"30be28b0b81d"],"last":{"lines":[542,542],"five":[80,1,0,0,"8b6b3e460ffe"]},"intake":{"physical":{"lines":[376,393],"five":[2972,18,0,0,"44e8db8eeb91"]},"by_slot":{"Q01":376,"Q02":377,"Q03":378,"Q04":379,"Q05":380,"Q06":381,"Q07":382,"Q08":383,"Q09":384,"Q10":385,"Q11":386,"Q12":387,"Q13":388,"Q14":389,"Q15":390,"Q16":391,"O01":392,"O02":393},"use":"各源槽在该件承担的论证位置和实际按案导航。"},"sig":{"signed_at":"2026-12-28T09:23:44.814529+08:00","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-110","author_task_id":"01a2ba21-d988-7300-a515-9cca04aa7079","turn_id":"01a2ba21-e1d0-7582-bf0f-d994efa536c0","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","P13":{"native":{"ordinal":764,"physical":765,"utc":"2026-12-28T01:23:40.246Z","sha256_short12":"c99b9f33b81e"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[166577,166420,0,88,0,166665],"total":[21440206,20820610,0,75655,11998,21515861],"peak_input":444762,"peak_native":{"ordinal":408,"physical":409,"utc":"2026-12-28T01:09:57.643Z","sha256_short12":"87a76ea09002"},"context_window":475000}},"quote_labels":0,"ordinary":0,"metadata":"PASS"}
  "A": {"name":"facts-and-boundaries.yaml","blob":"8a2ac7ab3805","five":[441264,715,0,0,"c8a55ee8bb93"],"last":{"lines":[715,715],"five":[640,1,0,0,"9d9bf7704cf8"]},"intake":{"physical":{"lines":[468,479],"five":[4772,12,0,0,"228a8cae6cf0"]},"use":"十二条边的键和方向来自本件；C02、04、10、18 的48格各列定义和格。"},"sig":{"signed_at":"2026-12-28T09:00:23.788815+08:00","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-110","author_task_id":"01a2ba21-d988-7300-a515-9cca04aa7079","turn_id":"01a2ba21-e1d0-7582-bf0f-d994efa536c0","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","P13":{"native":{"ordinal":248,"physical":249,"utc":"2026-12-28T01:00:16.318Z","sha256_short12":"dd9bef0c93ec"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[327698,320604,0,12011,1080,339709],"total":[7180725,6852189,0,19986,3139,7200711],"peak_input":327698,"peak_native":{"ordinal":248,"physical":249,"utc":"2026-12-28T01:00:16.318Z","sha256_short12":"dd9bef0c93ec"},"context_window":475000}},"quote_labels":0,"ordinary":0,"metadata":"PASS"}
  "B": {"name":"kernel-pcie-sriov-vf-geometry-paths.dot","blob":"9bb4cda5aae6","five":[524537,708,0,0,"6c9a78018336"],"last":{"lines":[708,708],"five":[2,1,0,0,"412ca345ccf7"]},"intake":{"physical":[{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E01","definition"],"line":467,"five":[364,1,0,0,"12fcd4138189"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E02","definition"],"line":487,"five":[438,1,0,0,"14eebcb67305"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E03","definition"],"line":507,"five":[501,1,0,0,"6c391c3783b2"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E04","definition"],"line":527,"five":[493,1,0,0,"bf3e6b4b4c3c"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E05","definition"],"line":547,"five":[427,1,0,0,"f9c2e00d0994"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E06","definition"],"line":567,"five":[414,1,0,0,"623f0eedc68c"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E07","definition"],"line":587,"five":[462,1,0,0,"ba88385627c3"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E08","definition"],"line":607,"five":[650,1,0,0,"3a1b167039be"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E09","definition"],"line":627,"five":[732,1,0,0,"a9b265e07c80"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E10","definition"],"line":647,"five":[447,1,0,0,"0d903fd120fc"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E11","definition"],"line":667,"five":[440,1,0,0,"c5094f825eb0"]},{"file":"kernel-pcie-sriov-vf-geometry-paths.dot","key":["E12","definition"],"line":687,"five":[691,1,0,0,"bab4b91df078"]}],"use":"十二条真实箭头及输出类型，逐案属性作为独立取样和全图对照来源。"},"sig":{"signed_at":"2026-12-28T09:00:30.736382+08:00","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-110","author_task_id":"01a2ba21-d988-7300-a515-9cca04aa7079","turn_id":"01a2ba21-e1d0-7582-bf0f-d994efa536c0","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","P13":{"native":{"ordinal":260,"physical":261,"utc":"2026-12-28T01:00:27.283Z","sha256_short12":"c0dc4d4ff9c1"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[340464,340049,0,75,0,340539],"total":[7861241,7519933,0,20337,3338,7881578],"peak_input":340464,"peak_native":{"ordinal":260,"physical":261,"utc":"2026-12-28T01:00:27.283Z","sha256_short12":"c0dc4d4ff9c1"},"context_window":475000}},"quote_labels":0,"ordinary":0,"metadata":"PASS"}
  "D": {"name":"deferred-findings.yaml","blob":"a4894c368943","five":[4863308,2609,0,0,"ed62a2b04864"],"last":{"lines":[2609,2609],"five":[145,1,0,0,"68da07de9fbe"]},"intake":{"physical":{"R249_01":{"lines":[732,732],"five":[9,1,0,0,"f42314c777a4"]},"D00_249":{"lines":[740,740],"five":[9,1,0,0,"2a93c9d12f1c"]},"R249_reconstructions":{"lines":[1178,1178],"five":[22,1,0,0,"b4c760c598f8"]},"R249_adoption_values":{"lines":[1248,1248],"five":[22,1,0,0,"45ff72d5952f"]},"technical_gate_comparison":{"lines":[1552,1552],"five":[27,1,0,0,"69dcc33c9f2f"]},"I249_signed_six_column_ledger":{"lines":[1652,1652],"five":[31,1,0,0,"c03adf0f199e"]},"D_per_cell_independent_sample":{"lines":[1278,1278],"five":[31,1,0,0,"8b427f3e1382"]},"first_technical_gate":{"lines":[914,914],"five":[22,1,0,0,"2368ad999722"]}},"use":"99门逐门结论、243笔及变动、R249双侧证据、D00首签及本件样本。"},"sig":{"signed_at":"2026-12-28T09:23:24.709619+08:00","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-110","author_task_id":"01a2ba21-d988-7300-a515-9cca04aa7079","turn_id":"01a2ba21-e1d0-7582-bf0f-d994efa536c0","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","P13":{"native":{"ordinal":735,"physical":736,"utc":"2026-12-28T01:23:15.488Z","sha256_short12":"456ea327c876"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[163726,159365,0,124,40,163850],"total":[20778495,20161799,0,74845,11808,20853340],"peak_input":444762,"peak_native":{"ordinal":408,"physical":409,"utc":"2026-12-28T01:09:57.643Z","sha256_short12":"87a76ea09002"},"context_window":475000}},"quote_labels":0,"ordinary":0,"metadata":"PASS"}
  "E": {"name":"evidence.md","blob":"6c980701b741","five":[1189460,1913,0,54,"acf0f2cba228"],"last":{"lines":[1913,1913],"five":[80,1,0,0,"0523478554b7"]},"intake":{"physical":{"Q01":{"label":{"lines":[210,210],"five":[72,1,0,0,"15db82cb27a7"]},"fence":{"lines":[212,212],"five":[55,1,0,3,"efa5b88867b2"]},"source":{"lines":[704,704],"five":[55,1,0,3,"efa5b88867b2"]},"symbol":"PCI_EXT_CAP_ID","usage_index":{"key":"/source_quote_index/Q01","lines":[341,397],"five":[16866,57,0,0,"c5849b3068e3"]}},"Q02":{"label":{"lines":[217,217],"five":[73,1,0,0,"59617efe13f6"]},"fence":{"lines":[219,219],"five":[57,1,0,3,"8cda69b75d62"]},"source":{"lines":[705,705],"five":[57,1,0,3,"8cda69b75d62"]},"symbol":"PCI_EXT_CAP_VER","usage_index":{"key":"/source_quote_index/Q02","lines":[397,453],"five":[16832,57,0,0,"1d28964ebc84"]}},"Q03":{"label":{"lines":[224,224],"five":[74,1,0,0,"3b338dd4a76a"]},"fence":{"lines":[226,226],"five":[59,1,0,2,"68b5e0b14bcd"]},"source":{"lines":[706,706],"five":[59,1,0,2,"68b5e0b14bcd"]},"symbol":"PCI_EXT_CAP_NEXT","usage_index":{"key":"/source_quote_index/Q03","lines":[453,509],"five":[16907,57,0,0,"bf0db3bb6651"]}},"Q04":{"label":{"lines":[231,231],"five":[78,1,0,0,"7cfef39a7e21"]},"fence":{"lines":[233,233],"five":[72,1,0,3,"932d064c26ef"]},"source":{"lines":[723,723],"five":[72,1,0,3,"932d064c26ef"]},"symbol":"PCI_EXT_CAP_ID_SRIOV","usage_index":{"key":"/source_quote_index/Q04","lines":[509,565],"five":[18318,57,0,0,"b04658619d17"]}},"Q05":{"label":{"lines":[238,238],"five":[72,1,0,0,"c6a672df8b95"]},"fence":{"lines":[240,240],"five":[51,1,0,4,"6af679f53c74"]},"source":{"lines":[944,944],"five":[51,1,0,4,"6af679f53c74"]},"symbol":"PCI_SRIOV_CTRL","usage_index":{"key":"/source_quote_index/Q05","lines":[565,621],"five":[41757,57,0,0,"ce42bb6b3cba"]}},"Q06":{"label":{"lines":[245,245],"five":[76,1,0,0,"8307cac72f59"]},"fence":{"lines":[247,247],"five":[52,1,0,3,"d554c83dd9e1"]},"source":{"lines":[945,945],"five":[52,1,0,3,"d554c83dd9e1"]},"symbol":"PCI_SRIOV_CTRL_VFE","usage_index":{"key":"/source_quote_index/Q06","lines":[621,725],"five":[37408,105,0,0,"f218709595d2"]}},"Q07":{"label":{"lines":[252,252],"five":[76,1,0,0,"d41b11a93efa"]},"fence":{"lines":[254,254],"five":[65,1,0,3,"95635bd17cab"]},"source":{"lines":[948,948],"five":[65,1,0,3,"95635bd17cab"]},"symbol":"PCI_SRIOV_CTRL_MSE","usage_index":{"key":"/source_quote_index/Q07","lines":[725,781],"five":[17237,57,0,0,"7710f47ae8a8"]}},"Q08":{"label":{"lines":[259,259],"five":[76,1,0,0,"3c9fbb8015f5"]},"fence":{"lines":[261,261],"five":[64,1,0,3,"a21ee28c06fe"]},"source":{"lines":[949,949],"five":[64,1,0,3,"a21ee28c06fe"]},"symbol":"PCI_SRIOV_CTRL_ARI","usage_index":{"key":"/source_quote_index/Q08","lines":[781,837],"five":[17237,57,0,0,"56495e845061"]}},"Q09":{"label":{"lines":[266,266],"five":[78,1,0,0,"142951c4ac41"]},"fence":{"lines":[268,268],"five":[53,1,0,3,"121674dde0e9"]},"source":{"lines":[952,952],"five":[53,1,0,3,"121674dde0e9"]},"symbol":"PCI_SRIOV_INITIAL_VF","usage_index":{"key":"/source_quote_index/Q09","lines":[837,893],"five":[47799,57,0,0,"0f3e4e63d7eb"]}},"Q10":{"label":{"lines":[273,273],"five":[76,1,0,0,"c39dec7a50e5"]},"fence":{"lines":[275,275],"five":[49,1,0,3,"9438c3992ec7"]},"source":{"lines":[953,953],"five":[49,1,0,3,"9438c3992ec7"]},"symbol":"PCI_SRIOV_TOTAL_VF","usage_index":{"key":"/source_quote_index/Q10","lines":[893,997],"five":[71086,105,0,0,"239ee6a9d7e5"]}},"Q11":{"label":{"lines":[280,280],"five":[74,1,0,0,"d713d7edf00c"]},"fence":{"lines":[282,282],"five":[51,1,0,3,"d42ad54566f2"]},"source":{"lines":[954,954],"five":[51,1,0,3,"d42ad54566f2"]},"symbol":"PCI_SRIOV_NUM_VF","usage_index":{"key":"/source_quote_index/Q11","lines":[997,1101],"five":[64398,105,0,0,"a68b4d1f92e0"]}},"Q12":{"label":{"lines":[287,287],"five":[77,1,0,0,"c48aada76eec"]},"fence":{"lines":[289,289],"five":[56,1,0,3,"ecfb073c9c9e"]},"source":{"lines":[956,956],"five":[56,1,0,3,"ecfb073c9c9e"]},"symbol":"PCI_SRIOV_VF_OFFSET","usage_index":{"key":"/source_quote_index/Q12","lines":[1101,1205],"five":[65018,105,0,0,"3339a9cfd196"]}},"Q13":{"label":{"lines":[294,294],"five":[77,1,0,0,"8a7ac1986725"]},"fence":{"lines":[296,296],"five":[60,1,0,3,"8ebfbc3c2b39"]},"source":{"lines":[957,957],"five":[60,1,0,3,"8ebfbc3c2b39"]},"symbol":"PCI_SRIOV_VF_STRIDE","usage_index":{"key":"/source_quote_index/Q13","lines":[1205,1309],"five":[62406,105,0,0,"353f911da146"]}},"Q14":{"label":{"lines":[301,301],"five":[74,1,0,0,"37bb863664f1"]},"fence":{"lines":[303,303],"five":[50,1,0,3,"233872b04d65"]},"source":{"lines":[958,958],"five":[50,1,0,3,"233872b04d65"]},"symbol":"PCI_SRIOV_VF_DID","usage_index":{"key":"/source_quote_index/Q14","lines":[1309,1413],"five":[57773,105,0,0,"34266ab67584"]}},"Q15":{"label":{"lines":[308,308],"five":[78,1,0,0,"e7bc6bd41645"]},"fence":{"lines":[310,310],"five":[62,1,0,3,"4d94ed42c8a4"]},"source":{"lines":[959,959],"five":[62,1,0,3,"4d94ed42c8a4"]},"symbol":"PCI_SRIOV_SUP_PGSIZE","usage_index":{"key":"/source_quote_index/Q15","lines":[1413,1517],"five":[74106,105,0,0,"b3100605268b"]}},"Q16":{"label":{"lines":[315,315],"five":[78,1,0,0,"6ca884f1c803"]},"fence":{"lines":[317,317],"five":[58,1,0,3,"7e9e8dd4fbc4"]},"source":{"lines":[960,960],"five":[58,1,0,3,"7e9e8dd4fbc4"]},"symbol":"PCI_SRIOV_SYS_PGSIZE","usage_index":{"key":"/source_quote_index/Q16","lines":[1517,1621],"five":[85154,105,0,0,"8fe9421bbe8b"]}},"O01":{"fence":{"lines":[323,325],"five":[183,3,0,4,"28ed1edfc934"]},"source":{"lines":[249,251],"five":[183,3,0,4,"28ed1edfc934"]},"usage_index":{"key":"/source_quote_index/O01","lines":[1621,1677],"five":[25542,57,0,0,"959c7754faec"]}},"O02":{"fence":{"lines":[331,332],"five":[106,2,0,2,"81ea30b2cd7b"]},"source":{"lines":[2455,2456],"five":[106,2,0,2,"81ea30b2cd7b"]},"usage_index":{"key":"/source_quote_index/O02","lines":[1677,1684],"five":[601,8,0,0,"4b9dab614954"]}}},"use":"逐槽重开真正宏体或普通注释，核 E 的标签、围栏、索引、两图及 T 的原行。"},"sig":{"signed_at":"2026-12-28T09:24:10.506069+08:00","signed_by":"MYOS2-LEAD-002-CODEX-EXEC-110","author_task_id":"01a2ba21-d988-7300-a515-9cca04aa7079","turn_id":"01a2ba21-e1d0-7582-bf0f-d994efa536c0","client_model":"gpt-6.2-sol","client_reasoning_effort":"max","backend_attestation":"UNATTESTED","subscription":"existing_only","P13":{"native":{"ordinal":797,"physical":798,"utc":"2026-12-28T01:24:07.214Z","sha256_short12":"d4c4d35b9d9b"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[185653,170404,0,164,0,185817],"total":[22305351,21666601,0,76393,12017,22381744],"peak_input":444762,"peak_native":{"ordinal":408,"physical":409,"utc":"2026-12-28T01:09:57.643Z","sha256_short12":"87a76ea09002"},"context_window":475000}},"quote_labels":16,"ordinary":2,"metadata":"PASS"}
quote_reconfirmation:
  "Q01": {"label":{"lines":[210,210],"five":[72,1,0,0,"15db82cb27a7"]},"fence":{"lines":[212,212],"five":[55,1,0,3,"efa5b88867b2"]},"source":{"lines":[704,704],"five":[55,1,0,3,"efa5b88867b2"]},"symbol":"PCI_EXT_CAP_ID","usage_index":{"key":"/source_quote_index/Q01","lines":[341,397],"five":[16866,57,0,0,"c5849b3068e3"]}}
  "Q02": {"label":{"lines":[217,217],"five":[73,1,0,0,"59617efe13f6"]},"fence":{"lines":[219,219],"five":[57,1,0,3,"8cda69b75d62"]},"source":{"lines":[705,705],"five":[57,1,0,3,"8cda69b75d62"]},"symbol":"PCI_EXT_CAP_VER","usage_index":{"key":"/source_quote_index/Q02","lines":[397,453],"five":[16832,57,0,0,"1d28964ebc84"]}}
  "Q03": {"label":{"lines":[224,224],"five":[74,1,0,0,"3b338dd4a76a"]},"fence":{"lines":[226,226],"five":[59,1,0,2,"68b5e0b14bcd"]},"source":{"lines":[706,706],"five":[59,1,0,2,"68b5e0b14bcd"]},"symbol":"PCI_EXT_CAP_NEXT","usage_index":{"key":"/source_quote_index/Q03","lines":[453,509],"five":[16907,57,0,0,"bf0db3bb6651"]}}
  "Q04": {"label":{"lines":[231,231],"five":[78,1,0,0,"7cfef39a7e21"]},"fence":{"lines":[233,233],"five":[72,1,0,3,"932d064c26ef"]},"source":{"lines":[723,723],"five":[72,1,0,3,"932d064c26ef"]},"symbol":"PCI_EXT_CAP_ID_SRIOV","usage_index":{"key":"/source_quote_index/Q04","lines":[509,565],"five":[18318,57,0,0,"b04658619d17"]}}
  "Q05": {"label":{"lines":[238,238],"five":[72,1,0,0,"c6a672df8b95"]},"fence":{"lines":[240,240],"five":[51,1,0,4,"6af679f53c74"]},"source":{"lines":[944,944],"five":[51,1,0,4,"6af679f53c74"]},"symbol":"PCI_SRIOV_CTRL","usage_index":{"key":"/source_quote_index/Q05","lines":[565,621],"five":[41757,57,0,0,"ce42bb6b3cba"]}}
  "Q06": {"label":{"lines":[245,245],"five":[76,1,0,0,"8307cac72f59"]},"fence":{"lines":[247,247],"five":[52,1,0,3,"d554c83dd9e1"]},"source":{"lines":[945,945],"five":[52,1,0,3,"d554c83dd9e1"]},"symbol":"PCI_SRIOV_CTRL_VFE","usage_index":{"key":"/source_quote_index/Q06","lines":[621,725],"five":[37408,105,0,0,"f218709595d2"]}}
  "Q07": {"label":{"lines":[252,252],"five":[76,1,0,0,"d41b11a93efa"]},"fence":{"lines":[254,254],"five":[65,1,0,3,"95635bd17cab"]},"source":{"lines":[948,948],"five":[65,1,0,3,"95635bd17cab"]},"symbol":"PCI_SRIOV_CTRL_MSE","usage_index":{"key":"/source_quote_index/Q07","lines":[725,781],"five":[17237,57,0,0,"7710f47ae8a8"]}}
  "Q08": {"label":{"lines":[259,259],"five":[76,1,0,0,"3c9fbb8015f5"]},"fence":{"lines":[261,261],"five":[64,1,0,3,"a21ee28c06fe"]},"source":{"lines":[949,949],"five":[64,1,0,3,"a21ee28c06fe"]},"symbol":"PCI_SRIOV_CTRL_ARI","usage_index":{"key":"/source_quote_index/Q08","lines":[781,837],"five":[17237,57,0,0,"56495e845061"]}}
  "Q09": {"label":{"lines":[266,266],"five":[78,1,0,0,"142951c4ac41"]},"fence":{"lines":[268,268],"five":[53,1,0,3,"121674dde0e9"]},"source":{"lines":[952,952],"five":[53,1,0,3,"121674dde0e9"]},"symbol":"PCI_SRIOV_INITIAL_VF","usage_index":{"key":"/source_quote_index/Q09","lines":[837,893],"five":[47799,57,0,0,"0f3e4e63d7eb"]}}
  "Q10": {"label":{"lines":[273,273],"five":[76,1,0,0,"c39dec7a50e5"]},"fence":{"lines":[275,275],"five":[49,1,0,3,"9438c3992ec7"]},"source":{"lines":[953,953],"five":[49,1,0,3,"9438c3992ec7"]},"symbol":"PCI_SRIOV_TOTAL_VF","usage_index":{"key":"/source_quote_index/Q10","lines":[893,997],"five":[71086,105,0,0,"239ee6a9d7e5"]}}
  "Q11": {"label":{"lines":[280,280],"five":[74,1,0,0,"d713d7edf00c"]},"fence":{"lines":[282,282],"five":[51,1,0,3,"d42ad54566f2"]},"source":{"lines":[954,954],"five":[51,1,0,3,"d42ad54566f2"]},"symbol":"PCI_SRIOV_NUM_VF","usage_index":{"key":"/source_quote_index/Q11","lines":[997,1101],"five":[64398,105,0,0,"a68b4d1f92e0"]}}
  "Q12": {"label":{"lines":[287,287],"five":[77,1,0,0,"c48aada76eec"]},"fence":{"lines":[289,289],"five":[56,1,0,3,"ecfb073c9c9e"]},"source":{"lines":[956,956],"five":[56,1,0,3,"ecfb073c9c9e"]},"symbol":"PCI_SRIOV_VF_OFFSET","usage_index":{"key":"/source_quote_index/Q12","lines":[1101,1205],"five":[65018,105,0,0,"3339a9cfd196"]}}
  "Q13": {"label":{"lines":[294,294],"five":[77,1,0,0,"8a7ac1986725"]},"fence":{"lines":[296,296],"five":[60,1,0,3,"8ebfbc3c2b39"]},"source":{"lines":[957,957],"five":[60,1,0,3,"8ebfbc3c2b39"]},"symbol":"PCI_SRIOV_VF_STRIDE","usage_index":{"key":"/source_quote_index/Q13","lines":[1205,1309],"five":[62406,105,0,0,"353f911da146"]}}
  "Q14": {"label":{"lines":[301,301],"five":[74,1,0,0,"37bb863664f1"]},"fence":{"lines":[303,303],"five":[50,1,0,3,"233872b04d65"]},"source":{"lines":[958,958],"five":[50,1,0,3,"233872b04d65"]},"symbol":"PCI_SRIOV_VF_DID","usage_index":{"key":"/source_quote_index/Q14","lines":[1309,1413],"five":[57773,105,0,0,"34266ab67584"]}}
  "Q15": {"label":{"lines":[308,308],"five":[78,1,0,0,"e7bc6bd41645"]},"fence":{"lines":[310,310],"five":[62,1,0,3,"4d94ed42c8a4"]},"source":{"lines":[959,959],"five":[62,1,0,3,"4d94ed42c8a4"]},"symbol":"PCI_SRIOV_SUP_PGSIZE","usage_index":{"key":"/source_quote_index/Q15","lines":[1413,1517],"five":[74106,105,0,0,"b3100605268b"]}}
  "Q16": {"label":{"lines":[315,315],"five":[78,1,0,0,"6ca884f1c803"]},"fence":{"lines":[317,317],"five":[58,1,0,3,"7e9e8dd4fbc4"]},"source":{"lines":[960,960],"five":[58,1,0,3,"7e9e8dd4fbc4"]},"symbol":"PCI_SRIOV_SYS_PGSIZE","usage_index":{"key":"/source_quote_index/Q16","lines":[1517,1621],"five":[85154,105,0,0,"8fe9421bbe8b"]}}
  "O01": {"fence":{"lines":[323,325],"five":[183,3,0,4,"28ed1edfc934"]},"source":{"lines":[249,251],"five":[183,3,0,4,"28ed1edfc934"]},"usage_index":{"key":"/source_quote_index/O01","lines":[1621,1677],"five":[25542,57,0,0,"959c7754faec"]}}
  "O02": {"fence":{"lines":[331,332],"five":[106,2,0,2,"81ea30b2cd7b"]},"source":{"lines":[2455,2456],"five":[106,2,0,2,"81ea30b2cd7b"]},"usage_index":{"key":"/source_quote_index/O02","lines":[1677,1684],"five":[601,8,0,0,"4b9dab614954"]}}
retained_historical_direct_provenance:
  "R247_01": {"D":{"original_short12":"b58641438f1b","original_taken_at":"2026-12-28T01:11:59.962824+08:00","slots":29,"propagation":33,"windows":414,"bytes_on_single_line":[{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2238,2541],"typed":"mapping","five":[303,0,0,0,"7b482dd77030"],"key":"/quote_reopen_total_by_slot/Q01"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2548,2975],"typed":"mapping","five":[427,0,0,0,"906357beb0b3"],"key":"/quote_reopen_total_by_slot/Q02"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2982,3285],"typed":"mapping","five":[303,0,0,0,"1b565cd50da0"],"key":"/quote_reopen_total_by_slot/Q03"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[3292,3719],"typed":"mapping","five":[427,0,0,0,"8fe887d22c3e"],"key":"/quote_reopen_total_by_slot/Q04"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[3726,4277],"typed":"mapping","five":[551,0,0,0,"29c8baa175fd"],"key":"/quote_reopen_total_by_slot/Q05"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[4284,4835],"typed":"mapping","five":[551,0,0,0,"bc27d06a2ce8"],"key":"/quote_reopen_total_by_slot/Q06"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[4842,5081],"typed":"mapping","five":[239,0,0,0,"04208aa74af2"],"key":"/quote_reopen_total_by_slot/Q07"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5088,5327],"typed":"mapping","five":[239,0,0,0,"07fe618f01b4"],"key":"/quote_reopen_total_by_slot/Q08"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5334,5573],"typed":"mapping","five":[239,0,0,0,"e89c485829b3"],"key":"/quote_reopen_total_by_slot/Q09"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5580,5943],"typed":"mapping","five":[363,0,0,0,"78b7a276c0d0"],"key":"/quote_reopen_total_by_slot/Q10"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5950,6313],"typed":"mapping","five":[363,0,0,0,"59a2300f90ab"],"key":"/quote_reopen_total_by_slot/Q11"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[6320,6871],"typed":"mapping","five":[551,0,0,0,"603acf4edb0b"],"key":"/quote_reopen_total_by_slot/Q12"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[6878,7119],"typed":"mapping","five":[241,0,0,0,"57f736d50cc8"],"key":"/quote_reopen_total_by_slot/Q13"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7126,7367],"typed":"mapping","five":[241,0,0,0,"6a9960e9d8b7"],"key":"/quote_reopen_total_by_slot/Q14"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7374,7613],"typed":"mapping","five":[239,0,0,0,"6f2d42553118"],"key":"/quote_reopen_total_by_slot/Q15"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7620,7861],"typed":"mapping","five":[241,0,0,0,"4ddc606e7bdd"],"key":"/quote_reopen_total_by_slot/Q16"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7868,8109],"typed":"mapping","five":[241,0,0,0,"b246bd17fa4a"],"key":"/quote_reopen_total_by_slot/Q17"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8116,8357],"typed":"mapping","five":[241,0,0,0,"4fd9562d2a8c"],"key":"/quote_reopen_total_by_slot/Q18"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8364,8605],"typed":"mapping","five":[241,0,0,0,"96f3aee4ef55"],"key":"/quote_reopen_total_by_slot/Q19"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8612,8853],"typed":"mapping","five":[241,0,0,0,"802d61c3f555"],"key":"/quote_reopen_total_by_slot/Q20"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8860,9225],"typed":"mapping","five":[365,0,0,0,"5e1766f5ca4c"],"key":"/quote_reopen_total_by_slot/Q21"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[9232,9597],"typed":"mapping","five":[365,0,0,0,"84be86fe277f"],"key":"/quote_reopen_total_by_slot/Q22"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[9604,10155],"typed":"mapping","five":[551,0,0,0,"e5218c3afc0e"],"key":"/quote_reopen_total_by_slot/Q23"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10162,10343],"typed":"mapping","five":[181,0,0,0,"048f353aab71"],"key":"/quote_reopen_total_by_slot/Q24"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10350,10589],"typed":"mapping","five":[239,0,0,0,"330f4c669392"],"key":"/quote_reopen_total_by_slot/Q25"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10596,10837],"typed":"mapping","five":[241,0,0,0,"81068ed517db"],"key":"/quote_reopen_total_by_slot/Q26"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10844,11025],"typed":"mapping","five":[181,0,0,0,"dc3579f65474"],"key":"/quote_reopen_total_by_slot/Q27"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[11032,11583],"typed":"mapping","five":[551,0,0,0,"0e5607d818b0"],"key":"/quote_reopen_total_by_slot/Q28"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[11590,11831],"typed":"mapping","five":[241,0,0,0,"4cfc170f36f5"],"key":"/quote_reopen_total_by_slot/Q29"},{"tag":"AHB247","raw_window":{"lines":[1,1],"five":[1378,1,0,0,"256bd822986f"]},"bytes":[793,802],"typed":"str","five":[9,0,0,0,"6b0af7d9f2d7"],"key":"/p6"},{"tag":"AHB247","raw_window":{"lines":[1,1],"five":[1378,1,0,0,"256bd822986f"]},"bytes":[892,1376],"typed":"str","five":[484,0,0,0,"74ad8537152e"],"key":"/public_summary"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[599,672],"typed":"mapping","five":[73,0,0,0,"5dd53eba8424"],"key":"/P6"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[692,870],"typed":"mapping","five":[178,0,0,0,"2db26b193cd6"],"key":"/P6_count_by_file"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[707,708],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/MANIFEST.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[903,1091],"typed":"mapping","five":[188,0,0,0,"fd5871d338ce"],"key":"/per_file_final/MANIFEST.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[747,748],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/kernel-fat-directory-time-fields.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1130,1321],"typed":"mapping","five":[191,0,0,0,"83d16728e78c"],"key":"/per_file_final/kernel-fat-directory-time-fields.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[777,778],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/facts-and-boundaries.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1350,1538],"typed":"mapping","five":[188,0,0,0,"b775e01cef7b"],"key":"/per_file_final/facts-and-boundaries.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[824,825],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/kernel-fat-directory-time-fields-paths.dot"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1584,1772],"typed":"mapping","five":[188,0,0,0,"a9cf18e09238"],"key":"/per_file_final/kernel-fat-directory-time-fields-paths.dot"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[851,852],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/deferred-findings.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1798,1991],"typed":"mapping","five":[193,0,0,0,"86d6f3a8dd5e"],"key":"/per_file_final/deferred-findings.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[867,869],"typed":"int","five":[2,0,0,0,"35135aaa6cc2"],"key":"/P6_count_by_file/evidence.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2006,2200],"typed":"mapping","five":[194,0,0,0,"f507d27b1881"],"key":"/per_file_final/evidence.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[599,672],"typed":"mapping","five":[73,0,0,0,"5dd53eba8424"],"key":"/P6"},{"tag":"AHB248","raw_window":{"lines":[1,1],"five":[1509,1,0,0,"64b503314625"]},"bytes":[804,813],"typed":"str","five":[9,0,0,0,"4bd690e5ae1e"],"key":"/p6"},{"tag":"AHB248","raw_window":{"lines":[1,1],"five":[1509,1,0,0,"64b503314625"]},"bytes":[903,1507],"typed":"str","five":[604,0,0,0,"1c5f577a64c7"],"key":"/public_summary"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[643,716],"typed":"mapping","five":[73,0,0,0,"f2cc50361ab8"],"key":"/P6"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8078,8087],"typed":"list","five":[9,0,0,0,"7bd83273e8aa"],"key":"/historical_P6_author_247"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8115,8124],"typed":"list","five":[9,0,0,0,"c01591b14e25"],"key":"/historical_P6_review_247"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8158,8167],"typed":"list","five":[9,0,0,0,"ec2309bb1a01"],"key":"/historical_formal_subtotal_247"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8049,8050],"typed":"int","five":[1,0,0,0,"6b86b273ff34"],"key":"/O01_count"}],"named_adoption":{"original_short12":"f8554986af3c","L8":{"lines":[8,8],"five":[27,1,0,0,"05387254c1ba"]},"L19_23":{"lines":[19,23],"five":[1050,5,0,0,"49ff768e2f6d"]},"source_keys":{"8":{"key":"/recheck_p6","window":[27,1,0,0,"05387254c1ba"]},"19":{"key":"/public_summary","window":[475,1,0,0,"c67f6d61f2c7"]},"20":{"key":"/adoption_text","window":[406,1,0,0,"c31cdcc74160"]},"21":{"key":"/open_questions","window":[22,1,0,0,"a013891ae4dd"]},"22":{"key":"/open_questions/0","window":[99,1,0,0,"b0bb5cf5bab3"]},"23":{"key":"/open_questions/1","window":[48,1,0,0,"c39be8ebeb2f"]}}}},"E":{"original_short12":"f09bb1de1a7f","original_taken_at":"2026-12-28T01:18:39.466100+08:00","slots":29,"propagation":33,"windows":414,"bytes_on_single_line":[{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2238,2541],"typed":"mapping","five":[303,0,0,0,"7b482dd77030"],"key":"/quote_reopen_total_by_slot/Q01"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2548,2975],"typed":"mapping","five":[427,0,0,0,"906357beb0b3"],"key":"/quote_reopen_total_by_slot/Q02"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2982,3285],"typed":"mapping","five":[303,0,0,0,"1b565cd50da0"],"key":"/quote_reopen_total_by_slot/Q03"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[3292,3719],"typed":"mapping","five":[427,0,0,0,"8fe887d22c3e"],"key":"/quote_reopen_total_by_slot/Q04"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[3726,4277],"typed":"mapping","five":[551,0,0,0,"29c8baa175fd"],"key":"/quote_reopen_total_by_slot/Q05"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[4284,4835],"typed":"mapping","five":[551,0,0,0,"bc27d06a2ce8"],"key":"/quote_reopen_total_by_slot/Q06"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[4842,5081],"typed":"mapping","five":[239,0,0,0,"04208aa74af2"],"key":"/quote_reopen_total_by_slot/Q07"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5088,5327],"typed":"mapping","five":[239,0,0,0,"07fe618f01b4"],"key":"/quote_reopen_total_by_slot/Q08"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5334,5573],"typed":"mapping","five":[239,0,0,0,"e89c485829b3"],"key":"/quote_reopen_total_by_slot/Q09"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5580,5943],"typed":"mapping","five":[363,0,0,0,"78b7a276c0d0"],"key":"/quote_reopen_total_by_slot/Q10"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[5950,6313],"typed":"mapping","five":[363,0,0,0,"59a2300f90ab"],"key":"/quote_reopen_total_by_slot/Q11"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[6320,6871],"typed":"mapping","five":[551,0,0,0,"603acf4edb0b"],"key":"/quote_reopen_total_by_slot/Q12"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[6878,7119],"typed":"mapping","five":[241,0,0,0,"57f736d50cc8"],"key":"/quote_reopen_total_by_slot/Q13"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7126,7367],"typed":"mapping","five":[241,0,0,0,"6a9960e9d8b7"],"key":"/quote_reopen_total_by_slot/Q14"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7374,7613],"typed":"mapping","five":[239,0,0,0,"6f2d42553118"],"key":"/quote_reopen_total_by_slot/Q15"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7620,7861],"typed":"mapping","five":[241,0,0,0,"4ddc606e7bdd"],"key":"/quote_reopen_total_by_slot/Q16"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[7868,8109],"typed":"mapping","five":[241,0,0,0,"b246bd17fa4a"],"key":"/quote_reopen_total_by_slot/Q17"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8116,8357],"typed":"mapping","five":[241,0,0,0,"4fd9562d2a8c"],"key":"/quote_reopen_total_by_slot/Q18"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8364,8605],"typed":"mapping","five":[241,0,0,0,"96f3aee4ef55"],"key":"/quote_reopen_total_by_slot/Q19"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8612,8853],"typed":"mapping","five":[241,0,0,0,"802d61c3f555"],"key":"/quote_reopen_total_by_slot/Q20"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[8860,9225],"typed":"mapping","five":[365,0,0,0,"5e1766f5ca4c"],"key":"/quote_reopen_total_by_slot/Q21"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[9232,9597],"typed":"mapping","five":[365,0,0,0,"84be86fe277f"],"key":"/quote_reopen_total_by_slot/Q22"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[9604,10155],"typed":"mapping","five":[551,0,0,0,"e5218c3afc0e"],"key":"/quote_reopen_total_by_slot/Q23"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10162,10343],"typed":"mapping","five":[181,0,0,0,"048f353aab71"],"key":"/quote_reopen_total_by_slot/Q24"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10350,10589],"typed":"mapping","five":[239,0,0,0,"330f4c669392"],"key":"/quote_reopen_total_by_slot/Q25"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10596,10837],"typed":"mapping","five":[241,0,0,0,"81068ed517db"],"key":"/quote_reopen_total_by_slot/Q26"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[10844,11025],"typed":"mapping","five":[181,0,0,0,"dc3579f65474"],"key":"/quote_reopen_total_by_slot/Q27"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[11032,11583],"typed":"mapping","five":[551,0,0,0,"0e5607d818b0"],"key":"/quote_reopen_total_by_slot/Q28"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[11590,11831],"typed":"mapping","five":[241,0,0,0,"4cfc170f36f5"],"key":"/quote_reopen_total_by_slot/Q29"},{"tag":"AHB247","raw_window":{"lines":[1,1],"five":[1378,1,0,0,"256bd822986f"]},"bytes":[793,802],"typed":"str","five":[9,0,0,0,"6b0af7d9f2d7"],"key":"/p6"},{"tag":"AHB247","raw_window":{"lines":[1,1],"five":[1378,1,0,0,"256bd822986f"]},"bytes":[892,1376],"typed":"str","five":[484,0,0,0,"74ad8537152e"],"key":"/public_summary"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[599,672],"typed":"mapping","five":[73,0,0,0,"5dd53eba8424"],"key":"/P6"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[692,870],"typed":"mapping","five":[178,0,0,0,"2db26b193cd6"],"key":"/P6_count_by_file"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[707,708],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/MANIFEST.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[903,1091],"typed":"mapping","five":[188,0,0,0,"fd5871d338ce"],"key":"/per_file_final/MANIFEST.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[747,748],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/kernel-fat-directory-time-fields.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1130,1321],"typed":"mapping","five":[191,0,0,0,"83d16728e78c"],"key":"/per_file_final/kernel-fat-directory-time-fields.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[777,778],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/facts-and-boundaries.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1350,1538],"typed":"mapping","five":[188,0,0,0,"b775e01cef7b"],"key":"/per_file_final/facts-and-boundaries.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[824,825],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/kernel-fat-directory-time-fields-paths.dot"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1584,1772],"typed":"mapping","five":[188,0,0,0,"a9cf18e09238"],"key":"/per_file_final/kernel-fat-directory-time-fields-paths.dot"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[851,852],"typed":"int","five":[1,0,0,0,"5feceb66ffc8"],"key":"/P6_count_by_file/deferred-findings.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[1798,1991],"typed":"mapping","five":[193,0,0,0,"86d6f3a8dd5e"],"key":"/per_file_final/deferred-findings.yaml"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[867,869],"typed":"int","five":[2,0,0,0,"35135aaa6cc2"],"key":"/P6_count_by_file/evidence.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[2006,2200],"typed":"mapping","five":[194,0,0,0,"f507d27b1881"],"key":"/per_file_final/evidence.md"},{"tag":"ASC247","raw_window":{"lines":[1,1],"five":[17518,1,0,0,"c91e69336d2c"]},"bytes":[599,672],"typed":"mapping","five":[73,0,0,0,"5dd53eba8424"],"key":"/P6"},{"tag":"AHB248","raw_window":{"lines":[1,1],"five":[1509,1,0,0,"64b503314625"]},"bytes":[804,813],"typed":"str","five":[9,0,0,0,"4bd690e5ae1e"],"key":"/p6"},{"tag":"AHB248","raw_window":{"lines":[1,1],"five":[1509,1,0,0,"64b503314625"]},"bytes":[903,1507],"typed":"str","five":[604,0,0,0,"1c5f577a64c7"],"key":"/public_summary"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[643,716],"typed":"mapping","five":[73,0,0,0,"f2cc50361ab8"],"key":"/P6"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8078,8087],"typed":"list","five":[9,0,0,0,"7bd83273e8aa"],"key":"/historical_P6_author_247"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8115,8124],"typed":"list","five":[9,0,0,0,"c01591b14e25"],"key":"/historical_P6_review_247"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8158,8167],"typed":"list","five":[9,0,0,0,"ec2309bb1a01"],"key":"/historical_formal_subtotal_247"},{"tag":"ASC248","raw_window":{"lines":[1,1],"five":[35633,1,0,0,"bc944536e984"]},"bytes":[8049,8050],"typed":"int","five":[1,0,0,0,"6b86b273ff34"],"key":"/O01_count"}],"named_adoption":{"original_short12":"f8554986af3c","L8":{"lines":[8,8],"five":[27,1,0,0,"05387254c1ba"]},"L19_23":{"lines":[19,23],"five":[1050,5,0,0,"49ff768e2f6d"]},"source_keys":{"8":{"key":"/recheck_p6","window":[27,1,0,0,"05387254c1ba"]},"19":{"key":"/public_summary","window":[475,1,0,0,"c67f6d61f2c7"]},"20":{"key":"/adoption_text","window":[406,1,0,0,"c31cdcc74160"]},"21":{"key":"/open_questions","window":[22,1,0,0,"a013891ae4dd"]},"22":{"key":"/open_questions/0","window":[99,1,0,0,"b0bb5cf5bab3"]},"23":{"key":"/open_questions/1","window":[48,1,0,0,"c39be8ebeb2f"]}}}}}
  "validated": "2026-12-28T09:25:48.036012+08:00"
  "R245_01": {"actual_original_numbers":[{"ordinal":770,"physical":771,"utc":"2026-12-27T11:03:17.901Z","sha256_short12":"96d247f63116"},{"ordinal":771,"physical":772,"utc":"2026-12-27T11:03:17.911Z","sha256_short12":"3694f32237d5","last_token_usage":[403251,402723,0,125,33,403376],"total_token_usage":[32781278,32375763,0,62759,11417,32844037]},{"ordinal":772,"physical":773,"utc":"2026-12-27T11:03:22.238Z","sha256_short12":"325480360f77"},{"ordinal":774,"physical":775,"utc":"2026-12-27T11:03:23.405Z","sha256_short12":"ddee46250f99"},{"ordinal":775,"physical":776,"utc":"2026-12-27T11:03:23.406Z","sha256_short12":"2f2d8d2f2a86","last_token_usage":[409292,403218,0,85,0,409377],"total_token_usage":[33190570,32778981,0,62844,11417,33253414]},{"ordinal":783,"physical":784,"utc":"2026-12-27T11:03:34.546Z","sha256_short12":"24675bbc17bb"},{"ordinal":785,"physical":786,"utc":"2026-12-27T11:03:34.774Z","sha256_short12":"2689d0ce5977"}],"published_window":["D247",6525,6534,"1001eb02409d"],"publication_time":"2026-12-27T19:03:23.147180+08:00","delta_us":258820}
  "R245_02": {"physical_windows":12,"refs":[{"source":[["P",1913,1922,"1834dff26a8e"],[494,10,0,34,"1834dff26a8e"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",58,58,"a54f6e1c7f75"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["P",1924,1942,"395ab7e8f54c"],[825,19,0,18,"395ab7e8f54c"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",59,59,"e3e10577698f"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",339,351,"06d6ed4278e3"],[397,13,0,14,"06d6ed4278e3"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",60,60,"26d2f387903d"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",372,387,"9fc7ea5a68e5"],[396,16,0,17,"9fc7ea5a68e5"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",61,61,"4b4476e4c61e"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",413,422,"4550d6fe7570"],[286,10,0,8,"4550d6fe7570"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",62,62,"7b2b4d9df3bc"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",448,457,"3a132c344e11"],[288,10,0,8,"3a132c344e11"]],"original":["E245",14,16,"ee6e137a4d9b"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",63,63,"404a985f137b"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["P",1913,1922,"1834dff26a8e"],[494,10,0,34,"1834dff26a8e"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",64,64,"0ef178f871ac"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["P",1924,1942,"395ab7e8f54c"],[825,19,0,18,"395ab7e8f54c"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",65,65,"ddc569af6c3c"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",339,351,"06d6ed4278e3"],[397,13,0,14,"06d6ed4278e3"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",66,66,"afe3b5c94bc1"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",372,387,"9fc7ea5a68e5"],[396,16,0,17,"9fc7ea5a68e5"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",67,67,"b72396a81a3a"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",413,422,"4550d6fe7570"],[286,10,0,8,"4550d6fe7570"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",68,68,"7c57aca7f22c"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]},{"source":[["X",448,457,"3a132c344e11"],[288,10,0,8,"3a132c344e11"]],"original":["M245",14,16,"2fe5a8058034"],"tangible_intermediate":["T245",47,47,"68817baa7010"],"repaired_by":["E246",69,69,"42387091c90c"],"manifest_index":["M246",71,78,"93e1f28383b9"],"old_d":["D246",52,52,"42e6ad978f4f"]}]}
  "R246_01": {"physical_origins":25,"origins":{"FIRST236":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST236/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"3b1745a7b347"},"type":"str","digest":"3b1745a7b347","source":{"named_original":"FIRST236","version":"29d5bcfe6825","origin":"具名原件","blob":"5b91821db318","five":[321452,11744,0,0,"29d5bcfe6825"],"last":{"lines":[11744,11744],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST236",1,1,"a6fb08fda1ac"],"end":["FIRST236",11744,11744,"412ca345ccf7"]},"FIRST237":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST237/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"73fb8cf93313"},"type":"str","digest":"73fb8cf93313","source":{"named_original":"FIRST237","version":"e4b038cbe22c","origin":"具名原件","blob":"78cdf224d9f2","five":[503633,19152,0,0,"e4b038cbe22c"],"last":{"lines":[19152,19152],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST237",1,1,"a6fb08fda1ac"],"end":["FIRST237",19152,19152,"412ca345ccf7"]},"FIRST238":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST238/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"b0115f174fd8"},"type":"str","digest":"b0115f174fd8","source":{"named_original":"FIRST238","version":"15009b4020b9","origin":"具名原件","blob":"e77e19cc022f","five":[430310,15224,0,0,"15009b4020b9"],"last":{"lines":[15224,15224],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST238",1,1,"a6fb08fda1ac"],"end":["FIRST238",15224,15224,"412ca345ccf7"]},"FIRST239":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST239/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"42a458547dae"},"type":"str","digest":"42a458547dae","source":{"named_original":"FIRST239","version":"458ff75dbc2d","origin":"具名原件","blob":"461ffe8a34ce","five":[395888,20207,0,0,"458ff75dbc2d"],"last":{"lines":[20207,20207],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST239",1,1,"a6fb08fda1ac"],"end":["FIRST239",20207,20207,"412ca345ccf7"]},"FIRST240":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST240/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"40875315a12c"},"type":"str","digest":"40875315a12c","source":{"named_original":"FIRST240","version":"d1ed6f76cd45","origin":"具名原件","blob":"e12024f37c5f","five":[399230,17886,0,0,"d1ed6f76cd45"],"last":{"lines":[17886,17886],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST240",1,1,"a6fb08fda1ac"],"end":["FIRST240",17886,17886,"412ca345ccf7"]},"FIRST241":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST241/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"d782bd96fd60"},"type":"str","digest":"d782bd96fd60","source":{"named_original":"FIRST241","version":"5f18bb03f56b","origin":"具名原件","blob":"9a05a8409ffb","five":[834797,31715,0,0,"5f18bb03f56b"],"last":{"lines":[31715,31715],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST241",1,1,"a6fb08fda1ac"],"end":["FIRST241",31715,31715,"412ca345ccf7"]},"FIRST242":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST242/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"7232cc8c1ded"},"type":"str","digest":"7232cc8c1ded","source":{"named_original":"FIRST242","version":"00afe38a196b","origin":"具名原件","blob":"0eb5a0e364f5","five":[606675,20961,0,0,"00afe38a196b"],"last":{"lines":[20961,20961],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST242",1,1,"a6fb08fda1ac"],"end":["FIRST242",20961,20961,"412ca345ccf7"]},"FIRST243":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST243/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"60ac1640410f"},"type":"str","digest":"60ac1640410f","source":{"named_original":"FIRST243","version":"9b2b685e07c7","origin":"具名原件","blob":"cd33e0bb0add","five":[229679,8012,0,0,"9b2b685e07c7"],"last":{"lines":[8012,8012],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST243",1,1,"a6fb08fda1ac"],"end":["FIRST243",8012,8012,"412ca345ccf7"]},"FIRST244":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/FIRST244/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"b15da273fa5c"},"type":"str","digest":"b15da273fa5c","source":{"named_original":"FIRST244","version":"5af4a351fbc1","origin":"具名原件","blob":"1e2bf51677c6","five":[154026,8024,0,0,"5af4a351fbc1"],"last":{"lines":[8024,8024],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["FIRST244",1,1,"a6fb08fda1ac"],"end":["FIRST244",8024,8024,"412ca345ccf7"]},"DS244":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/DS244/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"11139e385932"},"type":"str","digest":"11139e385932","source":{"named_original":"DS244","version":"a1d186aefbcb","origin":"具名原件","blob":"04edef38cdbb","five":[126382,7296,0,0,"a1d186aefbcb"],"last":{"lines":[7296,7296],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["DS244",1,1,"a6fb08fda1ac"],"end":["DS244",7296,7296,"412ca345ccf7"]},"TS244":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/TS244/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"b93259fd33c3"},"type":"str","digest":"b93259fd33c3","source":{"named_original":"TS244","version":"0dec8eea4c36","origin":"具名原件","blob":"bc8656e80301","five":[126382,7296,0,0,"0dec8eea4c36"],"last":{"lines":[7296,7296],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["TS244",1,1,"a6fb08fda1ac"],"end":["TS244",7296,7296,"412ca345ccf7"]},"ES244":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/ES244/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"85d3591d34ce"},"type":"str","digest":"85d3591d34ce","source":{"named_original":"ES244","version":"023b713e0f0c","origin":"具名原件","blob":"7a5ff9f4065e","five":[126382,7296,0,0,"023b713e0f0c"],"last":{"lines":[7296,7296],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["ES244",1,1,"a6fb08fda1ac"],"end":["ES244",7296,7296,"412ca345ccf7"]},"MS244":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/MS244/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"d231d39a00b5"},"type":"str","digest":"d231d39a00b5","source":{"named_original":"MS244","version":"0447e0d499f8","origin":"具名原件","blob":"e45dec678aae","five":[126382,7296,0,0,"0447e0d499f8"],"last":{"lines":[7296,7296],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["MS244",1,1,"a6fb08fda1ac"],"end":["MS244",7296,7296,"412ca345ccf7"]},"R1":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/R1/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"cf29b31ff683"},"type":"str","digest":"cf29b31ff683","source":{"named_original":"R1","version":"12b1d6bc11d9","origin":"具名原件","blob":"d705a5ae3c42","five":[23872,837,0,0,"12b1d6bc11d9"],"last":{"lines":[837,837],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["R1",1,1,"a6fb08fda1ac"],"end":["R1",837,837,"412ca345ccf7"]},"R2":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/R2/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"be62383e8719"},"type":"str","digest":"be62383e8719","source":{"named_original":"R2","version":"cc74f873e796","origin":"具名原件","blob":"859a5413192e","five":[7699,245,0,0,"cc74f873e796"],"last":{"lines":[245,245],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["R2",1,1,"a6fb08fda1ac"],"end":["R2",245,245,"412ca345ccf7"]},"RET241_1":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/RET241_1/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"d936ca107b80"},"type":"str","digest":"d936ca107b80","source":{"named_original":"RET241_1","version":"25526c1f7cda","origin":"具名原件","blob":"db84cd1af773","five":[2119,65,0,0,"25526c1f7cda"],"last":{"lines":[65,65],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["RET241_1",1,1,"a6fb08fda1ac"],"end":["RET241_1",65,65,"412ca345ccf7"]},"COMPARE241":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/COMPARE241/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"f827d6ebd5e0"},"type":"str","digest":"f827d6ebd5e0","source":{"named_original":"COMPARE241","version":"f68734be332c","origin":"具名原件","blob":"53b5438c9cf9","five":[644191,24662,0,0,"f68734be332c"],"last":{"lines":[24662,24662],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["COMPARE241",1,1,"a6fb08fda1ac"],"end":["COMPARE241",24662,24662,"412ca345ccf7"]},"RET241_2":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/RET241_2/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"5d2837d971f3"},"type":"str","digest":"5d2837d971f3","source":{"named_original":"RET241_2","version":"aabd5f005ee0","origin":"具名原件","blob":"c02bad5aebed","five":[5206,167,0,0,"aabd5f005ee0"],"last":{"lines":[167,167],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["RET241_2",1,1,"a6fb08fda1ac"],"end":["RET241_2",167,167,"412ca345ccf7"]},"R234FIRST":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/R234FIRST/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"734eae8ebc25"},"type":"str","digest":"734eae8ebc25","source":{"named_original":"R234FIRST","version":"23e6d2b65c72","origin":"具名原件","blob":"ebcdb4e30273","five":[4758,174,0,0,"23e6d2b65c72"],"last":{"lines":[174,174],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["R234FIRST",1,1,"a6fb08fda1ac"],"end":["R234FIRST",174,174,"412ca345ccf7"]},"ASC242":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/ASC242/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"96551d457b9d"},"type":"str","digest":"96551d457b9d","source":{"named_original":"ASC242","version":"2bb934a5aafa","origin":"具名原件","blob":"2ebe6174750d","five":[20430,1117,0,0,"2bb934a5aafa"],"last":{"lines":[1117,1117],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["ASC242",1,1,"a6fb08fda1ac"],"end":["ASC242",1117,1117,"412ca345ccf7"]},"HB242":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/HB242/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"9936ebbd69c9"},"type":"str","digest":"9936ebbd69c9","source":{"named_original":"HB242","version":"b2283c333c22","origin":"具名原件","blob":"ba29dcb69609","five":[1345,24,0,0,"b2283c333c22"],"last":{"lines":[24,24],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["HB242",1,1,"a6fb08fda1ac"],"end":["HB242",24,24,"412ca345ccf7"]},"STOP242":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/STOP242/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"c1e1c7062add"},"type":"str","digest":"c1e1c7062add","source":{"named_original":"STOP242","version":"6d01f7e1e05c","origin":"具名原件","blob":"c950ebbcd34d","five":[2905,114,0,0,"6d01f7e1e05c"],"last":{"lines":[114,114],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["STOP242",1,1,"a6fb08fda1ac"],"end":["STOP242",114,114,"412ca345ccf7"]},"RET242":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/RET242/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"ed595fb53cbd"},"type":"str","digest":"ed595fb53cbd","source":{"named_original":"RET242","version":"e0c6349f0557","origin":"具名原件","blob":"2562ee1c4600","five":[2192,76,0,0,"e0c6349f0557"],"last":{"lines":[76,76],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["RET242",1,1,"a6fb08fda1ac"],"end":["RET242",76,76,"412ca345ccf7"]},"ADOPTION242":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/ADOPTION242/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"5e9f555d5b50"},"type":"str","digest":"5e9f555d5b50","source":{"named_original":"ADOPTION242","version":"ec1b39d9b35d","origin":"具名原件","blob":"843ebc4103d3","five":[1828,29,0,0,"ec1b39d9b35d"],"last":{"lines":[29,29],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["ADOPTION242",1,1,"a6fb08fda1ac"],"end":["ADOPTION242",29,29,"412ca345ccf7"]},"READBACK242":{"original":{"origin":["D246",12,12,"5ba38ef7250b"],"five":[72235,1,0,0,"5ba38ef7250b"],"key":"/source_versions/READBACK242/snapshot","type":"str","value":"〔具名首签原定位〕","value_short12":"53f0dbf0490d"},"type":"str","digest":"53f0dbf0490d","source":{"named_original":"READBACK242","version":"55aa7327b7cf","origin":"具名原件","blob":"a73ff29739bc","five":[5584,312,0,0,"55aa7327b7cf"],"last":{"lines":[312,312],"five":[2,1,0,0,"412ca345ccf7"]}},"head":["READBACK242",1,1,"a6fb08fda1ac"],"end":["READBACK242",312,312,"412ca345ccf7"]}}}
  "current_prior_joint_release_constraints": {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md","version":"f21383539878","blob":"cea3062261ef","five":[254624,612,0,0,"401ea0101c1a"],"last":{"lines":[612,612],"five":[266,1,0,0,"46d7c09b0754"]},"window":{"lines":[261,342],"five":[10510,82,0,0,"cad81012f9ee"]}}
  "earlier_direct_constraints": {"path":"agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md","version":"22ba66977526","blob":"7a9824dca3d2","five":[38081,269,0,0,"ae98463a6106"],"last":{"lines":[269,269],"five":[232,1,0,0,"7be32d19fe2e"]},"window":{"lines":[219,227],"five":[5174,9,0,0,"9c9d5ad21983"]}}
~~~

## 成果所限及待证

250 PCIe SR-IOV 的 VF 数量、候选路由号与页尺寸。固定文本与给值的两图逐格复核一致，432/322/110/322，四案96/70/26/70，五份独立取样480格。P6 16/16/0，普通定位2。R249-01 的20处逐笔补正及另见16处上游输入各交独审，D00-249 原签一员 false。99门实比为81独立、18部分可合、0等价，U250-01 首签待另授原证。作者冻账143/1/100/244。历史P6 247作者29/29/0、独审原报29/28/1、正式子集28/28/0，248为36/36/0及1普通窗，249为22/22/0及2普通窗。完整本地 P9 和项目运行均未做。正式裁定待独审。

## 本件独立取数

本次原生读回逐格列值、直接停因、结果事件数、完整载荷短签及实际格行和定义行。案边格保全有序步骤、输入坐标、取到的值、未访步骤和首源。

| 侧、案、边 | 格行 | 定义行 | 输出 | 直接停因 | 事件数 | 载荷短签 |
| --- | ---: | ---: | --- | --- | ---: | --- |
| A-C02-E01 | 495 | 468 | `[16,1,672]` | 已得 | 1 | e5587daa0c54 |
| A-C02-E02 | 496 | 469 | `["P0",384]` | 已得 | 1 | 9203a56a615f |
| A-C02-E03 | 497 | 470 | `[false,false,false]` | 已得 | 1 | b40c67b456bf |
| A-C02-E04 | 498 | 471 | `[0,0,0,true,true]` | 已得 | 1 | 9ca43c90036c |
| A-C02-E05 | 499 | 472 | `[16,2]` | 已得 | 1 | 29e3abfe70f5 |
| A-C02-E06 | 500 | 473 | `4660` | 已得 | 1 | 3ee8a93d12c6 |
| A-C02-E07 | 501 | 474 | `[0,false,false]` | 已得 | 1 | 126946b846a0 |
| A-C02-E08 | 502 | 475 | `null` | INDEX_OUTSIDE_TOTAL | 0 | 14d17f5a8401 |
| A-C02-E09 | 503 | 476 | `null` | VFE_CLEAR | 0 | 73c8fc966197 |
| A-C02-E10 | 504 | 477 | `[]` | 已得 | 1 | 20781662e46c |
| A-C02-E11 | 505 | 478 | `[]` | 已得 | 1 | bd7bc5623032 |
| A-C02-E12 | 506 | 479 | `["EMPTY",null,null]` | 已得 | 1 | 951765921e30 |
| A-C04-E01 | 521 | 468 | `[16,1,672]` | 已得 | 1 | 4dcfd221f8f1 |
| A-C04-E02 | 522 | 469 | `["P1",384]` | 已得 | 1 | 3df92c42754a |
| A-C04-E03 | 523 | 470 | `[true,true,true]` | 已得 | 1 | 6bccc0e46607 |
| A-C04-E04 | 524 | 471 | `[4,8,4,true,true]` | 已得 | 1 | 429f87c00c35 |
| A-C04-E05 | 525 | 472 | `[16,2]` | 已得 | 1 | 44a8f4228bab |
| A-C04-E06 | 526 | 473 | `4660` | 已得 | 1 | 71bb58e3fe2a |
| A-C04-E07 | 527 | 474 | `[0,true,true]` | 已得 | 1 | a87c3ba4a8fe |
| A-C04-E08 | 528 | 475 | `[3,8]` | 已得 | 1 | 5217c48e2dbd |
| A-C04-E09 | 529 | 476 | `[7,3,8,4660]` | 已得 | 1 | dd945f93c731 |
| A-C04-E10 | 530 | 477 | `[0,31]` | 已得 | 1 | 2ebf7504d60e |
| A-C04-E11 | 531 | 478 | `[31]` | 已得 | 1 | c27b249a1d3c |
| A-C04-E12 | 532 | 479 | `["SUPPORTED",31,8796093022208]` | 已得 | 1 | 401c7d9ea33c |
| A-C10-E01 | 599 | 468 | `[16,1,672]` | 已得 | 1 | 3db8149da5a1 |
| A-C10-E02 | 600 | 469 | `["P0",384]` | 已得 | 1 | 9e5410599e4e |
| A-C10-E03 | 601 | 470 | `[true,true,true]` | 已得 | 1 | b02b92766a8b |
| A-C10-E04 | 602 | 471 | `null` | TRUNCATED_SCALAR | 0 | 86f49391d7e8 |
| A-C10-E05 | 603 | 472 | `null` | TRUNCATED_SCALAR | 0 | 191a466ef854 |
| A-C10-E06 | 604 | 473 | `null` | TRUNCATED_SCALAR | 0 | d9b2ddec8c76 |
| A-C10-E07 | 605 | 474 | `null` | UPSTREAM_ABSENT | 0 | 24dbb4491e8c |
| A-C10-E08 | 606 | 475 | `null` | UPSTREAM_ABSENT | 0 | 0be54c224153 |
| A-C10-E09 | 607 | 476 | `null` | UPSTREAM_ABSENT | 0 | 2d40e6efac06 |
| A-C10-E10 | 608 | 477 | `null` | TRUNCATED_SCALAR | 0 | f20179e42004 |
| A-C10-E11 | 609 | 478 | `null` | TRUNCATED_SCALAR | 0 | 85334d8d0b2f |
| A-C10-E12 | 610 | 479 | `null` | UPSTREAM_ABSENT | 0 | 533c88da7a0d |
| A-C18-E01 | 703 | 468 | `[16,1,672]` | 已得 | 1 | c7a2b5914617 |
| A-C18-E02 | 704 | 469 | `["P1",384]` | 已得 | 1 | 15ec4135d356 |
| A-C18-E03 | 705 | 470 | `[true,true,true]` | 已得 | 1 | 61482449973f |
| A-C18-E04 | 706 | 471 | `[4,8,4,true,true]` | 已得 | 1 | a30122695a4a |
| A-C18-E05 | 707 | 472 | `[16,2]` | 已得 | 1 | 8982dea7220e |
| A-C18-E06 | 708 | 473 | `4660` | 已得 | 1 | 367b3c3257fe |
| A-C18-E07 | 709 | 474 | `[1,true,true]` | 已得 | 1 | f2e8b5772ec1 |
| A-C18-E08 | 710 | 475 | `[3,10]` | 已得 | 1 | 3a11e24fc34c |
| A-C18-E09 | 711 | 476 | `[7,3,10,4660]` | 已得 | 1 | 79ad1add4fbd |
| A-C18-E10 | 712 | 477 | `null` | SCALAR_WITNESS_MISSING | 0 | 390137cf34b6 |
| A-C18-E11 | 713 | 478 | `[2]` | 已得 | 1 | 0d9a6c21f920 |
| A-C18-E12 | 714 | 479 | `null` | UPSTREAM_ABSENT | 0 | 8a66f24ee847 |
| B-C02-E01 | 469 | 467 | `[16,1,672]` | 已得 | 1 | e5587daa0c54 |
| B-C02-E02 | 489 | 487 | `["P0",384]` | 已得 | 1 | 9203a56a615f |
| B-C02-E03 | 509 | 507 | `[false,false,false]` | 已得 | 1 | b40c67b456bf |
| B-C02-E04 | 529 | 527 | `[0,0,0,true,true]` | 已得 | 1 | 9ca43c90036c |
| B-C02-E05 | 549 | 547 | `[16,2]` | 已得 | 1 | 29e3abfe70f5 |
| B-C02-E06 | 569 | 567 | `4660` | 已得 | 1 | 3ee8a93d12c6 |
| B-C02-E07 | 589 | 587 | `[0,false,false]` | 已得 | 1 | 126946b846a0 |
| B-C02-E08 | 609 | 607 | `null` | INDEX_OUTSIDE_TOTAL | 0 | 14d17f5a8401 |
| B-C02-E09 | 629 | 627 | `null` | VFE_CLEAR | 0 | 73c8fc966197 |
| B-C02-E10 | 649 | 647 | `[]` | 已得 | 1 | 20781662e46c |
| B-C02-E11 | 669 | 667 | `[]` | 已得 | 1 | bd7bc5623032 |
| B-C02-E12 | 689 | 687 | `["EMPTY",null,null]` | 已得 | 1 | 951765921e30 |
| B-C04-E01 | 471 | 467 | `[16,1,672]` | 已得 | 1 | 4dcfd221f8f1 |
| B-C04-E02 | 491 | 487 | `["P1",384]` | 已得 | 1 | 3df92c42754a |
| B-C04-E03 | 511 | 507 | `[true,true,true]` | 已得 | 1 | 6bccc0e46607 |
| B-C04-E04 | 531 | 527 | `[4,8,4,true,true]` | 已得 | 1 | 429f87c00c35 |
| B-C04-E05 | 551 | 547 | `[16,2]` | 已得 | 1 | 44a8f4228bab |
| B-C04-E06 | 571 | 567 | `4660` | 已得 | 1 | 71bb58e3fe2a |
| B-C04-E07 | 591 | 587 | `[0,true,true]` | 已得 | 1 | a87c3ba4a8fe |
| B-C04-E08 | 611 | 607 | `[3,8]` | 已得 | 1 | 5217c48e2dbd |
| B-C04-E09 | 631 | 627 | `[7,3,8,4660]` | 已得 | 1 | dd945f93c731 |
| B-C04-E10 | 651 | 647 | `[0,31]` | 已得 | 1 | 2ebf7504d60e |
| B-C04-E11 | 671 | 667 | `[31]` | 已得 | 1 | c27b249a1d3c |
| B-C04-E12 | 691 | 687 | `["SUPPORTED",31,8796093022208]` | 已得 | 1 | 401c7d9ea33c |
| B-C10-E01 | 477 | 467 | `[16,1,672]` | 已得 | 1 | 3db8149da5a1 |
| B-C10-E02 | 497 | 487 | `["P0",384]` | 已得 | 1 | 9e5410599e4e |
| B-C10-E03 | 517 | 507 | `[true,true,true]` | 已得 | 1 | b02b92766a8b |
| B-C10-E04 | 537 | 527 | `null` | TRUNCATED_SCALAR | 0 | 86f49391d7e8 |
| B-C10-E05 | 557 | 547 | `null` | TRUNCATED_SCALAR | 0 | 191a466ef854 |
| B-C10-E06 | 577 | 567 | `null` | TRUNCATED_SCALAR | 0 | d9b2ddec8c76 |
| B-C10-E07 | 597 | 587 | `null` | UPSTREAM_ABSENT | 0 | 24dbb4491e8c |
| B-C10-E08 | 617 | 607 | `null` | UPSTREAM_ABSENT | 0 | 0be54c224153 |
| B-C10-E09 | 637 | 627 | `null` | UPSTREAM_ABSENT | 0 | 2d40e6efac06 |
| B-C10-E10 | 657 | 647 | `null` | TRUNCATED_SCALAR | 0 | f20179e42004 |
| B-C10-E11 | 677 | 667 | `null` | TRUNCATED_SCALAR | 0 | 85334d8d0b2f |
| B-C10-E12 | 697 | 687 | `null` | UPSTREAM_ABSENT | 0 | 533c88da7a0d |
| B-C18-E01 | 485 | 467 | `[16,1,672]` | 已得 | 1 | c7a2b5914617 |
| B-C18-E02 | 505 | 487 | `["P1",384]` | 已得 | 1 | 15ec4135d356 |
| B-C18-E03 | 525 | 507 | `[true,true,true]` | 已得 | 1 | 61482449973f |
| B-C18-E04 | 545 | 527 | `[4,8,4,true,true]` | 已得 | 1 | a30122695a4a |
| B-C18-E05 | 565 | 547 | `[16,2]` | 已得 | 1 | 8982dea7220e |
| B-C18-E06 | 585 | 567 | `4660` | 已得 | 1 | 367b3c3257fe |
| B-C18-E07 | 605 | 587 | `[1,true,true]` | 已得 | 1 | f2e8b5772ec1 |
| B-C18-E08 | 625 | 607 | `[3,10]` | 已得 | 1 | 3a11e24fc34c |
| B-C18-E09 | 645 | 627 | `[7,3,10,4660]` | 已得 | 1 | 79ad1add4fbd |
| B-C18-E10 | 665 | 647 | `null` | SCALAR_WITNESS_MISSING | 0 | 390137cf34b6 |
| B-C18-E11 | 685 | 667 | `[2]` | 已得 | 1 | 0d9a6c21f920 |
| B-C18-E12 | 705 | 687 | `null` | UPSTREAM_ABSENT | 0 | 8a66f24ee847 |

原生回读与两图各自末行。

```json
{"record":{"short12":"30d318b531e9","return":{"ordinal":823,"physical":824,"utc":"2026-12-28T01:24:28.443Z","sha256_short12":"04bfb64a4164"},"counts":[96,70,26,70],"at":"2026-12-28T09:24:28.430212+08:00"},"ends":{"A":{"lines":[715,715],"five":[640,1,0,0,"9d9bf7704cf8"]},"B":{"lines":[708,708],"five":[2,1,0,0,"412ca345ccf7"]}}}
```

M250 终签 2026-12-28T09:26:07.428908+08:00　MYOS2-LEAD-002-CODEX-EXEC-110。
