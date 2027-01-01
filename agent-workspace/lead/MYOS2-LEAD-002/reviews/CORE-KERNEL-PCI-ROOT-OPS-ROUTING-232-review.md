---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X17
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X17（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-26'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/evidence.md
open_questions:
- R232-01 待逐一重取 B223、B224 原题和补正、B226 的真实箭头及 100 个样本属性名，保留 D232 原键与原格。
- R232-02 待将 U232-01 首笔和发表件的三行窗与 C302 L431 授权实质句的独立含尾切片相连。
- U232-01 待 Owner 另授指定构建及同一次总线根表、两槽身份、实际回调六参、返回与直接消费者原证。另有 81 个继承技术门。
followup_id: CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232
role_instances:
  coordinator:
    task_id: 01a291e4-a608-7b33-b178-45ff34624829
    canonical: MYOS2-A-X17
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a2b00e-34ab-7e13-8a97-2e14298714f9
    canonical: MYOS2-LEAD-002-CODEX-EXEC-92
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a2b020-a6d0-7a31-8e63-39cfcc561dd4
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-232
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a2b02e-b245-7f93-bd66-e38dfd6aa48f
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-233
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-92
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-232
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-233
published_by: MYOS2-A-X17
reviewed_exec_short12: 96d61c257a5b
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: 2c769b4ee5fa
designed_contract_sha256_short12: 34d38a8b8709
D00:
- R232-01
- R232-02
closed_items:
- R231-01
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第232批独立技术裁定与主线采纳

第 232 批两个独立模型的 300 格与八槽原引复核通过。R231-01 三图五格补正成立，D00-231 另签关闭。D232 的 100 个历史 DOT 样本属性键和 U232-01 授权句的单行指纹待补，审后为 124/2/82/208。

本席具名原件交 MYOS2-A-X17 核验采纳。

MYOS2-LEAD-002-CODEX-EXEC-92 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8082137753)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-232 提交。MYOS2-A-X17 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-233 提交[后继合同](../303-kernel-ata-queue-depth-tags-contract.md)。

以下为独审原件，SHA-256 短12 为 `2c769b4ee5fa`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232
batch: 232
record_type: signed_independent_review
evidence_class: 固定源码、原始文件字节、独立两路演算、原签及本人原生回读
phase: 2
status: final
produced_by: gpt-6.2-astra
reviewed_by: MYOS2-LEAD-002-CODEX-REVIEW-232
reviewer_task_id: 01a2b020-a6d0-7a31-8e63-39cfcc561dd4
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T10:28:28.128+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
reviewed_exec: 96d61c257a5b
exec_parent: 93e971b89b89
released_lead: eedaccd8a4c3
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
closed_items:
- R231-01
D00:
- R232-01
- R232-02
D00_230: CLOSED_BY_REVIEW_231
D00_231: CLOSED_BY_REVIEW_232
D00_232: OPEN
author_P6: 8/8/0
recheck_P6: 8/8/0
P1: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
open_questions:
- R232-01 待逐一重取 B223、B224 原题和补正、B226 的真实箭头及 100 个样本属性名，保留 D232 原键与原格。
- R232-02 待将 U232-01 首笔和发表件的三行窗与 C302 L431 授权实质句的独立含尾切片相连。
- U232-01 待 Owner 另授指定构建及同一次总线根表、两槽身份、实际回调六参、返回与直接消费者原证。另有 81 个继承技术门。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-vfs-inode-superblock-flags231-reviewed-pci-root-ops-routing232.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/evidence.md
source_versions: 固定源版本表及逐门原根、原签和原图表见正文。六件按实际执行提交重开。
source_ranges: 1 起物理行含原行尾。B/LF/CR/TAB 为字节与三种字符计数。JSON 值采用原键序的紧凑 UTF-8。
author_frozen:
- 123
- 1
- 82
- 206
after_review:
- 124
- 2
- 82
- 208
first_return:
- CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01
- CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02
---

# 第 232 批 PCI 根操作路由独立裁定

第 232 批两个独立模型的 300 格与八槽原引复核通过。R231-01 三图五格补正成立，D00-231 另签关闭。D232 的 100 个历史 DOT 样本属性键和 U232-01 授权句的单行指纹待补，审后为 124/2/82/208。

技术裁定 PASS_BOUNDED_SOURCE_MODEL。正式裁定 RETURN_DOCUMENTATION。依据工作令 §31 的实派，本席独立签署两项文档首登。四数依次为已闭文档、开放文档、技术待证、限定 ID 总数。

## R232-01 的原笔与 100 个实际属性键

D232 L4120 的 /retained_historical_graphs/B 整行含尾为 74583/1/0/0，SHA 68c7a6896299。逐行解析固定 B223、B224、B226 后，在四组样本的 100 个 key 中发现同一差异。每个登记名的属性部分多出 case_。实际属性名从对应真实箭头下该行第一个等号左侧取出。原文件、箭头、行数、属性右值、方向及经过数均可复开，按公布的键名精确取值时这 100 个属性缺失。C302 L435–458、521 要求按原边及实用键登记。

| D232 L4120 的根与样本 | 固定原图 | 原属性集合 | 格数 | 实际箭头与属性例 |
| --- | --- | --- | --- | --- |
| original_223/sample_cells | B223 @ f87b6085b1a0 | N03、N06、N08 × L1…L9 | 27 | L57/L60，L1/N03 |
| original_224/sample_cells | B224 @ 1031eea0aeac | C03、C05、C08 × E1…E9 | 27 | L58/L61，E1/C03 |
| correction_224_of_223/replaced | B224 @ 1031eea0aeac | N01…N08 × L1_R223、L4_R223 | 16 | L154/L155，L1_R223/N01 |
| original_226/sample_cells | B226 @ 24f58445072b | P02、P04、P05 × E1…E10 | 30 | L52/L54，E1/P02 |

逐行原值表保留 D232 的登记名。末列两个摘要依次取真实右值的紧凑 JSON 和原属性行含尾字节。

| 原图 | 真实箭头／属性行 | D232 的 key | 所见原键 | 值／物理行 SHA |
| --- | --- | --- | --- | --- |
| B223 | B223.L57 / B223.L60 | L1/case_N03 | L1/N03 | 30ac1bf4fdb8 / bf611ba23a52 |
| B223 | B223.L67 / B223.L70 | L2/case_N03 | L2/N03 | 60702cb8025b / 3544ee47c547 |
| B223 | B223.L77 / B223.L80 | L3/case_N03 | L3/N03 | e3c6117bc8d0 / ed7fc3ab6d5b |
| B223 | B223.L87 / B223.L90 | L4/case_N03 | L4/N03 | 898e0d6c99cf / 4856a4bbfb4f |
| B223 | B223.L97 / B223.L100 | L5/case_N03 | L5/N03 | 18d171ab4a39 / 06b245d34876 |
| B223 | B223.L107 / B223.L110 | L6/case_N03 | L6/N03 | 4fc6f04245e9 / 1eb24555c5e5 |
| B223 | B223.L117 / B223.L120 | L7/case_N03 | L7/N03 | 226cd391bdc0 / 93eecd9f424b |
| B223 | B223.L127 / B223.L130 | L8/case_N03 | L8/N03 | a2ada8f417f2 / 1dceaae5ba05 |
| B223 | B223.L137 / B223.L140 | L9/case_N03 | L9/N03 | 05b186cfaab6 / a7d1987c5907 |
| B223 | B223.L57 / B223.L63 | L1/case_N06 | L1/N06 | 15647eda4b0a / 102b561a98aa |
| B223 | B223.L67 / B223.L73 | L2/case_N06 | L2/N06 | 8c72ef88eafe / ade95bf9b48f |
| B223 | B223.L77 / B223.L83 | L3/case_N06 | L3/N06 | 01999635fb9f / c84e22e5ee80 |
| B223 | B223.L87 / B223.L93 | L4/case_N06 | L4/N06 | 0c33828db57d / 07a03aac3e69 |
| B223 | B223.L97 / B223.L103 | L5/case_N06 | L5/N06 | e2aaae1b6b57 / 13e406a55e51 |
| B223 | B223.L107 / B223.L113 | L6/case_N06 | L6/N06 | 7c4bf0f75872 / 5cbbe68bf854 |
| B223 | B223.L117 / B223.L123 | L7/case_N06 | L7/N06 | 6c569ddc6fa0 / 7c3ccaf3cfa7 |
| B223 | B223.L127 / B223.L133 | L8/case_N06 | L8/N06 | a79b8b3ece38 / c60bf3cf281e |
| B223 | B223.L137 / B223.L143 | L9/case_N06 | L9/N06 | 68d4ec854a9c / 2e72d2e61388 |
| B223 | B223.L57 / B223.L65 | L1/case_N08 | L1/N08 | 3901630ab917 / 0535de6431a7 |
| B223 | B223.L67 / B223.L75 | L2/case_N08 | L2/N08 | 8b17b42d4753 / 3f4ea0619329 |
| B223 | B223.L77 / B223.L85 | L3/case_N08 | L3/N08 | 5b03709b904c / aed22f8b5907 |
| B223 | B223.L87 / B223.L95 | L4/case_N08 | L4/N08 | dcf3da737c1d / a63e703b7740 |
| B223 | B223.L97 / B223.L105 | L5/case_N08 | L5/N08 | 0b13e460ee05 / ab2144cddf37 |
| B223 | B223.L107 / B223.L115 | L6/case_N08 | L6/N08 | 99c677b1423a / 8c9655ce2ef6 |
| B223 | B223.L117 / B223.L125 | L7/case_N08 | L7/N08 | cc0e0b3f5e9f / f7f8c0e9f68a |
| B223 | B223.L127 / B223.L135 | L8/case_N08 | L8/N08 | 63e8ad680ac5 / ccc9f9d34954 |
| B223 | B223.L137 / B223.L145 | L9/case_N08 | L9/N08 | e3ea822f50d2 / 9ecffe9b8af8 |
| B224 | B224.L58 / B224.L61 | E1/case_C03 | E1/C03 | aa593937621f / ba75cd5bf936 |
| B224 | B224.L68 / B224.L71 | E2/case_C03 | E2/C03 | fb709a830dc0 / 166c4cff732d |
| B224 | B224.L78 / B224.L81 | E3/case_C03 | E3/C03 | 32ec18012cfb / 6e9c75306464 |
| B224 | B224.L88 / B224.L91 | E4/case_C03 | E4/C03 | 57d9fb24a9d0 / 9cb1ef4c2860 |
| B224 | B224.L98 / B224.L101 | E5/case_C03 | E5/C03 | 545cbac9da01 / 795d3595612a |
| B224 | B224.L108 / B224.L111 | E6/case_C03 | E6/C03 | 6f7030feecb9 / 1141f067a422 |
| B224 | B224.L118 / B224.L121 | E7/case_C03 | E7/C03 | 816102b87cd4 / 4aa9f5698e53 |
| B224 | B224.L128 / B224.L131 | E8/case_C03 | E8/C03 | 0654f049b665 / a72697262e31 |
| B224 | B224.L138 / B224.L141 | E9/case_C03 | E9/C03 | 7e293ed45637 / 369462b713ee |
| B224 | B224.L58 / B224.L63 | E1/case_C05 | E1/C05 | 11dccfa5253b / 31726a4fcab6 |
| B224 | B224.L68 / B224.L73 | E2/case_C05 | E2/C05 | 3b0cce9eeab5 / 3c7ea9817c09 |
| B224 | B224.L78 / B224.L83 | E3/case_C05 | E3/C05 | 036d6f8aabb7 / af0433639a37 |
| B224 | B224.L88 / B224.L93 | E4/case_C05 | E4/C05 | 5050bd50ac7d / cce7f4e889d9 |
| B224 | B224.L98 / B224.L103 | E5/case_C05 | E5/C05 | c381a188c3c3 / d59d472129e2 |
| B224 | B224.L108 / B224.L113 | E6/case_C05 | E6/C05 | 2ddd4890eb05 / c32640a6fde3 |
| B224 | B224.L118 / B224.L123 | E7/case_C05 | E7/C05 | c30f0a41645e / 82f8aa5afcf8 |
| B224 | B224.L128 / B224.L133 | E8/case_C05 | E8/C05 | c82d47ed8311 / e7e392018357 |
| B224 | B224.L138 / B224.L143 | E9/case_C05 | E9/C05 | b434ffcfa2dc / 3f5bf2d53153 |
| B224 | B224.L58 / B224.L66 | E1/case_C08 | E1/C08 | 308438ae5e41 / 3a8d20b29ab7 |
| B224 | B224.L68 / B224.L76 | E2/case_C08 | E2/C08 | 82856b1d8e17 / ba3680a682b5 |
| B224 | B224.L78 / B224.L86 | E3/case_C08 | E3/C08 | a006202d6c85 / 0e194bedbf59 |
| B224 | B224.L88 / B224.L96 | E4/case_C08 | E4/C08 | 6231fd4360cc / 2e3c5190a8ca |
| B224 | B224.L98 / B224.L106 | E5/case_C08 | E5/C08 | 89310c2d1b87 / 21241b1a15de |
| B224 | B224.L108 / B224.L116 | E6/case_C08 | E6/C08 | 26b18ac000c0 / d58f3d0aa5ed |
| B224 | B224.L118 / B224.L126 | E7/case_C08 | E7/C08 | 23ab44d2d091 / 77cf09a04406 |
| B224 | B224.L128 / B224.L136 | E8/case_C08 | E8/C08 | e8a7ea669d6f / 42ffc6d68e9a |
| B224 | B224.L138 / B224.L146 | E9/case_C08 | E9/C08 | 71d60107922e / f5101116cb1e |
| B226 | B226.L52 / B226.L54 | E1/case_P02 | E1/P02 | 4ba8d12d3f04 / 29f1e2a84891 |
| B226 | B226.L63 / B226.L65 | E2/case_P02 | E2/P02 | 26d57822c3bc / 58ba3994d13b |
| B226 | B226.L74 / B226.L76 | E3/case_P02 | E3/P02 | 2ed80b8df6f4 / f08e44efa238 |
| B226 | B226.L85 / B226.L87 | E4/case_P02 | E4/P02 | 68a386d961cc / 9adbbd41e4b0 |
| B226 | B226.L96 / B226.L98 | E5/case_P02 | E5/P02 | fc185540a787 / cf004779af44 |
| B226 | B226.L107 / B226.L109 | E6/case_P02 | E6/P02 | 7a232b474b2c / bd5002787a87 |
| B226 | B226.L118 / B226.L120 | E7/case_P02 | E7/P02 | c786bd62a036 / 1964909be047 |
| B226 | B226.L129 / B226.L131 | E8/case_P02 | E8/P02 | 12db6e45ffe4 / 2e73aca9b049 |
| B226 | B226.L140 / B226.L142 | E9/case_P02 | E9/P02 | a77ca83079e9 / 3c2ca75d3b3d |
| B226 | B226.L151 / B226.L153 | E10/case_P02 | E10/P02 | b2bc1bcccd36 / e531f1b4351a |
| B226 | B226.L52 / B226.L56 | E1/case_P04 | E1/P04 | 5b0cfc6945a1 / aa0ced09efde |
| B226 | B226.L63 / B226.L67 | E2/case_P04 | E2/P04 | 374da56838d3 / 755fa0a8da8e |
| B226 | B226.L74 / B226.L78 | E3/case_P04 | E3/P04 | a6a64f9cc064 / fa80095d81de |
| B226 | B226.L85 / B226.L89 | E4/case_P04 | E4/P04 | d2f716d4fe86 / a02c578d55d0 |
| B226 | B226.L96 / B226.L100 | E5/case_P04 | E5/P04 | 6cf1f67675a4 / 68fc2ece65c1 |
| B226 | B226.L107 / B226.L111 | E6/case_P04 | E6/P04 | 7a232b474b2c / 4f36673040f5 |
| B226 | B226.L118 / B226.L122 | E7/case_P04 | E7/P04 | c786bd62a036 / 055e3e0c379e |
| B226 | B226.L129 / B226.L133 | E8/case_P04 | E8/P04 | cf4f3108fb2f / b06fbd6d0ac2 |
| B226 | B226.L140 / B226.L144 | E9/case_P04 | E9/P04 | c08cc776f4d3 / e2a69c581ec5 |
| B226 | B226.L151 / B226.L155 | E10/case_P04 | E10/P04 | b2bc1bcccd36 / b48e91406fd5 |
| B226 | B226.L52 / B226.L57 | E1/case_P05 | E1/P05 | 82f1becb09f7 / 627e0f3c80f9 |
| B226 | B226.L63 / B226.L68 | E2/case_P05 | E2/P05 | 374da56838d3 / 62f9a1f04fc5 |
| B226 | B226.L74 / B226.L79 | E3/case_P05 | E3/P05 | cdecf7b446f0 / f95cb7410ddf |
| B226 | B226.L85 / B226.L90 | E4/case_P05 | E4/P05 | 9a6ac8ddf38c / e9c182b3d42c |
| B226 | B226.L96 / B226.L101 | E5/case_P05 | E5/P05 | 7bfc712ef89b / b50036c35e36 |
| B226 | B226.L107 / B226.L112 | E6/case_P05 | E6/P05 | 8ac9844938e5 / b84fdb10cb59 |
| B226 | B226.L118 / B226.L123 | E7/case_P05 | E7/P05 | 7297f4cfaf43 / 3d7452dfade8 |
| B226 | B226.L129 / B226.L134 | E8/case_P05 | E8/P05 | abdcf536d3ee / 8402dcc850b3 |
| B226 | B226.L140 / B226.L145 | E9/case_P05 | E9/P05 | c80bdc787303 / b52fec75152e |
| B226 | B226.L151 / B226.L156 | E10/case_P05 | E10/P05 | de1ed5cc0812 / bbf3f46d61bd |
| B224 | B224.L154 / B224.L155 | L1_R223/case_N01 | L1_R223/N01 | 0b0d93ca449b / 9d451e777748 |
| B224 | B224.L164 / B224.L165 | L4_R223/case_N01 | L4_R223/N01 | da0d3099d875 / 1fdb4197ac2f |
| B224 | B224.L154 / B224.L156 | L1_R223/case_N02 | L1_R223/N02 | a2ef06f20181 / fcb3256d75db |
| B224 | B224.L164 / B224.L166 | L4_R223/case_N02 | L4_R223/N02 | 73f41e142d51 / 7b8fabe7adf0 |
| B224 | B224.L154 / B224.L157 | L1_R223/case_N03 | L1_R223/N03 | a9356edbdb2b / 1c4f8453015a |
| B224 | B224.L164 / B224.L167 | L4_R223/case_N03 | L4_R223/N03 | a2882fa74d35 / 143bc57b9258 |
| B224 | B224.L154 / B224.L158 | L1_R223/case_N04 | L1_R223/N04 | 892af1bdfbef / 0e122272963f |
| B224 | B224.L164 / B224.L168 | L4_R223/case_N04 | L4_R223/N04 | 4ef8b3ee814a / 137c4c5c79a3 |
| B224 | B224.L154 / B224.L159 | L1_R223/case_N05 | L1_R223/N05 | ba82d30d5610 / ca3df485921d |
| B224 | B224.L164 / B224.L169 | L4_R223/case_N05 | L4_R223/N05 | 1ee434d2ddcd / 3f8071d07ed8 |
| B224 | B224.L154 / B224.L160 | L1_R223/case_N06 | L1_R223/N06 | d8914e1e83ad / 443d012ad57c |
| B224 | B224.L164 / B224.L170 | L4_R223/case_N06 | L4_R223/N06 | 79875088cfab / 3aaeac650b19 |
| B224 | B224.L154 / B224.L161 | L1_R223/case_N07 | L1_R223/N07 | bb3efc865649 / 68cefc4eeb65 |
| B224 | B224.L164 / B224.L171 | L4_R223/case_N07 | L4_R223/N07 | 9f012299ce54 / 46df7004ccf5 |
| B224 | B224.L154 / B224.L162 | L1_R223/case_N08 | L1_R223/N08 | 416fb7b12d60 / 46808422e045 |
| B224 | B224.L164 / B224.L172 | L4_R223/case_N08 | L4_R223/N08 | 7dab92a842dd / b58a44471915 |

本席首登 CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01，保持开放。后继补录须从 D232 L4120 保留各旧键及其所属根，分别定位原 DOT 的箭头、原属性拼写、类型与值、含尾行指纹，再核四组及 224 修 223 的合成汇总。B225 和 B227–232 的 case_ 拼法按各自实际属性保留。

## R232-02 的授权原句与首笔

C302 L433 明列“引用上段须切实质句及含尾指纹”。上段 L431 是一条完整的授权与同次证据条件，L432 是空行，L433 有独立的作者办理要求。单独切 C302 L431 得 280/1/0/0、SHA d5f2a330a267。D232 和 FIRST232 登记的 C302.L431-433 为 844/3/0/0、SHA 22437da444a2。两份原件的 source_ranges 中均只有这个三行键覆盖 L431，全文均没有前一个单行指纹。

| 实际消费处 | 声明及原范围 | 原签或覆盖窗 |
| --- | --- | --- |
| FIRST232 L96 /related_prior_scope/source | 字符串 C302.L431-433 | L32295–32305 原登记和摘要，首笔 SHA 6df8bd761016 |
| D232 L39 /new_technical_gap/related_prior_scope/source | 同一字符串 | L40 的投影指向 FIRST232 L23–97 |
| D232 L4139 /prior_scope_comparison/authorized_scope | 同一字符串 | D232 L3562 的 /source_ranges/C302.L431-433 |
| C302 @ eedaccd8a4c3 | 原句 L431 d5f2a330a267 | 办理要求 L433 640b5f99f113，整件 SHA 2e006180d292 |

本席首登 CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02，保持开放。三行窗能定位原句，U232-01 已记载实际授权和所需证据。独立结清此文档差量须在后继件并列保留原首登、原三行窗与 C302 L431 精确起讫、含尾数量及摘要，并核实际消费键。U232-01 自身依技术原门单列。

## 十案与源码

对象固定于 time @ a039d9803ade。SCAN L293–299 在局部总线上赋 ops=&pci_root_ops。PCI L836、840、950–956 定义总线表指针、unsigned char 总线号和根读写签名。CM L75–78 绑定两个包装，CM L30–31 定义两张原始表指针。CM L33–51 是注释对照。PCI L1981 返回 int 0，包装将它赋给 unsigned int domain。

INIT L270–288 的活动路径先写 raw_pci_ops=C，在原扩展槽非空时返回，否则再写扩展槽为 C。type 判断位于注释。START L40 是调用文字，INIT L326–327 属于另一赋表位置。C 的成员由 INIT L88–91 决定。CM L53–62 与 64–73 顺序检查域、偏移、基础槽，再按需看扩展槽，直接透传回调的 int 或本地 -EINVAL。ERR L28 定义 22。RAW L118–126 确定六个形参，Y L19 与 UX L27 确定 u32 的底层类型。

A 从安装、根入口和短路条件向终点推导；B 先按安装后可用性和偏移判定三个返回来源，再倒推必经的前驱。两次各自从字节解析，A 逐行取 YAML，B 先定位真实箭头再解两层转义的案属性。每案的 bus 为 i，devfn 为 2i，读时末参是 &R_i，写时是 1000+i。形参位置依次为 unsigned int、unsigned int、unsigned int、int、int、u32 * 或 u32。C 各实参的求值次序仍未指定。

| 案 | 方向、安装及前态 | 后态 | where/size | 所选槽与成员 | 实际六参（按签名） | int 返回与来源 | 实际边 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | R 保持 ["B","X"] | ["B","X"] | 0/4 | base B.read | 0 / 1 / 2 / 0 / 4 / &R_1 | 7 basic_callback | 04,06,07,09,13 |
| V02 | W 保持 ["B","X"] | ["B","X"] | 255/1 | base B.write | 0 / 2 / 4 / 255 / 1 / 1002 | -5 basic_callback | 05,06,07,09,13 |
| V03 | R 保持 [null,"X"] | [null,"X"] | 254/2 | ext X.read | 0 / 3 / 6 / 254 / 2 / &R_3 | 13 extended_callback | 04,06,07,10,11,14 |
| V04 | R 保持 [null,null] | [null,null] | 252/4 | local 无 | 无 | -22 local_-EINVAL | 04,06,07,10,12,15 |
| V05 | W 保持 ["B","X"] | ["B","X"] | 256/4 | ext X.write | 0 / 5 / 10 / 256 / 4 / 1005 | 0 extended_callback | 05,06,08,11,14 |
| V06 | W 保持 ["B",null] | ["B",null] | 256/4 | local 无 | 无 | -22 local_-EINVAL | 05,06,08,12,15 |
| V07 | R 安装 [null,null] | ["C","C"] | 252/4 | base pci_conf1_read | 0 / 7 / 14 / 252 / 4 / &R_7 | 9 basic_callback | 01,03,04,06,07,09,13 |
| V08 | W 安装 ["B","X"] | ["C","X"] | 256/2 | ext X.write | 0 / 8 / 16 / 256 / 2 / 1008 | -22 extended_callback | 01,02,05,06,08,11,14 |
| V09 | R 安装 ["B",null] | ["C","C"] | 512/1 | ext pci_conf1_read | 0 / 9 / 18 / 512 / 1 / &R_9 | 3 extended_callback | 01,03,04,06,08,11,14 |
| V10 | W 安装 [null,"X"] | ["C","X"] | 16/4 | base pci_conf1_write | 0 / 10 / 20 / 16 / 4 / 1010 | 11 basic_callback | 01,02,05,06,07,09,13 |

V02 在 255 命中基础槽，V05 在 256 直接走扩展。V03 低偏移遇空基础槽后选 X。V07 和 V09 两槽同指 C，各从不同槽位读到成员。V04 的 R_4 仍为 4，V08 则把 u32 的 1008 传给 X.write，两者都有 int -22。四次实际读回调其后 R_i 的值未知。全部有效回调八次，有八次 bus->number 取值；两次本地终点没有这个表达式。

按 C 表达式计数，域比较 10、偏移比较 10、基础条件读 6、基础成员前再次读槽 4、扩展路由条件读 6、扩展成员前再次读槽 4、安装条件读扩展槽 4。基础写 4，扩展写 2、保留 2。读写根成员各 5，来源为基础 4、扩展 4、本地 2。

## 两图各自 150 格与三样手算

| 原边 | 方向 | A 定义行 | B 箭头行 | 十案经过数 | 两图所见候选出处 |
| --- | --- | --- | --- | --- | --- |
| E01 | init → base_installed | 36 | 38 | 4 | INIT.L270-277 |
| E02 | base_installed → ext_kept | 37 | 49 | 2 | INIT.L278-279 |
| E03 | base_installed → ext_installed | 38 | 60 | 2 | INIT.L278、INIT.L284-285 |
| E04 | root_read → domain | 39 | 71 | 5 | CM.L53、CM.L56、CM.L76、PCI.L1981 |
| E05 | root_write → domain | 40 | 82 | 5 | CM.L64、CM.L67、CM.L77、PCI.L1981 |
| E06 | domain → offset_test | 41 | 93 | 10 | CM.L57、CM.L68 |
| E07 | offset_test → base_test | 42 | 104 | 6 | CM.L57、CM.L68 |
| E08 | offset_test → ext_test | 43 | 115 | 4 | CM.L57、CM.L59、CM.L68、CM.L70 |
| E09 | base_test → base_call | 44 | 126 | 4 | CM.L57-58、CM.L68-69 |
| E10 | base_test → ext_test | 45 | 137 | 2 | CM.L57、CM.L59、CM.L68、CM.L70 |
| E11 | ext_test → ext_call | 46 | 148 | 4 | CM.L59-60、CM.L70-71 |
| E12 | ext_test → local_error | 47 | 159 | 2 | CM.L59、CM.L61、CM.L70、CM.L72、ERR.L28 |
| E13 | base_call → return_int | 48 | 170 | 4 | CM.L58、CM.L69 |
| E14 | ext_call → return_int | 49 | 181 | 4 | CM.L60、CM.L71 |
| E15 | local_error → return_int | 50 | 192 | 2 | CM.L61、CM.L72、ERR.L28 |

令 i、j 从 1 起。A232 实格行是 52+16(i−1)+j，B232 属性行是 38+11(j−1)+i；两图签名在 A212 和 B35。两图各为 150/60/90/60，三样各为 45/20/25/20。手算 V04 为 04/06/07/10/12/15，V07 为 01/03/04/06/07/09/13，V08 为 01/02/05/06/08/11/14。零格逐一核实际读写、实参、终点与实际源为空，另核具体跳过原因。

| 案 | 边 | 方向 | A 行 | B 箭头／属性 | 经过 | 终点或跳过原因 | A／B 原格值 SHA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V04 | E01 | init → base_installed | L101 | L38 / L42 | 0 | 题设本案不调用安装体 | 2c48d4bef306 / 2c48d4bef306 |
| V04 | E02 | base_installed → ext_kept | L102 | L49 / L53 | 0 | 题设本案不调用安装体 | 1115b8869043 / 1115b8869043 |
| V04 | E03 | base_installed → ext_installed | L103 | L60 / L64 | 0 | 题设本案不调用安装体 | ed5ff85a26ae / ed5ff85a26ae |
| V04 | E04 | root_read → domain | L104 | L71 / L75 | 1 | 中间步 | 30fc2f86a90c / 30fc2f86a90c |
| V04 | E05 | root_write → domain | L105 | L82 / L86 | 0 | 本案只调根读成员 | 6134eeac0959 / 6134eeac0959 |
| V04 | E06 | domain → offset_test | L106 | L93 / L97 | 1 | 中间步 | 32f3e10c697b / 32f3e10c697b |
| V04 | E07 | offset_test → base_test | L107 | L104 / L108 | 1 | 中间步 | 6178b9bc3f92 / 6178b9bc3f92 |
| V04 | E08 | offset_test → ext_test | L108 | L115 / L119 | 0 | 低偏移先走基础槽条件 | abfda27e9627 / abfda27e9627 |
| V04 | E09 | base_test → base_call | L109 | L126 / L130 | 0 | 基础槽条件求值为空 | 041ccf2bbe5f / 041ccf2bbe5f |
| V04 | E10 | base_test → ext_test | L110 | L137 / L141 | 1 | 中间步 | 5ca7a6032cf8 / 5ca7a6032cf8 |
| V04 | E11 | ext_test → ext_call | L111 | L148 / L152 | 0 | 扩展槽条件为空 | 3c9f112ec0b9 / 3c9f112ec0b9 |
| V04 | E12 | ext_test → local_error | L112 | L159 / L163 | 1 | 中间步 | 824a0306a6c2 / 824a0306a6c2 |
| V04 | E13 | base_call → return_int | L113 | L170 / L174 | 0 | 本案返回来源是 local_-EINVAL | d4dd188ce766 / d4dd188ce766 |
| V04 | E14 | ext_call → return_int | L114 | L181 / L185 | 0 | 本案返回来源是 local_-EINVAL | 4d08ef03623f / 4d08ef03623f |
| V04 | E15 | local_error → return_int | L115 | L192 / L196 | 1 | int -22 local_-EINVAL | 2c9ca1e00d84 / 2c9ca1e00d84 |
| V07 | E01 | init → base_installed | L149 | L38 / L45 | 1 | 中间步 | dcbe045dbb09 / dcbe045dbb09 |
| V07 | E02 | base_installed → ext_kept | L150 | L49 / L56 | 0 | 扩展前态为空，转至补装 | 51393c9f5cbd / 51393c9f5cbd |
| V07 | E03 | base_installed → ext_installed | L151 | L60 / L67 | 1 | void None pci_direct_init | 78f14ccf37c2 / 78f14ccf37c2 |
| V07 | E04 | root_read → domain | L152 | L71 / L78 | 1 | 中间步 | e98ec85cbdae / e98ec85cbdae |
| V07 | E05 | root_write → domain | L153 | L82 / L89 | 0 | 本案只调根读成员 | 97b562773166 / 97b562773166 |
| V07 | E06 | domain → offset_test | L154 | L93 / L100 | 1 | 中间步 | cddffd50838d / cddffd50838d |
| V07 | E07 | offset_test → base_test | L155 | L104 / L111 | 1 | 中间步 | f1a1a75f2df1 / f1a1a75f2df1 |
| V07 | E08 | offset_test → ext_test | L156 | L115 / L122 | 0 | 低偏移先走基础槽条件 | a4a28ac64be9 / a4a28ac64be9 |
| V07 | E09 | base_test → base_call | L157 | L126 / L133 | 1 | 中间步 | 99b1057e4e78 / 99b1057e4e78 |
| V07 | E10 | base_test → ext_test | L158 | L137 / L144 | 0 | 基础槽非空且已选择其成员 | a89712c2d177 / a89712c2d177 |
| V07 | E11 | ext_test → ext_call | L159 | L148 / L155 | 0 | 基础槽已选，未求扩展条件 | 05b06d25f1cb / 05b06d25f1cb |
| V07 | E12 | ext_test → local_error | L160 | L159 / L166 | 0 | 基础槽已选，未求扩展条件 | e065cef3db72 / e065cef3db72 |
| V07 | E13 | base_call → return_int | L161 | L170 / L177 | 1 | int 9 basic_callback | 1586a3a4da05 / 1586a3a4da05 |
| V07 | E14 | ext_call → return_int | L162 | L181 / L188 | 0 | 本案返回来源是 basic_callback | 9b734d175c46 / 9b734d175c46 |
| V07 | E15 | local_error → return_int | L163 | L192 / L199 | 0 | 本案返回来源是 basic_callback | 117636f4df3b / 117636f4df3b |
| V08 | E01 | init → base_installed | L165 | L38 / L46 | 1 | 中间步 | 52284d4e9381 / 52284d4e9381 |
| V08 | E02 | base_installed → ext_kept | L166 | L49 / L57 | 1 | void None pci_direct_init | 243b78388e63 / 243b78388e63 |
| V08 | E03 | base_installed → ext_installed | L167 | L60 / L68 | 0 | 扩展前态非空，在保留分支返回 | d1307000668d / d1307000668d |
| V08 | E04 | root_read → domain | L168 | L71 / L79 | 0 | 本案只调根写成员 | ace174525ef4 / ace174525ef4 |
| V08 | E05 | root_write → domain | L169 | L82 / L90 | 1 | 中间步 | 50e5f7ede9c6 / 50e5f7ede9c6 |
| V08 | E06 | domain → offset_test | L170 | L93 / L101 | 1 | 中间步 | c1a42c514d2f / c1a42c514d2f |
| V08 | E07 | offset_test → base_test | L171 | L104 / L112 | 0 | 高偏移使基础槽条件短路 | 89e014d40c25 / 89e014d40c25 |
| V08 | E08 | offset_test → ext_test | L172 | L115 / L123 | 1 | 中间步 | ba2e92fd2d94 / ba2e92fd2d94 |
| V08 | E09 | base_test → base_call | L173 | L126 / L134 | 0 | 高偏移未求基础槽条件 | 92210214342a / 92210214342a |
| V08 | E10 | base_test → ext_test | L174 | L137 / L145 | 0 | 高偏移直接去扩展判断 | e95bf37c4189 / e95bf37c4189 |
| V08 | E11 | ext_test → ext_call | L175 | L148 / L156 | 1 | 中间步 | 11d93802f7d4 / 11d93802f7d4 |
| V08 | E12 | ext_test → local_error | L176 | L159 / L167 | 0 | 扩展槽条件非空 | a92837cc571e / a92837cc571e |
| V08 | E13 | base_call → return_int | L177 | L170 / L178 | 0 | 本案返回来源是 extended_callback | 277bb4a2a802 / 277bb4a2a802 |
| V08 | E14 | ext_call → return_int | L178 | L181 / L189 | 1 | int -22 extended_callback | 3175111081ab / 3175111081ab |
| V08 | E15 | local_error → return_int | L179 | L192 / L200 | 0 | 本案返回来源是 extended_callback | 9a1f1eaf1ed1 / 9a1f1eaf1ed1 |

M、T、D、E 的两图摘要及 FIRST232 的两图六样分别与已签原格复核。M、T、E 的十案结论分别对 A、B 的原案例做类型比较。

## 证据引文与整词检索

| 槽 | 文件与符号 | 定义 | 原引 | E 中起行 | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- | --- |
| Q01 | mykernel/arch/x86_64/pci/direct.c::pci_direct_init | INIT.L270-288 | INIT.L277-279 | 437 | 69/3/0/7 · 32e1b38cb3dd |
| Q02 | mykernel/arch/x86_64/pci/direct.c::pci_direct_init | INIT.L270-288 | INIT.L284-285 | 448 | 49/2/0/4 · 4fac9bfdf557 |
| Q03 | mykernel/drivers/pci/probe.c::myos_scan_pci_devices | SCAN.L289-302 | SCAN.L298 | 458 | 34/1/0/3 · 98d9a60993a2 |
| Q04 | mykernel/include/linux/device/pci.h::pci_domain_nr | PCI.L1981 | PCI.L1981 | 467 | 63/1/0/1 · 042ca82e0145 |
| Q05 | mykernel/drivers/pci/common.c::pci_read | CM.L53-62 | CM.L57-58 | 476 | 124/2/0/3 · cd4b8e0d03d0 |
| Q06 | mykernel/drivers/pci/common.c::pci_read | CM.L53-62 | CM.L59-61 | 486 | 119/3/0/4 · e9edbcf71594 |
| Q07 | mykernel/drivers/pci/common.c::pci_write | CM.L64-73 | CM.L68-69 | 497 | 125/2/0/3 · ebe7e70bba7b |
| Q08 | mykernel/drivers/pci/common.c::pci_write | CM.L64-73 | CM.L70-72 | 507 | 120/3/0/4 · 05f6efdba225 |

八槽都是 E 的正式原引，逐字匹配固定定义体及原缩进和行尾。M、T、A、B、D 各为 0/0/0，E 为 8/8/0，作者与本席各自的合计均为 8/8/0。

| 检索版本 | 范围 | pci_read | pci_write | pci_root_ops | raw_pci_ops | raw_pci_ext_ops | pci_direct_init | pci_domain_nr |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pre_230_lead @ 4196f1a33f6c | agent-workspace | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 |
| pre_231_lead @ cc53830f3725 | agent-workspace | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 |
| lead_G00 @ eedaccd8a4c3 | agent-workspace | 1/3 | 1/3 | 1/1 | 1/1 | 1/1 | 1/4 | 1/2 |
| pre_231_exec @ a17d072bca0f | agent-workspace | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 |
| exec_G00 @ 93e971b89b89 | agent-workspace | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 |
| time @ a039d9803ade | mykernel | 1/2 | 1/2 | 3/5 | 5/19 | 6/17 | 3/4 | 4/10 |

各格分别计文件数和命中行数。独立对每一个固定对象做整词搜索并比对原物理行。RAW 签名、CM 活动用法、CM 和 RAW 等处的注释分别取证；INIT L326 的真实另一赋表位置单列。旧 182、217、222 的合同范围各在 C252 L276、C287 L241–243、C292 L196–198。

## R231-01 的三条补正与 D00-231 独立决定

I231 L48–68 首登，L570 六列原签 SHA 3afedae4e0ab，L572 的 D00-231 判词 SHA 67ea11cb1e3e，L799 署名 SHA 834a12ce24c9。D230 L400 的 origin、D231 L408 的 range 与 D231 L27 的八键登记对象各自直接解出，原字符串类型为 str。原样窗并集按实际坐标去重。下表四数计候选、非零、零、经过。

| 原图 | 旧窗及 SHA | 旧字符串／登记对象值 SHA | 旧窗与旧并集 | 补后全窗及 SHA | 全图 | 三样及四数 |
| --- | --- | --- | --- | --- | --- | --- |
| A226 | A226.L50-151 · 993232c3f21f | 5cc40a9cda6d / a98c76258ca3 | 89/53/36/53 / 89/53/36/53 | A226.L55-152 · 68fc91667d4b | 90/54/36/54 | P02,P04,P05 · 30/19/11/19 |
| A227 | A227.L64-187 · a2ae9e47e23c | b77e2c46df59 / 8ee1ca19ab5c | 117/52/65/79 / 117/52/65/79 | A227.L61-187 · 062c80164c8b | 120/54/66/81 | V02,V04,V06 · 45/25/20/44 |
| A228 | A228.L54-151 · 327dfd03d2cb | 0e392f2b6a1f / 95c8512f747b | 79/60/19/60 / 79/60/19/60 | A228.L66-152 · f4ddb727ed82 | 80/61/19/61 | V02,V03,V06 · 30/23/7/23 |

| 原格 | 原键及物理行 | 原格类型、量、SHA | 经过字段与实值 SHA | 经过数 | 端点 | 含尾行 SHA |
| --- | --- | --- | --- | --- | --- | --- |
| A226 P09/E10 | /projections/P09/E10 L152 | dict[13] cc67e3904f1d | takes int 6b86b273ff34 | 1 | create_done → observed | 1c26d04463e4 |
| A227 V01/E01 | /cells/V01/E01 L61 | dict[7] c093c456561c | takes list 17ced5e40713 | 1 | entry → scan | c012d594c628 |
| A227 V01/E02 | /cells/V01/E02 L62 | dict[7] 214283e91e18 | takes list 4f53cda18c2b | 0 | scan → range | 14d99507f24c |
| A227 V01/E03 | /cells/V01/E03 L63 | dict[7] b3e3cc405172 | takes list e2ef31990ce0 | 1 | scan → done | 6118b22cda2c |
| A228 V08/E10 | /cells/V08/E10 L152 | dict[11] 233000f7aa34 | count int 6b86b273ff34 | 1 | margin → done | a5544a66213a |

A227 的 .takes 原值依次为一项序列、空列表、一项序列。三个端点由 A227 L44、45、46 的 tail/head 重开。A226 原键为 E1…E10，A228 原整数是 count。每一条补正的逐案、逐边与三样原坐标均可重算。D232 L4127 的三个原根与 L4141 尾签，T232 L32、E232 L32 和 M232 L38 的实际引用按写作次序复开，五格原值及经过字段类型、值指纹、取值及各件实际引用的原 A 窗相符。

R231-01 单项本次签闭。三处历史差量均已补足。D00-231 另签关闭，I231 L572 对应的开放文档集合只有 R231-01，本席逐项核其结清；继承的 R230-01、D00-230 依 231 具名原签已闭。D00-232 的两项新差量单列。

## 历史原图、修补和终点

| 原件 | 固定实格或箭头窗 | 窗 SHA | 原全图或合成全图 | 指定三样 | 补丁本身／三样 |
| --- | --- | --- | --- | --- | --- |
| A223 | A223.L48-126 | d86f97f6a5ad | 72/32/40/32 | 27/12/15/12 | 原题 |
| B223 | B223.L57-145 | c9ff5a3e23fa | 72/32/40/32 | 27/12/15/12 | 原题 |
| A224 | A224.L50-128 | 56d37c177e4b | 72/36/36/36 | 27/13/14/13 | 原题 |
| B224 | B224.L58-146 | 1e1c6911f992 | 72/36/36/36 | 27/13/14/13 | 原题 |
| A225 | A225.L45-123 | 54d0b343006f | 72/30/42/30 | 27/11/16/11 | 原题 |
| B225 | B225.L44-132 | 829ada72ed37 | 72/30/42/30 | 27/11/16/11 | 原题 |
| A226 | A226.L55-152 | 68fc91667d4b | 90/54/36/54 | 30/19/11/19 | 原题 |
| B226 | B226.L52-160 | fe2145bdf024 | 90/54/36/54 | 30/19/11/19 | 原题 |
| A227 | A227.L61-187 | 062c80164c8b | 120/54/66/81 | 45/25/20/44 | 原题 |
| B227 | B227.L52-186 | 1f4970f19188 | 120/54/66/81 | 45/25/20/44 | 原题 |
| A228 | A228.L66-152 | f4ddb727ed82 | 80/61/19/61 | 30/23/7/23 | 原题 |
| B228 | B228.L52-141 | e6571adaf476 | 80/61/19/61 | 30/23/7/23 | 原题 |
| A229 | A229.L71-199 | 32b41c81618f | 120/95/25/125 | 36/29/7/39 | 原题 |
| B229 | B229.L65-207 | 4511a9d1409b | 120/95/25/125 | 36/29/7/39 | 原题 |
| A230 | A230.L55-233 | 6cbc25edd492 | 168/74/94/81 | 42/19/23/22 | 原题 |
| B230 | B230.L39-220 | 5797ef285347 | 168/74/94/81 | 42/19/23/22 | 原题 |
| A231 | A231.L58-186 | 89f72fdff0e0 | 120/75/45/75 | 36/23/13/23 | 原题 |
| B231 | B231.L59-190 | d75858b36b36 | 120/75/45/75 | 36/23/13/23 | 原题 |
| A224_修223 | A224.L132-154 | fd360627b49d | 72/32/40/32 | 27/12/15/12 | 16/12/4/12 / 6/5/1/5 |
| B224_修223 | B224.L154-172 | cbf73d19b242 | 72/32/40/32 | 27/12/15/12 | 16/12/4/12 / 6/5/1/5 |

A223、B223 原样三案 N03/N06/N08。224 的两个补边按相同案号和原边替换 16 格，再与其余 56 格合算。A231 的 summary L31、签名 L187、全部实格 L58–186；B231 的 summary L31、签名 L32、箭头及案属性 L59–190。三样 V04/V06/V10 的 72 个坐标分别与 D231 L39–40、L44，FIRST231 和 E231 的已签入口核同。两份旧图各 40/40/15 次字段读取、成员写入零，三样各 36/23/13/23。

## 旧门、署名与 U232-01

逐一打开首次发布的 58 件、81 个技术根，依原序读取 1008 个字段。前 80 门有 988 字段，加 U231 的 20 字段。前 55 件共 448 个原签关联。对应 312 处原角色、730 处显式布尔或零空、106 处旁证、2 个父节点按实际原键验证；布尔、数值、空表、空列表、空值各按原类型。

| 限定技术 ID | 首次件及版本 | 原根定位 | 类型、原键数、值 SHA | D232 行 |
| --- | --- | --- | --- | --- |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | OD174 @ b1399c949365 | OD174.L51-67 /evidence_boundaries/0 | dict[10] 8f7f3b7c4389 | 3955 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | OD174 @ b1399c949365 | OD174.L68-82 /evidence_boundaries/1 | dict[10] dd82110248ee | 3956 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | OD175 @ 3221fd6694e9 | OD175.L527-546 /evidence_boundaries/0 | dict[11] f61fb0ce4690 | 3957 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | OD175 @ 3221fd6694e9 | OD175.L547-562 /evidence_boundaries/1 | dict[10] 47066cde47cb | 3958 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | OD176 @ bebc77514916 | OD176.L474-493 /evidence_boundaries/0 | dict[10] 54a253f60c28 | 3959 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | OD176 @ bebc77514916 | OD176.L494-508 /evidence_boundaries/1 | dict[10] 8df9cbf6797d | 3960 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | OD177 @ b96fa017a84c | OD177.L841-875 /evidence_boundaries/0 | dict[11] 8ca506a36211 | 3961 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | OD177 @ b96fa017a84c | OD177.L876-898 /evidence_boundaries/1 | dict[11] 9171b2985fd6 | 3962 |
| MyOS2:178:U178-01 | OD178 @ 44222d7c168a | OD178.L472-506 /evidence_boundaries/0 | dict[12] 2bd643613bef | 3963 |
| MyOS2:178:U178-02 | OD178 @ 44222d7c168a | OD178.L507-540 /evidence_boundaries/1 | dict[12] 116441e01f78 | 3964 |
| MyOS2:178:U178-03 | OD178 @ 44222d7c168a | OD178.L541-569 /evidence_boundaries/2 | dict[12] e72d0750ef4d | 3965 |
| MyOS2:178:U178-04 | OD178 @ 44222d7c168a | OD178.L570-602 /evidence_boundaries/3 | dict[12] bfa745a2b46e | 3966 |
| MyOS2:179:U179-01 | OD179 @ 6ffe327fdab7 | OD179.L733-773 /current_evidence_boundaries/0 | dict[11] 4a7a30f5305e | 3967 |
| MyOS2:179:U179-02 | OD179 @ 6ffe327fdab7 | OD179.L774-814 /current_evidence_boundaries/1 | dict[11] 39b9bd87383a | 3968 |
| MyOS2:180:U180-01 | OD180 @ 341c0ed276d6 | OD180.L507-545 /new_technical_items/0 | dict[11] 995ce3ec923b | 3969 |
| MyOS2:180:U180-02 | OD180 @ 341c0ed276d6 | OD180.L546-568 /new_technical_items/1 | dict[11] e924ed2b54f8 | 3970 |
| MyOS2:181:U181-01 | OD181 @ f604678d9ef1 | OD181.L799-853 /new_technical_gaps/0 | dict[12] 9c8e65a25001 | 3971 |
| MyOS2:181:U181-02 | OD181 @ f604678d9ef1 | OD181.L854-904 /new_technical_gaps/1 | dict[11] c7e1dbd6eae1 | 3972 |
| MyOS2:182:U182-01 | OD182 @ 792c5000c8c5 | OD182.L777-793 /new_technical_gaps/0 | dict[11] f9f47b6a7550 | 3973 |
| MyOS2:182:U182-02 | OD182 @ 792c5000c8c5 | OD182.L794-809 /new_technical_gaps/1 | dict[11] 3d3788020dbc | 3974 |
| MyOS2:183:U183-01 | OD183 @ e6afac9fce0a | OD183.L736-754 /new_technical_gaps/0 | dict[11] 0afb35d5afb4 | 3975 |
| MyOS2:183:U183-02 | OD183 @ e6afac9fce0a | OD183.L755-770 /new_technical_gaps/1 | dict[11] ca4b72d80ce2 | 3976 |
| MyOS2:184:U184-01 | OD184 @ 2c5f2b3a0c4c | OD184.L1088-1098 /new_technical_gaps/0 | dict[11] 8606b5863a0a | 3977 |
| MyOS2:184:U184-02 | OD184 @ 2c5f2b3a0c4c | OD184.L1099-1109 /new_technical_gaps/1 | dict[11] 722b5a6623c7 | 3978 |
| MyOS2:184:U184-03 | OD184 @ 2c5f2b3a0c4c | OD184.L1110-1120 /new_technical_gaps/2 | dict[11] f149f8e51306 | 3979 |
| MyOS2:185:U185-01 | OD185 @ 3e453ef865ee | OD185.L1869-1892 /new_technical_gaps/0 | dict[11] bb24931b2e8d | 3980 |
| MyOS2:185:U185-02 | OD185 @ 3e453ef865ee | OD185.L1893-1908 /new_technical_gaps/1 | dict[11] 1d3bf9bb6518 | 3981 |
| MyOS2:186:U186-01 | OD186 @ a920ec4d1014 | OD186.L3733-3748 /new_technical_gaps/0 | dict[11] 59eb2c2532dc | 3982 |
| MyOS2:186:U186-02 | OD186 @ a920ec4d1014 | OD186.L3749-3764 /new_technical_gaps/1 | dict[11] e186bf0abdf6 | 3983 |
| MyOS2:186:U186-03 | OD186 @ a920ec4d1014 | OD186.L3765-3781 /new_technical_gaps/2 | dict[11] 4616ba43d896 | 3984 |
| MyOS2:187:U187-01 | OD187 @ c7ec472fb901 | OD187.L908-923 /new_technical_gaps/0 | dict[11] b663144fe8c9 | 3985 |
| MyOS2:187:U187-02 | OD187 @ c7ec472fb901 | OD187.L924-939 /new_technical_gaps/1 | dict[11] 35096968716b | 3986 |
| MyOS2:188:U188-01 | OD188 @ 40460128d004 | OD188.L930-940 /new_technical_gaps/0 | dict[11] 38f414ec9979 | 3987 |
| MyOS2:188:U188-02 | OD188 @ 40460128d004 | OD188.L941-951 /new_technical_gaps/1 | dict[11] d2ef394cb780 | 3988 |
| MyOS2:189:U189-01 | OD189 @ e8a607809191 | OD189.L2126-2160 /new_technical_gaps/0 | dict[11] 637a16f5c419 | 3989 |
| MyOS2:189:U189-02 | OD189 @ e8a607809191 | OD189.L2161-2189 /new_technical_gaps/1 | dict[11] 5f438cc55ea1 | 3990 |
| MyOS2:190:U190-01 | OD190 @ 06c13a4e7176 | OD190.L913-928 /new_technical_gaps/0 | dict[11] b8d34f9f2787 | 3991 |
| MyOS2:190:U190-02 | OD190 @ 06c13a4e7176 | OD190.L929-943 /new_technical_gaps/1 | dict[11] 140f472a0385 | 3992 |
| MyOS2:191:U191-01 | OD191 @ bca848e9ff22 | OD191.L1920-1936 /new_technical_gaps/0 | dict[11] bb9c87e3c93e | 3993 |
| MyOS2:191:U191-02 | OD191 @ bca848e9ff22 | OD191.L1937-1951 /new_technical_gaps/1 | dict[11] 5e438a401f48 | 3994 |
| MyOS2:192:U192-01 | OD192 @ 5d728b2a17cd | OD192.L3353-3399 /new_technical_gaps/0 | dict[11] 27fa5756e9f5 | 3995 |
| MyOS2:192:U192-02 | OD192 @ 5d728b2a17cd | OD192.L3400-3434 /new_technical_gaps/1 | dict[11] a6d53dc8e1b7 | 3996 |
| MyOS2:193:U193-01 | OD193 @ 6d5a42f56122 | OD193.L266 /new_technical_gaps/0 | dict[11] 7706402024c7 | 3997 |
| MyOS2:194:U194-01 | OD194 @ 1c334a46913b | OD194.L315 /new_technical_gaps/0 | dict[11] 490b3f3690c5 | 3998 |
| MyOS2:195:U195-01 | OD195 @ 5609a30d6b6b | OD195.L233 /new_technical_gaps/0 | dict[11] a0cc8aa31ed4 | 3999 |
| MyOS2:196:U196-01 | OD196 @ c1f4a50dcee0 | OD196.L175 /new_technical_gaps/0 | dict[11] aedf8ebdd52e | 4000 |
| MyOS2:197:U197-01 | OD197 @ cc6afad68774 | OD197.L252 /new_technical_gaps/0 | dict[12] e8ee4ff11fdf | 4001 |
| MyOS2:198:U198-01 | OD198 @ b726e21576be | OD198.L418 /new_technical_gaps/0 | dict[14] 2513944c48ee | 4002 |
| MyOS2:199:U199-01 | OD199 @ e0e958f2f59d | OD199.L170 /new_technical_gaps/0 | dict[13] 343279a3e580 | 4003 |
| MyOS2:200:U200-01 | OD200 @ 1e3cea1b4afd | OD200.L166 /new_technical_gaps/0 | dict[9] 8b256f7bd3bd | 4004 |
| MyOS2:201:U201-01 | OD201 @ 98129d5da5ed | OD201.L174 /new_technical_gaps/0 | dict[10] 14e2fa89b303 | 4005 |
| MyOS2:202:U202-01 | OD202 @ 477102a8ac40 | OD202.L148 /new_technical_gaps/0 | dict[9] 29f61b4e34aa | 4006 |
| MyOS2:203:U203-01 | OD203 @ a057d8d960e4 | OD203.L152 /new_technical_gaps/0 | dict[11] 0bbd90029865 | 4007 |
| MyOS2:204:U204-01 | OD204 @ 37f4f7283f87 | OD204.L158 /new_technical_gaps/0 | dict[12] 1a4c5948d3ad | 4008 |
| MyOS2:205:U205-01 | OD205 @ 8a36a195b4bd | OD205.L167 /new_technical_gaps/0 | dict[12] 61720fa0d28d | 4009 |
| MyOS2:206:U206-01 | OD206 @ f0a53e9be8cc | OD206.L683 /new_technical_gaps/0 | dict[12] c32441ab899a | 4010 |
| MyOS2:207:U207-01 | OD207 @ b95a7b943914 | OD207.L1209-1328 /new_technical_gaps/0 | dict[10] 6845e27c2a60 | 4011 |
| MyOS2:208:U208-01 | OD208 @ 00c3e397cfe8 | OD208.L5841 /history_records/129 | dict[10] d33f818b71f6 | 4012 |
| MyOS2:209:U209-01 | OD209 @ c1aa06f3db5c | OD209.L1210 /new_technical_gaps/0 | dict[9] f1b39a7eff9f | 4013 |
| MyOS2:210:U210-01 | OD210 @ 70ec23a6e021 | OD210.L187 /new_technical_gaps/0 | dict[10] 004ea9dcd936 | 4014 |
| MyOS2:211:U211-01 | OD211 @ 65bdd0f9361d | OD211.L201 /new_technical_gap | dict[10] 8c43b93fa768 | 4015 |
| MyOS2:212:U212-01 | OD212 @ 3c125777367a | OD212.L505 /new_technical_gap | dict[11] fa51fb59e969 | 4016 |
| MyOS2:213:U213-01 | OD213 @ ec37b2660cd3 | OD213.L1976 /new_technical_gap | dict[10] db310495dc9a | 4017 |
| MyOS2:214:U214-01 | OD214 @ ab5082b86f47 | OD214.L3200 /new_technical_gap/gates | dict[10] 79308c4196e0 | 4018 |
| MyOS2:215:U215-01 | D215 @ db74f81d30f9 | D215.L4917 /new_technical_gap/gate | dict[10] b66822d9a2f5 | 4019 |
| MyOS2:216:U216-01 | D216 @ d4b4805b5cd6 | D216.L3735 /new_technical_gap | dict[11] 7b4d3df48b24 | 4020 |
| MyOS2:217:U217-01 | D217 @ aac6ed240413 | D217.L117 /new_technical_gap | dict[14] 60fb208fa4f6 | 4021 |
| MyOS2:218:U218-01 | D218 @ de0a3519c60a | D218.L461 /new_technical_gap | dict[15] a4b5f1e9db81 | 4022 |
| MyOS2:219:U219-01 | D219 @ 10f03c00a907 | D219.L469 /new_technical_gap | dict[15] 867cf2a232e8 | 4023 |
| MyOS2:220:U220-01 | D220 @ b66fb134d84a | D220.L118 /new_technical_gap | dict[15] a315c367aeaf | 4024 |
| MyOS2:221:U221-01 | D221 @ 9810123f7254 | D221.L302 /new_technical_gap | dict[20] 6f925db0a783 | 4025 |
| MyOS2:222:U222-01 | D222 @ bff88e261b48 | D222.L367 /new_technical_gap | dict[20] a6084042f26a | 4026 |
| MyOS2:223:U223-01 | D223 @ f87b6085b1a0 | D223.L395 /new_technical_gap | dict[22] 05a2b4941f9f | 4027 |
| MyOS2:224:U224-01 | D224 @ 1031eea0aeac | D224.L416 /new_technical_gap | dict[22] 73074900d600 | 4028 |
| MyOS2:225:U225-01 | D225 @ edd14796a535 | D225.L40 /new_technical_gap | dict[22] 1084b4edd2c7 | 4029 |
| MyOS2:226:U226-01 | D226 @ 24f58445072b | D226.L43 /new_technical_gap | dict[22] 211c5fea6056 | 4030 |
| MyOS2:227:U227-01 | D227 @ 4e2486c25b41 | D227.L41 /new_technical_gap | dict[20] 9251654122be | 4031 |
| MyOS2:228:U228-01 | D228 @ 653a77340578 | D228.L43 /new_technical_gap | dict[20] 03c696df0804 | 4032 |
| MyOS2:229:U229-01 | D229 @ bbab61ed8fc5 | D229.L44 /new_technical_gap | dict[20] b09ec91bb14f | 4033 |
| MyOS2:230:U230-01 | D230 @ a17d072bca0f | D230.L43 /new_technical_gap | dict[20] 0055965cf4e1 | 4034 |
| MyOS2:231:U231-01 | D231 @ 93e971b89b89 | D231.L44 /new_technical_gap | dict[20] 2e93a17c455e | 4035 |

D230 L384 中两条 D229 旧签项按列表顺序复开，列表值 SHA 9ac562890ca4。D231 L42、389、390 的索引对应 D229 L9–18 与 L397、D230 L9–18 与 L402 的实际十头键及七尾键。D231 自身取 L9–18 和 L411。U231 首时 09:14:53.262042、D231 签时 09:16:13.177820，两个时点独立。I231 原 205 签行 L366–570 含尾 SHA 40a74a984117，同轮 AD231 外层 L451–655。前 203 各复开 I230 L378–580、AD230 L462–664 及 D231 L49–251；后两条分别为 U231 与 R231 首签。

U232-01 首笔由 MYOS2-LEAD-002-CODEX-EXEC-92、实例 01a2b00e-34ab-7e13-8a97-2e14298714f9 以 gpt-6.2-sol / max、UNATTESTED 登记，上海时间 2026-12-26T10:06:28.313459+08:00。D232 L39 原 20 键 SHA b5d39ecf57b4 与 FIRST232 各原值相同，文件签时 2026-12-26T10:06:44.604115+08:00。两图已先签。author_closed 与 blocks_bounded_source_model 为 false，blocks_real_execution_inference 为 true。

182 的两门各看实际翻译单元或加载类别、类别分派与消费，217 看设备头字段与读数，222 看功能坐标、选择字和前缀。81 个旧门均逐原授权、缺证与重开条件核过。本笔的重开条件是 Owner 另授指定构建，并有同一次有效总线对象、实际根表绑定、选择前两槽身份、选中成员、真实六参、有类型返回与其直接消费者。82 门均保留技术待证。

## 各批冻结及审后原笔

| 批 | 作者冻结 | 独审后 | 作者原窗 | 六列签词 | 独审末签 |
| --- | --- | --- | --- | --- | --- |
| 216 | 89/6/66/161 | 94/3/66/163 | D216.L3480 | AD216.L311-473 | AD216.L477 |
| 217 | 94/3/67/164 | 97/3/67/167 | D217.L25 | AD217.L300-466 | AD217.L470 |
| 218 | 97/3/68/168 | 100/3/68/171 | D218.L202 | AD218.L322-492 | AD218.L496 |
| 219 | 100/3/69/172 | 103/3/69/175 | D219.L201 | AD219.L254-428 | AD219.L432 |
| 220 | 103/3/70/176 | 106/3/70/179 | D220.L33 | AD220.L371-549 | AD220.L557 |
| 221 | 106/3/71/180 | 109/2/71/182 | D221.L37 | AD221.L373-554 | AD221.L562 |
| 222 | 109/2/72/183 | 111/1/72/184 | D222.L39 | AD222.L405-588 | AD222.L738 |
| 223 | 111/1/73/185 | 112/1/73/186 | D223.L39 | AD223.L407-592 | AD223.L747 |
| 224 | 112/1/74/187 | 113/1/74/188 | D224.L38 | AD224.L425-612 | AD224.L790 |
| 225 | 113/1/75/189 | 114/1/75/190 | D225.L32 | AD225.L469-658 | AD225.L763 |
| 226 | 114/1/76/191 | 115/2/76/193 | D226.L337 | AD226.L455-647 | AD226.L772 |
| 227 | 115/2/77/194 | 117/1/77/195 | D227.L380 | AD227.L410-604 | AD227.L765 |
| 228 | 117/1/78/196 | 118/3/78/199 | D228.L389 | AD228.L467-665 | AD228.L868 |
| 229 | 118/3/79/200 | 121/1/79/201 | D229.L396 | I229.L489-689 | I229.L782 |
| 230 | 121/1/80/202 | 122/1/80/203 | D230.L401 | I230.L378-580 | I230.L677 |
| 231 | 122/1/81/204 | 123/1/81/205 | D231.L410 | I231.L366-570 | I231.L799 |

217 的启动与全文返回先后按 AD217 L189，218 起先读后取首次 G00 见 AD218 L214。232 作者冻结 123/1/82/206，本席审后 124/2/82/208。

## 逐限定 ID 的具名签词

| 限定 ID | 本次签词 | 前签／来源 | I231／AD231 原行或首笔 | D232 相关行 | 本次复核依据 |
| --- | --- | --- | --- | --- | --- |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-01 | 维持已闭 | 维持已闭 | 366 / 451 | 3739 | I231 L366 六列原签 f99b96a05f57 |
| CORE-KERNEL-DEVICE-NUMBER-FIELDS-181::R181-02 | 维持已闭 | 维持已闭 | 367 / 452 | 3740 | I231 L367 六列原签 789c4324992a |
| CORE-KERNEL-ENDIAN-ARITH-ARRAYS-173::R173-01 | 维持已闭 | 维持已闭 | 368 / 453 | 3741 | I231 L368 六列原签 0ce340fff6d7 |
| CORE-KERNEL-PACKED-BCD-174::R174-01 | 维持已闭 | 维持已闭 | 369 / 454 | 3742 | I231 L369 六列原签 a1d8a20ee266 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-01 | 维持已闭 | 维持已闭 | 370 / 455 | 3743 | I231 L370 六列原签 95a2f58bb238 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::R175-02 | 维持已闭 | 维持已闭 | 371 / 456 | 3744 | I231 L371 六列原签 4b7962a8e382 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-01 | 维持已闭 | 维持已闭 | 372 / 457 | 3745 | I231 L372 六列原签 bafe2b164d92 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::R176-02 | 维持已闭 | 维持已闭 | 373 / 458 | 3746 | I231 L373 六列原签 c0e227f79994 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-01 | 维持已闭 | 维持已闭 | 374 / 459 | 3747 | I231 L374 六列原签 f0caf40db0c0 |
| CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179::R179-02 | 维持已闭 | 维持已闭 | 375 / 460 | 3748 | I231 L375 六列原签 561c12591d42 |
| CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183::R183-01 | 维持已闭 | 维持已闭 | 376 / 461 | 3749 | I231 L376 六列原签 f6c663897cc2 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-01 | 维持已闭 | 维持已闭 | 377 / 462 | 3750 | I231 L377 六列原签 13e1bdf61c86 |
| CORE-KERNEL-TTY-POSITIONED-OUTPUT-184::R184-02 | 维持已闭 | 维持已闭 | 378 / 463 | 3751 | I231 L378 六列原签 8719cd982b4e |
| CORE-KERNEL-ERRNO-NAME-LOOKUP-185::R185-01 | 维持已闭 | 维持已闭 | 379 / 464 | 3752 | I231 L379 六列原签 8bb33b72bc9a |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-01 | 维持已闭 | 维持已闭 | 380 / 465 | 3753 | I231 L380 六列原签 805491da2ef3 |
| CORE-KERNEL-BITMAP-COMPLEMENT-186::R186-02 | 维持已闭 | 维持已闭 | 381 / 466 | 3754 | I231 L381 六列原签 393fb5519c2e |
| CORE-KERNEL-FAT-ALIAS-CHECKSUM-187::R187-01 | 维持已闭 | 维持已闭 | 382 / 467 | 3755 | I231 L382 六列原签 b2b0332cb0c1 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-01 | 维持已闭 | 维持已闭 | 383 / 468 | 3756 | I231 L383 六列原签 ad6b79185bbb |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-02 | 维持已闭 | 维持已闭 | 384 / 469 | 3757 | I231 L384 六列原签 3fa2e4924ec7 |
| CORE-KERNEL-ATA-IDENTIFY-CAPACITY-188::R188-03 | 维持已闭 | 维持已闭 | 385 / 470 | 3758 | I231 L385 六列原签 94624902bb57 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-01 | 维持已闭 | 维持已闭 | 386 / 471 | 3759 | I231 L386 六列原签 459d786531e3 |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-02 | 维持已闭 | 维持已闭 | 387 / 472 | 3760 | I231 L387 六列原签 aa82bcc53a0b |
| CORE-KERNEL-ATA-SECTOR-GEOMETRY-190::R190-03 | 维持已闭 | 维持已闭 | 388 / 473 | 3761 | I231 L388 六列原签 0859d2ab7e0b |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01 | 维持已闭 | 维持已闭 | 389 / 474 | 3762 | I231 L389 六列原签 75df0231bac3 |
| CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02 | 维持已闭 | 维持已闭 | 390 / 475 | 3763 | I231 L390 六列原签 b4415028c74f |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-01 | 维持已闭 | 维持已闭 | 391 / 476 | 3764 | I231 L391 六列原签 2dfc1c5bff6b |
| CORE-KERNEL-ATA-TASKFILE-ADDRESS-192::R192-02 | 维持已闭 | 维持已闭 | 392 / 477 | 3765 | I231 L392 六列原签 e075bdc34b77 |
| CORE-KERNEL-ATA-FLUSH-CAPABILITY-193::R193-01 | 维持已闭 | 维持已闭 | 393 / 478 | 3766 | I231 L393 六列原签 dcaa3aaef3f5 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-01 | 维持已闭 | 维持已闭 | 394 / 479 | 3767 | I231 L394 六列原签 5c1370907228 |
| CORE-KERNEL-ATA-PROTOCOL-CLASSIFICATION-194::R194-02 | 维持已闭 | 维持已闭 | 395 / 480 | 3768 | I231 L395 六列原签 399723087c9a |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-01 | 维持已闭 | 维持已闭 | 396 / 481 | 3769 | I231 L396 六列原签 2aea121ed2db |
| CORE-KERNEL-ATA-DIAGNOSTIC-CAPABILITIES-195::R195-02 | 维持已闭 | 维持已闭 | 397 / 482 | 3770 | I231 L397 六列原签 d430cca35c2c |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-01 | 维持已闭 | 维持已闭 | 398 / 483 | 3771 | I231 L398 六列原签 75aa7f437f6f |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-02 | 维持已闭 | 维持已闭 | 399 / 484 | 3772 | I231 L399 六列原签 dea057372d19 |
| CORE-KERNEL-ATA-SATA-FEATURE-VALIDITY-196::R196-03 | 维持已闭 | 维持已闭 | 400 / 485 | 3773 | I231 L400 六列原签 1c02a774389f |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-01 | 维持已闭 | 维持已闭 | 401 / 486 | 3774 | I231 L401 六列原签 1944800dd469 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-02 | 维持已闭 | 维持已闭 | 402 / 487 | 3775 | I231 L402 六列原签 82a58b9167e0 |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-03 | 维持已闭 | 维持已闭 | 403 / 488 | 3776 | I231 L403 六列原签 45ba43cb8b0f |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-04 | 维持已闭 | 维持已闭 | 404 / 489 | 3777 | I231 L404 六列原签 271ee6268efa |
| CORE-KERNEL-ATA-SCT-CAPABILITIES-197::R197-05 | 维持已闭 | 维持已闭 | 405 / 490 | 3778 | I231 L405 六列原签 57cbccd7f008 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-01 | 维持已闭 | 维持已闭 | 406 / 491 | 3779 | I231 L406 六列原签 a7db40e83075 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-02 | 维持已闭 | 维持已闭 | 407 / 492 | 3780 | I231 L407 六列原签 7ca4896e0e59 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-03 | 维持已闭 | 维持已闭 | 408 / 493 | 3781 | I231 L408 六列原签 7663104197c6 |
| CORE-KERNEL-ATA-STATUS-RETURNS-198::R198-04 | 维持已闭 | 维持已闭 | 409 / 494 | 3782 | I231 L409 六列原签 05bd3180bbee |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-01 | 维持已闭 | 维持已闭 | 410 / 495 | 3783 | I231 L410 六列原签 5354f14157ca |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-02 | 维持已闭 | 维持已闭 | 411 / 496 | 3784 | I231 L411 六列原签 0f3b80a6ddc2 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-03 | 维持已闭 | 维持已闭 | 412 / 497 | 3785 | I231 L412 六列原签 53ec79042435 |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-04 | 维持已闭 | 维持已闭 | 413 / 498 | 3786 | I231 L413 六列原签 8e1b4057cd9f |
| CORE-KERNEL-ATA-CACHE-SETTINGS-199::R199-05 | 维持已闭 | 维持已闭 | 414 / 499 | 3787 | I231 L414 六列原签 bb245acbd018 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-01 | 维持已闭 | 维持已闭 | 415 / 500 | 3788 | I231 L415 六列原签 22f5bc56b516 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 | 维持已闭 | 维持已闭 | 416 / 501 | 3789 | I231 L416 六列原签 5648e63e7574 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 | 维持已闭 | 维持已闭 | 417 / 502 | 3790 | I231 L417 六列原签 6143851a5bb1 |
| CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-04 | 维持已闭 | 维持已闭 | 418 / 503 | 3791 | I231 L418 六列原签 b4e944d8784a |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-01 | 维持已闭 | 维持已闭 | 419 / 504 | 3792 | I231 L419 六列原签 76a8ff8cd88f |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-02 | 维持已闭 | 维持已闭 | 420 / 505 | 3793 | I231 L420 六列原签 e16060eb5e1b |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-03 | 维持已闭 | 维持已闭 | 421 / 506 | 3794 | I231 L421 六列原签 fd0a54d130ed |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-04 | 维持已闭 | 维持已闭 | 422 / 507 | 3795 | I231 L422 六列原签 f1bae741f99d |
| CORE-KERNEL-COUNT-PAGE-ORDERS-201::R201-05 | 维持已闭 | 维持已闭 | 423 / 508 | 3796 | I231 L423 六列原签 c45528cf724b |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-01 | 维持已闭 | 维持已闭 | 424 / 509 | 3797 | I231 L424 六列原签 82edb565820d |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-02 | 维持已闭 | 维持已闭 | 425 / 510 | 3798 | I231 L425 六列原签 2657691512cb |
| CORE-KERNEL-CPU-IDENTITY-FIELDS-202::R202-03 | 维持已闭 | 维持已闭 | 426 / 511 | 3799 | I231 L426 六列原签 da7589395c64 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-01 | 维持已闭 | 维持已闭 | 427 / 512 | 3800 | I231 L427 六列原签 6a5d0c23e5fe |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-02 | 维持已闭 | 维持已闭 | 428 / 513 | 3801 | I231 L428 六列原签 927b04df7c07 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-03 | 维持已闭 | 维持已闭 | 429 / 514 | 3802 | I231 L429 六列原签 62b24408c417 |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-04 | 维持已闭 | 维持已闭 | 430 / 515 | 3803 | I231 L430 六列原签 3e61ee030ceb |
| CORE-KERNEL-CPU-CACHE-GEOMETRY-203::R203-05 | 维持已闭 | 维持已闭 | 431 / 516 | 3804 | I231 L431 六列原签 455d05ff6f49 |
| CORE-KERNEL-CPU-CAPABILITY-WORDS-204::R204-01 | 维持已闭 | 维持已闭 | 432 / 517 | 3805 | I231 L432 六列原签 c06b16f9d2bd |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-01 | 维持已闭 | 维持已闭 | 433 / 518 | 3806 | I231 L433 六列原签 e1a76135dd80 |
| CORE-KERNEL-DENTRY-TYPE-STATE-205::R205-02 | 维持已闭 | 维持已闭 | 434 / 519 | 3807 | I231 L434 六列原签 b61fe65bd223 |
| CORE-KERNEL-PACKED-BCD-174::U174-01 | 维持技术待证 | 维持技术待证 | 435 / 520 | 3808 | I231 L435 六列原签 e9ea77cbe742，OD174.L51-67 8f7f3b7c4389 |
| CORE-KERNEL-PACKED-BCD-174::U174-02 | 维持技术待证 | 维持技术待证 | 436 / 521 | 3809 | I231 L436 六列原签 3d7694b6f818，OD174.L68-82 dd82110248ee |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-01 | 维持技术待证 | 维持技术待证 | 437 / 522 | 3810 | I231 L437 六列原签 ecc39d7ff645，OD175.L527-546 f61fb0ce4690 |
| CORE-KERNEL-RTC-CALENDAR-FIELDS-175::U175-02 | 维持技术待证 | 维持技术待证 | 438 / 523 | 3811 | I231 L438 六列原签 506dfe808df6，OD175.L547-562 47066cde47cb |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-01 | 维持技术待证 | 维持技术待证 | 439 / 524 | 3812 | I231 L439 六列原签 74a373ed7950，OD176.L474-493 54a253f60c28 |
| CORE-KERNEL-WIDE-PRODUCT-SCALING-176::U176-02 | 维持技术待证 | 维持技术待证 | 440 / 525 | 3813 | I231 L440 六列原签 a92be52eccd2，OD176.L494-508 8df9cbf6797d |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-01 | 维持技术待证 | 维持技术待证 | 441 / 526 | 3814 | I231 L441 六列原签 e4ccdb14939e，OD177.L841-875 8ca506a36211 |
| CORE-KERNEL-INTEGER-ROUNDING-177::U177-02 | 维持技术待证 | 维持技术待证 | 442 / 527 | 3815 | I231 L442 六列原签 ef6af87fc279，OD177.L876-898 9171b2985fd6 |
| MyOS2:178:U178-01 | 维持技术待证 | 维持技术待证 | 443 / 528 | 3816 | I231 L443 六列原签 08d5d117344d，OD178.L472-506 2bd643613bef |
| MyOS2:178:U178-02 | 维持技术待证 | 维持技术待证 | 444 / 529 | 3817 | I231 L444 六列原签 6f9a62d86201，OD178.L507-540 116441e01f78 |
| MyOS2:178:U178-03 | 维持技术待证 | 维持技术待证 | 445 / 530 | 3818 | I231 L445 六列原签 948d2bf4da6b，OD178.L541-569 e72d0750ef4d |
| MyOS2:178:U178-04 | 维持技术待证 | 维持技术待证 | 446 / 531 | 3819 | I231 L446 六列原签 4e01a217d3a4，OD178.L570-602 bfa745a2b46e |
| MyOS2:179:U179-01 | 维持技术待证 | 维持技术待证 | 447 / 532 | 3820 | I231 L447 六列原签 b21060f4e75d，OD179.L733-773 4a7a30f5305e |
| MyOS2:179:U179-02 | 维持技术待证 | 维持技术待证 | 448 / 533 | 3821 | I231 L448 六列原签 1e645ac7dd26，OD179.L774-814 39b9bd87383a |
| MyOS2:180:U180-01 | 维持技术待证 | 维持技术待证 | 449 / 534 | 3822 | I231 L449 六列原签 25f55efd5e16，OD180.L507-545 995ce3ec923b |
| MyOS2:180:U180-02 | 维持技术待证 | 维持技术待证 | 450 / 535 | 3823 | I231 L450 六列原签 fc9cecaaa88d，OD180.L546-568 e924ed2b54f8 |
| MyOS2:181:U181-01 | 维持技术待证 | 维持技术待证 | 451 / 536 | 3824 | I231 L451 六列原签 7d7e31b31635，OD181.L799-853 9c8e65a25001 |
| MyOS2:181:U181-02 | 维持技术待证 | 维持技术待证 | 452 / 537 | 3825 | I231 L452 六列原签 953be4d7c0e6，OD181.L854-904 c7e1dbd6eae1 |
| MyOS2:182:U182-01 | 维持技术待证 | 维持技术待证 | 453 / 538 | 3826 | I231 L453 六列原签 f0e9824e5c71，OD182.L777-793 f9f47b6a7550 |
| MyOS2:182:U182-02 | 维持技术待证 | 维持技术待证 | 454 / 539 | 3827 | I231 L454 六列原签 ed04bdabe220，OD182.L794-809 3d3788020dbc |
| MyOS2:183:U183-01 | 维持技术待证 | 维持技术待证 | 455 / 540 | 3828 | I231 L455 六列原签 94aaad8843aa，OD183.L736-754 0afb35d5afb4 |
| MyOS2:183:U183-02 | 维持技术待证 | 维持技术待证 | 456 / 541 | 3829 | I231 L456 六列原签 d58fa77f2f80，OD183.L755-770 ca4b72d80ce2 |
| MyOS2:184:U184-01 | 维持技术待证 | 维持技术待证 | 457 / 542 | 3830 | I231 L457 六列原签 afb1383bf31e，OD184.L1088-1098 8606b5863a0a |
| MyOS2:184:U184-02 | 维持技术待证 | 维持技术待证 | 458 / 543 | 3831 | I231 L458 六列原签 0c5802f9d46a，OD184.L1099-1109 722b5a6623c7 |
| MyOS2:184:U184-03 | 维持技术待证 | 维持技术待证 | 459 / 544 | 3832 | I231 L459 六列原签 292b07f66de7，OD184.L1110-1120 f149f8e51306 |
| MyOS2:185:U185-01 | 维持技术待证 | 维持技术待证 | 460 / 545 | 3833 | I231 L460 六列原签 866de180bdee，OD185.L1869-1892 bb24931b2e8d |
| MyOS2:185:U185-02 | 维持技术待证 | 维持技术待证 | 461 / 546 | 3834 | I231 L461 六列原签 b99649692252，OD185.L1893-1908 1d3bf9bb6518 |
| MyOS2:186:U186-01 | 维持技术待证 | 维持技术待证 | 462 / 547 | 3835 | I231 L462 六列原签 be5eacbe776b，OD186.L3733-3748 59eb2c2532dc |
| MyOS2:186:U186-02 | 维持技术待证 | 维持技术待证 | 463 / 548 | 3836 | I231 L463 六列原签 3b8bb31104e8，OD186.L3749-3764 e186bf0abdf6 |
| MyOS2:186:U186-03 | 维持技术待证 | 维持技术待证 | 464 / 549 | 3837 | I231 L464 六列原签 ae1859b023b0，OD186.L3765-3781 4616ba43d896 |
| MyOS2:187:U187-01 | 维持技术待证 | 维持技术待证 | 465 / 550 | 3838 | I231 L465 六列原签 b57de7dcf65a，OD187.L908-923 b663144fe8c9 |
| MyOS2:187:U187-02 | 维持技术待证 | 维持技术待证 | 466 / 551 | 3839 | I231 L466 六列原签 cc774bf98ee1，OD187.L924-939 35096968716b |
| MyOS2:188:U188-01 | 维持技术待证 | 维持技术待证 | 467 / 552 | 3840 | I231 L467 六列原签 3bd6bc165609，OD188.L930-940 38f414ec9979 |
| MyOS2:188:U188-02 | 维持技术待证 | 维持技术待证 | 468 / 553 | 3841 | I231 L468 六列原签 5cef2f964bc5，OD188.L941-951 d2ef394cb780 |
| MyOS2:189:U189-01 | 维持技术待证 | 维持技术待证 | 469 / 554 | 3842 | I231 L469 六列原签 a5e598d4df57，OD189.L2126-2160 637a16f5c419 |
| MyOS2:189:U189-02 | 维持技术待证 | 维持技术待证 | 470 / 555 | 3843 | I231 L470 六列原签 d7d0308c3ca0，OD189.L2161-2189 5f438cc55ea1 |
| MyOS2:190:U190-01 | 维持技术待证 | 维持技术待证 | 471 / 556 | 3844 | I231 L471 六列原签 61eaf89c086e，OD190.L913-928 b8d34f9f2787 |
| MyOS2:190:U190-02 | 维持技术待证 | 维持技术待证 | 472 / 557 | 3845 | I231 L472 六列原签 0f587b7be0c2，OD190.L929-943 140f472a0385 |
| MyOS2:191:U191-01 | 维持技术待证 | 维持技术待证 | 473 / 558 | 3846 | I231 L473 六列原签 a6f67a8dbf27，OD191.L1920-1936 bb9c87e3c93e |
| MyOS2:191:U191-02 | 维持技术待证 | 维持技术待证 | 474 / 559 | 3847 | I231 L474 六列原签 8fd7e07fe657，OD191.L1937-1951 5e438a401f48 |
| MyOS2:192:U192-01 | 维持技术待证 | 维持技术待证 | 475 / 560 | 3848 | I231 L475 六列原签 0d5367944261，OD192.L3353-3399 27fa5756e9f5 |
| MyOS2:192:U192-02 | 维持技术待证 | 维持技术待证 | 476 / 561 | 3849 | I231 L476 六列原签 9898d50fcb94，OD192.L3400-3434 a6d53dc8e1b7 |
| MyOS2:193:U193-01 | 维持技术待证 | 维持技术待证 | 477 / 562 | 3850 | I231 L477 六列原签 99ca6da82768，OD193.L266 7706402024c7 |
| MyOS2:194:U194-01 | 维持技术待证 | 维持技术待证 | 478 / 563 | 3851 | I231 L478 六列原签 9118d4fc0a72，OD194.L315 490b3f3690c5 |
| MyOS2:195:U195-01 | 维持技术待证 | 维持技术待证 | 479 / 564 | 3852 | I231 L479 六列原签 3a30b069ef40，OD195.L233 a0cc8aa31ed4 |
| MyOS2:196:U196-01 | 维持技术待证 | 维持技术待证 | 480 / 565 | 3853 | I231 L480 六列原签 b87d386ad54c，OD196.L175 aedf8ebdd52e |
| MyOS2:197:U197-01 | 维持技术待证 | 维持技术待证 | 481 / 566 | 3854 | I231 L481 六列原签 965c528b2311，OD197.L252 e8ee4ff11fdf |
| MyOS2:198:U198-01 | 维持技术待证 | 维持技术待证 | 482 / 567 | 3855 | I231 L482 六列原签 48373044dd16，OD198.L418 2513944c48ee |
| MyOS2:199:U199-01 | 维持技术待证 | 维持技术待证 | 483 / 568 | 3856 | I231 L483 六列原签 9ada8a8fabe2，OD199.L170 343279a3e580 |
| MyOS2:200:U200-01 | 维持技术待证 | 维持技术待证 | 484 / 569 | 3857 | I231 L484 六列原签 fc1b42a24c04，OD200.L166 8b256f7bd3bd |
| MyOS2:201:U201-01 | 维持技术待证 | 维持技术待证 | 485 / 570 | 3858 | I231 L485 六列原签 ab63e23d5e84，OD201.L174 14e2fa89b303 |
| MyOS2:202:U202-01 | 维持技术待证 | 维持技术待证 | 486 / 571 | 3859 | I231 L486 六列原签 12ffda1cb2df，OD202.L148 29f61b4e34aa |
| MyOS2:203:U203-01 | 维持技术待证 | 维持技术待证 | 487 / 572 | 3860 | I231 L487 六列原签 17b998300f9b，OD203.L152 0bbd90029865 |
| MyOS2:204:U204-01 | 维持技术待证 | 维持技术待证 | 488 / 573 | 3861 | I231 L488 六列原签 5cfc3a571fe8，OD204.L158 1a4c5948d3ad |
| MyOS2:205:U205-01 | 维持技术待证 | 维持技术待证 | 489 / 574 | 3862 | I231 L489 六列原签 a2b2aa9e7a59，OD205.L167 61720fa0d28d |
| MyOS2:206:U206-01 | 维持技术待证 | 维持技术待证 | 490 / 575 | 3863 | I231 L490 六列原签 3025c72132e2，OD206.L683 c32441ab899a |
| MyOS2:207:U207-01 | 维持技术待证 | 维持技术待证 | 491 / 576 | 3864 | I231 L491 六列原签 b6eba8e7160b，OD207.L1209-1328 6845e27c2a60 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-01 | 维持已闭 | 维持已闭 | 492 / 577 | 3865 | I231 L492 六列原签 e0ea73f74abc |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-02 | 维持已闭 | 维持已闭 | 493 / 578 | 3866 | I231 L493 六列原签 ac3f324313d5 |
| CORE-KERNEL-SUPERBLOCK-STATFS-207::R207-03 | 维持已闭 | 维持已闭 | 494 / 579 | 3867 | I231 L494 六列原签 826d63264124 |
| MyOS2:208:U208-01 | 维持技术待证 | 维持技术待证 | 495 / 580 | 3868 | I231 L495 六列原签 4cceb108bed5，OD208.L5841 d33f818b71f6 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-01 | 维持已闭 | 维持已闭 | 496 / 581 | 3869 | I231 L496 六列原签 52dee19b7012 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-02 | 维持已闭 | 维持已闭 | 497 / 582 | 3870 | I231 L497 六列原签 87a09e242cc4 |
| CORE-KERNEL-TMPFS-INODE-CREATION-208::R208-03 | 维持已闭 | 维持已闭 | 498 / 583 | 3871 | I231 L498 六列原签 a329c5bc1ae6 |
| MyOS2:209:U209-01 | 维持技术待证 | 维持技术待证 | 499 / 584 | 3872 | I231 L499 六列原签 df3cd52cd4ed，OD209.L1210 f1b39a7eff9f |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-01 | 维持已闭 | 维持已闭 | 500 / 585 | 3873 | I231 L500 六列原签 8ff145e9e289 |
| CORE-KERNEL-DCACHE-DIRECTORY-CURSOR-209::R209-02 | 维持已闭 | 维持已闭 | 501 / 586 | 3874 | I231 L501 六列原签 59db8c771988 |
| MyOS2:210:U210-01 | 维持技术待证 | 维持技术待证 | 502 / 587 | 3875 | I231 L502 六列原签 dcf962116659，OD210.L187 004ea9dcd936 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-01 | 维持已闭 | 维持已闭 | 503 / 588 | 3876 | I231 L503 六列原签 fd0a0ea11f09 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-02 | 维持已闭 | 维持已闭 | 504 / 589 | 3877 | I231 L504 六列原签 9a332df3e606 |
| CORE-KERNEL-MOUNT-TREE-PATHWALK-210::R210-03 | 维持已闭 | 维持已闭 | 505 / 590 | 3878 | I231 L505 六列原签 cefee363382e |
| MyOS2:211:U211-01 | 维持技术待证 | 维持技术待证 | 506 / 591 | 3879 | I231 L506 六列原签 eaeee73357c6，OD211.L201 8c43b93fa768 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-01 | 维持已闭 | 维持已闭 | 507 / 592 | 3880 | I231 L507 六列原签 f4d2bc5dda76 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-02 | 维持已闭 | 维持已闭 | 508 / 593 | 3881 | I231 L508 六列原签 365b128f6393 |
| CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211::R211-03 | 维持已闭 | 维持已闭 | 509 / 594 | 3882 | I231 L509 六列原签 566404a1b2c9 |
| MyOS2:212:U212-01 | 维持技术待证 | 维持技术待证 | 510 / 595 | 3883 | I231 L510 六列原签 970998af5500，OD212.L505 fa51fb59e969 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-01 | 维持已闭 | 维持已闭 | 511 / 596 | 3884 | I231 L511 六列原签 958f83c4139e |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-02 | 维持已闭 | 维持已闭 | 512 / 597 | 3885 | I231 L512 六列原签 f3d4137d2ac6 |
| CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212::R212-03 | 维持已闭 | 维持已闭 | 513 / 598 | 3886 | I231 L513 六列原签 3b40f0b1c7e9 |
| MyOS2:213:U213-01 | 维持技术待证 | 维持技术待证 | 514 / 599 | 3887 | I231 L514 六列原签 d86ead77096c，OD213.L1976 db310495dc9a |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-01 | 维持已闭 | 维持已闭 | 515 / 600 | 3888 | I231 L515 六列原签 419c1cb871cd |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-02 | 维持已闭 | 维持已闭 | 516 / 601 | 3889 | I231 L516 六列原签 009fefc8c953 |
| CORE-KERNEL-CDEV-RANGE-MAP-213::R213-03 | 维持已闭 | 维持已闭 | 517 / 602 | 3890 | I231 L517 六列原签 4a076e3546f2 |
| MyOS2:214:U214-01 | 维持技术待证 | 维持技术待证 | 518 / 603 | 3891 | I231 L518 六列原签 03099857a55e，OD214.L3200 79308c4196e0 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-01 | 维持已闭 | 维持已闭 | 519 / 604 | 3892 | I231 L519 六列原签 10031907ff72 |
| CORE-KERNEL-HLIST-MEMBERSHIP-214::R214-02 | 维持已闭 | 维持已闭 | 520 / 605 | 3893 | I231 L520 六列原签 c9f5e698a2b3 |
| MyOS2:215:U215-01 | 维持技术待证 | 维持技术待证 | 521 / 606 | 3894 | I231 L521 六列原签 33d773874c15，D215.L4917 b66822d9a2f5 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-01 | 维持已闭 | 维持已闭 | 522 / 607 | 3895 | I231 L522 六列原签 158233114273 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-02 | 维持已闭 | 维持已闭 | 523 / 608 | 3896 | I231 L523 六列原签 b7f299a1af0e |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-03 | 维持已闭 | 维持已闭 | 524 / 609 | 3897 | I231 L524 六列原签 293dc5c0cc19 |
| CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04 | 维持已闭 | 维持已闭 | 525 / 610 | 3898 | I231 L525 六列原签 856981c48ab2 |
| MyOS2:216:U216-01 | 维持技术待证 | 维持技术待证 | 526 / 611 | 3899 | I231 L526 六列原签 212e6ce613c0，D216.L3735 7b4d3df48b24 |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01 | 维持已闭 | 维持已闭 | 527 / 612 | 3900 | I231 L527 六列原签 54e00b4675ec |
| CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02 | 维持已闭 | 维持已闭 | 528 / 613 | 3901 | I231 L528 六列原签 46c3cbde08bf |
| MyOS2:217:U217-01 | 维持技术待证 | 维持技术待证 | 529 / 614 | 3902 | I231 L529 六列原签 3160d2567031，D217.L117 60fb208fa4f6 |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-01 | 维持已闭 | 维持已闭 | 530 / 615 | 3903 | I231 L530 六列原签 bda97f850dad |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-02 | 维持已闭 | 维持已闭 | 531 / 616 | 3904 | I231 L531 六列原签 f24735d8e92d |
| CORE-KERNEL-PCI-HEADER-FIELDS-217::R217-03 | 维持已闭 | 维持已闭 | 532 / 617 | 3905 | I231 L532 六列原签 73d554bfbdcd |
| MyOS2:218:U218-01 | 维持技术待证 | 维持技术待证 | 533 / 618 | 3906 | I231 L533 六列原签 465d57bbc465，D218.L461 a4b5f1e9db81 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01 | 维持已闭 | 维持已闭 | 534 / 619 | 3907 | I231 L534 六列原签 c059aaf92395 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02 | 维持已闭 | 维持已闭 | 535 / 620 | 3908 | I231 L535 六列原签 efaf37320178 |
| CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03 | 维持已闭 | 维持已闭 | 536 / 621 | 3909 | I231 L536 六列原签 4591e86b6fd0 |
| MyOS2:219:U219-01 | 维持技术待证 | 维持技术待证 | 537 / 622 | 3910 | I231 L537 六列原签 e1f751c868b7，D219.L469 867cf2a232e8 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-01 | 维持已闭 | 维持已闭 | 538 / 623 | 3911 | I231 L538 六列原签 c71c9167f66b |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-02 | 维持已闭 | 维持已闭 | 539 / 624 | 3912 | I231 L539 六列原签 18d5456118a1 |
| CORE-KERNEL-UID-GID-PROJECTIONS-219::R219-03 | 维持已闭 | 维持已闭 | 540 / 625 | 3913 | I231 L540 六列原签 0dff839517da |
| MyOS2:220:U220-01 | 维持技术待证 | 维持技术待证 | 541 / 626 | 3914 | I231 L541 六列原签 0069510cdf2f，D220.L118 a315c367aeaf |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-01 | 维持已闭 | 维持已闭 | 542 / 627 | 3915 | I231 L542 六列原签 6b4db6b78e3a |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-02 | 维持已闭 | 维持已闭 | 543 / 628 | 3916 | I231 L543 六列原签 a138c90e0c9d |
| CORE-KERNEL-NICE-PRIORITY-SCALES-220::R220-03 | 维持已闭 | 维持已闭 | 544 / 629 | 3917 | I231 L544 六列原签 be8e49beb882 |
| MyOS2:221:U221-01 | 维持技术待证 | 维持技术待证 | 545 / 630 | 3918 | I231 L545 六列原签 c66d2d671c58，D221.L302 6f925db0a783 |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-01 | 维持已闭 | 维持已闭 | 546 / 631 | 3919 | I231 L546 六列原签 584cbfd6f4dd |
| CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221::R221-02 | 维持已闭 | 维持已闭 | 547 / 632 | 3920 | I231 L547 六列原签 9faa9a92d080 |
| MyOS2:222:U222-01 | 维持技术待证 | 维持技术待证 | 548 / 633 | 3921 | I231 L548 六列原签 33e3229b54b6，D222.L367 a6084042f26a |
| CORE-KERNEL-PCI-FUNCTION-COORDINATES-222::R222-01 | 维持已闭 | 维持已闭 | 549 / 634 | 3922 | I231 L549 六列原签 534ec78b1844 |
| MyOS2:223:U223-01 | 维持技术待证 | 维持技术待证 | 550 / 635 | 3923 | I231 L550 六列原签 9aa81dfc3998，D223.L395 05a2b4941f9f |
| CORE-KERNEL-PENDING-SIGNAL-SELECTION-223::R223-01 | 维持已闭 | 维持已闭 | 551 / 636 | 3924 | I231 L551 六列原签 7f2ca80fa05e |
| MyOS2:224:U224-01 | 维持技术待证 | 维持技术待证 | 552 / 637 | 3925 | I231 L552 六列原签 930973a2c968，D224.L416 73074900d600 |
| CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224::R224-01 | 维持已闭 | 维持已闭 | 553 / 638 | 3926 | I231 L553 六列原签 790c856ee9dd |
| MyOS2:225:U225-01 | 维持技术待证 | 维持技术待证 | 554 / 639 | 3927 | I231 L554 六列原签 6868f772ba03，D225.L40 1084b4edd2c7 |
| CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225::R225-01 | 维持已闭 | 维持已闭 | 555 / 640 | 3928 | I231 L555 六列原签 a709c3691189 |
| MyOS2:226:U226-01 | 维持技术待证 | 维持技术待证 | 556 / 641 | 3929 | I231 L556 六列原签 ea4aa44f8f04，D226.L43 211c5fea6056 |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-01 | 维持已闭 | 维持已闭 | 557 / 642 | 3930 | I231 L557 六列原签 fdcdb3c0e17a |
| CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226::R226-02 | 维持已闭 | 维持已闭 | 558 / 643 | 3931 | I231 L558 六列原签 4017c44fb9e3 |
| MyOS2:227:U227-01 | 维持技术待证 | 维持技术待证 | 559 / 644 | 3932 | I231 L559 六列原签 55dc2e91fd42，D227.L41 9251654122be |
| CORE-KERNEL-E820-MAP-LABELS-227::R227-01 | 维持已闭 | 维持已闭 | 560 / 645 | 3933 | I231 L560 六列原签 5011b40c5ae9 |
| MyOS2:228:U228-01 | 维持技术待证 | 维持技术待证 | 561 / 646 | 3934 | I231 L561 六列原签 17cfb800778b，D228.L43 03c696df0804 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-01 | 维持已闭 | 维持已闭 | 562 / 647 | 3935 | I231 L562 六列原签 71ca29779766 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-02 | 维持已闭 | 维持已闭 | 563 / 648 | 3936 | I231 L563 六列原签 10dffa333340 |
| CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228::R228-03 | 维持已闭 | 维持已闭 | 564 / 649 | 3937 | I231 L564 六列原签 27d0a578edaf |
| MyOS2:229:U229-01 | 维持技术待证 | 维持技术待证 | 565 / 650 | 3938 | I231 L565 六列原签 a78bb4a1f026，D229.L44 b09ec91bb14f |
| CORE-KERNEL-KTIME-ORDER-PREDICATES-229::R229-01 | 维持已闭 | 维持已闭 | 566 / 651 | 3939 | I231 L566 六列原签 42cd37929aa4 |
| MyOS2:230:U230-01 | 维持技术待证 | 维持技术待证 | 567 / 652 | 3940 | I231 L567 六列原签 1a1c7e48bc49，D230.L43 0055965cf4e1 |
| CORE-KERNEL-FAT-ENTRY-CURSOR-230::R230-01 | 维持已闭 | 本次签闭 | 568 / 653 | 3941 | I231 L568 六列原签 74f0c3752839 |
| MyOS2:231:U231-01 | 维持技术待证 | 本批新增技术待证 | 569 / 654 | 3942 | I231 L569 六列原签 4dc56768a90f，D231.L44 2e93a17c455e |
| CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231::R231-01 | 本次签闭 | 本批新增开放文档 | 570 / 655 | 3943 | I231 L570 六列原签 3afedae4e0ab，三图五格已独立复开 |
| MyOS2:232:U232-01 | 本批新增技术待证 | 独立首登 | FIRST232 L7 | 39–40 | 两图六样与 81 门差量，原根 b5d39ecf57b4 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-01 | 本批新增开放文档 | 本席首登 | 本审 R232-01 | 4120 | 四组 100 个登记属性名与 DOT 真实键不同 |
| CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232::R232-02 | 本批新增开放文档 | 本席首登 | 本审 R232-02 | 39、40、3562、4139 | 授权实质句 L431 的独立含尾指纹缺登 |

D00-231 独立签闭。D00-232 开放 R232-01 和 R232-02。232 审后 124 闭、2 文档开、82 技术待证，共 208。123 行维持已闭、1 行本次签闭、81 行维持技术待证、1 行本批新增技术待证、2 行本批新增开放文档。

## 实际发表、来源和本人阅读

MYOS2-A-X17 实例 01a291e4-a608-7b33-b178-45ff34624829 为唯一协调发表人，客户端 gpt-6.3-astra / ultra。作者在本轮实派为 MYOS2-LEAD-002-CODEX-EXEC-92，实例 01a2b00e-34ab-7e13-8a97-2e14298714f9，客户端 gpt-6.2-sol / max。302 合同设计签为 MYOS2-LEAD-002-CODEX-DESIGN-232，实例 01a2affc-cfc9-7b80-8748-dd50f1569288，客户端 gpt-6.2-astra / max。各端后端均为 UNATTESTED。Owner 在 X17 原生轮 01a2afdb-b5a9-7420-8285-46916593c667 发 231–235 五批原令。

G00 作者本人 09:57:37 取四 ref，执行旧树 2716 项、目标空。G04 执行 96d61c257a5b 唯一父 93e971b89b89，旧条目逐键保留，六项均为新增，总 1931663 字节。固定、活动 Contents 和 API Blob 的解码或 raw 回读双份均同 Git 对象。lead eedaccd8a4c3、time a039d9803ade、直接 master 265f8a5a04cd；四树非树条目各为 2085/2722/1107/1256。

X17 于 10:11:53 回读，作者本人 10:13:25 另次回读并于 10:13:57.161351 停笔，各为上海时间。PR16 issue 分页 69/0、评审 1/0、行评 0；PR17 issue 100/100/100/100/66/0、评审 30/0、行评 0。两 PR 正文与 G00 一致，旧评论四字段原值逐条核对，只多本次正式回执。正标记 750、负项 1999、定点评论 197 条。作者原回执在 [PR17](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8082137753)。

| 六件 | 字节 | 行 | Blob／SHA | 实际原签行 | 上海签时 | 源版本／切窗／类型索引 |
| --- | --- | --- | --- | --- | --- | --- |
| MANIFEST.md | 142864 | 449 | dc2efaff8cca / 61adad37b407 | 51 | 10:08:47.525934+08:00 | 65/298/230 |
| kernel-pci-root-ops-routing.md | 93519 | 311 | df1139d5339d / f1c90d17e283 | 34 | 10:08:44.419465+08:00 | 16/210/166 |
| facts-and-boundaries.yaml | 85294 | 212 | dd5e41c76aa5 / 156132c5f1c6 | 212 | 10:00:29.934210+08:00 | 10/47/0 |
| kernel-pci-root-ops-routing-paths.dot | 92809 | 203 | 7dc96a15eb1c / ca46a97b6c85 | 35 | 10:00:29.940096+08:00 | 10/47/0 |
| deferred-findings.yaml | 1386207 | 4141 | 850cb82bdc8b / 239a9e9833bb | 4141 | 10:06:44.604115+08:00 | 107/3587/3241 |
| evidence.md | 130970 | 514 | 2c4d394e2c64 / de2036aacfbf | 37 | 10:08:46.226522+08:00 | 30/281/168 |

六件加首笔共重开 170 种来源标识及 2997 项不同类型定位，逐件来源表及含尾物理窗均比对原始文件。D232 指定的实际属性键错误列于 R232-01。源声明中的范围摘要和 U232 实质句差量列于 R232-02。独审稿、六件以及公开摘要 P1 各零。适用 P9 静态项 1、2、3、4、5、7、8、9、11、13 分别核过，3、4 的正式文档差量保留；6、10、12 分别按无外部事实、代码差分及对话降级处理。项目运行及完整本地 P9 为 NOT_RUN。

| 逻辑固定件 | 版本 | 原件路径或名称 | Blob／SHA | B/LF/CR/TAB |
| --- | --- | --- | --- | --- |
| CM | a039d9803ade | mykernel/drivers/pci/common.c | 7269327c8910 / 4df8fe14f758 | 19874/737/0/976 |
| PCI | a039d9803ade | mykernel/include/linux/device/pci.h | ea7f708f9879 / 775cc51862f7 | 105777/2815/0/5672 |
| RAW | a039d9803ade | mykernel/arch/x86_64/include/asm/pci_x86.h | dc3b2d4513c5 / ddcd0ceceda0 | 7413/280/0/363 |
| INIT | a039d9803ade | mykernel/arch/x86_64/pci/direct.c | 53d75938617a / e5a72f016dd2 | 7251/328/0/277 |
| START | a039d9803ade | mykernel/arch/x86_64/pci/init.c | c8b8b87faea6 / e14abbb55b93 | 1261/52/0/32 |
| SCAN | a039d9803ade | mykernel/drivers/pci/probe.c | e808a2e9aa98 / 95278ad0ab1f | 8664/301/0/389 |
| ERR | a039d9803ade | mykernel/include/uapi/asm-generic/errno-base.h | 8705e60aee51 / 14ba3fde1b5a | 1665/42/0/176 |
| Y | a039d9803ade | mykernel/include/linux/kernel/asm-generic/int-ll64.h | 101d49bbd30f / e169e4f1c4f8 | 906/41/0/79 |
| UX | a039d9803ade | mykernel/include/uapi/asm-generic/int-ll64.h | 14802a5ae5f4 / 99eec9bd74a3 | 874/38/0/53 |
| C302 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md | a0c0ee3ff816 / 2e006180d292 | 71535/579/0/0 |
| A232 | 156132c5f1c6 | facts-and-boundaries.yaml | dd5e41c76aa5 / 156132c5f1c6 | 85294/212/0/0 |
| B232 | ca46a97b6c85 | kernel-pci-root-ops-routing-paths.dot | 7dc96a15eb1c / ca46a97b6c85 | 92809/203/0/0 |
| T232 | f1c90d17e283 | kernel-pci-root-ops-routing.md | df1139d5339d / f1c90d17e283 | 93519/311/0/0 |
| D232 | 239a9e9833bb | deferred-findings.yaml | 850cb82bdc8b / 239a9e9833bb | 1386207/4141/0/0 |
| E232 | de2036aacfbf | evidence.md | 2c4d394e2c64 / de2036aacfbf | 130970/514/0/29 |
| A226 | 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/facts-and-boundaries.yaml | 14adb0316843 / 3cda48268d48 | 104327/153/0/0 |
| A227 | 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/facts-and-boundaries.yaml | e68da1ed93f2 / a62995a3141f | 68266/188/0/0 |
| A228 | 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/facts-and-boundaries.yaml | a5f1fdca3e7f / 55bf8f229af5 | 44315/152/0/0 |
| CANARY | 3c5825d6b27c | canary-comparison.json | 005a58c1ee06 / 3c5825d6b27c | 2498/108/0/0 |
| TIME_FLAGS | a039d9803ade | mykernel/scripts/options_flags.cmake | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| DIRECT_FLAGS | 265f8a5a04cd | mykernel/scripts/options_flags.cmake | 6019436417ad / 67d64e8ae02f | 2658/84/0/87 |
| HIST_FLAGS | e8e60cd19540 | mykernel/scripts/options_flags.cmake | 69f129d529fe / fb42dce04a4a | 2546/78/0/83 |
| TIME_PANIC | a039d9803ade | mykernel/debug/panic.c | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| DIRECT_PANIC | 265f8a5a04cd | mykernel/debug/panic.c | 2e9d5b195559 / 08104a5fa836 | 6472/213/0/210 |
| HIST_PANIC | e8e60cd19540 | mykernel/debug/panic.c | a66882bf491d / 45f2862ffa29 | 6476/213/0/210 |
| AD231 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md | d450540538dd / 810d0b96f0c7 | 122642/884/0/0 |
| K231 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-vfs-inode-superblock-flags231-reviewed-pci-root-ops-routing232.md | fa721b30919b / 66e564a861ef | 12370/181/0/0 |
| I231 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md | 1ad0652a544d / ea0b80afdeaf | 118661/799/0/0 |
| GUIDE01 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | ddc6117ded77 / 199d80aca4e3 | 90690/610/0/0 |
| GUIDE02 | eedaccd8a4c3 | agent-workspace/README.md | 1deef3891013 / 3eacc59b473a | 4893/52/0/0 |
| GUIDE03 | eedaccd8a4c3 | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| GUIDE04 | eedaccd8a4c3 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | 10239/117/0/0 |
| GUIDE05 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | 4d22d565ab9e / 87611ad53e68 | 9294/108/0/0 |
| GUIDE06 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | a0156f00594d / 9fbdaf9a174b | 3542/41/0/0 |
| GUIDE07 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | 9a8b0d039cef / 3c4665950f27 | 3392/45/0/0 |
| GUIDE08 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | 6281/79/0/0 |
| GUIDE09 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | 3b92828411e5 / 4170527390d2 | 6476/68/0/0 |
| GUIDE10 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | ae8f04daa248 / e2f8e1ad062d | 4821/58/0/0 |
| GUIDE11 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | c84b0e04c524 / 256e51a561a5 | 5479/65/0/0 |
| GUIDE12 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | a66d24912f6f / 94610f2cbccc | 7060/68/0/0 |
| GUIDE13 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | 9ad1f8667620 / b48ecd092860 | 15159/140/0/0 |
| GUIDE14 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | 5f2b12f75534 / 078c013e797e | 4714/59/0/0 |
| GUIDE15 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | 56dddd4d796d / 15df133f06ce | 10466/67/0/0 |
| GUIDE16 | eedaccd8a4c3 | agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | 968a986742bb / 5663f6a293fe | 14981/122/0/0 |
| GUIDE17 | 016ab9422da4 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | 5118bd5f0696 / 747381e11a89 | 3703/17/0/0 |
| GUIDE18 | 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | adf45318ba17 / d93ef66c34dc | 8179/35/0/0 |
| GUIDE19 | 590e4eb16508 | reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | a2ba14792c3d / 2895ff5b585b | 4787/33/0/0 |
| GUIDE20 | b234c6c91a2e | current/behavior-guidance-entry.md | 881fd8c1076e / b6f90a7ded46 | 5777/49/0/0 |
| GUIDE21 | b234c6c91a2e | agent-guidance/model-registry.md | 0924de22a54d / d028276fd654 | 18054/94/0/0 |
| GUIDE22 | 273f02080353 | README.md | 03e50b9c9723 / 6470d9888f7e | 9030/44/0/0 |
| GUIDE23 | 273f02080353 | commands/receive-mnemosyne-handoff.md | 4db4a5ceaaff / 27c9c8ae49f3 | 5563/86/0/0 |
| GUIDE24 | 273f02080353 | current/human-approved-spec.md | 058bdbbe3ccb / 6565dda20b88 | 26857/272/0/0 |
| GUIDE25 | 273f02080353 | notes/registries/project-research-display-name-registry-v0.1.md | 725d789916fb / 44623fc0b5cd | 58846/595/0/0 |
| GUIDE26 | 590e4eb16508 | 07-review-kit.tar.gz!README.md | 674f0eddb672 / 2022395d8ee4 | 2607/19/0/0 |
| GUIDE27 | 590e4eb16508 | 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | bf1aa1bcdd26 / 8a04c2610fe0 | 7073/94/0/0 |
| GUIDE28 | 590e4eb16508 | 07-review-kit.tar.gz!FULL-RULES.md | f418cf329390 / c875594cc212 | 103946/572/0/0 |
| READ | c012362618fc | 第232批作者 read-ledger.json | 3071fb86c520 / c012362618fc | 19448/699/0/0 |
| FIXED_READ | 014cc43e22d1 | 第232批作者 fixed-reading.json | 9de8254b8a5e / 014cc43e22d1 | 4478/124/0/0 |
| CONV | 265f8a5a04cd | agent-workspace/conventions.md | ca21465d1319 / 78cf52c177ed | 6041/63/0/0 |
| PROTO | cc53830f3725 | agent-workspace/tasks/00-gpt-task-protocol-v2.md | ebb0e304cf48 / 3a38f239f4a8 | 10239/117/0/0 |
| RETRY | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | 2dd70d822b3b / a60f26834a71 | 6281/79/0/0 |
| OWNER | 77bca7c12242 | X17 原处 231 至 235 批 Owner 原令.json | eb9f804c7c56 / 77bca7c12242 | 1820/44/0/0 |
| DISPATCH | b524a4f36aca | 第232批作者实派 author.json | 505088620c8b / b524a4f36aca | 647/17/0/0 |
| G00 | 9783db49a85b | 第232批作者首次 G00 verified.json | 5c1027dd9097 / 9783db49a85b | 5345/285/0/0 |
| RELEASE_G04 | 0a9716c25e94 | 第231批裁定及302合同发表回读 verified.json | 685af4d88680 / 0a9716c25e94 | 5056/279/0/0 |
| I230 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md | ae1648cc8ec9 / 14c1d321eb04 | 85928/677/0/0 |
| AD230 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-ENTRY-CURSOR-230-review.md | b8d5866bdd9f / 314c8cd5b532 | 89696/761/0/0 |
| D231 | 93e971b89b89 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/deferred-findings.yaml | 9fb8afaa2820 / 8d2acea289e4 | 1645164/411/0/0 |
| FIRST231 | cb5b99874aa4 | U231-first-record.json | d812ad0e85cb / cb5b99874aa4 | 149097/6004/0/0 |
| OD174 | b1399c949365 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-packed-bcd-174/deferred-findings.yaml | c81b9a45724b / 398b6196d06c | 3411/84/0/0 |
| D229 | bbab61ed8fc5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/deferred-findings.yaml | fd3b4d568a2e / 5da6ab1ea563 | 1270950/397/0/0 |
| OD175 | 3221fd6694e9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-rtc-calendar-fields-175/deferred-findings.yaml | a66a6c581707 / 5ecce74e398f | 19412/562/0/0 |
| OD176 | bebc77514916 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-wide-product-scaling-176/deferred-findings.yaml | 77c1375c5c4a / 28dcd06f772c | 16324/511/0/0 |
| OD177 | b96fa017a84c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-integer-rounding-177/deferred-findings.yaml | 49c4f06742a6 / f79eb0bea32a | 25375/901/0/0 |
| OD178 | 44222d7c168a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bit-rotation-sign-extension-178/deferred-findings.yaml | c55110b0bba0 / e3422e41eb11 | 27938/952/0/0 |
| OD179 | 6ffe327fdab7 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uuid-guid-field-layout-179/deferred-findings.yaml | 0366cee79d7c / 1aa7483a310e | 27675/833/0/0 |
| OD180 | 341c0ed276d6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-elf-info-fields-180/deferred-findings.yaml | 441fb44a45b7 / f493b3e6e9e5 | 16136/568/0/0 |
| OD181 | f604678d9ef1 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-device-number-fields-181/deferred-findings.yaml | 3dc3a8a1770b / aa103613d1de | 31409/904/0/0 |
| OD182 | 792c5000c8c5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-class-dispatch-182/deferred-findings.yaml | e4507e5d6c53 / cc9d65f15dd7 | 33042/821/0/0 |
| OD183 | e6afac9fce0a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/deferred-findings.yaml | e9a32ec83af6 / f90cf6343285 | 35447/783/0/0 |
| OD184 | 2c5f2b3a0c4c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/deferred-findings.yaml | 54639bb4ce70 / ecb6348da76a | 47082/1135/0/0 |
| OD185 | 3e453ef865ee | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml | b0868cf01fcd / ac18921c7d91 | 62106/1921/0/0 |
| OD186 | a920ec4d1014 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml | 56094b21993c / f10fc78cfaee | 113657/3794/0/0 |
| OD187 | c7ec472fb901 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml | 9e1ff679245e / ccc0bdf06a36 | 43125/951/0/0 |
| OD188 | 40460128d004 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-identify-capacity-188/deferred-findings.yaml | a7234c53395b / 40c213b784e2 | 45338/955/0/0 |
| OD189 | e8a607809191 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/deferred-findings.yaml | cbf9e9cb4833 / 9a332a0f31e3 | 81932/2201/0/0 |
| OD190 | 06c13a4e7176 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sector-geometry-190/deferred-findings.yaml | d96df92b3c61 / 4c0e6b702b99 | 82973/945/0/0 |
| OD191 | bca848e9ff22 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | d4d815625f1d / e15fc8599a69 | 111371/1953/0/0 |
| OD192 | 5d728b2a17cd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/deferred-findings.yaml | 58841c9fb573 / b01ced01cebc | 156313/3443/0/0 |
| OD193 | 6d5a42f56122 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-flush-capability-193/deferred-findings.yaml | f88a0a4333ba / 63c4238d7a8d | 82024/266/0/0 |
| OD194 | 1c334a46913b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-protocol-classification-194/deferred-findings.yaml | f7244bcd63b3 / e1bf4828b866 | 72021/315/0/0 |
| OD195 | 5609a30d6b6b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-diagnostic-capabilities-195/deferred-findings.yaml | cf9118a9a75f / 920039973601 | 95214/233/0/0 |
| OD196 | c1f4a50dcee0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sata-feature-validity-196/deferred-findings.yaml | 6a73a3eb70f8 / b2bebf2b1a83 | 68588/175/0/0 |
| OD197 | cc6afad68774 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-sct-capabilities-197/deferred-findings.yaml | 76c29ce79ada / 0a54c8e9ff91 | 132481/252/0/0 |
| OD198 | b726e21576be | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-status-returns-198/deferred-findings.yaml | 2e987252e037 / fea5f53d413e | 100922/418/0/0 |
| OD199 | e0e958f2f59d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-cache-settings-199/deferred-findings.yaml | 7ec8b1f35322 / 638b82133d74 | 148153/170/0/0 |
| OD200 | 1e3cea1b4afd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml | beebd5fe6c80 / 6668aecdfb02 | 67022/166/0/0 |
| OD201 | 98129d5da5ed | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml | 3275c3664b30 / 54578677248f | 55956/174/0/0 |
| OD202 | 477102a8ac40 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-identity-fields-202/deferred-findings.yaml | 92c677039d6b / 2c80d3477f0d | 78317/149/0/0 |
| OD203 | a057d8d960e4 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-cache-geometry-203/deferred-findings.yaml | c5be26050255 / 24636fd04f4a | 124323/152/0/0 |
| OD204 | 37f4f7283f87 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cpu-capability-words-204/deferred-findings.yaml | 0c80e8b70623 / 0ac02c128bf1 | 121409/159/0/0 |
| OD205 | 8a36a195b4bd | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dentry-type-state-205/deferred-findings.yaml | 5c86e7df9055 / 617f39ab4f3c | 198741/167/0/0 |
| OD206 | f0a53e9be8cc | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fs-type-registry-206/deferred-findings.yaml | 82d096df3a93 / 18777c307309 | 405453/692/0/0 |
| OD207 | b95a7b943914 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-superblock-statfs-207/deferred-findings.yaml | 52d13a9cc2a1 / 1e38ed4e0226 | 588021/1328/0/0 |
| OD208 | 00c3e397cfe8 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tmpfs-inode-creation-208/deferred-findings.yaml | b57b7087955b / dda1739f0f24 | 364172/5850/0/0 |
| OD209 | c1aa06f3db5c | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-dcache-directory-cursor-209/deferred-findings.yaml | 688599f4a9fc / 8272de7c57d6 | 519924/1210/0/0 |
| OD210 | 70ec23a6e021 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-mount-tree-pathwalk-210/deferred-findings.yaml | e92eca9bbbae / 88d0507a6ab3 | 834185/187/0/0 |
| OD211 | 65bdd0f9361d | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml | d9c39d4bd39f / 7614e8786fd1 | 919946/201/0/0 |
| OD212 | 3c125777367a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml | 929aa725b8da / 94b0e5417ead | 789007/505/0/0 |
| OD213 | ec37b2660cd3 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml | 9353dd80a875 / f3fd0791c6dc | 586728/1976/0/0 |
| OD214 | ab5082b86f47 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml | 44c196272970 / 11a17f1313d4 | 922839/3213/0/0 |
| D215 | db74f81d30f9 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml | a7db623e07f0 / 57a495c5ff25 | 1721828/4930/0/0 |
| D216 | d4b4805b5cd6 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml | cbb2c3667c7d / 72272935a77f | 2152991/3771/0/0 |
| D217 | aac6ed240413 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/deferred-findings.yaml | 522770f17858 / c3314f23ade2 | 514834/127/0/0 |
| D218 | de0a3519c60a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-mode-attrs-218/deferred-findings.yaml | 34dcb3a025d1 / 97c844b52a87 | 392099/462/0/0 |
| D219 | 10f03c00a907 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/deferred-findings.yaml | 299336a5d1dc / 5a34a8435425 | 230627/469/0/0 |
| D220 | b66fb134d84a | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-nice-priority-scales-220/deferred-findings.yaml | 43586e51f037 / 94222f59b7f4 | 172681/118/0/0 |
| D221 | 9810123f7254 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-folio-extent-geometry-221/deferred-findings.yaml | 1e92fd7efea2 / d35909090da6 | 563231/303/0/0 |
| D222 | bff88e261b48 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-function-coordinates-222/deferred-findings.yaml | 6162a2c185ce / 0bf61f3694bb | 866918/369/0/0 |
| D223 | f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/deferred-findings.yaml | 62bc7bbd29f8 / 2ccea048c790 | 2582941/397/0/0 |
| D224 | 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/deferred-findings.yaml | 03eb91bfa6d5 / 1610699ef7b1 | 1593474/417/0/0 |
| D225 | edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/deferred-findings.yaml | 44f958b07364 / b84050d1fb73 | 1186135/377/0/0 |
| D226 | 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/deferred-findings.yaml | bd9fe22ce6c9 / 49286b5fe879 | 1721572/338/0/0 |
| FIRST226 | f87e69af1a46 | U226-first-record.json | 0b2f0e2d837e / f87e69af1a46 | 55719/2191/0/0 |
| D227 | 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/deferred-findings.yaml | aea4ec745128 / c9e509f884dc | 902952/381/0/0 |
| FIRST227 | 8a17a3dbced3 | U227-first-record.json | 34bbd2345f90 / 8a17a3dbced3 | 85384/3834/0/0 |
| D228 | 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/deferred-findings.yaml | 3dd9c3427c38 / f63fa756cd49 | 1100025/390/0/0 |
| FIRST228 | 9619a6a2ee68 | U228-first-record.json | 0fc9d70a8bc0 / 9619a6a2ee68 | 148559/6223/0/0 |
| D230 | a17d072bca0f | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/deferred-findings.yaml | 459cf9b5ac2b / 46d728d0b888 | 1578730/402/0/0 |
| AD216 | fb4ade2a42e6 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md | 5d0b2f18055f / 4a9b0044ed38 | 42797/477/0/0 |
| AD217 | 9f65da6ac127 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-HEADER-FIELDS-217-review.md | 9121304edeb8 / da68b0cb4214 | 45670/470/0/0 |
| AD218 | 4efb1ded810c | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-MODE-ATTRS-218-review.md | 436d056b89aa / b7edced5fecf | 46482/496/0/0 |
| AD219 | 4b8a76aaa23b | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-UID-GID-PROJECTIONS-219-review.md | f2c41e3637b9 / a7a79ac7fb59 | 51617/432/0/0 |
| AD220 | 0de5284423b3 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-NICE-PRIORITY-SCALES-220-review.md | 64be0b268f72 / 8367dae23244 | 60123/557/0/0 |
| AD221 | 2fd93f4a9be7 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FOLIO-EXTENT-GEOMETRY-221-review.md | 263cbabaad1c / e645cd2bb246 | 80930/562/0/0 |
| AD222 | d5076b113920 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-FUNCTION-COORDINATES-222-review.md | be1000e11558 / 2d680b93b7bb | 125652/738/0/0 |
| AD223 | 030112e58c5a | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PENDING-SIGNAL-SELECTION-223-review.md | 5e9a02bd6940 / 634155be48f0 | 139816/747/0/0 |
| AD224 | f7e839029ad0 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-FIRST-CLUSTER-FIELDS-224-review.md | 720915410e09 / a47587bce2f0 | 108295/790/0/0 |
| AD225 | 189fa8eb9d48 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-SIGNAL-MASK-WORD-EDITS-225-review.md | 5e72aa415134 / bd0f20c8d539 | 115277/763/0/0 |
| AD226 | f136ed264db4 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WORKQUEUE-IDLE-THRESHOLD-226-review.md | c1926bb0d6ab / eadfdf86a37e | 99768/772/0/0 |
| AD227 | 9f45df56fa73 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-E820-MAP-LABELS-227-review.md | be16a45c9bb1 / 523d7c2a97a5 | 116733/765/0/0 |
| AD228 | 4ebd588472de | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CLOCKSOURCE-CONVERSION-SPAN-228-review.md | 06d5971f2012 / 72cf842b7267 | 120484/868/0/0 |
| I229 | 4196f1a33f6c | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KTIME-ORDER-PREDICATES-229-review.md | 814dd452b816 / bf3a63f294f9 | 96363/782/0/0 |
| STOP231 | 35350bdde9fa | 第231批作者 author-stop.json | d3fbc9219047 / 35350bdde9fa | 3449/143/0/0 |
| A223 | f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/facts-and-boundaries.yaml | 76dc2f7e2855 / 85ecc6e13877 | 644647/136/0/0 |
| A224 | 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/facts-and-boundaries.yaml | b3039cec8ecd / c3a620e3bc2a | 324242/154/0/0 |
| A225 | edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/facts-and-boundaries.yaml | ac3ced3f9b49 / 471b56f40846 | 134553/125/0/0 |
| A229 | bbab61ed8fc5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/facts-and-boundaries.yaml | 57830d111610 / 5836e23da4f4 | 71789/199/0/0 |
| A230 | a17d072bca0f | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/facts-and-boundaries.yaml | ab639fdb29da / 5116dd453604 | 106386/233/0/0 |
| A231 | 93e971b89b89 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/facts-and-boundaries.yaml | 5d336f2b289e / da58d840a5ca | 123576/187/0/0 |
| E231 | 93e971b89b89 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/evidence.md | 9fa025dbfcd5 / 25124833fa41 | 92061/182/0/45 |
| B223 | f87b6085b1a0 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot | fefa87fcdca2 / cead844c6285 | 722678/162/0/0 |
| B224 | 1031eea0aeac | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot | 467724c2489a / f6c63a606845 | 370092/175/0/0 |
| B225 | edd14796a535 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-signal-mask-word-edits-225/kernel-signal-mask-word-edits-paths.dot | 79116dac9f26 / 9fbe032af91e | 150560/136/0/0 |
| B226 | 24f58445072b | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot | 0da279ca48d8 / ca428e74eb9e | 117563/162/0/0 |
| B227 | 4e2486c25b41 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-e820-map-labels-227/kernel-e820-map-labels-paths.dot | c366129cf989 / 92b930a12679 | 76069/187/0/0 |
| B228 | 653a77340578 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-clocksource-conversion-span-228/kernel-clocksource-conversion-span-paths.dot | 40adea97009d / 0b7ed8795478 | 48981/142/0/0 |
| B229 | bbab61ed8fc5 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ktime-order-predicates-229/kernel-ktime-order-predicates-paths.dot | 5c028e70db94 / 0d505ae747d8 | 80811/209/0/0 |
| B230 | a17d072bca0f | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-entry-cursor-230/kernel-fat-entry-cursor-paths.dot | 80668f1f5ce2 / 4975253fcf45 | 119274/221/0/0 |
| B231 | 93e971b89b89 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags-paths.dot | 134ce42624ab / 6205b33650f9 | 144096/191/0/0 |
| C301 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/301-kernel-vfs-inode-superblock-flags-contract.md | fc0133ef8a8f / 3981a2e6e5e9 | 49319/405/0/0 |
| M231 | 93e971b89b89 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/MANIFEST.md | 86d17a294ad7 / 253cc59c4086 | 137822/77/0/0 |
| T231 | 93e971b89b89 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-vfs-inode-superblock-flags-231/kernel-vfs-inode-superblock-flags.md | 7906175d682c / 04a35598582d | 69021/79/0/0 |
| FIRST232 | 6df8bd761016 | U232-first-record.json | 2b05065ae679 / 6df8bd761016 | 717073/34502/0/0 |
| NUMA | a039d9803ade | mykernel/arch/x86_64/pci/numachip.c | 53c122df670e / b639749b397f | 3167/127/0/104 |
| MMCFG | a039d9803ade | mykernel/arch/x86_64/pci/mmconfig_64.c | f9cdb87d35bb / 776dfcb19c47 | 3539/151/0/126 |
| ACCESS | a039d9803ade | mykernel/drivers/pci/access.c | 155667b09528 / 45685c61f76a | 16936/588/0/735 |
| C252 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md | c52b3fdee126 / 1d1782880b42 | 41953/367/0/0 |
| C287 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md | dc995d8c48d3 / 71b935743999 | 53800/368/0/0 |
| C292 | cc53830f3725 | agent-workspace/lead/MYOS2-LEAD-002/292-kernel-pci-function-coordinates-contract.md | 07697a8febaa / 2cc0622c606f | 90401/484/0/0 |

| 亲读项 | 实际固定版 | 实际含尾窗 | 整件／切片 SHA | 本人原生完整返回序号 |
| --- | --- | --- | --- | --- |
| GUIDE01 | eedaccd8a4c3 | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 85,111,116 |
| GUIDE02 | eedaccd8a4c3 | L1–52 | 3eacc59b473a / 3eacc59b473a | 116,121 |
| GUIDE03 | eedaccd8a4c3 | L1–63 | 78cf52c177ed / 78cf52c177ed | 121 |
| GUIDE04 | eedaccd8a4c3 | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 121 |
| GUIDE05 | eedaccd8a4c3 | L1–108 | 87611ad53e68 / 87611ad53e68 | 121 |
| GUIDE06 | eedaccd8a4c3 | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 121,126 |
| GUIDE07 | eedaccd8a4c3 | L1–45 | 3c4665950f27 / 3c4665950f27 | 126 |
| GUIDE08 | eedaccd8a4c3 | L1–79 | a60f26834a71 / a60f26834a71 | 126 |
| GUIDE09 | eedaccd8a4c3 | L1–68 | 4170527390d2 / 4170527390d2 | 126 |
| GUIDE10 | eedaccd8a4c3 | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 126 |
| GUIDE11 | eedaccd8a4c3 | L1–65 | 256e51a561a5 / 256e51a561a5 | 126 |
| GUIDE12 | eedaccd8a4c3 | L1–68 | 94610f2cbccc / 94610f2cbccc | 126,131 |
| GUIDE13 | eedaccd8a4c3 | L1–140 | b48ecd092860 / b48ecd092860 | 131 |
| GUIDE14 | eedaccd8a4c3 | L1–59 | 078c013e797e / 078c013e797e | 131 |
| GUIDE15 | eedaccd8a4c3 | L1–67 | 15df133f06ce / 15df133f06ce | 131,136 |
| GUIDE16 | eedaccd8a4c3 | L1–122 | 5663f6a293fe / 5663f6a293fe | 136 |
| GUIDE17 | 016ab9422da4 | L1–17 | 747381e11a89 / 747381e11a89 | 136 |
| GUIDE18 | 590e4eb16508 | L1–35 | d93ef66c34dc / d93ef66c34dc | 136,141 |
| GUIDE19 | 590e4eb16508 | L1–33 | 2895ff5b585b / 2895ff5b585b | 141 |
| GUIDE20 | b234c6c91a2e | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 141 |
| GUIDE21 | b234c6c91a2e | L1–94 | d028276fd654 / d028276fd654 | 141,146 |
| GUIDE22 | 273f02080353 | L1–44 | 6470d9888f7e / 6470d9888f7e | 146 |
| GUIDE23 | 273f02080353 | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 146 |
| GUIDE24 | 273f02080353 | L186–205 | 6565dda20b88 / 2bdde7d5727a | 146 |
| GUIDE25 | 273f02080353 | L445–595 | 44623fc0b5cd / cac638b16b60 | 146,151 |
| GUIDE26 | 590e4eb16508 | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 151 |
| GUIDE27 | 590e4eb16508 | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 151 |
| GUIDE28 | 590e4eb16508 | L1–572 | c875594cc212 / c875594cc212 | 151,156,161,166 |

本席 28 项共 13 段，逐段留进度、原生完整返回、另次确认。末段返回序号 166，终段确认 171；本人读账 SHA 415cdd029172。作者的 28 项、13 段，以及原件全文返回均在本人 G00 原生序号 257 之前。

| 同轮 lead 实件 | 含尾切片 | 本人原生序号 | 实际原文 SHA | 原生返回 UTC |
| --- | --- | --- | --- | --- |
| C302 | L1–214 | 179 | 715df91d1569 | 2026-12-26T02:17:11.645Z |
| C302 | L215–434 | 193 | 44c3bfb4f0e7 | 2026-12-26T02:17:25.601Z |
| C302 | L435–579 | 198 | c528dfb62df0 | 2026-12-26T02:17:30.021Z |
| AD231 | L1–259 | 205 | f3f27359f118 | 2026-12-26T02:17:34.615Z |
| AD231 | L260–444 | 210 | 053310094282 | 2026-12-26T02:17:38.698Z |
| AD231 | L445–658 | 215 | c697958c2c99 | 2026-12-26T02:17:42.877Z |
| AD231 | L659–884 | 220 | 385b0ff0468d | 2026-12-26T02:17:48.121Z |
| K231 | L1–181 | 179 | 66e564a861ef | 2026-12-26T02:17:11.645Z |

AD231 中 I231 唯一完整匹配，偏移 3981 字节、外层 L86–884，内层共 118661 B/799 LF。AD230 内 I230 为 3768 字节偏移和外层 L85–761。时点规约另核 CONV L6（35a326e1d050）、PROTO L22（face5cd8d85d）、RETRY L74（5b7332ae86e9）。

| 分支比对 | 本人比较后上海时刻 | T、直接 master、历史 HEAD 的原行 | T/H 与 M/H 四向各次 |
| --- | --- | --- | --- |
| flags | 2026-12-26T10:24:07.554844+08:00 | a039d9803ade L41 cbbe2a0a6613 / 265f8a5a04cd L41 cbbe2a0a6613 / e8e60cd19540 L40 c507a180ec1d | 1/1/0/0 / 1/1/0/0 |
| panic | 2026-12-26T10:24:07.564363+08:00 | a039d9803ade L79 fbc05cdd7f27 / 265f8a5a04cd L79 fbc05cdd7f27 / e8e60cd19540 L79 274d8814828a | 1/1/0/0 / 1/1/0/0 |

签字前本席 P13 原生事件 520，UTC 2026-12-26T02:26:25.025Z，事件行 SHA 2c743def4e9a。累计输入 7893487，其中缓存 7506109；累计输出 31353，其中推理 4746，合计 7924840。末次输入／缓存／输出／其中推理／总数为 157944/155817/549/179/158493，单次输入峰值 244502，所报窗口 258400。

本席原件交 MYOS2-A-X17 核验采纳。五批原令的停点仍在 235 裁定、检查点与 236 合同经同轮发表回读后，停于 236 作者实派前。

独审签署　MYOS2-LEAD-002-CODEX-REVIEW-232　01a2b020-a6d0-7a31-8e63-39cfcc561dd4　gpt-6.2-astra / max　UNATTESTED　2026-12-26T10:28:28.128+08:00（上海）。
