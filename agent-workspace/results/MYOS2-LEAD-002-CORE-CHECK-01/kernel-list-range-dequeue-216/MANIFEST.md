---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-LIST-RANGE-DEQUEUE-216"
batch: 216
record_type: "manifest"
evidence_class: "阶段 2 固定源码、普通有效队列与原件字节"
produced_by: "gpt-6.2-sol"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-76"
author_task_id: "01a28f92-1e91-7df3-a458-69e8cd9f1aec"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X16"
subscription: "existing"
date: "2026-12-20"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade（短12）"
lead_release_short12: "10d0cab62e60"
exec_parent_short12: "db74f81d30f9"
status: "AUTHOR_FROZEN_PENDING_PUBLICATION"
phase: 2
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
actual_G04: "PENDING_POST_PUBLICATION"
mainline_acceptance: "PENDING"
technical_scope: "固定源码及普通有效对象的纸面模型"
open_questions: ["六项补正待独审；第 215 批原判 R211-02 / D00-211 的签闭是历史。","66 项技术待证按各原登记重开。U216-01 需同一次队列操作的可信原始观察及对应授权。"]
source_uses: {"现时原令与作者派单":[{"$window":"RESUME216:1-42"},{"$window":"DISPATCH216:1-16"},{"$window":"ROLE216:1-20"},{"$window":"WO:577-610"},{"$window":"G00216:1-237"},{"$window":"LEDGER216:1-10"}],"历史放行、原停点与独审":[{"$window":"C286:718-749"},{"$window":"AD215:62-95"},{"$window":"K215:86-109"},{"$window":"PUB215:1-231"}],"实际双图各自的明确总数和样本":[{"$window":"A216:1359-1359"},{"$window":"B216:1284-1284"}],"本批其余成果的可消费行":[{"$window":"T216:1-1255"},{"$window":"D216:3484-3643"},{"$window":"D216:3735-3735"},{"$window":"D216:3766-3771"},{"$window":"E216:2873-2920"},{"$window":"E216:2864-2869"}],"分支源哨兵":[{"$window":"OPT:41-41"},{"$window":"PAN:79-79"},{"$window":"DOPT:41-41"},{"$window":"DPAN:79-79"},{"$window":"HOPT:40-40"},{"$window":"HPAN:79-79"}],"P1–P13、原始启动句和读写日程":[{"$window":"PRO:1-117"},{"$window":"CONV:5-11"},{"$window":"RETRY:73-77"},{"$window":"C286:887-925"},{"$window":"I215:217-235"},{"$window":"ROLE216:9-22"}],"第 215 批真实发表固定对象":[{"$window":"AD215:1-493"},{"$window":"K215:1-191"},{"$window":"C286:1-927"}]}
source_versions: {"A216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml","version":"216 作者本机冻结","git_blob_short12":"24deece3c901","bytes":244657,"LF":1359,"sha256_short12":"6deeb30b5ca9"},"AD215":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","version":"10d0cab62e60","git_blob_short12":"270de851754f","bytes":53787,"LF":493,"sha256_short12":"6157cb915525"},"B216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot","version":"216 作者本机冻结","git_blob_short12":"9ac10766d951","bytes":264143,"LF":1285,"sha256_short12":"b5cca1a6ac82"},"C286":{"path":"agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md","version":"10d0cab62e60","git_blob_short12":"037ada80eae5","bytes":79063,"LF":927,"sha256_short12":"630dbcf04ae1"},"CONV":{"path":"agent-workspace/conventions.md","version":"37b5348b63c1","git_blob_short12":"ca21465d1319","bytes":6041,"LF":63,"sha256_short12":"78cf52c177ed"},"D216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","version":"216 作者本机冻结","git_blob_short12":"cbb2c3667c7d","bytes":2152991,"LF":3771,"sha256_short12":"72272935a77f"},"DISPATCH216":{"path":"snapshots/window-216-220/round-216/dispatches/author.json","version":"本机原件","git_blob_short12":"623637df84e1","bytes":643,"LF":17,"sha256_short12":"714b60afd068"},"DOPT":{"path":"mykernel/scripts/options_flags.cmake","version":"265f8a5a04cd","git_blob_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f"},"DPAN":{"path":"mykernel/debug/panic.c","version":"265f8a5a04cd","git_blob_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836"},"E216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md","version":"216 作者本机冻结","git_blob_short12":"e8f51db56b81","bytes":1404180,"LF":3269,"sha256_short12":"46f8924dfb15"},"G00216":{"path":"snapshots/window-216-220/round-216/author-g00/verified.json","version":"本机原件","git_blob_short12":"cfa7d009beba","bytes":4577,"LF":237,"sha256_short12":"ef726324d163"},"HOPT":{"path":"mykernel/scripts/options_flags.cmake","version":"e8e60cd19540","git_blob_short12":"69f129d529fe","bytes":2546,"LF":78,"sha256_short12":"fb42dce04a4a"},"HPAN":{"path":"mykernel/debug/panic.c","version":"e8e60cd19540","git_blob_short12":"a66882bf491d","bytes":6476,"LF":213,"sha256_short12":"45f2862ffa29"},"I215":{"path":"snapshots/window-211-215/round-215/reviewer-notes/original.md","version":"本机具名留存","git_blob_short12":"fded31217f65","bytes":49396,"LF":399,"sha256_short12":"f32bd6017059"},"K215":{"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md","version":"10d0cab62e60","git_blob_short12":"a7ee67c50520","bytes":12111,"LF":191,"sha256_short12":"ed97a5967aef"},"LEDGER216":{"path":"snapshots/window-216-220/work-216/author/read-ledger.json","version":"本机原件","git_blob_short12":"5279885ed6e7","bytes":19453,"LF":699,"sha256_short12":"32379bc4d8ba"},"OPT":{"path":"mykernel/scripts/options_flags.cmake","version":"a039d9803ade","git_blob_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f"},"PAN":{"path":"mykernel/debug/panic.c","version":"a039d9803ade","git_blob_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836"},"PRO":{"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","version":"37b5348b63c1","git_blob_short12":"ebb0e304cf48","bytes":10239,"LF":117,"sha256_short12":"3a38f239f4a8"},"PUB215":{"path":"snapshots/window-211-215/round-215/after-lead/verified.json","version":"本机原件","git_blob_short12":"4a6e99650ff9","bytes":4288,"LF":231,"sha256_short12":"00ddca4d9b3f"},"RESUME216":{"path":"snapshots/window-216-220/owner-resume.bound.json","version":"本机原件","git_blob_short12":"19c701a9dd06","bytes":1723,"LF":42,"sha256_short12":"6e0f403ec199"},"RETRY":{"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","version":"37b5348b63c1","git_blob_short12":"2dd70d822b3b","bytes":6281,"LF":79,"sha256_short12":"a60f26834a71"},"ROLE216":{"path":"snapshots/window-216-220/roles.md","version":"本机原件","git_blob_short12":"661ad187639e","bytes":6650,"LF":22,"sha256_short12":"ca09e9f30b1e"},"T216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md","version":"216 作者本机冻结","git_blob_short12":"cf6eb2b4a45e","bytes":235626,"LF":1255,"sha256_short12":"4901bda5ab2f"},"WO":{"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","version":"37b5348b63c1","git_blob_short12":"ddc6117ded77","bytes":90690,"LF":610,"sha256_short12":"199d80aca4e3"}}
source_ranges:
  RESUME216:1-42: {"source":"RESUME216","lines":[1,42],"bytes":1723,"LF":42,"sha256_short12":"6e0f403ec199"}
  DISPATCH216:1-16: {"source":"DISPATCH216","lines":[1,16],"bytes":641,"LF":16,"sha256_short12":"8593930c0b3e"}
  ROLE216:1-20: {"source":"ROLE216","lines":[1,20],"bytes":6452,"LF":20,"sha256_short12":"b846a93527ed"}
  WO:577-610: {"source":"WO","lines":[577,610],"bytes":6559,"LF":34,"sha256_short12":"c6043d57407f"}
  G00216:1-237: {"source":"G00216","lines":[1,237],"bytes":4577,"LF":237,"sha256_short12":"ef726324d163"}
  LEDGER216:1-10: {"source":"LEDGER216","lines":[1,10],"bytes":254,"LF":10,"sha256_short12":"687adab44e34"}
  C286:718-749: {"source":"C286","lines":[718,749],"bytes":10907,"LF":32,"sha256_short12":"d7dcf75cda89"}
  AD215:62-95: {"source":"AD215","lines":[62,95],"bytes":1227,"LF":34,"sha256_short12":"6f589cc505eb"}
  K215:86-109: {"source":"K215","lines":[86,109],"bytes":1970,"LF":24,"sha256_short12":"22ddcac58a59"}
  PUB215:1-231: {"source":"PUB215","lines":[1,231],"bytes":4288,"LF":231,"sha256_short12":"00ddca4d9b3f"}
  A216:1359-1359: {"source":"A216","lines":[1359,1359],"bytes":1953,"LF":1,"sha256_short12":"861578ace079"}
  B216:1284-1284: {"source":"B216","lines":[1284,1284],"bytes":1957,"LF":1,"sha256_short12":"717dab49f031"}
  T216:1-1255: {"source":"T216","lines":[1,1255],"bytes":235626,"LF":1255,"sha256_short12":"4901bda5ab2f"}
  D216:3484-3643: {"source":"D216","lines":[3484,3643],"bytes":271963,"LF":160,"sha256_short12":"335b1b9c13ba"}
  D216:3735-3735: {"source":"D216","lines":[3735,3735],"bytes":944,"LF":1,"sha256_short12":"f5251389869a"}
  D216:3766-3771: {"source":"D216","lines":[3766,3771],"bytes":613793,"LF":6,"sha256_short12":"3974163e9793"}
  E216:2873-2920: {"source":"E216","lines":[2873,2920],"bytes":34592,"LF":48,"sha256_short12":"04a8d261b142"}
  E216:2864-2869: {"source":"E216","lines":[2864,2869],"bytes":2184,"LF":6,"sha256_short12":"15cd8615eee7"}
  OPT:41-41: {"source":"OPT","lines":[41,41],"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"}
  PAN:79-79: {"source":"PAN","lines":[79,79],"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"}
  DOPT:41-41: {"source":"DOPT","lines":[41,41],"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"}
  DPAN:79-79: {"source":"DPAN","lines":[79,79],"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"}
  HOPT:40-40: {"source":"HOPT","lines":[40,40],"bytes":29,"LF":1,"sha256_short12":"c507a180ec1d"}
  HPAN:79-79: {"source":"HPAN","lines":[79,79],"bytes":36,"LF":1,"sha256_short12":"274d8814828a"}
  PRO:1-117: {"source":"PRO","lines":[1,117],"bytes":10239,"LF":117,"sha256_short12":"3a38f239f4a8"}
  CONV:5-11: {"source":"CONV","lines":[5,11],"bytes":1052,"LF":7,"sha256_short12":"0f220c30b190"}
  RETRY:73-77: {"source":"RETRY","lines":[73,77],"bytes":750,"LF":5,"sha256_short12":"4b20a3a04946"}
  C286:887-925: {"source":"C286","lines":[887,925],"bytes":9384,"LF":39,"sha256_short12":"a43775f963aa"}
  I215:217-235: {"source":"I215","lines":[217,235],"bytes":1369,"LF":19,"sha256_short12":"73ea1b39366a"}
  ROLE216:9-22: {"source":"ROLE216","lines":[9,22],"bytes":4438,"LF":14,"sha256_short12":"0d26ff322a03"}
  AD215:1-493: {"source":"AD215","lines":[1,493],"bytes":53787,"LF":493,"sha256_short12":"6157cb915525"}
  K215:1-191: {"source":"K215","lines":[1,191],"bytes":12111,"LF":191,"sha256_short12":"ed97a5967aef"}
  C286:1-927: {"source":"C286","lines":[1,927],"bytes":79063,"LF":927,"sha256_short12":"630dbcf04ae1"}
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot","agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md","agent-workspace/conventions.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","snapshots/window-216-220/round-216/dispatches/author.json","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md","snapshots/window-216-220/round-216/author-g00/verified.json","snapshots/window-211-215/round-215/reviewer-notes/original.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md","snapshots/window-216-220/work-216/author/read-ledger.json","agent-workspace/tasks/00-gpt-task-protocol-v2.md","snapshots/window-211-215/round-215/after-lead/verified.json","snapshots/window-216-220/owner-resume.bound.json","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","snapshots/window-216-220/roles.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md"]
read_channel: "本地固定 Git 对象、原 G00 GitHub API 只读取件与私有回读原件"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
branch_canary_quotes: [{"pair":"time","ref":"refs/remotes/origin/time","commit_short12":"a039d9803ade","canaries":[{"location":{"source":"OPT","lines":[41,41],"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"},"literal":"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n","blob_short12":"6019436417ad"},{"location":{"source":"PAN","lines":[79,79],"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"},"literal":"\tthis_cpu = smp_processor_id();\n","blob_short12":"2e9d5b195559"}]},{"pair":"direct_master","ref":"refs/remotes/origin/master","commit_short12":"265f8a5a04cd","canaries":[{"location":{"source":"DOPT","lines":[41,41],"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"},"literal":"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n","blob_short12":"6019436417ad"},{"location":{"source":"DPAN","lines":[79,79],"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"},"literal":"\tthis_cpu = smp_processor_id();\n","blob_short12":"2e9d5b195559"}]},{"pair":"historical_source_master","ref":"refs/heads/master","commit_short12":"e8e60cd19540","canaries":[{"location":{"source":"HOPT","lines":[40,40],"bytes":29,"LF":1,"sha256_short12":"c507a180ec1d"},"literal":"\t-m64 -mcmodel=large -fPIE \\\n","blob_short12":"69f129d529fe"},{"location":{"source":"HPAN","lines":[79,79],"bytes":36,"LF":1,"sha256_short12":"274d8814828a"},"literal":"\tthis_cpu = raw_smp_processor_id();\n","blob_short12":"a66882bf491d"}]}]
PR_base_metadata_short12: "de3bb1df906a"
G00: {"status":"PASS","at":"2026-12-20T02:31:34+08:00","open_prs":[16,17],"prs":{"16":{"pages":{"issue-comments":[53,0],"inline-comments":[0],"reviews":[1,0]},"body_fingerprint":"3c8e3dd980873053"},"17":{"pages":{"issue-comments":[100,100,100,100,33,0],"inline-comments":[0],"reviews":[30,0]},"body_fingerprint":"e242a2cbaab799f2"}},"prior_positive_markers":585,"expected_absent_markers":1154,"old_worktrees_clean":["lead","exec","time","master"],"result_directory_empty":true}
required_integral_rules_read: {"entries":28,"segments_confirmed":13,"coverage":"16 个 MyOS2 规范、MA 1.1-r10.359 完整共用章及接收配套、Mne 局部"}
self_check: {"verified_claims":6,"quotes_reconfirmed":6,"downgraded_to_inferred":0}
write_retry_log: "not_needed（作者席形成私稿）"
author_decision_authority: false
frozen_history_distribution: {"closed_document":89,"open_document":6,"technical_deferred":66}
D00: ["R214-01","R214-02","R215-01","R215-02","R215-03","R215-04"]
model_totals: {"A216":{"W_graph":[64,41,23,98],"W_sample":[24,15,9,31],"W_hits":5,"W_misses":3,"W_preparation":{"calls":7,"events":56,"writes":42,"identical_writes":6,"count_writes":0,"count_tests":0,"external_snapshots":14,"external_pointer_reads":176,"external_count_reads":14},"W_same_topology_after_preparation":3,"W_removal":{"calls":8,"events":407,"writes":25,"identical_writes":0,"count_writes":5,"count_tests":0,"external_snapshots":16,"external_pointer_reads":170,"external_count_reads":16},"W_by_edge":{"E1":{"counts":[8,8,0,8],"total_source_arrivals":8},"E2":{"counts":[8,7,1,28],"total_source_arrivals":31},"E3":{"counts":[8,3,5,3],"total_source_arrivals":31},"E4":{"counts":[8,5,3,5],"total_source_arrivals":28},"E5":{"counts":[8,5,3,23],"total_source_arrivals":28},"E6":{"counts":[8,5,3,23],"total_source_arrivals":23},"E7":{"counts":[8,5,3,5],"total_source_arrivals":5},"E8":{"counts":[8,3,5,3],"total_source_arrivals":3}},"W_by_node":{"ADV":23,"COMPARE":28,"DONE_NODE":5,"DONE_NULL":3,"FOUND":5,"INIT":8,"MISS":3,"TEST":31},"S_continuation":{"calls":9,"events":224,"writes":31,"identical_writes":0,"count_writes":5,"count_tests":7,"external_snapshots":18,"external_pointer_reads":118,"external_count_reads":18},"C_controls":{"C01":{"range":{"calls":1,"events":8,"writes":6,"identical_writes":0,"count_writes":0,"count_tests":0,"external_snapshots":2,"external_pointer_reads":28,"external_count_reads":2},"individual":{"calls":3,"events":135,"writes":18,"identical_writes":0,"count_writes":0,"count_tests":0,"external_snapshots":6,"external_pointer_reads":84,"external_count_reads":6}},"C02":{"tail_head":{"calls":3,"events":78,"writes":16,"identical_writes":2,"count_writes":2,"count_tests":2,"external_snapshots":6,"external_pointer_reads":76,"external_count_reads":6},"head_tail":{"calls":3,"events":78,"writes":16,"identical_writes":2,"count_writes":2,"count_tests":2,"external_snapshots":6,"external_pointer_reads":76,"external_count_reads":6}}}},"B216":{"W_graph":[64,41,23,98],"W_sample":[24,15,9,31],"W_hits":5,"W_misses":3,"W_preparation":{"calls":7,"events":56,"writes":42,"identical_writes":6,"count_writes":0,"count_tests":0,"external_snapshots":14,"external_pointer_reads":176,"external_count_reads":14},"W_same_topology_after_preparation":3,"W_removal":{"calls":8,"events":407,"writes":25,"identical_writes":0,"count_writes":5,"count_tests":0,"external_snapshots":16,"external_pointer_reads":170,"external_count_reads":16},"W_by_edge":{"E1":{"counts":[8,8,0,8],"total_source_arrivals":8},"E2":{"counts":[8,7,1,28],"total_source_arrivals":31},"E3":{"counts":[8,3,5,3],"total_source_arrivals":31},"E4":{"counts":[8,5,3,5],"total_source_arrivals":28},"E5":{"counts":[8,5,3,23],"total_source_arrivals":28},"E6":{"counts":[8,5,3,23],"total_source_arrivals":23},"E7":{"counts":[8,5,3,5],"total_source_arrivals":5},"E8":{"counts":[8,3,5,3],"total_source_arrivals":3}},"W_by_node":{"ADV":23,"COMPARE":28,"DONE_NODE":5,"DONE_NULL":3,"FOUND":5,"INIT":8,"MISS":3,"TEST":31},"S_continuation":{"calls":9,"events":224,"writes":31,"identical_writes":0,"count_writes":5,"count_tests":7,"external_snapshots":18,"external_pointer_reads":118,"external_count_reads":18},"C_controls":{"C01":{"range":{"calls":1,"events":8,"writes":6,"identical_writes":0,"count_writes":0,"count_tests":0,"external_snapshots":2,"external_pointer_reads":28,"external_count_reads":2},"individual":{"calls":3,"events":135,"writes":18,"identical_writes":0,"count_writes":0,"count_tests":0,"external_snapshots":6,"external_pointer_reads":84,"external_count_reads":6}},"C02":{"tail_head":{"calls":3,"events":78,"writes":16,"identical_writes":2,"count_writes":2,"count_tests":2,"external_snapshots":6,"external_pointer_reads":76,"external_count_reads":6},"head_tail":{"calls":3,"events":78,"writes":16,"identical_writes":2,"count_writes":2,"count_tests":2,"external_snapshots":6,"external_pointer_reads":76,"external_count_reads":6}}}}}
---

# 第 216 批作者交付

交付覆盖八个身份删除情形、九步连续出队和两项独立对照。两图各 64 格、41 个实格、23 个零格、98 次过边。每图 24 格样本内有 15 个实格、9 个零格、31 次过边。六项文档补正一并提交独审。

| 文件 | 实际内容与读法 |
| --- | --- |
| MANIFEST.md | 版本、授权时点、分支、分母、证据门。 |
| kernel-list-range-dequeue.md | W、S、C 的操作、次序、外返和补正消费。 |
| facts-and-boundaries.yaml | W/S/C 的逐槽推演、比较、写入、前后状态、边坐标。 |
| kernel-list-range-dequeue-paths.dot | 顺序模型的真实 DOT 箭头与逐案属性。用文本读取 case 属性、操作事件和前后状态。 |
| deferred-findings.yaml | 160 项既有处置及一个新门。按限定 ID 和 YAML 键回读原案。 |
| evidence.md | 六个新引文、六个历史引文与两个四分母样本，另含六项补正实证。 |

W 准备 7 次、42 笔连接写（6 同值），3 次返回拓扑与入口相同。W 删除 8 次，5 次命中产生 20 笔邻接及自链写和 5 笔 count 写。28 次普通节点比较、31 次锚 guard、23 次前移。W 准备与删除外部观察分别 14/16 组快照、176/170 笔 next/prev 读取，各组同时读一次 count。S 七次 count 检查、五笔 count 写；C01 两路 6 与 18 笔连接写。C02 两路各 16 笔写含各 2 笔 count。

前窗在 215 裁定与 286 回读后 5/5，X16=15，换代 15/20。第 216 批按 Owner 新轮恢复与当前实际派单取 G00。历史 FIVE_BATCH_HOLD、TASK_RELEASE 保持为原发表记录。R211-02 由 I215 签闭，作者只报本轮六项候选补正。主线验收与发表后 G04 待后续实际发生。

## 静态契约检查

| 协议 | 本席实际检查 |
| --- | --- |
| P1 | 六件扫连续十六进制禁串、私有绝对路径和凭据样式。 |
| P2、P6 | 本批六个定义体内短窗逐字回源，均保留实际 TAB/LF。旧六窗另核。 |
| P3、P4 | 完整分支 ref 与提交对象、两处实时和历史金丝雀、有效队列前提及编译条件固定文本。 |
| P5、P7 | 每件从自身用途重开实际物理段和有值原件。U216-01 保留真实对象观察门。 |
| P8 | 本批六件新增，候选补正引用原字节和先前签署层。 |
| P9 | 记录适用的静态子检查，完整本地 P9=NOT_RUN。 |
| P10–P12 | 六件为说明与数据。未消费第一波结论，执行范围为八个 W、九个 S 步及两个 C 对照。 |
| P13 | 具名作者与原生派单绑定。后台认证 UNATTESTED，由 X16 唯一负责发表。 |
