---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-DPA-TPH-FIELDS-259
batch: 259
phase: 2
record_type: pcie_dpa_tph_fields_report
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot
status: final
open_questions:
- R254-01、R255-02、R258-01、R258-02、R258-03 与三个原 D00 待独审复判。
- 活动构建、同一端口的配置实读及采用须另有原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-119
author_task_id: 01a2c140-2ed1-7902-8939-e7c8c74ffecf
turn_id: 01a2c140-3a7d-7c51-820d-6ca12463aa4a
signed_at: '2026-12-29T18:24:34.508260+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 558
  physical: 559
  utc: '2026-12-29T10:24:21.580Z'
  sha256_short12: b7ad0dc099a1
P13:
  native: &id001
    ordinal: 559
    physical: 560
    utc: '2026-12-29T10:24:21.580Z'
    sha256_short12: c31954fda25b
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 438569
  - 438460
  - 0
  - 45
  - 0
  - 438614
  total:
  - 25311916
  - 24877402
  - 0
  - 53736
  - 8541
  - 25365652
  peak_native: *id001
  peak_last:
  - 438569
  - 438460
  - 0
  - 45
  - 0
  - 438614
  peak_total:
  - 25311916
  - 24877402
  - 0
  - 53736
  - 8541
  - 25365652
  context_window: 475000
sample_sha256_short12: 9bcaae8f6776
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
per_file_uses:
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
  graph_versions:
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
      actual_physical_lines:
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
      actual_physical_lines:
      - 1168
      - 1426
  model_rule:
    path: agent-workspace/lead/MYOS2-LEAD-002/329-kernel-pcie-dpa-tph-fields-contract.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: 245bc71e301a
    blob: 84c7e249d9db
    key: 独立静态模型
    used_at: 对照给值、类型、拆片与同格记录
    lines:
    - 422
    - 422
    byte_range:
    - 41251
    - 41898
    five:
    - 647
    - 1
    - 0
    - 0
    - e79fffe386f8
current_counts:
- 480
- 236
- 244
- 236
sample_counts:
- 96
- 50
- 46
- 50
---

# PCIe DPA 子状态数与 TPH 表字段

同一 +4 字节位置按扩展能力 ID 分流。DPA 取低五位，再加一得到 1–32 个子状态。TPH 取表位置原位码和 0–2047 的 ST 原字段。两族读 W 前先核各自可见长度。DPA 的 16 字节空子状态前缀独立于 W。TPH 只在 CAP 分支核 12 字节无 ST 表前缀。前缀长度不足仍可报告已取得的字段。

- C03 为 16 个，k=15 在范围内，N=15 时前缀不完整。C04 为 32 个，k=32 在范围外。
- C09 的位置为 MSI-X，ST 原字段为 2047。C11 的位置仍为 CAP，12 字节前缀不全，ST 原字段为 0。C10、C12 的 0x600 保留未命名。
- C05 W 缺席仍能核 DPA 前缀。C06 和 C14 先遇 W 长度门，给定 W 留在候选槽。
- C16 缺 H，C17 先遇 H 长度门。C15 的 0x0018 属 OTHER 有值分流。C19 和 C20 的 W 同为 0xf7ff021f，分别得 32 个子状态和 CAP、ST=2047。

头的 ID、版本、next 的原表达式按 u32 运算，展示到 u16/u8/u16。next 是字节偏移原值。本模型不遍历能力链。位置原位和 ST 移位值以 u16 展示，计算值仍来自 u32。地址和长度用字节，数目用个，位置码与 ST 原字段无单位。给定视图的 N 来源于合同。固定 probe.c 的扩展大小辅助体根据读取结果取 256 或 4096，普通入口的活动返回为 256，通往辅助体的所列路径处于注释。实际活动构建、真实能力采用及条目或表项的布局由 U259-01 留待原证。

## 逐案结果

| 案 | B / N | H / W | k | 路径族 | DPA 计数 / k 命中 | DPA 16 B | TPH 原位及位置 | ST 原码 | CAP 12 B | 观察首因 | 每侧有值 |
| --- | --- | --- | ---: | --- | --- | --- | --- | ---: | --- | --- | ---: |
| C01 | 0x100 / 16 | 0x00010016 / 0x00000000 | 0 | DPA | 1 / true | true | ∅ | ∅ | ∅ | RESULT | 8 |
| C02 | 0x120 / 16 | 0x22020016 / 0x00000001 | 2 | DPA | 2 / false | true | ∅ | ∅ | ∅ | RESULT | 8 |
| C03 | 0x140 / 15 | 0x00010016 / 0xfe00000f | 15 | DPA | 16 / true | false | ∅ | ∅ | ∅ | RESULT | 8 |
| C04 | 0x160 / 8 | 0x30010016 / 0x7fffffff | 32 | DPA | 32 / false | false | ∅ | ∅ | ∅ | RESULT | 8 |
| C05 | 0x180 / 16 | 0x00010016 / ∅ | 0 | DPA | ∅ | true | ∅ | ∅ | ∅ | VALUE_ABSENT@E04 | 4 |
| C06 | 0x1a0 / 7 | 0x00010016 / 0x0000001a | 10 | DPA | ∅ | false | ∅ | ∅ | ∅ | LENGTH@E04 | 4 |
| C07 | 0x1c0 / 12 | 0x00010017 / 0x00000000 | 0 | TPH | ∅ | ∅ | 0x000 NONE | 0 | ∅ | RESULT | 8 |
| C08 | 0x1e0 / 12 | 0x30010017 / 0x00010200 | 0 | TPH | ∅ | ∅ | 0x200 CAP | 1 | true | RESULT | 8 |
| C09 | 0x200 / 12 | 0x00020017 / 0x07ff0400 | 0 | TPH | ∅ | ∅ | 0x400 MSIX_EXTERNAL | 2047 | ∅ | RESULT | 8 |
| C10 | 0x220 / 12 | 0x00010017 / 0x00550600 | 0 | TPH | ∅ | ∅ | 0x600 UNNAMED | 85 | ∅ | RESULT | 8 |
| C11 | 0x240 / 11 | 0x00010017 / 0x00000200 | 0 | TPH | ∅ | ∅ | 0x200 CAP | 0 | false | RESULT | 8 |
| C12 | 0x260 / 8 | 0x00010017 / 0x80000601 | 0 | TPH | ∅ | ∅ | 0x600 UNNAMED | 0 | ∅ | RESULT | 8 |
| C13 | 0x280 / 12 | 0x00010017 / ∅ | 0 | TPH | ∅ | ∅ | ∅ | ∅ | ∅ | VALUE_ABSENT@E08 | 3 |
| C14 | 0x2a0 / 7 | 0x00010017 / 0x00123400 | 0 | TPH | ∅ | ∅ | ∅ | ∅ | ∅ | LENGTH@E08 | 3 |
| C15 | 0x2c0 / 16 | 0x00010018 / 0x0000021f | 0 | OTHER | ∅ | ∅ | ∅ | ∅ | ∅ | FAMILY@E12 | 3 |
| C16 | 0x2e0 / 16 | ∅ / 0x0000021f | 0 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | VALUE_ABSENT@E02 | 1 |
| C17 | 0x300 / 3 | 0x00010016 / 0x00000000 | 0 | ∅ | ∅ | ∅ | ∅ | ∅ | ∅ | LENGTH@E02 | 1 |
| C18 | 0x320 / 4 | 0x00010017 / ∅ | 0 | TPH | ∅ | ∅ | ∅ | ∅ | ∅ | LENGTH@E08 | 3 |
| C19 | 0x340 / 20 | 0x34030016 / 0xf7ff021f | 31 | DPA | 32 / true | true | ∅ | ∅ | ∅ | RESULT | 8 |
| C20 | 0x360 / 20 | 0x34030017 / 0xf7ff021f | 31 | TPH | ∅ | ∅ | 0x200 CAP | 2047 | true | RESULT | 8 |

## 每案每边复算

按自身给值作第三路复算。每行用实际模型取到的源码槽作为定位，长度、空值及错族由合同给值门限定。

~~~yaml
computed:
  "C01.E01": {"value":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":384,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C01.E02": {"value":{"type":"u32","value":65558,"unit":null},"stop":null,"source_slots":[],"given_contract_line":384,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C01.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":384,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C01.E04": {"value":{"type":"u32","value":0,"unit":null},"stop":null,"source_slots":["Q06"],"given_contract_line":384,"edge_contract_line":412,"actual_model":"independent arithmetic","event":1}
  "C01.E05": {"value":{"type":"u32","value":0,"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":384,"edge_contract_line":413,"actual_model":"independent arithmetic","event":1}
  "C01.E06": {"value":{"type":"record","value":{"count":{"type":"unsigned integer","value":1,"unit":"substates"},"k":{"type":"unsigned integer","value":0,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":384,"edge_contract_line":414,"actual_model":"independent arithmetic","event":1}
  "C01.E07": {"value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null},"stop":null,"source_slots":["Q08"],"given_contract_line":384,"edge_contract_line":415,"actual_model":"independent arithmetic","event":1}
  "C01.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":384,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C01.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":384,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C01.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":384,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C01.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":384,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C01.E12": {"value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":1,"unit":"substates"},"k":{"type":"unsigned integer","value":0,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":256,"end_exclusive":272,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":384,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C02.E01": {"value":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":385,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C02.E02": {"value":{"type":"u32","value":570556438,"unit":null},"stop":null,"source_slots":[],"given_contract_line":385,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C02.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":544,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":385,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C02.E04": {"value":{"type":"u32","value":1,"unit":null},"stop":null,"source_slots":["Q06"],"given_contract_line":385,"edge_contract_line":412,"actual_model":"independent arithmetic","event":1}
  "C02.E05": {"value":{"type":"u32","value":1,"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":385,"edge_contract_line":413,"actual_model":"independent arithmetic","event":1}
  "C02.E06": {"value":{"type":"record","value":{"count":{"type":"unsigned integer","value":2,"unit":"substates"},"k":{"type":"unsigned integer","value":2,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":385,"edge_contract_line":414,"actual_model":"independent arithmetic","event":1}
  "C02.E07": {"value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null},"stop":null,"source_slots":["Q08"],"given_contract_line":385,"edge_contract_line":415,"actual_model":"independent arithmetic","event":1}
  "C02.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":385,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C02.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":385,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C02.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":385,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C02.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":385,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C02.E12": {"value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":2,"unit":"substates"},"k":{"type":"unsigned integer","value":2,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":288,"end_exclusive":304,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":385,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C03.E01": {"value":{"type":"byte_interval","value":{"begin":320,"end_exclusive":335,"length":15},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":386,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C03.E02": {"value":{"type":"u32","value":65558,"unit":null},"stop":null,"source_slots":[],"given_contract_line":386,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C03.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":386,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C03.E04": {"value":{"type":"u32","value":4261412879,"unit":null},"stop":null,"source_slots":["Q06"],"given_contract_line":386,"edge_contract_line":412,"actual_model":"independent arithmetic","event":1}
  "C03.E05": {"value":{"type":"u32","value":15,"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":386,"edge_contract_line":413,"actual_model":"independent arithmetic","event":1}
  "C03.E06": {"value":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":386,"edge_contract_line":414,"actual_model":"independent arithmetic","event":1}
  "C03.E07": {"value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null},"stop":null,"source_slots":["Q08"],"given_contract_line":386,"edge_contract_line":415,"actual_model":"independent arithmetic","event":1}
  "C03.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":386,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C03.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":386,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C03.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":386,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C03.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":386,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C03.E12": {"value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":386,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C04.E01": {"value":{"type":"byte_interval","value":{"begin":352,"end_exclusive":360,"length":8},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":387,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C04.E02": {"value":{"type":"u32","value":805371926,"unit":null},"stop":null,"source_slots":[],"given_contract_line":387,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C04.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":768,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":387,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C04.E04": {"value":{"type":"u32","value":2147483647,"unit":null},"stop":null,"source_slots":["Q06"],"given_contract_line":387,"edge_contract_line":412,"actual_model":"independent arithmetic","event":1}
  "C04.E05": {"value":{"type":"u32","value":31,"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":387,"edge_contract_line":413,"actual_model":"independent arithmetic","event":1}
  "C04.E06": {"value":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":32,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":387,"edge_contract_line":414,"actual_model":"independent arithmetic","event":1}
  "C04.E07": {"value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":352,"end_exclusive":368,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null},"stop":null,"source_slots":["Q08"],"given_contract_line":387,"edge_contract_line":415,"actual_model":"independent arithmetic","event":1}
  "C04.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":387,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C04.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":387,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C04.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":387,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C04.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":387,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C04.E12": {"value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":32,"unit":"index"},"within":{"type":"bool","value":false,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":352,"end_exclusive":368,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":387,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C05.E01": {"value":{"type":"byte_interval","value":{"begin":384,"end_exclusive":400,"length":16},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":388,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C05.E02": {"value":{"type":"u32","value":65558,"unit":null},"stop":null,"source_slots":[],"given_contract_line":388,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C05.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":388,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C05.E04": {"value":null,"stop":"VALUE_ABSENT@E04","source_slots":["Q06"],"given_contract_line":388,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C05.E05": {"value":null,"stop":"VALUE_ABSENT@E04","source_slots":[],"given_contract_line":388,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C05.E06": {"value":null,"stop":"VALUE_ABSENT@E04","source_slots":[],"given_contract_line":388,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C05.E07": {"value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":384,"end_exclusive":400,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null},"stop":null,"source_slots":["Q08"],"given_contract_line":388,"edge_contract_line":415,"actual_model":"independent arithmetic","event":1}
  "C05.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":388,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C05.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":388,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C05.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":388,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C05.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":388,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C05.E12": {"value":null,"stop":"VALUE_ABSENT@E04","source_slots":[],"given_contract_line":388,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C06.E01": {"value":{"type":"byte_interval","value":{"begin":416,"end_exclusive":423,"length":7},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":389,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C06.E02": {"value":{"type":"u32","value":65558,"unit":null},"stop":null,"source_slots":[],"given_contract_line":389,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C06.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":389,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C06.E04": {"value":null,"stop":"LENGTH@E04","source_slots":["Q06"],"given_contract_line":389,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C06.E05": {"value":null,"stop":"LENGTH@E04","source_slots":[],"given_contract_line":389,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C06.E06": {"value":null,"stop":"LENGTH@E04","source_slots":[],"given_contract_line":389,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C06.E07": {"value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":416,"end_exclusive":432,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null},"stop":null,"source_slots":["Q08"],"given_contract_line":389,"edge_contract_line":415,"actual_model":"independent arithmetic","event":1}
  "C06.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":389,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C06.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":389,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C06.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":389,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C06.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":389,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C06.E12": {"value":null,"stop":"LENGTH@E04","source_slots":[],"given_contract_line":389,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C07.E01": {"value":{"type":"byte_interval","value":{"begin":448,"end_exclusive":460,"length":12},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":390,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C07.E02": {"value":{"type":"u32","value":65559,"unit":null},"stop":null,"source_slots":[],"given_contract_line":390,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C07.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":390,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C07.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":390,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C07.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":390,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C07.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":390,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C07.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":390,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C07.E08": {"value":{"type":"u32","value":0,"unit":null},"stop":null,"source_slots":["Q09"],"given_contract_line":390,"edge_contract_line":416,"actual_model":"independent arithmetic","event":1}
  "C07.E09": {"value":{"type":"record","value":{"raw":{"type":"u16","value":0,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"NONE","unit":null},"symbol":"PCI_TPH_LOC_NONE"},"unit":null},"stop":null,"source_slots":["Q10","Q11","Q12","Q13"],"given_contract_line":390,"edge_contract_line":417,"actual_model":"independent arithmetic","event":1}
  "C07.E10": {"value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"},"stop":null,"source_slots":["Q14","Q15"],"given_contract_line":390,"edge_contract_line":418,"actual_model":"independent arithmetic","event":1}
  "C07.E11": {"value":{"type":"record","value":{"placement":{"type":"enum","value":"NONE","unit":null},"raw":{"type":"u16","value":0,"unit":null},"cap_prefix":null},"unit":null},"stop":null,"source_slots":[],"given_contract_line":390,"edge_contract_line":419,"actual_model":"independent arithmetic","event":1}
  "C07.E12": {"value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"NONE","unit":null},"raw":{"type":"u16","value":0,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":390,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C08.E01": {"value":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":391,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C08.E02": {"value":{"type":"u32","value":805371927,"unit":null},"stop":null,"source_slots":[],"given_contract_line":391,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C08.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":768,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":391,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C08.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":391,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C08.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":391,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C08.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":391,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C08.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":391,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C08.E08": {"value":{"type":"u32","value":66048,"unit":null},"stop":null,"source_slots":["Q09"],"given_contract_line":391,"edge_contract_line":416,"actual_model":"independent arithmetic","event":1}
  "C08.E09": {"value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null},"stop":null,"source_slots":["Q10","Q11","Q12","Q13"],"given_contract_line":391,"edge_contract_line":417,"actual_model":"independent arithmetic","event":1}
  "C08.E10": {"value":{"type":"u16","value":1,"unit":null,"expression_type":"u32"},"stop":null,"source_slots":["Q14","Q15"],"given_contract_line":391,"edge_contract_line":418,"actual_model":"independent arithmetic","event":1}
  "C08.E11": {"value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":["Q16"],"given_contract_line":391,"edge_contract_line":419,"actual_model":"independent arithmetic","event":1}
  "C08.E12": {"value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":480,"end_exclusive":492,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":1,"unit":null,"expression_type":"u32"}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":391,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C09.E01": {"value":{"type":"byte_interval","value":{"begin":512,"end_exclusive":524,"length":12},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":392,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C09.E02": {"value":{"type":"u32","value":131095,"unit":null},"stop":null,"source_slots":[],"given_contract_line":392,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C09.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":392,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C09.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":392,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C09.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":392,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C09.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":392,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C09.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":392,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C09.E08": {"value":{"type":"u32","value":134153216,"unit":null},"stop":null,"source_slots":["Q09"],"given_contract_line":392,"edge_contract_line":416,"actual_model":"independent arithmetic","event":1}
  "C09.E09": {"value":{"type":"record","value":{"raw":{"type":"u16","value":1024,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"MSIX","unit":null},"symbol":"PCI_TPH_LOC_MSIX"},"unit":null},"stop":null,"source_slots":["Q10","Q11","Q12","Q13"],"given_contract_line":392,"edge_contract_line":417,"actual_model":"independent arithmetic","event":1}
  "C09.E10": {"value":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"stop":null,"source_slots":["Q14","Q15"],"given_contract_line":392,"edge_contract_line":418,"actual_model":"independent arithmetic","event":1}
  "C09.E11": {"value":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"stop":null,"source_slots":[],"given_contract_line":392,"edge_contract_line":419,"actual_model":"independent arithmetic","event":1}
  "C09.E12": {"value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":392,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C10.E01": {"value":{"type":"byte_interval","value":{"begin":544,"end_exclusive":556,"length":12},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":393,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C10.E02": {"value":{"type":"u32","value":65559,"unit":null},"stop":null,"source_slots":[],"given_contract_line":393,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C10.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":393,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C10.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":393,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C10.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":393,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C10.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":393,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C10.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":393,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C10.E08": {"value":{"type":"u32","value":5572096,"unit":null},"stop":null,"source_slots":["Q09"],"given_contract_line":393,"edge_contract_line":416,"actual_model":"independent arithmetic","event":1}
  "C10.E09": {"value":{"type":"record","value":{"raw":{"type":"u16","value":1536,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"UNNAMED","unit":null},"symbol":null},"unit":null},"stop":null,"source_slots":["Q10","Q11","Q12","Q13"],"given_contract_line":393,"edge_contract_line":417,"actual_model":"independent arithmetic","event":1}
  "C10.E10": {"value":{"type":"u16","value":85,"unit":null,"expression_type":"u32"},"stop":null,"source_slots":["Q14","Q15"],"given_contract_line":393,"edge_contract_line":418,"actual_model":"independent arithmetic","event":1}
  "C10.E11": {"value":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"stop":null,"source_slots":[],"given_contract_line":393,"edge_contract_line":419,"actual_model":"independent arithmetic","event":1}
  "C10.E12": {"value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":85,"unit":null,"expression_type":"u32"}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":393,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C11.E01": {"value":{"type":"byte_interval","value":{"begin":576,"end_exclusive":587,"length":11},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":394,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C11.E02": {"value":{"type":"u32","value":65559,"unit":null},"stop":null,"source_slots":[],"given_contract_line":394,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C11.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":394,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C11.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":394,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C11.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":394,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C11.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":394,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C11.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":394,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C11.E08": {"value":{"type":"u32","value":512,"unit":null},"stop":null,"source_slots":["Q09"],"given_contract_line":394,"edge_contract_line":416,"actual_model":"independent arithmetic","event":1}
  "C11.E09": {"value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null},"stop":null,"source_slots":["Q10","Q11","Q12","Q13"],"given_contract_line":394,"edge_contract_line":417,"actual_model":"independent arithmetic","event":1}
  "C11.E10": {"value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"},"stop":null,"source_slots":["Q14","Q15"],"given_contract_line":394,"edge_contract_line":418,"actual_model":"independent arithmetic","event":1}
  "C11.E11": {"value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":576,"end_exclusive":588,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":["Q16"],"given_contract_line":394,"edge_contract_line":419,"actual_model":"independent arithmetic","event":1}
  "C11.E12": {"value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":576,"end_exclusive":588,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":394,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C12.E01": {"value":{"type":"byte_interval","value":{"begin":608,"end_exclusive":616,"length":8},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":395,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C12.E02": {"value":{"type":"u32","value":65559,"unit":null},"stop":null,"source_slots":[],"given_contract_line":395,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C12.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":395,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C12.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":395,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C12.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":395,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C12.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":395,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C12.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":395,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C12.E08": {"value":{"type":"u32","value":2147485185,"unit":null},"stop":null,"source_slots":["Q09"],"given_contract_line":395,"edge_contract_line":416,"actual_model":"independent arithmetic","event":1}
  "C12.E09": {"value":{"type":"record","value":{"raw":{"type":"u16","value":1536,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"UNNAMED","unit":null},"symbol":null},"unit":null},"stop":null,"source_slots":["Q10","Q11","Q12","Q13"],"given_contract_line":395,"edge_contract_line":417,"actual_model":"independent arithmetic","event":1}
  "C12.E10": {"value":{"type":"u16","value":0,"unit":null,"expression_type":"u32"},"stop":null,"source_slots":["Q14","Q15"],"given_contract_line":395,"edge_contract_line":418,"actual_model":"independent arithmetic","event":1}
  "C12.E11": {"value":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"stop":null,"source_slots":[],"given_contract_line":395,"edge_contract_line":419,"actual_model":"independent arithmetic","event":1}
  "C12.E12": {"value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"UNNAMED","unit":null},"raw":{"type":"u16","value":1536,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":0,"unit":null,"expression_type":"u32"}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":395,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C13.E01": {"value":{"type":"byte_interval","value":{"begin":640,"end_exclusive":652,"length":12},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":396,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C13.E02": {"value":{"type":"u32","value":65559,"unit":null},"stop":null,"source_slots":[],"given_contract_line":396,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C13.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":396,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C13.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":396,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C13.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":396,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C13.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":396,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C13.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":396,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C13.E08": {"value":null,"stop":"VALUE_ABSENT@E08","source_slots":["Q09"],"given_contract_line":396,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C13.E09": {"value":null,"stop":"VALUE_ABSENT@E08","source_slots":[],"given_contract_line":396,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C13.E10": {"value":null,"stop":"VALUE_ABSENT@E08","source_slots":[],"given_contract_line":396,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C13.E11": {"value":null,"stop":"VALUE_ABSENT@E08","source_slots":[],"given_contract_line":396,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C13.E12": {"value":null,"stop":"VALUE_ABSENT@E08","source_slots":[],"given_contract_line":396,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C14.E01": {"value":{"type":"byte_interval","value":{"begin":672,"end_exclusive":679,"length":7},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":397,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C14.E02": {"value":{"type":"u32","value":65559,"unit":null},"stop":null,"source_slots":[],"given_contract_line":397,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C14.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":397,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C14.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":397,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C14.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":397,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C14.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":397,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C14.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":397,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C14.E08": {"value":null,"stop":"LENGTH@E08","source_slots":["Q09"],"given_contract_line":397,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C14.E09": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":397,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C14.E10": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":397,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C14.E11": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":397,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C14.E12": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":397,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C15.E01": {"value":{"type":"byte_interval","value":{"begin":704,"end_exclusive":720,"length":16},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":398,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C15.E02": {"value":{"type":"u32","value":65560,"unit":null},"stop":null,"source_slots":[],"given_contract_line":398,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C15.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":24,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"OTHER","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":398,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C15.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":398,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C15.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":398,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C15.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":398,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C15.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":398,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C15.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":398,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C15.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":398,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C15.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":398,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C15.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":398,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C15.E12": {"value":null,"stop":"FAMILY@E12","source_slots":[],"given_contract_line":398,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C16.E01": {"value":{"type":"byte_interval","value":{"begin":736,"end_exclusive":752,"length":16},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":399,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C16.E02": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":410,"actual_model":"independent arithmetic","event":0}
  "C16.E03": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":411,"actual_model":"independent arithmetic","event":0}
  "C16.E04": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C16.E05": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C16.E06": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C16.E07": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C16.E08": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C16.E09": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C16.E10": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C16.E11": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C16.E12": {"value":null,"stop":"VALUE_ABSENT@E02","source_slots":[],"given_contract_line":399,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C17.E01": {"value":{"type":"byte_interval","value":{"begin":768,"end_exclusive":771,"length":3},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":400,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C17.E02": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":410,"actual_model":"independent arithmetic","event":0}
  "C17.E03": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":411,"actual_model":"independent arithmetic","event":0}
  "C17.E04": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C17.E05": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C17.E06": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C17.E07": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C17.E08": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C17.E09": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C17.E10": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C17.E11": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C17.E12": {"value":null,"stop":"LENGTH@E02","source_slots":[],"given_contract_line":400,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C18.E01": {"value":{"type":"byte_interval","value":{"begin":800,"end_exclusive":804,"length":4},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":401,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C18.E02": {"value":{"type":"u32","value":65559,"unit":null},"stop":null,"source_slots":[],"given_contract_line":401,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C18.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":401,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C18.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":401,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C18.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":401,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C18.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":401,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C18.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":401,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C18.E08": {"value":null,"stop":"LENGTH@E08","source_slots":["Q09"],"given_contract_line":401,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C18.E09": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":401,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C18.E10": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":401,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C18.E11": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":401,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C18.E12": {"value":null,"stop":"LENGTH@E08","source_slots":[],"given_contract_line":401,"edge_contract_line":420,"actual_model":"independent arithmetic","event":0}
  "C19.E01": {"value":{"type":"byte_interval","value":{"begin":832,"end_exclusive":852,"length":20},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":402,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C19.E02": {"value":{"type":"u32","value":872611862,"unit":null},"stop":null,"source_slots":[],"given_contract_line":402,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C19.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":402,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C19.E04": {"value":{"type":"u32","value":4160684575,"unit":null},"stop":null,"source_slots":["Q06"],"given_contract_line":402,"edge_contract_line":412,"actual_model":"independent arithmetic","event":1}
  "C19.E05": {"value":{"type":"u32","value":31,"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":402,"edge_contract_line":413,"actual_model":"independent arithmetic","event":1}
  "C19.E06": {"value":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":31,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"stop":null,"source_slots":["Q07"],"given_contract_line":402,"edge_contract_line":414,"actual_model":"independent arithmetic","event":1}
  "C19.E07": {"value":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":832,"end_exclusive":848,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null},"stop":null,"source_slots":["Q08"],"given_contract_line":402,"edge_contract_line":415,"actual_model":"independent arithmetic","event":1}
  "C19.E08": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":402,"edge_contract_line":416,"actual_model":"independent arithmetic","event":0}
  "C19.E09": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":402,"edge_contract_line":417,"actual_model":"independent arithmetic","event":0}
  "C19.E10": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":402,"edge_contract_line":418,"actual_model":"independent arithmetic","event":0}
  "C19.E11": {"value":null,"stop":"FAMILY@E08","source_slots":[],"given_contract_line":402,"edge_contract_line":419,"actual_model":"independent arithmetic","event":0}
  "C19.E12": {"value":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":32,"unit":"substates"},"k":{"type":"unsigned integer","value":31,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":832,"end_exclusive":848,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":402,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
  "C20.E01": {"value":{"type":"byte_interval","value":{"begin":864,"end_exclusive":884,"length":20},"unit":"bytes"},"stop":null,"source_slots":["O01"],"given_contract_line":403,"edge_contract_line":409,"actual_model":"independent arithmetic","event":1}
  "C20.E02": {"value":{"type":"u32","value":872611863,"unit":null},"stop":null,"source_slots":[],"given_contract_line":403,"edge_contract_line":410,"actual_model":"independent arithmetic","event":1}
  "C20.E03": {"value":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"stop":null,"source_slots":["Q01","Q02","Q03","Q04","Q05"],"given_contract_line":403,"edge_contract_line":411,"actual_model":"independent arithmetic","event":1}
  "C20.E04": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":403,"edge_contract_line":412,"actual_model":"independent arithmetic","event":0}
  "C20.E05": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":403,"edge_contract_line":413,"actual_model":"independent arithmetic","event":0}
  "C20.E06": {"value":null,"stop":"FAMILY@E04","source_slots":[],"given_contract_line":403,"edge_contract_line":414,"actual_model":"independent arithmetic","event":0}
  "C20.E07": {"value":null,"stop":"FAMILY@E07","source_slots":[],"given_contract_line":403,"edge_contract_line":415,"actual_model":"independent arithmetic","event":0}
  "C20.E08": {"value":{"type":"u32","value":4160684575,"unit":null},"stop":null,"source_slots":["Q09"],"given_contract_line":403,"edge_contract_line":416,"actual_model":"independent arithmetic","event":1}
  "C20.E09": {"value":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null},"stop":null,"source_slots":["Q10","Q11","Q12","Q13"],"given_contract_line":403,"edge_contract_line":417,"actual_model":"independent arithmetic","event":1}
  "C20.E10": {"value":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"stop":null,"source_slots":["Q14","Q15"],"given_contract_line":403,"edge_contract_line":418,"actual_model":"independent arithmetic","event":1}
  "C20.E11": {"value":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"stop":null,"source_slots":["Q16"],"given_contract_line":403,"edge_contract_line":419,"actual_model":"independent arithmetic","event":1}
  "C20.E12": {"value":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"stop":null,"source_slots":[],"given_contract_line":403,"edge_contract_line":420,"actual_model":"independent arithmetic","event":1}
~~~

## 签前四案

~~~yaml
sample:
  "counts": [96,50,46,50]
  "graph_versions": {"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/facts-and-boundaries.yaml","version":"第259批作者定稿","blob":"0c48fcf23ad7","five":[199484,1443,0,0,"41ec36f6959d"],"actual_physical_lines":[1185,1443]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-dpa-tph-fields-259/kernel-pcie-dpa-tph-fields-paths.dot","version":"第259批作者定稿","blob":"800be8cddfab","five":[246839,1427,0,0,"0ca4668c7a43"],"actual_physical_lines":[1168,1426]}}
  "cells": {"C03.E01":{"A":{"key":"/cells/C03/E01","payload":{"lines":[1211,1211],"byte_range":[43932,44599],"five":[667,0,0,0,"0b4d7acc647b"]},"full_line":{"lines":[1211,1211],"byte_range":[43923,44600],"five":[677,1,0,0,"43dde394a1e2"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":320,"end_exclusive":335,"length":15},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C03_E01.sample","payload":{"lines":[1194,1194],"byte_range":[48061,48869],"five":[808,0,0,0,"145e7579df02"]},"full_line":{"lines":[1194,1194],"byte_range":[48012,48872],"five":[860,1,0,0,"e5586d1e967e"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":320,"end_exclusive":335,"length":15},"unit":"bytes"},"first_stop":null,"events":1}},"C03.E02":{"A":{"key":"/cells/C03/E02","payload":{"lines":[1212,1212],"byte_range":[44609,45181],"five":[572,0,0,0,"ed165a81ad37"]},"full_line":{"lines":[1212,1212],"byte_range":[44600,45182],"five":[582,1,0,0,"ba59f0251fb2"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":65558,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E02.sample","payload":{"lines":[1195,1195],"byte_range":[48922,49614],"five":[692,0,0,0,"51832c6ff079"]},"full_line":{"lines":[1195,1195],"byte_range":[48872,49617],"five":[745,1,0,0,"fb8d66a0a23c"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":65558,"unit":null},"first_stop":null,"events":1}},"C03.E03":{"A":{"key":"/cells/C03/E03","payload":{"lines":[1213,1213],"byte_range":[45191,46298],"five":[1107,0,0,0,"542c922e9aa8"]},"full_line":{"lines":[1213,1213],"byte_range":[45182,46299],"five":[1117,1,0,0,"2d33a4b70247"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E03.sample","payload":{"lines":[1196,1196],"byte_range":[49671,51010],"five":[1339,0,0,0,"1bb37299fdc4"]},"full_line":{"lines":[1196,1196],"byte_range":[49617,51013],"five":[1396,1,0,0,"9f27665b178a"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":22,"unit":null},"version":{"type":"u8","value":1,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"DPA","unit":null}},"unit":null},"first_stop":null,"events":1}},"C03.E04":{"A":{"key":"/cells/C03/E04","payload":{"lines":[1214,1214],"byte_range":[46308,47174],"five":[866,0,0,0,"ff3ba433d611"]},"full_line":{"lines":[1214,1214],"byte_range":[46299,47175],"five":[876,1,0,0,"2743214a2811"]},"direction":["identity","dpa_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4261412879,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E04.sample","payload":{"lines":[1197,1197],"byte_range":[51069,52119],"five":[1050,0,0,0,"ba78c97693ff"]},"full_line":{"lines":[1197,1197],"byte_range":[51013,52122],"five":[1109,1,0,0,"5814d620ee47"]},"direction":["identity","dpa_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4261412879,"unit":null},"first_stop":null,"events":1}},"C03.E05":{"A":{"key":"/cells/C03/E05","payload":{"lines":[1215,1215],"byte_range":[47184,47743],"five":[559,0,0,0,"479843cf52b1"]},"full_line":{"lines":[1215,1215],"byte_range":[47175,47744],"five":[569,1,0,0,"609bdafee6a1"]},"direction":["dpa_word","minus_one"],"status":"RESULT","type":"u32","output":{"type":"u32","value":15,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E05.sample","payload":{"lines":[1198,1198],"byte_range":[52179,52848],"five":[669,0,0,0,"4b8999c60edd"]},"full_line":{"lines":[1198,1198],"byte_range":[52122,52851],"five":[729,1,0,0,"dd4168c4f6f4"]},"direction":["dpa_word","minus_one"],"status":"RESULT","type":"u32","output":{"type":"u32","value":15,"unit":null},"first_stop":null,"events":1}},"C03.E06":{"A":{"key":"/cells/C03/E06","payload":{"lines":[1216,1216],"byte_range":[47753,48607],"five":[854,0,0,0,"bdc3c622a35f"]},"full_line":{"lines":[1216,1216],"byte_range":[47744,48608],"five":[864,1,0,0,"4de95f75078b"]},"direction":["minus_one","substates"],"status":"RESULT","type":"record","output":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E06.sample","payload":{"lines":[1199,1199],"byte_range":[52909,53937],"five":[1028,0,0,0,"ffb95b2370a5"]},"full_line":{"lines":[1199,1199],"byte_range":[52851,53940],"five":[1089,1,0,0,"1a117d298f50"]},"direction":["minus_one","substates"],"status":"RESULT","type":"record","output":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"first_stop":null,"events":1}},"C03.E07":{"A":{"key":"/cells/C03/E07","payload":{"lines":[1217,1217],"byte_range":[48617,49557],"five":[940,0,0,0,"6b610de789a4"]},"full_line":{"lines":[1217,1217],"byte_range":[48608,49558],"five":[950,1,0,0,"66cdafe59bc1"]},"direction":["identity","dpa_prefix"],"status":"RESULT","type":"record","output":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E07.sample","payload":{"lines":[1200,1200],"byte_range":[53998,55128],"five":[1130,0,0,0,"5e76b8a02c65"]},"full_line":{"lines":[1200,1200],"byte_range":[53940,55131],"five":[1191,1,0,0,"e8b034735e18"]},"direction":["identity","dpa_prefix"],"status":"RESULT","type":"record","output":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null},"first_stop":null,"events":1}},"C03.E08":{"A":{"key":"/cells/C03/E08","payload":{"lines":[1218,1218],"byte_range":[49567,50167],"five":[600,0,0,0,"eea1349d78be"]},"full_line":{"lines":[1218,1218],"byte_range":[49558,50168],"five":[610,1,0,0,"5078b4489357"]},"direction":["identity","tph_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":0},"B":{"key":"edge:C03_E08.sample","payload":{"lines":[1201,1201],"byte_range":[55187,55911],"five":[724,0,0,0,"335a031b1f8f"]},"full_line":{"lines":[1201,1201],"byte_range":[55131,55914],"five":[783,1,0,0,"f25a2eb84b54"]},"direction":["identity","tph_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":[]},"events":0}},"C03.E09":{"A":{"key":"/cells/C03/E09","payload":{"lines":[1219,1219],"byte_range":[50177,50732],"five":[555,0,0,0,"ba22333b5dd8"]},"full_line":{"lines":[1219,1219],"byte_range":[50168,50733],"five":[565,1,0,0,"7aa9267595f4"]},"direction":["tph_word","location"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":0},"B":{"key":"edge:C03_E09.sample","payload":{"lines":[1202,1202],"byte_range":[55970,56641],"five":[671,0,0,0,"15b2b993d899"]},"full_line":{"lines":[1202,1202],"byte_range":[55914,56644],"five":[730,1,0,0,"3054e144aeb2"]},"direction":["tph_word","location"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09"]},"events":0}},"C03.E10":{"A":{"key":"/cells/C03/E10","payload":{"lines":[1220,1220],"byte_range":[50742,51269],"five":[527,0,0,0,"d9375409a82d"]},"full_line":{"lines":[1220,1220],"byte_range":[50733,51270],"five":[537,1,0,0,"4a30ead97491"]},"direction":["tph_word","st_raw"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":0},"B":{"key":"edge:C03_E10.sample","payload":{"lines":[1203,1203],"byte_range":[56698,57333],"five":[635,0,0,0,"e4b389bc95a0"]},"full_line":{"lines":[1203,1203],"byte_range":[56644,57336],"five":[692,1,0,0,"a1e40532b7c7"]},"direction":["tph_word","st_raw"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E10"]},"events":0}},"C03.E11":{"A":{"key":"/cells/C03/E11","payload":{"lines":[1221,1221],"byte_range":[51279,51878],"five":[599,0,0,0,"033a9022210c"]},"full_line":{"lines":[1221,1221],"byte_range":[51270,51879],"five":[609,1,0,0,"52652c9ead6b"]},"direction":["location","placement"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":0},"B":{"key":"edge:C03_E11.sample","payload":{"lines":[1204,1204],"byte_range":[57393,58114],"five":[721,0,0,0,"dbaa8cb1a6ee"]},"full_line":{"lines":[1204,1204],"byte_range":[57336,58117],"five":[781,1,0,0,"c68f578c5a09"]},"direction":["location","placement"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E08","root_node":"tph_word","detail":{"expected":"TPH","observed":"DPA"},"via":["E09","E11"]},"events":0}},"C03.E12":{"A":{"key":"/cells/C03/E12","payload":{"lines":[1222,1222],"byte_range":[51888,53091],"five":[1203,0,0,0,"8a44f628d72b"]},"full_line":{"lines":[1222,1222],"byte_range":[51879,53092],"five":[1213,1,0,0,"d92aba4d0c36"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C03_E12.sample","payload":{"lines":[1205,1205],"byte_range":[58176,59625],"five":[1449,0,0,0,"224c22b7c189"]},"full_line":{"lines":[1205,1205],"byte_range":[58117,59628],"five":[1511,1,0,0,"0ca77db00d65"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"DPA","substates":{"type":"record","value":{"count":{"type":"unsigned integer","value":16,"unit":"substates"},"k":{"type":"unsigned integer","value":15,"unit":"index"},"within":{"type":"bool","value":true,"unit":null}},"unit":null},"dpa_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":320,"end_exclusive":336,"length":16},"unit":"bytes"},"complete":{"type":"bool","value":false,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1}},"C09.E01":{"A":{"key":"/cells/C09/E01","payload":{"lines":[1289,1289],"byte_range":[97635,98302],"five":[667,0,0,0,"ba832e62c0d4"]},"full_line":{"lines":[1289,1289],"byte_range":[97626,98303],"five":[677,1,0,0,"18a0ce8e63c0"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":512,"end_exclusive":524,"length":12},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C09_E01.sample","payload":{"lines":[1272,1272],"byte_range":[116614,117422],"five":[808,0,0,0,"947d5e142698"]},"full_line":{"lines":[1272,1272],"byte_range":[116565,117425],"five":[860,1,0,0,"d5bce9068a5a"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":512,"end_exclusive":524,"length":12},"unit":"bytes"},"first_stop":null,"events":1}},"C09.E02":{"A":{"key":"/cells/C09/E02","payload":{"lines":[1290,1290],"byte_range":[98312,98886],"five":[574,0,0,0,"28e6b8edf744"]},"full_line":{"lines":[1290,1290],"byte_range":[98303,98887],"five":[584,1,0,0,"cb9ec8334d13"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":131095,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E02.sample","payload":{"lines":[1273,1273],"byte_range":[117475,118169],"five":[694,0,0,0,"bca0553b1fbf"]},"full_line":{"lines":[1273,1273],"byte_range":[117425,118172],"five":[747,1,0,0,"1d8d862f4441"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":131095,"unit":null},"first_stop":null,"events":1}},"C09.E03":{"A":{"key":"/cells/C09/E03","payload":{"lines":[1291,1291],"byte_range":[98896,100003],"five":[1107,0,0,0,"b95001be8ef2"]},"full_line":{"lines":[1291,1291],"byte_range":[98887,100004],"five":[1117,1,0,0,"e696aa2d32d0"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E03.sample","payload":{"lines":[1274,1274],"byte_range":[118226,119565],"five":[1339,0,0,0,"e7bb720913f3"]},"full_line":{"lines":[1274,1274],"byte_range":[118172,119568],"five":[1396,1,0,0,"022342ca1825"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":2,"unit":null},"next":{"type":"u16","value":0,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1}},"C09.E04":{"A":{"key":"/cells/C09/E04","payload":{"lines":[1292,1292],"byte_range":[100013,100613],"five":[600,0,0,0,"c239f3365a5f"]},"full_line":{"lines":[1292,1292],"byte_range":[100004,100614],"five":[610,1,0,0,"77bea49e95e6"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C09_E04.sample","payload":{"lines":[1275,1275],"byte_range":[119624,120348],"five":[724,0,0,0,"8a800dc2ca72"]},"full_line":{"lines":[1275,1275],"byte_range":[119568,120351],"five":[783,1,0,0,"3a6080a4e353"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C09.E05":{"A":{"key":"/cells/C09/E05","payload":{"lines":[1293,1293],"byte_range":[100623,101144],"five":[521,0,0,0,"c5f0c8e0f01b"]},"full_line":{"lines":[1293,1293],"byte_range":[100614,101145],"five":[531,1,0,0,"e10f75eb0b15"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0},"B":{"key":"edge:C09_E05.sample","payload":{"lines":[1276,1276],"byte_range":[120408,121033],"five":[625,0,0,0,"1a3db1e91c54"]},"full_line":{"lines":[1276,1276],"byte_range":[120351,121036],"five":[685,1,0,0,"8a5e03a7693e"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0}},"C09.E06":{"A":{"key":"/cells/C09/E06","payload":{"lines":[1294,1294],"byte_range":[101154,101727],"five":[573,0,0,0,"f0ff4e5db2ba"]},"full_line":{"lines":[1294,1294],"byte_range":[101145,101728],"five":[583,1,0,0,"ba34563a2b47"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0},"B":{"key":"edge:C09_E06.sample","payload":{"lines":[1277,1277],"byte_range":[121094,121785],"five":[691,0,0,0,"13ac2316e8ca"]},"full_line":{"lines":[1277,1277],"byte_range":[121036,121788],"five":[752,1,0,0,"e0282ef8fbe8"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0}},"C09.E07":{"A":{"key":"/cells/C09/E07","payload":{"lines":[1295,1295],"byte_range":[101737,102339],"five":[602,0,0,0,"18da40c867e3"]},"full_line":{"lines":[1295,1295],"byte_range":[101728,102340],"five":[612,1,0,0,"d98070fb59ef"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C09_E07.sample","payload":{"lines":[1278,1278],"byte_range":[121846,122568],"five":[722,0,0,0,"7ec4de55965d"]},"full_line":{"lines":[1278,1278],"byte_range":[121788,122571],"five":[783,1,0,0,"9a691f1ecd49"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C09.E08":{"A":{"key":"/cells/C09/E08","payload":{"lines":[1296,1296],"byte_range":[102349,103213],"five":[864,0,0,0,"7721c69a7161"]},"full_line":{"lines":[1296,1296],"byte_range":[102340,103214],"five":[874,1,0,0,"8cd7a25bb52d"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":134153216,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E08.sample","payload":{"lines":[1279,1279],"byte_range":[122627,123675],"five":[1048,0,0,0,"af5f7c1818cf"]},"full_line":{"lines":[1279,1279],"byte_range":[122571,123678],"five":[1107,1,0,0,"fb87f9169624"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":134153216,"unit":null},"first_stop":null,"events":1}},"C09.E09":{"A":{"key":"/cells/C09/E09","payload":{"lines":[1297,1297],"byte_range":[103223,104160],"five":[937,0,0,0,"6bfb70729a81"]},"full_line":{"lines":[1297,1297],"byte_range":[103214,104161],"five":[947,1,0,0,"b69bcd7356cb"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":1024,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"MSIX","unit":null},"symbol":"PCI_TPH_LOC_MSIX"},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E09.sample","payload":{"lines":[1280,1280],"byte_range":[123734,124859],"five":[1125,0,0,0,"8f622774b370"]},"full_line":{"lines":[1280,1280],"byte_range":[123678,124862],"five":[1184,1,0,0,"35373c626e83"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":1024,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"MSIX","unit":null},"symbol":"PCI_TPH_LOC_MSIX"},"unit":null},"first_stop":null,"events":1}},"C09.E10":{"A":{"key":"/cells/C09/E10","payload":{"lines":[1298,1298],"byte_range":[104170,104820],"five":[650,0,0,0,"c9c02db4ade4"]},"full_line":{"lines":[1298,1298],"byte_range":[104161,104821],"five":[660,1,0,0,"8bc325f669d3"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1},"B":{"key":"edge:C09_E10.sample","payload":{"lines":[1281,1281],"byte_range":[124916,125696],"five":[780,0,0,0,"2dcfca8b6af9"]},"full_line":{"lines":[1281,1281],"byte_range":[124862,125699],"five":[837,1,0,0,"b60729bd915c"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1}},"C09.E11":{"A":{"key":"/cells/C09/E11","payload":{"lines":[1299,1299],"byte_range":[104830,105525],"five":[695,0,0,0,"b018466f70f0"]},"full_line":{"lines":[1299,1299],"byte_range":[104821,105526],"five":[705,1,0,0,"ff419a5f470b"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E11.sample","payload":{"lines":[1282,1282],"byte_range":[125756,126589],"five":[833,0,0,0,"2c54b360426f"]},"full_line":{"lines":[1282,1282],"byte_range":[125699,126592],"five":[893,1,0,0,"af622f027cd9"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"first_stop":null,"events":1}},"C09.E12":{"A":{"key":"/cells/C09/E12","payload":{"lines":[1300,1300],"byte_range":[105535,106552],"five":[1017,0,0,0,"c962cdbc7ec1"]},"full_line":{"lines":[1300,1300],"byte_range":[105526,106553],"five":[1027,1,0,0,"0acddfaa09fc"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C09_E12.sample","payload":{"lines":[1283,1283],"byte_range":[126651,127880],"five":[1229,0,0,0,"658d09a9b2f1"]},"full_line":{"lines":[1283,1283],"byte_range":[126592,127883],"five":[1291,1,0,0,"d914d2100bbc"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"MSIX_EXTERNAL","unit":null},"raw":{"type":"u16","value":1024,"unit":null},"cap_prefix":null},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1}},"C16.E01":{"A":{"key":"/cells/C16/E01","payload":{"lines":[1380,1380],"byte_range":[157886,158553],"five":[667,0,0,0,"5b9a40e9ea5f"]},"full_line":{"lines":[1380,1380],"byte_range":[157877,158554],"five":[677,1,0,0,"de1327c70ef3"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":736,"end_exclusive":752,"length":16},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C16_E01.sample","payload":{"lines":[1363,1363],"byte_range":[193660,194468],"five":[808,0,0,0,"88fdd2b10e58"]},"full_line":{"lines":[1363,1363],"byte_range":[193611,194471],"five":[860,1,0,0,"958ee963731d"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":736,"end_exclusive":752,"length":16},"unit":"bytes"},"first_stop":null,"events":1}},"C16.E02":{"A":{"key":"/cells/C16/E02","payload":{"lines":[1381,1381],"byte_range":[158563,159193],"five":[630,0,0,0,"a0ad9c056c0f"]},"full_line":{"lines":[1381,1381],"byte_range":[158554,159194],"five":[640,1,0,0,"107786189459"]},"direction":["view","header"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":[]},"events":0},"B":{"key":"edge:C16_E02.sample","payload":{"lines":[1364,1364],"byte_range":[194521,195279],"five":[758,0,0,0,"f12c166b88a8"]},"full_line":{"lines":[1364,1364],"byte_range":[194471,195282],"five":[811,1,0,0,"8a1735381804"]},"direction":["view","header"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":[]},"events":0}},"C16.E03":{"A":{"key":"/cells/C16/E03","payload":{"lines":[1382,1382],"byte_range":[159203,159791],"five":[588,0,0,0,"d6d0c0dd6fab"]},"full_line":{"lines":[1382,1382],"byte_range":[159194,159792],"five":[598,1,0,0,"e257c1465834"]},"direction":["header","identity"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03"]},"events":0},"B":{"key":"edge:C16_E03.sample","payload":{"lines":[1365,1365],"byte_range":[195336,196046],"five":[710,0,0,0,"fb5ee0d1dfcc"]},"full_line":{"lines":[1365,1365],"byte_range":[195282,196049],"five":[767,1,0,0,"2ef8408ef446"]},"direction":["header","identity"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03"]},"events":0}},"C16.E04":{"A":{"key":"/cells/C16/E04","payload":{"lines":[1383,1383],"byte_range":[159801,160429],"five":[628,0,0,0,"d5d46578017f"]},"full_line":{"lines":[1383,1383],"byte_range":[159792,160430],"five":[638,1,0,0,"9e22be7eb308"]},"direction":["identity","dpa_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04"]},"events":0},"B":{"key":"edge:C16_E04.sample","payload":{"lines":[1366,1366],"byte_range":[196105,196861],"five":[756,0,0,0,"2d1b86318c37"]},"full_line":{"lines":[1366,1366],"byte_range":[196049,196864],"five":[815,1,0,0,"f2451bcb6062"]},"direction":["identity","dpa_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04"]},"events":0}},"C16.E05":{"A":{"key":"/cells/C16/E05","payload":{"lines":[1384,1384],"byte_range":[160439,160997],"five":[558,0,0,0,"8febd2782265"]},"full_line":{"lines":[1384,1384],"byte_range":[160430,160998],"five":[568,1,0,0,"48a39b8fde93"]},"direction":["dpa_word","minus_one"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05"]},"events":0},"B":{"key":"edge:C16_E05.sample","payload":{"lines":[1367,1367],"byte_range":[196921,197589],"five":[668,0,0,0,"8a1ae0e30659"]},"full_line":{"lines":[1367,1367],"byte_range":[196864,197592],"five":[728,1,0,0,"bf7ae777f085"]},"direction":["dpa_word","minus_one"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05"]},"events":0}},"C16.E06":{"A":{"key":"/cells/C16/E06","payload":{"lines":[1385,1385],"byte_range":[161007,161617],"five":[610,0,0,0,"a8ac9e870d1c"]},"full_line":{"lines":[1385,1385],"byte_range":[160998,161618],"five":[620,1,0,0,"6b1c422e7259"]},"direction":["minus_one","substates"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05","E06"]},"events":0},"B":{"key":"edge:C16_E06.sample","payload":{"lines":[1368,1368],"byte_range":[197650,198384],"five":[734,0,0,0,"f43e5924eac1"]},"full_line":{"lines":[1368,1368],"byte_range":[197592,198387],"five":[795,1,0,0,"992ef1f6b9bb"]},"direction":["minus_one","substates"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E04","E05","E06"]},"events":0}},"C16.E07":{"A":{"key":"/cells/C16/E07","payload":{"lines":[1386,1386],"byte_range":[161627,162255],"five":[628,0,0,0,"540838c984e9"]},"full_line":{"lines":[1386,1386],"byte_range":[161618,162256],"five":[638,1,0,0,"345887069f57"]},"direction":["identity","dpa_prefix"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E07"]},"events":0},"B":{"key":"edge:C16_E07.sample","payload":{"lines":[1369,1369],"byte_range":[198445,199197],"five":[752,0,0,0,"405dc2d59429"]},"full_line":{"lines":[1369,1369],"byte_range":[198387,199200],"five":[813,1,0,0,"3b33afa21a87"]},"direction":["identity","dpa_prefix"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E07"]},"events":0}},"C16.E08":{"A":{"key":"/cells/C16/E08","payload":{"lines":[1387,1387],"byte_range":[162265,162893],"five":[628,0,0,0,"f984a5559e30"]},"full_line":{"lines":[1387,1387],"byte_range":[162256,162894],"five":[638,1,0,0,"f918194a6f81"]},"direction":["identity","tph_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08"]},"events":0},"B":{"key":"edge:C16_E08.sample","payload":{"lines":[1370,1370],"byte_range":[199256,200012],"five":[756,0,0,0,"561ead926510"]},"full_line":{"lines":[1370,1370],"byte_range":[199200,200015],"five":[815,1,0,0,"66e900a548b7"]},"direction":["identity","tph_word"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08"]},"events":0}},"C16.E09":{"A":{"key":"/cells/C16/E09","payload":{"lines":[1388,1388],"byte_range":[162903,163495],"five":[592,0,0,0,"7e49bc006105"]},"full_line":{"lines":[1388,1388],"byte_range":[162894,163496],"five":[602,1,0,0,"611b162f2281"]},"direction":["tph_word","location"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09"]},"events":0},"B":{"key":"edge:C16_E09.sample","payload":{"lines":[1371,1371],"byte_range":[200071,200785],"five":[714,0,0,0,"b02a9a505b9e"]},"full_line":{"lines":[1371,1371],"byte_range":[200015,200788],"five":[773,1,0,0,"031257324f08"]},"direction":["tph_word","location"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09"]},"events":0}},"C16.E10":{"A":{"key":"/cells/C16/E10","payload":{"lines":[1389,1389],"byte_range":[163505,164069],"five":[564,0,0,0,"b46fca9b208b"]},"full_line":{"lines":[1389,1389],"byte_range":[163496,164070],"five":[574,1,0,0,"dc7cbf2ec27e"]},"direction":["tph_word","st_raw"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E10"]},"events":0},"B":{"key":"edge:C16_E10.sample","payload":{"lines":[1372,1372],"byte_range":[200842,201520],"five":[678,0,0,0,"6e8b3a56c5d3"]},"full_line":{"lines":[1372,1372],"byte_range":[200788,201523],"five":[735,1,0,0,"4fab37366f47"]},"direction":["tph_word","st_raw"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E10"]},"events":0}},"C16.E11":{"A":{"key":"/cells/C16/E11","payload":{"lines":[1390,1390],"byte_range":[164079,164715],"five":[636,0,0,0,"e464a681c69d"]},"full_line":{"lines":[1390,1390],"byte_range":[164070,164716],"five":[646,1,0,0,"dcf6eee94646"]},"direction":["location","placement"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09","E11"]},"events":0},"B":{"key":"edge:C16_E11.sample","payload":{"lines":[1373,1373],"byte_range":[201580,202344],"five":[764,0,0,0,"a47321c92456"]},"full_line":{"lines":[1373,1373],"byte_range":[201523,202347],"five":[824,1,0,0,"e6ca76270ac6"]},"direction":["location","placement"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E08","E09","E11"]},"events":0}},"C16.E12":{"A":{"key":"/cells/C16/E12","payload":{"lines":[1391,1391],"byte_range":[164725,165335],"five":[610,0,0,0,"9249453acb38"]},"full_line":{"lines":[1391,1391],"byte_range":[164716,165336],"five":[620,1,0,0,"43cc3ef98113"]},"direction":["identity","observation"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E12"]},"events":0},"B":{"key":"edge:C16_E12.sample","payload":{"lines":[1374,1374],"byte_range":[202406,203140],"five":[734,0,0,0,"eb4c0a509a32"]},"full_line":{"lines":[1374,1374],"byte_range":[202347,203143],"five":[796,1,0,0,"9f697ca4e9dc"]},"direction":["identity","observation"],"status":"VALUE_ABSENT","type":null,"output":null,"first_stop":{"reason":"VALUE_ABSENT","root":"E02","root_node":"header","detail":{"slot":"H","address":736,"width":4,"visible":[736,752]},"via":["E03","E12"]},"events":0}},"C20.E01":{"A":{"key":"/cells/C20/E01","payload":{"lines":[1432,1432],"byte_range":[189990,190657],"five":[667,0,0,0,"1cc3a6534640"]},"full_line":{"lines":[1432,1432],"byte_range":[189981,190658],"five":[677,1,0,0,"10877b7d7e75"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":864,"end_exclusive":884,"length":20},"unit":"bytes"},"first_stop":null,"events":1},"B":{"key":"edge:C20_E01.sample","payload":{"lines":[1415,1415],"byte_range":[234872,235680],"five":[808,0,0,0,"0b907a7e3ec7"]},"full_line":{"lines":[1415,1415],"byte_range":[234823,235683],"five":[860,1,0,0,"de9d9923a3f6"]},"direction":["given","view"],"status":"RESULT","type":"byte_interval","output":{"type":"byte_interval","value":{"begin":864,"end_exclusive":884,"length":20},"unit":"bytes"},"first_stop":null,"events":1}},"C20.E02":{"A":{"key":"/cells/C20/E02","payload":{"lines":[1433,1433],"byte_range":[190667,191247],"five":[580,0,0,0,"b830c2d411c1"]},"full_line":{"lines":[1433,1433],"byte_range":[190658,191248],"five":[590,1,0,0,"ef2936b9c1bb"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":872611863,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E02.sample","payload":{"lines":[1416,1416],"byte_range":[235733,236433],"five":[700,0,0,0,"bab0e94ae4ac"]},"full_line":{"lines":[1416,1416],"byte_range":[235683,236436],"five":[753,1,0,0,"f16a6a1600d7"]},"direction":["view","header"],"status":"RESULT","type":"u32","output":{"type":"u32","value":872611863,"unit":null},"first_stop":null,"events":1}},"C20.E03":{"A":{"key":"/cells/C20/E03","payload":{"lines":[1434,1434],"byte_range":[191257,192366],"five":[1109,0,0,0,"4d93dd0b7c10"]},"full_line":{"lines":[1434,1434],"byte_range":[191248,192367],"five":[1119,1,0,0,"a66dcaf805d3"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E03.sample","payload":{"lines":[1417,1417],"byte_range":[236490,237831],"five":[1341,0,0,0,"30c4ef1825c2"]},"full_line":{"lines":[1417,1417],"byte_range":[236436,237834],"five":[1398,1,0,0,"fd63a01e97ca"]},"direction":["header","identity"],"status":"RESULT","type":"record","output":{"type":"record","value":{"id":{"type":"u16","value":23,"unit":null},"version":{"type":"u8","value":3,"unit":null},"next":{"type":"u16","value":832,"unit":"bytes"},"expression_types":{"id":"u32","version":"u32","next":"u32"},"family":{"type":"enum","value":"TPH","unit":null}},"unit":null},"first_stop":null,"events":1}},"C20.E04":{"A":{"key":"/cells/C20/E04","payload":{"lines":[1435,1435],"byte_range":[192376,192976],"five":[600,0,0,0,"3be2e294ce55"]},"full_line":{"lines":[1435,1435],"byte_range":[192367,192977],"five":[610,1,0,0,"a351b2cf60bc"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C20_E04.sample","payload":{"lines":[1418,1418],"byte_range":[237890,238614],"five":[724,0,0,0,"9d39a2f67508"]},"full_line":{"lines":[1418,1418],"byte_range":[237834,238617],"five":[783,1,0,0,"ef1e7c6c6a23"]},"direction":["identity","dpa_word"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C20.E05":{"A":{"key":"/cells/C20/E05","payload":{"lines":[1436,1436],"byte_range":[192986,193507],"five":[521,0,0,0,"12d10149f680"]},"full_line":{"lines":[1436,1436],"byte_range":[192977,193508],"five":[531,1,0,0,"3974f28f2eae"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0},"B":{"key":"edge:C20_E05.sample","payload":{"lines":[1419,1419],"byte_range":[238674,239299],"five":[625,0,0,0,"e833b0777529"]},"full_line":{"lines":[1419,1419],"byte_range":[238617,239302],"five":[685,1,0,0,"e47efe9a9244"]},"direction":["dpa_word","minus_one"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05"]},"events":0}},"C20.E06":{"A":{"key":"/cells/C20/E06","payload":{"lines":[1437,1437],"byte_range":[193517,194090],"five":[573,0,0,0,"e72bf4b545ed"]},"full_line":{"lines":[1437,1437],"byte_range":[193508,194091],"five":[583,1,0,0,"92dbff1ef722"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0},"B":{"key":"edge:C20_E06.sample","payload":{"lines":[1420,1420],"byte_range":[239360,240051],"five":[691,0,0,0,"db8d441a81e1"]},"full_line":{"lines":[1420,1420],"byte_range":[239302,240054],"five":[752,1,0,0,"0db1f38cdf14"]},"direction":["minus_one","substates"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E04","root_node":"dpa_word","detail":{"expected":"DPA","observed":"TPH"},"via":["E05","E06"]},"events":0}},"C20.E07":{"A":{"key":"/cells/C20/E07","payload":{"lines":[1438,1438],"byte_range":[194100,194702],"five":[602,0,0,0,"e585451986d5"]},"full_line":{"lines":[1438,1438],"byte_range":[194091,194703],"five":[612,1,0,0,"d6f2c576a03b"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0},"B":{"key":"edge:C20_E07.sample","payload":{"lines":[1421,1421],"byte_range":[240112,240834],"five":[722,0,0,0,"da471b8bd835"]},"full_line":{"lines":[1421,1421],"byte_range":[240054,240837],"five":[783,1,0,0,"df94ab2652b8"]},"direction":["identity","dpa_prefix"],"status":"FAMILY","type":null,"output":null,"first_stop":{"reason":"FAMILY","root":"E07","root_node":"dpa_prefix","detail":{"expected":"DPA","observed":"TPH"},"via":[]},"events":0}},"C20.E08":{"A":{"key":"/cells/C20/E08","payload":{"lines":[1439,1439],"byte_range":[194712,195578],"five":[866,0,0,0,"9fa21c1106f7"]},"full_line":{"lines":[1439,1439],"byte_range":[194703,195579],"five":[876,1,0,0,"551bd6345570"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4160684575,"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E08.sample","payload":{"lines":[1422,1422],"byte_range":[240893,241943],"five":[1050,0,0,0,"dbcdd331004f"]},"full_line":{"lines":[1422,1422],"byte_range":[240837,241946],"five":[1109,1,0,0,"27c56bae21b3"]},"direction":["identity","tph_word"],"status":"RESULT","type":"u32","output":{"type":"u32","value":4160684575,"unit":null},"first_stop":null,"events":1}},"C20.E09":{"A":{"key":"/cells/C20/E09","payload":{"lines":[1440,1440],"byte_range":[195588,196522],"five":[934,0,0,0,"609e9869a7f9"]},"full_line":{"lines":[1440,1440],"byte_range":[195579,196523],"five":[944,1,0,0,"8b9b806b4309"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E09.sample","payload":{"lines":[1423,1423],"byte_range":[242002,243124],"five":[1122,0,0,0,"0cb55a3c9c1b"]},"full_line":{"lines":[1423,1423],"byte_range":[241946,243127],"five":[1181,1,0,0,"39a24cfbe135"]},"direction":["tph_word","location"],"status":"RESULT","type":"record","output":{"type":"record","value":{"raw":{"type":"u16","value":512,"unit":null},"expression_type":"u32","label":{"type":"enum","value":"CAP","unit":null},"symbol":"PCI_TPH_LOC_CAP"},"unit":null},"first_stop":null,"events":1}},"C20.E10":{"A":{"key":"/cells/C20/E10","payload":{"lines":[1441,1441],"byte_range":[196532,197182],"five":[650,0,0,0,"236afde0fb48"]},"full_line":{"lines":[1441,1441],"byte_range":[196523,197183],"five":[660,1,0,0,"2b1e050b0949"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1},"B":{"key":"edge:C20_E10.sample","payload":{"lines":[1424,1424],"byte_range":[243181,243961],"five":[780,0,0,0,"c6445d336dad"]},"full_line":{"lines":[1424,1424],"byte_range":[243127,243964],"five":[837,1,0,0,"61db7ea8762f"]},"direction":["tph_word","st_raw"],"status":"RESULT","type":"u16","output":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"},"first_stop":null,"events":1}},"C20.E11":{"A":{"key":"/cells/C20/E11","payload":{"lines":[1442,1442],"byte_range":[197192,198277],"five":[1085,0,0,0,"83256d218e41"]},"full_line":{"lines":[1442,1442],"byte_range":[197183,198278],"five":[1095,1,0,0,"9f48d0556d59"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E11.sample","payload":{"lines":[1425,1425],"byte_range":[244021,245328],"five":[1307,0,0,0,"b79c8f7105c5"]},"full_line":{"lines":[1425,1425],"byte_range":[243964,245331],"five":[1367,1,0,0,"34663b46b4f8"]},"direction":["location","placement"],"status":"RESULT","type":"record","output":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"first_stop":null,"events":1}},"C20.E12":{"A":{"key":"/cells/C20/E12","payload":{"lines":[1443,1443],"byte_range":[198287,199483],"five":[1196,0,0,0,"cfd57b77fa32"]},"full_line":{"lines":[1443,1443],"byte_range":[198278,199484],"five":[1206,1,0,0,"2c85171706b5"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1},"B":{"key":"edge:C20_E12.sample","payload":{"lines":[1426,1426],"byte_range":[245390,246834],"five":[1444,0,0,0,"498a829030a4"]},"full_line":{"lines":[1426,1426],"byte_range":[245331,246837],"five":[1506,1,0,0,"b6776654a374"]},"direction":["identity","observation"],"status":"RESULT","type":"record","output":{"type":"record","value":{"family":"TPH","placement":{"type":"record","value":{"placement":{"type":"enum","value":"CAP","unit":null},"raw":{"type":"u16","value":512,"unit":null},"cap_prefix":{"type":"record","value":{"prefix":{"type":"byte_interval","value":{"begin":864,"end_exclusive":876,"length":12},"unit":"bytes"},"complete":{"type":"bool","value":true,"unit":null}},"unit":null}},"unit":null},"st_raw":{"type":"u16","value":2047,"unit":null,"expression_type":"u32"}},"unit":null},"first_stop":null,"events":1}}}
~~~
