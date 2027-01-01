---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178
record_type: kernel_bit_rotation_sign_extension_manifest
evidence_class: 本人接收、固定对象、全页 G00、可读文本门与覆盖记录
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-02'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
direct_master_short12: e8e60cd19540
lead_release_short12: 6022f68d8a25
exec_parent_short12: b96fa017a84c
phase: 2
authored_by: MYOS2-LEAD-002-CODEX-EXEC-38
author_instance_id: 01a23639-a227-7320-9459-f05642214ed4
author_agent_path: /root/author_178
conversation_display_name: MYOS2-A-X14-author178 内核位旋转与字段符号扩展
client_selected_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
publisher_designated: MYOS2-A-X14
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
- mykernel/include/linux/kernel/bitops.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/linux/kernel/bits.h
- mykernel/include/uapi/linux/kernel.h
- mykernel/arch/x86_64/insns/bitops_arch.h
- mykernel/include/linux/kernel/types.h
- mykernel/include/uapi/linux/types.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/linux/debug/build_bug.h
- mykernel/include/linux/compiler/compiler.h
- mykernel/include/linux/compiler/compiler_types.h
- mykernel/include/linux/compiler/compiler_attributes.h
- mykernel/include/uapi/linux/stddef.h
- mykernel/CMakeLists.txt
- mykernel/scripts/target_kernel.cmake
- mykernel/scripts/options_flags.cmake
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-integer-rounding177-reviewed-rotation178.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-wide-product176-reviewed-integer-rounding177.md
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/kernel-integer-rounding.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/evidence.md
- mykernel/debug/panic.c
input_identities:
- key: project_rule_01
  path: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: ddc6117ded77
  read_lines:
  - - 1
    - 610
- key: project_rule_02
  path: agent-workspace/README.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 1deef3891013
  read_lines:
  - - 1
    - 52
- key: project_rule_03
  path: agent-workspace/conventions.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: ca21465d1319
  read_lines:
  - - 1
    - 63
- key: project_rule_04
  path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: ebb0e304cf48
  read_lines:
  - - 1
    - 117
- key: project_rule_05
  path: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 4d22d565ab9e
  read_lines:
  - - 1
    - 108
- key: project_rule_06
  path: agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: a0156f00594d
  read_lines:
  - - 1
    - 41
- key: project_rule_07
  path: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 9a8b0d039cef
  read_lines:
  - - 1
    - 45
- key: project_rule_08
  path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 2dd70d822b3b
  read_lines:
  - - 1
    - 79
- key: project_rule_09
  path: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 3b92828411e5
  read_lines:
  - - 1
    - 68
- key: project_rule_10
  path: agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: ae8f04daa248
  read_lines:
  - - 1
    - 58
- key: project_rule_11
  path: agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: c84b0e04c524
  read_lines:
  - - 1
    - 65
- key: project_rule_12
  path: agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: a66d24912f6f
  read_lines:
  - - 1
    - 68
- key: project_rule_13
  path: agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 9ad1f8667620
  read_lines:
  - - 1
    - 140
- key: project_rule_14
  path: agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 5f2b12f75534
  read_lines:
  - - 1
    - 59
- key: project_rule_15
  path: agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 56dddd4d796d
  read_lines:
  - - 1
    - 67
- key: project_rule_16
  path: agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 968a986742bb
  read_lines:
  - - 1
    - 122
- key: contract178
  path: agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: afef52b50ef5
  read_lines:
  - - 1
    - 244
- key: bitops
  path: mykernel/include/linux/kernel/bitops.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 4b867c99cee0
  read_lines:
  - - 5
    - 6
  - - 21
    - 21
  - - 53
    - 71
  - - 113
    - 155
- key: aliases
  path: mykernel/include/uapi/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 14802a5ae5f4
  read_lines:
  - - 14
    - 21
  - - 26
    - 35
- key: bits_header
  path: mykernel/include/linux/kernel/bits.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: cd48aca4a178
  read_lines:
  - - 5
    - 6
  - - 13
    - 13
  - - 21
    - 21
- key: uapi_kernel
  path: mykernel/include/uapi/linux/kernel.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7f15a2e29baf
  read_lines:
  - - 5
    - 6
- key: bitops_arch
  path: mykernel/arch/x86_64/insns/bitops_arch.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 87ae81db82d1
  read_lines:
  - - 14
    - 19
- key: types
  path: mykernel/include/linux/kernel/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: ef531baa8317
  read_lines:
  - - 5
    - 8
- key: uapi_types
  path: mykernel/include/uapi/linux/types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: a4b78ee2a072
  read_lines:
  - - 5
    - 7
- key: kernel_aliases
  path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 101d49bbd30f
  read_lines:
  - - 11
    - 13
- key: build_bug
  path: mykernel/include/linux/debug/build_bug.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 869abe227472
  read_lines:
  - - 5
    - 5
- key: compiler
  path: mykernel/include/linux/compiler/compiler.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 776d8cf51de2
  read_lines:
  - - 5
    - 9
- key: compiler_types
  path: mykernel/include/linux/compiler/compiler_types.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 77c23bdeda76
  read_lines:
  - - 5
    - 5
  - - 77
    - 80
- key: compiler_attributes
  path: mykernel/include/linux/compiler/compiler_attributes.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 84864767a56a
  read_lines:
  - - 51
    - 55
- key: uapi_stddef
  path: mykernel/include/uapi/linux/stddef.h
  branch: time
  commit_short12: a039d9803ade
  blob_short12: c183d8b445e6
  read_lines:
  - - 18
    - 20
- key: cmake_top
  path: mykernel/CMakeLists.txt
  branch: time
  commit_short12: a039d9803ade
  blob_short12: eedd78316d7b
  read_lines:
  - - 10
    - 13
  - - 30
    - 35
- key: cmake_kernel
  path: mykernel/scripts/target_kernel.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 7374ea803bf3
  read_lines:
  - - 1
    - 5
- key: config_time
  path: mykernel/scripts/options_flags.cmake
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 6019436417ad
  read_lines:
  - - 7
    - 10
  - - 38
    - 51
  - - 57
    - 63
  - - 78
    - 85
- key: review177
  path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: 8db17ee71930
  read_lines:
  - - 1
    - 388
- key: checkpoint177
  path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-integer-rounding177-reviewed-rotation178.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: e33577b31fa2
  read_lines:
  - - 1
    - 114
- key: deferred177
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b96fa017a84c
  blob_short12: 49c4f06742a6
  read_lines:
  - - 281
    - 901
- key: contract177
  path: agent-workspace/lead/MYOS2-LEAD-002/247-kernel-integer-rounding-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: b8299bdda6bf
  read_lines:
  - - 1
    - 282
- key: review176
  path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: faa7e197ef6c
  read_lines:
  - - 63
    - 86
  - - 216
    - 226
- key: checkpoint176
  path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-wide-product176-reviewed-integer-rounding177.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: a87174a7e24c
  read_lines:
  - - 65
    - 120
- key: swab_contract
  path: agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: b7fcb61c5c4a
  read_lines:
  - - 35
    - 41
- key: product_contract
  path: agent-workspace/lead/MYOS2-LEAD-002/246-kernel-wide-product-scaling-contract.md
  branch: agent/MYOS2-LEAD-002
  commit_short12: 6022f68d8a25
  blob_short12: b826b0f04ff8
  read_lines:
  - - 191
    - 201
- key: main177
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/kernel-integer-rounding.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b96fa017a84c
  blob_short12: 495977e3b439
  read_lines:
  - - 104
    - 130
- key: evidence177
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/evidence.md
  branch: claude/dazzling-cori-q0dnyt
  commit_short12: b96fa017a84c
  blob_short12: e500deb0bbb9
  read_lines:
  - - 458
    - 474
- key: startup_master
  path: agent-workspace/conventions.md
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: ca21465d1319
  read_lines:
  - - 6
    - 6
- key: config_master
  path: mykernel/scripts/options_flags.cmake
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: 69f129d529fe
  read_lines:
  - - 40
    - 40
- key: panic_time
  path: mykernel/debug/panic.c
  branch: time
  commit_short12: a039d9803ade
  blob_short12: 2e9d5b195559
  read_lines:
  - - 79
    - 79
- key: panic_master
  path: mykernel/debug/panic.c
  branch: master
  commit_short12: e8e60cd19540
  blob_short12: a66882bf491d
  read_lines:
  - - 79
    - 79
status: final
open_questions:
- U178-01 至 U178-03 涉及活动头、类型宽度、目标工具链及符号转换与负右移的实际规则。
- U178-04 保留题外实参、真实调用与运行待证。
read_channel: 本地隔离 Git 固定对象、GitHub REST 全页与固定对象原响应、归档规范原件；十例仅用数学整数复算
guidance_identities:
- repo: Meta-Agent
  branch: meta-agent-fable5-review-and-design-001-batch-03
  path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
  commit_short12: 016ab9422da4
  blob_short12: 5118bd5f0696
  content_sha256_short12: 747381e11a89
  read_lines:
  - - 1
    - 17
- repo: Meta-Agent
  branch: meta-agent-fable5-review-and-design-001-batch-03
  path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
  commit_short12: 590e4eb16508
  blob_short12: adf45318ba17
  content_sha256_short12: d93ef66c34dc
  read_lines:
  - - 1
    - 35
- repo: Meta-Agent
  branch: meta-agent-fable5-review-and-design-001-batch-03
  path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
  commit_short12: 590e4eb16508
  blob_short12: a2ba14792c3d
  content_sha256_short12: 2895ff5b585b
  read_lines:
  - - 1
    - 33
- repo: Meta-Agent
  branch: master
  path: current/behavior-guidance-entry.md
  commit_short12: b234c6c91a2e
  blob_short12: 881fd8c1076e
  content_sha256_short12: b6f90a7ded46
  read_lines:
  - - 1
    - 49
- repo: Meta-Agent
  branch: master
  path: agent-guidance/model-registry.md
  commit_short12: b234c6c91a2e
  blob_short12: 0924de22a54d
  content_sha256_short12: d028276fd654
  read_lines:
  - - 1
    - 94
- repo: Mnemosyne
  branch: master
  path: README.md
  commit_short12: 273f02080353
  blob_short12: 03e50b9c9723
  content_sha256_short12: 6470d9888f7e
  read_lines:
  - - 1
    - 44
- repo: Mnemosyne
  branch: master
  path: commands/receive-mnemosyne-handoff.md
  commit_short12: 273f02080353
  blob_short12: 4db4a5ceaaff
  content_sha256_short12: 27c9c8ae49f3
  read_lines:
  - - 1
    - 86
- repo: Mnemosyne
  branch: master
  path: current/human-approved-spec.md
  commit_short12: 273f02080353
  blob_short12: 058bdbbe3ccb
  content_sha256_short12: 6565dda20b88
  read_lines:
  - - 186
    - 205
- repo: Mnemosyne
  branch: master
  path: notes/registries/project-research-display-name-registry-v0.1.md
  commit_short12: 273f02080353
  blob_short12: 725d789916fb
  content_sha256_short12: 44623fc0b5cd
  read_lines:
  - - 445
    - 595
- repo: Meta-Agent
  branch: meta-agent-fable5-review-and-design-001-batch-03
  path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz
  member: README.md
  commit_short12: 590e4eb16508
  blob_short12: a61ccf8a58f4
  member_content_oid_short12: 674f0eddb672
  content_sha256_short12: 2022395d8ee4
  read_lines:
  - - 1
    - 19
- repo: Meta-Agent
  branch: meta-agent-fable5-review-and-design-001-batch-03
  path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz
  member: archive/agent-guidance/norm-candidates/README.md
  commit_short12: 590e4eb16508
  blob_short12: a61ccf8a58f4
  member_content_oid_short12: bf1aa1bcdd26
  content_sha256_short12: 8a04c2610fe0
  read_lines:
  - - 1
    - 94
- repo: Meta-Agent
  branch: meta-agent-fable5-review-and-design-001-batch-03
  path: reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz
  member: FULL-RULES.md
  commit_short12: 590e4eb16508
  blob_short12: a61ccf8a58f4
  member_content_oid_short12: f418cf329390
  content_sha256_short12: c875594cc212
  read_lines:
  - - 1
    - 572
guidance_inputs_read:
- Meta-Agent@016ab9422da4:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
- Meta-Agent@b234c6c91a2e:current/behavior-guidance-entry.md
- Meta-Agent@b234c6c91a2e:agent-guidance/model-registry.md
- Mnemosyne@273f02080353:README.md
- Mnemosyne@273f02080353:commands/receive-mnemosyne-handoff.md
- Mnemosyne@273f02080353:current/human-approved-spec.md
- Mnemosyne@273f02080353:notes/registries/project-research-display-name-registry-v0.1.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!README.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md
- Meta-Agent@590e4eb16508:reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz!FULL-RULES.md
local_evidence_inputs:
- path: snapshots/guidance/reading-ranges.json
  sha256_short12: a2489297cf4c
  bytes: 14819
  LF: 530
- path: snapshots/guidance/verification.json
  sha256_short12: 19cb715bf67f
  bytes: 17130
  LF: 519
- path: snapshots/guidance/sources.json
  sha256_short12: f9c6cd46bbd6
  bytes: 4889
  LF: 92
- path: snapshots/window-174-178/ops/README.md
  sha256_short12: 589a44edc15f
  bytes: 4619
  LF: 46
- path: snapshots/window-174-178/ops/packets.py
  sha256_short12: 2241f053bf79
  bytes: 19298
  LF: 337
- path: snapshots/window-174-178/ops/window.py
  sha256_short12: b90e4f41564b
  bytes: 15191
  LF: 285
- path: snapshots/window-174-178/ops/round_checks.py
  sha256_short12: b9299184ff1a
  bytes: 15125
  LF: 289
- path: snapshots/window-174-178/ops/round_publish.py
  sha256_short12: 64a267552c16
  bytes: 22551
  LF: 399
- path: snapshots/window-174-178/round-177/review-adoption.json
  sha256_short12: f093913cb1b2
  bytes: 1510
  LF: 22
- path: snapshots/window-174-178/round-177/author-stop.json
  sha256_short12: ad2b00eb5878
  bytes: 746
  LF: 22
- path: snapshots/window-174-178/round-177/state.json
  sha256_short12: 9a6eb3a75bd4
  bytes: 13675
  LF: 255
- path: snapshots/window-174-178/round-177/after-exec/objects/verified.json
  sha256_short12: 67b706456942
  bytes: 1806
  LF: 54
- path: snapshots/window-174-178/round-177/after-lead/objects/verified.json
  sha256_short12: 45d67fe1fce9
  bytes: 1084
  LF: 36
- path: snapshots/window-174-178/round-177/reviewer-notes/original.md
  sha256_short12: 5fafc12648d1
  bytes: 34729
  LF: 303
- path: snapshots/window-174-178/round-177/dispatches/design.json
  sha256_short12: a45a1f304c01
  bytes: 549
  LF: 16
- path: snapshots/window-174-178/round-178/dispatches/author.json
  sha256_short12: 4be59ab58157
  bytes: 661
  LF: 17
- path: snapshots/window-174-178/round-178/package.json
  sha256_short12: e2ecfeccdc37
  bytes: 511
  LF: 14
- path: snapshots/window-174-178/round-178/author-g00/verified.json
  sha256_short12: 761fee8e61b2
  bytes: 2603
  LF: 120
- path: snapshots/window-174-178/round-178/author-g00/comment-7341980362.json
  sha256_short12: 3a78e998e315
  bytes: 3946
  LF: 47
- path: snapshots/window-174-178/round-178/author-g00/comment-7341983067.json
  sha256_short12: 46c1dc15be69
  bytes: 2231
  LF: 47
- path: snapshots/window-174-178/round-178/author-g00/comment-7341281995.json
  sha256_short12: f08cf27a3aa8
  bytes: 2712
  LF: 47
read_account_sha256_short12: 6fbe2eb1df51
project_rules_read_in_full: 16
current_work_order_through_section: 31
MA_common_version: 1.1-r10.359
MA_full_rule_members_read: 15
Mnemosyne_guidance: 'no'
Mnemosyne_receive: task_local_only
Mnemosyne_naming: required
receiver_guidance_refresh_completed: true
task_received: true
actual_release_readback:
  release_comment: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7341980362
  navigation_comment: https://github.com/08822407d/MyOS2/pull/16#issuecomment-7341983067
  release_commit_short12: 6022f68d8a25
  release_three_objects_checked: 3
  three_readback_channels_equal: true
  prior_author_receipt: https://github.com/08822407d/MyOS2/pull/17#issuecomment-7341281995
  prior_author_g04: PASS
  prior_technical: PASS_BOUNDED_SOURCE_MODEL
  prior_formal: PASS_PENDING_LOCAL
  prior_D00_after_adoption: []
  prior_review_sha256_short12: 5fafc12648d1
G00: PASS
G00_initial_capture: '2026-12-02T18:08:38+08:00'
first_G00_lineage:
  ref_short12:
    lead: 6022f68d8a25
    exec: b96fa017a84c
    time: a039d9803ade
    master: e8e60cd19540
  result_directory_empty: true
  publisher_lock_free: true
  previous_exec_nontree_entries: 2392
  original_discussion_equal: true
  prs:
    '16':
      expected_state: Open/Ready
      pages:
        issue-comments:
        - 15
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      body_utf16_length: 65532
    '17':
      expected_state: Open/Draft
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 57
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      body_utf16_length: 65507
  prior_match_unique_markers: 179
  checked_absent_markers: 71
  own_formal_delivery_marker_hits: 0
prefreeze_readback:
  at: '2026-12-02T18:19:34+08:00'
  initial_G00_at: '2026-12-02T18:08:38+08:00'
  status: PASS
  refs_short12:
    lead: 6022f68d8a25
    exec: b96fa017a84c
    time: a039d9803ade
    master: e8e60cd19540
  same_as_initial:
  - refs
  - prs
  - present_unique_markers
  - absent_markers
  - all_prior_discussion_equal
  - open_prs
  prs:
    '16':
      pages:
        issue-comments:
        - 15
        - 0
        inline-comments:
        - 0
        reviews:
        - 1
        - 0
      counts:
        issue-comments: 15
        inline-comments: 0
        reviews: 1
    '17':
      pages:
        issue-comments:
        - 100
        - 100
        - 100
        - 57
        - 0
        inline-comments:
        - 0
        reviews:
        - 30
        - 0
      counts:
        issue-comments: 357
        inline-comments: 0
        reviews: 30
  author_marker_hits: 0
  target_empty: true
  publisher_lock_free: true
  snapshot_sha256_short12: 633eb80dc00a
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
startup_selfcheck_source:
  object: startup_master
  physical_lines:
  - - 6
    - 6
branch_canary_quotes:
- topic: flags
  branch: time
  source:
    object: config_time
    physical_lines:
    - - 41
      - 41
  line_with_lf: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"
  sha256_short12: cbbe2a0a6613
  whole_line_same_branch_matches: 1
  whole_line_other_branch_matches: 0
- topic: flags
  branch: master
  source:
    object: config_master
    physical_lines:
    - - 40
      - 40
  line_with_lf: "\t-m64 -mcmodel=large -fPIE \\\n"
  sha256_short12: c507a180ec1d
  whole_line_same_branch_matches: 1
  whole_line_other_branch_matches: 0
- topic: panic
  branch: time
  source:
    object: panic_time
    physical_lines:
    - - 79
      - 79
  line_with_lf: "\tthis_cpu = smp_processor_id();\n"
  sha256_short12: fbc05cdd7f27
  whole_line_same_branch_matches: 1
  whole_line_other_branch_matches: 0
- topic: panic
  branch: master
  source:
    object: panic_master
    physical_lines:
    - - 79
      - 79
  line_with_lf: "\tthis_cpu = raw_smp_processor_id();\n"
  sha256_short12: 274d8814828a
  whole_line_same_branch_matches: 1
  whole_line_other_branch_matches: 0
P1_count_by_file:
  MANIFEST.md: 0
  kernel-bit-rotation-sign-extension.md: 0
  facts-and-boundaries.yaml: 0
  kernel-bit-rotation-sign-extension-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 0
P2_count_by_file:
  MANIFEST.md: 0
  kernel-bit-rotation-sign-extension.md: 0
  facts-and-boundaries.yaml: 0
  kernel-bit-rotation-sign-extension-paths.dot: 0
  deferred-findings.yaml: 0
  evidence.md: 6
self_check:
  verified_claims: 6
  quotes_reconfirmed: 6
  downgraded_to_inferred: 0
historical_177_P6:
  author: 6/6/0
  independent_recheck: 6/6/0
  review_new: 0/0/0
  sources:
  - object: review177
    physical_lines:
    - - 61
      - 63
    - - 206
      - 209
    - - 318
      - 333
  - object: checkpoint177
    physical_lines:
    - - 61
      - 65
readable_P9_items:
  1: PASS
  2: PASS
  3: PASS
  4: PASS
  5: PASS
  6: PASS
  7: PASS
  8: PASS
  9: NA_ANALYSIS_ONLY
  10: NA_NO_CHANGE_BLOCK_OR_PATCH
  11: PASS
  12: NA_DIRECT_SIX_FILES
  13: PASS
write_retry_log:
  author_remote_write: NOT_ATTEMPTED_X14_IS_PUBLISHER
  author_read_retry_needed: not_needed
full_local_P9: NOT_RUN
actual_execution: NOT_RUN
mainline_acceptance: PENDING
actual_G04: PENDING_POST_PUBLICATION
---

# 第 178 批　内核整数位旋转与字段符号扩展

三个专题由十个正常整数例和六个定义内引文覆盖。逐例使用源表达式和独立数学参照，第 A、B 组的返回值差都为零，第 C 组的有符号数和同宽位型差都为零。C01、C03 的转换和右移用到目标实现条件。四个新的待证条目保留实际工具链、符号规则与题外调用的边界。

| 文件 | 从该件直接取得的内容 |
| --- | --- |
| `MANIFEST.md` | 本人读账、首次 G00、P1/P2/P6、启动原句及两支比对。 |
| [kernel-bit-rotation-sign-extension.md](kernel-bit-rotation-sign-extension.md) | 逐专题带读入口、运算类型和样例。 |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 十例实参、中间量、值、类型、差量，以及结构化节点和边。 |
| [kernel-bit-rotation-sign-extension-paths.dot](kernel-bit-rotation-sign-extension-paths.dot) | 含边类型、表达式、条件和源锚的独立有向图。 |
| [deferred-findings.yaml](deferred-findings.yaml) | D00、历史判闭、八项原待证、本批证据边界和重开条件。 |
| [evidence.md](evidence.md) | 逐字原窗、普通定位、独立数值和两种图的实取差量。 |

## 实际接收与首次 G00

本人按现行工作令第 31 条作为临时作者接收 248。任务实例 `01a23639-a227-7320-9459-f05642214ed4`，可见 `gpt-6.2-sol / max`，后台型号及推理强度都为 `UNATTESTED`。X14 是本批唯一远端发表人。执行父 `b96fa017a84c`，发布头 `6022f68d8a25`，固定源 `a039d9803ade`，直接 master `e8e60cd19540`。[248 发布回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7341980362) · [PR16 导航](https://github.com/08822407d/MyOS2/pull/16#issuecomment-7341983067)

我用本地固定 Git 字节对照 177→178 同次发表的固定 Contents、发令时活动分支 Contents 和 API Blob，逐件核同合同、177 主审和检查点。177 已采纳 `PASS_BOUNDED_SOURCE_MODEL / PASS_PENDING_LOCAL`，R176-01、R176-02 判闭，D00 为空。177 作者 P6 为 `6/6/0`，独审复核 P6 为 `6/6/0`，独审新增正式窗为 `0/0/0`；下文统计独立归本次作者。[177 主审](https://github.com/08822407d/MyOS2/blob/6022f68d8a25/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md) · [同次检查点](https://github.com/08822407d/MyOS2/blob/6022f68d8a25/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-integer-rounding177-reviewed-rotation178.md)

首次 G00 由本作者任务于 2026-12-02 18:08:38（上海时间）取得。实际远端四 ref 与固定依据相等，PR16 为 Open/Ready，PR17 为 Open/Draft，唯一执行目标目录为空，发表锁可用，原执行树有 2,392 个非树条目。比对两份 PR 的正文，顶评、reviews 和行评分别读至空页。作者唯一正式回执标记在首次 G00 零命中。

| PR | 顶评分页 | reviews 分页 | 行评分页 | 正文 UTF-16 长度 |
| --- | --- | --- | --- | ---: |
| 16 | 15 / 0 | 1 / 0 | 0 | 65532 |
| 17 | 100 / 100 / 100 / 57 / 0 | 30 / 0 | 0 | 65507 |

## 本人读账

本人逐段读取现行 16 项 MyOS2 规范。工作令读至 §31 L610，旧读取索引的 L574 作为原件入口。另读 MA 正式共用 `1.1-r10.359` 的发布、分发、表面版及模型登记，合本 L1–572 与同名归档成员逐字相合。合本中的 01–14、16 各段与十五份归档原件分别核同。Mnemosyne 材料仅用于接收和命名。实际接收与适用规范刷新均已完成。按父任务的名字派生本席导航名，canonical 作者身份取实际派单登记。

逐件固定对象、行界见本件头。本人读账 `author-read-account.json`（SHA-256 短12 `6fbe2eb1df51`）另保存逐件身份、归档成员对应和本地原页定位。作用域为本批阶段 2 静态分析。控制运算和数值均依固定源码、给定值和数学模型。本地完整 P9、项目程序、项目脚本、预处理、编译、链接、Graphviz、QEMU、实机与真实 I/O 的状态均为 `NOT_RUN`。

## 分文件自检及协议可读项

| 件 | 连续 40 位大小写十六进制 | 正式源窗标签 |
| --- | ---: | ---: |
| `MANIFEST.md` | 0 | 0 |
| `kernel-bit-rotation-sign-extension.md` | 0 | 0 |
| `facts-and-boundaries.yaml` | 0 | 0 |
| `kernel-bit-rotation-sign-extension-paths.dot` | 0 | 0 |
| `deferred-findings.yaml` | 0 | 0 |
| `evidence.md` | 0 | 6 |

P9 的 1–5、13 项做逐件文本核对。六件的来源头可解回固定 Blob 和行界，六个强制窗的路径、符号、紧随围栏、所在本体及原字节逐一检查。冻结后重取六个定义与原窗，作者 P6 为 `verified_claims=6`、`quotes_reconfirmed=6`、`downgraded_to_inferred=0`。无外部事实标签或内部检索句柄（第 6 项）。双支原行各在其本侧整行命中一次，对侧零命中（第 7 项）。直接 master 公约 L6 的整句、四行金丝雀、实际读取通道及来源均在本件（第 8 项）。

第 9 项为代码件的符号闸门，本批没有代码件。第 10 项为 before 或补丁检查，本批没有改动块和 diff。第 11 项实扫运行完成字样，结果为零。第 12 项用于降级交付拆分，本批为六个独立文件。以上为合同指定的文本检查，完整本地 P9 记 `NOT_RUN`。本人收件时和冻结前核对实际源与讨论，实际发表回读另在完成后留本人记录。

署名　MYOS2-LEAD-002-CODEX-EXEC-38　·　2026-12-02　上海时间
