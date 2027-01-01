---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-CDEV-RANGE-MAP-213"
batch: 213
record_type: "第 213 批字符设备号范围分析交付清单"
evidence_class: "阶段 2 固定源码及普通值推演、原内容字节及历史原笔"
produced_by: "gpt-6.2-sol"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-73"
author_task_id: "01a28e1c-d423-7c00-af14-65f2901bced6"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
published_by_expected: "MYOS2-A-X16"
subscription: "existing"
date: "2026-12-19"
date_timezone: "Asia/Shanghai"
base_snapshot: "time @ a039d9803ade（短12）"
lead_release_short12: "c65c97b5e1a8"
exec_parent_short12: "3c125777367a"
phase: 2
status: "final_candidate"
publication_state: "PENDING_PARENT_PUBLICATION"
mainline_acceptance: "PENDING"
actual_G04: "PENDING_POST_PUBLICATION"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R211-02","R211-03","R212-01","R212-02","R212-03","MyOS2:213:U213-01 及原 62 项技术待证保留各自授权与证据门"]
read_channel: "mixed"
read_channel_detail: "本人规范逐段原生读取、固定 Git 字节读，旧 Contents/API Blob 原始数据重取；本人 G00 是新独立取件。"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes: {"options_flags":"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\","panic":"\tthis_cpu = smp_processor_id();"}
self_check: {"verified_claims":6,"quotes_reconfirmed":6,"downgraded_to_inferred":0}
first_G00: "PASS"
first_G00_at: "2026-12-19T19:43:51+08:00"
write_retry_log: {"logical_operation":"作者阶段只读取件和候选冻结","attempt":0,"error_kind":"not_needed","remote_head_before_retry":null,"remote_effect_observed":null,"delay_or_intervening_work":null,"retry_action":"not_needed","final_readback":"PENDING_POST_PUBLICATION"}
usage_at_freeze: "现有订阅；此席精确令牌消耗由终端遥测封账，冻结时以实际可见记录为准，私有明细不入公开稿。"
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md","agent-workspace/conventions.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md"]
source_index_convention: "键与物理行同定位。actual_input 为直接字节，navigation 为定位阅读。行尾 LF 纳入摘要。内嵌原笔另给发表物理行。"
source_versions:
  A: {"commit_short12":"213 本批成品，发表待办","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","git_blob_short12":"f7b45f750652","bytes":429576,"LF":3072,"sha256_short12":"8af01894f93a"}
  AD212: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","git_blob_short12":"4a910f0ea337","bytes":69325,"LF":479,"sha256_short12":"39e48f098e2b"}
  B: {"commit_short12":"213 本批成品，发表待办","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","git_blob_short12":"34d7273b3e78","bytes":441944,"LF":3055,"sha256_short12":"71a1f230624a"}
  C283: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md","git_blob_short12":"59b2fd277dd4","bytes":99265,"LF":479,"sha256_short12":"d4646982e37e"}
  CONV: {"commit_short12":"435d601a7cec","path":"agent-workspace/conventions.md","git_blob_short12":"ca21465d1319","bytes":6041,"LF":63,"sha256_short12":"78cf52c177ed"}
  CP212: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md","git_blob_short12":"8ad8b178be34","bytes":11468,"LF":185,"sha256_short12":"5ad0a50fd7d1"}
  D: {"commit_short12":"213 本批成品，发表待办","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/deferred-findings.yaml","git_blob_short12":"9353dd80a875","bytes":586728,"LF":1976,"sha256_short12":"f3fd0791c6dc"}
  D212: {"commit_short12":"3c125777367a","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","git_blob_short12":"929aa725b8da","bytes":789007,"LF":505,"sha256_short12":"94b0e5417ead"}
  DOPT: {"commit_short12":"265f8a5a04cd","path":"mykernel/scripts/options_flags.cmake","git_blob_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f"}
  DPAN: {"commit_short12":"265f8a5a04cd","path":"mykernel/debug/panic.c","git_blob_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836"}
  E: {"commit_short12":"213 本批成品，发表待办","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/evidence.md","git_blob_short12":"48bdf9dbfa88","bytes":421820,"LF":1620,"sha256_short12":"f051ae49f179"}
  HOPT: {"commit_short12":"e8e60cd19540","path":"mykernel/scripts/options_flags.cmake","git_blob_short12":"69f129d529fe","bytes":2546,"LF":78,"sha256_short12":"fb42dce04a4a"}
  HPAN: {"commit_short12":"e8e60cd19540","path":"mykernel/debug/panic.c","git_blob_short12":"a66882bf491d","bytes":6476,"LF":213,"sha256_short12":"45f2862ffa29"}
  I212: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","bytes":64990,"LF":386,"sha256_short12":"9d4655d36cee","embedded_at_offset":93}
  OPT: {"commit_short12":"a039d9803ade","path":"mykernel/scripts/options_flags.cmake","git_blob_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f"}
  PAN: {"commit_short12":"a039d9803ade","path":"mykernel/debug/panic.c","git_blob_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836"}
  PRO: {"commit_short12":"435d601a7cec","path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","git_blob_short12":"ebb0e304cf48","bytes":10239,"LF":117,"sha256_short12":"3a38f239f4a8"}
  RET: {"commit_short12":"435d601a7cec","path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","git_blob_short12":"2dd70d822b3b","bytes":6281,"LF":79,"sha256_short12":"a60f26834a71"}
  T: {"commit_short12":"213 本批成品，发表待办","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md","git_blob_short12":"679f977359fc","bytes":77976,"LF":578,"sha256_short12":"27fb92938f75"}
  WO: {"commit_short12":"435d601a7cec","path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","git_blob_short12":"ddc6117ded77","bytes":90690,"LF":610,"sha256_short12":"199d80aca4e3"}
source_ranges:
  "A:1-3072": {"ref":"A:1-3072","bytes":429576,"LF":3072,"sha256_short12":"8af01894f93a","roles":["actual_input"]}
  "A:2608": {"ref":"A:2608","bytes":7,"LF":1,"sha256_short12":"42f6730b0019","roles":["actual_input"]}
  "A:2641": {"ref":"A:2641","bytes":7,"LF":1,"sha256_short12":"c98fcb36d06c","roles":["actual_input"]}
  "A:2674": {"ref":"A:2674","bytes":7,"LF":1,"sha256_short12":"74825ec671a1","roles":["actual_input"]}
  "A:2707": {"ref":"A:2707","bytes":7,"LF":1,"sha256_short12":"fa3e7546ef75","roles":["actual_input"]}
  "A:2762": {"ref":"A:2762","bytes":7,"LF":1,"sha256_short12":"a214e6867d12","roles":["actual_input"]}
  "A:2811": {"ref":"A:2811","bytes":7,"LF":1,"sha256_short12":"c5b84072c425","roles":["actual_input"]}
  "A:2914": {"ref":"A:2914","bytes":7,"LF":1,"sha256_short12":"3a349fd4cc1e","roles":["actual_input"]}
  "A:2947": {"ref":"A:2947","bytes":7,"LF":1,"sha256_short12":"7fba46ff65fe","roles":["actual_input"]}
  "A:2996": {"ref":"A:2996","bytes":1234,"LF":1,"sha256_short12":"bbc4e3765031","roles":["actual_input"]}
  "A:2997": {"ref":"A:2997","bytes":3005,"LF":1,"sha256_short12":"a0320744fb36","roles":["actual_input"]}
  "AD212:31-79": {"ref":"AD212:31-79","bytes":1466,"LF":49,"sha256_short12":"36cec3bb31ad","roles":["actual_input"]}
  "AD212:84-92": {"ref":"AD212:84-92","bytes":765,"LF":9,"sha256_short12":"918332ffd3be","roles":["actual_input"]}
  "B:1-3055": {"ref":"B:1-3055","bytes":441944,"LF":3055,"sha256_short12":"71a1f230624a","roles":["actual_input"]}
  "B:2604": {"ref":"B:2604","bytes":1116,"LF":1,"sha256_short12":"6cf6a0a9b0cc","roles":["actual_input"]}
  "B:2635": {"ref":"B:2635","bytes":1436,"LF":1,"sha256_short12":"6032eb31120d","roles":["actual_input"]}
  "B:2666": {"ref":"B:2666","bytes":1772,"LF":1,"sha256_short12":"9e878edfb957","roles":["actual_input"]}
  "B:2697": {"ref":"B:2697","bytes":2292,"LF":1,"sha256_short12":"be68276fdc19","roles":["actual_input"]}
  "B:2750": {"ref":"B:2750","bytes":2215,"LF":1,"sha256_short12":"b3d5c0538552","roles":["actual_input"]}
  "B:2797": {"ref":"B:2797","bytes":2854,"LF":1,"sha256_short12":"9728bb54a619","roles":["actual_input"]}
  "B:2898": {"ref":"B:2898","bytes":1122,"LF":1,"sha256_short12":"062d3bae8995","roles":["actual_input"]}
  "B:2929": {"ref":"B:2929","bytes":688,"LF":1,"sha256_short12":"b28dba27d9d3","roles":["actual_input"]}
  "B:2972": {"ref":"B:2972","bytes":1238,"LF":1,"sha256_short12":"55237f567c4b","roles":["actual_input"]}
  "B:2973": {"ref":"B:2973","bytes":3009,"LF":1,"sha256_short12":"2b729b021ab3","roles":["actual_input"]}
  "C283:304-318": {"ref":"C283:304-318","bytes":5524,"LF":15,"sha256_short12":"5e7f709dd811","roles":["actual_input"]}
  "C283:304-329": {"ref":"C283:304-329","bytes":10750,"LF":26,"sha256_short12":"d2b9f0013a54","roles":["actual_input"]}
  "C283:310-314": {"ref":"C283:310-314","bytes":2904,"LF":5,"sha256_short12":"7fb455d013d2","roles":["actual_input"]}
  "C283:356-376": {"ref":"C283:356-376","bytes":5549,"LF":21,"sha256_short12":"4a3f4df0f65c","roles":["actual_input"]}
  "C283:378-429": {"ref":"C283:378-429","bytes":37119,"LF":52,"sha256_short12":"72c7aacb6d98","roles":["actual_input"]}
  "C283:425-429": {"ref":"C283:425-429","bytes":2991,"LF":5,"sha256_short12":"adaa6f734000","roles":["actual_input"]}
  "C283:431-444": {"ref":"C283:431-444","bytes":2716,"LF":14,"sha256_short12":"2bb11a4783c0","roles":["actual_input"]}
  "C283:446-457": {"ref":"C283:446-457","bytes":2560,"LF":12,"sha256_short12":"7f4c9a364593","roles":["actual_input"]}
  "C283:469-477": {"ref":"C283:469-477","bytes":3230,"LF":9,"sha256_short12":"bde747baa709","roles":["actual_input"]}
  "CONV:5-9": {"ref":"CONV:5-9","bytes":1031,"LF":5,"sha256_short12":"42e426bb6bf2","roles":["actual_input"]}
  "CONV:6": {"ref":"CONV:6","bytes":196,"LF":1,"sha256_short12":"35a326e1d050","roles":["actual_input"]}
  "CP212:85-108": {"ref":"CP212:85-108","bytes":1956,"LF":24,"sha256_short12":"9800e3b53691","roles":["actual_input"]}
  "CP212:93-122": {"ref":"CP212:93-122","bytes":1963,"LF":30,"sha256_short12":"1268a1da4f83","roles":["actual_input"]}
  "D212:316-318": {"ref":"D212:316-318","bytes":444,"LF":3,"sha256_short12":"e5a1204d0b0f","roles":["actual_input"]}
  "D:1-1976": {"ref":"D:1-1976","bytes":586728,"LF":1976,"sha256_short12":"f3fd0791c6dc","roles":["actual_input"]}
  "D:1776": {"ref":"D:1776","bytes":182,"LF":1,"sha256_short12":"3dead9df17f5","roles":["actual_input"]}
  "DOPT:41": {"ref":"DOPT:41","bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}
  "DPAN:79": {"ref":"DPAN:79","bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}
  "E:1-1620": {"ref":"E:1-1620","bytes":421820,"LF":1620,"sha256_short12":"f051ae49f179","roles":["actual_input"]}
  "HOPT:40": {"ref":"HOPT:40","bytes":29,"LF":1,"sha256_short12":"c507a180ec1d","roles":["actual_input"]}
  "HPAN:79": {"ref":"HPAN:79","bytes":36,"LF":1,"sha256_short12":"274d8814828a","roles":["actual_input"]}
  "I212:169-198": {"ref":"I212:169-198","bytes":15799,"LF":30,"sha256_short12":"0460ff400a7d","published_lines":[262,291],"roles":["actual_input"]}
  "I212:200-206": {"ref":"I212:200-206","bytes":1224,"LF":7,"sha256_short12":"a172683169c6","published_lines":[293,299],"roles":["actual_input"]}
  "I212:202": {"ref":"I212:202","bytes":1018,"LF":1,"sha256_short12":"f6eba423e27a","published_lines":[295,295],"roles":["actual_input"]}
  "I212:346-355": {"ref":"I212:346-355","bytes":1663,"LF":10,"sha256_short12":"df03bd8ad8e7","published_lines":[439,448],"roles":["actual_input"]}
  "OPT:38-43": {"ref":"OPT:38-43","bytes":181,"LF":6,"sha256_short12":"097ec61e1864","roles":["actual_input"]}
  "OPT:41": {"ref":"OPT:41","bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}
  "OPT:57-60": {"ref":"OPT:57-60","bytes":125,"LF":4,"sha256_short12":"724dc81e3810","roles":["actual_input"]}
  "PAN:79": {"ref":"PAN:79","bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}
  "PRO:100-104": {"ref":"PRO:100-104","bytes":672,"LF":5,"sha256_short12":"931c8a6d7ad1","roles":["actual_input"]}
  "PRO:106-111": {"ref":"PRO:106-111","bytes":516,"LF":6,"sha256_short12":"297a35dda0cd","roles":["actual_input"]}
  "PRO:113-117": {"ref":"PRO:113-117","bytes":482,"LF":5,"sha256_short12":"635048918938","roles":["actual_input"]}
  "PRO:16-117": {"ref":"PRO:16-117","bytes":9078,"LF":102,"sha256_short12":"49004e9680d4","roles":["actual_input"]}
  "PRO:16-23": {"ref":"PRO:16-23","bytes":664,"LF":8,"sha256_short12":"e8d30de22590","roles":["actual_input"]}
  "PRO:26-37": {"ref":"PRO:26-37","bytes":1238,"LF":12,"sha256_short12":"7ae57650f92b","roles":["actual_input"]}
  "PRO:38-46": {"ref":"PRO:38-46","bytes":956,"LF":9,"sha256_short12":"f2f7dfb0bd3c","roles":["actual_input"]}
  "PRO:46-50": {"ref":"PRO:46-50","bytes":430,"LF":5,"sha256_short12":"4c27904561bf","roles":["actual_input"]}
  "PRO:51-55": {"ref":"PRO:51-55","bytes":502,"LF":5,"sha256_short12":"8e6e05731968","roles":["actual_input"]}
  "PRO:56-67": {"ref":"PRO:56-67","bytes":669,"LF":12,"sha256_short12":"d24b2fbbd55d","roles":["actual_input"]}
  "PRO:69": {"ref":"PRO:69","bytes":144,"LF":1,"sha256_short12":"c7c06dcaf4b5","roles":["actual_input"]}
  "PRO:71-76": {"ref":"PRO:71-76","bytes":497,"LF":6,"sha256_short12":"3f60cf45a17f","roles":["actual_input"]}
  "PRO:77-91": {"ref":"PRO:77-91","bytes":1561,"LF":15,"sha256_short12":"5c5b12d7ca83","roles":["actual_input"]}
  "PRO:93-98": {"ref":"PRO:93-98","bytes":899,"LF":6,"sha256_short12":"cad61a65ad54","roles":["actual_input"]}
  "RET:1-79": {"ref":"RET:1-79","bytes":6281,"LF":79,"sha256_short12":"a60f26834a71","roles":["actual_input"]}
  "T:1-578": {"ref":"T:1-578","bytes":77976,"LF":578,"sha256_short12":"27fb92938f75","roles":["actual_input"]}
  "WO:515-610": {"ref":"WO:515-610","bytes":17970,"LF":96,"sha256_short12":"86d337d07935","roles":["actual_input"]}
  "WO:598-610": {"ref":"WO:598-610","bytes":3832,"LF":13,"sha256_short12":"50561e560ffe","roles":["actual_input"]}
consumption_index:
  "205": {"key":null,"sources":[["C283:304-329","actual_input"],["CP212:85-108","actual_input"],["AD212:31-79","actual_input"],["AD212:84-92","actual_input"],["C283:431-444","actual_input"]]}
  "207": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2608","actual_input"],["A:2641","actual_input"],["A:2674","actual_input"],["A:2707","actual_input"],["A:2762","actual_input"],["A:2811","actual_input"],["A:2914","actual_input"],["A:2947","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2604","actual_input"],["B:2635","actual_input"],["B:2666","actual_input"],["B:2697","actual_input"],["B:2750","actual_input"],["B:2797","actual_input"],["B:2898","actual_input"],["B:2929","actual_input"],["I212:169-198","actual_input"]]}
  "209": {"key":null,"sources":[["C283:431-444","actual_input"]]}
  "213": {"key":"MANIFEST.md","sources":[["C283:431-444","actual_input"]]}
  "214": {"key":"kernel-cdev-range-map.md","sources":[["T:1-578","actual_input"],["C283:431-444","actual_input"]]}
  "215": {"key":"facts-and-boundaries.yaml","sources":[["A:1-3072","actual_input"],["C283:431-444","actual_input"]]}
  "216": {"key":"kernel-cdev-range-map-paths.dot","sources":[["B:1-3055","actual_input"],["C283:431-444","actual_input"]]}
  "217": {"key":"deferred-findings.yaml","sources":[["D:1-1976","actual_input"],["C283:431-444","actual_input"]]}
  "218": {"key":"evidence.md","sources":[["E:1-1620","actual_input"],["C283:431-444","actual_input"]]}
  "220": {"key":null,"sources":[["WO:515-610","actual_input"],["CP212:85-108","actual_input"],["C283:304-318","actual_input"]]}
  "222": {"key":null,"sources":[["C283:304-329","actual_input"],["CP212:85-108","actual_input"],["AD212:31-79","actual_input"],["AD212:84-92","actual_input"],["WO:515-610","actual_input"]]}
  "223": {"key":null,"sources":[["C283:469-477","actual_input"],["CP212:93-122","actual_input"]]}
  "224": {"key":null,"sources":[["WO:515-610","actual_input"],["C283:310-314","actual_input"]]}
  "226": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "227": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "228": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "229": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "230": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "231": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "232": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "233": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "234": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "235": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "236": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "237": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "238": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "239": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "240": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "241": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "242": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "243": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "244": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "245": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "246": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "247": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "248": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "249": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "250": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "251": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "252": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "253": {"key":"personal_reading","sources":[["WO:515-610","actual_input"]]}
  "255": {"key":null,"sources":[["C283:356-376","actual_input"],["I212:202","actual_input"],["C283:425-429","actual_input"]]}
  "257": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "258": {"key":"A/S/counts","sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "259": {"key":"A/W/counts","sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "260": {"key":"A/C/counts","sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "261": {"key":null,"sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "262": {"key":"B/S/counts","sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "263": {"key":"B/W/counts","sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "264": {"key":"B/C/counts","sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "265": {"key":null,"sources":[["D:1776","actual_input"],["I212:200-206","actual_input"],["I212:346-355","actual_input"],["D212:316-318","actual_input"],["C283:425-429","actual_input"]]}
  "267": {"key":null,"sources":[["PRO:16-117","actual_input"],["CONV:5-9","actual_input"],["RET:1-79","actual_input"]]}
  "271": {"key":"P1","sources":[["PRO:16-23","actual_input"]]}
  "272": {"key":"P2","sources":[["PRO:26-37","actual_input"],["C283:446-457","actual_input"],["E:1-1620","actual_input"]]}
  "273": {"key":"P3","sources":[["PRO:38-46","actual_input"],["OPT:41","actual_input"],["PAN:79","actual_input"],["DOPT:41","actual_input"],["DPAN:79","actual_input"],["HOPT:40","actual_input"],["HPAN:79","actual_input"]]}
  "274": {"key":"P4","sources":[["PRO:46-50","actual_input"],["OPT:38-43","actual_input"],["OPT:57-60","actual_input"]]}
  "275": {"key":"P5","sources":[["PRO:51-55","actual_input"]]}
  "276": {"key":"P6","sources":[["PRO:56-67","actual_input"],["E:1-1620","actual_input"]]}
  "277": {"key":"P7","sources":[["PRO:69","actual_input"],["C283:378-429","actual_input"]]}
  "278": {"key":"P8","sources":[["PRO:71-76","actual_input"],["C283:431-444","actual_input"]]}
  "279": {"key":"P9","sources":[["PRO:77-91","actual_input"]]}
  "280": {"key":"P10","sources":[["PRO:93-98","actual_input"]]}
  "281": {"key":"P11","sources":[["PRO:100-104","actual_input"]]}
  "282": {"key":"P12","sources":[["PRO:106-111","actual_input"],["C283:431-444","actual_input"]]}
  "283": {"key":"P13","sources":[["PRO:113-117","actual_input"],["WO:598-610","actual_input"]]}
  "285": {"key":null,"sources":[["CONV:6","actual_input"]]}
  "287": {"key":null,"sources":[["CONV:6","actual_input"]]}
  "289": {"key":null,"sources":[["C283:469-477","actual_input"],["WO:598-610","actual_input"],["RET:1-79","actual_input"]]}
---

# 第 213 批字符设备号范围分析交付清单

经正式指派，MYOS2-LEAD-002-CODEX-EXEC-73 完成两路静态分析和五项补正候选。两路得到同一对象和下标，六案命中、两案返空。作者冻结等待 X16 发表，正式主线验收待独审。

## 文件与取用

| 件 | 文件 | 读取方式 |
| --- | --- | --- |
| M | MANIFEST.md | 本清单、范围、过程和协议自检 |
| T | kernel-cdev-range-map.md | 登记链、按号查找和分层返回，另有三项 212 补正正文。Blob 短12 679f977359fc，77976 字节，SHA-256 短12 27fb92938f75。 |
| A | facts-and-boundaries.yaml | 逐动作及快照，第一份有向邻接及数值坐标。Blob 短12 f7b45f750652，429576 字节，SHA-256 短12 8af01894f93a。 |
| B | kernel-cdev-range-map-paths.dot | 由区间排链而来，实际 DOT 有向边与每案属性。Blob 短12 34d7273b3e78，441944 字节，SHA-256 短12 71a1f230624a。 |
| D | deferred-findings.yaml | 148 个继承限定 ID、五项待审及一个新技术待证。Blob 短12 9353dd80a875，586728 字节，SHA-256 短12 f3fd0791c6dc。 |
| E | evidence.md | 六个定义窗、金丝雀、两份图样本、五项补正原证。Blob 短12 48bdf9dbfa88，421820 字节，SHA-256 短12 f051ae49f179。 |

## 接收、首读与冻结时点

工作令 §30/31 及 Owner 原生轮 01a28dbb-f36d-7af1-837b-1b74b87df415。发布提交 c65c97b5e1a8 含三件，212 G04 回读为 2026-12-19T19:42:49+08:00，213 派单前进度为 2/5、X16=12、12/20。213 首 G00 时四直接先端为 lead c65c97b5e1a8, exec 3c125777367a, time a039d9803ade, master 265f8a5a04cd，写者锁空、作者结果目录空。
PR16 的 issue/行评/reviews 各页到空为 {"issue-comments":[50,0],"inline-comments":[0],"reviews":[1,0]}。PR17 为 {"issue-comments":[100,100,100,100,27,0],"inline-comments":[0],"reviews":[30,0]}。登记正/负精确项为 546/1011。本人的正式作者回执在起点尚未出现。两 PR 实为原 head/base。
本人实读 28 项，13 段逐段确认。末段的最后完整行为 FULL-RULES.md L572，确认 2026-12-19T19:43:56+08:00。MA 共用 1.1-r10.359 为 MyOS2 当前采用版。Mne 范围限定位与接收规范。本地读账存本人任务目录。

- lead/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md L1–610，SHA-256 短12 199d80aca4e3
- lead/agent-workspace/README.md L1–52，SHA-256 短12 3eacc59b473a
- lead/agent-workspace/conventions.md L1–63，SHA-256 短12 78cf52c177ed
- lead/agent-workspace/tasks/00-gpt-task-protocol-v2.md L1–117，SHA-256 短12 3a38f239f4a8
- lead/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md L1–108，SHA-256 短12 87611ad53e68
- lead/agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md L1–41，SHA-256 短12 9fbdaf9a174b
- lead/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md L1–45，SHA-256 短12 3c4665950f27
- lead/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L1–79，SHA-256 短12 a60f26834a71
- lead/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md L1–68，SHA-256 短12 4170527390d2
- lead/agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md L1–58，SHA-256 短12 e2f8e1ad062d
- lead/agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md L1–65，SHA-256 短12 256e51a561a5
- lead/agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md L1–68，SHA-256 短12 94610f2cbccc
- lead/agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md L1–140，SHA-256 短12 b48ecd092860
- lead/agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md L1–59，SHA-256 短12 078c013e797e
- lead/agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md L1–67，SHA-256 短12 15df133f06ce
- lead/agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md L1–122，SHA-256 短12 5663f6a293fe
- snapshots/guidance/Meta-Agent/016ab9422da4/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md L1–17，SHA-256 短12 747381e11a89
- snapshots/guidance/Meta-Agent/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md L1–35，SHA-256 短12 d93ef66c34dc
- snapshots/guidance/Meta-Agent/590e4eb16508/reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md L1–33，SHA-256 短12 2895ff5b585b
- snapshots/guidance/Meta-Agent/b234c6c91a2e/current/behavior-guidance-entry.md L1–49，SHA-256 短12 b6f90a7ded46
- snapshots/guidance/Meta-Agent/b234c6c91a2e/agent-guidance/model-registry.md L1–94，SHA-256 短12 d028276fd654
- snapshots/guidance/Mnemosyne/273f02080353/README.md L1–44，SHA-256 短12 6470d9888f7e
- snapshots/guidance/Mnemosyne/273f02080353/commands/receive-mnemosyne-handoff.md L1–86，SHA-256 短12 27c9c8ae49f3
- snapshots/guidance/Mnemosyne/273f02080353/current/human-approved-spec.md L186–205，SHA-256 短12 6565dda20b88
- snapshots/guidance/Mnemosyne/273f02080353/notes/registries/project-research-display-name-registry-v0.1.md L445–595，SHA-256 短12 44623fc0b5cd
- snapshots/guidance/review-kit/README.md L1–19，SHA-256 短12 2022395d8ee4
- snapshots/guidance/review-kit/archive/agent-guidance/norm-candidates/README.md L1–94，SHA-256 短12 8a04c2610fe0
- snapshots/guidance/review-kit/FULL-RULES.md L1–572，SHA-256 短12 c875594cc212

## 图与历史总数

- A 图各项为 72/43/29/68（格/正格/零格/实遍历），W04/W06/W08 样本 27/17/10/39，遍历向量 8/1/22/14/8/1/7/6/1。终点计数 FOUND 6、NULL_RETURN 2，孤点 0。
- A S 组 {"cases":5,"event_rows":982,"observed":981,"entry":5,"inner_call":5,"inner_return":5,"boundary_call":6,"boundary_return":6,"top_return":5,"read":19,"write":611,"equal_writes":0,"tested":306,"not_evaluated":0}
- A W 组 {"cases":8,"event_rows":332,"observed":328,"entry":8,"inner_call":7,"inner_return":7,"boundary_call":0,"boundary_return":0,"top_return":8,"read":99,"write":72,"equal_writes":0,"tested":78,"not_evaluated":4}
- A C 组 {"cases":2,"event_rows":26,"observed":24,"entry":2,"inner_call":1,"inner_return":1,"boundary_call":1,"boundary_return":1,"top_return":2,"read":0,"write":7,"equal_writes":0,"tested":5,"not_evaluated":0}
- B 图各项为 72/43/29/68（格/正格/零格/实遍历），W04/W06/W08 样本 27/17/10/39，遍历向量 8/1/22/14/8/1/7/6/1。终点计数 FOUND 6、NULL_RETURN 2，孤点 0。
- B S 组 {"cases":5,"event_rows":982,"observed":981,"entry":5,"inner_call":5,"inner_return":5,"boundary_call":6,"boundary_return":6,"top_return":5,"read":19,"write":611,"equal_writes":0,"tested":306,"not_evaluated":0}
- B W 组 {"cases":8,"event_rows":332,"observed":328,"entry":8,"inner_call":7,"inner_return":7,"boundary_call":0,"boundary_return":0,"top_return":8,"read":99,"write":72,"equal_writes":0,"tested":78,"not_evaluated":4}
- B C 组 {"cases":2,"event_rows":26,"observed":24,"entry":2,"inner_call":1,"inner_return":1,"boundary_call":1,"boundary_return":1,"top_return":2,"read":0,"write":7,"equal_writes":0,"tested":5,"not_evaluated":0}
- 台账口径为闭项、开放文档、技术待证。211 作者 77/3/61，211 后审 79/4/61，212 作者 79/4/62，212 后审 81/5/62。213 作者冻结 81/5/63，共 149；作者签闭 0。

## 协议按项自检

| 项 | 状态 | 范围 |
| --- | --- | --- |
| P1 | PASS | 分别扫六件连续 40 位十六进制、私有绝对路径与密钥式标记。P1 扫描与引文计数分列。 |
| P2 | PASS | E 的 6 条短引逐字重开，定义体范围独立核对。 |
| P3 | PASS | 从三个完整 ref 取实际提交对象与两份对应 Blob，保留 time/direct master 同字节和历史组异字节。 |
| P4 | 限定 | 命题限于实际已求值的所列夹具。disabled/无调用者不作推断，固定前提可追配置文字。 |
| P5 | PASS | 六件各自位置、文件版本与实际读取索引闭合。没有外部技术断言需引。 |
| P6 | 6/6/0 | 六件分布 0/0/0/0/0/6。E 短窗 6 条逐字回源。 |
| P7 | PASS | 缺据保持未证状态，直接输入、定位导航、历史和本批各有可重开证据。 |
| P8 | PASS | 本批仅六件，旧证只读。 |
| P9 | NOT_RUN | 文本自检十三项分别覆盖 P1、定义、路径、端点、跨件分母、外部出处、分支、开工引文和通道、无代码变更、无补丁、阶段范围、正式已分件、强制六锚。完整本地 P9 未做。 |
| P10 | N/A | 交付为分析报告、结构化普通值和图。无内核改动件或脚本件。 |
| P11 | N/A | 本件使用固定源码与已核历史裁定。没有把第一波来源字段当作事实依据。 |
| P12 | PASS | 合同给三专题的约定范围、5 个补正及六个正式文件均覆盖。 |
| P13 | 登记 | 作者客户端 gpt-6.2-sol / max，后台 UNATTESTED。原生身份绑定见本头。仅现有订阅。 |

启动自检逐字公约

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

作者与唯一发表人分工按工作令；本人阶段的 Git/远端写入零，原 GitHub 状态从 213 首 G00 和冻结前本地对象复查确认。主线发表后本人另轮独立 G04，届时完成停笔回执。阶段 2 完整本地 P9、项目程序脚本、编译、预处理、Graphviz、QEMU、真实 I/O、安全测试为 NOT_RUN。
