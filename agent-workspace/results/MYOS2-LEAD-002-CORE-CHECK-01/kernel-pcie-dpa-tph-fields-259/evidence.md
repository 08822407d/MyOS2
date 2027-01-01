---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259
batch: 259
phase: 2
record_type: pcie_dpa_tph_evidence
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields.md
- agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/313-kernel-pci-msi-msix-layouts-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md
status: final
open_questions:
- R254-01、R255-02、R258-01、R258-02、R258-03 与三个原 D00 待独审复判。
- 活动构建、同一端口的配置实读及采用须另有原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-119
author_task_id: 01a2c140-2ed1-7902-8939-e7c8c74ffecf
turn_id: 01a2c140-3a7d-7c51-820d-6ca12463aa4a
signed_at: '2026-12-29T18:26:45.431229+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 575
  physical: 576
  utc: '2026-12-29T10:24:48.075Z'
  sha256_short12: f1a685f698d9
P13:
  native: &id001
    ordinal: 583
    physical: 584
    utc: '2026-12-29T10:25:00.194Z'
    sha256_short12: 572f28e7c625
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 439998
  - 439381
  - 0
  - 502
  - 339
  - 440500
  total:
  - 26630000
  - 26194014
  - 0
  - 55357
  - 9465
  - 26685357
  peak_native: *id001
  peak_last:
  - 439998
  - 439381
  - 0
  - 502
  - 339
  - 440500
  peak_total:
  - 26630000
  - 26194014
  - 0
  - 55357
  - 9465
  - 26685357
  context_window: 475000
sample_sha256_short12: ce71662b8014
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
source_uses:
  frozen_graphs: &id004
    A:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml
      version: 第259批作者定稿
      blob: 0c48fcf23ad7
      five:
      - 199484
      - 1443
      - 0
      - 0
      - 41ec36f6959d
      actual_physical_lines: &id002
      - 1185
      - 1443
    B:
      path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot
      version: 第259批作者定稿
      blob: 800be8cddfab
      five:
      - 246839
      - 1427
      - 0
      - 0
      - 0ca4668c7a43
      actual_physical_lines: &id003
      - 1168
      - 1426
  fixed_T:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields.md
    version: EXEC-119 作者冻结
    blob: 447d06091540
    sha256_short12: cd029bcf3455
    key: 已冻主件
    used_at: 核对主件汇总和二十案收束值
    lines:
    - 1
    - 1609
    byte_range:
    - 0
    - 138658
    five:
    - 138658
    - 1609
    - 0
    - 0
    - cd029bcf3455
  concrete_graph_cell_bounds:
    A:
      take_lines: *id002
      first_cell:
        lines:
        - 1185
        - 1185
        byte_range:
        - 25620
        - 26287
        five:
        - 667
        - 0
        - 0
        - 0
        - 598c9ada08bc
      last_cell:
        lines:
        - 1443
        - 1443
        byte_range:
        - 198287
        - 199483
        five:
        - 1196
        - 0
        - 0
        - 0
        - cfd57b77fa32
    B:
      take_lines: *id003
      first_cell:
        lines:
        - 1168
        - 1168
        byte_range:
        - 24707
        - 25515
        five:
        - 808
        - 0
        - 0
        - 0
        - c92232cb54c1
      last_cell:
        lines:
        - 1426
        - 1426
        byte_range:
        - 245390
        - 246834
        five:
        - 1444
        - 0
        - 0
        - 0
        - 498a829030a4
  case_and_edge_basis:
    given_rows:
      C01:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C01
        used_at: 合同给值行
        lines:
        - 384
        - 384
        byte_range:
        - 37308
        - 37363
        five:
        - 55
        - 1
        - 0
        - 0
        - 18009098d084
      C02:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C02
        used_at: 合同给值行
        lines:
        - 385
        - 385
        byte_range:
        - 37363
        - 37418
        five:
        - 55
        - 1
        - 0
        - 0
        - 257103c7e72d
      C03:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C03
        used_at: 合同给值行
        lines:
        - 386
        - 386
        byte_range:
        - 37418
        - 37474
        five:
        - 56
        - 1
        - 0
        - 0
        - f6a3c8164e2f
      C04:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C04
        used_at: 合同给值行
        lines:
        - 387
        - 387
        byte_range:
        - 37474
        - 37529
        five:
        - 55
        - 1
        - 0
        - 0
        - 42748982263b
      C05:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C05
        used_at: 合同给值行
        lines:
        - 388
        - 388
        byte_range:
        - 37529
        - 37577
        five:
        - 48
        - 1
        - 0
        - 0
        - 59eba03bf222
      C06:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C06
        used_at: 合同给值行
        lines:
        - 389
        - 389
        byte_range:
        - 37577
        - 37632
        five:
        - 55
        - 1
        - 0
        - 0
        - 13ed937e32fb
      C07:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C07
        used_at: 合同给值行
        lines:
        - 390
        - 390
        byte_range:
        - 37632
        - 37687
        five:
        - 55
        - 1
        - 0
        - 0
        - f36e0a3bada7
      C08:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C08
        used_at: 合同给值行
        lines:
        - 391
        - 391
        byte_range:
        - 37687
        - 37742
        five:
        - 55
        - 1
        - 0
        - 0
        - c69438583743
      C09:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C09
        used_at: 合同给值行
        lines:
        - 392
        - 392
        byte_range:
        - 37742
        - 37797
        five:
        - 55
        - 1
        - 0
        - 0
        - 8ed9be0f0b65
      C10:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C10
        used_at: 合同给值行
        lines:
        - 393
        - 393
        byte_range:
        - 37797
        - 37852
        five:
        - 55
        - 1
        - 0
        - 0
        - 40cbc2259826
      C11:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C11
        used_at: 合同给值行
        lines:
        - 394
        - 394
        byte_range:
        - 37852
        - 37907
        five:
        - 55
        - 1
        - 0
        - 0
        - b40518b64211
      C12:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C12
        used_at: 合同给值行
        lines:
        - 395
        - 395
        byte_range:
        - 37907
        - 37961
        five:
        - 54
        - 1
        - 0
        - 0
        - beca3d618f65
      C13:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C13
        used_at: 合同给值行
        lines:
        - 396
        - 396
        byte_range:
        - 37961
        - 38009
        five:
        - 48
        - 1
        - 0
        - 0
        - ad0810f20fbb
      C14:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C14
        used_at: 合同给值行
        lines:
        - 397
        - 397
        byte_range:
        - 38009
        - 38063
        five:
        - 54
        - 1
        - 0
        - 0
        - 7eb8cb3fdb49
      C15:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C15
        used_at: 合同给值行
        lines:
        - 398
        - 398
        byte_range:
        - 38063
        - 38118
        five:
        - 55
        - 1
        - 0
        - 0
        - b84c076a1e01
      C16:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C16
        used_at: 合同给值行
        lines:
        - 399
        - 399
        byte_range:
        - 38118
        - 38166
        five:
        - 48
        - 1
        - 0
        - 0
        - 92401f9edfe1
      C17:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C17
        used_at: 合同给值行
        lines:
        - 400
        - 400
        byte_range:
        - 38166
        - 38220
        five:
        - 54
        - 1
        - 0
        - 0
        - 01d04ae0b708
      C18:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C18
        used_at: 合同给值行
        lines:
        - 401
        - 401
        byte_range:
        - 38220
        - 38267
        five:
        - 47
        - 1
        - 0
        - 0
        - 0507dd7df305
      C19:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C19
        used_at: 合同给值行
        lines:
        - 402
        - 402
        byte_range:
        - 38267
        - 38323
        five:
        - 56
        - 1
        - 0
        - 0
        - 1338ed7db135
      C20:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: C20
        used_at: 合同给值行
        lines:
        - 403
        - 403
        byte_range:
        - 38323
        - 38379
        five:
        - 56
        - 1
        - 0
        - 0
        - 9a858dd6f437
    edge_definitions:
      E01:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E01
        used_at: 候选边骨架和消费顺序
        lines:
        - 409
        - 409
        byte_range:
        - 38982
        - 39165
        five:
        - 183
        - 1
        - 0
        - 0
        - e71da9902dfd
      E02:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E02
        used_at: 候选边骨架和消费顺序
        lines:
        - 410
        - 410
        byte_range:
        - 39165
        - 39330
        five:
        - 165
        - 1
        - 0
        - 0
        - 43e5a4cddcbe
      E03:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E03
        used_at: 候选边骨架和消费顺序
        lines:
        - 411
        - 411
        byte_range:
        - 39330
        - 39501
        five:
        - 171
        - 1
        - 0
        - 0
        - cf8d59868996
      E04:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E04
        used_at: 候选边骨架和消费顺序
        lines:
        - 412
        - 412
        byte_range:
        - 39501
        - 39689
        five:
        - 188
        - 1
        - 0
        - 0
        - 5550debea41a
      E05:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E05
        used_at: 候选边骨架和消费顺序
        lines:
        - 413
        - 413
        byte_range:
        - 39689
        - 39820
        five:
        - 131
        - 1
        - 0
        - 0
        - 662ac64599ca
      E06:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E06
        used_at: 候选边骨架和消费顺序
        lines:
        - 414
        - 414
        byte_range:
        - 39820
        - 40011
        five:
        - 191
        - 1
        - 0
        - 0
        - dd55a3286bfa
      E07:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E07
        used_at: 候选边骨架和消费顺序
        lines:
        - 415
        - 415
        byte_range:
        - 40011
        - 40224
        five:
        - 213
        - 1
        - 0
        - 0
        - f681a43d0dbb
      E08:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E08
        used_at: 候选边骨架和消费顺序
        lines:
        - 416
        - 416
        byte_range:
        - 40224
        - 40386
        five:
        - 162
        - 1
        - 0
        - 0
        - 4e5559207b2d
      E09:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E09
        used_at: 候选边骨架和消费顺序
        lines:
        - 417
        - 417
        byte_range:
        - 40386
        - 40564
        five:
        - 178
        - 1
        - 0
        - 0
        - 80b21a13aba3
      E10:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E10
        used_at: 候选边骨架和消费顺序
        lines:
        - 418
        - 418
        byte_range:
        - 40564
        - 40770
        five:
        - 206
        - 1
        - 0
        - 0
        - 710f03aae4fd
      E11:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E11
        used_at: 候选边骨架和消费顺序
        lines:
        - 419
        - 419
        byte_range:
        - 40770
        - 41007
        five:
        - 237
        - 1
        - 0
        - 0
        - ec352dbee720
      E12:
        path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
        ref: refs/heads/agent/MYOS2-LEAD-002
        version_short12: 245bc71e301a
        blob: 84c7e249d9db
        key: E12
        used_at: 候选边骨架和消费顺序
        lines:
        - 420
        - 420
        byte_range:
        - 41007
        - 41250
        five:
        - 243
        - 1
        - 0
        - 0
        - ce001d06cd2b
    source_slots:
      Q01:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_EXT_CAP_ID
        used_at: 头 ID 低 16 位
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
        consumer:
        - E03
      Q02:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_EXT_CAP_VER
        used_at: 头版本第 16–19 位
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
        consumer:
        - E03
      Q03:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_EXT_CAP_NEXT
        used_at: 头 next 第 31–20 位并清低二位
        lines:
        - 706
        - 706
        byte_range:
        - 38786
        - 38845
        five:
        - 59
        - 1
        - 0
        - 2
        - 68b5e0b14bcd
        consumer:
        - E03
      Q04:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_EXT_CAP_ID_DPA
        used_at: DPA 扩展能力 ID 0x16
        lines:
        - 729
        - 729
        byte_range:
        - 40164
        - 40228
        five:
        - 64
        - 1
        - 0
        - 3
        - e9fcf9cf2671
        consumer:
        - E03
      Q05:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_EXT_CAP_ID_TPH
        used_at: TPH 扩展能力 ID 0x17
        lines:
        - 730
        - 730
        byte_range:
        - 40228
        - 40281
        five:
        - 53
        - 1
        - 0
        - 3
        - 26c8d970bd2f
        consumer:
        - E03
      Q06:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_DPA_CAP
        used_at: DPA 能力字相对偏移 4 字节
        lines:
        - 1013
        - 1013
        byte_range:
        - 55042
        - 55092
        five:
        - 50
        - 1
        - 0
        - 4
        - e92d19e54101
        consumer:
        - E04
      Q07:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_DPA_CAP_SUBSTATE_MASK
        used_at: 低五位是子状态数减一
        lines:
        - 1014
        - 1014
        byte_range:
        - 55092
        - 55155
        five:
        - 63
        - 1
        - 0
        - 3
        - 733a1017ecb0
        consumer:
        - E05
        - E06
      Q08:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_DPA_BASE_SIZEOF
        used_at: DPA 空子状态基线 16 字节
        lines:
        - 1015
        - 1015
        byte_range:
        - 55155
        - 55215
        five:
        - 60
        - 1
        - 0
        - 3
        - 9552637e289e
        consumer:
        - E07
      Q09:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_CAP
        used_at: TPH 能力字相对偏移 4 字节
        lines:
        - 1018
        - 1018
        byte_range:
        - 55237
        - 55287
        five:
        - 50
        - 1
        - 0
        - 4
        - 6c85fcc9ce1b
        consumer:
        - E08
      Q10:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_CAP_LOC_MASK
        used_at: TPH 位置保持第 9、10 位的原位编码
        lines:
        - 1019
        - 1019
        byte_range:
        - 55287
        - 55344
        five:
        - 57
        - 1
        - 0
        - 3
        - e876e9dcadf7
        consumer:
        - E09
      Q11:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_LOC_NONE
        used_at: 位置 0 不指定位置
        lines:
        - 1020
        - 1020
        byte_range:
        - 55344
        - 55396
        five:
        - 52
        - 1
        - 0
        - 3
        - 097c64e50916
        consumer:
        - E09
      Q12:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_LOC_CAP
        used_at: 位置 0x200 为能力内
        lines:
        - 1021
        - 1021
        byte_range:
        - 55396
        - 55449
        five:
        - 53
        - 1
        - 0
        - 3
        - 346165862b76
        consumer:
        - E09
      Q13:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_LOC_MSIX
        used_at: 位置 0x400 指向 MSI-X
        lines:
        - 1022
        - 1022
        byte_range:
        - 55449
        - 55498
        five:
        - 49
        - 1
        - 0
        - 3
        - c3f6bb39d458
        consumer:
        - E09
      Q14:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_CAP_ST_MASK
        used_at: ST 取第 16–26 位的掩码
        lines:
        - 1023
        - 1023
        byte_range:
        - 55498
        - 55558
        five:
        - 60
        - 1
        - 0
        - 3
        - e4dd8f01aec5
        consumer:
        - E10
      Q15:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_CAP_ST_SHIFT
        used_at: ST 原字段向右移 16 位
        lines:
        - 1024
        - 1024
        byte_range:
        - 55558
        - 55612
        five:
        - 54
        - 1
        - 0
        - 3
        - 54d507ed1b98
        consumer:
        - E10
      Q16:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: PCI_TPH_BASE_SIZEOF
        used_at: TPH 无 ST 表基线 12 字节
        lines:
        - 1025
        - 1025
        byte_range:
        - 55612
        - 55673
        five:
        - 61
        - 1
        - 0
        - 3
        - 02041ce58d0d
        consumer:
        - E11
      O01:
        path: mykernel/include/uapi/asm-generic/pci_regs.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: c94ea649681d
        key: O01
        used_at: 配置容量口径
        lines:
        - 29
        - 30
        byte_range:
        - 808
        - 880
        five:
        - 72
        - 2
        - 0
        - 7
        - 8dd67be98239
        consumer:
        - E01
      O09:
        path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: 101d49bbd30f
        key: O09
        used_at: 包含 UAPI 类型
        lines:
        - 11
        - 11
        byte_range:
        - 225
        - 264
        five:
        - 39
        - 1
        - 0
        - 0
        - 2074b91d0f6e
        consumer:
        - u32/u16/u8 type basis
      O10:
        path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: 101d49bbd30f
        key: O10
        used_at: 非汇编类型别名
        lines:
        - 13
        - 19
        byte_range:
        - 265
        - 409
        five:
        - 144
        - 7
        - 0
        - 19
        - 32898b06262b
        consumer:
        - u32/u16/u8 type basis
      O11:
        path: mykernel/include/uapi/asm-generic/int-ll64.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: 14802a5ae5f4
        key: O11
        used_at: 非汇编条件
        lines:
        - 14
        - 14
        byte_range:
        - 296
        - 318
        five:
        - 22
        - 1
        - 0
        - 1
        - 740c8ad71275
        consumer:
        - u32/u16/u8 type basis
      O12:
        path: mykernel/include/uapi/asm-generic/int-ll64.h
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: 14802a5ae5f4
        key: O12
        used_at: 底层无符号类型
        lines:
        - 20
        - 27
        byte_range:
        - 442
        - 624
        five:
        - 182
        - 8
        - 0
        - 20
        - 54017a85a9cc
        consumer:
        - u32/u16/u8 type basis
  source_by_window:
    Q01:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID
      used_at: 头 ID 低 16 位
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
    Q02:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_EXT_CAP_VER
      used_at: 头版本第 16–19 位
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
    Q03:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_EXT_CAP_NEXT
      used_at: 头 next 第 31–20 位并清低二位
      lines:
      - 706
      - 706
      byte_range:
      - 38786
      - 38845
      five:
      - 59
      - 1
      - 0
      - 2
      - 68b5e0b14bcd
    Q04:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_DPA
      used_at: DPA 扩展能力 ID 0x16
      lines:
      - 729
      - 729
      byte_range:
      - 40164
      - 40228
      five:
      - 64
      - 1
      - 0
      - 3
      - e9fcf9cf2671
    Q05:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_TPH
      used_at: TPH 扩展能力 ID 0x17
      lines:
      - 730
      - 730
      byte_range:
      - 40228
      - 40281
      five:
      - 53
      - 1
      - 0
      - 3
      - 26c8d970bd2f
    Q06:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_DPA_CAP
      used_at: DPA 能力字相对偏移 4 字节
      lines:
      - 1013
      - 1013
      byte_range:
      - 55042
      - 55092
      five:
      - 50
      - 1
      - 0
      - 4
      - e92d19e54101
    Q07:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_DPA_CAP_SUBSTATE_MASK
      used_at: 低五位是子状态数减一
      lines:
      - 1014
      - 1014
      byte_range:
      - 55092
      - 55155
      five:
      - 63
      - 1
      - 0
      - 3
      - 733a1017ecb0
    Q08:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_DPA_BASE_SIZEOF
      used_at: DPA 空子状态基线 16 字节
      lines:
      - 1015
      - 1015
      byte_range:
      - 55155
      - 55215
      five:
      - 60
      - 1
      - 0
      - 3
      - 9552637e289e
    Q09:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP
      used_at: TPH 能力字相对偏移 4 字节
      lines:
      - 1018
      - 1018
      byte_range:
      - 55237
      - 55287
      five:
      - 50
      - 1
      - 0
      - 4
      - 6c85fcc9ce1b
    Q10:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP_LOC_MASK
      used_at: TPH 位置保持第 9、10 位的原位编码
      lines:
      - 1019
      - 1019
      byte_range:
      - 55287
      - 55344
      five:
      - 57
      - 1
      - 0
      - 3
      - e876e9dcadf7
    Q11:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_LOC_NONE
      used_at: 位置 0 不指定位置
      lines:
      - 1020
      - 1020
      byte_range:
      - 55344
      - 55396
      five:
      - 52
      - 1
      - 0
      - 3
      - 097c64e50916
    Q12:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_LOC_CAP
      used_at: 位置 0x200 为能力内
      lines:
      - 1021
      - 1021
      byte_range:
      - 55396
      - 55449
      five:
      - 53
      - 1
      - 0
      - 3
      - 346165862b76
    Q13:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_LOC_MSIX
      used_at: 位置 0x400 指向 MSI-X
      lines:
      - 1022
      - 1022
      byte_range:
      - 55449
      - 55498
      five:
      - 49
      - 1
      - 0
      - 3
      - c3f6bb39d458
    Q14:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_MASK
      used_at: ST 取第 16–26 位的掩码
      lines:
      - 1023
      - 1023
      byte_range:
      - 55498
      - 55558
      five:
      - 60
      - 1
      - 0
      - 3
      - e4dd8f01aec5
    Q15:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_SHIFT
      used_at: ST 原字段向右移 16 位
      lines:
      - 1024
      - 1024
      byte_range:
      - 55558
      - 55612
      five:
      - 54
      - 1
      - 0
      - 3
      - 54d507ed1b98
    Q16:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_BASE_SIZEOF
      used_at: TPH 无 ST 表基线 12 字节
      lines:
      - 1025
      - 1025
      byte_range:
      - 55612
      - 55673
      five:
      - 61
      - 1
      - 0
      - 3
      - 02041ce58d0d
    O01:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: O01
      used_at: 配置容量口径
      lines:
      - 29
      - 30
      byte_range:
      - 808
      - 880
      five:
      - 72
      - 2
      - 0
      - 7
      - 8dd67be98239
    O02:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: O02
      used_at: DPA 定义标题
      lines:
      - 1012
      - 1012
      byte_range:
      - 55010
      - 55042
      five:
      - 32
      - 1
      - 0
      - 1
      - 71de9a9fdd01
    O03:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: O03
      used_at: TPH 定义标题
      lines:
      - 1017
      - 1017
      byte_range:
      - 55216
      - 55237
      five:
      - 21
      - 1
      - 0
      - 1
      - 98c5cd74732f
    O04:
      path: mykernel/drivers/pci/probe.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e808a2e9aa98
      key: O04
      used_at: 扩展大小辅助体的失败退路
      lines:
      - 40
      - 46
      byte_range:
      - 1161
      - 1356
      five:
      - 195
      - 7
      - 0
      - 5
      - 28f354375e70
    O05:
      path: mykernel/drivers/pci/probe.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e808a2e9aa98
      key: O05
      used_at: 扩展辅助体的注释检查和长容量返回
      lines:
      - 47
      - 51
      byte_range:
      - 1356
      - 1490
      five:
      - 134
      - 5
      - 0
      - 4
      - 8e991a03111c
    O06:
      path: mykernel/drivers/pci/probe.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e808a2e9aa98
      key: O06
      used_at: 已注释的探测入口
      lines:
      - 66
      - 70
      byte_range:
      - 1767
      - 1902
      five:
      - 135
      - 5
      - 0
      - 5
      - c7f6d1e456f1
    O07:
      path: mykernel/drivers/pci/probe.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e808a2e9aa98
      key: O07
      used_at: 活动入口给短容量
      lines:
      - 73
      - 78
      byte_range:
      - 1935
      - 2130
      five:
      - 195
      - 6
      - 0
      - 5
      - 15997cfc3fe4
    O08:
      path: mykernel/include/linux/device/pci.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: ea7f708f9879
      key: O08
      used_at: 两条扩展查找入口声明均为注释
      lines:
      - 1344
      - 1345
      byte_range:
      - 48870
      - 49000
      five:
      - 130
      - 2
      - 0
      - 2
      - ec6e64b61b19
    O09:
      path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 101d49bbd30f
      key: O09
      used_at: 包含 UAPI 类型
      lines:
      - 11
      - 11
      byte_range:
      - 225
      - 264
      five:
      - 39
      - 1
      - 0
      - 0
      - 2074b91d0f6e
    O10:
      path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 101d49bbd30f
      key: O10
      used_at: 非汇编类型别名
      lines:
      - 13
      - 19
      byte_range:
      - 265
      - 409
      five:
      - 144
      - 7
      - 0
      - 19
      - 32898b06262b
    O11:
      path: mykernel/include/uapi/asm-generic/int-ll64.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 14802a5ae5f4
      key: O11
      used_at: 非汇编条件
      lines:
      - 14
      - 14
      byte_range:
      - 296
      - 318
      five:
      - 22
      - 1
      - 0
      - 1
      - 740c8ad71275
    O12:
      path: mykernel/include/uapi/asm-generic/int-ll64.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 14802a5ae5f4
      key: O12
      used_at: 底层无符号类型
      lines:
      - 20
      - 27
      byte_range:
      - 442
      - 624
      five:
      - 182
      - 8
      - 0
      - 20
      - 54017a85a9cc
    O13:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6019436417ad
      key: O13
      used_at: 配置选项原文
      lines:
      - 16
      - 23
      byte_range:
      - 684
      - 926
      five:
      - 242
      - 8
      - 0
      - 5
      - 04510170d75f
    O14:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6019436417ad
      key: O14
      used_at: 编译选项版本探针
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
    O15:
      path: mykernel/debug/panic.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 2e9d5b195559
      key: O15
      used_at: panic 版本探针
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
  authors_license:
    path: mykernel/include/uapi/asm-generic/pci_regs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: c94ea649681d
    key: 源文件头
    used_at: GPL 源码许可与原署名登记
    lines:
    - 1
    - 5
    byte_range:
    - 0
    - 172
    five:
    - 172
    - 5
    - 0
    - 3
    - bcd4d98f6807
  relevant_older_contracts:
    '304':
      path: agent-workspace/lead/MYOS2-LEAD-002/304-kernel-pcie-extended-capability-headers-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 00f50aa9ad50
      key: 关联议题
      used_at: 区分扩展头、功率预算、MSI-X、VC、REBAR、链路速率
      lines:
      - 77
      - 77
      byte_range:
      - 4011
      - 4082
      five:
      - 71
      - 1
      - 0
      - 0
      - 75893fa57ea9
    '311':
      path: agent-workspace/lead/MYOS2-LEAD-002/311-kernel-pcie-power-budget-records-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 0c775f574de8
      key: 关联议题
      used_at: 区分扩展头、功率预算、MSI-X、VC、REBAR、链路速率
      lines:
      - 64
      - 64
      byte_range:
      - 3158
      - 3226
      five:
      - 68
      - 1
      - 0
      - 0
      - 2f6730736b90
    '313':
      path: agent-workspace/lead/MYOS2-LEAD-002/313-kernel-pci-msi-msix-layouts-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 3b21e0afd94e
      key: 关联议题
      used_at: 区分扩展头、功率预算、MSI-X、VC、REBAR、链路速率
      lines:
      - 72
      - 72
      byte_range:
      - 3339
      - 3391
      five:
      - 52
      - 1
      - 0
      - 0
      - ee763af607f8
    '318':
      path: agent-workspace/lead/MYOS2-LEAD-002/318-kernel-pcie-virtual-channel-resources-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: dc1b8d3df88c
      key: 关联议题
      used_at: 区分扩展头、功率预算、MSI-X、VC、REBAR、链路速率
      lines:
      - 64
      - 64
      byte_range:
      - 3077
      - 3145
      five:
      - 68
      - 1
      - 0
      - 0
      - aa7ec1f3367d
    '319':
      path: agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 7a9824dca3d2
      key: 关联议题
      used_at: 区分扩展头、功率预算、MSI-X、VC、REBAR、链路速率
      lines:
      - 64
      - 64
      byte_range:
      - 3086
      - 3159
      five:
      - 73
      - 1
      - 0
      - 0
      - 535181ac6fb8
    '328':
      path: agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md
      ref: refs/heads/agent/MYOS2-LEAD-002
      version_short12: 245bc71e301a
      blob: 0736506c3bf9
      key: 关联议题
      used_at: 区分扩展头、功率预算、MSI-X、VC、REBAR、链路速率
      lines:
      - 186
      - 186
      byte_range:
      - 15989
      - 16057
      five:
      - 68
      - 1
      - 0
      - 0
      - 4edfa616fcfa
  version_probe_origins:
    CF.time:
      source:
        path: mykernel/scripts/options_flags.cmake
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: 6019436417ad
        key: CF
        used_at: 按固定 ref 核版本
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
      literal: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
      compared_at: '2026-12-29T18:11:28.952794+08:00'
    CF.live:
      source:
        path: mykernel/scripts/options_flags.cmake
        ref: refs/remotes/origin/master
        version_short12: 265f8a5a04cd
        blob: 6019436417ad
        key: CF
        used_at: 按固定 ref 核版本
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
      literal: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
      compared_at: '2026-12-29T18:11:28.952826+08:00'
    CF.historical:
      source:
        path: mykernel/scripts/options_flags.cmake
        ref: refs/heads/master
        version_short12: e8e60cd19540
        blob: 69f129d529fe
        key: CF
        used_at: 按固定 ref 核版本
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
      literal: "\t-m64 -mcmodel=large -fPIE \\\n"
      compared_at: '2026-12-29T18:11:28.955163+08:00'
    PN.time:
      source:
        path: mykernel/debug/panic.c
        ref: refs/remotes/origin/time
        version_short12: a039d9803ade
        blob: 2e9d5b195559
        key: PN
        used_at: 按固定 ref 核版本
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
      literal: "\tthis_cpu = smp_processor_id();\n"
      compared_at: '2026-12-29T18:11:28.955221+08:00'
    PN.live:
      source:
        path: mykernel/debug/panic.c
        ref: refs/remotes/origin/master
        version_short12: 265f8a5a04cd
        blob: 2e9d5b195559
        key: PN
        used_at: 按固定 ref 核版本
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
      literal: "\tthis_cpu = smp_processor_id();\n"
      compared_at: '2026-12-29T18:11:28.955287+08:00'
    PN.historical:
      source:
        path: mykernel/debug/panic.c
        ref: refs/heads/master
        version_short12: e8e60cd19540
        blob: a66882bf491d
        key: PN
        used_at: 按固定 ref 核版本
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
      literal: "\tthis_cpu = raw_smp_processor_id();\n"
      compared_at: '2026-12-29T18:11:28.957881+08:00'
current_graph_counts:
- 480
- 236
- 244
- 236
specified_sample_counts:
- 96
- 50
- 46
- 50
actual_frozen_graphs: *id004
current_P6: 16/16/0
ordinary_source_locations: 15
---

# 源码与双图逐格证据

以给定同一功能视图为边界。A 固定格使用 YAML 内嵌 JSON。B 的物理箭头给出各案两端，sample 属性须先解 DOT 字符串再解 JSON。A 的载荷坐标覆盖 JSON 对象，B 的载荷坐标覆盖含外层引号的实际属性字节。整行含行尾签与载荷签均可重算。两侧原键、辅助端点、已访、未访、首因、值类型和事件按各自定稿重开。

本批直接测试模型取值是 20 案、双侧 480/236/244/236。指定 C03、C09、C16、C20 双侧 96/50/46/50。四数依次为候选格、有值格、无值格与结果事件。false 和 0 保持有值。固定头与普通字节输入分开，设备活动状态留在技术待证。

## 当前图坐标与原格

~~~yaml
cells:
  "C01.E01": {"A":{"key":"/cells/C01/E01","physical_line":1185,"whole_line_sha256_short12":"641ea93180f0","payload":{"lines":[1185,1185],"byte_range":[25620,26287],"five":[667,0,0,0,"598c9ada08bc"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C01/B","/cases/C01/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"875c11860205","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"}},"B":{"key":"edge:C01_E01.sample","physical_line":1168,"whole_line_sha256_short12":"5debbdd27e12","payload":{"lines":[1168,1168],"byte_range":[24707,25515],"five":[808,0,0,0,"c92232cb54c1"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C01.given/B","node:C01.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"875c11860205","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E02": {"A":{"key":"/cells/C01/E02","physical_line":1186,"whole_line_sha256_short12":"72048a075038","payload":{"lines":[1186,1186],"byte_range":[26297,26869],"five":[572,0,0,0,"5d4624024686"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E01/output","/cases/C01/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"B":{"key":"edge:C01_E02.sample","physical_line":1169,"whole_line_sha256_short12":"9c246fa00aeb","payload":{"lines":[1169,1169],"byte_range":[25568,26260],"five":[692,0,0,0,"8213efdee832"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C01_E01.sample/output","node:C01.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E03": {"A":{"key":"/cells/C01/E03","physical_line":1187,"whole_line_sha256_short12":"27e069483b99","payload":{"lines":[1187,1187],"byte_range":[26879,27986],"five":[1107,0,0,0,"1a9c3c97c014"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"B":{"key":"edge:C01_E03.sample","physical_line":1170,"whole_line_sha256_short12":"75720b35d782","payload":{"lines":[1170,1170],"byte_range":[26317,27656],"five":[1339,0,0,0,"8cb517895878"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C01_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E04": {"A":{"key":"/cells/C01/E04","physical_line":1188,"whole_line_sha256_short12":"07f71179b45a","payload":{"lines":[1188,1188],"byte_range":[27996,28844],"five":[848,0,0,0,"5b88546064d8"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E03/output","E 源码索引 Q06","/cases/C01/N","/cases/C01/B","/cases/C01/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"d26c061ce735","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":0,"unit":null}},"B":{"key":"edge:C01_E04.sample","physical_line":1171,"whole_line_sha256_short12":"720f224aa488","payload":{"lines":[1171,1171],"byte_range":[27715,28747],"five":[1032,0,0,0,"9f289fb92083"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["edge:C01_E03.sample/output","E 源码索引 Q06","node:C01.given/N","node:C01.given/B","node:C01.given/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"d26c061ce735","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":0,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E05": {"A":{"key":"/cells/C01/E05","physical_line":1189,"whole_line_sha256_short12":"57e842fcce13","payload":{"lines":[1189,1189],"byte_range":[28854,29412],"five":[558,0,0,0,"6166f07e898f"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E04/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"d26c061ce735","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":0,"unit":null}},"B":{"key":"edge:C01_E05.sample","physical_line":1172,"whole_line_sha256_short12":"f014a7e0c1bd","payload":{"lines":[1172,1172],"byte_range":[28807,29475],"five":[668,0,0,0,"1964b0602b29"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["edge:C01_E04.sample/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"d26c061ce735","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":0,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E06": {"A":{"key":"/cells/C01/E06","physical_line":1190,"whole_line_sha256_short12":"8eee741ca1aa","payload":{"lines":[1190,1190],"byte_range":[29422,30273],"five":[851,0,0,0,"3a5973fda19d"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E05/output","E 源码索引 Q07","/cases/C01/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"98b78844a7e6","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":1,"unit":"substates"},"k":{"type":"unsigned integer","value":0,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null}},"B":{"key":"edge:C01_E06.sample","physical_line":1173,"whole_line_sha256_short12":"b2075277103a","payload":{"lines":[1173,1173],"byte_range":[29536,30561],"five":[1025,0,0,0,"c8b6e1289118"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["edge:C01_E05.sample/output","E 源码索引 Q07","node:C01.given/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"98b78844a7e6","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":1,"unit":"substates"},"k":{"type":"unsigned integer","value":0,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E07": {"A":{"key":"/cells/C01/E07","physical_line":1191,"whole_line_sha256_short12":"cd1f3b655a6a","payload":{"lines":[1191,1191],"byte_range":[30283,31222],"five":[939,0,0,0,"cc1bd9362067"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E03/output","/cases/C01/N","E 源码索引 Q08","/cases/C01/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"8790e9351961","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"B":{"key":"edge:C01_E07.sample","physical_line":1174,"whole_line_sha256_short12":"e0cddd2ec4fb","payload":{"lines":[1174,1174],"byte_range":[30622,31751],"five":[1129,0,0,0,"f4e1c77abbdc"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["edge:C01_E03.sample/output","node:C01.given/N","E 源码索引 Q08","node:C01.given/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"8790e9351961","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E08": {"A":{"key":"/cells/C01/E08","physical_line":1192,"whole_line_sha256_short12":"0665020e14cd","payload":{"lines":[1192,1192],"byte_range":[31232,31832],"five":[600,0,0,0,"9d94e5464c35"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C01_E08.sample","physical_line":1175,"whole_line_sha256_short12":"ea7dc5a51a53","payload":{"lines":[1175,1175],"byte_range":[31810,32534],"five":[724,0,0,0,"0970d28b3fa6"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C01_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E09": {"A":{"key":"/cells/C01/E09","physical_line":1193,"whole_line_sha256_short12":"609d2e987ec1","payload":{"lines":[1193,1193],"byte_range":[31842,32397],"five":[555,0,0,0,"ca627fbb1367"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C01_E09.sample","physical_line":1176,"whole_line_sha256_short12":"0fd6a3085cc8","payload":{"lines":[1176,1176],"byte_range":[32593,33264],"five":[671,0,0,0,"578c88efad62"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C01_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E10": {"A":{"key":"/cells/C01/E10","physical_line":1194,"whole_line_sha256_short12":"e8ae37cf4662","payload":{"lines":[1194,1194],"byte_range":[32407,32934],"five":[527,0,0,0,"7dc138f84b3d"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C01_E10.sample","physical_line":1177,"whole_line_sha256_short12":"ea411f2b8659","payload":{"lines":[1177,1177],"byte_range":[33321,33956],"five":[635,0,0,0,"7aa421175b9f"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C01_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E11": {"A":{"key":"/cells/C01/E11","physical_line":1195,"whole_line_sha256_short12":"a62267c12fb2","payload":{"lines":[1195,1195],"byte_range":[32944,33543],"five":[599,0,0,0,"cb60dba8cf51"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C01/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C01_E11.sample","physical_line":1178,"whole_line_sha256_short12":"3b2c856b903f","payload":{"lines":[1178,1178],"byte_range":[34016,34737],"five":[721,0,0,0,"79befd6fbac4"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C01_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C01.E12": {"A":{"key":"/cells/C01/E12","physical_line":1196,"whole_line_sha256_short12":"177dafbd6509","payload":{"lines":[1196,1196],"byte_range":[33553,34753],"five":[1200,0,0,0,"2bce11d142a4"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["/cells/C01/E03/output","/cells/C01/E06/output","/cells/C01/E07/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"bc1c318dfd3b","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":1,"unit":"substates"},"k":{"type":"unsigned integer","value":0,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C01_E12.sample","physical_line":1179,"whole_line_sha256_short12":"002a49dd11fa","payload":{"lines":[1179,1179],"byte_range":[34799,36245],"five":[1446,0,0,0,"6f58dde36f0d"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["edge:C01_E03.sample/output","edge:C01_E06.sample/output","edge:C01_E07.sample/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"bc1c318dfd3b","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":1,"unit":"substates"},"k":{"type":"unsigned integer","value":0,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E01": {"A":{"key":"/cells/C02/E01","physical_line":1198,"whole_line_sha256_short12":"093fda39db76","payload":{"lines":[1198,1198],"byte_range":[34770,35437],"five":[667,0,0,0,"e1468a9f1a4f"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C02/B","/cases/C02/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"77a54803557c","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"}},"B":{"key":"edge:C02_E01.sample","physical_line":1181,"whole_line_sha256_short12":"d957941013db","payload":{"lines":[1181,1181],"byte_range":[36375,37183],"five":[808,0,0,0,"a5b1ac9c809f"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C02.given/B","node:C02.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"77a54803557c","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E02": {"A":{"key":"/cells/C02/E02","physical_line":1199,"whole_line_sha256_short12":"542b5d7b69ac","payload":{"lines":[1199,1199],"byte_range":[35447,36027],"five":[580,0,0,0,"56d97a13ddce"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E01/output","/cases/C02/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"a86b2a8d81fc","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":570556438,"unit":null}},"B":{"key":"edge:C02_E02.sample","physical_line":1182,"whole_line_sha256_short12":"2c3e23a84ff7","payload":{"lines":[1182,1182],"byte_range":[37236,37936],"five":[700,0,0,0,"84d69eeda7dc"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C02_E01.sample/output","node:C02.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"a86b2a8d81fc","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":570556438,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E03": {"A":{"key":"/cells/C02/E03","physical_line":1200,"whole_line_sha256_short12":"870e3252de2c","payload":{"lines":[1200,1200],"byte_range":[36037,37146],"five":[1109,0,0,0,"c54f7cc788f4"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"f9fbfd8003ed","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":544,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"B":{"key":"edge:C02_E03.sample","physical_line":1183,"whole_line_sha256_short12":"d6c5000fcc89","payload":{"lines":[1183,1183],"byte_range":[37993,39334],"five":[1341,0,0,0,"ad9e4ee260fb"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C02_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"f9fbfd8003ed","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":544,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E04": {"A":{"key":"/cells/C02/E04","physical_line":1201,"whole_line_sha256_short12":"f39e12860a58","payload":{"lines":[1201,1201],"byte_range":[37156,38004],"five":[848,0,0,0,"5f3b5bfd439d"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E03/output","E 源码索引 Q06","/cases/C02/N","/cases/C02/B","/cases/C02/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"7ccbb755659e","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":1,"unit":null}},"B":{"key":"edge:C02_E04.sample","physical_line":1184,"whole_line_sha256_short12":"006e3ff28568","payload":{"lines":[1184,1184],"byte_range":[39393,40425],"five":[1032,0,0,0,"93977c401b07"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["edge:C02_E03.sample/output","E 源码索引 Q06","node:C02.given/N","node:C02.given/B","node:C02.given/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"7ccbb755659e","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":1,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E05": {"A":{"key":"/cells/C02/E05","physical_line":1202,"whole_line_sha256_short12":"266f6de47cc4","payload":{"lines":[1202,1202],"byte_range":[38014,38572],"five":[558,0,0,0,"eab18dc6534f"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E04/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"7ccbb755659e","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":1,"unit":null}},"B":{"key":"edge:C02_E05.sample","physical_line":1185,"whole_line_sha256_short12":"f8f466d67b96","payload":{"lines":[1185,1185],"byte_range":[40485,41153],"five":[668,0,0,0,"144e4c4e4745"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["edge:C02_E04.sample/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"7ccbb755659e","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":1,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E06": {"A":{"key":"/cells/C02/E06","physical_line":1203,"whole_line_sha256_short12":"22b44105845a","payload":{"lines":[1203,1203],"byte_range":[38582,39434],"five":[852,0,0,0,"4f46ba472192"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E05/output","E 源码索引 Q07","/cases/C02/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"1fcf792ab20f","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":2,"unit":"substates"},"k":{"type":"unsigned integer","value":2,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null}},"B":{"key":"edge:C02_E06.sample","physical_line":1186,"whole_line_sha256_short12":"e6dfb3c81c00","payload":{"lines":[1186,1186],"byte_range":[41214,42240],"five":[1026,0,0,0,"c2e6ebfe3ed6"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["edge:C02_E05.sample/output","E 源码索引 Q07","node:C02.given/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"1fcf792ab20f","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":2,"unit":"substates"},"k":{"type":"unsigned integer","value":2,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E07": {"A":{"key":"/cells/C02/E07","physical_line":1204,"whole_line_sha256_short12":"cec053b15c0e","payload":{"lines":[1204,1204],"byte_range":[39444,40383],"five":[939,0,0,0,"4f8a79f4e002"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E03/output","/cases/C02/N","E 源码索引 Q08","/cases/C02/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"aeaed45590d6","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"B":{"key":"edge:C02_E07.sample","physical_line":1187,"whole_line_sha256_short12":"4ef83c252613","payload":{"lines":[1187,1187],"byte_range":[42301,43430],"five":[1129,0,0,0,"0a6c482b9daf"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["edge:C02_E03.sample/output","node:C02.given/N","E 源码索引 Q08","node:C02.given/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"aeaed45590d6","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E08": {"A":{"key":"/cells/C02/E08","physical_line":1205,"whole_line_sha256_short12":"d17bfb6d9587","payload":{"lines":[1205,1205],"byte_range":[40393,40993],"five":[600,0,0,0,"95affc511d70"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C02_E08.sample","physical_line":1188,"whole_line_sha256_short12":"531c85858bb8","payload":{"lines":[1188,1188],"byte_range":[43489,44213],"five":[724,0,0,0,"ed4a1d671094"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C02_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E09": {"A":{"key":"/cells/C02/E09","physical_line":1206,"whole_line_sha256_short12":"06c469b1f50c","payload":{"lines":[1206,1206],"byte_range":[41003,41558],"five":[555,0,0,0,"1d95c7b7c37c"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C02_E09.sample","physical_line":1189,"whole_line_sha256_short12":"b36b566d8b6a","payload":{"lines":[1189,1189],"byte_range":[44272,44943],"five":[671,0,0,0,"7ba9078f4a11"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C02_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E10": {"A":{"key":"/cells/C02/E10","physical_line":1207,"whole_line_sha256_short12":"14a5c0f1501a","payload":{"lines":[1207,1207],"byte_range":[41568,42095],"five":[527,0,0,0,"8f258f3c6562"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C02_E10.sample","physical_line":1190,"whole_line_sha256_short12":"ea9b85c2e4e8","payload":{"lines":[1190,1190],"byte_range":[45000,45635],"five":[635,0,0,0,"2dfdba5e20df"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C02_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E11": {"A":{"key":"/cells/C02/E11","physical_line":1208,"whole_line_sha256_short12":"c8004f52a75f","payload":{"lines":[1208,1208],"byte_range":[42105,42704],"five":[599,0,0,0,"c316175f8f73"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C02/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C02_E11.sample","physical_line":1191,"whole_line_sha256_short12":"6ddb6274372c","payload":{"lines":[1191,1191],"byte_range":[45695,46416],"five":[721,0,0,0,"2a73a6fcd3f6"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C02_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C02.E12": {"A":{"key":"/cells/C02/E12","physical_line":1209,"whole_line_sha256_short12":"924685c96c6a","payload":{"lines":[1209,1209],"byte_range":[42714,43915],"five":[1201,0,0,0,"87342e38e643"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["/cells/C02/E03/output","/cells/C02/E06/output","/cells/C02/E07/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"be54b53a5e68","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":2,"unit":"substates"},"k":{"type":"unsigned integer","value":2,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C02_E12.sample","physical_line":1192,"whole_line_sha256_short12":"cd51f1640aca","payload":{"lines":[1192,1192],"byte_range":[46478,47925],"five":[1447,0,0,0,"abc17c3d4953"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["edge:C02_E03.sample/output","edge:C02_E06.sample/output","edge:C02_E07.sample/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"be54b53a5e68","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":2,"unit":"substates"},"k":{"type":"unsigned integer","value":2,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E01": {"A":{"key":"/cells/C03/E01","physical_line":1211,"whole_line_sha256_short12":"43dde394a1e2","payload":{"lines":[1211,1211],"byte_range":[43932,44599],"five":[667,0,0,0,"0b4d7acc647b"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C03/B","/cases/C03/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"effdbef4a0c6","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":320,"end_exclusive":335,"length":15},"unit":"bytes"}},"B":{"key":"edge:C03_E01.sample","physical_line":1194,"whole_line_sha256_short12":"e5586d1e967e","payload":{"lines":[1194,1194],"byte_range":[48061,48869],"five":[808,0,0,0,"145e7579df02"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C03.given/B","node:C03.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"effdbef4a0c6","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":320,"end_exclusive":335,"length":15},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E02": {"A":{"key":"/cells/C03/E02","physical_line":1212,"whole_line_sha256_short12":"ba59f0251fb2","payload":{"lines":[1212,1212],"byte_range":[44609,45181],"five":[572,0,0,0,"ed165a81ad37"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E01/output","/cases/C03/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"B":{"key":"edge:C03_E02.sample","physical_line":1195,"whole_line_sha256_short12":"fb8d66a0a23c","payload":{"lines":[1195,1195],"byte_range":[48922,49614],"five":[692,0,0,0,"51832c6ff079"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C03_E01.sample/output","node:C03.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E03": {"A":{"key":"/cells/C03/E03","physical_line":1213,"whole_line_sha256_short12":"2d33a4b70247","payload":{"lines":[1213,1213],"byte_range":[45191,46298],"five":[1107,0,0,0,"542c922e9aa8"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"B":{"key":"edge:C03_E03.sample","physical_line":1196,"whole_line_sha256_short12":"9f27665b178a","payload":{"lines":[1196,1196],"byte_range":[49671,51010],"five":[1339,0,0,0,"1bb37299fdc4"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C03_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E04": {"A":{"key":"/cells/C03/E04","physical_line":1214,"whole_line_sha256_short12":"2743214a2811","payload":{"lines":[1214,1214],"byte_range":[46308,47174],"five":[866,0,0,0,"ff3ba433d611"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E03/output","E 源码索引 Q06","/cases/C03/N","/cases/C03/B","/cases/C03/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"9639d7e32364","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":4261412879,"unit":null}},"B":{"key":"edge:C03_E04.sample","physical_line":1197,"whole_line_sha256_short12":"5814d620ee47","payload":{"lines":[1197,1197],"byte_range":[51069,52119],"five":[1050,0,0,0,"ba78c97693ff"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["edge:C03_E03.sample/output","E 源码索引 Q06","node:C03.given/N","node:C03.given/B","node:C03.given/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"9639d7e32364","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":4261412879,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E05": {"A":{"key":"/cells/C03/E05","physical_line":1215,"whole_line_sha256_short12":"609bdafee6a1","payload":{"lines":[1215,1215],"byte_range":[47184,47743],"five":[559,0,0,0,"479843cf52b1"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E04/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"b0c0d88e78f6","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":15,"unit":null}},"B":{"key":"edge:C03_E05.sample","physical_line":1198,"whole_line_sha256_short12":"dd4168c4f6f4","payload":{"lines":[1198,1198],"byte_range":[52179,52848],"five":[669,0,0,0,"4b8999c60edd"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["edge:C03_E04.sample/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"b0c0d88e78f6","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":15,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E06": {"A":{"key":"/cells/C03/E06","physical_line":1216,"whole_line_sha256_short12":"4de95f75078b","payload":{"lines":[1216,1216],"byte_range":[47753,48607],"five":[854,0,0,0,"bdc3c622a35f"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E05/output","E 源码索引 Q07","/cases/C03/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"24fc0b725e82","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null}},"B":{"key":"edge:C03_E06.sample","physical_line":1199,"whole_line_sha256_short12":"1a117d298f50","payload":{"lines":[1199,1199],"byte_range":[52909,53937],"five":[1028,0,0,0,"ffb95b2370a5"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["edge:C03_E05.sample/output","E 源码索引 Q07","node:C03.given/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"24fc0b725e82","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E07": {"A":{"key":"/cells/C03/E07","physical_line":1217,"whole_line_sha256_short12":"66cdafe59bc1","payload":{"lines":[1217,1217],"byte_range":[48617,49557],"five":[940,0,0,0,"6b610de789a4"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E03/output","/cases/C03/N","E 源码索引 Q08","/cases/C03/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"471b956a27b3","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"B":{"key":"edge:C03_E07.sample","physical_line":1200,"whole_line_sha256_short12":"e8b034735e18","payload":{"lines":[1200,1200],"byte_range":[53998,55128],"five":[1130,0,0,0,"5e76b8a02c65"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["edge:C03_E03.sample/output","node:C03.given/N","E 源码索引 Q08","node:C03.given/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"471b956a27b3","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E08": {"A":{"key":"/cells/C03/E08","physical_line":1218,"whole_line_sha256_short12":"5078b4489357","payload":{"lines":[1218,1218],"byte_range":[49567,50167],"five":[600,0,0,0,"eea1349d78be"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C03_E08.sample","physical_line":1201,"whole_line_sha256_short12":"f25a2eb84b54","payload":{"lines":[1201,1201],"byte_range":[55187,55911],"five":[724,0,0,0,"335a031b1f8f"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C03_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E09": {"A":{"key":"/cells/C03/E09","physical_line":1219,"whole_line_sha256_short12":"7aa9267595f4","payload":{"lines":[1219,1219],"byte_range":[50177,50732],"five":[555,0,0,0,"ba22333b5dd8"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C03_E09.sample","physical_line":1202,"whole_line_sha256_short12":"3054e144aeb2","payload":{"lines":[1202,1202],"byte_range":[55970,56641],"five":[671,0,0,0,"15b2b993d899"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C03_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E10": {"A":{"key":"/cells/C03/E10","physical_line":1220,"whole_line_sha256_short12":"4a30ead97491","payload":{"lines":[1220,1220],"byte_range":[50742,51269],"five":[527,0,0,0,"d9375409a82d"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C03_E10.sample","physical_line":1203,"whole_line_sha256_short12":"a1e40532b7c7","payload":{"lines":[1203,1203],"byte_range":[56698,57333],"five":[635,0,0,0,"e4b389bc95a0"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C03_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E11": {"A":{"key":"/cells/C03/E11","physical_line":1221,"whole_line_sha256_short12":"52652c9ead6b","payload":{"lines":[1221,1221],"byte_range":[51279,51878],"five":[599,0,0,0,"033a9022210c"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C03/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C03_E11.sample","physical_line":1204,"whole_line_sha256_short12":"c68f578c5a09","payload":{"lines":[1204,1204],"byte_range":[57393,58114],"five":[721,0,0,0,"dbaa8cb1a6ee"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C03_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C03.E12": {"A":{"key":"/cells/C03/E12","physical_line":1222,"whole_line_sha256_short12":"d92aba4d0c36","payload":{"lines":[1222,1222],"byte_range":[51888,53091],"five":[1203,0,0,0,"8a44f628d72b"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["/cells/C03/E03/output","/cells/C03/E06/output","/cells/C03/E07/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"8fca8b59ddd0","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C03_E12.sample","physical_line":1205,"whole_line_sha256_short12":"0ca77db00d65","payload":{"lines":[1205,1205],"byte_range":[58176,59625],"five":[1449,0,0,0,"224c22b7c189"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["edge:C03_E03.sample/output","edge:C03_E06.sample/output","edge:C03_E07.sample/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"8fca8b59ddd0","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E01": {"A":{"key":"/cells/C04/E01","physical_line":1224,"whole_line_sha256_short12":"088125eaac4f","payload":{"lines":[1224,1224],"byte_range":[53108,53773],"five":[665,0,0,0,"23e4534bccf8"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C04/B","/cases/C04/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"057aa036ffed","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":352,"end_exclusive":360,"length":8},"unit":"bytes"}},"B":{"key":"edge:C04_E01.sample","physical_line":1207,"whole_line_sha256_short12":"a6e568739474","payload":{"lines":[1207,1207],"byte_range":[59764,60570],"five":[806,0,0,0,"10f6aedcae9b"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C04.given/B","node:C04.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"057aa036ffed","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":352,"end_exclusive":360,"length":8},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E02": {"A":{"key":"/cells/C04/E02","physical_line":1225,"whole_line_sha256_short12":"d0d41688188c","payload":{"lines":[1225,1225],"byte_range":[53783,54363],"five":[580,0,0,0,"49822c0eb798"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E01/output","/cases/C04/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"1e847339fc10","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":805371926,"unit":null}},"B":{"key":"edge:C04_E02.sample","physical_line":1208,"whole_line_sha256_short12":"c17d2df3aef5","payload":{"lines":[1208,1208],"byte_range":[60623,61323],"five":[700,0,0,0,"00ead8b9bf50"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C04_E01.sample/output","node:C04.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"1e847339fc10","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":805371926,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E03": {"A":{"key":"/cells/C04/E03","physical_line":1226,"whole_line_sha256_short12":"8637d9b6e2f2","payload":{"lines":[1226,1226],"byte_range":[54373,55482],"five":[1109,0,0,0,"1647b47ec603"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"4e9b6dc2dd40","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":768,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"B":{"key":"edge:C04_E03.sample","physical_line":1209,"whole_line_sha256_short12":"f930ba83b772","payload":{"lines":[1209,1209],"byte_range":[61380,62721],"five":[1341,0,0,0,"c79a6bc49b7a"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C04_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"4e9b6dc2dd40","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":768,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E04": {"A":{"key":"/cells/C04/E04","physical_line":1227,"whole_line_sha256_short12":"d52c21de0bb8","payload":{"lines":[1227,1227],"byte_range":[55492,56357],"five":[865,0,0,0,"7c138dae449e"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E03/output","E 源码索引 Q06","/cases/C04/N","/cases/C04/B","/cases/C04/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"9a8c95933715","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":2147483647,"unit":null}},"B":{"key":"edge:C04_E04.sample","physical_line":1210,"whole_line_sha256_short12":"630a17177aa5","payload":{"lines":[1210,1210],"byte_range":[62780,63829],"five":[1049,0,0,0,"0546dd3c60db"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["edge:C04_E03.sample/output","E 源码索引 Q06","node:C04.given/N","node:C04.given/B","node:C04.given/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"9a8c95933715","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":2147483647,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E05": {"A":{"key":"/cells/C04/E05","physical_line":1228,"whole_line_sha256_short12":"7a42b54f8b84","payload":{"lines":[1228,1228],"byte_range":[56367,56926],"five":[559,0,0,0,"a87a97816f2a"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E04/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"e52a401b1ab1","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":31,"unit":null}},"B":{"key":"edge:C04_E05.sample","physical_line":1211,"whole_line_sha256_short12":"46e91a4628d7","payload":{"lines":[1211,1211],"byte_range":[63889,64558],"five":[669,0,0,0,"5bc38a36f1be"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["edge:C04_E04.sample/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"e52a401b1ab1","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":31,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E06": {"A":{"key":"/cells/C04/E06","physical_line":1229,"whole_line_sha256_short12":"6d32bb97bbe4","payload":{"lines":[1229,1229],"byte_range":[56936,57791],"five":[855,0,0,0,"688ec71e835e"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E05/output","E 源码索引 Q07","/cases/C04/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"3230166e394c","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":32,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null}},"B":{"key":"edge:C04_E06.sample","physical_line":1212,"whole_line_sha256_short12":"afc3c14bb5eb","payload":{"lines":[1212,1212],"byte_range":[64619,65648],"five":[1029,0,0,0,"d9ff1188606b"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["edge:C04_E05.sample/output","E 源码索引 Q07","node:C04.given/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"3230166e394c","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":32,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E07": {"A":{"key":"/cells/C04/E07","physical_line":1230,"whole_line_sha256_short12":"0a5a5c4abdc8","payload":{"lines":[1230,1230],"byte_range":[57801,58740],"five":[939,0,0,0,"dadc981df16d"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E03/output","/cases/C04/N","E 源码索引 Q08","/cases/C04/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"0706014a0aca","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":352,"end_exclusive":368,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"B":{"key":"edge:C04_E07.sample","physical_line":1213,"whole_line_sha256_short12":"a517d1e6de64","payload":{"lines":[1213,1213],"byte_range":[65709,66838],"five":[1129,0,0,0,"2c80da2b8319"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["edge:C04_E03.sample/output","node:C04.given/N","E 源码索引 Q08","node:C04.given/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"0706014a0aca","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":352,"end_exclusive":368,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E08": {"A":{"key":"/cells/C04/E08","physical_line":1231,"whole_line_sha256_short12":"ef3ee0165f04","payload":{"lines":[1231,1231],"byte_range":[58750,59350],"five":[600,0,0,0,"3daeef63a95d"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C04_E08.sample","physical_line":1214,"whole_line_sha256_short12":"2ca8808c0da8","payload":{"lines":[1214,1214],"byte_range":[66897,67621],"five":[724,0,0,0,"f18b1b04d681"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C04_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E09": {"A":{"key":"/cells/C04/E09","physical_line":1232,"whole_line_sha256_short12":"519d1f4661ad","payload":{"lines":[1232,1232],"byte_range":[59360,59915],"five":[555,0,0,0,"1f6f15075b73"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C04_E09.sample","physical_line":1215,"whole_line_sha256_short12":"b3c85687d256","payload":{"lines":[1215,1215],"byte_range":[67680,68351],"five":[671,0,0,0,"45e5c76e3b0f"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C04_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E10": {"A":{"key":"/cells/C04/E10","physical_line":1233,"whole_line_sha256_short12":"3ae0a71f0a5f","payload":{"lines":[1233,1233],"byte_range":[59925,60452],"five":[527,0,0,0,"6f0cda4ec554"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C04_E10.sample","physical_line":1216,"whole_line_sha256_short12":"6d6f9274bffb","payload":{"lines":[1216,1216],"byte_range":[68408,69043],"five":[635,0,0,0,"3e80c943913d"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C04_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E11": {"A":{"key":"/cells/C04/E11","physical_line":1234,"whole_line_sha256_short12":"73adf24fd69c","payload":{"lines":[1234,1234],"byte_range":[60462,61061],"five":[599,0,0,0,"c31c9d0fa651"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C04/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C04_E11.sample","physical_line":1217,"whole_line_sha256_short12":"faea2141fcf2","payload":{"lines":[1217,1217],"byte_range":[69103,69824],"five":[721,0,0,0,"e698387305d2"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C04_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C04.E12": {"A":{"key":"/cells/C04/E12","physical_line":1235,"whole_line_sha256_short12":"f04180389334","payload":{"lines":[1235,1235],"byte_range":[61071,62275],"five":[1204,0,0,0,"40f44d3e7c33"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["/cells/C04/E03/output","/cells/C04/E06/output","/cells/C04/E07/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"051c0bf3b172","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":32,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":352,"end_exclusive":368,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C04_E12.sample","physical_line":1218,"whole_line_sha256_short12":"02b5544fefe8","payload":{"lines":[1218,1218],"byte_range":[69886,71336],"five":[1450,0,0,0,"2a2c8ba2812f"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["edge:C04_E03.sample/output","edge:C04_E06.sample/output","edge:C04_E07.sample/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"051c0bf3b172","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":32,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":352,"end_exclusive":368,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E01": {"A":{"key":"/cells/C05/E01","physical_line":1237,"whole_line_sha256_short12":"fd7d451934ab","payload":{"lines":[1237,1237],"byte_range":[62292,62959],"five":[667,0,0,0,"6195d696150d"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C05/B","/cases/C05/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"36f1fe35dcd7","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":384,"end_exclusive":400,"length":16},"unit":"bytes"}},"B":{"key":"edge:C05_E01.sample","physical_line":1220,"whole_line_sha256_short12":"43eac48577be","payload":{"lines":[1220,1220],"byte_range":[71465,72273],"five":[808,0,0,0,"76955b81494b"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C05.given/B","node:C05.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"36f1fe35dcd7","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":384,"end_exclusive":400,"length":16},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E02": {"A":{"key":"/cells/C05/E02","physical_line":1238,"whole_line_sha256_short12":"d330a916408b","payload":{"lines":[1238,1238],"byte_range":[62969,63541],"five":[572,0,0,0,"d3c7a6da7fcb"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E01/output","/cases/C05/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"B":{"key":"edge:C05_E02.sample","physical_line":1221,"whole_line_sha256_short12":"9d96983f7cac","payload":{"lines":[1221,1221],"byte_range":[72326,73018],"five":[692,0,0,0,"e8309c59d0ff"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C05_E01.sample/output","node:C05.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E03": {"A":{"key":"/cells/C05/E03","physical_line":1239,"whole_line_sha256_short12":"3a5c1706ad1d","payload":{"lines":[1239,1239],"byte_range":[63551,64658],"five":[1107,0,0,0,"4fb028a68037"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"B":{"key":"edge:C05_E03.sample","physical_line":1222,"whole_line_sha256_short12":"238ca88e2609","payload":{"lines":[1222,1222],"byte_range":[73075,74414],"five":[1339,0,0,0,"6c6bb0cc65be"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C05_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E04": {"A":{"key":"/cells/C05/E04","physical_line":1240,"whole_line_sha256_short12":"0dd077e3169b","payload":{"lines":[1240,1240],"byte_range":[64668,65595],"five":[927,0,0,0,"d9a3288d4e28"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E03/output","E 源码索引 Q06","/cases/C05/N","/cases/C05/B","/cases/C05/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":388,"width":4,"visible":[384,400]},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C05_E04.sample","physical_line":1223,"whole_line_sha256_short12":"06f17d82bf37","payload":{"lines":[1223,1223],"byte_range":[74473,75596],"five":[1123,0,0,0,"cbc9fd87aad4"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C05_E03.sample/output","E 源码索引 Q06","node:C05.given/N","node:C05.given/B","node:C05.given/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":388,"width":4,"visible":[384,400],"family":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E05": {"A":{"key":"/cells/C05/E05","physical_line":1241,"whole_line_sha256_short12":"ed9ce2aed89d","payload":{"lines":[1241,1241],"byte_range":[65605,66168],"five":[563,0,0,0,"3b5a9425e752"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":388,"width":4,"visible":[384,400]},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C05_E05.sample","physical_line":1224,"whole_line_sha256_short12":"d868137374d4","payload":{"lines":[1224,1224],"byte_range":[75656,76329],"five":[673,0,0,0,"cfbeb5cd651d"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C05_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":388,"width":4,"visible":[384,400],"family":"DPA"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E06": {"A":{"key":"/cells/C05/E06","physical_line":1242,"whole_line_sha256_short12":"a9e1c1cbbb23","payload":{"lines":[1242,1242],"byte_range":[66178,66793],"five":[615,0,0,0,"43d2e799abcd"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":388,"width":4,"visible":[384,400]},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C05_E06.sample","physical_line":1225,"whole_line_sha256_short12":"4e33aa221c1c","payload":{"lines":[1225,1225],"byte_range":[76390,77129],"five":[739,0,0,0,"40d4a7196841"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C05_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":388,"width":4,"visible":[384,400],"family":"DPA"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E07": {"A":{"key":"/cells/C05/E07","physical_line":1243,"whole_line_sha256_short12":"647580066d56","payload":{"lines":[1243,1243],"byte_range":[66803,67742],"five":[939,0,0,0,"971e5ad4ffe4"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E03/output","/cases/C05/N","E 源码索引 Q08","/cases/C05/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"7756cbf49cbb","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":384,"end_exclusive":400,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"B":{"key":"edge:C05_E07.sample","physical_line":1226,"whole_line_sha256_short12":"eaefca2b4849","payload":{"lines":[1226,1226],"byte_range":[77190,78319],"five":[1129,0,0,0,"15ee331e25fb"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["edge:C05_E03.sample/output","node:C05.given/N","E 源码索引 Q08","node:C05.given/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"7756cbf49cbb","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":384,"end_exclusive":400,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E08": {"A":{"key":"/cells/C05/E08","physical_line":1244,"whole_line_sha256_short12":"021f3012e6a9","payload":{"lines":[1244,1244],"byte_range":[67752,68352],"five":[600,0,0,0,"4a1eaf1db0d8"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C05_E08.sample","physical_line":1227,"whole_line_sha256_short12":"999a84e2a242","payload":{"lines":[1227,1227],"byte_range":[78378,79102],"five":[724,0,0,0,"d6bed01cc146"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C05_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E09": {"A":{"key":"/cells/C05/E09","physical_line":1245,"whole_line_sha256_short12":"a7f6216c8def","payload":{"lines":[1245,1245],"byte_range":[68362,68917],"five":[555,0,0,0,"38c4355039cc"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C05_E09.sample","physical_line":1228,"whole_line_sha256_short12":"c79b778c4738","payload":{"lines":[1228,1228],"byte_range":[79161,79832],"five":[671,0,0,0,"b71e9d193e85"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C05_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E10": {"A":{"key":"/cells/C05/E10","physical_line":1246,"whole_line_sha256_short12":"e5fbc4df5ec1","payload":{"lines":[1246,1246],"byte_range":[68927,69454],"five":[527,0,0,0,"c8b980a414d1"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C05_E10.sample","physical_line":1229,"whole_line_sha256_short12":"db629283540d","payload":{"lines":[1229,1229],"byte_range":[79889,80524],"five":[635,0,0,0,"91e932528aca"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C05_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E11": {"A":{"key":"/cells/C05/E11","physical_line":1247,"whole_line_sha256_short12":"760638486930","payload":{"lines":[1247,1247],"byte_range":[69464,70063],"five":[599,0,0,0,"eda98faeab74"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C05/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C05_E11.sample","physical_line":1230,"whole_line_sha256_short12":"bbdc801a143f","payload":{"lines":[1230,1230],"byte_range":[80584,81305],"five":[721,0,0,0,"675af2a4a04b"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C05_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C05.E12": {"A":{"key":"/cells/C05/E12","physical_line":1248,"whole_line_sha256_short12":"38455282ad0c","payload":{"lines":[1248,1248],"byte_range":[70073,70809],"five":[736,0,0,0,"8cd006353448"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["substates"],"actual_native_read_keys":["/cells/C05/E03/output","/cells/C05/E06/output"],"ordered_visits":["E03","family","E06"],"unvisited":["E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":388,"width":4,"visible":[384,400]},"via":["E05","E06","E12"]},"events":[],"result_value":null},"B":{"key":"edge:C05_E12.sample","physical_line":1231,"whole_line_sha256_short12":"7eb58a1e3471","payload":{"lines":[1231,1231],"byte_range":[81367,82258],"five":[891,0,0,0,"3a996db5acd9"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["substates"],"actual_native_read_keys":["edge:C05_E03.sample/output","edge:C05_E06.sample/output"],"ordered_visits":["E03","family","E06"],"unvisited":["E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":388,"width":4,"visible":[384,400],"family":"DPA"},"via":["E05","E06","E12"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E01": {"A":{"key":"/cells/C06/E01","physical_line":1250,"whole_line_sha256_short12":"ab29c67a6b0f","payload":{"lines":[1250,1250],"byte_range":[70826,71491],"five":[665,0,0,0,"48a0fbf85b84"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C06/B","/cases/C06/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"8cb759540368","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":416,"end_exclusive":423,"length":7},"unit":"bytes"}},"B":{"key":"edge:C06_E01.sample","physical_line":1233,"whole_line_sha256_short12":"98b4f22e0565","payload":{"lines":[1233,1233],"byte_range":[82385,83191],"five":[806,0,0,0,"f2f350ddb8fa"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C06.given/B","node:C06.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"8cb759540368","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":416,"end_exclusive":423,"length":7},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E02": {"A":{"key":"/cells/C06/E02","physical_line":1251,"whole_line_sha256_short12":"1b5effeba64a","payload":{"lines":[1251,1251],"byte_range":[71501,72073],"five":[572,0,0,0,"d53a9989c850"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E01/output","/cases/C06/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"B":{"key":"edge:C06_E02.sample","physical_line":1234,"whole_line_sha256_short12":"7ccd1ff80f47","payload":{"lines":[1234,1234],"byte_range":[83244,83936],"five":[692,0,0,0,"85ec5db0d367"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C06_E01.sample/output","node:C06.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"8cd758a7c20d","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65558,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E03": {"A":{"key":"/cells/C06/E03","physical_line":1252,"whole_line_sha256_short12":"b59ede9e6ee9","payload":{"lines":[1252,1252],"byte_range":[72083,73190],"five":[1107,0,0,0,"5031677e6516"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"B":{"key":"edge:C06_E03.sample","physical_line":1235,"whole_line_sha256_short12":"29494de51091","payload":{"lines":[1235,1235],"byte_range":[83993,85332],"five":[1339,0,0,0,"218776c1abf1"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C06_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"d04a48bce8e0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E04": {"A":{"key":"/cells/C06/E04","physical_line":1253,"whole_line_sha256_short12":"b029fa804203","payload":{"lines":[1253,1253],"byte_range":[73200,74045],"five":[845,0,0,0,"c539494d3886"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E03/output","E 源码索引 Q06","/cases/C06/N","/cases/C06/B"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8"],"unvisited":["W"],"actual_source_slots":["Q06"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":420,"width":4,"visible":[416,423]},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C06_E04.sample","physical_line":1236,"whole_line_sha256_short12":"b2c057fbcfaf","payload":{"lines":[1236,1236],"byte_range":[85391,86414],"five":[1023,0,0,0,"5e368fad0f16"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C06_E03.sample/output","E 源码索引 Q06","node:C06.given/N","node:C06.given/B"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8"],"unvisited":["W"],"actual_source_slots":["Q06"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":420,"width":4,"visible":[416,423],"family":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E05": {"A":{"key":"/cells/C06/E05","physical_line":1254,"whole_line_sha256_short12":"1c6abc6f26cb","payload":{"lines":[1254,1254],"byte_range":[74055,74612],"five":[557,0,0,0,"e5114b1add67"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":420,"width":4,"visible":[416,423]},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C06_E05.sample","physical_line":1237,"whole_line_sha256_short12":"6063e883b0be","payload":{"lines":[1237,1237],"byte_range":[86474,87141],"five":[667,0,0,0,"86f8cbcc4ec0"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C06_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":420,"width":4,"visible":[416,423],"family":"DPA"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E06": {"A":{"key":"/cells/C06/E06","physical_line":1255,"whole_line_sha256_short12":"cecfb0f28198","payload":{"lines":[1255,1255],"byte_range":[74622,75231],"five":[609,0,0,0,"fa7691949c55"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":420,"width":4,"visible":[416,423]},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C06_E06.sample","physical_line":1238,"whole_line_sha256_short12":"2853e258f0a2","payload":{"lines":[1238,1238],"byte_range":[87202,87935],"five":[733,0,0,0,"4c33da82e703"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C06_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":420,"width":4,"visible":[416,423],"family":"DPA"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E07": {"A":{"key":"/cells/C06/E07","physical_line":1256,"whole_line_sha256_short12":"564ed2113f02","payload":{"lines":[1256,1256],"byte_range":[75241,76180],"five":[939,0,0,0,"e9049bff5f05"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E03/output","/cases/C06/N","E 源码索引 Q08","/cases/C06/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"a012352f9956","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":416,"end_exclusive":432,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"B":{"key":"edge:C06_E07.sample","physical_line":1239,"whole_line_sha256_short12":"fbdb422b2eaf","payload":{"lines":[1239,1239],"byte_range":[87996,89125],"five":[1129,0,0,0,"1fa75f6c845d"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["edge:C06_E03.sample/output","node:C06.given/N","E 源码索引 Q08","node:C06.given/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"a012352f9956","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":416,"end_exclusive":432,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E08": {"A":{"key":"/cells/C06/E08","physical_line":1257,"whole_line_sha256_short12":"92dd3dd9c62b","payload":{"lines":[1257,1257],"byte_range":[76190,76790],"five":[600,0,0,0,"fd429bb20b0b"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C06_E08.sample","physical_line":1240,"whole_line_sha256_short12":"b503219d11b2","payload":{"lines":[1240,1240],"byte_range":[89184,89908],"five":[724,0,0,0,"e63ea6b561ea"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C06_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E09": {"A":{"key":"/cells/C06/E09","physical_line":1258,"whole_line_sha256_short12":"7fe8255d8adf","payload":{"lines":[1258,1258],"byte_range":[76800,77355],"five":[555,0,0,0,"69581fc36735"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C06_E09.sample","physical_line":1241,"whole_line_sha256_short12":"3ddd195938ef","payload":{"lines":[1241,1241],"byte_range":[89967,90638],"five":[671,0,0,0,"ed00bd501d53"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C06_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E10": {"A":{"key":"/cells/C06/E10","physical_line":1259,"whole_line_sha256_short12":"4ed868ae2b3f","payload":{"lines":[1259,1259],"byte_range":[77365,77892],"five":[527,0,0,0,"8679ba9861c0"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C06_E10.sample","physical_line":1242,"whole_line_sha256_short12":"668cf3386bbb","payload":{"lines":[1242,1242],"byte_range":[90695,91330],"five":[635,0,0,0,"443bd7bc4747"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C06_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E11": {"A":{"key":"/cells/C06/E11","physical_line":1260,"whole_line_sha256_short12":"021296faaa85","payload":{"lines":[1260,1260],"byte_range":[77902,78501],"five":[599,0,0,0,"65b9e014e40d"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C06/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C06_E11.sample","physical_line":1243,"whole_line_sha256_short12":"d749017963b7","payload":{"lines":[1243,1243],"byte_range":[91390,92111],"five":[721,0,0,0,"53728ac1a67c"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C06_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C06.E12": {"A":{"key":"/cells/C06/E12","physical_line":1261,"whole_line_sha256_short12":"2bc2eb929a7f","payload":{"lines":[1261,1261],"byte_range":[78511,79241],"five":[730,0,0,0,"447a7340f2df"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["substates"],"actual_native_read_keys":["/cells/C06/E03/output","/cells/C06/E06/output"],"ordered_visits":["E03","family","E06"],"unvisited":["E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","family":"DPA","address":420,"width":4,"visible":[416,423]},"via":["E05","E06","E12"]},"events":[],"result_value":null},"B":{"key":"edge:C06_E12.sample","physical_line":1244,"whole_line_sha256_short12":"69ff2216cab6","payload":{"lines":[1244,1244],"byte_range":[92173,93058],"five":[885,0,0,0,"6d77a54381aa"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["substates"],"actual_native_read_keys":["edge:C06_E03.sample/output","edge:C06_E06.sample/output"],"ordered_visits":["E03","family","E06"],"unvisited":["E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E04","root_node":"dpa_word","detail":{"slot":"W","address":420,"width":4,"visible":[416,423],"family":"DPA"},"via":["E05","E06","E12"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E01": {"A":{"key":"/cells/C07/E01","physical_line":1263,"whole_line_sha256_short12":"c9fe729c2a4f","payload":{"lines":[1263,1263],"byte_range":[79258,79925],"five":[667,0,0,0,"f77fc6e43034"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C07/B","/cases/C07/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"824fd3158cde","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":448,"end_exclusive":460,"length":12},"unit":"bytes"}},"B":{"key":"edge:C07_E01.sample","physical_line":1246,"whole_line_sha256_short12":"a0d6ce2ab5a0","payload":{"lines":[1246,1246],"byte_range":[93184,93992],"five":[808,0,0,0,"376b76f337bf"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C07.given/B","node:C07.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"824fd3158cde","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":448,"end_exclusive":460,"length":12},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E02": {"A":{"key":"/cells/C07/E02","physical_line":1264,"whole_line_sha256_short12":"68c2b34a782e","payload":{"lines":[1264,1264],"byte_range":[79935,80507],"five":[572,0,0,0,"85086e8b85ce"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E01/output","/cases/C07/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"B":{"key":"edge:C07_E02.sample","physical_line":1247,"whole_line_sha256_short12":"0088ee58acdd","payload":{"lines":[1247,1247],"byte_range":[94045,94737],"five":[692,0,0,0,"bb4a6d6bad6e"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C07_E01.sample/output","node:C07.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E03": {"A":{"key":"/cells/C07/E03","physical_line":1265,"whole_line_sha256_short12":"a0f29a50dff8","payload":{"lines":[1265,1265],"byte_range":[80517,81624],"five":[1107,0,0,0,"5a97c733c8ed"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C07_E03.sample","physical_line":1248,"whole_line_sha256_short12":"67fbfcd644a1","payload":{"lines":[1248,1248],"byte_range":[94794,96133],"five":[1339,0,0,0,"bff3ccc95ef7"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C07_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E04": {"A":{"key":"/cells/C07/E04","physical_line":1266,"whole_line_sha256_short12":"f32d9ae12d1d","payload":{"lines":[1266,1266],"byte_range":[81634,82234],"five":[600,0,0,0,"aa3d81fe4c7a"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C07_E04.sample","physical_line":1249,"whole_line_sha256_short12":"8e97594080a1","payload":{"lines":[1249,1249],"byte_range":[96192,96916],"five":[724,0,0,0,"1b09ec9069f1"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C07_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E05": {"A":{"key":"/cells/C07/E05","physical_line":1267,"whole_line_sha256_short12":"cd87a846158d","payload":{"lines":[1267,1267],"byte_range":[82244,82765],"five":[521,0,0,0,"a300f90fb39e"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C07_E05.sample","physical_line":1250,"whole_line_sha256_short12":"c30d90b9f6dd","payload":{"lines":[1250,1250],"byte_range":[96976,97601],"five":[625,0,0,0,"c252ada58fd8"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C07_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E06": {"A":{"key":"/cells/C07/E06","physical_line":1268,"whole_line_sha256_short12":"0f9af197f4b2","payload":{"lines":[1268,1268],"byte_range":[82775,83348],"five":[573,0,0,0,"014b44c6f858"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C07_E06.sample","physical_line":1251,"whole_line_sha256_short12":"37d1fd10bd5c","payload":{"lines":[1251,1251],"byte_range":[97662,98353],"five":[691,0,0,0,"5176dbb67b4c"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C07_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E07": {"A":{"key":"/cells/C07/E07","physical_line":1269,"whole_line_sha256_short12":"7b36d5d41bc2","payload":{"lines":[1269,1269],"byte_range":[83358,83960],"five":[602,0,0,0,"99332d0e7f37"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C07_E07.sample","physical_line":1252,"whole_line_sha256_short12":"aabb74e01b5a","payload":{"lines":[1252,1252],"byte_range":[98414,99136],"five":[722,0,0,0,"dba413bd5c49"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C07_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E08": {"A":{"key":"/cells/C07/E08","physical_line":1270,"whole_line_sha256_short12":"471ca94803b7","payload":{"lines":[1270,1270],"byte_range":[83970,84818],"five":[848,0,0,0,"c7025926f77e"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E03/output","E 源码索引 Q09","/cases/C07/N","/cases/C07/B","/cases/C07/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"d26c061ce735","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":0,"unit":null}},"B":{"key":"edge:C07_E08.sample","physical_line":1253,"whole_line_sha256_short12":"d12fbc38e5cf","payload":{"lines":[1253,1253],"byte_range":[99195,100227],"five":[1032,0,0,0,"db07e6b64e43"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["edge:C07_E03.sample/output","E 源码索引 Q09","node:C07.given/N","node:C07.given/B","node:C07.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"d26c061ce735","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":0,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E09": {"A":{"key":"/cells/C07/E09","physical_line":1271,"whole_line_sha256_short12":"b3d81e19ff7b","payload":{"lines":[1271,1271],"byte_range":[84828,85762],"five":[934,0,0,0,"b5c1f84b7aba"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E08/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"213addecfe5b","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":0,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"NONE","unit":null},"symbol":"PCI_TPH_LOC_NONE"},"unit":null}},"B":{"key":"edge:C07_E09.sample","physical_line":1254,"whole_line_sha256_short12":"57e755c97933","payload":{"lines":[1254,1254],"byte_range":[100286,101408],"five":[1122,0,0,0,"0a477e28aeec"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["edge:C07_E08.sample/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"213addecfe5b","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":0,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"NONE","unit":null},"symbol":"PCI_TPH_LOC_NONE"},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E10": {"A":{"key":"/cells/C07/E10","physical_line":1272,"whole_line_sha256_short12":"02f3591c3e19","payload":{"lines":[1272,1272],"byte_range":[85772,86419],"five":[647,0,0,0,"eb9fbd972a1d"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E08/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"d3a7cf2dc389","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"B":{"key":"edge:C07_E10.sample","physical_line":1255,"whole_line_sha256_short12":"660be17fa85a","payload":{"lines":[1255,1255],"byte_range":[101465,102242],"five":[777,0,0,0,"852aa31b0835"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["edge:C07_E08.sample/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"d3a7cf2dc389","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E11": {"A":{"key":"/cells/C07/E11","physical_line":1273,"whole_line_sha256_short12":"6e5c1d6c9b14","payload":{"lines":[1273,1273],"byte_range":[86429,87112],"five":[683,0,0,0,"4a1386b0dadc"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["/cells/C07/E09/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"36699e0cb576","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"NONE","unit":null},"raw":{"type":"u16","value":0,"unit":null},"cap_prefix":null},"unit":null}},"B":{"key":"edge:C07_E11.sample","physical_line":1256,"whole_line_sha256_short12":"e688b497fd51","payload":{"lines":[1256,1256],"byte_range":[102302,103123],"five":[821,0,0,0,"36dbcb66bbe9"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["edge:C07_E09.sample/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"36699e0cb576","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"NONE","unit":null},"raw":{"type":"u16","value":0,"unit":null},"cap_prefix":null},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C07.E12": {"A":{"key":"/cells/C07/E12","physical_line":1274,"whole_line_sha256_short12":"ebad2d8e76f4","payload":{"lines":[1274,1274],"byte_range":[87122,88124],"five":[1002,0,0,0,"216b27bacd4b"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["/cells/C07/E03/output","/cells/C07/E11/output","/cells/C07/E10/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"622d3e5e4ba2","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"NONE","unit":null},"raw":{"type":"u16","value":0,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null}},"B":{"key":"edge:C07_E12.sample","physical_line":1257,"whole_line_sha256_short12":"63df82070f12","payload":{"lines":[1257,1257],"byte_range":[103185,104399],"five":[1214,0,0,0,"1bf84e3060b0"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["edge:C07_E03.sample/output","edge:C07_E11.sample/output","edge:C07_E10.sample/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"622d3e5e4ba2","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"NONE","unit":null},"raw":{"type":"u16","value":0,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E01": {"A":{"key":"/cells/C08/E01","physical_line":1276,"whole_line_sha256_short12":"ae9981bd032a","payload":{"lines":[1276,1276],"byte_range":[88141,88808],"five":[667,0,0,0,"affaf58f9900"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C08/B","/cases/C08/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"efc772c0255c","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"}},"B":{"key":"edge:C08_E01.sample","physical_line":1259,"whole_line_sha256_short12":"27fc8b4cbf9a","payload":{"lines":[1259,1259],"byte_range":[104533,105341],"five":[808,0,0,0,"9f91ca06af06"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C08.given/B","node:C08.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"efc772c0255c","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E02": {"A":{"key":"/cells/C08/E02","physical_line":1277,"whole_line_sha256_short12":"b618ce67be59","payload":{"lines":[1277,1277],"byte_range":[88818,89398],"five":[580,0,0,0,"07e5e8294f4b"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E01/output","/cases/C08/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"990495c58db1","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":805371927,"unit":null}},"B":{"key":"edge:C08_E02.sample","physical_line":1260,"whole_line_sha256_short12":"64ecd087da6f","payload":{"lines":[1260,1260],"byte_range":[105394,106094],"five":[700,0,0,0,"cf1e2a373d99"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C08_E01.sample/output","node:C08.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"990495c58db1","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":805371927,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E03": {"A":{"key":"/cells/C08/E03","physical_line":1278,"whole_line_sha256_short12":"1dac7d176e28","payload":{"lines":[1278,1278],"byte_range":[89408,90517],"five":[1109,0,0,0,"e6dba47ba279"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"1073f372c1a7","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":768,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C08_E03.sample","physical_line":1261,"whole_line_sha256_short12":"e8b845924961","payload":{"lines":[1261,1261],"byte_range":[106151,107492],"five":[1341,0,0,0,"1c5f53f89671"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C08_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"1073f372c1a7","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":768,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E04": {"A":{"key":"/cells/C08/E04","physical_line":1279,"whole_line_sha256_short12":"cd393e7e15ea","payload":{"lines":[1279,1279],"byte_range":[90527,91127],"five":[600,0,0,0,"17598d1f5a7f"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C08_E04.sample","physical_line":1262,"whole_line_sha256_short12":"6aaa7f2a3066","payload":{"lines":[1262,1262],"byte_range":[107551,108275],"five":[724,0,0,0,"4e0ed57b7175"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C08_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E05": {"A":{"key":"/cells/C08/E05","physical_line":1280,"whole_line_sha256_short12":"668c1972f820","payload":{"lines":[1280,1280],"byte_range":[91137,91658],"five":[521,0,0,0,"1a471fe411a5"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C08_E05.sample","physical_line":1263,"whole_line_sha256_short12":"d9df01487784","payload":{"lines":[1263,1263],"byte_range":[108335,108960],"five":[625,0,0,0,"eb3887ca3533"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C08_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E06": {"A":{"key":"/cells/C08/E06","physical_line":1281,"whole_line_sha256_short12":"afff1ad49fc2","payload":{"lines":[1281,1281],"byte_range":[91668,92241],"five":[573,0,0,0,"2983f4b3fe19"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C08_E06.sample","physical_line":1264,"whole_line_sha256_short12":"ea2fe02a2930","payload":{"lines":[1264,1264],"byte_range":[109021,109712],"five":[691,0,0,0,"0740028b1029"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C08_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E07": {"A":{"key":"/cells/C08/E07","physical_line":1282,"whole_line_sha256_short12":"2e478853e96c","payload":{"lines":[1282,1282],"byte_range":[92251,92853],"five":[602,0,0,0,"7e536e3de3e2"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C08_E07.sample","physical_line":1265,"whole_line_sha256_short12":"b4b3fc47a526","payload":{"lines":[1265,1265],"byte_range":[109773,110495],"five":[722,0,0,0,"82010f67e41e"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C08_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E08": {"A":{"key":"/cells/C08/E08","physical_line":1283,"whole_line_sha256_short12":"4b2b1827b47c","payload":{"lines":[1283,1283],"byte_range":[92863,93719],"five":[856,0,0,0,"7bbb8f3779f2"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E03/output","E 源码索引 Q09","/cases/C08/N","/cases/C08/B","/cases/C08/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"578fe95a953d","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":66048,"unit":null}},"B":{"key":"edge:C08_E08.sample","physical_line":1266,"whole_line_sha256_short12":"2ac15685e6fc","payload":{"lines":[1266,1266],"byte_range":[110554,111594],"five":[1040,0,0,0,"c381b2f4a058"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["edge:C08_E03.sample/output","E 源码索引 Q09","node:C08.given/N","node:C08.given/B","node:C08.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"578fe95a953d","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":66048,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E09": {"A":{"key":"/cells/C08/E09","physical_line":1284,"whole_line_sha256_short12":"7fa3e1ded040","payload":{"lines":[1284,1284],"byte_range":[93729,94663],"five":[934,0,0,0,"471a4bd99986"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E08/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"08b64488abe6","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null}},"B":{"key":"edge:C08_E09.sample","physical_line":1267,"whole_line_sha256_short12":"6ab0c92b280c","payload":{"lines":[1267,1267],"byte_range":[111653,112775],"five":[1122,0,0,0,"f64e45a6bac4"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["edge:C08_E08.sample/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"08b64488abe6","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E10": {"A":{"key":"/cells/C08/E10","physical_line":1285,"whole_line_sha256_short12":"cc806a59fca7","payload":{"lines":[1285,1285],"byte_range":[94673,95320],"five":[647,0,0,0,"5aa6b0191842"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E08/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"f01f09e6ec88","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":1,"unit":null,"expression_type":"u32"}},"B":{"key":"edge:C08_E10.sample","physical_line":1268,"whole_line_sha256_short12":"8c7597620af7","payload":{"lines":[1268,1268],"byte_range":[112832,113609],"five":[777,0,0,0,"7b853616cef6"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["edge:C08_E08.sample/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"f01f09e6ec88","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":1,"unit":null,"expression_type":"u32"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E11": {"A":{"key":"/cells/C08/E11","physical_line":1286,"whole_line_sha256_short12":"f283e7d392da","payload":{"lines":[1286,1286],"byte_range":[95330,96415],"five":[1085,0,0,0,"2a9e768c36e0"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["/cells/C08/E09/output","/cases/C08/N","E 源码索引 Q16","/cases/C08/B"],"ordered_visits":["E09","placement","given.N","Q16","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q16"],"output_type":"record","output_sha256_short12":"c797cdb4d2e7","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C08_E11.sample","physical_line":1269,"whole_line_sha256_short12":"cb325c8dfe89","payload":{"lines":[1269,1269],"byte_range":[113669,114976],"five":[1307,0,0,0,"69098b16d1f6"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["edge:C08_E09.sample/output","node:C08.given/N","E 源码索引 Q16","node:C08.given/B"],"ordered_visits":["E09","placement","given.N","Q16","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q16"],"output_type":"record","output_sha256_short12":"c797cdb4d2e7","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C08.E12": {"A":{"key":"/cells/C08/E12","physical_line":1287,"whole_line_sha256_short12":"6b348d8e9099","payload":{"lines":[1287,1287],"byte_range":[96425,97618],"five":[1193,0,0,0,"881c3cfaf908"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["/cells/C08/E03/output","/cells/C08/E11/output","/cells/C08/E10/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"b185a1119d8b","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":1,"unit":null,"expression_type":"u32"}},"unit":null}},"B":{"key":"edge:C08_E12.sample","physical_line":1270,"whole_line_sha256_short12":"9b1a46c9411a","payload":{"lines":[1270,1270],"byte_range":[115038,116479],"five":[1441,0,0,0,"c1bf96455ead"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["edge:C08_E03.sample/output","edge:C08_E11.sample/output","edge:C08_E10.sample/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"b185a1119d8b","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":1,"unit":null,"expression_type":"u32"}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E01": {"A":{"key":"/cells/C09/E01","physical_line":1289,"whole_line_sha256_short12":"18a0ce8e63c0","payload":{"lines":[1289,1289],"byte_range":[97635,98302],"five":[667,0,0,0,"ba832e62c0d4"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C09/B","/cases/C09/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"1c6d20afe9cd","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":512,"end_exclusive":524,"length":12},"unit":"bytes"}},"B":{"key":"edge:C09_E01.sample","physical_line":1272,"whole_line_sha256_short12":"d5bce9068a5a","payload":{"lines":[1272,1272],"byte_range":[116614,117422],"five":[808,0,0,0,"947d5e142698"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C09.given/B","node:C09.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"1c6d20afe9cd","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":512,"end_exclusive":524,"length":12},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E02": {"A":{"key":"/cells/C09/E02","physical_line":1290,"whole_line_sha256_short12":"cb9ec8334d13","payload":{"lines":[1290,1290],"byte_range":[98312,98886],"five":[574,0,0,0,"28e6b8edf744"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E01/output","/cases/C09/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"cf3edec47649","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":131095,"unit":null}},"B":{"key":"edge:C09_E02.sample","physical_line":1273,"whole_line_sha256_short12":"1d8d862f4441","payload":{"lines":[1273,1273],"byte_range":[117475,118169],"five":[694,0,0,0,"bca0553b1fbf"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C09_E01.sample/output","node:C09.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"cf3edec47649","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":131095,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E03": {"A":{"key":"/cells/C09/E03","physical_line":1291,"whole_line_sha256_short12":"e696aa2d32d0","payload":{"lines":[1291,1291],"byte_range":[98896,100003],"five":[1107,0,0,0,"b95001be8ef2"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"f9022808655f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C09_E03.sample","physical_line":1274,"whole_line_sha256_short12":"022342ca1825","payload":{"lines":[1274,1274],"byte_range":[118226,119565],"five":[1339,0,0,0,"e7bb720913f3"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C09_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"f9022808655f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E04": {"A":{"key":"/cells/C09/E04","physical_line":1292,"whole_line_sha256_short12":"77bea49e95e6","payload":{"lines":[1292,1292],"byte_range":[100013,100613],"five":[600,0,0,0,"c239f3365a5f"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C09_E04.sample","physical_line":1275,"whole_line_sha256_short12":"3a6080a4e353","payload":{"lines":[1275,1275],"byte_range":[119624,120348],"five":[724,0,0,0,"8a800dc2ca72"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C09_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E05": {"A":{"key":"/cells/C09/E05","physical_line":1293,"whole_line_sha256_short12":"e10f75eb0b15","payload":{"lines":[1293,1293],"byte_range":[100623,101144],"five":[521,0,0,0,"c5f0c8e0f01b"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C09_E05.sample","physical_line":1276,"whole_line_sha256_short12":"8a5e03a7693e","payload":{"lines":[1276,1276],"byte_range":[120408,121033],"five":[625,0,0,0,"1a3db1e91c54"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C09_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E06": {"A":{"key":"/cells/C09/E06","physical_line":1294,"whole_line_sha256_short12":"ba34563a2b47","payload":{"lines":[1294,1294],"byte_range":[101154,101727],"five":[573,0,0,0,"f0ff4e5db2ba"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C09_E06.sample","physical_line":1277,"whole_line_sha256_short12":"e0282ef8fbe8","payload":{"lines":[1277,1277],"byte_range":[121094,121785],"five":[691,0,0,0,"13ac2316e8ca"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C09_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E07": {"A":{"key":"/cells/C09/E07","physical_line":1295,"whole_line_sha256_short12":"d98070fb59ef","payload":{"lines":[1295,1295],"byte_range":[101737,102339],"five":[602,0,0,0,"18da40c867e3"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C09_E07.sample","physical_line":1278,"whole_line_sha256_short12":"9a691f1ecd49","payload":{"lines":[1278,1278],"byte_range":[121846,122568],"five":[722,0,0,0,"7ec4de55965d"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C09_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E08": {"A":{"key":"/cells/C09/E08","physical_line":1296,"whole_line_sha256_short12":"8cd7a25bb52d","payload":{"lines":[1296,1296],"byte_range":[102349,103213],"five":[864,0,0,0,"7721c69a7161"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E03/output","E 源码索引 Q09","/cases/C09/N","/cases/C09/B","/cases/C09/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"980683ccb28e","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":134153216,"unit":null}},"B":{"key":"edge:C09_E08.sample","physical_line":1279,"whole_line_sha256_short12":"fb87f9169624","payload":{"lines":[1279,1279],"byte_range":[122627,123675],"five":[1048,0,0,0,"af5f7c1818cf"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["edge:C09_E03.sample/output","E 源码索引 Q09","node:C09.given/N","node:C09.given/B","node:C09.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"980683ccb28e","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":134153216,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E09": {"A":{"key":"/cells/C09/E09","physical_line":1297,"whole_line_sha256_short12":"b69bcd7356cb","payload":{"lines":[1297,1297],"byte_range":[103223,104160],"five":[937,0,0,0,"6bfb70729a81"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E08/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"56bfcda0ade2","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":1024,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"MSIX","unit":null},"symbol":"PCI_TPH_LOC_MSIX"},"unit":null}},"B":{"key":"edge:C09_E09.sample","physical_line":1280,"whole_line_sha256_short12":"35373c626e83","payload":{"lines":[1280,1280],"byte_range":[123734,124859],"five":[1125,0,0,0,"8f622774b370"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["edge:C09_E08.sample/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"56bfcda0ade2","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":1024,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"MSIX","unit":null},"symbol":"PCI_TPH_LOC_MSIX"},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E10": {"A":{"key":"/cells/C09/E10","physical_line":1298,"whole_line_sha256_short12":"8bc325f669d3","payload":{"lines":[1298,1298],"byte_range":[104170,104820],"five":[650,0,0,0,"c9c02db4ade4"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E08/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"7e3ed38e52ba","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"B":{"key":"edge:C09_E10.sample","physical_line":1281,"whole_line_sha256_short12":"b60729bd915c","payload":{"lines":[1281,1281],"byte_range":[124916,125696],"five":[780,0,0,0,"2dcfca8b6af9"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["edge:C09_E08.sample/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"7e3ed38e52ba","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E11": {"A":{"key":"/cells/C09/E11","physical_line":1299,"whole_line_sha256_short12":"ff419a5f470b","payload":{"lines":[1299,1299],"byte_range":[104830,105525],"five":[695,0,0,0,"b018466f70f0"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["/cells/C09/E09/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"5bd5b8b9d1ea","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null}},"B":{"key":"edge:C09_E11.sample","physical_line":1282,"whole_line_sha256_short12":"af622f027cd9","payload":{"lines":[1282,1282],"byte_range":[125756,126589],"five":[833,0,0,0,"2c54b360426f"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["edge:C09_E09.sample/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"5bd5b8b9d1ea","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C09.E12": {"A":{"key":"/cells/C09/E12","physical_line":1300,"whole_line_sha256_short12":"0acddfaa09fc","payload":{"lines":[1300,1300],"byte_range":[105535,106552],"five":[1017,0,0,0,"c962cdbc7ec1"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["/cells/C09/E03/output","/cells/C09/E11/output","/cells/C09/E10/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"fbbce3218314","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null}},"B":{"key":"edge:C09_E12.sample","physical_line":1283,"whole_line_sha256_short12":"d914d2100bbc","payload":{"lines":[1283,1283],"byte_range":[126651,127880],"five":[1229,0,0,0,"658d09a9b2f1"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["edge:C09_E03.sample/output","edge:C09_E11.sample/output","edge:C09_E10.sample/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"fbbce3218314","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E01": {"A":{"key":"/cells/C10/E01","physical_line":1302,"whole_line_sha256_short12":"18b92dc76feb","payload":{"lines":[1302,1302],"byte_range":[106569,107236],"five":[667,0,0,0,"8e7e9de7dd6d"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C10/B","/cases/C10/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"669b91db8ba9","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":544,"end_exclusive":556,"length":12},"unit":"bytes"}},"B":{"key":"edge:C10_E01.sample","physical_line":1285,"whole_line_sha256_short12":"506e627afbc7","payload":{"lines":[1285,1285],"byte_range":[128012,128820],"five":[808,0,0,0,"21474f322f6e"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C10.given/B","node:C10.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"669b91db8ba9","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":544,"end_exclusive":556,"length":12},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E02": {"A":{"key":"/cells/C10/E02","physical_line":1303,"whole_line_sha256_short12":"4b86690e9616","payload":{"lines":[1303,1303],"byte_range":[107246,107818],"five":[572,0,0,0,"c6b456d41e62"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E01/output","/cases/C10/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"B":{"key":"edge:C10_E02.sample","physical_line":1286,"whole_line_sha256_short12":"eb025cdb7ceb","payload":{"lines":[1286,1286],"byte_range":[128873,129565],"five":[692,0,0,0,"c0478277f2d5"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C10_E01.sample/output","node:C10.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E03": {"A":{"key":"/cells/C10/E03","physical_line":1304,"whole_line_sha256_short12":"32405095ad02","payload":{"lines":[1304,1304],"byte_range":[107828,108935],"five":[1107,0,0,0,"bbe5b13f2e3b"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C10_E03.sample","physical_line":1287,"whole_line_sha256_short12":"d3b9ad0c46d1","payload":{"lines":[1287,1287],"byte_range":[129622,130961],"five":[1339,0,0,0,"18b7450e82e6"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C10_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E04": {"A":{"key":"/cells/C10/E04","physical_line":1305,"whole_line_sha256_short12":"a79b18202ea8","payload":{"lines":[1305,1305],"byte_range":[108945,109545],"five":[600,0,0,0,"c09cb5efe1e8"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C10_E04.sample","physical_line":1288,"whole_line_sha256_short12":"592e0af7da7f","payload":{"lines":[1288,1288],"byte_range":[131020,131744],"five":[724,0,0,0,"da3de30e4455"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C10_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E05": {"A":{"key":"/cells/C10/E05","physical_line":1306,"whole_line_sha256_short12":"501850ae26df","payload":{"lines":[1306,1306],"byte_range":[109555,110076],"five":[521,0,0,0,"bbc0304a94c8"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C10_E05.sample","physical_line":1289,"whole_line_sha256_short12":"03261c4948e9","payload":{"lines":[1289,1289],"byte_range":[131804,132429],"five":[625,0,0,0,"45db56e1c1c6"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C10_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E06": {"A":{"key":"/cells/C10/E06","physical_line":1307,"whole_line_sha256_short12":"81275a573f29","payload":{"lines":[1307,1307],"byte_range":[110086,110659],"five":[573,0,0,0,"5180bc2ee4b0"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C10_E06.sample","physical_line":1290,"whole_line_sha256_short12":"5b5bebf24393","payload":{"lines":[1290,1290],"byte_range":[132490,133181],"five":[691,0,0,0,"60deab68f9ca"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C10_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E07": {"A":{"key":"/cells/C10/E07","physical_line":1308,"whole_line_sha256_short12":"b5baf611d028","payload":{"lines":[1308,1308],"byte_range":[110669,111271],"five":[602,0,0,0,"92c7c2b1d05f"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C10_E07.sample","physical_line":1291,"whole_line_sha256_short12":"b09883307616","payload":{"lines":[1291,1291],"byte_range":[133242,133964],"five":[722,0,0,0,"f6d924468e8b"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C10_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E08": {"A":{"key":"/cells/C10/E08","physical_line":1309,"whole_line_sha256_short12":"0b0deaf1cc3c","payload":{"lines":[1309,1309],"byte_range":[111281,112141],"five":[860,0,0,0,"8a917c524a41"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E03/output","E 源码索引 Q09","/cases/C10/N","/cases/C10/B","/cases/C10/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"16cb5a2b8376","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":5572096,"unit":null}},"B":{"key":"edge:C10_E08.sample","physical_line":1292,"whole_line_sha256_short12":"14ded9c13304","payload":{"lines":[1292,1292],"byte_range":[134023,135067],"five":[1044,0,0,0,"a329f565f86e"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["edge:C10_E03.sample/output","E 源码索引 Q09","node:C10.given/N","node:C10.given/B","node:C10.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"16cb5a2b8376","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":5572096,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E09": {"A":{"key":"/cells/C10/E09","physical_line":1310,"whole_line_sha256_short12":"8c5195c3bc9a","payload":{"lines":[1310,1310],"byte_range":[112151,113077],"five":[926,0,0,0,"50ca48fd3e0d"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E08/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"c05718b74d6a","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":1536,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"UNNAMED","unit":null},"symbol":null},"unit":null}},"B":{"key":"edge:C10_E09.sample","physical_line":1293,"whole_line_sha256_short12":"de3f142bbfee","payload":{"lines":[1293,1293],"byte_range":[135126,136238],"five":[1112,0,0,0,"60db4c9b546f"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["edge:C10_E08.sample/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"c05718b74d6a","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":1536,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"UNNAMED","unit":null},"symbol":null},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E10": {"A":{"key":"/cells/C10/E10","physical_line":1311,"whole_line_sha256_short12":"5c99348fc938","payload":{"lines":[1311,1311],"byte_range":[113087,113735],"five":[648,0,0,0,"96039ee819d2"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E08/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"7459275271c0","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":85,"unit":null,"expression_type":"u32"}},"B":{"key":"edge:C10_E10.sample","physical_line":1294,"whole_line_sha256_short12":"3c6facf56a20","payload":{"lines":[1294,1294],"byte_range":[136295,137073],"five":[778,0,0,0,"eb55488ce5ac"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["edge:C10_E08.sample/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"7459275271c0","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":85,"unit":null,"expression_type":"u32"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E11": {"A":{"key":"/cells/C10/E11","physical_line":1312,"whole_line_sha256_short12":"3dfe2bfa5d55","payload":{"lines":[1312,1312],"byte_range":[113745,114434],"five":[689,0,0,0,"84bb0c4da152"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["/cells/C10/E09/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"02fb198d20e6","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null}},"B":{"key":"edge:C10_E11.sample","physical_line":1295,"whole_line_sha256_short12":"0485a479c7de","payload":{"lines":[1295,1295],"byte_range":[137133,137960],"five":[827,0,0,0,"55c3095b372d"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["edge:C10_E09.sample/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"02fb198d20e6","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C10.E12": {"A":{"key":"/cells/C10/E12","physical_line":1313,"whole_line_sha256_short12":"517c26d25a01","payload":{"lines":[1313,1313],"byte_range":[114444,115453],"five":[1009,0,0,0,"02674ba0522b"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["/cells/C10/E03/output","/cells/C10/E11/output","/cells/C10/E10/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"cdf5f5bc832f","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":85,"unit":null,"expression_type":"u32"}},"unit":null}},"B":{"key":"edge:C10_E12.sample","physical_line":1296,"whole_line_sha256_short12":"df3f1e6221a3","payload":{"lines":[1296,1296],"byte_range":[138022,139243],"five":[1221,0,0,0,"e99b8307efe2"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["edge:C10_E03.sample/output","edge:C10_E11.sample/output","edge:C10_E10.sample/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"cdf5f5bc832f","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":85,"unit":null,"expression_type":"u32"}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E01": {"A":{"key":"/cells/C11/E01","physical_line":1315,"whole_line_sha256_short12":"1afc71e764ba","payload":{"lines":[1315,1315],"byte_range":[115470,116137],"five":[667,0,0,0,"720cf0101ac5"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C11/B","/cases/C11/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"fb09b883e405","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":576,"end_exclusive":587,"length":11},"unit":"bytes"}},"B":{"key":"edge:C11_E01.sample","physical_line":1298,"whole_line_sha256_short12":"36e176d8bffb","payload":{"lines":[1298,1298],"byte_range":[139371,140179],"five":[808,0,0,0,"8b1395edd678"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C11.given/B","node:C11.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"fb09b883e405","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":576,"end_exclusive":587,"length":11},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E02": {"A":{"key":"/cells/C11/E02","physical_line":1316,"whole_line_sha256_short12":"58b1a83a08da","payload":{"lines":[1316,1316],"byte_range":[116147,116719],"five":[572,0,0,0,"ae97bf42fb2e"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E01/output","/cases/C11/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"B":{"key":"edge:C11_E02.sample","physical_line":1299,"whole_line_sha256_short12":"3d8f92a2ebb0","payload":{"lines":[1299,1299],"byte_range":[140232,140924],"five":[692,0,0,0,"fe041bb6567e"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C11_E01.sample/output","node:C11.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E03": {"A":{"key":"/cells/C11/E03","physical_line":1317,"whole_line_sha256_short12":"def5ef616212","payload":{"lines":[1317,1317],"byte_range":[116729,117836],"five":[1107,0,0,0,"cd630aab76d6"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C11_E03.sample","physical_line":1300,"whole_line_sha256_short12":"b9776eedbb2f","payload":{"lines":[1300,1300],"byte_range":[140981,142320],"five":[1339,0,0,0,"6cb45f7faa7c"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C11_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E04": {"A":{"key":"/cells/C11/E04","physical_line":1318,"whole_line_sha256_short12":"36b14d7b7e6f","payload":{"lines":[1318,1318],"byte_range":[117846,118446],"five":[600,0,0,0,"ef99541ca855"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C11_E04.sample","physical_line":1301,"whole_line_sha256_short12":"ec765b65bb80","payload":{"lines":[1301,1301],"byte_range":[142379,143103],"five":[724,0,0,0,"d3e3079ca743"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C11_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E05": {"A":{"key":"/cells/C11/E05","physical_line":1319,"whole_line_sha256_short12":"28a2c5d47356","payload":{"lines":[1319,1319],"byte_range":[118456,118977],"five":[521,0,0,0,"d6e342544bae"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C11_E05.sample","physical_line":1302,"whole_line_sha256_short12":"697f7dc2f042","payload":{"lines":[1302,1302],"byte_range":[143163,143788],"five":[625,0,0,0,"d4a53f48c941"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C11_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E06": {"A":{"key":"/cells/C11/E06","physical_line":1320,"whole_line_sha256_short12":"2a1fd3c3e3a0","payload":{"lines":[1320,1320],"byte_range":[118987,119560],"five":[573,0,0,0,"a3462b2d60e5"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C11_E06.sample","physical_line":1303,"whole_line_sha256_short12":"17bd52d2d217","payload":{"lines":[1303,1303],"byte_range":[143849,144540],"five":[691,0,0,0,"7a460c516945"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C11_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E07": {"A":{"key":"/cells/C11/E07","physical_line":1321,"whole_line_sha256_short12":"ee3fc5a1cb90","payload":{"lines":[1321,1321],"byte_range":[119570,120172],"five":[602,0,0,0,"1642c55ef07a"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C11_E07.sample","physical_line":1304,"whole_line_sha256_short12":"889c9ccb32a4","payload":{"lines":[1304,1304],"byte_range":[144601,145323],"five":[722,0,0,0,"46789222e0fd"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C11_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E08": {"A":{"key":"/cells/C11/E08","physical_line":1322,"whole_line_sha256_short12":"0bb4abbd5e88","payload":{"lines":[1322,1322],"byte_range":[120182,121034],"five":[852,0,0,0,"7a73bcc114ff"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E03/output","E 源码索引 Q09","/cases/C11/N","/cases/C11/B","/cases/C11/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"cfb964cf5bf9","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":512,"unit":null}},"B":{"key":"edge:C11_E08.sample","physical_line":1305,"whole_line_sha256_short12":"44f5f291de21","payload":{"lines":[1305,1305],"byte_range":[145382,146418],"five":[1036,0,0,0,"04dc1332a5fd"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["edge:C11_E03.sample/output","E 源码索引 Q09","node:C11.given/N","node:C11.given/B","node:C11.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"cfb964cf5bf9","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":512,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E09": {"A":{"key":"/cells/C11/E09","physical_line":1323,"whole_line_sha256_short12":"11f6162265d5","payload":{"lines":[1323,1323],"byte_range":[121044,121978],"five":[934,0,0,0,"9d81753366fd"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E08/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"08b64488abe6","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null}},"B":{"key":"edge:C11_E09.sample","physical_line":1306,"whole_line_sha256_short12":"43d6f3d14c1a","payload":{"lines":[1306,1306],"byte_range":[146477,147599],"five":[1122,0,0,0,"718ae03b96cf"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["edge:C11_E08.sample/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"08b64488abe6","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E10": {"A":{"key":"/cells/C11/E10","physical_line":1324,"whole_line_sha256_short12":"c1b6e9937721","payload":{"lines":[1324,1324],"byte_range":[121988,122635],"five":[647,0,0,0,"e1127984245a"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E08/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"d3a7cf2dc389","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"B":{"key":"edge:C11_E10.sample","physical_line":1307,"whole_line_sha256_short12":"f5b962ab5a75","payload":{"lines":[1307,1307],"byte_range":[147656,148433],"five":[777,0,0,0,"018b2b0d20b2"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["edge:C11_E08.sample/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"d3a7cf2dc389","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E11": {"A":{"key":"/cells/C11/E11","physical_line":1325,"whole_line_sha256_short12":"84e4601bfc23","payload":{"lines":[1325,1325],"byte_range":[122645,123731],"five":[1086,0,0,0,"5246a88d1355"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["/cells/C11/E09/output","/cases/C11/N","E 源码索引 Q16","/cases/C11/B"],"ordered_visits":["E09","placement","given.N","Q16","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q16"],"output_type":"record","output_sha256_short12":"6ee3410d605e","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":576,"end_exclusive":588,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C11_E11.sample","physical_line":1308,"whole_line_sha256_short12":"45e206d26c29","payload":{"lines":[1308,1308],"byte_range":[148493,149801],"five":[1308,0,0,0,"8a0fb56c736c"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["edge:C11_E09.sample/output","node:C11.given/N","E 源码索引 Q16","node:C11.given/B"],"ordered_visits":["E09","placement","given.N","Q16","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q16"],"output_type":"record","output_sha256_short12":"6ee3410d605e","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":576,"end_exclusive":588,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C11.E12": {"A":{"key":"/cells/C11/E12","physical_line":1326,"whole_line_sha256_short12":"57ebfc391f91","payload":{"lines":[1326,1326],"byte_range":[123741,124935],"five":[1194,0,0,0,"b5229c9fbfd4"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["/cells/C11/E03/output","/cells/C11/E11/output","/cells/C11/E10/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"0011642fa2b1","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":576,"end_exclusive":588,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null}},"B":{"key":"edge:C11_E12.sample","physical_line":1309,"whole_line_sha256_short12":"e95b8360f70e","payload":{"lines":[1309,1309],"byte_range":[149863,151305],"five":[1442,0,0,0,"b3bbfc933c8d"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["edge:C11_E03.sample/output","edge:C11_E11.sample/output","edge:C11_E10.sample/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"0011642fa2b1","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":576,"end_exclusive":588,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E01": {"A":{"key":"/cells/C12/E01","physical_line":1328,"whole_line_sha256_short12":"ce9516685c85","payload":{"lines":[1328,1328],"byte_range":[124952,125617],"five":[665,0,0,0,"3ec68c090463"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C12/B","/cases/C12/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"7a5e1adbc482","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":608,"end_exclusive":616,"length":8},"unit":"bytes"}},"B":{"key":"edge:C12_E01.sample","physical_line":1311,"whole_line_sha256_short12":"b05c060ebcf1","payload":{"lines":[1311,1311],"byte_range":[151439,152245],"five":[806,0,0,0,"427f0931f680"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C12.given/B","node:C12.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"7a5e1adbc482","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":608,"end_exclusive":616,"length":8},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E02": {"A":{"key":"/cells/C12/E02","physical_line":1329,"whole_line_sha256_short12":"985c3f1ab2bf","payload":{"lines":[1329,1329],"byte_range":[125627,126199],"five":[572,0,0,0,"84b2535008c9"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E01/output","/cases/C12/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"B":{"key":"edge:C12_E02.sample","physical_line":1312,"whole_line_sha256_short12":"1b1c8c83b882","payload":{"lines":[1312,1312],"byte_range":[152298,152990],"five":[692,0,0,0,"b4b8b2b39d72"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C12_E01.sample/output","node:C12.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E03": {"A":{"key":"/cells/C12/E03","physical_line":1330,"whole_line_sha256_short12":"373a375545c7","payload":{"lines":[1330,1330],"byte_range":[126209,127316],"five":[1107,0,0,0,"0b70966c9744"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C12_E03.sample","physical_line":1313,"whole_line_sha256_short12":"bcb2a02a850b","payload":{"lines":[1313,1313],"byte_range":[153047,154386],"five":[1339,0,0,0,"d4cdd971a4f1"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C12_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E04": {"A":{"key":"/cells/C12/E04","physical_line":1331,"whole_line_sha256_short12":"c5c08efe65f3","payload":{"lines":[1331,1331],"byte_range":[127326,127926],"five":[600,0,0,0,"b7a8e6d0a296"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C12_E04.sample","physical_line":1314,"whole_line_sha256_short12":"3c519fce6d8d","payload":{"lines":[1314,1314],"byte_range":[154445,155169],"five":[724,0,0,0,"b12bc0f0664a"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C12_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E05": {"A":{"key":"/cells/C12/E05","physical_line":1332,"whole_line_sha256_short12":"3ea9c8b69c69","payload":{"lines":[1332,1332],"byte_range":[127936,128457],"five":[521,0,0,0,"8da3384b4d22"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C12_E05.sample","physical_line":1315,"whole_line_sha256_short12":"c8e76d5fdfbd","payload":{"lines":[1315,1315],"byte_range":[155229,155854],"five":[625,0,0,0,"0598551f5af3"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C12_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E06": {"A":{"key":"/cells/C12/E06","physical_line":1333,"whole_line_sha256_short12":"4304a724ee0c","payload":{"lines":[1333,1333],"byte_range":[128467,129040],"five":[573,0,0,0,"7ab91b8e605b"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C12_E06.sample","physical_line":1316,"whole_line_sha256_short12":"4123c0f04728","payload":{"lines":[1316,1316],"byte_range":[155915,156606],"five":[691,0,0,0,"a64f15fc1a1e"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C12_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E07": {"A":{"key":"/cells/C12/E07","physical_line":1334,"whole_line_sha256_short12":"ba0abebc2131","payload":{"lines":[1334,1334],"byte_range":[129050,129652],"five":[602,0,0,0,"9890405b8808"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C12_E07.sample","physical_line":1317,"whole_line_sha256_short12":"c755382434c0","payload":{"lines":[1317,1317],"byte_range":[156667,157389],"five":[722,0,0,0,"c295c31a4d67"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C12_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E08": {"A":{"key":"/cells/C12/E08","physical_line":1335,"whole_line_sha256_short12":"b436a0e37b12","payload":{"lines":[1335,1335],"byte_range":[129662,130527],"five":[865,0,0,0,"6f5b873fc1d5"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E03/output","E 源码索引 Q09","/cases/C12/N","/cases/C12/B","/cases/C12/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"40d822f0440a","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":2147485185,"unit":null}},"B":{"key":"edge:C12_E08.sample","physical_line":1318,"whole_line_sha256_short12":"fe3649e60dfc","payload":{"lines":[1318,1318],"byte_range":[157448,158497],"five":[1049,0,0,0,"486f81bdadd2"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["edge:C12_E03.sample/output","E 源码索引 Q09","node:C12.given/N","node:C12.given/B","node:C12.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"40d822f0440a","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":2147485185,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E09": {"A":{"key":"/cells/C12/E09","physical_line":1336,"whole_line_sha256_short12":"f53a929fe7ea","payload":{"lines":[1336,1336],"byte_range":[130537,131463],"five":[926,0,0,0,"65e38d3a2aa1"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E08/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"c05718b74d6a","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":1536,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"UNNAMED","unit":null},"symbol":null},"unit":null}},"B":{"key":"edge:C12_E09.sample","physical_line":1319,"whole_line_sha256_short12":"875fa3f1fe53","payload":{"lines":[1319,1319],"byte_range":[158556,159668],"five":[1112,0,0,0,"31065b5287f5"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["edge:C12_E08.sample/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"c05718b74d6a","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":1536,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"UNNAMED","unit":null},"symbol":null},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E10": {"A":{"key":"/cells/C12/E10","physical_line":1337,"whole_line_sha256_short12":"ac27b27c6b97","payload":{"lines":[1337,1337],"byte_range":[131473,132120],"five":[647,0,0,0,"a7fb348edd33"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E08/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"d3a7cf2dc389","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"B":{"key":"edge:C12_E10.sample","physical_line":1320,"whole_line_sha256_short12":"12f8fdf1a1a8","payload":{"lines":[1320,1320],"byte_range":[159725,160502],"five":[777,0,0,0,"ad27e482fdb2"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["edge:C12_E08.sample/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"d3a7cf2dc389","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E11": {"A":{"key":"/cells/C12/E11","physical_line":1338,"whole_line_sha256_short12":"7af626034790","payload":{"lines":[1338,1338],"byte_range":[132130,132819],"five":[689,0,0,0,"06c832ba9b89"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["/cells/C12/E09/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"02fb198d20e6","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null}},"B":{"key":"edge:C12_E11.sample","physical_line":1321,"whole_line_sha256_short12":"81b8c075de98","payload":{"lines":[1321,1321],"byte_range":[160562,161389],"five":[827,0,0,0,"e2a28901655d"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["edge:C12_E09.sample/output"],"ordered_visits":["E09","placement"],"unvisited":["N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"02fb198d20e6","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C12.E12": {"A":{"key":"/cells/C12/E12","physical_line":1339,"whole_line_sha256_short12":"cdc77d832bf9","payload":{"lines":[1339,1339],"byte_range":[132829,133837],"five":[1008,0,0,0,"9d3380b86769"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["/cells/C12/E03/output","/cells/C12/E11/output","/cells/C12/E10/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"bcb8af5f2e41","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null}},"B":{"key":"edge:C12_E12.sample","physical_line":1322,"whole_line_sha256_short12":"d8013915d778","payload":{"lines":[1322,1322],"byte_range":[161451,162671],"five":[1220,0,0,0,"8227d1ed6df8"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["edge:C12_E03.sample/output","edge:C12_E11.sample/output","edge:C12_E10.sample/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"bcb8af5f2e41","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E01": {"A":{"key":"/cells/C13/E01","physical_line":1341,"whole_line_sha256_short12":"79a4e0125510","payload":{"lines":[1341,1341],"byte_range":[133854,134521],"five":[667,0,0,0,"017ab1e6ccbb"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C13/B","/cases/C13/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"c089b8a64b89","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":640,"end_exclusive":652,"length":12},"unit":"bytes"}},"B":{"key":"edge:C13_E01.sample","physical_line":1324,"whole_line_sha256_short12":"122d8de3b174","payload":{"lines":[1324,1324],"byte_range":[162800,163608],"five":[808,0,0,0,"87f905270f44"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C13.given/B","node:C13.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"c089b8a64b89","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":640,"end_exclusive":652,"length":12},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E02": {"A":{"key":"/cells/C13/E02","physical_line":1342,"whole_line_sha256_short12":"33131f395af3","payload":{"lines":[1342,1342],"byte_range":[134531,135103],"five":[572,0,0,0,"e58a9f995ca0"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E01/output","/cases/C13/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"B":{"key":"edge:C13_E02.sample","physical_line":1325,"whole_line_sha256_short12":"bde0262a34cd","payload":{"lines":[1325,1325],"byte_range":[163661,164353],"five":[692,0,0,0,"87a5b0ed9af6"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C13_E01.sample/output","node:C13.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E03": {"A":{"key":"/cells/C13/E03","physical_line":1343,"whole_line_sha256_short12":"5ad5189d2988","payload":{"lines":[1343,1343],"byte_range":[135113,136220],"five":[1107,0,0,0,"b77ac8c9c20e"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C13_E03.sample","physical_line":1326,"whole_line_sha256_short12":"c4760755cfc6","payload":{"lines":[1326,1326],"byte_range":[164410,165749],"five":[1339,0,0,0,"33222f5b6367"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C13_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E04": {"A":{"key":"/cells/C13/E04","physical_line":1344,"whole_line_sha256_short12":"65902403b768","payload":{"lines":[1344,1344],"byte_range":[136230,136830],"five":[600,0,0,0,"caa4064a72b6"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C13_E04.sample","physical_line":1327,"whole_line_sha256_short12":"851e32439173","payload":{"lines":[1327,1327],"byte_range":[165808,166532],"five":[724,0,0,0,"14dbba4bf416"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E05": {"A":{"key":"/cells/C13/E05","physical_line":1345,"whole_line_sha256_short12":"a4faec13c2a0","payload":{"lines":[1345,1345],"byte_range":[136840,137361],"five":[521,0,0,0,"5c5dc58e439c"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C13_E05.sample","physical_line":1328,"whole_line_sha256_short12":"34d2b3723a86","payload":{"lines":[1328,1328],"byte_range":[166592,167217],"five":[625,0,0,0,"a5c0468a4884"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E06": {"A":{"key":"/cells/C13/E06","physical_line":1346,"whole_line_sha256_short12":"68ec5b485eb8","payload":{"lines":[1346,1346],"byte_range":[137371,137944],"five":[573,0,0,0,"d9f08b281de6"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C13_E06.sample","physical_line":1329,"whole_line_sha256_short12":"b8130aa87138","payload":{"lines":[1329,1329],"byte_range":[167278,167969],"five":[691,0,0,0,"1cb558312e97"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E07": {"A":{"key":"/cells/C13/E07","physical_line":1347,"whole_line_sha256_short12":"76ce422faa03","payload":{"lines":[1347,1347],"byte_range":[137954,138556],"five":[602,0,0,0,"961f59d24fda"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C13_E07.sample","physical_line":1330,"whole_line_sha256_short12":"2eba509a8491","payload":{"lines":[1330,1330],"byte_range":[168030,168752],"five":[722,0,0,0,"12a06110208f"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E08": {"A":{"key":"/cells/C13/E08","physical_line":1348,"whole_line_sha256_short12":"78c8e15f3369","payload":{"lines":[1348,1348],"byte_range":[138566,139493],"five":[927,0,0,0,"097a04a134bf"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E03/output","E 源码索引 Q09","/cases/C13/N","/cases/C13/B","/cases/C13/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":644,"width":4,"visible":[640,652]},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C13_E08.sample","physical_line":1331,"whole_line_sha256_short12":"36560e367c17","payload":{"lines":[1331,1331],"byte_range":[168811,169934],"five":[1123,0,0,0,"7eb09fdd9a71"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E03.sample/output","E 源码索引 Q09","node:C13.given/N","node:C13.given/B","node:C13.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":644,"width":4,"visible":[640,652],"family":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E09": {"A":{"key":"/cells/C13/E09","physical_line":1349,"whole_line_sha256_short12":"f4893a061082","payload":{"lines":[1349,1349],"byte_range":[139503,140100],"five":[597,0,0,0,"c669c5b5c6b4"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":644,"width":4,"visible":[640,652]},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C13_E09.sample","physical_line":1332,"whole_line_sha256_short12":"d2e0d5221b40","payload":{"lines":[1332,1332],"byte_range":[169993,170712],"five":[719,0,0,0,"4eb77577d6b1"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":644,"width":4,"visible":[640,652],"family":"TPH"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E10": {"A":{"key":"/cells/C13/E10","physical_line":1350,"whole_line_sha256_short12":"2c490743c777","payload":{"lines":[1350,1350],"byte_range":[140110,140679],"five":[569,0,0,0,"d3109c53cb37"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":644,"width":4,"visible":[640,652]},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C13_E10.sample","physical_line":1333,"whole_line_sha256_short12":"c3f5fccd4fb8","payload":{"lines":[1333,1333],"byte_range":[170769,171452],"five":[683,0,0,0,"6b46f1fa05fc"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":644,"width":4,"visible":[640,652],"family":"TPH"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E11": {"A":{"key":"/cells/C13/E11","physical_line":1351,"whole_line_sha256_short12":"889be68f93d7","payload":{"lines":[1351,1351],"byte_range":[140689,141330],"five":[641,0,0,0,"946f6e2723d0"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C13/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":644,"width":4,"visible":[640,652]},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C13_E11.sample","physical_line":1334,"whole_line_sha256_short12":"ae180a8f7e2f","payload":{"lines":[1334,1334],"byte_range":[171512,172281],"five":[769,0,0,0,"cea11d3b6d31"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C13_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":644,"width":4,"visible":[640,652],"family":"TPH"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C13.E12": {"A":{"key":"/cells/C13/E12","physical_line":1352,"whole_line_sha256_short12":"b33cf9d10655","payload":{"lines":[1352,1352],"byte_range":[141340,142076],"five":[736,0,0,0,"aaf8ec6ab9cf"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["placement"],"actual_native_read_keys":["/cells/C13/E03/output","/cells/C13/E11/output"],"ordered_visits":["E03","family","E11"],"unvisited":["E06","E07","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":644,"width":4,"visible":[640,652]},"via":["E09","E11","E12"]},"events":[],"result_value":null},"B":{"key":"edge:C13_E12.sample","physical_line":1335,"whole_line_sha256_short12":"0d22097f5adc","payload":{"lines":[1335,1335],"byte_range":[172343,173234],"five":[891,0,0,0,"71b0ccaccc77"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["placement"],"actual_native_read_keys":["edge:C13_E03.sample/output","edge:C13_E11.sample/output"],"ordered_visits":["E03","family","E11"],"unvisited":["E06","E07","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":644,"width":4,"visible":[640,652],"family":"TPH"},"via":["E09","E11","E12"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E01": {"A":{"key":"/cells/C14/E01","physical_line":1354,"whole_line_sha256_short12":"4eed58d859da","payload":{"lines":[1354,1354],"byte_range":[142093,142758],"five":[665,0,0,0,"af331230fbde"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C14/B","/cases/C14/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"5babe3cbeece","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":672,"end_exclusive":679,"length":7},"unit":"bytes"}},"B":{"key":"edge:C14_E01.sample","physical_line":1337,"whole_line_sha256_short12":"8a99f56e6c12","payload":{"lines":[1337,1337],"byte_range":[173365,174171],"five":[806,0,0,0,"1cca8f3b6449"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C14.given/B","node:C14.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"5babe3cbeece","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":672,"end_exclusive":679,"length":7},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E02": {"A":{"key":"/cells/C14/E02","physical_line":1355,"whole_line_sha256_short12":"2a28e9b99938","payload":{"lines":[1355,1355],"byte_range":[142768,143340],"five":[572,0,0,0,"189739ea9bd0"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E01/output","/cases/C14/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"B":{"key":"edge:C14_E02.sample","physical_line":1338,"whole_line_sha256_short12":"1f7f3d65156d","payload":{"lines":[1338,1338],"byte_range":[174224,174916],"five":[692,0,0,0,"494cae39fd87"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C14_E01.sample/output","node:C14.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E03": {"A":{"key":"/cells/C14/E03","physical_line":1356,"whole_line_sha256_short12":"3d05ae0b0d7c","payload":{"lines":[1356,1356],"byte_range":[143350,144457],"five":[1107,0,0,0,"aa498279acbf"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C14_E03.sample","physical_line":1339,"whole_line_sha256_short12":"5eb9fd03acd2","payload":{"lines":[1339,1339],"byte_range":[174973,176312],"five":[1339,0,0,0,"534111ebb3b7"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C14_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E04": {"A":{"key":"/cells/C14/E04","physical_line":1357,"whole_line_sha256_short12":"45e9fb347f39","payload":{"lines":[1357,1357],"byte_range":[144467,145067],"five":[600,0,0,0,"14be8330ffc8"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C14_E04.sample","physical_line":1340,"whole_line_sha256_short12":"2cbd943a6910","payload":{"lines":[1340,1340],"byte_range":[176371,177095],"five":[724,0,0,0,"1d891b469715"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E05": {"A":{"key":"/cells/C14/E05","physical_line":1358,"whole_line_sha256_short12":"d019d40e2954","payload":{"lines":[1358,1358],"byte_range":[145077,145598],"five":[521,0,0,0,"6eeace748792"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C14_E05.sample","physical_line":1341,"whole_line_sha256_short12":"bf96636e944c","payload":{"lines":[1341,1341],"byte_range":[177155,177780],"five":[625,0,0,0,"cd4c6dc4e535"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E06": {"A":{"key":"/cells/C14/E06","physical_line":1359,"whole_line_sha256_short12":"aa525d1fcbf0","payload":{"lines":[1359,1359],"byte_range":[145608,146181],"five":[573,0,0,0,"f7a958dfca41"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C14_E06.sample","physical_line":1342,"whole_line_sha256_short12":"612324ad4659","payload":{"lines":[1342,1342],"byte_range":[177841,178532],"five":[691,0,0,0,"d9654045e1df"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E07": {"A":{"key":"/cells/C14/E07","physical_line":1360,"whole_line_sha256_short12":"813f50a1a251","payload":{"lines":[1360,1360],"byte_range":[146191,146793],"five":[602,0,0,0,"15ee7a5b1e99"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C14_E07.sample","physical_line":1343,"whole_line_sha256_short12":"f94cfadd4f6e","payload":{"lines":[1343,1343],"byte_range":[178593,179315],"five":[722,0,0,0,"eca1e0b972c1"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E08": {"A":{"key":"/cells/C14/E08","physical_line":1361,"whole_line_sha256_short12":"3c3804883014","payload":{"lines":[1361,1361],"byte_range":[146803,147648],"five":[845,0,0,0,"9c8ee07df87a"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E03/output","E 源码索引 Q09","/cases/C14/N","/cases/C14/B"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8"],"unvisited":["W"],"actual_source_slots":["Q09"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":676,"width":4,"visible":[672,679]},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C14_E08.sample","physical_line":1344,"whole_line_sha256_short12":"ae8328864e36","payload":{"lines":[1344,1344],"byte_range":[179374,180397],"five":[1023,0,0,0,"25894c7fa278"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E03.sample/output","E 源码索引 Q09","node:C14.given/N","node:C14.given/B"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8"],"unvisited":["W"],"actual_source_slots":["Q09"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":676,"width":4,"visible":[672,679],"family":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E09": {"A":{"key":"/cells/C14/E09","physical_line":1362,"whole_line_sha256_short12":"dd7917b37e55","payload":{"lines":[1362,1362],"byte_range":[147658,148249],"five":[591,0,0,0,"d408e2029cd1"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":676,"width":4,"visible":[672,679]},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C14_E09.sample","physical_line":1345,"whole_line_sha256_short12":"ea0e55eae3af","payload":{"lines":[1345,1345],"byte_range":[180456,181169],"five":[713,0,0,0,"e9651f95f5f2"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":676,"width":4,"visible":[672,679],"family":"TPH"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E10": {"A":{"key":"/cells/C14/E10","physical_line":1363,"whole_line_sha256_short12":"a3ed2319b66b","payload":{"lines":[1363,1363],"byte_range":[148259,148822],"five":[563,0,0,0,"5af8b297975f"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":676,"width":4,"visible":[672,679]},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C14_E10.sample","physical_line":1346,"whole_line_sha256_short12":"a473c3859da4","payload":{"lines":[1346,1346],"byte_range":[181226,181903],"five":[677,0,0,0,"a1287ac1d59d"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":676,"width":4,"visible":[672,679],"family":"TPH"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E11": {"A":{"key":"/cells/C14/E11","physical_line":1364,"whole_line_sha256_short12":"d528e91a2b04","payload":{"lines":[1364,1364],"byte_range":[148832,149467],"five":[635,0,0,0,"99b758ce2717"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C14/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":676,"width":4,"visible":[672,679]},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C14_E11.sample","physical_line":1347,"whole_line_sha256_short12":"6e497e14b8b1","payload":{"lines":[1347,1347],"byte_range":[181963,182726],"five":[763,0,0,0,"aa82163ad399"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C14_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":676,"width":4,"visible":[672,679],"family":"TPH"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C14.E12": {"A":{"key":"/cells/C14/E12","physical_line":1365,"whole_line_sha256_short12":"1331b1c6f329","payload":{"lines":[1365,1365],"byte_range":[149477,150207],"five":[730,0,0,0,"d26a90f219fd"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["placement"],"actual_native_read_keys":["/cells/C14/E03/output","/cells/C14/E11/output"],"ordered_visits":["E03","family","E11"],"unvisited":["E06","E07","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":676,"width":4,"visible":[672,679]},"via":["E09","E11","E12"]},"events":[],"result_value":null},"B":{"key":"edge:C14_E12.sample","physical_line":1348,"whole_line_sha256_short12":"e03cb16441a4","payload":{"lines":[1348,1348],"byte_range":[182788,183673],"five":[885,0,0,0,"b6f2169dcc38"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["placement"],"actual_native_read_keys":["edge:C14_E03.sample/output","edge:C14_E11.sample/output"],"ordered_visits":["E03","family","E11"],"unvisited":["E06","E07","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":676,"width":4,"visible":[672,679],"family":"TPH"},"via":["E09","E11","E12"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E01": {"A":{"key":"/cells/C15/E01","physical_line":1367,"whole_line_sha256_short12":"538f042d31a4","payload":{"lines":[1367,1367],"byte_range":[150224,150891],"five":[667,0,0,0,"5f8e0e27b911"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C15/B","/cases/C15/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"446a682327f7","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":704,"end_exclusive":720,"length":16},"unit":"bytes"}},"B":{"key":"edge:C15_E01.sample","physical_line":1350,"whole_line_sha256_short12":"a27b0ca78fdb","payload":{"lines":[1350,1350],"byte_range":[183801,184609],"five":[808,0,0,0,"3a1938937e5c"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C15.given/B","node:C15.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"446a682327f7","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":704,"end_exclusive":720,"length":16},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E02": {"A":{"key":"/cells/C15/E02","physical_line":1368,"whole_line_sha256_short12":"19211c47efd0","payload":{"lines":[1368,1368],"byte_range":[150901,151473],"five":[572,0,0,0,"3d3d319a33d5"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E01/output","/cases/C15/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"b82ec08f200a","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65560,"unit":null}},"B":{"key":"edge:C15_E02.sample","physical_line":1351,"whole_line_sha256_short12":"88514bc9669f","payload":{"lines":[1351,1351],"byte_range":[184662,185354],"five":[692,0,0,0,"fc3823de0604"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C15_E01.sample/output","node:C15.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"b82ec08f200a","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65560,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E03": {"A":{"key":"/cells/C15/E03","physical_line":1369,"whole_line_sha256_short12":"2fcd5cd100e9","payload":{"lines":[1369,1369],"byte_range":[151483,152592],"five":[1109,0,0,0,"4a279ceeb6d8"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"412e6ce3f8ec","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":24,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"OTHER","unit":null}},"unit":null}},"B":{"key":"edge:C15_E03.sample","physical_line":1352,"whole_line_sha256_short12":"4d948a71dc9b","payload":{"lines":[1352,1352],"byte_range":[185411,186752],"five":[1341,0,0,0,"a4929d1df75b"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C15_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"412e6ce3f8ec","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":24,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"OTHER","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E04": {"A":{"key":"/cells/C15/E04","physical_line":1370,"whole_line_sha256_short12":"5733aa428e11","payload":{"lines":[1370,1370],"byte_range":[152602,153204],"five":[602,0,0,0,"9c88579e5def"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C15_E04.sample","physical_line":1353,"whole_line_sha256_short12":"511b9eef2d6d","payload":{"lines":[1353,1353],"byte_range":[186811,187537],"five":[726,0,0,0,"42e6869af6b0"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E05": {"A":{"key":"/cells/C15/E05","physical_line":1371,"whole_line_sha256_short12":"58da1e344b51","payload":{"lines":[1371,1371],"byte_range":[153214,153737],"five":[523,0,0,0,"ad7dd6a5f224"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"OTHER"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C15_E05.sample","physical_line":1354,"whole_line_sha256_short12":"9b6d0b2f6697","payload":{"lines":[1354,1354],"byte_range":[187597,188224],"five":[627,0,0,0,"0fd2fdbdda35"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"OTHER"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E06": {"A":{"key":"/cells/C15/E06","physical_line":1372,"whole_line_sha256_short12":"9f1a574395a4","payload":{"lines":[1372,1372],"byte_range":[153747,154322],"five":[575,0,0,0,"d5bef6bdb59b"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"OTHER"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C15_E06.sample","physical_line":1355,"whole_line_sha256_short12":"c2ff6f3f14f6","payload":{"lines":[1355,1355],"byte_range":[188285,188978],"five":[693,0,0,0,"8f64beb3b3e1"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"OTHER"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E07": {"A":{"key":"/cells/C15/E07","physical_line":1373,"whole_line_sha256_short12":"3f1c7858a36b","payload":{"lines":[1373,1373],"byte_range":[154332,154936],"five":[604,0,0,0,"44ae3eecd52c"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C15_E07.sample","physical_line":1356,"whole_line_sha256_short12":"22d3255d8d30","payload":{"lines":[1356,1356],"byte_range":[189039,189763],"five":[724,0,0,0,"d0bb17378467"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E08": {"A":{"key":"/cells/C15/E08","physical_line":1374,"whole_line_sha256_short12":"434879e9a71b","payload":{"lines":[1374,1374],"byte_range":[154946,155548],"five":[602,0,0,0,"9b298f3c8f25"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C15_E08.sample","physical_line":1357,"whole_line_sha256_short12":"53b35c41580c","payload":{"lines":[1357,1357],"byte_range":[189822,190548],"five":[726,0,0,0,"0aa661532071"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E09": {"A":{"key":"/cells/C15/E09","physical_line":1375,"whole_line_sha256_short12":"f258eccdab28","payload":{"lines":[1375,1375],"byte_range":[155558,156115],"five":[557,0,0,0,"97119962213d"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C15_E09.sample","physical_line":1358,"whole_line_sha256_short12":"c09ebabb17f0","payload":{"lines":[1358,1358],"byte_range":[190607,191280],"five":[673,0,0,0,"983c1f72b96b"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E10": {"A":{"key":"/cells/C15/E10","physical_line":1376,"whole_line_sha256_short12":"bc7ebeedd9e6","payload":{"lines":[1376,1376],"byte_range":[156125,156654],"five":[529,0,0,0,"578b21e23387"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C15_E10.sample","physical_line":1359,"whole_line_sha256_short12":"07c2ee67372c","payload":{"lines":[1359,1359],"byte_range":[191337,191974],"five":[637,0,0,0,"90d8777ea14f"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E11": {"A":{"key":"/cells/C15/E11","physical_line":1377,"whole_line_sha256_short12":"236864782239","payload":{"lines":[1377,1377],"byte_range":[156664,157265],"five":[601,0,0,0,"002d029870e4"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C15_E11.sample","physical_line":1360,"whole_line_sha256_short12":"fdff9cd2aa50","payload":{"lines":[1360,1360],"byte_range":[192034,192757],"five":[723,0,0,0,"6807e4e971cf"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"OTHER"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C15.E12": {"A":{"key":"/cells/C15/E12","physical_line":1378,"whole_line_sha256_short12":"b9849a14cbfc","payload":{"lines":[1378,1378],"byte_range":[157275,157869],"five":[594,0,0,0,"47537533e934"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C15/E03/output"],"ordered_visits":["E03","family"],"unvisited":["E06","E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E12","root_node":"observation","detail":{"expected":"DPA_OR_TPH","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C15_E12.sample","physical_line":1361,"whole_line_sha256_short12":"83a27963cff6","payload":{"lines":[1361,1361],"byte_range":[192819,193533],"five":[714,0,0,0,"b82edc524995"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C15_E03.sample/output"],"ordered_visits":["E03","family"],"unvisited":["E06","E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E12","root_node":"observation","detail":{"expected":"DPA_OR_TPH","observed":"OTHER"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E01": {"A":{"key":"/cells/C16/E01","physical_line":1380,"whole_line_sha256_short12":"de1327c70ef3","payload":{"lines":[1380,1380],"byte_range":[157886,158553],"five":[667,0,0,0,"5b9a40e9ea5f"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C16/B","/cases/C16/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"bf4f85653082","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":736,"end_exclusive":752,"length":16},"unit":"bytes"}},"B":{"key":"edge:C16_E01.sample","physical_line":1363,"whole_line_sha256_short12":"958ee963731d","payload":{"lines":[1363,1363],"byte_range":[193660,194468],"five":[808,0,0,0,"88fdd2b10e58"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C16.given/B","node:C16.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"bf4f85653082","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":736,"end_exclusive":752,"length":16},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E02": {"A":{"key":"/cells/C16/E02","physical_line":1381,"whole_line_sha256_short12":"107786189459","payload":{"lines":[1381,1381],"byte_range":[158563,159193],"five":[630,0,0,0,"a0ad9c056c0f"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view",null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E01/output","/cases/C16/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C16_E02.sample","physical_line":1364,"whole_line_sha256_short12":"8a1735381804","payload":{"lines":[1364,1364],"byte_range":[194521,195279],"five":[758,0,0,0,"f12c166b88a8"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view",null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E01.sample/output","node:C16.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E03": {"A":{"key":"/cells/C16/E03","physical_line":1382,"whole_line_sha256_short12":"e257c1465834","payload":{"lines":[1382,1382],"byte_range":[159203,159791],"five":[588,0,0,0,"d6d0c0dd6fab"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E02/output"],"ordered_visits":["E02"],"unvisited":["Q01","Q02","Q03","Q04","Q05"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E03.sample","physical_line":1365,"whole_line_sha256_short12":"2ef8408ef446","payload":{"lines":[1365,1365],"byte_range":[195336,196046],"five":[710,0,0,0,"fb5ee0d1dfcc"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E02.sample/output"],"ordered_visits":["E02"],"unvisited":["Q01","Q02","Q03","Q04","Q05"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E04": {"A":{"key":"/cells/C16/E04","physical_line":1383,"whole_line_sha256_short12":"9e22be7eb308","payload":{"lines":[1383,1383],"byte_range":[159801,160429],"five":[628,0,0,0,"d5d46578017f"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E03/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E04.sample","physical_line":1366,"whole_line_sha256_short12":"f2451bcb6062","payload":{"lines":[1366,1366],"byte_range":[196105,196861],"five":[756,0,0,0,"2d1b86318c37"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E05": {"A":{"key":"/cells/C16/E05","physical_line":1384,"whole_line_sha256_short12":"48a39b8fde93","payload":{"lines":[1384,1384],"byte_range":[160439,160997],"five":[558,0,0,0,"8febd2782265"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E05.sample","physical_line":1367,"whole_line_sha256_short12":"bf7ae777f085","payload":{"lines":[1367,1367],"byte_range":[196921,197589],"five":[668,0,0,0,"8a1ae0e30659"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E06": {"A":{"key":"/cells/C16/E06","physical_line":1385,"whole_line_sha256_short12":"6b1c422e7259","payload":{"lines":[1385,1385],"byte_range":[161007,161617],"five":[610,0,0,0,"a8ac9e870d1c"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E06.sample","physical_line":1368,"whole_line_sha256_short12":"992ef1f6b9bb","payload":{"lines":[1368,1368],"byte_range":[197650,198384],"five":[734,0,0,0,"f43e5924eac1"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E07": {"A":{"key":"/cells/C16/E07","physical_line":1386,"whole_line_sha256_short12":"345887069f57","payload":{"lines":[1386,1386],"byte_range":[161627,162255],"five":[628,0,0,0,"540838c984e9"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E03/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E07"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E07.sample","physical_line":1369,"whole_line_sha256_short12":"3b33afa21a87","payload":{"lines":[1369,1369],"byte_range":[198445,199197],"five":[752,0,0,0,"405dc2d59429"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E07"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E08": {"A":{"key":"/cells/C16/E08","physical_line":1387,"whole_line_sha256_short12":"f918194a6f81","payload":{"lines":[1387,1387],"byte_range":[162265,162893],"five":[628,0,0,0,"f984a5559e30"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E03/output"],"ordered_visits":["E03"],"unvisited":["family:TPH","Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E08.sample","physical_line":1370,"whole_line_sha256_short12":"66e900a548b7","payload":{"lines":[1370,1370],"byte_range":[199256,200012],"five":[756,0,0,0,"561ead926510"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family:TPH","Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E09": {"A":{"key":"/cells/C16/E09","physical_line":1388,"whole_line_sha256_short12":"611b162f2281","payload":{"lines":[1388,1388],"byte_range":[162903,163495],"five":[592,0,0,0,"7e49bc006105"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E09.sample","physical_line":1371,"whole_line_sha256_short12":"031257324f08","payload":{"lines":[1371,1371],"byte_range":[200071,200785],"five":[714,0,0,0,"b02a9a505b9e"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E10": {"A":{"key":"/cells/C16/E10","physical_line":1389,"whole_line_sha256_short12":"dc7cbf2ec27e","payload":{"lines":[1389,1389],"byte_range":[163505,164069],"five":[564,0,0,0,"b46fca9b208b"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E10"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E10.sample","physical_line":1372,"whole_line_sha256_short12":"4fab37366f47","payload":{"lines":[1372,1372],"byte_range":[200842,201520],"five":[678,0,0,0,"6e8b3a56c5d3"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E11": {"A":{"key":"/cells/C16/E11","physical_line":1390,"whole_line_sha256_short12":"dcf6eee94646","payload":{"lines":[1390,1390],"byte_range":[164079,164715],"five":[636,0,0,0,"e464a681c69d"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E11.sample","physical_line":1373,"whole_line_sha256_short12":"e6ca76270ac6","payload":{"lines":[1373,1373],"byte_range":[201580,202344],"five":[764,0,0,0,"a47321c92456"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C16.E12": {"A":{"key":"/cells/C16/E12","physical_line":1391,"whole_line_sha256_short12":"43cc3ef98113","payload":{"lines":[1391,1391],"byte_range":[164725,165335],"five":[610,0,0,0,"9249453acb38"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C16/E03/output"],"ordered_visits":["E03"],"unvisited":["family","E06","E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E12"]},"events":[],"result_value":null},"B":{"key":"edge:C16_E12.sample","physical_line":1374,"whole_line_sha256_short12":"9f697ca4e9dc","payload":{"lines":[1374,1374],"byte_range":[202406,203140],"five":[734,0,0,0,"eb4c0a509a32"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C16_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family","E06","E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E12"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E01": {"A":{"key":"/cells/C17/E01","physical_line":1393,"whole_line_sha256_short12":"bf803f8dd3f9","payload":{"lines":[1393,1393],"byte_range":[165352,166017],"five":[665,0,0,0,"66284ae217f8"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C17/B","/cases/C17/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"fec14c236120","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":768,"end_exclusive":771,"length":3},"unit":"bytes"}},"B":{"key":"edge:C17_E01.sample","physical_line":1376,"whole_line_sha256_short12":"75cf5eb69732","payload":{"lines":[1376,1376],"byte_range":[203265,204071],"five":[806,0,0,0,"9beb54f86eb2"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C17.given/B","node:C17.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"fec14c236120","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":768,"end_exclusive":771,"length":3},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E02": {"A":{"key":"/cells/C17/E02","physical_line":1394,"whole_line_sha256_short12":"d95189184ba9","payload":{"lines":[1394,1394],"byte_range":[166027,166576],"five":[549,0,0,0,"67c66a87e421"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view",null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E01/output"],"ordered_visits":["E01","length:N>=4"],"unvisited":["H"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C17_E02.sample","physical_line":1377,"whole_line_sha256_short12":"da6e94aa009e","payload":{"lines":[1377,1377],"byte_range":[204124,204783],"five":[659,0,0,0,"b83cc96dcd3a"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view",null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E01.sample/output"],"ordered_visits":["E01","length:N>=4"],"unvisited":["H"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E03": {"A":{"key":"/cells/C17/E03","physical_line":1395,"whole_line_sha256_short12":"61933b07d121","payload":{"lines":[1395,1395],"byte_range":[166586,167168],"five":[582,0,0,0,"8c0f9a8180ff"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E02/output"],"ordered_visits":["E02"],"unvisited":["Q01","Q02","Q03","Q04","Q05"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E03.sample","physical_line":1378,"whole_line_sha256_short12":"3888d466f70e","payload":{"lines":[1378,1378],"byte_range":[204840,205544],"five":[704,0,0,0,"d174d59a7816"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E02.sample/output"],"ordered_visits":["E02"],"unvisited":["Q01","Q02","Q03","Q04","Q05"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E04": {"A":{"key":"/cells/C17/E04","physical_line":1396,"whole_line_sha256_short12":"2b61685bbdda","payload":{"lines":[1396,1396],"byte_range":[167178,167800],"five":[622,0,0,0,"5e53f086721e"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E03/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E04"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E04.sample","physical_line":1379,"whole_line_sha256_short12":"e8eac92c65d6","payload":{"lines":[1379,1379],"byte_range":[205603,206353],"five":[750,0,0,0,"66476212adbf"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E04"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E05": {"A":{"key":"/cells/C17/E05","physical_line":1397,"whole_line_sha256_short12":"c488679dc34d","payload":{"lines":[1397,1397],"byte_range":[167810,168362],"five":[552,0,0,0,"c9714cabc600"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E04","E05"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E05.sample","physical_line":1380,"whole_line_sha256_short12":"b8d9bfd70f53","payload":{"lines":[1380,1380],"byte_range":[206413,207075],"five":[662,0,0,0,"f24b43ef4d9c"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E04","E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E06": {"A":{"key":"/cells/C17/E06","physical_line":1398,"whole_line_sha256_short12":"36ca7cb99a1f","payload":{"lines":[1398,1398],"byte_range":[168372,168976],"five":[604,0,0,0,"48c19ed279ca"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E04","E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E06.sample","physical_line":1381,"whole_line_sha256_short12":"a617d69f3a32","payload":{"lines":[1381,1381],"byte_range":[207136,207864],"five":[728,0,0,0,"2710cdf99d2c"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E04","E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E07": {"A":{"key":"/cells/C17/E07","physical_line":1399,"whole_line_sha256_short12":"f3fed550d62e","payload":{"lines":[1399,1399],"byte_range":[168986,169608],"five":[622,0,0,0,"2de73ab0e3ed"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E03/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E07"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E07.sample","physical_line":1382,"whole_line_sha256_short12":"5b07812740dd","payload":{"lines":[1382,1382],"byte_range":[207925,208671],"five":[746,0,0,0,"898c5ffdc5cc"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family:DPA","N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E07"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E08": {"A":{"key":"/cells/C17/E08","physical_line":1400,"whole_line_sha256_short12":"0ecb7ab57e7c","payload":{"lines":[1400,1400],"byte_range":[169618,170240],"five":[622,0,0,0,"70f23dd12620"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E03/output"],"ordered_visits":["E03"],"unvisited":["family:TPH","Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E08.sample","physical_line":1383,"whole_line_sha256_short12":"4b1cbd54e0c7","payload":{"lines":[1383,1383],"byte_range":[208730,209480],"five":[750,0,0,0,"25065c7166de"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family:TPH","Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E09": {"A":{"key":"/cells/C17/E09","physical_line":1401,"whole_line_sha256_short12":"4f2692169a2f","payload":{"lines":[1401,1401],"byte_range":[170250,170836],"five":[586,0,0,0,"4dadd50ceca2"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08","E09"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E09.sample","physical_line":1384,"whole_line_sha256_short12":"7ae18a9a19e8","payload":{"lines":[1384,1384],"byte_range":[209539,210247],"five":[708,0,0,0,"9ae513d7bf53"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08","E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E10": {"A":{"key":"/cells/C17/E10","physical_line":1402,"whole_line_sha256_short12":"ec4631d89ede","payload":{"lines":[1402,1402],"byte_range":[170846,171404],"five":[558,0,0,0,"40fcb7278793"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08","E10"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E10.sample","physical_line":1385,"whole_line_sha256_short12":"d9cd2d859909","payload":{"lines":[1385,1385],"byte_range":[210304,210976],"five":[672,0,0,0,"8f48be61bda7"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08","E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E11": {"A":{"key":"/cells/C17/E11","physical_line":1403,"whole_line_sha256_short12":"0629992c57ba","payload":{"lines":[1403,1403],"byte_range":[171414,172044],"five":[630,0,0,0,"edc803ce3e58"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08","E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E11.sample","physical_line":1386,"whole_line_sha256_short12":"95836e6d9de9","payload":{"lines":[1386,1386],"byte_range":[211036,211794],"five":[758,0,0,0,"fd246849315b"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E08","E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C17.E12": {"A":{"key":"/cells/C17/E12","physical_line":1404,"whole_line_sha256_short12":"c1fe41599fdb","payload":{"lines":[1404,1404],"byte_range":[172054,172658],"five":[604,0,0,0,"3fc6d1c3ee8f"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C17/E03/output"],"ordered_visits":["E03"],"unvisited":["family","E06","E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E12"]},"events":[],"result_value":null},"B":{"key":"edge:C17_E12.sample","physical_line":1387,"whole_line_sha256_short12":"be182efb84b7","payload":{"lines":[1387,1387],"byte_range":[211856,212584],"five":[728,0,0,0,"9650dd8c0210"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C17_E03.sample/output"],"ordered_visits":["E03"],"unvisited":["family","E06","E07","E11","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E02","root_node":"header","detail":{"slot":"H","address":768,"width":4,"visible":[768,771]},"via":["E03","E12"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E01": {"A":{"key":"/cells/C18/E01","physical_line":1406,"whole_line_sha256_short12":"5220fb2c0761","payload":{"lines":[1406,1406],"byte_range":[172675,173340],"five":[665,0,0,0,"fff2c41e0e49"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C18/B","/cases/C18/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"5915c4b537f5","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":800,"end_exclusive":804,"length":4},"unit":"bytes"}},"B":{"key":"edge:C18_E01.sample","physical_line":1389,"whole_line_sha256_short12":"282d3c9ff881","payload":{"lines":[1389,1389],"byte_range":[212712,213518],"five":[806,0,0,0,"f03a7985068b"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C18.given/B","node:C18.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"5915c4b537f5","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":800,"end_exclusive":804,"length":4},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E02": {"A":{"key":"/cells/C18/E02","physical_line":1407,"whole_line_sha256_short12":"51d8b30ffb35","payload":{"lines":[1407,1407],"byte_range":[173350,173922],"five":[572,0,0,0,"f90942318c40"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E01/output","/cases/C18/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"B":{"key":"edge:C18_E02.sample","physical_line":1390,"whole_line_sha256_short12":"1dc0c361884b","payload":{"lines":[1390,1390],"byte_range":[213571,214263],"five":[692,0,0,0,"f73dbecc2f7c"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C18_E01.sample/output","node:C18.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"90c3428950f2","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":65559,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E03": {"A":{"key":"/cells/C18/E03","physical_line":1408,"whole_line_sha256_short12":"f75f58ed25e3","payload":{"lines":[1408,1408],"byte_range":[173932,175039],"five":[1107,0,0,0,"371437630b44"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C18_E03.sample","physical_line":1391,"whole_line_sha256_short12":"5b0136c0beab","payload":{"lines":[1391,1391],"byte_range":[214320,215659],"five":[1339,0,0,0,"60f977958362"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C18_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"bf738420da3f","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E04": {"A":{"key":"/cells/C18/E04","physical_line":1409,"whole_line_sha256_short12":"ec9724b69e6d","payload":{"lines":[1409,1409],"byte_range":[175049,175649],"five":[600,0,0,0,"0708a8a91104"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C18_E04.sample","physical_line":1392,"whole_line_sha256_short12":"9625099c664d","payload":{"lines":[1392,1392],"byte_range":[215718,216442],"five":[724,0,0,0,"ca91535d3542"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E05": {"A":{"key":"/cells/C18/E05","physical_line":1410,"whole_line_sha256_short12":"af29d0f97298","payload":{"lines":[1410,1410],"byte_range":[175659,176180],"five":[521,0,0,0,"89e68d05e17d"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C18_E05.sample","physical_line":1393,"whole_line_sha256_short12":"db9fc0c9fff9","payload":{"lines":[1393,1393],"byte_range":[216502,217127],"five":[625,0,0,0,"a516834a1345"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E06": {"A":{"key":"/cells/C18/E06","physical_line":1411,"whole_line_sha256_short12":"4de303185066","payload":{"lines":[1411,1411],"byte_range":[176190,176763],"five":[573,0,0,0,"cee8b59c4714"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C18_E06.sample","physical_line":1394,"whole_line_sha256_short12":"8fa101a20a60","payload":{"lines":[1394,1394],"byte_range":[217188,217879],"five":[691,0,0,0,"39b2e6aa0746"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E07": {"A":{"key":"/cells/C18/E07","physical_line":1412,"whole_line_sha256_short12":"f7555a155be8","payload":{"lines":[1412,1412],"byte_range":[176773,177375],"five":[602,0,0,0,"83a3829dda9c"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C18_E07.sample","physical_line":1395,"whole_line_sha256_short12":"d3e4b70c6c26","payload":{"lines":[1395,1395],"byte_range":[217940,218662],"five":[722,0,0,0,"2504c774585f"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E08": {"A":{"key":"/cells/C18/E08","physical_line":1413,"whole_line_sha256_short12":"2fc4c1cdf416","payload":{"lines":[1413,1413],"byte_range":[177385,178230],"five":[845,0,0,0,"c857d5f3a3e2"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E03/output","E 源码索引 Q09","/cases/C18/N","/cases/C18/B"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8"],"unvisited":["W"],"actual_source_slots":["Q09"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":804,"width":4,"visible":[800,804]},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C18_E08.sample","physical_line":1396,"whole_line_sha256_short12":"fde105029fe8","payload":{"lines":[1396,1396],"byte_range":[218721,219744],"five":[1023,0,0,0,"74605ba03cd9"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E03.sample/output","E 源码索引 Q09","node:C18.given/N","node:C18.given/B"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8"],"unvisited":["W"],"actual_source_slots":["Q09"],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":804,"width":4,"visible":[800,804],"family":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E09": {"A":{"key":"/cells/C18/E09","physical_line":1414,"whole_line_sha256_short12":"33d83511fa6b","payload":{"lines":[1414,1414],"byte_range":[178240,178831],"five":[591,0,0,0,"1520fd613f3a"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":804,"width":4,"visible":[800,804]},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C18_E09.sample","physical_line":1397,"whole_line_sha256_short12":"bd0e5378bf88","payload":{"lines":[1397,1397],"byte_range":[219803,220516],"five":[713,0,0,0,"c327c4431cc0"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":804,"width":4,"visible":[800,804],"family":"TPH"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E10": {"A":{"key":"/cells/C18/E10","physical_line":1415,"whole_line_sha256_short12":"27665041beb5","payload":{"lines":[1415,1415],"byte_range":[178841,179404],"five":[563,0,0,0,"64b6b9bd48ee"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":804,"width":4,"visible":[800,804]},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C18_E10.sample","physical_line":1398,"whole_line_sha256_short12":"6f0139ccc44b","payload":{"lines":[1398,1398],"byte_range":[220573,221250],"five":[677,0,0,0,"dd938e6029fc"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":804,"width":4,"visible":[800,804],"family":"TPH"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E11": {"A":{"key":"/cells/C18/E11","physical_line":1416,"whole_line_sha256_short12":"115587d5ffe4","payload":{"lines":[1416,1416],"byte_range":[179414,180049],"five":[635,0,0,0,"fdead7b9626a"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C18/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":804,"width":4,"visible":[800,804]},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C18_E11.sample","physical_line":1399,"whole_line_sha256_short12":"894d1c481a50","payload":{"lines":[1399,1399],"byte_range":[221310,222073],"five":[763,0,0,0,"10c2ad52cacb"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C18_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":804,"width":4,"visible":[800,804],"family":"TPH"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C18.E12": {"A":{"key":"/cells/C18/E12","physical_line":1417,"whole_line_sha256_short12":"3bc88c7a49bb","payload":{"lines":[1417,1417],"byte_range":[180059,180789],"five":[730,0,0,0,"cc37e42494c5"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["placement"],"actual_native_read_keys":["/cells/C18/E03/output","/cells/C18/E11/output"],"ordered_visits":["E03","family","E11"],"unvisited":["E06","E07","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","family":"TPH","address":804,"width":4,"visible":[800,804]},"via":["E09","E11","E12"]},"events":[],"result_value":null},"B":{"key":"edge:C18_E12.sample","physical_line":1400,"whole_line_sha256_short12":"abdb529caa28","payload":{"lines":[1400,1400],"byte_range":[222135,223020],"five":[885,0,0,0,"e0472e23ec28"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity",null],"auxiliary":["placement"],"actual_native_read_keys":["edge:C18_E03.sample/output","edge:C18_E11.sample/output"],"ordered_visits":["E03","family","E11"],"unvisited":["E06","E07","E10"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"LENGTH","root":"E08","root_node":"tph_word","detail":{"slot":"W","address":804,"width":4,"visible":[800,804],"family":"TPH"},"via":["E09","E11","E12"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E01": {"A":{"key":"/cells/C19/E01","physical_line":1419,"whole_line_sha256_short12":"da4d4c41ccd0","payload":{"lines":[1419,1419],"byte_range":[180806,181473],"five":[667,0,0,0,"675d60789d1b"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C19/B","/cases/C19/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"a72939965c0f","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":832,"end_exclusive":852,"length":20},"unit":"bytes"}},"B":{"key":"edge:C19_E01.sample","physical_line":1402,"whole_line_sha256_short12":"4a0b6fbd6adb","payload":{"lines":[1402,1402],"byte_range":[223160,223968],"five":[808,0,0,0,"9fcb8eebd064"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C19.given/B","node:C19.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"a72939965c0f","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":832,"end_exclusive":852,"length":20},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E02": {"A":{"key":"/cells/C19/E02","physical_line":1420,"whole_line_sha256_short12":"4bd8e585a8a2","payload":{"lines":[1420,1420],"byte_range":[181483,182063],"five":[580,0,0,0,"275bcb584c6b"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E01/output","/cases/C19/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"80731f74c292","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":872611862,"unit":null}},"B":{"key":"edge:C19_E02.sample","physical_line":1403,"whole_line_sha256_short12":"c3cf6b0d122d","payload":{"lines":[1403,1403],"byte_range":[224021,224721],"five":[700,0,0,0,"0c4fb1aed830"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C19_E01.sample/output","node:C19.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"80731f74c292","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":872611862,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E03": {"A":{"key":"/cells/C19/E03","physical_line":1421,"whole_line_sha256_short12":"57f3328160ae","payload":{"lines":[1421,1421],"byte_range":[182073,183182],"five":[1109,0,0,0,"aeff377f96f1"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"61349b8556f0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"B":{"key":"edge:C19_E03.sample","physical_line":1404,"whole_line_sha256_short12":"bdae2cc58987","payload":{"lines":[1404,1404],"byte_range":[224778,226119],"five":[1341,0,0,0,"a5c1f01e3076"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C19_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"61349b8556f0","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E04": {"A":{"key":"/cells/C19/E04","physical_line":1422,"whole_line_sha256_short12":"768547634734","payload":{"lines":[1422,1422],"byte_range":[183192,184058],"five":[866,0,0,0,"e44ac70ebe07"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E03/output","E 源码索引 Q06","/cases/C19/N","/cases/C19/B","/cases/C19/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"a092371718d7","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":4160684575,"unit":null}},"B":{"key":"edge:C19_E04.sample","physical_line":1405,"whole_line_sha256_short12":"37e93832b4eb","payload":{"lines":[1405,1405],"byte_range":[226178,227228],"five":[1050,0,0,0,"6d66fbae511d"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity","dpa_word"],"auxiliary":[],"actual_native_read_keys":["edge:C19_E03.sample/output","E 源码索引 Q06","node:C19.given/N","node:C19.given/B","node:C19.given/W"],"ordered_visits":["E03","family:DPA","Q06","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q06"],"output_type":"u32","output_sha256_short12":"a092371718d7","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_word"}],"result_value":{"type":"u32","value":4160684575,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E05": {"A":{"key":"/cells/C19/E05","physical_line":1423,"whole_line_sha256_short12":"310272ddbb41","payload":{"lines":[1423,1423],"byte_range":[184068,184627],"five":[559,0,0,0,"a5f6c989674a"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E04/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"e52a401b1ab1","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":31,"unit":null}},"B":{"key":"edge:C19_E05.sample","physical_line":1406,"whole_line_sha256_short12":"3f4f73d0f15d","payload":{"lines":[1406,1406],"byte_range":[227288,227957],"five":[669,0,0,0,"4712fb5c7dc3"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":["dpa_word","minus_one"],"auxiliary":[],"actual_native_read_keys":["edge:C19_E04.sample/output","E 源码索引 Q07"],"ordered_visits":["E04","Q07"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"u32","output_sha256_short12":"e52a401b1ab1","first_stop":null,"events":[{"kind":"RESULT","at":"minus_one"}],"result_value":{"type":"u32","value":31,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E06": {"A":{"key":"/cells/C19/E06","physical_line":1424,"whole_line_sha256_short12":"c334f2cd2806","payload":{"lines":[1424,1424],"byte_range":[184637,185491],"five":[854,0,0,0,"38ec016bc9cf"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E05/output","E 源码索引 Q07","/cases/C19/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"3091ff6da110","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":31,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null}},"B":{"key":"edge:C19_E06.sample","physical_line":1407,"whole_line_sha256_short12":"97eeff66578e","payload":{"lines":[1407,1407],"byte_range":[228018,229046],"five":[1028,0,0,0,"8b4f1c6f2b13"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":["minus_one","substates"],"auxiliary":[],"actual_native_read_keys":["edge:C19_E05.sample/output","E 源码索引 Q07","node:C19.given/k"],"ordered_visits":["E05","Q07","count","given.k","k<count"],"unvisited":[],"actual_source_slots":["Q07"],"output_type":"record","output_sha256_short12":"3091ff6da110","first_stop":null,"events":[{"kind":"RESULT","at":"substates"}],"result_value":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":31,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E07": {"A":{"key":"/cells/C19/E07","physical_line":1425,"whole_line_sha256_short12":"3bace0d0b039","payload":{"lines":[1425,1425],"byte_range":[185501,186440],"five":[939,0,0,0,"cbe474278ea1"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E03/output","/cases/C19/N","E 源码索引 Q08","/cases/C19/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"4759c69d1931","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":832,"end_exclusive":848,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"B":{"key":"edge:C19_E07.sample","physical_line":1408,"whole_line_sha256_short12":"dae4cd3076a0","payload":{"lines":[1408,1408],"byte_range":[229107,230236],"five":[1129,0,0,0,"a35374f30022"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity","dpa_prefix"],"auxiliary":[],"actual_native_read_keys":["edge:C19_E03.sample/output","node:C19.given/N","E 源码索引 Q08","node:C19.given/B"],"ordered_visits":["E03","family:DPA","given.N","Q08","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q08"],"output_type":"record","output_sha256_short12":"4759c69d1931","first_stop":null,"events":[{"kind":"RESULT","at":"dpa_prefix"}],"result_value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":832,"end_exclusive":848,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E08": {"A":{"key":"/cells/C19/E08","physical_line":1426,"whole_line_sha256_short12":"0c89c9ca8230","payload":{"lines":[1426,1426],"byte_range":[186450,187050],"five":[600,0,0,0,"38b905bb636d"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E03/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C19_E08.sample","physical_line":1409,"whole_line_sha256_short12":"18766f81f41e","payload":{"lines":[1409,1409],"byte_range":[230295,231019],"five":[724,0,0,0,"93d4975223d6"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C19_E03.sample/output"],"ordered_visits":["E03","family:TPH"],"unvisited":["Q09","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E09": {"A":{"key":"/cells/C19/E09","physical_line":1427,"whole_line_sha256_short12":"e952c93b8f8d","payload":{"lines":[1427,1427],"byte_range":[187060,187615],"five":[555,0,0,0,"7b1b3eb0a637"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E08/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"B":{"key":"edge:C19_E09.sample","physical_line":1410,"whole_line_sha256_short12":"55137d03955f","payload":{"lines":[1410,1410],"byte_range":[231078,231749],"five":[671,0,0,0,"bb4f50d8be06"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C19_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q10","Q11","Q12","Q13"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E10": {"A":{"key":"/cells/C19/E10","physical_line":1428,"whole_line_sha256_short12":"39720d265235","payload":{"lines":[1428,1428],"byte_range":[187625,188152],"five":[527,0,0,0,"52ab45b80919"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E08/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"B":{"key":"edge:C19_E10.sample","physical_line":1411,"whole_line_sha256_short12":"21bef52bf363","payload":{"lines":[1411,1411],"byte_range":[231806,232441],"five":[635,0,0,0,"e53a1127585a"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C19_E08.sample/output"],"ordered_visits":["E08"],"unvisited":["Q14","Q15"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E11": {"A":{"key":"/cells/C19/E11","physical_line":1429,"whole_line_sha256_short12":"eb27fae5856d","payload":{"lines":[1429,1429],"byte_range":[188162,188761],"five":[599,0,0,0,"be9fff42cdfb"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C19/E09/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"B":{"key":"edge:C19_E11.sample","physical_line":1412,"whole_line_sha256_short12":"d85ee7950d28","payload":{"lines":[1412,1412],"byte_range":[232501,233222],"five":[721,0,0,0,"27009cf26e12"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C19_E09.sample/output"],"ordered_visits":["E09"],"unvisited":["placement","N","Q16","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C19.E12": {"A":{"key":"/cells/C19/E12","physical_line":1430,"whole_line_sha256_short12":"3a4b484f27ef","payload":{"lines":[1430,1430],"byte_range":[188771,189973],"five":[1202,0,0,0,"7070c004ff51"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["/cells/C19/E03/output","/cells/C19/E06/output","/cells/C19/E07/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"36a720af45f0","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":31,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":832,"end_exclusive":848,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C19_E12.sample","physical_line":1413,"whole_line_sha256_short12":"969ea996514f","payload":{"lines":[1413,1413],"byte_range":[233284,234732],"five":[1448,0,0,0,"9a3548ea1785"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["substates","dpa_prefix"],"actual_native_read_keys":["edge:C19_E03.sample/output","edge:C19_E06.sample/output","edge:C19_E07.sample/output"],"ordered_visits":["E03","family","E06","E07"],"unvisited":["E11","E10"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"36a720af45f0","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":31,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":832,"end_exclusive":848,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E01": {"A":{"key":"/cells/C20/E01","physical_line":1432,"whole_line_sha256_short12":"10877b7d7e75","payload":{"lines":[1432,1432],"byte_range":[189990,190657],"five":[667,0,0,0,"1cc3a6534640"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["/cases/C20/B","/cases/C20/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"a000f3054ca7","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":864,"end_exclusive":884,"length":20},"unit":"bytes"}},"B":{"key":"edge:C20_E01.sample","physical_line":1415,"whole_line_sha256_short12":"de9d9923a3f6","payload":{"lines":[1415,1415],"byte_range":[234872,235680],"five":[808,0,0,0,"0b907a7e3ec7"]},"direction":["given","view"],"candidate_ends":["given","view"],"actual_ends":["given","view"],"auxiliary":[],"actual_native_read_keys":["node:C20.given/B","node:C20.given/N","E 源码索引 O01"],"ordered_visits":["given.B","given.N","O01","window"],"unvisited":[],"actual_source_slots":["O01"],"output_type":"byte_interval","output_sha256_short12":"a000f3054ca7","first_stop":null,"events":[{"kind":"RESULT","at":"view"}],"result_value":{"type":"byte_interval","value":{"begin":864,"end_exclusive":884,"length":20},"unit":"bytes"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E02": {"A":{"key":"/cells/C20/E02","physical_line":1433,"whole_line_sha256_short12":"ef2936b9c1bb","payload":{"lines":[1433,1433],"byte_range":[190667,191247],"five":[580,0,0,0,"b830c2d411c1"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E01/output","/cases/C20/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"ff693050f0ac","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":872611863,"unit":null}},"B":{"key":"edge:C20_E02.sample","physical_line":1416,"whole_line_sha256_short12":"f16a6a1600d7","payload":{"lines":[1416,1416],"byte_range":[235733,236433],"five":[700,0,0,0,"bab0e94ae4ac"]},"direction":["view","header"],"candidate_ends":["view","header"],"actual_ends":["view","header"],"auxiliary":[],"actual_native_read_keys":["edge:C20_E01.sample/output","node:C20.given/H"],"ordered_visits":["E01","length:N>=4","given.H"],"unvisited":[],"actual_source_slots":[],"output_type":"u32","output_sha256_short12":"ff693050f0ac","first_stop":null,"events":[{"kind":"RESULT","at":"header"}],"result_value":{"type":"u32","value":872611863,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E03": {"A":{"key":"/cells/C20/E03","physical_line":1434,"whole_line_sha256_short12":"a66dcaf805d3","payload":{"lines":[1434,1434],"byte_range":[191257,192366],"five":[1109,0,0,0,"4d93dd0b7c10"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E02/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"3a33e5ecb5f8","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"B":{"key":"edge:C20_E03.sample","physical_line":1417,"whole_line_sha256_short12":"fd63a01e97ca","payload":{"lines":[1417,1417],"byte_range":[236490,237831],"five":[1341,0,0,0,"30c4ef1825c2"]},"direction":["header","identity"],"candidate_ends":["header","identity"],"actual_ends":["header","identity"],"auxiliary":[],"actual_native_read_keys":["edge:C20_E02.sample/output","E 源码索引 Q01","E 源码索引 Q02","E 源码索引 Q03","E 源码索引 Q04","E 源码索引 Q05"],"ordered_visits":["E02","Q01","Q02","Q03","Q04","Q05"],"unvisited":[],"actual_source_slots":["Q01","Q02","Q03","Q04","Q05"],"output_type":"record","output_sha256_short12":"3a33e5ecb5f8","first_stop":null,"events":[{"kind":"RESULT","at":"identity"}],"result_value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E04": {"A":{"key":"/cells/C20/E04","physical_line":1435,"whole_line_sha256_short12":"a351b2cf60bc","payload":{"lines":[1435,1435],"byte_range":[192376,192976],"five":[600,0,0,0,"3be2e294ce55"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C20_E04.sample","physical_line":1418,"whole_line_sha256_short12":"ef1e7c6c6a23","payload":{"lines":[1418,1418],"byte_range":[237890,238614],"five":[724,0,0,0,"9d39a2f67508"]},"direction":["identity","dpa_word"],"candidate_ends":["identity","dpa_word"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C20_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["Q06","N","B","length:N>=8","W"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E05": {"A":{"key":"/cells/C20/E05","physical_line":1436,"whole_line_sha256_short12":"3974f28f2eae","payload":{"lines":[1436,1436],"byte_range":[192986,193507],"five":[521,0,0,0,"12d10149f680"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E04/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"B":{"key":"edge:C20_E05.sample","physical_line":1419,"whole_line_sha256_short12":"e47efe9a9244","payload":{"lines":[1419,1419],"byte_range":[238674,239299],"five":[625,0,0,0,"e833b0777529"]},"direction":["dpa_word","minus_one"],"candidate_ends":["dpa_word","minus_one"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C20_E04.sample/output"],"ordered_visits":["E04"],"unvisited":["Q07"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E06": {"A":{"key":"/cells/C20/E06","physical_line":1437,"whole_line_sha256_short12":"92dbff1ef722","payload":{"lines":[1437,1437],"byte_range":[193517,194090],"five":[573,0,0,0,"e72bf4b545ed"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E05/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"B":{"key":"edge:C20_E06.sample","physical_line":1420,"whole_line_sha256_short12":"0db1f38cdf14","payload":{"lines":[1420,1420],"byte_range":[239360,240051],"five":[691,0,0,0,"db8d441a81e1"]},"direction":["minus_one","substates"],"candidate_ends":["minus_one","substates"],"actual_ends":[null,null],"auxiliary":[],"actual_native_read_keys":["edge:C20_E05.sample/output"],"ordered_visits":["E05"],"unvisited":["Q07","count","k","k<count"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E07": {"A":{"key":"/cells/C20/E07","physical_line":1438,"whole_line_sha256_short12":"d6f2c576a03b","payload":{"lines":[1438,1438],"byte_range":[194100,194702],"five":[602,0,0,0,"e585451986d5"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E03/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"B":{"key":"edge:C20_E07.sample","physical_line":1421,"whole_line_sha256_short12":"df94ab2652b8","payload":{"lines":[1421,1421],"byte_range":[240112,240834],"five":[722,0,0,0,"da471b8bd835"]},"direction":["identity","dpa_prefix"],"candidate_ends":["identity","dpa_prefix"],"actual_ends":["identity",null],"auxiliary":[],"actual_native_read_keys":["edge:C20_E03.sample/output"],"ordered_visits":["E03","family:DPA"],"unvisited":["N","Q08","B","prefix-length"],"actual_source_slots":[],"output_type":null,"output_sha256_short12":"38e0b9de817f","first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":[],"result_value":null},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E08": {"A":{"key":"/cells/C20/E08","physical_line":1439,"whole_line_sha256_short12":"551bd6345570","payload":{"lines":[1439,1439],"byte_range":[194712,195578],"five":[866,0,0,0,"9fa21c1106f7"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E03/output","E 源码索引 Q09","/cases/C20/N","/cases/C20/B","/cases/C20/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"a092371718d7","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":4160684575,"unit":null}},"B":{"key":"edge:C20_E08.sample","physical_line":1422,"whole_line_sha256_short12":"27c56bae21b3","payload":{"lines":[1422,1422],"byte_range":[240893,241943],"five":[1050,0,0,0,"dbcdd331004f"]},"direction":["identity","tph_word"],"candidate_ends":["identity","tph_word"],"actual_ends":["identity","tph_word"],"auxiliary":[],"actual_native_read_keys":["edge:C20_E03.sample/output","E 源码索引 Q09","node:C20.given/N","node:C20.given/B","node:C20.given/W"],"ordered_visits":["E03","family:TPH","Q09","given.N","given.B","length:N>=8","given.W"],"unvisited":[],"actual_source_slots":["Q09"],"output_type":"u32","output_sha256_short12":"a092371718d7","first_stop":null,"events":[{"kind":"RESULT","at":"tph_word"}],"result_value":{"type":"u32","value":4160684575,"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E09": {"A":{"key":"/cells/C20/E09","physical_line":1440,"whole_line_sha256_short12":"8b9b806b4309","payload":{"lines":[1440,1440],"byte_range":[195588,196522],"five":[934,0,0,0,"609e9869a7f9"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E08/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"08b64488abe6","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null}},"B":{"key":"edge:C20_E09.sample","physical_line":1423,"whole_line_sha256_short12":"39a24cfbe135","payload":{"lines":[1423,1423],"byte_range":[242002,243124],"five":[1122,0,0,0,"0cb55a3c9c1b"]},"direction":["tph_word","location"],"candidate_ends":["tph_word","location"],"actual_ends":["tph_word","location"],"auxiliary":[],"actual_native_read_keys":["edge:C20_E08.sample/output","E 源码索引 Q10","E 源码索引 Q11","E 源码索引 Q12","E 源码索引 Q13"],"ordered_visits":["E08","Q10","Q11","Q12","Q13"],"unvisited":[],"actual_source_slots":["Q10","Q11","Q12","Q13"],"output_type":"record","output_sha256_short12":"08b64488abe6","first_stop":null,"events":[{"kind":"RESULT","at":"location"}],"result_value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E10": {"A":{"key":"/cells/C20/E10","physical_line":1441,"whole_line_sha256_short12":"2b1e050b0949","payload":{"lines":[1441,1441],"byte_range":[196532,197182],"five":[650,0,0,0,"236afde0fb48"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E08/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"7e3ed38e52ba","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"B":{"key":"edge:C20_E10.sample","physical_line":1424,"whole_line_sha256_short12":"61db7ea8762f","payload":{"lines":[1424,1424],"byte_range":[243181,243961],"five":[780,0,0,0,"c6445d336dad"]},"direction":["tph_word","st_raw"],"candidate_ends":["tph_word","st_raw"],"actual_ends":["tph_word","st_raw"],"auxiliary":[],"actual_native_read_keys":["edge:C20_E08.sample/output","E 源码索引 Q14","E 源码索引 Q15"],"ordered_visits":["E08","Q14","Q15"],"unvisited":[],"actual_source_slots":["Q14","Q15"],"output_type":"u16","output_sha256_short12":"7e3ed38e52ba","first_stop":null,"events":[{"kind":"RESULT","at":"st_raw"}],"result_value":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E11": {"A":{"key":"/cells/C20/E11","physical_line":1442,"whole_line_sha256_short12":"9f48d0556d59","payload":{"lines":[1442,1442],"byte_range":[197192,198277],"five":[1085,0,0,0,"83256d218e41"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["/cells/C20/E09/output","/cases/C20/N","E 源码索引 Q16","/cases/C20/B"],"ordered_visits":["E09","placement","given.N","Q16","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q16"],"output_type":"record","output_sha256_short12":"1fe8fee03d41","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"B":{"key":"edge:C20_E11.sample","physical_line":1425,"whole_line_sha256_short12":"34663b46b4f8","payload":{"lines":[1425,1425],"byte_range":[244021,245328],"five":[1307,0,0,0,"b79c8f7105c5"]},"direction":["location","placement"],"candidate_ends":["location","placement"],"actual_ends":["location","placement"],"auxiliary":[],"actual_native_read_keys":["edge:C20_E09.sample/output","node:C20.given/N","E 源码索引 Q16","node:C20.given/B"],"ordered_visits":["E09","placement","given.N","Q16","given.B","prefix-length"],"unvisited":[],"actual_source_slots":["Q16"],"output_type":"record","output_sha256_short12":"1fe8fee03d41","first_stop":null,"events":[{"kind":"RESULT","at":"placement"}],"result_value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
  "C20.E12": {"A":{"key":"/cells/C20/E12","physical_line":1443,"whole_line_sha256_short12":"2c85171706b5","payload":{"lines":[1443,1443],"byte_range":[198287,199483],"five":[1196,0,0,0,"cfd57b77fa32"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["/cells/C20/E03/output","/cells/C20/E11/output","/cells/C20/E10/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"9b4f551816d9","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null}},"B":{"key":"edge:C20_E12.sample","physical_line":1426,"whole_line_sha256_short12":"b6776654a374","payload":{"lines":[1426,1426],"byte_range":[245390,246834],"five":[1444,0,0,0,"498a829030a4"]},"direction":["identity","observation"],"candidate_ends":["identity","observation"],"actual_ends":["identity","observation"],"auxiliary":["placement","st_raw"],"actual_native_read_keys":["edge:C20_E03.sample/output","edge:C20_E11.sample/output","edge:C20_E10.sample/output"],"ordered_visits":["E03","family","E11","E10"],"unvisited":["E06","E07"],"actual_source_slots":[],"output_type":"record","output_sha256_short12":"9b4f551816d9","first_stop":null,"events":[{"kind":"RESULT","at":"observation"}],"result_value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null}},"matched":["direction","candidate_and_actual_endpoints","auxiliary_order","ordered_source_consumption","visited_and_unvisited","output_type_and_value","first_stop_and_propagation","result_event"]}
~~~

## 实际签前的四案复读

~~~yaml
sample:
  "counts": [96,50,46,50]
  "graph_versions": {"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml","version":"第259批作者定稿","blob":"0c48fcf23ad7","five":[199484,1443,0,0,"41ec36f6959d"],"actual_physical_lines":[1185,1443]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot","version":"第259批作者定稿","blob":"800be8cddfab","five":[246839,1427,0,0,"0ca4668c7a43"],"actual_physical_lines":[1168,1426]}}
  "cells": {"C03.E01":{"A":{"key":"/cells/C03/E01","payload":{"lines":[1211,1211],"byte_range":[43932,44599],"five":[667,0,0,0,"0b4d7acc647b"]},"full_line":{"lines":[1211,1211],"byte_range":[43923,44600],"five":[677,1,0,0,"43dde394a1e2"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":320,"end_exclusive":335,"length":15},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C03_E01.sample","payload":{"lines":[1194,1194],"byte_range":[48061,48869],"five":[808,0,0,0,"145e7579df02"]},"full_line":{"lines":[1194,1194],"byte_range":[48012,48872],"five":[860,1,0,0,"e5586d1e967e"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":320,"end_exclusive":335,"length":15},"unit":"bytes"},"first_stop":null,"events":1}},"C03.E02":{"A":{"key":"/cells/C03/E02","payload":{"lines":[1212,1212],"byte_range":[44609,45181],"five":[572,0,0,0,"ed165a81ad37"]},"full_line":{"lines":[1212,1212],"byte_range":[44600,45182],"five":[582,1,0,0,"ba59f0251fb2"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":65558,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E02.sample","payload":{"lines":[1195,1195],"byte_range":[48922,49614],"five":[692,0,0,0,"51832c6ff079"]},"full_line":{"lines":[1195,1195],"byte_range":[48872,49617],"five":[745,1,0,0,"fb8d66a0a23c"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":65558,"unit":null},"first_stop":null,"events":1}},"C03.E03":{"A":{"key":"/cells/C03/E03","payload":{"lines":[1213,1213],"byte_range":[45191,46298],"five":[1107,0,0,0,"542c922e9aa8"]},"full_line":{"lines":[1213,1213],"byte_range":[45182,46299],"five":[1117,1,0,0,"2d33a4b70247"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E03.sample","payload":{"lines":[1196,1196],"byte_range":[49671,51010],"five":[1339,0,0,0,"1bb37299fdc4"]},"full_line":{"lines":[1196,1196],"byte_range":[49617,51013],"five":[1396,1,0,0,"9f27665b178a"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"first_stop":null,"events":1}},"C03.E04":{"A":{"key":"/cells/C03/E04","payload":{"lines":[1214,1214],"byte_range":[46308,47174],"five":[866,0,0,0,"ff3ba433d611"]},"full_line":{"lines":[1214,1214],"byte_range":[46299,47175],"five":[876,1,0,0,"2743214a2811"]},"direction":["identity","dpa_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4261412879,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E04.sample","payload":{"lines":[1197,1197],"byte_range":[51069,52119],"five":[1050,0,0,0,"ba78c97693ff"]},"full_line":{"lines":[1197,1197],"byte_range":[51013,52122],"five":[1109,1,0,0,"5814d620ee47"]},"direction":["identity","dpa_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4261412879,"unit":null},"first_stop":null,"events":1}},"C03.E05":{"A":{"key":"/cells/C03/E05","payload":{"lines":[1215,1215],"byte_range":[47184,47743],"five":[559,0,0,0,"479843cf52b1"]},"full_line":{"lines":[1215,1215],"byte_range":[47175,47744],"five":[569,1,0,0,"609bdafee6a1"]},"direction":["dpa_word","minus_one"],"status":"RESULT","type":"u32","output":{"type":"u32","value":15,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E05.sample","payload":{"lines":[1198,1198],"byte_range":[52179,52848],"five":[669,0,0,0,"4b8999c60edd"]},"full_line":{"lines":[1198,1198],"byte_range":[52122,52851],"five":[729,1,0,0,"dd4168c4f6f4"]},"direction":["dpa_word","minus_one"],"status":"RESULT","type":"u32","output":{"type":"u32","value":15,"unit":null},"first_stop":null,"events":1}},"C03.E06":{"A":{"key":"/cells/C03/E06","payload":{"lines":[1216,1216],"byte_range":[47753,48607],"five":[854,0,0,0,"bdc3c622a35f"]},"full_line":{"lines":[1216,1216],"byte_range":[47744,48608],"five":[864,1,0,0,"4de95f75078b"]},"direction":["minus_one","substates"],"status":"RESULT","type":"record","output":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E06.sample","payload":{"lines":[1199,1199],"byte_range":[52909,53937],"five":[1028,0,0,0,"ffb95b2370a5"]},"full_line":{"lines":[1199,1199],"byte_range":[52851,53940],"five":[1089,1,0,0,"1a117d298f50"]},"direction":["minus_one","substates"],"status":"RESULT","type":"record","output":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"first_stop":null,"events":1}},"C03.E07":{"A":{"key":"/cells/C03/E07","payload":{"lines":[1217,1217],"byte_range":[48617,49557],"five":[940,0,0,0,"6b610de789a4"]},"full_line":{"lines":[1217,1217],"byte_range":[48608,49558],"five":[950,1,0,0,"66cdafe59bc1"]},"direction":["identity","dpa_prefix"],"status":"RESULT","type":"record","output":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E07.sample","payload":{"lines":[1200,1200],"byte_range":[53998,55128],"five":[1130,0,0,0,"5e76b8a02c65"]},"full_line":{"lines":[1200,1200],"byte_range":[53940,55131],"five":[1191,1,0,0,"e8b034735e18"]},"direction":["identity","dpa_prefix"],"status":"RESULT","type":"record","output":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null},"first_stop":null,"events":1}},"C03.E08":{"A":{"key":"/cells/C03/E08","payload":{"lines":[1218,1218],"byte_range":[49567,50167],"five":[600,0,0,0,"eea1349d78be"]},"full_line":{"lines":[1218,1218],"byte_range":[49558,50168],"five":[610,1,0,0,"5078b4489357"]},"direction":["identity","tph_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":0},"B":{"key":"edge:C03_E08.sample","payload":{"lines":[1201,1201],"byte_range":[55187,55911],"five":[724,0,0,0,"335a031b1f8f"]},"full_line":{"lines":[1201,1201],"byte_range":[55131,55914],"five":[783,1,0,0,"f25a2eb84b54"]},"direction":["identity","tph_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":0}},"C03.E09":{"A":{"key":"/cells/C03/E09","payload":{"lines":[1219,1219],"byte_range":[50177,50732],"five":[555,0,0,0,"ba22333b5dd8"]},"full_line":{"lines":[1219,1219],"byte_range":[50168,50733],"five":[565,1,0,0,"7aa9267595f4"]},"direction":["tph_word","location"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":0},"B":{"key":"edge:C03_E09.sample","payload":{"lines":[1202,1202],"byte_range":[55970,56641],"five":[671,0,0,0,"15b2b993d899"]},"full_line":{"lines":[1202,1202],"byte_range":[55914,56644],"five":[730,1,0,0,"3054e144aeb2"]},"direction":["tph_word","location"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":0}},"C03.E10":{"A":{"key":"/cells/C03/E10","payload":{"lines":[1220,1220],"byte_range":[50742,51269],"five":[527,0,0,0,"d9375409a82d"]},"full_line":{"lines":[1220,1220],"byte_range":[50733,51270],"five":[537,1,0,0,"4a30ead97491"]},"direction":["tph_word","st_raw"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":0},"B":{"key":"edge:C03_E10.sample","payload":{"lines":[1203,1203],"byte_range":[56698,57333],"five":[635,0,0,0,"e4b389bc95a0"]},"full_line":{"lines":[1203,1203],"byte_range":[56644,57336],"five":[692,1,0,0,"a1e40532b7c7"]},"direction":["tph_word","st_raw"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":0}},"C03.E11":{"A":{"key":"/cells/C03/E11","payload":{"lines":[1221,1221],"byte_range":[51279,51878],"five":[599,0,0,0,"033a9022210c"]},"full_line":{"lines":[1221,1221],"byte_range":[51270,51879],"five":[609,1,0,0,"52652c9ead6b"]},"direction":["location","placement"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":0},"B":{"key":"edge:C03_E11.sample","payload":{"lines":[1204,1204],"byte_range":[57393,58114],"five":[721,0,0,0,"dbaa8cb1a6ee"]},"full_line":{"lines":[1204,1204],"byte_range":[57336,58117],"five":[781,1,0,0,"c68f578c5a09"]},"direction":["location","placement"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":0}},"C03.E12":{"A":{"key":"/cells/C03/E12","payload":{"lines":[1222,1222],"byte_range":[51888,53091],"five":[1203,0,0,0,"8a44f628d72b"]},"full_line":{"lines":[1222,1222],"byte_range":[51879,53092],"five":[1213,1,0,0,"d92aba4d0c36"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E12.sample","payload":{"lines":[1205,1205],"byte_range":[58176,59625],"five":[1449,0,0,0,"224c22b7c189"]},"full_line":{"lines":[1205,1205],"byte_range":[58117,59628],"five":[1511,1,0,0,"0ca77db00d65"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1}},"C09.E01":{"A":{"key":"/cells/C09/E01","payload":{"lines":[1289,1289],"byte_range":[97635,98302],"five":[667,0,0,0,"ba832e62c0d4"]},"full_line":{"lines":[1289,1289],"byte_range":[97626,98303],"five":[677,1,0,0,"18a0ce8e63c0"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":512,"end_exclusive":524,"length":12},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C09_E01.sample","payload":{"lines":[1272,1272],"byte_range":[116614,117422],"five":[808,0,0,0,"947d5e142698"]},"full_line":{"lines":[1272,1272],"byte_range":[116565,117425],"five":[860,1,0,0,"d5bce9068a5a"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":512,"end_exclusive":524,"length":12},"unit":"bytes"},"first_stop":null,"events":1}},"C09.E02":{"A":{"key":"/cells/C09/E02","payload":{"lines":[1290,1290],"byte_range":[98312,98886],"five":[574,0,0,0,"28e6b8edf744"]},"full_line":{"lines":[1290,1290],"byte_range":[98303,98887],"five":[584,1,0,0,"cb9ec8334d13"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":131095,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E02.sample","payload":{"lines":[1273,1273],"byte_range":[117475,118169],"five":[694,0,0,0,"bca0553b1fbf"]},"full_line":{"lines":[1273,1273],"byte_range":[117425,118172],"five":[747,1,0,0,"1d8d862f4441"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":131095,"unit":null},"first_stop":null,"events":1}},"C09.E03":{"A":{"key":"/cells/C09/E03","payload":{"lines":[1291,1291],"byte_range":[98896,100003],"five":[1107,0,0,0,"b95001be8ef2"]},"full_line":{"lines":[1291,1291],"byte_range":[98887,100004],"five":[1117,1,0,0,"e696aa2d32d0"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E03.sample","payload":{"lines":[1274,1274],"byte_range":[118226,119565],"five":[1339,0,0,0,"e7bb720913f3"]},"full_line":{"lines":[1274,1274],"byte_range":[118172,119568],"five":[1396,1,0,0,"022342ca1825"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1}},"C09.E04":{"A":{"key":"/cells/C09/E04","payload":{"lines":[1292,1292],"byte_range":[100013,100613],"five":[600,0,0,0,"c239f3365a5f"]},"full_line":{"lines":[1292,1292],"byte_range":[100004,100614],"five":[610,1,0,0,"77bea49e95e6"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C09_E04.sample","payload":{"lines":[1275,1275],"byte_range":[119624,120348],"five":[724,0,0,0,"8a800dc2ca72"]},"full_line":{"lines":[1275,1275],"byte_range":[119568,120351],"five":[783,1,0,0,"3a6080a4e353"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C09.E05":{"A":{"key":"/cells/C09/E05","payload":{"lines":[1293,1293],"byte_range":[100623,101144],"five":[521,0,0,0,"c5f0c8e0f01b"]},"full_line":{"lines":[1293,1293],"byte_range":[100614,101145],"five":[531,1,0,0,"e10f75eb0b15"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0},"B":{"key":"edge:C09_E05.sample","payload":{"lines":[1276,1276],"byte_range":[120408,121033],"five":[625,0,0,0,"1a3db1e91c54"]},"full_line":{"lines":[1276,1276],"byte_range":[120351,121036],"five":[685,1,0,0,"8a5e03a7693e"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0}},"C09.E06":{"A":{"key":"/cells/C09/E06","payload":{"lines":[1294,1294],"byte_range":[101154,101727],"five":[573,0,0,0,"f0ff4e5db2ba"]},"full_line":{"lines":[1294,1294],"byte_range":[101145,101728],"five":[583,1,0,0,"ba34563a2b47"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0},"B":{"key":"edge:C09_E06.sample","payload":{"lines":[1277,1277],"byte_range":[121094,121785],"five":[691,0,0,0,"13ac2316e8ca"]},"full_line":{"lines":[1277,1277],"byte_range":[121036,121788],"five":[752,1,0,0,"e0282ef8fbe8"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0}},"C09.E07":{"A":{"key":"/cells/C09/E07","payload":{"lines":[1295,1295],"byte_range":[101737,102339],"five":[602,0,0,0,"18da40c867e3"]},"full_line":{"lines":[1295,1295],"byte_range":[101728,102340],"five":[612,1,0,0,"d98070fb59ef"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C09_E07.sample","payload":{"lines":[1278,1278],"byte_range":[121846,122568],"five":[722,0,0,0,"7ec4de55965d"]},"full_line":{"lines":[1278,1278],"byte_range":[121788,122571],"five":[783,1,0,0,"9a691f1ecd49"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C09.E08":{"A":{"key":"/cells/C09/E08","payload":{"lines":[1296,1296],"byte_range":[102349,103213],"five":[864,0,0,0,"7721c69a7161"]},"full_line":{"lines":[1296,1296],"byte_range":[102340,103214],"five":[874,1,0,0,"8cd7a25bb52d"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":134153216,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E08.sample","payload":{"lines":[1279,1279],"byte_range":[122627,123675],"five":[1048,0,0,0,"af5f7c1818cf"]},"full_line":{"lines":[1279,1279],"byte_range":[122571,123678],"five":[1107,1,0,0,"fb87f9169624"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":134153216,"unit":null},"first_stop":null,"events":1}},"C09.E09":{"A":{"key":"/cells/C09/E09","payload":{"lines":[1297,1297],"byte_range":[103223,104160],"five":[937,0,0,0,"6bfb70729a81"]},"full_line":{"lines":[1297,1297],"byte_range":[103214,104161],"five":[947,1,0,0,"b69bcd7356cb"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":1024,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"MSIX","unit":null},"symbol":"PCI_TPH_LOC_MSIX"},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E09.sample","payload":{"lines":[1280,1280],"byte_range":[123734,124859],"five":[1125,0,0,0,"8f622774b370"]},"full_line":{"lines":[1280,1280],"byte_range":[123678,124862],"five":[1184,1,0,0,"35373c626e83"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":1024,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"MSIX","unit":null},"symbol":"PCI_TPH_LOC_MSIX"},"unit":null},"first_stop":null,"events":1}},"C09.E10":{"A":{"key":"/cells/C09/E10","payload":{"lines":[1298,1298],"byte_range":[104170,104820],"five":[650,0,0,0,"c9c02db4ade4"]},"full_line":{"lines":[1298,1298],"byte_range":[104161,104821],"five":[660,1,0,0,"8bc325f669d3"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1},"B":{"key":"edge:C09_E10.sample","payload":{"lines":[1281,1281],"byte_range":[124916,125696],"five":[780,0,0,0,"2dcfca8b6af9"]},"full_line":{"lines":[1281,1281],"byte_range":[124862,125699],"five":[837,1,0,0,"b60729bd915c"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1}},"C09.E11":{"A":{"key":"/cells/C09/E11","payload":{"lines":[1299,1299],"byte_range":[104830,105525],"five":[695,0,0,0,"b018466f70f0"]},"full_line":{"lines":[1299,1299],"byte_range":[104821,105526],"five":[705,1,0,0,"ff419a5f470b"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E11.sample","payload":{"lines":[1282,1282],"byte_range":[125756,126589],"five":[833,0,0,0,"2c54b360426f"]},"full_line":{"lines":[1282,1282],"byte_range":[125699,126592],"five":[893,1,0,0,"af622f027cd9"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"first_stop":null,"events":1}},"C09.E12":{"A":{"key":"/cells/C09/E12","payload":{"lines":[1300,1300],"byte_range":[105535,106552],"five":[1017,0,0,0,"c962cdbc7ec1"]},"full_line":{"lines":[1300,1300],"byte_range":[105526,106553],"five":[1027,1,0,0,"0acddfaa09fc"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E12.sample","payload":{"lines":[1283,1283],"byte_range":[126651,127880],"five":[1229,0,0,0,"658d09a9b2f1"]},"full_line":{"lines":[1283,1283],"byte_range":[126592,127883],"five":[1291,1,0,0,"d914d2100bbc"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1}},"C16.E01":{"A":{"key":"/cells/C16/E01","payload":{"lines":[1380,1380],"byte_range":[157886,158553],"five":[667,0,0,0,"5b9a40e9ea5f"]},"full_line":{"lines":[1380,1380],"byte_range":[157877,158554],"five":[677,1,0,0,"de1327c70ef3"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":736,"end_exclusive":752,"length":16},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C16_E01.sample","payload":{"lines":[1363,1363],"byte_range":[193660,194468],"five":[808,0,0,0,"88fdd2b10e58"]},"full_line":{"lines":[1363,1363],"byte_range":[193611,194471],"five":[860,1,0,0,"958ee963731d"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":736,"end_exclusive":752,"length":16},"unit":"bytes"},"first_stop":null,"events":1}},"C16.E02":{"A":{"key":"/cells/C16/E02","payload":{"lines":[1381,1381],"byte_range":[158563,159193],"five":[630,0,0,0,"a0ad9c056c0f"]},"full_line":{"lines":[1381,1381],"byte_range":[158554,159194],"five":[640,1,0,0,"107786189459"]},"direction":["view","header"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":[]},"events":0},"B":{"key":"edge:C16_E02.sample","payload":{"lines":[1364,1364],"byte_range":[194521,195279],"five":[758,0,0,0,"f12c166b88a8"]},"full_line":{"lines":[1364,1364],"byte_range":[194471,195282],"five":[811,1,0,0,"8a1735381804"]},"direction":["view","header"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":[]},"events":0}},"C16.E03":{"A":{"key":"/cells/C16/E03","payload":{"lines":[1382,1382],"byte_range":[159203,159791],"five":[588,0,0,0,"d6d0c0dd6fab"]},"full_line":{"lines":[1382,1382],"byte_range":[159194,159792],"five":[598,1,0,0,"e257c1465834"]},"direction":["header","identity"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03"]},"events":0},"B":{"key":"edge:C16_E03.sample","payload":{"lines":[1365,1365],"byte_range":[195336,196046],"five":[710,0,0,0,"fb5ee0d1dfcc"]},"full_line":{"lines":[1365,1365],"byte_range":[195282,196049],"five":[767,1,0,0,"2ef8408ef446"]},"direction":["header","identity"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03"]},"events":0}},"C16.E04":{"A":{"key":"/cells/C16/E04","payload":{"lines":[1383,1383],"byte_range":[159801,160429],"five":[628,0,0,0,"d5d46578017f"]},"full_line":{"lines":[1383,1383],"byte_range":[159792,160430],"five":[638,1,0,0,"9e22be7eb308"]},"direction":["identity","dpa_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04"]},"events":0},"B":{"key":"edge:C16_E04.sample","payload":{"lines":[1366,1366],"byte_range":[196105,196861],"five":[756,0,0,0,"2d1b86318c37"]},"full_line":{"lines":[1366,1366],"byte_range":[196049,196864],"five":[815,1,0,0,"f2451bcb6062"]},"direction":["identity","dpa_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04"]},"events":0}},"C16.E05":{"A":{"key":"/cells/C16/E05","payload":{"lines":[1384,1384],"byte_range":[160439,160997],"five":[558,0,0,0,"8febd2782265"]},"full_line":{"lines":[1384,1384],"byte_range":[160430,160998],"five":[568,1,0,0,"48a39b8fde93"]},"direction":["dpa_word","minus_one"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05"]},"events":0},"B":{"key":"edge:C16_E05.sample","payload":{"lines":[1367,1367],"byte_range":[196921,197589],"five":[668,0,0,0,"8a1ae0e30659"]},"full_line":{"lines":[1367,1367],"byte_range":[196864,197592],"five":[728,1,0,0,"bf7ae777f085"]},"direction":["dpa_word","minus_one"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05"]},"events":0}},"C16.E06":{"A":{"key":"/cells/C16/E06","payload":{"lines":[1385,1385],"byte_range":[161007,161617],"five":[610,0,0,0,"a8ac9e870d1c"]},"full_line":{"lines":[1385,1385],"byte_range":[160998,161618],"five":[620,1,0,0,"6b1c422e7259"]},"direction":["minus_one","substates"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05","E06"]},"events":0},"B":{"key":"edge:C16_E06.sample","payload":{"lines":[1368,1368],"byte_range":[197650,198384],"five":[734,0,0,0,"f43e5924eac1"]},"full_line":{"lines":[1368,1368],"byte_range":[197592,198387],"five":[795,1,0,0,"992ef1f6b9bb"]},"direction":["minus_one","substates"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05","E06"]},"events":0}},"C16.E07":{"A":{"key":"/cells/C16/E07","payload":{"lines":[1386,1386],"byte_range":[161627,162255],"five":[628,0,0,0,"540838c984e9"]},"full_line":{"lines":[1386,1386],"byte_range":[161618,162256],"five":[638,1,0,0,"345887069f57"]},"direction":["identity","dpa_prefix"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E07"]},"events":0},"B":{"key":"edge:C16_E07.sample","payload":{"lines":[1369,1369],"byte_range":[198445,199197],"five":[752,0,0,0,"405dc2d59429"]},"full_line":{"lines":[1369,1369],"byte_range":[198387,199200],"five":[813,1,0,0,"3b33afa21a87"]},"direction":["identity","dpa_prefix"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E07"]},"events":0}},"C16.E08":{"A":{"key":"/cells/C16/E08","payload":{"lines":[1387,1387],"byte_range":[162265,162893],"five":[628,0,0,0,"f984a5559e30"]},"full_line":{"lines":[1387,1387],"byte_range":[162256,162894],"five":[638,1,0,0,"f918194a6f81"]},"direction":["identity","tph_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08"]},"events":0},"B":{"key":"edge:C16_E08.sample","payload":{"lines":[1370,1370],"byte_range":[199256,200012],"five":[756,0,0,0,"561ead926510"]},"full_line":{"lines":[1370,1370],"byte_range":[199200,200015],"five":[815,1,0,0,"66e900a548b7"]},"direction":["identity","tph_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08"]},"events":0}},"C16.E09":{"A":{"key":"/cells/C16/E09","payload":{"lines":[1388,1388],"byte_range":[162903,163495],"five":[592,0,0,0,"7e49bc006105"]},"full_line":{"lines":[1388,1388],"byte_range":[162894,163496],"five":[602,1,0,0,"611b162f2281"]},"direction":["tph_word","location"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09"]},"events":0},"B":{"key":"edge:C16_E09.sample","payload":{"lines":[1371,1371],"byte_range":[200071,200785],"five":[714,0,0,0,"b02a9a505b9e"]},"full_line":{"lines":[1371,1371],"byte_range":[200015,200788],"five":[773,1,0,0,"031257324f08"]},"direction":["tph_word","location"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09"]},"events":0}},"C16.E10":{"A":{"key":"/cells/C16/E10","payload":{"lines":[1389,1389],"byte_range":[163505,164069],"five":[564,0,0,0,"b46fca9b208b"]},"full_line":{"lines":[1389,1389],"byte_range":[163496,164070],"five":[574,1,0,0,"dc7cbf2ec27e"]},"direction":["tph_word","st_raw"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E10"]},"events":0},"B":{"key":"edge:C16_E10.sample","payload":{"lines":[1372,1372],"byte_range":[200842,201520],"five":[678,0,0,0,"6e8b3a56c5d3"]},"full_line":{"lines":[1372,1372],"byte_range":[200788,201523],"five":[735,1,0,0,"4fab37366f47"]},"direction":["tph_word","st_raw"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E10"]},"events":0}},"C16.E11":{"A":{"key":"/cells/C16/E11","payload":{"lines":[1390,1390],"byte_range":[164079,164715],"five":[636,0,0,0,"e464a681c69d"]},"full_line":{"lines":[1390,1390],"byte_range":[164070,164716],"five":[646,1,0,0,"dcf6eee94646"]},"direction":["location","placement"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09","E11"]},"events":0},"B":{"key":"edge:C16_E11.sample","payload":{"lines":[1373,1373],"byte_range":[201580,202344],"five":[764,0,0,0,"a47321c92456"]},"full_line":{"lines":[1373,1373],"byte_range":[201523,202347],"five":[824,1,0,0,"e6ca76270ac6"]},"direction":["location","placement"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09","E11"]},"events":0}},"C16.E12":{"A":{"key":"/cells/C16/E12","payload":{"lines":[1391,1391],"byte_range":[164725,165335],"five":[610,0,0,0,"9249453acb38"]},"full_line":{"lines":[1391,1391],"byte_range":[164716,165336],"five":[620,1,0,0,"43cc3ef98113"]},"direction":["identity","observation"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E12"]},"events":0},"B":{"key":"edge:C16_E12.sample","payload":{"lines":[1374,1374],"byte_range":[202406,203140],"five":[734,0,0,0,"eb4c0a509a32"]},"full_line":{"lines":[1374,1374],"byte_range":[202347,203143],"five":[796,1,0,0,"9f697ca4e9dc"]},"direction":["identity","observation"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E12"]},"events":0}},"C20.E01":{"A":{"key":"/cells/C20/E01","payload":{"lines":[1432,1432],"byte_range":[189990,190657],"five":[667,0,0,0,"1cc3a6534640"]},"full_line":{"lines":[1432,1432],"byte_range":[189981,190658],"five":[677,1,0,0,"10877b7d7e75"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":864,"end_exclusive":884,"length":20},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C20_E01.sample","payload":{"lines":[1415,1415],"byte_range":[234872,235680],"five":[808,0,0,0,"0b907a7e3ec7"]},"full_line":{"lines":[1415,1415],"byte_range":[234823,235683],"five":[860,1,0,0,"de9d9923a3f6"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":864,"end_exclusive":884,"length":20},"unit":"bytes"},"first_stop":null,"events":1}},"C20.E02":{"A":{"key":"/cells/C20/E02","payload":{"lines":[1433,1433],"byte_range":[190667,191247],"five":[580,0,0,0,"b830c2d411c1"]},"full_line":{"lines":[1433,1433],"byte_range":[190658,191248],"five":[590,1,0,0,"ef2936b9c1bb"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":872611863,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E02.sample","payload":{"lines":[1416,1416],"byte_range":[235733,236433],"five":[700,0,0,0,"bab0e94ae4ac"]},"full_line":{"lines":[1416,1416],"byte_range":[235683,236436],"five":[753,1,0,0,"f16a6a1600d7"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":872611863,"unit":null},"first_stop":null,"events":1}},"C20.E03":{"A":{"key":"/cells/C20/E03","payload":{"lines":[1434,1434],"byte_range":[191257,192366],"five":[1109,0,0,0,"4d93dd0b7c10"]},"full_line":{"lines":[1434,1434],"byte_range":[191248,192367],"five":[1119,1,0,0,"a66dcaf805d3"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E03.sample","payload":{"lines":[1417,1417],"byte_range":[236490,237831],"five":[1341,0,0,0,"30c4ef1825c2"]},"full_line":{"lines":[1417,1417],"byte_range":[236436,237834],"five":[1398,1,0,0,"fd63a01e97ca"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1}},"C20.E04":{"A":{"key":"/cells/C20/E04","payload":{"lines":[1435,1435],"byte_range":[192376,192976],"five":[600,0,0,0,"3be2e294ce55"]},"full_line":{"lines":[1435,1435],"byte_range":[192367,192977],"five":[610,1,0,0,"a351b2cf60bc"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C20_E04.sample","payload":{"lines":[1418,1418],"byte_range":[237890,238614],"five":[724,0,0,0,"9d39a2f67508"]},"full_line":{"lines":[1418,1418],"byte_range":[237834,238617],"five":[783,1,0,0,"ef1e7c6c6a23"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C20.E05":{"A":{"key":"/cells/C20/E05","payload":{"lines":[1436,1436],"byte_range":[192986,193507],"five":[521,0,0,0,"12d10149f680"]},"full_line":{"lines":[1436,1436],"byte_range":[192977,193508],"five":[531,1,0,0,"3974f28f2eae"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0},"B":{"key":"edge:C20_E05.sample","payload":{"lines":[1419,1419],"byte_range":[238674,239299],"five":[625,0,0,0,"e833b0777529"]},"full_line":{"lines":[1419,1419],"byte_range":[238617,239302],"five":[685,1,0,0,"e47efe9a9244"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0}},"C20.E06":{"A":{"key":"/cells/C20/E06","payload":{"lines":[1437,1437],"byte_range":[193517,194090],"five":[573,0,0,0,"e72bf4b545ed"]},"full_line":{"lines":[1437,1437],"byte_range":[193508,194091],"five":[583,1,0,0,"92dbff1ef722"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0},"B":{"key":"edge:C20_E06.sample","payload":{"lines":[1420,1420],"byte_range":[239360,240051],"five":[691,0,0,0,"db8d441a81e1"]},"full_line":{"lines":[1420,1420],"byte_range":[239302,240054],"five":[752,1,0,0,"0db1f38cdf14"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0}},"C20.E07":{"A":{"key":"/cells/C20/E07","payload":{"lines":[1438,1438],"byte_range":[194100,194702],"five":[602,0,0,0,"e585451986d5"]},"full_line":{"lines":[1438,1438],"byte_range":[194091,194703],"five":[612,1,0,0,"d6f2c576a03b"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C20_E07.sample","payload":{"lines":[1421,1421],"byte_range":[240112,240834],"five":[722,0,0,0,"da471b8bd835"]},"full_line":{"lines":[1421,1421],"byte_range":[240054,240837],"five":[783,1,0,0,"df94ab2652b8"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C20.E08":{"A":{"key":"/cells/C20/E08","payload":{"lines":[1439,1439],"byte_range":[194712,195578],"five":[866,0,0,0,"9fa21c1106f7"]},"full_line":{"lines":[1439,1439],"byte_range":[194703,195579],"five":[876,1,0,0,"551bd6345570"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4160684575,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E08.sample","payload":{"lines":[1422,1422],"byte_range":[240893,241943],"five":[1050,0,0,0,"dbcdd331004f"]},"full_line":{"lines":[1422,1422],"byte_range":[240837,241946],"five":[1109,1,0,0,"27c56bae21b3"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4160684575,"unit":null},"first_stop":null,"events":1}},"C20.E09":{"A":{"key":"/cells/C20/E09","payload":{"lines":[1440,1440],"byte_range":[195588,196522],"five":[934,0,0,0,"609e9869a7f9"]},"full_line":{"lines":[1440,1440],"byte_range":[195579,196523],"five":[944,1,0,0,"8b9b806b4309"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E09.sample","payload":{"lines":[1423,1423],"byte_range":[242002,243124],"five":[1122,0,0,0,"0cb55a3c9c1b"]},"full_line":{"lines":[1423,1423],"byte_range":[241946,243127],"five":[1181,1,0,0,"39a24cfbe135"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null},"first_stop":null,"events":1}},"C20.E10":{"A":{"key":"/cells/C20/E10","payload":{"lines":[1441,1441],"byte_range":[196532,197182],"five":[650,0,0,0,"236afde0fb48"]},"full_line":{"lines":[1441,1441],"byte_range":[196523,197183],"five":[660,1,0,0,"2b1e050b0949"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1},"B":{"key":"edge:C20_E10.sample","payload":{"lines":[1424,1424],"byte_range":[243181,243961],"five":[780,0,0,0,"c6445d336dad"]},"full_line":{"lines":[1424,1424],"byte_range":[243127,243964],"five":[837,1,0,0,"61db7ea8762f"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1}},"C20.E11":{"A":{"key":"/cells/C20/E11","payload":{"lines":[1442,1442],"byte_range":[197192,198277],"five":[1085,0,0,0,"83256d218e41"]},"full_line":{"lines":[1442,1442],"byte_range":[197183,198278],"five":[1095,1,0,0,"9f48d0556d59"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E11.sample","payload":{"lines":[1425,1425],"byte_range":[244021,245328],"five":[1307,0,0,0,"b79c8f7105c5"]},"full_line":{"lines":[1425,1425],"byte_range":[243964,245331],"five":[1367,1,0,0,"34663b46b4f8"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1}},"C20.E12":{"A":{"key":"/cells/C20/E12","payload":{"lines":[1443,1443],"byte_range":[198287,199483],"five":[1196,0,0,0,"cfd57b77fa32"]},"full_line":{"lines":[1443,1443],"byte_range":[198278,199484],"five":[1206,1,0,0,"2c85171706b5"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E12.sample","payload":{"lines":[1426,1426],"byte_range":[245390,246834],"five":[1444,0,0,0,"498a829030a4"]},"full_line":{"lines":[1426,1426],"byte_range":[245331,246837],"five":[1506,1,0,0,"b6776654a374"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1}}}
~~~

## 项目固定源码

PCI 常量头保留 Drew Eckhardt 和 Martin Mares 的原署名及文件首行许可声明。

### Q01 | PCI_EXT_CAP_ID
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L704，半开段 [38674, 38729]，含尾五数 [55, 1, 0, 3, 'efa5b88867b2']。头 ID 低 16 位。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_ID]
~~~text
	#define PCI_EXT_CAP_ID(header)		(header & 0x0000ffff)
~~~

### Q02 | PCI_EXT_CAP_VER
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L705，半开段 [38729, 38786]，含尾五数 [57, 1, 0, 3, '8cda69b75d62']。头版本第 16–19 位。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_VER]
~~~text
	#define PCI_EXT_CAP_VER(header)		((header >> 16) & 0xf)
~~~

### Q03 | PCI_EXT_CAP_NEXT
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L706，半开段 [38786, 38845]，含尾五数 [59, 1, 0, 2, '68b5e0b14bcd']。头 next 第 31–20 位并清低二位。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_NEXT]
~~~text
	#define PCI_EXT_CAP_NEXT(header)	((header >> 20) & 0xffc)
~~~

### Q04 | PCI_EXT_CAP_ID_DPA
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L729，半开段 [40164, 40228]，含尾五数 [64, 1, 0, 3, 'e9fcf9cf2671']。DPA 扩展能力 ID 0x16。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_ID_DPA]
~~~text
	#define PCI_EXT_CAP_ID_DPA	0x16	/* Dynamic Power Allocation */
~~~

### Q05 | PCI_EXT_CAP_ID_TPH
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L730，半开段 [40228, 40281]，含尾五数 [53, 1, 0, 3, '26c8d970bd2f']。TPH 扩展能力 ID 0x17。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_EXT_CAP_ID_TPH]
~~~text
	#define PCI_EXT_CAP_ID_TPH	0x17	/* TPH Requester */
~~~

### Q06 | PCI_DPA_CAP
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1013，半开段 [55042, 55092]，含尾五数 [50, 1, 0, 4, 'e92d19e54101']。DPA 能力字相对偏移 4 字节。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_DPA_CAP]
~~~text
	#define PCI_DPA_CAP		4	/* capability register */
~~~

### Q07 | PCI_DPA_CAP_SUBSTATE_MASK
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1014，半开段 [55092, 55155]，含尾五数 [63, 1, 0, 3, '733a1017ecb0']。低五位是子状态数减一。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_DPA_CAP_SUBSTATE_MASK]
~~~text
	#define  PCI_DPA_CAP_SUBSTATE_MASK	0x1F	/* # substates - 1 */
~~~

### Q08 | PCI_DPA_BASE_SIZEOF
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1015，半开段 [55155, 55215]，含尾五数 [60, 1, 0, 3, '9552637e289e']。DPA 空子状态基线 16 字节。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_DPA_BASE_SIZEOF]
~~~text
	#define PCI_DPA_BASE_SIZEOF	16	/* size with 0 substates */
~~~

### Q09 | PCI_TPH_CAP
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1018，半开段 [55237, 55287]，含尾五数 [50, 1, 0, 4, '6c85fcc9ce1b']。TPH 能力字相对偏移 4 字节。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_CAP]
~~~text
	#define PCI_TPH_CAP		4	/* capability register */
~~~

### Q10 | PCI_TPH_CAP_LOC_MASK
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1019，半开段 [55287, 55344]，含尾五数 [57, 1, 0, 3, 'e876e9dcadf7']。TPH 位置保持第 9、10 位的原位编码。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_CAP_LOC_MASK]
~~~text
	#define  PCI_TPH_CAP_LOC_MASK	0x600	/* location mask */
~~~

### Q11 | PCI_TPH_LOC_NONE
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1020，半开段 [55344, 55396]，含尾五数 [52, 1, 0, 3, '097c64e50916']。位置 0 不指定位置。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_LOC_NONE]
~~~text
	#define   PCI_TPH_LOC_NONE	0x000	/* no location */
~~~

### Q12 | PCI_TPH_LOC_CAP
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1021，半开段 [55396, 55449]，含尾五数 [53, 1, 0, 3, '346165862b76']。位置 0x200 为能力内。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_LOC_CAP]
~~~text
	#define   PCI_TPH_LOC_CAP	0x200	/* in capability */
~~~

### Q13 | PCI_TPH_LOC_MSIX
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1022，半开段 [55449, 55498]，含尾五数 [49, 1, 0, 3, 'c3f6bb39d458']。位置 0x400 指向 MSI-X。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_LOC_MSIX]
~~~text
	#define   PCI_TPH_LOC_MSIX	0x400	/* in MSI-X */
~~~

### Q14 | PCI_TPH_CAP_ST_MASK
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1023，半开段 [55498, 55558]，含尾五数 [60, 1, 0, 3, 'e4dd8f01aec5']。ST 取第 16–26 位的掩码。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_CAP_ST_MASK]
~~~text
	#define PCI_TPH_CAP_ST_MASK	0x07FF0000	/* ST table mask */
~~~

### Q15 | PCI_TPH_CAP_ST_SHIFT
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1024，半开段 [55558, 55612]，含尾五数 [54, 1, 0, 3, '54d507ed1b98']。ST 原字段向右移 16 位。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_CAP_ST_SHIFT]
~~~text
	#define PCI_TPH_CAP_ST_SHIFT	16	/* ST table shift */
~~~

### Q16 | PCI_TPH_BASE_SIZEOF
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1025，半开段 [55612, 55673]，含尾五数 [61, 1, 0, 3, '02041ce58d0d']。TPH 无 ST 表基线 12 字节。

[VERIFIED mykernel/include/uapi/asm-generic/pci_regs.h::PCI_TPH_BASE_SIZEOF]
~~~text
	#define PCI_TPH_BASE_SIZEOF	0xc	/* size with no ST table */
~~~

### O01 | O01
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L29–30，半开段 [808, 880]，含尾五数 [72, 2, 0, 7, '8dd67be98239']。配置容量口径。

~~~text
	#define PCI_CFG_SPACE_SIZE			256
	#define PCI_CFG_SPACE_EXP_SIZE		4096
~~~

### O02 | O02
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1012–1012，半开段 [55010, 55042]，含尾五数 [32, 1, 0, 1, '71de9a9fdd01']。DPA 定义标题。

~~~text
	/* Dynamic Power Allocation */
~~~

### O03 | O03
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/pci_regs.h L1017–1017，半开段 [55216, 55237]，含尾五数 [21, 1, 0, 1, '98c5cd74732f']。TPH 定义标题。

~~~text
	/* TPH Requester */
~~~

### O04 | O04
固定 time @ a039d9803ade，mykernel/drivers/pci/probe.c L40–46，半开段 [1161, 1356]，含尾五数 [195, 7, 0, 5, '28f354375e70']。扩展大小辅助体的失败退路。

~~~text
static int pci_cfg_space_size_ext(pci_dev_s *dev)
{
	u32 status;
	int pos = PCI_CFG_SPACE_SIZE;

	if (pci_read_config_dword(dev, pos, &status) != PCIBIOS_SUCCESSFUL)
		return PCI_CFG_SPACE_SIZE;
~~~

### O05 | O05
固定 time @ a039d9803ade，mykernel/drivers/pci/probe.c L47–51，半开段 [1356, 1490]，含尾五数 [134, 5, 0, 4, '8e991a03111c']。扩展辅助体的注释检查和长容量返回。

~~~text
	// if (PCI_POSSIBLE_ERROR(status) || pci_ext_cfg_is_aliased(dev))
	// 	return PCI_CFG_SPACE_SIZE;

	return PCI_CFG_SPACE_EXP_SIZE;
}
~~~

### O06 | O06
固定 time @ a039d9803ade，mykernel/drivers/pci/probe.c L66–70，半开段 [1767, 1902]，含尾五数 [135, 5, 0, 5, 'c7f6d1e456f1']。已注释的探测入口。

~~~text
	// if (pci_is_pcie(dev))
	// 	return pci_cfg_space_size_ext(dev);

	// pos = pci_find_capability(dev, PCI_CAP_ID_PCIX);
	// if (!pos)
~~~

### O07 | O07
固定 time @ a039d9803ade，mykernel/drivers/pci/probe.c L73–78，半开段 [1935, 2130]，含尾五数 [195, 6, 0, 5, '15997cfc3fe4']。活动入口给短容量。

~~~text
	// pci_read_config_dword(dev, pos + PCI_X_STATUS, &status);
	// if (status & (PCI_X_STATUS_266MHZ | PCI_X_STATUS_533MHZ))
	// 	return pci_cfg_space_size_ext(dev);

	return PCI_CFG_SPACE_SIZE;
}
~~~

### O08 | O08
固定 time @ a039d9803ade，mykernel/include/linux/device/pci.h L1344–1345，半开段 [48870, 49000]，含尾五数 [130, 2, 0, 2, 'ec6e64b61b19']。两条扩展查找入口声明均为注释。

~~~text
	// u16 pci_find_ext_capability(pci_dev_s *dev, int cap);
	// u16 pci_find_next_ext_capability(pci_dev_s *dev, u16 pos, int cap);
~~~

### O09 | O09
固定 time @ a039d9803ade，mykernel/include/linux/kernel/asm-generic/int-ll64.h L11–11，半开段 [225, 264]，含尾五数 [39, 1, 0, 0, '2074b91d0f6e']。包含 UAPI 类型。

~~~text
#include <uapi/asm-generic/int-ll64.h>
~~~

### O10 | O10
固定 time @ a039d9803ade，mykernel/include/linux/kernel/asm-generic/int-ll64.h L13–19，半开段 [265, 409]，含尾五数 [144, 7, 0, 19, '32898b06262b']。非汇编类型别名。

~~~text
	#ifndef __ASSEMBLY__
		typedef __s8	s8;
		typedef __u8	u8;
		typedef __s16	s16;
		typedef __u16	u16;
		typedef __s32	s32;
		typedef __u32	u32;
~~~

### O11 | O11
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/int-ll64.h L14–14，半开段 [296, 318]，含尾五数 [22, 1, 0, 1, '740c8ad71275']。非汇编条件。

~~~text
	#ifndef __ASSEMBLY__
~~~

### O12 | O12
固定 time @ a039d9803ade，mykernel/include/uapi/asm-generic/int-ll64.h L20–27，半开段 [442, 624]，含尾五数 [182, 8, 0, 20, '54017a85a9cc']。底层无符号类型。

~~~text
		typedef signed char		__s8;
		typedef unsigned char	__u8;

		typedef signed short	__s16;
		typedef unsigned short	__u16;

		typedef signed int		__s32;
		typedef unsigned int	__u32;
~~~

### O13 | O13
固定 time @ a039d9803ade，mykernel/scripts/options_flags.cmake L16–23，半开段 [684, 926]，含尾五数 [242, 8, 0, 5, '04510170d75f']。配置选项原文。

~~~text
if (${CMAKE_BUILD_TYPE} STREQUAL "Debug")
	set(RELEASE_FLAG "-DDEBUG")
	message("${PROMPT} DEBUG ${PROMPT_END}")
else ()
	message("${PROMPT} RELEASE  ${PROMPT_END}")
	set(RELEASE_FLAG "-DRELEASE")
	set(UNUSED_MACRO "-Wunused-macros")
endif()
~~~

### O14 | O14
固定 time @ a039d9803ade，mykernel/scripts/options_flags.cmake L41–41，半开段 [1339, 1381]，含尾五数 [42, 1, 0, 1, 'cbbe2a0a6613']。编译选项版本探针。

~~~text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
~~~

### O15 | O15
固定 time @ a039d9803ade，mykernel/debug/panic.c L79–79，半开段 [2285, 2317]，含尾五数 [32, 1, 0, 1, 'fbc05cdd7f27']。panic 版本探针。

~~~text
	this_cpu = smp_processor_id();
~~~

## 版本探针与定义检索

固定 time 和直接 master 两处探针同 Blob，历史 master 两处各按其原字。13 个专用名在三版源码每名各一个定义；264 份此前顶层编号合同均无专用名整词命中。扩展头的三个通用定义依同一固定源消费。

~~~yaml
source_probe_return:
  ordinal: 320
  physical: 321
  utc: '2026-12-29T10:11:34.555Z'
  sha256_short12: c8dcdcddb021
file_versions:
  P:
    time:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
    live:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
    historical:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      five:
      - 61841
      - 1136
      - 0
      - 2973
      - 2b63a298f700
  H:
    time:
      path: mykernel/drivers/pci/probe.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: e808a2e9aa98
      five:
      - 8664
      - 301
      - 0
      - 389
      - 95278ad0ab1f
    live:
      path: mykernel/drivers/pci/probe.c
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: e808a2e9aa98
      five:
      - 8664
      - 301
      - 0
      - 389
      - 95278ad0ab1f
    historical:
      path: mykernel/drivers/pci/probe.c
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: e808a2e9aa98
      five:
      - 8664
      - 301
      - 0
      - 389
      - 95278ad0ab1f
  PC:
    time:
      path: mykernel/include/linux/device/pci.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: ea7f708f9879
      five:
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
    live:
      path: mykernel/include/linux/device/pci.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: ea7f708f9879
      five:
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
    historical:
      path: mykernel/include/linux/device/pci.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: ea7f708f9879
      five:
      - 105777
      - 2815
      - 0
      - 5672
      - 775cc51862f7
  I:
    time:
      path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 101d49bbd30f
      five:
      - 906
      - 41
      - 0
      - 79
      - e169e4f1c4f8
    live:
      path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 101d49bbd30f
      five:
      - 906
      - 41
      - 0
      - 79
      - e169e4f1c4f8
    historical:
      path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 101d49bbd30f
      five:
      - 906
      - 41
      - 0
      - 79
      - e169e4f1c4f8
  Y:
    time:
      path: mykernel/include/uapi/asm-generic/int-ll64.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 14802a5ae5f4
      five:
      - 874
      - 38
      - 0
      - 53
      - 99eec9bd74a3
    live:
      path: mykernel/include/uapi/asm-generic/int-ll64.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 14802a5ae5f4
      five:
      - 874
      - 38
      - 0
      - 53
      - 99eec9bd74a3
    historical:
      path: mykernel/include/uapi/asm-generic/int-ll64.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 14802a5ae5f4
      five:
      - 874
      - 38
      - 0
      - 53
      - 99eec9bd74a3
  CF:
    time:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6019436417ad
      five:
      - 2658
      - 84
      - 0
      - 87
      - 67d64e8ae02f
    live:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 6019436417ad
      five:
      - 2658
      - 84
      - 0
      - 87
      - 67d64e8ae02f
    historical:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 69f129d529fe
      five:
      - 2546
      - 78
      - 0
      - 83
      - fb42dce04a4a
  PN:
    time:
      path: mykernel/debug/panic.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 2e9d5b195559
      five:
      - 6472
      - 213
      - 0
      - 210
      - 08104a5fa836
    live:
      path: mykernel/debug/panic.c
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 2e9d5b195559
      five:
      - 6472
      - 213
      - 0
      - 210
      - 08104a5fa836
    historical:
      path: mykernel/debug/panic.c
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: a66882bf491d
      five:
      - 6476
      - 213
      - 0
      - 210
      - 45f2862ffa29
canaries:
  CF.time:
    source:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 6019436417ad
      key: CF
      used_at: 按固定 ref 核版本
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
    literal: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
    compared_at: '2026-12-29T18:11:28.952794+08:00'
  CF.live:
    source:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 6019436417ad
      key: CF
      used_at: 按固定 ref 核版本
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
    literal: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
    compared_at: '2026-12-29T18:11:28.952826+08:00'
  CF.historical:
    source:
      path: mykernel/scripts/options_flags.cmake
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: 69f129d529fe
      key: CF
      used_at: 按固定 ref 核版本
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
    literal: "\t-m64 -mcmodel=large -fPIE \\\n"
    compared_at: '2026-12-29T18:11:28.955163+08:00'
  PN.time:
    source:
      path: mykernel/debug/panic.c
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: 2e9d5b195559
      key: PN
      used_at: 按固定 ref 核版本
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
    literal: "\tthis_cpu = smp_processor_id();\n"
    compared_at: '2026-12-29T18:11:28.955221+08:00'
  PN.live:
    source:
      path: mykernel/debug/panic.c
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: 2e9d5b195559
      key: PN
      used_at: 按固定 ref 核版本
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
    literal: "\tthis_cpu = smp_processor_id();\n"
    compared_at: '2026-12-29T18:11:28.955287+08:00'
  PN.historical:
    source:
      path: mykernel/debug/panic.c
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: a66882bf491d
      key: PN
      used_at: 按固定 ref 核版本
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
    literal: "\tthis_cpu = raw_smp_processor_id();\n"
    compared_at: '2026-12-29T18:11:28.957881+08:00'
source_search:
  time:
    PCI_EXT_CAP_ID_DPA:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_DPA
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 729
      - 729
      byte_range:
      - 40164
      - 40228
      five:
      - 64
      - 1
      - 0
      - 3
      - e9fcf9cf2671
      file_count: 1
      line_count: 1
    PCI_EXT_CAP_ID_TPH:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_TPH
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 730
      - 730
      byte_range:
      - 40228
      - 40281
      five:
      - 53
      - 1
      - 0
      - 3
      - 26c8d970bd2f
      file_count: 1
      line_count: 1
    PCI_DPA_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_DPA_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1013
      - 1013
      byte_range:
      - 55042
      - 55092
      five:
      - 50
      - 1
      - 0
      - 4
      - e92d19e54101
      file_count: 1
      line_count: 1
    PCI_DPA_CAP_SUBSTATE_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_DPA_CAP_SUBSTATE_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1014
      - 1014
      byte_range:
      - 55092
      - 55155
      five:
      - 63
      - 1
      - 0
      - 3
      - 733a1017ecb0
      file_count: 1
      line_count: 1
    PCI_DPA_BASE_SIZEOF:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_DPA_BASE_SIZEOF
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1015
      - 1015
      byte_range:
      - 55155
      - 55215
      five:
      - 60
      - 1
      - 0
      - 3
      - 9552637e289e
      file_count: 1
      line_count: 1
    PCI_TPH_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1018
      - 1018
      byte_range:
      - 55237
      - 55287
      five:
      - 50
      - 1
      - 0
      - 4
      - 6c85fcc9ce1b
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_LOC_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP_LOC_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1019
      - 1019
      byte_range:
      - 55287
      - 55344
      five:
      - 57
      - 1
      - 0
      - 3
      - e876e9dcadf7
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_NONE:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_LOC_NONE
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1020
      - 1020
      byte_range:
      - 55344
      - 55396
      five:
      - 52
      - 1
      - 0
      - 3
      - 097c64e50916
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_LOC_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1021
      - 1021
      byte_range:
      - 55396
      - 55449
      five:
      - 53
      - 1
      - 0
      - 3
      - 346165862b76
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_MSIX:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_LOC_MSIX
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1022
      - 1022
      byte_range:
      - 55449
      - 55498
      five:
      - 49
      - 1
      - 0
      - 3
      - c3f6bb39d458
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_ST_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1023
      - 1023
      byte_range:
      - 55498
      - 55558
      five:
      - 60
      - 1
      - 0
      - 3
      - e4dd8f01aec5
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_ST_SHIFT:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_SHIFT
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1024
      - 1024
      byte_range:
      - 55558
      - 55612
      five:
      - 54
      - 1
      - 0
      - 3
      - 54d507ed1b98
      file_count: 1
      line_count: 1
    PCI_TPH_BASE_SIZEOF:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/time
      version_short12: a039d9803ade
      blob: c94ea649681d
      key: PCI_TPH_BASE_SIZEOF
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1025
      - 1025
      byte_range:
      - 55612
      - 55673
      five:
      - 61
      - 1
      - 0
      - 3
      - 02041ce58d0d
      file_count: 1
      line_count: 1
  live:
    PCI_EXT_CAP_ID_DPA:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_DPA
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 729
      - 729
      byte_range:
      - 40164
      - 40228
      five:
      - 64
      - 1
      - 0
      - 3
      - e9fcf9cf2671
      file_count: 1
      line_count: 1
    PCI_EXT_CAP_ID_TPH:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_TPH
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 730
      - 730
      byte_range:
      - 40228
      - 40281
      five:
      - 53
      - 1
      - 0
      - 3
      - 26c8d970bd2f
      file_count: 1
      line_count: 1
    PCI_DPA_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_DPA_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1013
      - 1013
      byte_range:
      - 55042
      - 55092
      five:
      - 50
      - 1
      - 0
      - 4
      - e92d19e54101
      file_count: 1
      line_count: 1
    PCI_DPA_CAP_SUBSTATE_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_DPA_CAP_SUBSTATE_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1014
      - 1014
      byte_range:
      - 55092
      - 55155
      five:
      - 63
      - 1
      - 0
      - 3
      - 733a1017ecb0
      file_count: 1
      line_count: 1
    PCI_DPA_BASE_SIZEOF:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_DPA_BASE_SIZEOF
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1015
      - 1015
      byte_range:
      - 55155
      - 55215
      five:
      - 60
      - 1
      - 0
      - 3
      - 9552637e289e
      file_count: 1
      line_count: 1
    PCI_TPH_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1018
      - 1018
      byte_range:
      - 55237
      - 55287
      five:
      - 50
      - 1
      - 0
      - 4
      - 6c85fcc9ce1b
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_LOC_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_CAP_LOC_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1019
      - 1019
      byte_range:
      - 55287
      - 55344
      five:
      - 57
      - 1
      - 0
      - 3
      - e876e9dcadf7
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_NONE:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_LOC_NONE
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1020
      - 1020
      byte_range:
      - 55344
      - 55396
      five:
      - 52
      - 1
      - 0
      - 3
      - 097c64e50916
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_LOC_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1021
      - 1021
      byte_range:
      - 55396
      - 55449
      five:
      - 53
      - 1
      - 0
      - 3
      - 346165862b76
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_MSIX:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_LOC_MSIX
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1022
      - 1022
      byte_range:
      - 55449
      - 55498
      five:
      - 49
      - 1
      - 0
      - 3
      - c3f6bb39d458
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_ST_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1023
      - 1023
      byte_range:
      - 55498
      - 55558
      five:
      - 60
      - 1
      - 0
      - 3
      - e4dd8f01aec5
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_ST_SHIFT:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_SHIFT
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1024
      - 1024
      byte_range:
      - 55558
      - 55612
      five:
      - 54
      - 1
      - 0
      - 3
      - 54d507ed1b98
      file_count: 1
      line_count: 1
    PCI_TPH_BASE_SIZEOF:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/remotes/origin/master
      version_short12: 265f8a5a04cd
      blob: c94ea649681d
      key: PCI_TPH_BASE_SIZEOF
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1025
      - 1025
      byte_range:
      - 55612
      - 55673
      five:
      - 61
      - 1
      - 0
      - 3
      - 02041ce58d0d
      file_count: 1
      line_count: 1
  historical:
    PCI_EXT_CAP_ID_DPA:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_DPA
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 729
      - 729
      byte_range:
      - 40164
      - 40228
      five:
      - 64
      - 1
      - 0
      - 3
      - e9fcf9cf2671
      file_count: 1
      line_count: 1
    PCI_EXT_CAP_ID_TPH:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_EXT_CAP_ID_TPH
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 730
      - 730
      byte_range:
      - 40228
      - 40281
      five:
      - 53
      - 1
      - 0
      - 3
      - 26c8d970bd2f
      file_count: 1
      line_count: 1
    PCI_DPA_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_DPA_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1013
      - 1013
      byte_range:
      - 55042
      - 55092
      five:
      - 50
      - 1
      - 0
      - 4
      - e92d19e54101
      file_count: 1
      line_count: 1
    PCI_DPA_CAP_SUBSTATE_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_DPA_CAP_SUBSTATE_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1014
      - 1014
      byte_range:
      - 55092
      - 55155
      five:
      - 63
      - 1
      - 0
      - 3
      - 733a1017ecb0
      file_count: 1
      line_count: 1
    PCI_DPA_BASE_SIZEOF:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_DPA_BASE_SIZEOF
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1015
      - 1015
      byte_range:
      - 55155
      - 55215
      five:
      - 60
      - 1
      - 0
      - 3
      - 9552637e289e
      file_count: 1
      line_count: 1
    PCI_TPH_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1018
      - 1018
      byte_range:
      - 55237
      - 55287
      five:
      - 50
      - 1
      - 0
      - 4
      - 6c85fcc9ce1b
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_LOC_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_CAP_LOC_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1019
      - 1019
      byte_range:
      - 55287
      - 55344
      five:
      - 57
      - 1
      - 0
      - 3
      - e876e9dcadf7
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_NONE:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_LOC_NONE
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1020
      - 1020
      byte_range:
      - 55344
      - 55396
      five:
      - 52
      - 1
      - 0
      - 3
      - 097c64e50916
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_CAP:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_LOC_CAP
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1021
      - 1021
      byte_range:
      - 55396
      - 55449
      five:
      - 53
      - 1
      - 0
      - 3
      - 346165862b76
      file_count: 1
      line_count: 1
    PCI_TPH_LOC_MSIX:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_LOC_MSIX
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1022
      - 1022
      byte_range:
      - 55449
      - 55498
      five:
      - 49
      - 1
      - 0
      - 3
      - c3f6bb39d458
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_ST_MASK:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_MASK
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1023
      - 1023
      byte_range:
      - 55498
      - 55558
      five:
      - 60
      - 1
      - 0
      - 3
      - e4dd8f01aec5
      file_count: 1
      line_count: 1
    PCI_TPH_CAP_ST_SHIFT:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_CAP_ST_SHIFT
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1024
      - 1024
      byte_range:
      - 55558
      - 55612
      five:
      - 54
      - 1
      - 0
      - 3
      - 54d507ed1b98
      file_count: 1
      line_count: 1
    PCI_TPH_BASE_SIZEOF:
      path: mykernel/include/uapi/asm-generic/pci_regs.h
      ref: refs/heads/master
      version_short12: e8e60cd19540
      blob: c94ea649681d
      key: PCI_TPH_BASE_SIZEOF
      used_at: 大小写整词命中，为活动宏定义文本
      lines:
      - 1025
      - 1025
      byte_range:
      - 55612
      - 55673
      five:
      - 61
      - 1
      - 0
      - 3
      - 02041ce58d0d
      file_count: 1
      line_count: 1
old_contract_search:
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 245bc71e301a
  count: 264
  key_filter: 顶层编号合同（不含 329）
  exact_word_case_sensitive: true
  ordered_paths_and_blobs_short12: 443a225f9136
  hits:
    PCI_EXT_CAP_ID_DPA: 0
    PCI_EXT_CAP_ID_TPH: 0
    PCI_DPA_CAP: 0
    PCI_DPA_CAP_SUBSTATE_MASK: 0
    PCI_DPA_BASE_SIZEOF: 0
    PCI_TPH_CAP: 0
    PCI_TPH_CAP_LOC_MASK: 0
    PCI_TPH_LOC_NONE: 0
    PCI_TPH_LOC_CAP: 0
    PCI_TPH_LOC_MSIX: 0
    PCI_TPH_CAP_ST_MASK: 0
    PCI_TPH_CAP_ST_SHIFT: 0
    PCI_TPH_BASE_SIZEOF: 0
~~~
