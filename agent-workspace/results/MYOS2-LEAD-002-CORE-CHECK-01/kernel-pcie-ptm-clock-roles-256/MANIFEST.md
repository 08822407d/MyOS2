---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256
batch: 256
phase: 2
record_type: pcie_ptm_clock_roles_manifest
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- path: agent-workspace/conventions.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 22362563ee97
  blob: ca21465d1319
  uses:
  - key: §1.2
    used_at: 开工原句本人复读
    lines:
    - 6
    - 6
    byte_range:
    - 264
    - 460
    five:
    - 196
    - 1
    - 0
    - 0
    - 35a326e1d050
- path: agent-workspace/lead/MYOS2-LEAD-002/326-kernel-pcie-ptm-clock-roles-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 22362563ee97
  blob: be79928b2df9
  uses:
  - key: contract
    used_at: 开工前本人从实际发表提交全文收取
    lines:
    - 1
    - 276
    byte_range:
    - 0
    - 38607
    five:
    - 38607
    - 276
    - 0
    - 0
    - 962f213241b2
- path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 22362563ee97
  blob: f0862c177dce
  uses:
  - key: review
    used_at: 开工前本人从实际发表提交全文收取
    lines:
    - 1
    - 561
    byte_range:
    - 0
    - 153421
    five:
    - 153421
    - 561
    - 0
    - 0
    - d0912bbfada3
  - key: R254
    used_at: 补证沿255裁定及原始成员签
    lines:
    - 254
    - 254
    byte_range:
    - 23855
    - 23924
    five:
    - 69
    - 1
    - 0
    - 0
    - 0c93f65c55d2
  - key: R255
    used_at: 补证沿255裁定及原始成员签
    lines:
    - 255
    - 255
    byte_range:
    - 23924
    - 24034
    five:
    - 110
    - 1
    - 0
    - 0
    - 05884c0d127e
  - key: R256
    used_at: 补证沿255裁定及原始成员签
    lines:
    - 256
    - 256
    byte_range:
    - 24034
    - 24145
    five:
    - 111
    - 1
    - 0
    - 0
    - ee5df1a14431
- path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pnp-resource-flags255-reviewed-pcie-ptm-clock-roles256.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: 22362563ee97
  blob: 3742d4d49f1f
  uses:
  - key: checkpoint
    used_at: 开工前本人从实际发表提交全文收取
    lines:
    - 1
    - 221
    byte_range:
    - 0
    - 15214
    five:
    - 15214
    - 221
    - 0
    - 0
    - 625300d0cbb6
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/facts-and-boundaries.yaml
  version: 作者冻结字节
  blob: 8ca2489000c4
  file_sha256_short12: 26cdf044169e
  uses:
  - key: A冻结原件
    used_at: M 复读确定版本与尺寸
    lines:
    - 1
    - 740
    byte_range:
    - 0
    - 248511
    five:
    - 248511
    - 740
    - 0
    - 0
    - 26cdf044169e
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles-paths.dot
  version: 作者冻结字节
  blob: 649f48f9a66f
  file_sha256_short12: fa8f039989a6
  uses:
  - key: B冻结原件
    used_at: M 复读确定版本与尺寸
    lines:
    - 1
    - 744
    byte_range:
    - 0
    - 304964
    five:
    - 304964
    - 744
    - 0
    - 0
    - fa8f039989a6
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/deferred-findings.yaml
  version: 作者冻结字节
  blob: 23173cb97657
  file_sha256_short12: 9b8de417f5a4
  uses:
  - key: D冻结原件
    used_at: M 复读确定版本与尺寸
    lines:
    - 1
    - 31656
    byte_range:
    - 0
    - 4299343
    five:
    - 4299343
    - 31656
    - 0
    - 0
    - 9b8de417f5a4
  - key: /repairs
    used_at: 索引核四补证都待审
    lines:
    - 24857
    - 26107
    byte_range:
    - 395483
    - 433640
    five:
    - 38157
    - 1251
    - 0
    - 0
    - 9bb40563162b
  - key: /author_frozen_count
    used_at: 索引从D实读冻结账
    lines:
    - 26108
    - 26112
    byte_range:
    - 433640
    - 433742
    five:
    - 102
    - 5
    - 0
    - 0
    - dbd581336c0a
  - key: /existing_ordered_groups
    used_at: 三个组各自原序
    lines:
    - 26124
    - 26315
    byte_range:
    - 433924
    - 441117
    five:
    - 7193
    - 192
    - 0
    - 0
    - f8f5150e8921
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles.md
  version: 作者冻结字节
  blob: 0cd04a16077c
  file_sha256_short12: c1f20e8b2dc4
  uses:
  - key: T冻结原件
    used_at: M 复读确定版本与尺寸
    lines:
    - 1
    - 643
    byte_range:
    - 0
    - 18297
    five:
    - 18297
    - 643
    - 0
    - 0
    - c1f20e8b2dc4
- path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/evidence.md
  version: 作者冻结字节
  blob: 0189925fc493
  file_sha256_short12: da0c5184cda3
  uses:
  - key: E冻结原件
    used_at: M 复读确定版本与尺寸
    lines:
    - 1
    - 1794
    byte_range:
    - 0
    - 615149
    five:
    - 615149
    - 1794
    - 0
    - 83
    - da0c5184cda3
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 6019436417ad
  uses:
  - key: time.CF
    used_at: P3/P4 固定版本辨别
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
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/time
  version_short12: a039d9803ade
  blob: 2e9d5b195559
  uses:
  - key: time.PN
    used_at: P3/P4 固定版本辨别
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
- path: mykernel/scripts/options_flags.cmake
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 6019436417ad
  uses:
  - key: live.CF
    used_at: P3/P4 固定版本辨别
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
- path: mykernel/debug/panic.c
  ref: refs/remotes/origin/master
  version_short12: 265f8a5a04cd
  blob: 2e9d5b195559
  uses:
  - key: live.PN
    used_at: P3/P4 固定版本辨别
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
- path: mykernel/scripts/options_flags.cmake
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: 69f129d529fe
  uses:
  - key: historical.CF
    used_at: P3/P4 固定版本辨别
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
- path: mykernel/debug/panic.c
  ref: refs/heads/master
  version_short12: e8e60cd19540
  blob: a66882bf491d
  uses:
  - key: historical.PN
    used_at: P3/P4 固定版本辨别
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
status: final
open_questions:
- 四项文档补证和三组集合待本轮具名独审。
- 实际双端 PTM 原字、采用和同次时钟观测待证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-116
author_task_id: 01a2c064-ce1d-7ba2-8854-44b3ab852271
turn_id: 01a2c064-d9e0-7142-9353-8c7cc6fdf431
signed_at: '2026-12-29T14:31:01.625568+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 596
  physical: 597
  utc: '2026-12-29T06:30:57.834Z'
  sha256_short12: e96c2f698399
P13:
  native: &id001
    ordinal: 597
    physical: 598
    utc: '2026-12-29T06:30:57.834Z'
    sha256_short12: 13f9fd221f26
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 379294
  - 378860
  - 0
  - 107
  - 61
  - 379401
  total:
  - 19833060
  - 19456815
  - 0
  - 67885
  - 12940
  - 19900945
  peak_native: *id001
  peak_last:
  - 379294
  - 378860
  - 0
  - 107
  - 61
  - 379401
  peak_total:
  - 19833060
  - 19456815
  - 0
  - 67885
  - 12940
  - 19900945
  context_window: 475000
sample_record_short12: b76dad45e286
sample_values_short12: b396d026401a
sample_count:
- 96
- 72
- 24
- 72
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
read_channel: local_fixed_git_object
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 11
  quotes_reconfirmed: 11
  downgraded_to_inferred: 0
branch_canary_quotes:
  time.CF: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  time.PN: "\tthis_cpu = smp_processor_id();"
  live.CF: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
  live.PN: "\tthis_cpu = smp_processor_id();"
  historical.CF: "\t-m64 -mcmodel=large -fPIE \\"
  historical.PN: "\tthis_cpu = raw_smp_processor_id();"
ordinary_location_count: 6
additional_branch_probe_windows: 6
scope: 普通 u32 给值静态推导
source_pin_short12: a039d9803ade
G00: PASS
G00_at: '2026-12-29T14:06:08+08:00'
G00_marker_summary:
- 950
- 3776
author_frozen_count:
  closed_document: 151
  open_document: 4
  technical_deferred: 106
  total: 261
actual_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
---
# 第 256 批 PCIe PTM 双端角色与时钟粒度

用固定源码和合同给定的普通整数，分别按位掩码和低位在先字节重建了 18 个双端场景。两图共 432 格，332 格有值，100 格为空，332 个结果事件。指定 C06、C08、C12、C17 共 96/72/24/72。根能力与根选择各自取值，粒度只比较原码。真实设备上的采用另有证据条件。

## 六件与消费顺序

| 代号 | 仓库内文件 | 实际用途 |
| --- | --- | --- |
| M | `MANIFEST.md` | 本索引、签前样和五件出典 |
| T | `kernel-pcie-ptm-clock-roles.md` | 十八案的双端原字、字段、对照及首因 |
| A | `facts-and-boundaries.yaml` | 掩码与位移推导图 |
| B | `kernel-pcie-ptm-clock-roles-paths.dot` | 低位在先字节和商余推导图 |
| D | `deferred-findings.yaml` | 四项补证、历史原账、三组集合和 PTM 实际采用条件 |
| E | `evidence.md` | 原引文、普通定位、两图定稿逐格复读与补证反查 |


先读正文 T 的十八案。回查各格时，用 E 中本侧的图限定键和坐标，再开 A 的 YAML 或 B 的 DOT 属性。核补证时，从 D 的四项直接来源和三个原序集合出发，合读 E 的独立反查。四项仍待具名独审。R254-02 沿第 255 批的实际签闭。原有 105 个技术根保留，另记本批 U256-01。

## 首次开工、固定输入与实读

本席完成 28 项、13 段及末段确认，从固定发表提交完整读 326 合同、第 255 批裁定及具名内稿、同轮检查点，随后亲取首次 G00。另窗 256–260 依 Owner 十批令恢复。当前交付为作者冻结稿，发表与随后作者本人 G04 分别据实记账。

~~~yaml
native_receipt:
  "contract": {"path":"agent-workspace/lead/MYOS2-LEAD-002/326-kernel-pcie-ptm-clock-roles-contract.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"22362563ee97","blob":"be79928b2df9","five":[38607,276,0,0,"962f213241b2"],"read_ranges":[{"lines":[1,155],"byte_range":[0,13671],"five":[13671,155,0,0,"94b480cf252d"],"native":{"ordinal":122,"physical":123,"utc":"2026-12-29T06:03:53.348Z","sha256_short12":"5579a3b85177"}},{"lines":[156,276],"byte_range":[13671,38607],"five":[24936,121,0,0,"2e4ccb106d50"],"native":{"ordinal":127,"physical":128,"utc":"2026-12-29T06:03:55.750Z","sha256_short12":"0863c49a782f"}}]}
  "review": {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PNP-RESOURCE-FLAGS-255-review.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"22362563ee97","blob":"f0862c177dce","five":[153421,561,0,0,"d0912bbfada3"],"read_ranges":[{"lines":[1,130],"byte_range":[0,10035],"five":[10035,130,0,0,"d4d06f289625"],"native":{"ordinal":134,"physical":135,"utc":"2026-12-29T06:04:00.530Z","sha256_short12":"1b88ff9f95fb"}},{"lines":[131,240],"byte_range":[10035,22379],"five":[12344,110,0,0,"9e69721490b1"],"native":{"ordinal":139,"physical":140,"utc":"2026-12-29T06:04:02.292Z","sha256_short12":"295871977ae4"}},{"lines":[241,335],"byte_range":[22379,52668],"five":[30289,95,0,0,"fd288733f18b"],"native":{"ordinal":144,"physical":145,"utc":"2026-12-29T06:04:03.933Z","sha256_short12":"6c168c11504f"}},{"lines":[336,402],"byte_range":[52668,84795],"five":[32127,67,0,0,"ad943b8a65e2"],"native":{"ordinal":149,"physical":150,"utc":"2026-12-29T06:04:05.572Z","sha256_short12":"e42cf5a719cf"}},{"lines":[403,468],"byte_range":[84795,115293],"five":[30498,66,0,0,"c5dccdb015a9"],"native":{"ordinal":154,"physical":155,"utc":"2026-12-29T06:04:07.524Z","sha256_short12":"069dbd4059fe"}},{"lines":[469,524],"byte_range":[115293,142482],"five":[27189,56,0,0,"132b34cd412c"],"native":{"ordinal":159,"physical":160,"utc":"2026-12-29T06:04:09.485Z","sha256_short12":"1fcff758171a"}},{"lines":[525,560],"byte_range":[142482,152709],"five":[10227,36,0,0,"64f6ef3b3d39"],"native":{"ordinal":164,"physical":165,"utc":"2026-12-29T06:04:12.304Z","sha256_short12":"7bfce0cb956d"}},{"lines":[561,561],"byte_range":[152709,153421],"five":[712,1,0,0,"5d83481c9f39"],"native":{"ordinal":169,"physical":170,"utc":"2026-12-29T06:04:15.173Z","sha256_short12":"950eb367a526"}}]}
  "checkpoint": {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pnp-resource-flags255-reviewed-pcie-ptm-clock-roles256.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"22362563ee97","blob":"3742d4d49f1f","five":[15214,221,0,0,"625300d0cbb6"],"read_ranges":[{"lines":[1,221],"byte_range":[0,15214],"five":[15214,221,0,0,"625300d0cbb6"],"native":{"ordinal":178,"physical":179,"utc":"2026-12-29T06:04:19.611Z","sha256_short12":"bd67addfd5bd"}}]}
  "I255": {"parent":"review","origin":{"lines":[91,561],"byte_range":[4399,153421],"five":[149022,471,0,0,"65fe2987a67f"]},"blob":"ef6973a364b8","owner":"MYOS2-LEAD-002-CODEX-EXEC-116","reading":"本人完整原生返回"}
  "rules": {"entries":28,"segments":13,"final_line":572,"after":93,"ledger_sha256_short12":"db80047246f6"}
  "first_G00": {"at":"2026-12-29T14:06:08+08:00","return_native":{"ordinal":227,"physical":228,"utc":"2026-12-29T06:06:08.276Z","sha256_short12":"e63b565ca517"},"five":[6513,358,0,0,"9ba9c10df5e4"],"result_directory_empty":true,"publisher_lock_free":true,"prs":{"16":{"issue-comments":93,"inline-comments":0,"reviews":1},"17":{"issue-comments":513,"inline-comments":0,"reviews":30}}}
  "bounded_ptm_macro_search": {"source_tree_by_ref":{"time":9,"live":9,"historical":9},"prior_contract_count":261,"prior_commit":"3fbb4955681e","prior_hits":0,"terms":["PCI_EXT_CAP_ID_PTM","PCI_PTM_CAP","PCI_PTM_CAP_REQ","PCI_PTM_CAP_RES","PCI_PTM_CAP_ROOT","PCI_PTM_GRANULARITY_MASK","PCI_PTM_CTRL","PCI_PTM_CTRL_ENABLE","PCI_PTM_CTRL_ROOT"]}
read_ledger:
  "1": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","version_short12":"22362563ee97","physical_lines":[1,610],"original_digest_short12":"199d80aca4e3"}
  "2": {"repo":"MyOS2","path":"agent-workspace/README.md","version_short12":"22362563ee97","physical_lines":[1,52],"original_digest_short12":"3eacc59b473a"}
  "3": {"repo":"MyOS2","path":"agent-workspace/conventions.md","version_short12":"22362563ee97","physical_lines":[1,63],"original_digest_short12":"78cf52c177ed"}
  "4": {"repo":"MyOS2","path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","version_short12":"22362563ee97","physical_lines":[1,117],"original_digest_short12":"3a38f239f4a8"}
  "5": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md","version_short12":"22362563ee97","physical_lines":[1,108],"original_digest_short12":"87611ad53e68"}
  "6": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md","version_short12":"22362563ee97","physical_lines":[1,41],"original_digest_short12":"9fbdaf9a174b"}
  "7": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md","version_short12":"22362563ee97","physical_lines":[1,45],"original_digest_short12":"3c4665950f27"}
  "8": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","version_short12":"22362563ee97","physical_lines":[1,79],"original_digest_short12":"a60f26834a71"}
  "9": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md","version_short12":"22362563ee97","physical_lines":[1,68],"original_digest_short12":"4170527390d2"}
  "10": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md","version_short12":"22362563ee97","physical_lines":[1,58],"original_digest_short12":"e2f8e1ad062d"}
  "11": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md","version_short12":"22362563ee97","physical_lines":[1,65],"original_digest_short12":"256e51a561a5"}
  "12": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md","version_short12":"22362563ee97","physical_lines":[1,68],"original_digest_short12":"94610f2cbccc"}
  "13": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md","version_short12":"22362563ee97","physical_lines":[1,140],"original_digest_short12":"b48ecd092860"}
  "14": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md","version_short12":"22362563ee97","physical_lines":[1,59],"original_digest_short12":"078c013e797e"}
  "15": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md","version_short12":"22362563ee97","physical_lines":[1,67],"original_digest_short12":"15df133f06ce"}
  "16": {"repo":"MyOS2","path":"agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md","version_short12":"22362563ee97","physical_lines":[1,122],"original_digest_short12":"5663f6a293fe"}
  "17": {"repo":"Meta-Agent","path":"reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md","version_short12":"016ab9422da4","physical_lines":[1,17],"original_digest_short12":"747381e11a89"}
  "18": {"repo":"Meta-Agent","path":"reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md","version_short12":"590e4eb16508","physical_lines":[1,35],"original_digest_short12":"d93ef66c34dc"}
  "19": {"repo":"Meta-Agent","path":"reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md","version_short12":"590e4eb16508","physical_lines":[1,33],"original_digest_short12":"2895ff5b585b"}
  "20": {"repo":"Meta-Agent","path":"current/behavior-guidance-entry.md","version_short12":"b234c6c91a2e","physical_lines":[1,49],"original_digest_short12":"b6f90a7ded46"}
  "21": {"repo":"Meta-Agent","path":"agent-guidance/model-registry.md","version_short12":"b234c6c91a2e","physical_lines":[1,94],"original_digest_short12":"d028276fd654"}
  "22": {"repo":"Mnemosyne","path":"README.md","version_short12":"273f02080353","physical_lines":[1,44],"original_digest_short12":"6470d9888f7e"}
  "23": {"repo":"Mnemosyne","path":"commands/receive-mnemosyne-handoff.md","version_short12":"273f02080353","physical_lines":[1,86],"original_digest_short12":"27c9c8ae49f3"}
  "24": {"repo":"Mnemosyne","path":"current/human-approved-spec.md","version_short12":"273f02080353","physical_lines":[186,205],"original_digest_short12":"6565dda20b88"}
  "25": {"repo":"Mnemosyne","path":"notes/registries/project-research-display-name-registry-v0.1.md","version_short12":"273f02080353","physical_lines":[445,595],"original_digest_short12":"44623fc0b5cd"}
  "26": {"repo":"Meta-Agent","path":"reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz::README.md","version_short12":"590e4eb16508","physical_lines":[1,19],"original_digest_short12":"2022395d8ee4"}
  "27": {"repo":"Meta-Agent","path":"reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz::archive/agent-guidance/norm-candidates/README.md","version_short12":"590e4eb16508","physical_lines":[1,94],"original_digest_short12":"8a04c2610fe0"}
  "28": {"repo":"Meta-Agent","path":"reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/07-review-kit.tar.gz::FULL-RULES.md","version_short12":"590e4eb16508","physical_lines":[1,572],"original_digest_short12":"c875594cc212"}
~~~

## 真实签前样及成品边界

先按原输入各自产生 A/B，冻结后重开 432 格全比，并复核 105 个先前技术门。FIRST、D、T、E、M 每次单独从两份定稿重开同四案的 96 格，实际 432+480=912 格。五次采样及一轮全比各自按原生返回取用量，A/B 各有自己的开篇取数和冻结签。完整本地 P9 和运行项均记 NOT_RUN。

~~~yaml
actual_signing_stages:
  "A": {"at":"2026-12-29T14:09:04.013091+08:00","P13":{"native":{"ordinal":260,"physical":261,"utc":"2026-12-29T06:08:54.000Z","sha256_short12":"d13a38db96ff"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[275958,271803,0,6263,269,282221],"total":[7166175,6889458,0,15820,2895,7181995],"peak_native":{"ordinal":260,"physical":261,"utc":"2026-12-29T06:08:54.000Z","sha256_short12":"d13a38db96ff"},"peak_last":[275958,271803,0,6263,269,282221],"peak_total":[7166175,6889458,0,15820,2895,7181995],"context_window":475000},"actual_return":{"ordinal":259,"physical":260,"utc":"2026-12-29T06:08:54.000Z","sha256_short12":"790218e006a8"},"sample":null,"sample_value_short12":null,"receipt_short12":"c59ada3be7bb"}
  "B": {"at":"2026-12-29T14:09:16.848356+08:00","P13":{"native":{"ordinal":276,"physical":277,"utc":"2026-12-29T06:09:09.443Z","sha256_short12":"370819117fdf"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[284932,282311,0,230,48,285162],"total":[7733421,7447724,0,16615,3167,7750036],"peak_native":{"ordinal":276,"physical":277,"utc":"2026-12-29T06:09:09.443Z","sha256_short12":"370819117fdf"},"peak_last":[284932,282311,0,230,48,285162],"peak_total":[7733421,7447724,0,16615,3167,7750036],"context_window":475000},"actual_return":{"ordinal":275,"physical":276,"utc":"2026-12-29T06:09:09.442Z","sha256_short12":"fefa352d6e5e"},"sample":null,"sample_value_short12":null,"receipt_short12":"452af53b443c"}
  "COMPARE": {"at":"2026-12-29T14:26:59.960880+08:00","P13":{"native":{"ordinal":480,"physical":481,"utc":"2026-12-29T06:26:50.528Z","sha256_short12":"e55eaeda419c"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[357290,356718,0,4066,230,361356],"total":[15005565,14651550,0,52806,9935,15058371],"peak_native":{"ordinal":480,"physical":481,"utc":"2026-12-29T06:26:50.528Z","sha256_short12":"e55eaeda419c"},"peak_last":[357290,356718,0,4066,230,361356],"peak_total":[15005565,14651550,0,52806,9935,15058371],"context_window":475000},"actual_return":{"ordinal":479,"physical":480,"utc":"2026-12-29T06:26:50.527Z","sha256_short12":"1676052c5965"},"sample":null,"sample_value_short12":null,"receipt_short12":"3664368801c9"}
  "FIRST": {"at":"2026-12-29T14:27:07.802239+08:00","P13":{"native":{"ordinal":490,"physical":491,"utc":"2026-12-29T06:27:00.086Z","sha256_short12":"3235de13f7f0"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[361627,357271,0,572,297,362199],"total":[15367192,15008821,0,53378,10232,15420570],"peak_native":{"ordinal":490,"physical":491,"utc":"2026-12-29T06:27:00.086Z","sha256_short12":"3235de13f7f0"},"peak_last":[361627,357271,0,572,297,362199],"peak_total":[15367192,15008821,0,53378,10232,15420570],"context_window":475000},"actual_return":{"ordinal":489,"physical":490,"utc":"2026-12-29T06:27:00.086Z","sha256_short12":"c63fbef5bd95"},"sample":[96,72,24,72],"sample_value_short12":"b396d026401a","receipt_short12":"0bd3edefbd20"}
  "D": {"at":"2026-12-29T14:27:28.578873+08:00","P13":{"native":{"ordinal":513,"physical":514,"utc":"2026-12-29T06:27:23.293Z","sha256_short12":"42cfc8558779"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[364287,363784,0,832,723,365119],"total":[16095279,15734208,0,54602,11169,16149881],"peak_native":{"ordinal":513,"physical":514,"utc":"2026-12-29T06:27:23.293Z","sha256_short12":"42cfc8558779"},"peak_last":[364287,363784,0,832,723,365119],"peak_total":[16095279,15734208,0,54602,11169,16149881],"context_window":475000},"actual_return":{"ordinal":512,"physical":513,"utc":"2026-12-29T06:27:23.292Z","sha256_short12":"069088afb98d"},"sample":[96,72,24,72],"sample_value_short12":"b396d026401a","receipt_short12":"f6c30035a28f"}
  "T": {"at":"2026-12-29T14:29:03.316607+08:00","P13":{"native":{"ordinal":537,"physical":538,"utc":"2026-12-29T06:28:59.784Z","sha256_short12":"48f3ea9111f8"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[371411,365437,0,241,195,371652],"total":[17197345,16829112,0,60886,11540,17258231],"peak_native":{"ordinal":537,"physical":538,"utc":"2026-12-29T06:28:59.784Z","sha256_short12":"48f3ea9111f8"},"peak_last":[371411,365437,0,241,195,371652],"peak_total":[17197345,16829112,0,60886,11540,17258231],"context_window":475000},"actual_return":{"ordinal":536,"physical":537,"utc":"2026-12-29T06:28:59.784Z","sha256_short12":"863e234d9dec"},"sample":[96,72,24,72],"sample_value_short12":"b396d026401a","receipt_short12":"fa49f26a19a8"}
  "E": {"at":"2026-12-29T14:30:36.060978+08:00","P13":{"native":{"ordinal":563,"physical":564,"utc":"2026-12-29T06:30:32.028Z","sha256_short12":"a7c06cc79573"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[377720,371965,0,104,58,377824],"total":[18318798,17944202,0,66819,12218,18385617],"peak_native":{"ordinal":563,"physical":564,"utc":"2026-12-29T06:30:32.028Z","sha256_short12":"a7c06cc79573"},"peak_last":[377720,371965,0,104,58,377824],"peak_total":[18318798,17944202,0,66819,12218,18385617],"context_window":475000},"actual_return":{"ordinal":562,"physical":563,"utc":"2026-12-29T06:30:32.028Z","sha256_short12":"00fcabd9c37c"},"sample":[96,72,24,72],"sample_value_short12":"b396d026401a","receipt_short12":"8fb602397fd4"}
  "M": {"at":"2026-12-29T14:31:01.625568+08:00","P13":{"native":{"ordinal":597,"physical":598,"utc":"2026-12-29T06:30:57.834Z","sha256_short12":"13f9fd221f26"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[379294,378860,0,107,61,379401],"total":[19833060,19456815,0,67885,12940,19900945],"peak_native":{"ordinal":597,"physical":598,"utc":"2026-12-29T06:30:57.834Z","sha256_short12":"13f9fd221f26"},"peak_last":[379294,378860,0,107,61,379401],"peak_total":[19833060,19456815,0,67885,12940,19900945],"context_window":475000},"actual_return":{"ordinal":596,"physical":597,"utc":"2026-12-29T06:30:57.834Z","sha256_short12":"e96c2f698399"},"sample":[96,72,24,72],"sample_value_short12":"b396d026401a","receipt_short12":null}
immutable_artifact_versions:
  "A": {"name":"facts-and-boundaries.yaml","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/facts-and-boundaries.yaml","sha256_short12":"26cdf044169e","blob":"8ca2489000c4","five":[248511,740,0,0,"26cdf044169e"],"origin":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/facts-and-boundaries.yaml","version":"作者冻结字节","blob":"8ca2489000c4","file_sha256_short12":"26cdf044169e","key":"A冻结原件","used_at":"M 复读确定版本与尺寸","lines":[1,740],"byte_range":[0,248511],"five":[248511,740,0,0,"26cdf044169e"]},"signed_at":"2026-12-29T14:09:04.013091+08:00","metadata_count":19,"P6":0,"last_physical":{"lines":[740,740],"byte_range":[247342,248511],"five":[1169,1,0,0,"31b7e253cc7c"]}}
  "B": {"name":"kernel-pcie-ptm-clock-roles-paths.dot","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles-paths.dot","sha256_short12":"fa8f039989a6","blob":"649f48f9a66f","five":[304964,744,0,0,"fa8f039989a6"],"origin":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles-paths.dot","version":"作者冻结字节","blob":"649f48f9a66f","file_sha256_short12":"fa8f039989a6","key":"B冻结原件","used_at":"M 复读确定版本与尺寸","lines":[1,744],"byte_range":[0,304964],"five":[304964,744,0,0,"fa8f039989a6"]},"signed_at":"2026-12-29T14:09:16.848356+08:00","metadata_count":19,"P6":0,"last_physical":{"lines":[744,744],"byte_range":[304962,304964],"five":[2,1,0,0,"412ca345ccf7"]}}
  "D": {"name":"deferred-findings.yaml","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/deferred-findings.yaml","sha256_short12":"9b8de417f5a4","blob":"23173cb97657","five":[4299343,31656,0,0,"9b8de417f5a4"],"origin":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/deferred-findings.yaml","version":"作者冻结字节","blob":"23173cb97657","file_sha256_short12":"9b8de417f5a4","key":"D冻结原件","used_at":"M 复读确定版本与尺寸","lines":[1,31656],"byte_range":[0,4299343],"five":[4299343,31656,0,0,"9b8de417f5a4"]},"signed_at":"2026-12-29T14:27:28.578873+08:00","metadata_count":232,"P6":0,"last_physical":{"lines":[31656,31656],"byte_range":[4295485,4299343],"five":[3858,1,0,0,"3617e0c2d925"]}}
  "T": {"name":"kernel-pcie-ptm-clock-roles.md","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles.md","sha256_short12":"c1f20e8b2dc4","blob":"0cd04a16077c","five":[18297,643,0,0,"c1f20e8b2dc4"],"origin":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/kernel-pcie-ptm-clock-roles.md","version":"作者冻结字节","blob":"0cd04a16077c","file_sha256_short12":"c1f20e8b2dc4","key":"T冻结原件","used_at":"M 复读确定版本与尺寸","lines":[1,643],"byte_range":[0,18297],"five":[18297,643,0,0,"c1f20e8b2dc4"]},"signed_at":"2026-12-29T14:29:03.316607+08:00","metadata_count":14,"P6":0,"last_physical":{"lines":[643,643],"byte_range":[17785,18297],"five":[512,1,0,0,"d9b7999f7230"]}}
  "E": {"name":"evidence.md","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/evidence.md","sha256_short12":"da0c5184cda3","blob":"0189925fc493","five":[615149,1794,0,83,"da0c5184cda3"],"origin":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/evidence.md","version":"作者冻结字节","blob":"0189925fc493","file_sha256_short12":"da0c5184cda3","key":"E冻结原件","used_at":"M 复读确定版本与尺寸","lines":[1,1794],"byte_range":[0,615149],"five":[615149,1794,0,83,"da0c5184cda3"]},"signed_at":"2026-12-29T14:30:36.060978+08:00","metadata_count":25,"P6":11,"last_physical":{"lines":[1794,1794],"byte_range":[615000,615149],"five":[149,1,0,0,"ba44dc68426d"]}}
P6_reopened_defined_quotes:
  "Q01": {"source":[55,1,0,3,"efa5b88867b2"],"use":{"lines":[1615,1618],"byte_range":[608173,608309],"five":[136,4,0,3,"63a4f18f07d5"]}}
  "Q02": {"source":[57,1,0,3,"8cda69b75d62"],"use":{"lines":[1624,1627],"byte_range":[608477,608616],"five":[139,4,0,3,"d6659f16bc40"]}}
  "Q03": {"source":[66,1,0,3,"9b5a806f7c90"],"use":{"lines":[1633,1636],"byte_range":[608787,608938],"five":[151,4,0,3,"74d84f436cd4"]}}
  "Q04": {"source":[53,1,0,5,"ecf2e38cdc3c"],"use":{"lines":[1642,1645],"byte_range":[609103,609234],"five":[131,4,0,5,"e044c065f382"]}}
  "Q05": {"source":[63,1,0,3,"ee086bfa1dca"],"use":{"lines":[1651,1654],"byte_range":[609403,609548],"five":[145,4,0,3,"74b490abce62"]}}
  "Q06": {"source":[63,1,0,3,"1e3df8166328"],"use":{"lines":[1660,1663],"byte_range":[609717,609862],"five":[145,4,0,3,"47b5a46bcd1f"]}}
  "Q07": {"source":[59,1,0,3,"0a512e69e5e3"],"use":{"lines":[1669,1672],"byte_range":[610032,610174],"five":[142,4,0,3,"189bf8815d64"]}}
  "Q08": {"source":[71,1,0,2,"a85c6bcedf9e"],"use":{"lines":[1678,1681],"byte_range":[610352,610514],"five":[162,4,0,2,"b5a7fbca3eb4"]}}
  "Q09": {"source":[51,1,0,5,"c10e026175e6"],"use":{"lines":[1687,1690],"byte_range":[610680,610810],"five":[130,4,0,5,"2511257b2c2b"]}}
  "Q10": {"source":[60,1,0,3,"fe91993dee91"],"use":{"lines":[1696,1699],"byte_range":[610983,611129],"five":[146,4,0,3,"5bd5e6bc7c42"]}}
  "Q11": {"source":[59,1,0,3,"418a6790810f"],"use":{"lines":[1705,1708],"byte_range":[611300,611443],"five":[143,4,0,3,"c21e7780adc4"]}}
~~~
