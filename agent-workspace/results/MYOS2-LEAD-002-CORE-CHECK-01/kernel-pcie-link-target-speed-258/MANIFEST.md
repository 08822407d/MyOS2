---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258
batch: 258
phase: 2
record_type: pcie_link_target_speed_manifest
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TASK-RLIMIT-VIEWS-257-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-task-rlimit-views257-reviewed-pcie-link-target-speed258.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/evidence.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
status: final
open_questions:
- R254-01、R255-02、R256-01、R257-01、R257-02 与四个原 D00 待独审复判。
- 活动构建、同一端口的配置实读及采用须另有原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-118
author_task_id: 01a2c0f2-d523-7770-83a3-244e801fdc89
turn_id: 01a2c0f2-e96c-7132-9890-dba498c7ea8f
signed_at: '2026-12-29T17:01:01.689559+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 698
  physical: 699
  utc: '2026-12-29T09:00:51.370Z'
  sha256_short12: efcdb67cf3c1
P13:
  native: &id001
    ordinal: 699
    physical: 700
    utc: '2026-12-29T09:00:51.373Z'
    sha256_short12: 081c9948d7a1
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 436381
  - 436251
  - 0
  - 44
  - 0
  - 436425
  total:
  - 33679761
  - 33241926
  - 0
  - 70881
  - 10412
  - 33750642
  peak_native: *id001
  peak_last:
  - 436381
  - 436251
  - 0
  - 44
  - 0
  - 436425
  peak_total:
  - 33679761
  - 33241926
  - 0
  - 70881
  - 10412
  - 33750642
  context_window: 475000
sample_sha256_short12: be4c4f9fb951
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
source_branches:
  time: refs/remotes/origin/time
  direct_master: refs/remotes/origin/master
  historic_master: refs/heads/master
read_channel: mixed
direct_read_channel: 固定 Git 对象原字节与 G00 远端原始回包
prior_link_source: https://github.com/08822407d/MyOS2/pull/17#issuecomment-8179627251
actual_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
startup_clause_sources:
  startup_selfcheck_quote:
    path: agent-workspace/conventions.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: 9d7768a63e9a
    blob: ca21465d1319
    key: startup_selfcheck_quote
    used_at: 开工原句实际所在物理行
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
  protocol_P2_title:
    path: agent-workspace/tasks/00-gpt-task-protocol-v2.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: 9d7768a63e9a
    blob: ebb0e304cf48
    key: protocol_P2_title
    used_at: 开工原句实际所在物理行
    lines:
    - 22
    - 22
    byte_range:
    - 1763
    - 1824
    five:
    - 61
    - 1
    - 0
    - 0
    - face5cd8d85d
  retry_rule:
    path: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
    ref: refs/heads/agent/MYOS2-LEAD-002
    version_short12: 9d7768a63e9a
    blob: 2dd70d822b3b
    key: retry_rule
    used_at: 开工原句实际所在物理行
    lines:
    - 74
    - 74
    byte_range:
    - 5487
    - 5776
    five:
    - 289
    - 1
    - 0
    - 0
    - 5b7332ae86e9
first_G00:
  status: PASS
  captured_at: '2026-12-29T16:42:11+08:00'
  native:
    ordinal: 307
    physical: 308
    utc: '2026-12-29T08:42:11.035Z'
    sha256_short12: 3350e1a82ccb
  verified_sha256_short12: fb589116170b
  actual_refs_short12:
    lead: 9d7768a63e9a
    exec: 6d8e66c01b2e
    time: a039d9803ade
    master: 265f8a5a04cd
  verified_author: MYOS2-LEAD-002-CODEX-EXEC-118
  prior_positive_hits: 966
  precise_zero_hits: 3960
  result_directory_not_yet_present: true
phase_limits:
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
write_retry_log: not_needed (作者未尝试远端发表)
owner_decisions_requested_now: []
self_check:
  verified_claims: 42
  quotes_reconfirmed: 42
  downgraded_to_inferred: 0
ordinary_location_count: 16
current_graphs:
- 480
- 366
- 114
- 366
four_case_sample:
- 96
- 66
- 30
- 66
full_post_freeze_views: 960
source_scope: 固定原字节、普通数值、文本结构自检
observed_new_document_members: []
branch_canary_quotes:
- "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
- "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
protocol_P2_title: "## P2 · 引文锚定（每条 \u005bVERIFIED] 的最低要求）"
retry_rule: "“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”"
---

# 第 258 批 PCIe 链路目标速率

20 案逐边独算与两图冻结复读已完成。两图计 480/366/114/366，四案 96/66/30/66。正式窗 42/42/0，另有 16 个普通位置。C05 的目标、当前、支持位和 Flit 各据同端口的独立原字。历史起始账已闭153、开放5、技术待证107，本次新增 U258-01 待证。

| 成品 | 实际阅读入口与用途 |
| --- | --- |
| MANIFEST.md | 交付清单、读取与签发 |
| kernel-pcie-link-target-speed.md | 20 案可读结果、240 行逐案边坐标 |
| facts-and-boundaries.yaml | 偏移、掩码和具名固定源，240 格 |
| kernel-pcie-link-target-speed-paths.dot | 稀疏字节重算、DOT 有向箭头、240 格 |
| deferred-findings.yaml | 五项补证、四组、旧技术门及新待证 |
| evidence.md | 240 对的原载荷、42正式定义与16个普通位置 |

## 作者确切读账及固定发表物

实读 28 项，13 段逐段确认。MA 共用 1.1-r10.359 采用。Mnemosyne 仅借用接收和命名的任务局部原文。下表重开固定发表版及独审内件，原生取数与末段确认属于同一作者实例。

~~~yaml
published_files_full_returns:
  "C328": {"path":"agent-workspace/lead/MYOS2-LEAD-002/328-kernel-pcie-link-target-speed-contract.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"9d7768a63e9a","blob":"0736506c3bf9","file_five":[57007,464,0,0,"5b876a84c6de"],"returns":[{"lines":[1,380],"byte_range":[0,38130],"five":[38130,380,0,0,"8db5e3843d72"],"native":{"ordinal":119,"physical":120,"utc":"2026-12-29T08:39:11.399Z","sha256_short12":"5dfe493615a9"}},{"lines":[381,464],"byte_range":[38130,57007],"five":[18877,84,0,0,"7cc362c14557"],"native":{"ordinal":124,"physical":125,"utc":"2026-12-29T08:39:16.108Z","sha256_short12":"a4334370f6f1"}}]}
  "AD257": {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TASK-RLIMIT-VIEWS-257-review.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"9d7768a63e9a","blob":"3188adce5dae","file_five":[199431,655,0,0,"16fb516e6b78"],"returns":[{"lines":[1,375],"byte_range":[0,38967],"five":[38967,375,0,0,"539394ba3d6b"],"native":{"ordinal":129,"physical":130,"utc":"2026-12-29T08:39:20.750Z","sha256_short12":"203878c3aa8e"}},{"lines":[376,454],"byte_range":[38967,77448],"five":[38481,79,0,0,"0fa1aa70919f"],"native":{"ordinal":134,"physical":135,"utc":"2026-12-29T08:39:25.251Z","sha256_short12":"d51338a60ab5"}},{"lines":[455,518],"byte_range":[77448,116290],"five":[38842,64,0,0,"108091486005"],"native":{"ordinal":139,"physical":140,"utc":"2026-12-29T08:39:29.748Z","sha256_short12":"f3713a364cb6"}},{"lines":[519,574],"byte_range":[116290,154165],"five":[37875,56,0,0,"33ffe10c226a"],"native":{"ordinal":144,"physical":145,"utc":"2026-12-29T08:39:34.043Z","sha256_short12":"ee1c0ecdc656"}},{"lines":[575,623],"byte_range":[154165,192791],"five":[38626,49,0,0,"b0c1e6be9a7f"],"native":{"ordinal":149,"physical":150,"utc":"2026-12-29T08:39:38.088Z","sha256_short12":"bd3aeb6719d3"}},{"lines":[624,655],"byte_range":[192791,199431],"five":[6640,32,0,0,"4600876a6270"],"native":{"ordinal":154,"physical":155,"utc":"2026-12-29T08:39:43.145Z","sha256_short12":"f0de87269eaf"}}]}
  "K257": {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-task-rlimit-views257-reviewed-pcie-link-target-speed258.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"9d7768a63e9a","blob":"6135e8bb4d74","file_five":[16030,227,0,0,"1f7b78c9d2e7"],"returns":[{"lines":[1,227],"byte_range":[0,16030],"five":[16030,227,0,0,"1f7b78c9d2e7"],"native":{"ordinal":154,"physical":155,"utc":"2026-12-29T08:39:43.145Z","sha256_short12":"f0de87269eaf"}}]}
  "I257": {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TASK-RLIMIT-VIEWS-257-review.md","ref":"refs/heads/agent/MYOS2-LEAD-002","version_short12":"9d7768a63e9a","blob":"3188adce5dae","lines":[92,655],"byte_range":[4621,199431],"five":[194810,564,0,0,"c764ecd7f875"],"inner_blob":"d4a63b706f5a","outside_bytes":4621,"outer_line_delta":91,"occurrences":1}
rule_return_points:
  "stages": [{"ordinal":27,"physical":28,"utc":"2026-12-29T08:38:03.579Z","sha256_short12":"83cd3b84d251","segment":1,"confirmed_at":"2026-12-29T16:38:06+08:00"},{"ordinal":32,"physical":33,"utc":"2026-12-29T08:38:06.571Z","sha256_short12":"f48fc817e966","segment":2,"confirmed_at":"2026-12-29T16:38:09+08:00"},{"ordinal":37,"physical":38,"utc":"2026-12-29T08:38:09.405Z","sha256_short12":"c4cf6c1ca0da","segment":3,"confirmed_at":"2026-12-29T16:38:11+08:00"},{"ordinal":42,"physical":43,"utc":"2026-12-29T08:38:11.996Z","sha256_short12":"a8656ab80cac","segment":4,"confirmed_at":"2026-12-29T16:38:14+08:00"},{"ordinal":47,"physical":48,"utc":"2026-12-29T08:38:14.968Z","sha256_short12":"8c2d2f5971a9","segment":5,"confirmed_at":"2026-12-29T16:38:18+08:00"},{"ordinal":52,"physical":53,"utc":"2026-12-29T08:38:18.463Z","sha256_short12":"a8896d1f476b","segment":6,"confirmed_at":"2026-12-29T16:38:21+08:00"},{"ordinal":57,"physical":58,"utc":"2026-12-29T08:38:21.126Z","sha256_short12":"40b4d01e8eec","segment":7,"confirmed_at":"2026-12-29T16:38:24+08:00"},{"ordinal":62,"physical":63,"utc":"2026-12-29T08:38:24.019Z","sha256_short12":"6f9b6e1c743e","segment":8,"confirmed_at":"2026-12-29T16:38:26+08:00"},{"ordinal":67,"physical":68,"utc":"2026-12-29T08:38:26.978Z","sha256_short12":"a35a72119747","segment":9,"confirmed_at":"2026-12-29T16:38:31+08:00"},{"ordinal":72,"physical":73,"utc":"2026-12-29T08:38:32.160Z","sha256_short12":"71e8b92345f8","segment":10,"confirmed_at":"2026-12-29T16:38:35+08:00"},{"ordinal":77,"physical":78,"utc":"2026-12-29T08:38:35.053Z","sha256_short12":"f9a550b7623b","segment":11,"confirmed_at":"2026-12-29T16:38:38+08:00"},{"ordinal":82,"physical":83,"utc":"2026-12-29T08:38:38.239Z","sha256_short12":"4ba9e35f7466","segment":12,"confirmed_at":"2026-12-29T16:38:41+08:00"},{"ordinal":87,"physical":88,"utc":"2026-12-29T08:38:41.638Z","sha256_short12":"abcc3c510db4","segment":13,"confirmed_at":"2026-12-29T16:38:45+08:00"}]
  "final_confirmation": {"ordinal":92,"physical":93,"utc":"2026-12-29T08:38:45.609Z","sha256_short12":"c61aa2bdf757"}
  "ledger_sha256_short12": "686b58931b4e"
~~~

## 两图冻结和五件最终回读

~~~yaml
actual_point_uses:
  "A": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/facts-and-boundaries.yaml","version":"EXEC-118 作者冻结","blob":"9b314b0336a5","sha256_short12":"6385403f237b","key":"240 格与原始值","used_at":"重读事实与边后复算","lines":[240,480],"byte_range":[22923,225670],"five":[202747,241,0,0,"23389b9ae441"]}
  "B": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed-paths.dot","version":"EXEC-118 作者冻结","blob":"1e4787b3770e","sha256_short12":"1db96f2c8901","key":"实际有向格及载荷","used_at":"按行回读取相同作者冻结图","lines":[556,795],"byte_range":[54732,303140],"five":[248408,240,0,0,"b90e49455746"]}
  "T": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed.md","version":"EXEC-118 作者冻结","blob":"4d10199c1b2b","sha256_short12":"c49ca43c9d17","key":"逐案值表","used_at":"比对 20 行和每侧数","lines":[1052,1073],"byte_range":[21475,25591],"five":[4116,22,0,0,"7cb85ea26847"]}
  "D": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/deferred-findings.yaml","version":"EXEC-118 作者冻结","blob":"2d9e4ed4b6ea","sha256_short12":"b241b6342c11","key":"候选登记","used_at":"核 158+107、待审五项与技术首登","lines":[423,431],"byte_range":[37200,37749],"five":[549,9,0,0,"7f4347b32a71"]}
  "E": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/evidence.md","version":"EXEC-118 作者冻结","blob":"104805257a43","sha256_short12":"5630ef11ae4d","key":"逐格对照","used_at":"从证据实测 240 对","lines":[496,736],"byte_range":[11795,515817],"five":[504022,241,0,0,"7fae9ea483e7"]}
  "E.source": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/evidence.md","version":"EXEC-118 作者冻结","blob":"104805257a43","sha256_short12":"5630ef11ae4d","key":"42定义与16普通位置","used_at":"从最终证据件辨认正式和普通，再逐一原字核对","lines":[833,1402],"byte_range":[669256,690781],"five":[21525,570,0,186,"cb8f052e39ee"]}
five_final_artifacts:
  "T": {"blob":"4d10199c1b2b","five":[65337,1325,0,0,"c49ca43c9d17"],"name":"kernel-pcie-link-target-speed.md","final_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed.md","version":"EXEC-118 作者冻结","blob":"4d10199c1b2b","sha256_short12":"c49ca43c9d17","key":"作者已冻定稿","used_at":"完成五件最终回读","lines":[1,1325],"byte_range":[0,65337],"five":[65337,1325,0,0,"c49ca43c9d17"]},"last_physical_line":{"lines":[1325,1325],"byte_range":[65192,65337],"five":[145,1,0,0,"5c7e53af7cf3"]}}
  "A": {"blob":"9b314b0336a5","five":[246170,552,0,0,"6385403f237b"],"name":"facts-and-boundaries.yaml","final_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/facts-and-boundaries.yaml","version":"EXEC-118 作者冻结","blob":"9b314b0336a5","sha256_short12":"6385403f237b","key":"作者已冻定稿","used_at":"完成五件最终回读","lines":[1,552],"byte_range":[0,246170],"five":[246170,552,0,0,"6385403f237b"]},"last_physical_line":{"lines":[552,552],"byte_range":[246164,246170],"five":[6,1,0,0,"6a96d195c637"]}}
  "B": {"blob":"1e4787b3770e","five":[303142,796,0,0,"1db96f2c8901"],"name":"kernel-pcie-link-target-speed-paths.dot","final_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed-paths.dot","version":"EXEC-118 作者冻结","blob":"1e4787b3770e","sha256_short12":"1db96f2c8901","key":"作者已冻定稿","used_at":"完成五件最终回读","lines":[1,796],"byte_range":[0,303142],"five":[303142,796,0,0,"1db96f2c8901"]},"last_physical_line":{"lines":[796,796],"byte_range":[303140,303142],"five":[2,1,0,0,"412ca345ccf7"]}}
  "D": {"blob":"2d9e4ed4b6ea","five":[2530439,1206,0,0,"b241b6342c11"],"name":"deferred-findings.yaml","final_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/deferred-findings.yaml","version":"EXEC-118 作者冻结","blob":"2d9e4ed4b6ea","sha256_short12":"b241b6342c11","key":"作者已冻定稿","used_at":"完成五件最终回读","lines":[1,1206],"byte_range":[0,2530439],"five":[2530439,1206,0,0,"b241b6342c11"]},"last_physical_line":{"lines":[1206,1206],"byte_range":[2515919,2530439],"five":[14520,1,0,0,"22f262c3cc18"]}}
  "E": {"blob":"104805257a43","five":[710203,1413,0,186,"5630ef11ae4d"],"name":"evidence.md","final_source":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/evidence.md","version":"EXEC-118 作者冻结","blob":"104805257a43","sha256_short12":"5630ef11ae4d","key":"作者已冻定稿","used_at":"完成五件最终回读","lines":[1,1413],"byte_range":[0,710203],"five":[710203,1413,0,186,"5630ef11ae4d"]},"last_physical_line":{"lines":[1413,1413],"byte_range":[710154,710203],"five":[49,1,0,0,"0749875f1aa1"]}}
signature_stages:
  "A": {"role":"事实图直接掩码","signed_at":"2026-12-29T16:45:28.233550+08:00","sample_or_initial_cells":240,"sample_return":{"ordinal":345,"physical":346,"utc":"2026-12-29T08:45:25.167Z","sha256_short12":"095bd3bd8ddb"},"sample_sha256_short12":"ea02b4ec5b7b","P13":{"native":{"ordinal":346,"physical":347,"utc":"2026-12-29T08:45:25.167Z","sha256_short12":"a8b0f8f69eaa"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[311282,301826,0,120,0,311402],"total":[13352360,13040119,0,19208,1793,13371568],"peak_native":{"ordinal":346,"physical":347,"utc":"2026-12-29T08:45:25.167Z","sha256_short12":"a8b0f8f69eaa"},"peak_last":[311282,301826,0,120,0,311402],"peak_total":[13352360,13040119,0,19208,1793,13371568],"context_window":475000}}
  "B": {"role":"DOT 稀疏字表独算","signed_at":"2026-12-29T16:45:31.381804+08:00","sample_or_initial_cells":240,"sample_return":{"ordinal":350,"physical":351,"utc":"2026-12-29T08:45:28.366Z","sha256_short12":"5237133c85e9"},"sample_sha256_short12":"d8d0a259023f","P13":{"native":{"ordinal":351,"physical":352,"utc":"2026-12-29T08:45:28.366Z","sha256_short12":"b2340b90541d"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[311475,311279,0,99,0,311574],"total":[13663835,13351398,0,19307,1793,13683142],"peak_native":{"ordinal":351,"physical":352,"utc":"2026-12-29T08:45:28.366Z","sha256_short12":"b2340b90541d"},"peak_last":[311475,311279,0,99,0,311574],"peak_total":[13663835,13351398,0,19307,1793,13683142],"context_window":475000}}
  "COMPARE": {"role":"两冻结图实比","signed_at":"2026-12-29T16:46:02.733782+08:00","sample_or_initial_cells":480,"sample_return":{"ordinal":355,"physical":356,"utc":"2026-12-29T08:45:31.870Z","sha256_short12":"4c831dce3e03"},"sample_sha256_short12":"544807c4d9c7","P13":{"native":{"ordinal":366,"physical":367,"utc":"2026-12-29T08:45:49.165Z","sha256_short12":"89b8ce98b205"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[311798,311632,0,1018,507,312816],"total":[14287268,13974502,0,20423,2300,14307691],"peak_native":{"ordinal":366,"physical":367,"utc":"2026-12-29T08:45:49.165Z","sha256_short12":"89b8ce98b205"},"peak_last":[311798,311632,0,1018,507,312816],"peak_total":[14287268,13974502,0,20423,2300,14307691],"context_window":475000}}
  "FIRST": {"role":"技术首登四案","signed_at":"2026-12-29T16:53:49.004873+08:00","sample_or_initial_cells":96,"sample_return":{"ordinal":526,"physical":527,"utc":"2026-12-29T08:52:19.308Z","sha256_short12":"144b91354129"},"sample_sha256_short12":"bd20397b55bb","P13":{"native":{"ordinal":527,"physical":528,"utc":"2026-12-29T08:52:19.308Z","sha256_short12":"a1fb4313da34"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[398494,397527,0,485,198,398979],"total":[22266050,21866353,0,41877,6454,22307927],"peak_native":{"ordinal":527,"physical":528,"utc":"2026-12-29T08:52:19.308Z","sha256_short12":"a1fb4313da34"},"peak_last":[398494,397527,0,485,198,398979],"peak_total":[22266050,21866353,0,41877,6454,22307927],"context_window":475000}}
  "D": {"role":"补证成品签前四案","signed_at":"2026-12-29T17:00:04.639436+08:00","sample_or_initial_cells":96,"sample_return":{"ordinal":634,"physical":635,"utc":"2026-12-29T08:57:07.315Z","sha256_short12":"59ab92154705"},"sample_sha256_short12":"52a270852a4c","P13":{"native":{"ordinal":648,"physical":649,"utc":"2026-12-29T08:59:57.130Z","sha256_short12":"9a73ac4e2849"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[434131,423688,0,516,193,434647],"total":[29758804,29323314,0,69785,10034,29828589],"peak_native":{"ordinal":648,"physical":649,"utc":"2026-12-29T08:59:57.130Z","sha256_short12":"9a73ac4e2849"},"peak_last":[434131,423688,0,516,193,434647],"peak_total":[29758804,29323314,0,69785,10034,29828589],"context_window":475000}}
  "T": {"role":"主表成品签前四案","signed_at":"2026-12-29T17:00:27.766234+08:00","sample_or_initial_cells":96,"sample_return":{"ordinal":662,"physical":663,"utc":"2026-12-29T09:00:15.118Z","sha256_short12":"99d0406bd34f"},"sample_sha256_short12":"2d194baadddc","P13":{"native":{"ordinal":663,"physical":664,"utc":"2026-12-29T09:00:15.120Z","sha256_short12":"7ebc4a6f6f54"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[435198,435088,0,45,0,435243],"total":[31063891,30627325,0,70121,10034,31134012],"peak_native":{"ordinal":663,"physical":664,"utc":"2026-12-29T09:00:15.120Z","sha256_short12":"7ebc4a6f6f54"},"peak_last":[435198,435088,0,45,0,435243],"peak_total":[31063891,30627325,0,70121,10034,31134012],"context_window":475000}}
  "E": {"role":"证据成品签前四案","signed_at":"2026-12-29T17:00:41.761070+08:00","sample_or_initial_cells":96,"sample_return":{"ordinal":681,"physical":682,"utc":"2026-12-29T09:00:37.338Z","sha256_short12":"5c112e590bb9"},"sample_sha256_short12":"2d7d5070522c","P13":{"native":{"ordinal":682,"physical":683,"utc":"2026-12-29T09:00:37.340Z","sha256_short12":"843749457c96"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[435965,435843,0,44,0,436009],"total":[32371020,31933644,0,70691,10412,32441711],"peak_native":{"ordinal":682,"physical":683,"utc":"2026-12-29T09:00:37.340Z","sha256_short12":"843749457c96"},"peak_last":[435965,435843,0,44,0,436009],"peak_total":[32371020,31933644,0,70691,10412,32441711],"context_window":475000}}
  "M": {"role":"索引成品签前四案","signed_at":"2026-12-29T17:01:01.689559+08:00","sample_or_initial_cells":96,"sample_return":{"ordinal":698,"physical":699,"utc":"2026-12-29T09:00:51.370Z","sha256_short12":"efcdb67cf3c1"},"sample_sha256_short12":"be4c4f9fb951","P13":{"native":{"ordinal":699,"physical":700,"utc":"2026-12-29T09:00:51.373Z","sha256_short12":"081c9948d7a1"},"order":["input_tokens","cached_input_tokens","cache_write_input_tokens","output_tokens","reasoning_output_tokens","total_tokens"],"last":[436381,436251,0,44,0,436425],"total":[33679761,33241926,0,70881,10412,33750642],"peak_native":{"ordinal":699,"physical":700,"utc":"2026-12-29T09:00:51.373Z","sha256_short12":"081c9948d7a1"},"peak_last":[436381,436251,0,44,0,436425],"peak_total":[33679761,33241926,0,70881,10412,33750642],"context_window":475000}}
final_sample_coordinates:
  "counts": [96,66,30,66]
  "cases": ["C05","C12","C17","C20"]
  "graph_origins": {"A":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/facts-and-boundaries.yaml","version":"EXEC-118 作者冻结","blob":"9b314b0336a5","sha256_short12":"6385403f237b","key":"YAML cells","used_at":"实际冻结 A","lines":[1,552],"byte_range":[0,246170],"five":[246170,552,0,0,"6385403f237b"]},"B":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/kernel-pcie-link-target-speed-paths.dot","version":"EXEC-118 作者冻结","blob":"1e4787b3770e","sha256_short12":"1db96f2c8901","key":"DOT arrows and payload","used_at":"实际冻结 B","lines":[1,796],"byte_range":[0,303142],"five":[303142,796,0,0,"1db96f2c8901"]}}
  "columns": ["key","physical_line","payload_begin","payload_end_exclusive","payload_sha256_short12"]
  "cells": {"C05/E01":{"A":["C05.A.identity",289,66347,67221,"abc9d300ba60"],"B":["b05_identity",604,108060,109092,"52bc7817eb17"],"value":{"type":"u8","slot":"ID","offset":0,"absolute":72,"width_bytes":1,"raw":16,"match":true,"status":"MATCH"},"A_stop":null,"B_stop":null},"C05/E02":{"A":["C05.A.header",290,67235,68294,"f0f6ab39481f"],"B":["b05_header",605,109161,110408,"01df4d333a0d"],"value":{"type":"u16","slot":"F","offset":2,"absolute":74,"width_bytes":2,"raw":66,"version":2,"role":4,"link":true,"version_role_expr_type":"int"},"A_stop":null,"B_stop":null},"C05/E03":{"A":["C05.A.status",291,68308,69144,"c68780d3731c"],"B":["b05_status",606,110475,111457,"bf8974d49271"],"value":{"type":"u16","slot":"S","offset":18,"absolute":90,"width_bytes":2,"raw":100},"A_stop":null,"B_stop":null},"C05/E04":{"A":["C05.A.current",292,69158,69749,"e239a41a6deb"],"B":["b05_current",607,111525,112216,"e075339799ce"],"value":{"type":"int","raw_code":4,"named":true,"gt_per_s":"16","unit":"GT/s"},"A_stop":null,"B_stop":null},"C05/E05":{"A":["C05.A.v2_gate",293,69763,70297,"bdf4daac3fd7"],"B":["b05_v2_gate",608,112284,112900,"285cea69fac2"],"value":{"type":"bool","value":true,"false_reason":null},"A_stop":null,"B_stop":null},"C05/E06":{"A":["C05.A.advertised",294,70311,72091,"18c9d27de83b"],"B":["b05_advertised",609,112972,115084,"55e19afa4872"],"value":{"type":"u32","slot":"K","offset":44,"absolute":116,"width_bytes":4,"raw":84,"expr_type":"unsigned int","bits":[{"mask":2,"masked":0,"set":false,"gt_per_s":"2.5"},{"mask":4,"masked":4,"set":true,"gt_per_s":"5"},{"mask":8,"masked":0,"set":false,"gt_per_s":"8"},{"mask":16,"masked":16,"set":true,"gt_per_s":"16"},{"mask":32,"masked":0,"set":false,"gt_per_s":"32"},{"mask":64,"masked":64,"set":true,"gt_per_s":"64"}],"named_gt_per_s":["5","16","64"],"other_bits":0},"A_stop":null,"B_stop":null},"C05/E07":{"A":["C05.A.control",295,72105,72953,"022b3449b58d"],"B":["b05_control",610,115153,116151,"601cd46c684a"],"value":{"type":"u16","slot":"T","offset":48,"absolute":120,"width_bytes":2,"raw":917},"A_stop":null,"B_stop":null},"C05/E08":{"A":["C05.A.target",296,72967,73555,"9ab00f2eaa10"],"B":["b05_target",611,116219,116907,"e41ab1f7a591"],"value":{"type":"int","raw_code":5,"named":true,"gt_per_s":"32","unit":"GT/s"},"A_stop":null,"B_stop":null},"C05/E09":{"A":["C05.A.control_fields",297,73569,74447,"529acedbe637"],"B":["b05_control_fields",612,116983,117981,"6af9dd189064"],"value":{"type":"record","expr_type":"int","hasd_masked":0,"hasd":false,"enter_comp_masked":16,"enter_comp":true,"tx_margin_masked":896,"tx_margin_raw":7},"A_stop":null,"B_stop":null},"C05/E10":{"A":["C05.A.flit",298,74461,75445,"629a4b38096d"],"B":["b05_flit",613,118047,119205,"692b26094adb"],"value":{"type":"u16","slot":"Z","offset":50,"absolute":122,"width_bytes":2,"raw":1025,"expr_type":"int","masked":1024,"flit":true},"A_stop":null,"B_stop":null},"C05/E11":{"A":["C05.A.membership",299,75459,76246,"cb43a43048b1"],"B":["b05_membership",614,119276,120181,"40b839cee6ce"],"value":{"type":"relation","status":"NAMED_MEMBER_QUERY","target_raw":5,"mask":32,"masked":0,"set":false,"gt_per_s":"32"},"A_stop":null,"B_stop":null},"C05/E12":{"A":["C05.A.comparison",300,76260,77203,"e3e28fd49a23"],"B":["b05_comparison",615,120252,121331,"78092bb99cca"],"value":{"type":"relation","current_raw":4,"target_raw":5,"raw_equal":false,"current_named":true,"target_named":true,"current_vs_target":"LOW","current_gt_per_s":"16","target_gt_per_s":"32","unit":"GT/s"},"A_stop":null,"B_stop":null},"C12/E01":{"A":["C12.A.identity",373,139346,140223,"6bc65b2883cc"],"B":["b12_identity",688,197527,198562,"74f0459d21b4"],"value":{"type":"u8","slot":"ID","offset":0,"absolute":128,"width_bytes":1,"raw":16,"match":true,"status":"MATCH"},"A_stop":null,"B_stop":null},"C12/E02":{"A":["C12.A.header",374,140237,141304,"eda2f8e2262b"],"B":["b12_header",689,198631,199886,"3d69e917e699"],"value":{"type":"u16","slot":"F","offset":2,"absolute":130,"width_bytes":2,"raw":146,"version":2,"role":9,"link":false,"version_role_expr_type":"int"},"A_stop":null,"B_stop":null},"C12/E03":{"A":["C12.A.status",375,141318,141934,"3984594095c4"],"B":["b12_status",690,199953,200661,"5d30d1bd02f4"],"value":null,"A_stop":{"root":"C12.A.status","reason":"NON_LINK_ROLE","via":["C12.A.status"]},"B_stop":{"root":"b12_status","reason":"NON_LINK_ROLE","via":["b12_status"]}},"C12/E04":{"A":["C12.A.current",376,141948,142458,"d0325850dacf"],"B":["b12_current",691,200729,201307,"e6bc82d09cb9"],"value":null,"A_stop":{"root":"C12.A.status","reason":"NON_LINK_ROLE","via":["C12.A.status","C12.A.current"]},"B_stop":{"root":"b12_status","reason":"NON_LINK_ROLE","via":["b12_status","b12_current"]}},"C12/E05":{"A":["C12.A.v2_gate",377,142472,143049,"54a0597adff4"],"B":["b12_v2_gate",692,201375,202042,"3dc7870795e4"],"value":{"type":"bool","value":false,"false_reason":"NON_LINK_ROLE"},"A_stop":null,"B_stop":null},"C12/E06":{"A":["C12.A.advertised",378,143063,143818,"aaa96024095a"],"B":["b12_advertised",693,202114,202975,"4fc012e92077"],"value":null,"A_stop":{"root":"C12.A.advertised","reason":"NON_LINK_ROLE","via":["C12.A.advertised"]},"B_stop":{"root":"b12_advertised","reason":"NON_LINK_ROLE","via":["b12_advertised"]}},"C12/E07":{"A":["C12.A.control",379,143832,144438,"827f84a4dff1"],"B":["b12_control",694,203044,203742,"64d05cf6b755"],"value":null,"A_stop":{"root":"C12.A.control","reason":"NON_LINK_ROLE","via":["C12.A.control"]},"B_stop":{"root":"b12_control","reason":"NON_LINK_ROLE","via":["b12_control"]}},"C12/E08":{"A":["C12.A.target",380,144452,144959,"ef6936db8f83"],"B":["b12_target",695,203810,204385,"86994012c79b"],"value":null,"A_stop":{"root":"C12.A.control","reason":"NON_LINK_ROLE","via":["C12.A.control","C12.A.target"]},"B_stop":{"root":"b12_control","reason":"NON_LINK_ROLE","via":["b12_control","b12_target"]}},"C12/E09":{"A":["C12.A.control_fields",381,144973,145700,"44744679b02d"],"B":["b12_control_fields",696,204461,205280,"d572f1aaf63f"],"value":null,"A_stop":{"root":"C12.A.control","reason":"NON_LINK_ROLE","via":["C12.A.control","C12.A.control_fields"]},"B_stop":{"root":"b12_control","reason":"NON_LINK_ROLE","via":["b12_control","b12_control_fields"]}},"C12/E10":{"A":["C12.A.flit",382,145714,146393,"6c87ed14330e"],"B":["b12_flit",697,205346,206129,"5bca48c91e65"],"value":null,"A_stop":{"root":"C12.A.flit","reason":"NON_LINK_ROLE","via":["C12.A.flit"]},"B_stop":{"root":"b12_flit","reason":"NON_LINK_ROLE","via":["b12_flit"]}},"C12/E11":{"A":["C12.A.membership",383,146407,147087,"9dc576ef028f"],"B":["b12_membership",698,206200,206964,"e9a54d870280"],"value":null,"A_stop":{"root":"C12.A.control","reason":"NON_LINK_ROLE","via":["C12.A.control","C12.A.target","C12.A.membership"]},"B_stop":{"root":"b12_control","reason":"NON_LINK_ROLE","via":["b12_control","b12_target","b12_membership"]}},"C12/E12":{"A":["C12.A.comparison",384,147101,147785,"db4123fa709a"],"B":["b12_comparison",699,207035,207803,"ca075b8e168a"],"value":null,"A_stop":{"root":"C12.A.control","reason":"NON_LINK_ROLE","via":["C12.A.control","C12.A.target","C12.A.comparison"]},"B_stop":{"root":"b12_control","reason":"NON_LINK_ROLE","via":["b12_control","b12_target","b12_comparison"]}},"C17/E01":{"A":["C17.A.identity",433,184551,185428,"f8f3d15a9c8b"],"B":["b17_identity",748,252790,253825,"d823a21687c3"],"value":{"type":"u8","slot":"ID","offset":0,"absolute":104,"width_bytes":1,"raw":16,"match":true,"status":"MATCH"},"A_stop":null,"B_stop":null},"C17/E02":{"A":["C17.A.header",434,185442,186504,"41490ca3b85b"],"B":["b17_header",749,253894,255144,"1f06a4e9a28b"],"value":{"type":"u16","slot":"F","offset":2,"absolute":106,"width_bytes":2,"raw":66,"version":2,"role":4,"link":true,"version_role_expr_type":"int"},"A_stop":null,"B_stop":null},"C17/E03":{"A":["C17.A.status",435,186518,187357,"c2fc7a6437b9"],"B":["b17_status",750,255211,256196,"408a7476b5cc"],"value":{"type":"u16","slot":"S","offset":18,"absolute":122,"width_bytes":2,"raw":101},"A_stop":null,"B_stop":null},"C17/E04":{"A":["C17.A.current",436,187371,187962,"10a74efb38ca"],"B":["b17_current",751,256264,256955,"f2931eebec98"],"value":{"type":"int","raw_code":5,"named":true,"gt_per_s":"32","unit":"GT/s"},"A_stop":null,"B_stop":null},"C17/E05":{"A":["C17.A.v2_gate",437,187976,188510,"0414729a46e8"],"B":["b17_v2_gate",752,257023,257639,"bd6a21fdcc4d"],"value":{"type":"bool","value":true,"false_reason":null},"A_stop":null,"B_stop":null},"C17/E06":{"A":["C17.A.advertised",438,188524,190298,"ba3d13209f36"],"B":["b17_advertised",753,257711,259813,"0e68165090ae"],"value":{"type":"u32","slot":"K","offset":44,"absolute":148,"width_bytes":4,"raw":96,"expr_type":"unsigned int","bits":[{"mask":2,"masked":0,"set":false,"gt_per_s":"2.5"},{"mask":4,"masked":0,"set":false,"gt_per_s":"5"},{"mask":8,"masked":0,"set":false,"gt_per_s":"8"},{"mask":16,"masked":0,"set":false,"gt_per_s":"16"},{"mask":32,"masked":32,"set":true,"gt_per_s":"32"},{"mask":64,"masked":64,"set":true,"gt_per_s":"64"}],"named_gt_per_s":["32","64"],"other_bits":0},"A_stop":null,"B_stop":null},"C17/E07":{"A":["C17.A.control",439,190312,190988,"c193d96f8c42"],"B":["b17_control",754,259882,260660,"0718523bd6ba"],"value":null,"A_stop":{"root":"C17.A.control","reason":"VALUE_ABSENT","via":["C17.A.control"]},"B_stop":{"root":"b17_control","reason":"VALUE_ABSENT","via":["b17_control"]}},"C17/E08":{"A":["C17.A.target",440,191002,191508,"5dbd5cb5daab"],"B":["b17_target",755,260728,261302,"6c7eb5d67b2e"],"value":null,"A_stop":{"root":"C17.A.control","reason":"VALUE_ABSENT","via":["C17.A.control","C17.A.target"]},"B_stop":{"root":"b17_control","reason":"VALUE_ABSENT","via":["b17_control","b17_target"]}},"C17/E09":{"A":["C17.A.control_fields",441,191522,192248,"a20b0922a656"],"B":["b17_control_fields",756,261378,262196,"13f973ee8dfd"],"value":null,"A_stop":{"root":"C17.A.control","reason":"VALUE_ABSENT","via":["C17.A.control","C17.A.control_fields"]},"B_stop":{"root":"b17_control","reason":"VALUE_ABSENT","via":["b17_control","b17_control_fields"]}},"C17/E10":{"A":["C17.A.flit",442,192262,193246,"b8e69741a479"],"B":["b17_flit",757,262262,263420,"852ef27d2329"],"value":{"type":"u16","slot":"Z","offset":50,"absolute":154,"width_bytes":2,"raw":1024,"expr_type":"int","masked":1024,"flit":true},"A_stop":null,"B_stop":null},"C17/E11":{"A":["C17.A.membership",443,193260,193939,"75059c65765c"],"B":["b17_membership",758,263491,264254,"c107051314b2"],"value":null,"A_stop":{"root":"C17.A.control","reason":"VALUE_ABSENT","via":["C17.A.control","C17.A.target","C17.A.membership"]},"B_stop":{"root":"b17_control","reason":"VALUE_ABSENT","via":["b17_control","b17_target","b17_membership"]}},"C17/E12":{"A":["C17.A.comparison",444,193953,194636,"7afb44babfb7"],"B":["b17_comparison",759,264325,265092,"656cb764d55c"],"value":null,"A_stop":{"root":"C17.A.control","reason":"VALUE_ABSENT","via":["C17.A.control","C17.A.target","C17.A.comparison"]},"B_stop":{"root":"b17_control","reason":"VALUE_ABSENT","via":["b17_control","b17_target","b17_comparison"]}},"C20/E01":{"A":["C20.A.identity",469,215076,215953,"00d0859f2b4e"],"B":["b20_identity",784,290195,291230,"7b904c9ead90"],"value":{"type":"u8","slot":"ID","offset":0,"absolute":128,"width_bytes":1,"raw":16,"match":true,"status":"MATCH"},"A_stop":null,"B_stop":null},"C20/E02":{"A":["C20.A.header",470,215967,217029,"653f58fdf0b7"],"B":["b20_header",785,291299,292549,"cc2cbf5a6d7d"],"value":{"type":"u16","slot":"F","offset":2,"absolute":130,"width_bytes":2,"raw":66,"version":2,"role":4,"link":true,"version_role_expr_type":"int"},"A_stop":null,"B_stop":null},"C20/E03":{"A":["C20.A.status",471,217043,217880,"2c37b5774b4c"],"B":["b20_status",786,292616,293599,"73e986e89e11"],"value":{"type":"u16","slot":"S","offset":18,"absolute":146,"width_bytes":2,"raw":98},"A_stop":null,"B_stop":null},"C20/E04":{"A":["C20.A.current",472,217894,218483,"941b07dd4f9b"],"B":["b20_current",787,293667,294356,"cc8d0890b186"],"value":{"type":"int","raw_code":2,"named":true,"gt_per_s":"5","unit":"GT/s"},"A_stop":null,"B_stop":null},"C20/E05":{"A":["C20.A.v2_gate",473,218497,219031,"5839de344219"],"B":["b20_v2_gate",788,294424,295040,"50bb49c926fe"],"value":{"type":"bool","value":true,"false_reason":null},"A_stop":null,"B_stop":null},"C20/E06":{"A":["C20.A.advertised",474,219045,220808,"39ac802fbc15"],"B":["b20_advertised",789,295112,297199,"d14918c47a47"],"value":{"type":"u32","slot":"K","offset":44,"absolute":172,"width_bytes":4,"raw":64,"expr_type":"unsigned int","bits":[{"mask":2,"masked":0,"set":false,"gt_per_s":"2.5"},{"mask":4,"masked":0,"set":false,"gt_per_s":"5"},{"mask":8,"masked":0,"set":false,"gt_per_s":"8"},{"mask":16,"masked":0,"set":false,"gt_per_s":"16"},{"mask":32,"masked":0,"set":false,"gt_per_s":"32"},{"mask":64,"masked":64,"set":true,"gt_per_s":"64"}],"named_gt_per_s":["64"],"other_bits":0},"A_stop":null,"B_stop":null},"C20/E07":{"A":["C20.A.control",475,220822,221666,"bbaa66515a40"],"B":["b20_control",790,297268,298262,"ea329b8f1a91"],"value":{"type":"u16","slot":"T","offset":48,"absolute":176,"width_bytes":2,"raw":6},"A_stop":null,"B_stop":null},"C20/E08":{"A":["C20.A.target",476,221680,222268,"ce60405fec9d"],"B":["b20_target",791,298330,299018,"5591d50d2b3a"],"value":{"type":"int","raw_code":6,"named":true,"gt_per_s":"64","unit":"GT/s"},"A_stop":null,"B_stop":null},"C20/E09":{"A":["C20.A.control_fields",477,222282,223154,"63d3e0ebc482"],"B":["b20_control_fields",792,299094,300086,"8c59f1303dce"],"value":{"type":"record","expr_type":"int","hasd_masked":0,"hasd":false,"enter_comp_masked":0,"enter_comp":false,"tx_margin_masked":0,"tx_margin_raw":0},"A_stop":null,"B_stop":null},"C20/E10":{"A":["C20.A.flit",478,223168,223914,"a0d279e049bd"],"B":["b20_flit",793,300152,301014,"2246f491253c"],"value":null,"A_stop":{"root":"C20.A.flit","reason":"LENGTH","via":["C20.A.flit"]},"B_stop":{"root":"b20_flit","reason":"LENGTH","via":["b20_flit"]}},"C20/E11":{"A":["C20.A.membership",479,223928,224714,"72993eac8d48"],"B":["b20_membership",794,301085,301989,"2b444872fc96"],"value":{"type":"relation","status":"NAMED_MEMBER_QUERY","target_raw":6,"mask":64,"masked":64,"set":true,"gt_per_s":"64"},"A_stop":null,"B_stop":null},"C20/E12":{"A":["C20.A.comparison",480,224728,225669,"a3ac568cf94b"],"B":["b20_comparison",795,302060,303137,"8b0bdb420608"],"value":{"type":"relation","current_raw":2,"target_raw":6,"raw_equal":false,"current_named":true,"target_named":true,"current_vs_target":"LOW","current_gt_per_s":"5","target_gt_per_s":"64","unit":"GT/s"},"A_stop":null,"B_stop":null}}
~~~

完整本地 P9 和项目运行均为 NOT_RUN。作者交回待 X18 串行发表，实际 G04 留到发表后另轮由原作者重取。
