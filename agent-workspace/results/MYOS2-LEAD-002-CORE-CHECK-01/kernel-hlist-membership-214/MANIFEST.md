---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-HLIST-MEMBERSHIP-214"
batch: 214
record_type: "author_delivery_manifest"
evidence_class: "范围、本人履历、冻结六件的逐点统计及阶段边界"
produced_by: "gpt-6.2-sol"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-74"
author_task_id: "01a28e56-26c6-7781-b55a-d5eaf5d757d1"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
published_by_expected: "MYOS2-A-X16"
subscription: "existing"
date: "2026-12-19"
date_timezone: "Asia/Shanghai"
base_snapshot: "time @ a039d9803ade（短12）"
source_pin_short12: "a039d9803ade"
lead_release_short12: "00e629e46a3a"
exec_parent_short12: "ec37b2660cd3"
phase: 2
status: "final"
publication_state: "FROZEN_FOR_X16"
mainline_acceptance: "PENDING"
actual_G04: "PENDING_POST_PUBLICATION"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R211-02、R211-03、R213-01、R213-02、R213-03 待本人以外实例按各自证据门独立裁定。","历史 63 项技术待证分别沿用其授权与取证条件。MyOS2:214:U214-01 待同构建实例与实际对象的定点观察。"]
inputs_read: ["agent-workspace/conventions.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","mykernel/debug/panic.c","mykernel/scripts/options_flags.cmake","snapshots/window-211-215/owner-resume.bound.json","snapshots/window-211-215/round-213/after-lead/verified.json","snapshots/window-211-215/round-214/author-g00/verified.json","snapshots/window-211-215/round-214/dispatches/author.json","snapshots/window-211-215/work-214/author/read-ledger.json"]
source_index_convention: "物理行从 1 起，含原 LF。actual_input 为该消费行直接用的值或史料。navigation 仅定位。I 的原笔行加 public_line_offset 回到实际发表。A214/B214/D214/E214 指本六件冻结字节。"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
read_channel: "mixed"
read_channel_detail: "固定 Git commit、Blob 与原始 LF。沿用同窗保存的活动、固定 Contents 与 API Blob。"
self_check: {"verified_claims":6,"quotes_reconfirmed":6,"downgraded_to_inferred":0}
branch_canary_quotes: {"options_flags":"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\","panic":"\tthis_cpu = smp_processor_id();"}
write_retry_log: {"logical_operation":"作者本人首 G00、只读固定证据和本机六件冻结","attempt":0,"error_kind":"not_needed","remote_head_before_retry":null,"remote_effect_observed":false,"delay_or_intervening_work":null,"retry_action":"not_needed","final_readback":"六件本机逐件复读，发表后由本人另取 G04"}
author_task_received: true
G00: {"at":"2026-12-19T20:46:35+08:00","refs":{"lead":"00e629e46a3a","exec":"ec37b2660cd3","time":"a039d9803ade","master":"265f8a5a04cd"},"PR":{"16":{"counts":{"issue-comments":51,"inline-comments":0,"reviews":1},"pages":{"issue-comments":[51,0],"inline-comments":[0],"reviews":[1,0]},"body_utf16_length":65532},"17":{"counts":{"issue-comments":429,"inline-comments":0,"reviews":30},"pages":{"issue-comments":[100,100,100,100,29,0],"inline-comments":[0],"reviews":[30,0]},"body_utf16_length":65507}},"unique_positive":559,"negative_zero":1058,"empty_result":true,"lock_free":true}
personal_reading: {"entries":28,"segments":13,"source_sha256_short12":"5ebc23a934cd","last":{"entry":27,"line":572,"tail":"---"},"missing":0,"repository_read":"固定 Git commit、Blob 与原始 LF。沿用同窗保存的活动、固定 Contents 与 API Blob。","effective_common_guidance":"MA 1.1-r10.359，Mne 仅接收与命名局部"}
source_versions:
  A214: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml","version":"214 原作者成品 @ e44205faed70","kind":"same_author_frozen_bytes","bytes":311366,"LF":1069,"sha256_short12":"51a2ffb89218","git_blob_of_bytes_short12":"e44205faed70"}
  AD213: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","version":"00e629e46a3a","kind":"git_blob","bytes":52911,"LF":433,"sha256_short12":"8527c1edda2a","git_blob_short12":"e1447e2002b2"}
  B214: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot","version":"214 原作者成品 @ ccba3b5f39ae","kind":"same_author_frozen_bytes","bytes":322044,"LF":1036,"sha256_short12":"12eb2d156e8f","git_blob_of_bytes_short12":"ccba3b5f39ae"}
  C284: {"path":"agent-workspace/lead/MYOS2-LEAD-002/284-kernel-hlist-membership-contract.md","version":"00e629e46a3a","kind":"git_blob","bytes":161386,"LF":1202,"sha256_short12":"68473b5ebb6d","git_blob_short12":"8a0e72571dc5"}
  CONV: {"path":"agent-workspace/conventions.md","version":"c65c97b5e1a8","kind":"git_blob","bytes":6041,"LF":63,"sha256_short12":"78cf52c177ed","git_blob_short12":"ca21465d1319"}
  CP213: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-cdev-range-map213-reviewed-hlist-membership214.md","version":"00e629e46a3a","kind":"git_blob","bytes":11351,"LF":188,"sha256_short12":"6ca005c018ea","git_blob_short12":"db0ee5d15fbe"}
  D214: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/deferred-findings.yaml","version":"214 原作者成品 @ 44c196272970","kind":"same_author_frozen_bytes","bytes":922839,"LF":3213,"sha256_short12":"11a17f1313d4","git_blob_of_bytes_short12":"44c196272970"}
  DISP: {"path":"snapshots/window-211-215/round-214/dispatches/author.json","version":"retained","kind":"retained_evidence","bytes":639,"LF":17,"sha256_short12":"ecc4b44a3681","git_blob_of_bytes_short12":"76f839d8b241"}
  DOPT: {"path":"mykernel/scripts/options_flags.cmake","version":"265f8a5a04cd","kind":"git_blob","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f","git_blob_short12":"6019436417ad"}
  DPAN: {"path":"mykernel/debug/panic.c","version":"265f8a5a04cd","kind":"git_blob","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836","git_blob_short12":"2e9d5b195559"}
  E214: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/evidence.md","version":"214 原作者成品 @ 3b11f02464cf","kind":"same_author_frozen_bytes","bytes":1043160,"LF":2757,"sha256_short12":"657015bfaa16","git_blob_of_bytes_short12":"3b11f02464cf"}
  G00214: {"path":"snapshots/window-211-215/round-214/author-g00/verified.json","version":"retained","kind":"retained_evidence","bytes":4481,"LF":231,"sha256_short12":"bd3a283a2691","git_blob_of_bytes_short12":"61c1c7b02574"}
  HOPT: {"path":"mykernel/scripts/options_flags.cmake","version":"e8e60cd19540","kind":"git_blob","bytes":2546,"LF":78,"sha256_short12":"fb42dce04a4a","git_blob_short12":"69f129d529fe"}
  HPAN: {"path":"mykernel/debug/panic.c","version":"e8e60cd19540","kind":"git_blob","bytes":6476,"LF":213,"sha256_short12":"45f2862ffa29","git_blob_short12":"a66882bf491d"}
  I213: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-CDEV-RANGE-MAP-213-review.md","version":"00e629e46a3a","kind":"signed_original","bytes":48697,"LF":339,"sha256_short12":"ca7d5728b991","git_blob_of_bytes_short12":"e9667dd94074","public_line_offset":94}
  OPT: {"path":"mykernel/scripts/options_flags.cmake","version":"a039d9803ade","kind":"git_blob","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f","git_blob_short12":"6019436417ad"}
  OWNER: {"path":"snapshots/window-211-215/owner-resume.bound.json","version":"retained","kind":"retained_evidence","bytes":1723,"LF":42,"sha256_short12":"7395856a83dd","git_blob_of_bytes_short12":"6451ea063441"}
  PAN: {"path":"mykernel/debug/panic.c","version":"a039d9803ade","kind":"git_blob","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836","git_blob_short12":"2e9d5b195559"}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","version":"c65c97b5e1a8","kind":"git_blob","bytes":10239,"LF":117,"sha256_short12":"3a38f239f4a8","git_blob_short12":"ebb0e304cf48"}
  READ: {"path":"snapshots/window-211-215/work-214/author/read-ledger.json","version":"retained","kind":"retained_evidence","bytes":19455,"LF":699,"sha256_short12":"5ebc23a934cd","git_blob_of_bytes_short12":"fdc73c11edb1"}
  RET: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","version":"c65c97b5e1a8","kind":"git_blob","bytes":6281,"LF":79,"sha256_short12":"a60f26834a71","git_blob_short12":"2dd70d822b3b"}
  T214: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md","version":"214 原作者成品 @ eec9ac6ede49","kind":"same_author_frozen_bytes","bytes":156503,"LF":1198,"sha256_short12":"4943f0f340e9","git_blob_of_bytes_short12":"eec9ac6ede49"}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","version":"c65c97b5e1a8","kind":"git_blob","bytes":90690,"LF":610,"sha256_short12":"199d80aca4e3","git_blob_short12":"ddc6117ded77"}
  Z213: {"path":"snapshots/window-211-215/round-213/after-lead/verified.json","version":"retained","kind":"retained_evidence","bytes":4192,"LF":225,"sha256_short12":"fa5d85df0d00","git_blob_of_bytes_short12":"1be3435a4dcc"}
source_ranges:
  "A214:1-1069": {"bytes":311366,"LF":1069,"sha256_short12":"51a2ffb89218","roles":["actual_input"]}
  "A214:1011": {"bytes":1650,"LF":1,"sha256_short12":"bbb0eb957821","roles":["actual_input"]}
  "A214:1012": {"bytes":695,"LF":1,"sha256_short12":"3e81c27be527","roles":["actual_input"]}
  "A214:1014": {"bytes":1026,"LF":1,"sha256_short12":"ddd9d7c128bf","roles":["actual_input"]}
  "A214:1014-1069": {"bytes":48382,"LF":56,"sha256_short12":"36d0fb484886","roles":["actual_input"]}
  "A214:1015": {"bytes":689,"LF":1,"sha256_short12":"c8d950b0de16","roles":["actual_input"]}
  "A214:1016": {"bytes":620,"LF":1,"sha256_short12":"aafde6441dca","roles":["actual_input"]}
  "A214:1017": {"bytes":482,"LF":1,"sha256_short12":"1a7b1eacf9c7","roles":["actual_input"]}
  "A214:1018": {"bytes":482,"LF":1,"sha256_short12":"064614a72081","roles":["actual_input"]}
  "A214:1019": {"bytes":478,"LF":1,"sha256_short12":"0b9cf19dae12","roles":["actual_input"]}
  "A214:1020": {"bytes":489,"LF":1,"sha256_short12":"a0a3febbfe44","roles":["actual_input"]}
  "A214:1021": {"bytes":1030,"LF":1,"sha256_short12":"4afb2961645e","roles":["actual_input"]}
  "A214:1022": {"bytes":606,"LF":1,"sha256_short12":"bb0a6dd4d68a","roles":["actual_input"]}
  "A214:1023": {"bytes":1581,"LF":1,"sha256_short12":"8cac5935871e","roles":["actual_input"]}
  "A214:1024": {"bytes":805,"LF":1,"sha256_short12":"0ea7d005116c","roles":["actual_input"]}
  "A214:1025": {"bytes":616,"LF":1,"sha256_short12":"e03c68595c30","roles":["actual_input"]}
  "A214:1026": {"bytes":478,"LF":1,"sha256_short12":"a2e747b66f43","roles":["actual_input"]}
  "A214:1027": {"bytes":1118,"LF":1,"sha256_short12":"e215dae74ff5","roles":["actual_input"]}
  "A214:1028": {"bytes":1029,"LF":1,"sha256_short12":"b7b81518f073","roles":["actual_input"]}
  "A214:1029": {"bytes":606,"LF":1,"sha256_short12":"0e8afda777fc","roles":["actual_input"]}
  "A214:1030": {"bytes":1578,"LF":1,"sha256_short12":"254550e10972","roles":["actual_input"]}
  "A214:1031": {"bytes":805,"LF":1,"sha256_short12":"85c537b13802","roles":["actual_input"]}
  "A214:1032": {"bytes":616,"LF":1,"sha256_short12":"5c799ef54d3a","roles":["actual_input"]}
  "A214:1033": {"bytes":478,"LF":1,"sha256_short12":"48b1fa855be2","roles":["actual_input"]}
  "A214:1034": {"bytes":1117,"LF":1,"sha256_short12":"124430e225be","roles":["actual_input"]}
  "A214:1035": {"bytes":1030,"LF":1,"sha256_short12":"973ef0a362e5","roles":["actual_input"]}
  "A214:1036": {"bytes":606,"LF":1,"sha256_short12":"26e8f8f7ded3","roles":["actual_input"]}
  "A214:1037": {"bytes":1575,"LF":1,"sha256_short12":"226022343be4","roles":["actual_input"]}
  "A214:1038": {"bytes":613,"LF":1,"sha256_short12":"229d7cc13337","roles":["actual_input"]}
  "A214:1039": {"bytes":817,"LF":1,"sha256_short12":"a2aea86cf909","roles":["actual_input"]}
  "A214:1040": {"bytes":572,"LF":1,"sha256_short12":"70d80033fb12","roles":["actual_input"]}
  "A214:1041": {"bytes":1120,"LF":1,"sha256_short12":"2d6ef4769e57","roles":["actual_input"]}
  "A214:1042": {"bytes":1029,"LF":1,"sha256_short12":"a0fd2b1dc1dd","roles":["actual_input"]}
  "A214:1043": {"bytes":606,"LF":1,"sha256_short12":"c225c86d8dbd","roles":["actual_input"]}
  "A214:1044": {"bytes":1572,"LF":1,"sha256_short12":"8d88b297f40f","roles":["actual_input"]}
  "A214:1045": {"bytes":613,"LF":1,"sha256_short12":"262fbe5361a7","roles":["actual_input"]}
  "A214:1046": {"bytes":816,"LF":1,"sha256_short12":"7f4f7f225d12","roles":["actual_input"]}
  "A214:1047": {"bytes":572,"LF":1,"sha256_short12":"bdb56e413fb2","roles":["actual_input"]}
  "A214:1048": {"bytes":1119,"LF":1,"sha256_short12":"6f9100cf24d4","roles":["actual_input"]}
  "A214:1049": {"bytes":1030,"LF":1,"sha256_short12":"1617be1736af","roles":["actual_input"]}
  "A214:1050": {"bytes":606,"LF":1,"sha256_short12":"46002683bffa","roles":["actual_input"]}
  "A214:1051": {"bytes":1575,"LF":1,"sha256_short12":"705d4a3bd308","roles":["actual_input"]}
  "A214:1052": {"bytes":613,"LF":1,"sha256_short12":"2175c1cf0ea2","roles":["actual_input"]}
  "A214:1053": {"bytes":817,"LF":1,"sha256_short12":"2a32fc096e72","roles":["actual_input"]}
  "A214:1054": {"bytes":572,"LF":1,"sha256_short12":"7c8607428aca","roles":["actual_input"]}
  "A214:1055": {"bytes":1120,"LF":1,"sha256_short12":"96ac8b715b8a","roles":["actual_input"]}
  "A214:1056": {"bytes":1029,"LF":1,"sha256_short12":"cb76cbe18caa","roles":["actual_input"]}
  "A214:1057": {"bytes":606,"LF":1,"sha256_short12":"96f54865363f","roles":["actual_input"]}
  "A214:1058": {"bytes":1572,"LF":1,"sha256_short12":"25cd75f262c7","roles":["actual_input"]}
  "A214:1059": {"bytes":613,"LF":1,"sha256_short12":"563354d8bb0d","roles":["actual_input"]}
  "A214:1060": {"bytes":816,"LF":1,"sha256_short12":"fff679d4e967","roles":["actual_input"]}
  "A214:1061": {"bytes":572,"LF":1,"sha256_short12":"7044f66592e0","roles":["actual_input"]}
  "A214:1062": {"bytes":1119,"LF":1,"sha256_short12":"f1026618e4d0","roles":["actual_input"]}
  "A214:1063": {"bytes":1030,"LF":1,"sha256_short12":"12898e7d9751","roles":["actual_input"]}
  "A214:1064": {"bytes":606,"LF":1,"sha256_short12":"f9b968689fe8","roles":["actual_input"]}
  "A214:1065": {"bytes":1575,"LF":1,"sha256_short12":"4f4ab5374a12","roles":["actual_input"]}
  "A214:1066": {"bytes":613,"LF":1,"sha256_short12":"2209a87ebf88","roles":["actual_input"]}
  "A214:1067": {"bytes":817,"LF":1,"sha256_short12":"4ab07f3bb397","roles":["actual_input"]}
  "A214:1068": {"bytes":572,"LF":1,"sha256_short12":"d2e8ca99887d","roles":["actual_input"]}
  "A214:1069": {"bytes":1120,"LF":1,"sha256_short12":"868d7d8d0375","roles":["actual_input"]}
  "A214:600-628": {"bytes":4844,"LF":29,"sha256_short12":"6e6e5c02aebd","roles":["actual_input"]}
  "A214:632-640": {"bytes":1457,"LF":9,"sha256_short12":"5e250accf281","roles":["actual_input"]}
  "A214:644-652": {"bytes":1443,"LF":9,"sha256_short12":"25a98040f8f1","roles":["actual_input"]}
  "A214:656-664": {"bytes":1582,"LF":9,"sha256_short12":"9573f50a80c8","roles":["actual_input"]}
  "A214:668-676": {"bytes":1512,"LF":9,"sha256_short12":"f6a71b5bb546","roles":["actual_input"]}
  "A214:680-689": {"bytes":1719,"LF":10,"sha256_short12":"ae386f88bdba","roles":["actual_input"]}
  "A214:693-700": {"bytes":1235,"LF":8,"sha256_short12":"fb687d9d3366","roles":["actual_input"]}
  "A214:702": {"bytes":4843,"LF":1,"sha256_short12":"fc8374e9d749","roles":["actual_input"]}
  "A214:704-710": {"bytes":967,"LF":7,"sha256_short12":"590629a9eab3","roles":["actual_input"]}
  "A214:710": {"bytes":124,"LF":1,"sha256_short12":"f4bc698d7915","roles":["actual_input"]}
  "A214:712": {"bytes":4848,"LF":1,"sha256_short12":"18b8c14805b6","roles":["actual_input"]}
  "A214:714-732": {"bytes":2922,"LF":19,"sha256_short12":"5471afa8ab3c","roles":["actual_input"]}
  "A214:732": {"bytes":125,"LF":1,"sha256_short12":"b7fad6cfb744","roles":["actual_input"]}
  "A214:734": {"bytes":4861,"LF":1,"sha256_short12":"f549ed9d18b2","roles":["actual_input"]}
  "A214:736-754": {"bytes":2917,"LF":19,"sha256_short12":"68762638bd31","roles":["actual_input"]}
  "A214:754": {"bytes":125,"LF":1,"sha256_short12":"b7fad6cfb744","roles":["actual_input"]}
  "A214:756": {"bytes":4876,"LF":1,"sha256_short12":"4e613d99cb91","roles":["actual_input"]}
  "A214:758-776": {"bytes":3045,"LF":19,"sha256_short12":"75c7f8125443","roles":["actual_input"]}
  "A214:776": {"bytes":125,"LF":1,"sha256_short12":"b7fad6cfb744","roles":["actual_input"]}
  "A214:778": {"bytes":4876,"LF":1,"sha256_short12":"802e5bfd73f5","roles":["actual_input"]}
  "A214:780-798": {"bytes":3039,"LF":19,"sha256_short12":"ddb5d96314a1","roles":["actual_input"]}
  "A214:798": {"bytes":125,"LF":1,"sha256_short12":"b7fad6cfb744","roles":["actual_input"]}
  "A214:800": {"bytes":4876,"LF":1,"sha256_short12":"b38d531c58f9","roles":["actual_input"]}
  "A214:802-820": {"bytes":3045,"LF":19,"sha256_short12":"1059652385cb","roles":["actual_input"]}
  "A214:820": {"bytes":125,"LF":1,"sha256_short12":"b7fad6cfb744","roles":["actual_input"]}
  "A214:822": {"bytes":4891,"LF":1,"sha256_short12":"fa62bd783009","roles":["actual_input"]}
  "A214:824-842": {"bytes":3039,"LF":19,"sha256_short12":"609093309087","roles":["actual_input"]}
  "A214:842": {"bytes":125,"LF":1,"sha256_short12":"b7fad6cfb744","roles":["actual_input"]}
  "A214:844": {"bytes":4891,"LF":1,"sha256_short12":"b83c08f60704","roles":["actual_input"]}
  "A214:846-864": {"bytes":3045,"LF":19,"sha256_short12":"5f88abc00912","roles":["actual_input"]}
  "A214:864": {"bytes":125,"LF":1,"sha256_short12":"b7fad6cfb744","roles":["actual_input"]}
  "A214:868-893": {"bytes":4013,"LF":26,"sha256_short12":"0f78f9e06430","roles":["actual_input"]}
  "A214:897-961": {"bytes":10124,"LF":65,"sha256_short12":"45182d175dee","roles":["actual_input"]}
  "A214:965-976": {"bytes":1895,"LF":12,"sha256_short12":"d29c2f494c39","roles":["actual_input"]}
  "A214:980-988": {"bytes":1461,"LF":9,"sha256_short12":"3996f5e24140","roles":["actual_input"]}
  "A214:992-1010": {"bytes":3044,"LF":19,"sha256_short12":"82a67996d4f2","roles":["actual_input"]}
  "AD213:83-95": {"bytes":851,"LF":13,"sha256_short12":"9952f06c193b","roles":["actual_input"]}
  "B214:1-1036": {"bytes":322044,"LF":1036,"sha256_short12":"12eb2d156e8f","roles":["actual_input"]}
  "B214:1001": {"bytes":565,"LF":1,"sha256_short12":"05426d9c8d6a","roles":["actual_input"]}
  "B214:1001-1008": {"bytes":6098,"LF":8,"sha256_short12":"86656480565b","roles":["actual_input"]}
  "B214:1002": {"bytes":956,"LF":1,"sha256_short12":"572bd3b46afe","roles":["actual_input"]}
  "B214:1003": {"bytes":956,"LF":1,"sha256_short12":"0513309a6f26","roles":["actual_input"]}
  "B214:1004": {"bytes":724,"LF":1,"sha256_short12":"74e27f7630e2","roles":["actual_input"]}
  "B214:1005": {"bytes":724,"LF":1,"sha256_short12":"f669a4fd8b46","roles":["actual_input"]}
  "B214:1006": {"bytes":724,"LF":1,"sha256_short12":"a0c0fc8f592c","roles":["actual_input"]}
  "B214:1007": {"bytes":724,"LF":1,"sha256_short12":"c7bea217a33b","roles":["actual_input"]}
  "B214:1008": {"bytes":725,"LF":1,"sha256_short12":"27b1036eb5c3","roles":["actual_input"]}
  "B214:1010": {"bytes":565,"LF":1,"sha256_short12":"52196c3daf69","roles":["actual_input"]}
  "B214:1010-1017": {"bytes":6858,"LF":8,"sha256_short12":"79bab19924eb","roles":["actual_input"]}
  "B214:1011": {"bytes":727,"LF":1,"sha256_short12":"34c848c53577","roles":["actual_input"]}
  "B214:1012": {"bytes":727,"LF":1,"sha256_short12":"3003a463b12c","roles":["actual_input"]}
  "B214:1013": {"bytes":968,"LF":1,"sha256_short12":"7b01893b3e36","roles":["actual_input"]}
  "B214:1014": {"bytes":967,"LF":1,"sha256_short12":"b2ab2e81814a","roles":["actual_input"]}
  "B214:1015": {"bytes":968,"LF":1,"sha256_short12":"c2215e7db97a","roles":["actual_input"]}
  "B214:1016": {"bytes":967,"LF":1,"sha256_short12":"f64cdc88f9e1","roles":["actual_input"]}
  "B214:1017": {"bytes":969,"LF":1,"sha256_short12":"aaafeedb4115","roles":["actual_input"]}
  "B214:1019": {"bytes":561,"LF":1,"sha256_short12":"43a45e9e0e53","roles":["actual_input"]}
  "B214:1019-1026": {"bytes":5079,"LF":8,"sha256_short12":"8f327bc6f363","roles":["actual_input"]}
  "B214:1020": {"bytes":561,"LF":1,"sha256_short12":"d001bd90198a","roles":["actual_input"]}
  "B214:1021": {"bytes":561,"LF":1,"sha256_short12":"c70f5e918b76","roles":["actual_input"]}
  "B214:1022": {"bytes":679,"LF":1,"sha256_short12":"f5b0817e1723","roles":["actual_input"]}
  "B214:1023": {"bytes":679,"LF":1,"sha256_short12":"2ffafa35b179","roles":["actual_input"]}
  "B214:1024": {"bytes":679,"LF":1,"sha256_short12":"386235bf4685","roles":["actual_input"]}
  "B214:1025": {"bytes":679,"LF":1,"sha256_short12":"bc7871d98e76","roles":["actual_input"]}
  "B214:1026": {"bytes":680,"LF":1,"sha256_short12":"4fead8926a12","roles":["actual_input"]}
  "B214:1028": {"bytes":572,"LF":1,"sha256_short12":"05b5a7d4aeb2","roles":["actual_input"]}
  "B214:1028-1035": {"bytes":9911,"LF":8,"sha256_short12":"4905b5e4abaf","roles":["actual_input"]}
  "B214:1029": {"bytes":1333,"LF":1,"sha256_short12":"5ffafae3bfc9","roles":["actual_input"]}
  "B214:1030": {"bytes":1332,"LF":1,"sha256_short12":"d4db3535af4e","roles":["actual_input"]}
  "B214:1031": {"bytes":1335,"LF":1,"sha256_short12":"519483339cd2","roles":["actual_input"]}
  "B214:1032": {"bytes":1334,"LF":1,"sha256_short12":"0173626d258c","roles":["actual_input"]}
  "B214:1033": {"bytes":1335,"LF":1,"sha256_short12":"2733e656a703","roles":["actual_input"]}
  "B214:1034": {"bytes":1334,"LF":1,"sha256_short12":"e5298e78056a","roles":["actual_input"]}
  "B214:1035": {"bytes":1336,"LF":1,"sha256_short12":"a4a5ba564a95","roles":["actual_input"]}
  "B214:598-626": {"bytes":5018,"LF":29,"sha256_short12":"d0de3475f8ec","roles":["actual_input"]}
  "B214:628-636": {"bytes":1511,"LF":9,"sha256_short12":"6c9477032059","roles":["actual_input"]}
  "B214:638-646": {"bytes":1497,"LF":9,"sha256_short12":"d205084b3e95","roles":["actual_input"]}
  "B214:648-656": {"bytes":1636,"LF":9,"sha256_short12":"4f9b86745207","roles":["actual_input"]}
  "B214:658-666": {"bytes":1566,"LF":9,"sha256_short12":"6c24dc644de2","roles":["actual_input"]}
  "B214:668-677": {"bytes":1779,"LF":10,"sha256_short12":"ae288221c58a","roles":["actual_input"]}
  "B214:679-686": {"bytes":1283,"LF":8,"sha256_short12":"3e5a534933e0","roles":["actual_input"]}
  "B214:687": {"bytes":4845,"LF":1,"sha256_short12":"4497277b6c86","roles":["actual_input"]}
  "B214:688-694": {"bytes":1016,"LF":7,"sha256_short12":"3e4246979fec","roles":["actual_input"]}
  "B214:694": {"bytes":131,"LF":1,"sha256_short12":"22a561045b20","roles":["actual_input"]}
  "B214:695": {"bytes":4850,"LF":1,"sha256_short12":"c0b0990a80e2","roles":["actual_input"]}
  "B214:696-714": {"bytes":3055,"LF":19,"sha256_short12":"6329d8e28014","roles":["actual_input"]}
  "B214:714": {"bytes":132,"LF":1,"sha256_short12":"4e0f6caa400a","roles":["actual_input"]}
  "B214:715": {"bytes":4863,"LF":1,"sha256_short12":"444baa1a8b7f","roles":["actual_input"]}
  "B214:716-734": {"bytes":3050,"LF":19,"sha256_short12":"92aafef157ee","roles":["actual_input"]}
  "B214:734": {"bytes":132,"LF":1,"sha256_short12":"a875ea0381e0","roles":["actual_input"]}
  "B214:735": {"bytes":4878,"LF":1,"sha256_short12":"ee6dfcfb9675","roles":["actual_input"]}
  "B214:736-754": {"bytes":3178,"LF":19,"sha256_short12":"ac73b2061fb2","roles":["actual_input"]}
  "B214:754": {"bytes":132,"LF":1,"sha256_short12":"f38cfb838d66","roles":["actual_input"]}
  "B214:755": {"bytes":4878,"LF":1,"sha256_short12":"225ed5188bfe","roles":["actual_input"]}
  "B214:756-774": {"bytes":3172,"LF":19,"sha256_short12":"eea86c9f97c0","roles":["actual_input"]}
  "B214:774": {"bytes":132,"LF":1,"sha256_short12":"24a938284d17","roles":["actual_input"]}
  "B214:775": {"bytes":4878,"LF":1,"sha256_short12":"214b5cd09eb7","roles":["actual_input"]}
  "B214:776-794": {"bytes":3178,"LF":19,"sha256_short12":"a511f8043003","roles":["actual_input"]}
  "B214:794": {"bytes":132,"LF":1,"sha256_short12":"cf111f39dce2","roles":["actual_input"]}
  "B214:795": {"bytes":4893,"LF":1,"sha256_short12":"68c80d0beceb","roles":["actual_input"]}
  "B214:796-814": {"bytes":3172,"LF":19,"sha256_short12":"751258375bf5","roles":["actual_input"]}
  "B214:814": {"bytes":132,"LF":1,"sha256_short12":"f9b97d53a19d","roles":["actual_input"]}
  "B214:815": {"bytes":4893,"LF":1,"sha256_short12":"84caeb39c884","roles":["actual_input"]}
  "B214:816-834": {"bytes":3178,"LF":19,"sha256_short12":"e4c3655874d3","roles":["actual_input"]}
  "B214:834": {"bytes":132,"LF":1,"sha256_short12":"ebb2526b70b7","roles":["actual_input"]}
  "B214:836-861": {"bytes":4195,"LF":26,"sha256_short12":"1030955ab209","roles":["actual_input"]}
  "B214:863-927": {"bytes":10579,"LF":65,"sha256_short12":"fcad7424e3fd","roles":["actual_input"]}
  "B214:929-940": {"bytes":2063,"LF":12,"sha256_short12":"20034d0cef8d","roles":["actual_input"]}
  "B214:942-950": {"bytes":1578,"LF":9,"sha256_short12":"f7013628f641","roles":["actual_input"]}
  "B214:952-970": {"bytes":3253,"LF":19,"sha256_short12":"64d40ddb4c3d","roles":["actual_input"]}
  "B214:971": {"bytes":1654,"LF":1,"sha256_short12":"cae589d139af","roles":["actual_input"]}
  "B214:972": {"bytes":699,"LF":1,"sha256_short12":"9d0b253161cb","roles":["actual_input"]}
  "B214:974": {"bytes":1225,"LF":1,"sha256_short12":"3988136eb2e1","roles":["actual_input"]}
  "B214:974-981": {"bytes":9826,"LF":8,"sha256_short12":"e4b8365619b7","roles":["actual_input"]}
  "B214:975": {"bytes":1229,"LF":1,"sha256_short12":"113aac6c6265","roles":["actual_input"]}
  "B214:976": {"bytes":1228,"LF":1,"sha256_short12":"861930d025f3","roles":["actual_input"]}
  "B214:977": {"bytes":1229,"LF":1,"sha256_short12":"319d93a58650","roles":["actual_input"]}
  "B214:978": {"bytes":1228,"LF":1,"sha256_short12":"8a2a34ca23b5","roles":["actual_input"]}
  "B214:979": {"bytes":1229,"LF":1,"sha256_short12":"0c7a5863b09c","roles":["actual_input"]}
  "B214:980": {"bytes":1228,"LF":1,"sha256_short12":"79d47679aa10","roles":["actual_input"]}
  "B214:981": {"bytes":1230,"LF":1,"sha256_short12":"10c3330c35a6","roles":["actual_input"]}
  "B214:983": {"bytes":816,"LF":1,"sha256_short12":"2c7345ee4d38","roles":["actual_input"]}
  "B214:983-990": {"bytes":5822,"LF":8,"sha256_short12":"b9f29c8f979b","roles":["actual_input"]}
  "B214:984": {"bytes":715,"LF":1,"sha256_short12":"4747d80dc547","roles":["actual_input"]}
  "B214:985": {"bytes":715,"LF":1,"sha256_short12":"3fcbc1ca4d53","roles":["actual_input"]}
  "B214:986": {"bytes":715,"LF":1,"sha256_short12":"cf06de049e0e","roles":["actual_input"]}
  "B214:987": {"bytes":715,"LF":1,"sha256_short12":"2f67ca5494e6","roles":["actual_input"]}
  "B214:988": {"bytes":715,"LF":1,"sha256_short12":"8329b0011543","roles":["actual_input"]}
  "B214:989": {"bytes":715,"LF":1,"sha256_short12":"a538e9811f96","roles":["actual_input"]}
  "B214:990": {"bytes":716,"LF":1,"sha256_short12":"7281805318a2","roles":["actual_input"]}
  "B214:992": {"bytes":729,"LF":1,"sha256_short12":"315637b5d17d","roles":["actual_input"]}
  "B214:992-999": {"bytes":13907,"LF":8,"sha256_short12":"d4d9317cf16d","roles":["actual_input"]}
  "B214:993": {"bytes":1888,"LF":1,"sha256_short12":"0ec760aa9c63","roles":["actual_input"]}
  "B214:994": {"bytes":1885,"LF":1,"sha256_short12":"dd4c87764338","roles":["actual_input"]}
  "B214:995": {"bytes":1882,"LF":1,"sha256_short12":"909b59d18f62","roles":["actual_input"]}
  "B214:996": {"bytes":1879,"LF":1,"sha256_short12":"41c00699d4b9","roles":["actual_input"]}
  "B214:997": {"bytes":1882,"LF":1,"sha256_short12":"a1cde26baa08","roles":["actual_input"]}
  "B214:998": {"bytes":1879,"LF":1,"sha256_short12":"af1991ae3836","roles":["actual_input"]}
  "B214:999": {"bytes":1883,"LF":1,"sha256_short12":"0fba02c27c29","roles":["actual_input"]}
  "C284:1156-1159": {"bytes":520,"LF":4,"sha256_short12":"62d1cba0836a","roles":["actual_input"]}
  "C284:1165-1183": {"bytes":3524,"LF":19,"sha256_short12":"863c210e8c4c","roles":["actual_input"]}
  "C284:1167": {"bytes":933,"LF":1,"sha256_short12":"8f4a6b29f533","roles":["actual_input"]}
  "C284:1183": {"bytes":384,"LF":1,"sha256_short12":"0bb5f892bed6","roles":["actual_input"]}
  "C284:1188-1196": {"bytes":2405,"LF":9,"sha256_short12":"122c46543200","roles":["actual_input"]}
  "C284:891-913": {"bytes":3368,"LF":23,"sha256_short12":"a220d448971d","roles":["actual_input"]}
  "C284:898": {"bytes":442,"LF":1,"sha256_short12":"9e392f1db4de","roles":["actual_input"]}
  "CONV:6": {"bytes":196,"LF":1,"sha256_short12":"35a326e1d050","roles":["actual_input"]}
  "CP213:86-109": {"bytes":1967,"LF":24,"sha256_short12":"9b64a095311e","roles":["actual_input"]}
  "D214:1-3213": {"bytes":922839,"LF":3213,"sha256_short12":"11a17f1313d4","roles":["actual_input"]}
  "D214:2938": {"bytes":281,"LF":1,"sha256_short12":"d75184353f41","roles":["actual_input"]}
  "D214:3116": {"bytes":503,"LF":1,"sha256_short12":"5bd9fc4ee1f3","roles":["actual_input"]}
  "D214:3117": {"bytes":464,"LF":1,"sha256_short12":"e4be428eae05","roles":["actual_input"]}
  "D214:3118": {"bytes":463,"LF":1,"sha256_short12":"701aad393ef2","roles":["actual_input"]}
  "D214:3119": {"bytes":459,"LF":1,"sha256_short12":"15fe0e94e9b9","roles":["actual_input"]}
  "D214:3120": {"bytes":474,"LF":1,"sha256_short12":"bbf696c9a59e","roles":["actual_input"]}
  "DISP:1-17": {"bytes":639,"LF":17,"sha256_short12":"ecc4b44a3681","roles":["actual_input"]}
  "DOPT:41": {"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}
  "DPAN:79": {"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}
  "E214:1-2757": {"bytes":1043160,"LF":2757,"sha256_short12":"657015bfaa16","roles":["actual_input"]}
  "E214:2248": {"bytes":31,"LF":1,"sha256_short12":"f6918cf10f60","roles":["actual_input"]}
  "E214:2259": {"bytes":36,"LF":1,"sha256_short12":"a35a7358d2b8","roles":["actual_input"]}
  "E214:2268": {"bytes":29,"LF":1,"sha256_short12":"24ec6aad5f20","roles":["actual_input"]}
  "E214:2277": {"bytes":29,"LF":1,"sha256_short12":"69a9664ab783","roles":["actual_input"]}
  "E214:2286": {"bytes":56,"LF":1,"sha256_short12":"a6d0f193f4f7","roles":["actual_input"]}
  "E214:2293": {"bytes":28,"LF":1,"sha256_short12":"ba2e0cf6300c","roles":["actual_input"]}
  "E214:2354": {"bytes":78,"LF":1,"sha256_short12":"af23db283873","roles":["actual_input"]}
  "E214:2405": {"bytes":114,"LF":1,"sha256_short12":"7b0494f745a9","roles":["actual_input"]}
  "G00214:1-231": {"bytes":4481,"LF":231,"sha256_short12":"bd3a283a2691","roles":["actual_input"]}
  "HOPT:40": {"bytes":29,"LF":1,"sha256_short12":"c507a180ec1d","roles":["actual_input"]}
  "HPAN:79": {"bytes":36,"LF":1,"sha256_short12":"274d8814828a","roles":["actual_input"]}
  "I213:162-178": {"bytes":11689,"LF":17,"sha256_short12":"9cdba96f0d63","roles":["actual_input"]}
  "OPT:41": {"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}
  "OWNER:1-42": {"bytes":1723,"LF":42,"sha256_short12":"7395856a83dd","roles":["actual_input"]}
  "PAN:79": {"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}
  "PRO:102-107": {"bytes":637,"LF":6,"sha256_short12":"189b28de66b2","roles":["actual_input"]}
  "PRO:109-113": {"bytes":496,"LF":5,"sha256_short12":"daa87df56842","roles":["actual_input"]}
  "PRO:115-117": {"bytes":291,"LF":3,"sha256_short12":"b30331519563","roles":["actual_input"]}
  "PRO:12-16": {"bytes":580,"LF":5,"sha256_short12":"7d41e274d36a","roles":["actual_input"]}
  "PRO:18-33": {"bytes":1396,"LF":16,"sha256_short12":"0d4767ff2946","roles":["actual_input"]}
  "PRO:34-41": {"bytes":988,"LF":8,"sha256_short12":"10c07c225a90","roles":["actual_input"]}
  "PRO:34-48": {"bytes":1480,"LF":15,"sha256_short12":"5fcd0103ddb6","roles":["actual_input"]}
  "PRO:43-46": {"bytes":324,"LF":4,"sha256_short12":"171225b4d66a","roles":["actual_input"]}
  "PRO:49-54": {"bytes":571,"LF":6,"sha256_short12":"1ce4116fa994","roles":["actual_input"]}
  "PRO:56-66": {"bytes":635,"LF":11,"sha256_short12":"a766f51455f0","roles":["actual_input"]}
  "PRO:67-69": {"bytes":179,"LF":3,"sha256_short12":"8bb8b1d7e473","roles":["actual_input"]}
  "PRO:71-76": {"bytes":497,"LF":6,"sha256_short12":"3f60cf45a17f","roles":["actual_input"]}
  "PRO:78-91": {"bytes":1445,"LF":14,"sha256_short12":"644887a5baa2","roles":["actual_input"]}
  "PRO:79": {"bytes":53,"LF":1,"sha256_short12":"6edf62e31e2f","roles":["actual_input"]}
  "PRO:80": {"bytes":231,"LF":1,"sha256_short12":"8504f3fa4229","roles":["actual_input"]}
  "PRO:81": {"bytes":106,"LF":1,"sha256_short12":"d4cbe649db06","roles":["actual_input"]}
  "PRO:82": {"bytes":57,"LF":1,"sha256_short12":"8d2ba85609cd","roles":["actual_input"]}
  "PRO:83": {"bytes":139,"LF":1,"sha256_short12":"3b11a9c0b56d","roles":["actual_input"]}
  "PRO:84": {"bytes":94,"LF":1,"sha256_short12":"caa6ddaa5733","roles":["actual_input"]}
  "PRO:85": {"bytes":104,"LF":1,"sha256_short12":"196cdcee912d","roles":["actual_input"]}
  "PRO:86": {"bytes":96,"LF":1,"sha256_short12":"7e4a1b2ec773","roles":["actual_input"]}
  "PRO:87": {"bytes":161,"LF":1,"sha256_short12":"bd8574a96e44","roles":["actual_input"]}
  "PRO:88": {"bytes":119,"LF":1,"sha256_short12":"63ea91098d31","roles":["actual_input"]}
  "PRO:89": {"bytes":118,"LF":1,"sha256_short12":"f664bff52075","roles":["actual_input"]}
  "PRO:90": {"bytes":116,"LF":1,"sha256_short12":"33cec306685b","roles":["actual_input"]}
  "PRO:91": {"bytes":50,"LF":1,"sha256_short12":"dadeaa58c509","roles":["actual_input"]}
  "PRO:93-100": {"bytes":968,"LF":8,"sha256_short12":"25ea2280cd14","roles":["actual_input"]}
  "READ:1-699": {"bytes":19455,"LF":699,"sha256_short12":"5ebc23a934cd","roles":["actual_input"]}
  "RET:40-56": {"bytes":1605,"LF":17,"sha256_short12":"3658429a82fb","roles":["actual_input"]}
  "T214:1-1198": {"bytes":156503,"LF":1198,"sha256_short12":"4943f0f340e9","roles":["actual_input"]}
  "T214:1121": {"bytes":290,"LF":1,"sha256_short12":"064a3f9e402b","roles":["actual_input"]}
  "WO:515-610": {"bytes":17970,"LF":96,"sha256_short12":"86d337d07935","roles":["actual_input"]}
  "Z213:2": {"bytes":37,"LF":1,"sha256_short12":"2da3d3bf3562","roles":["actual_input"]}
consumption_index:
  "394": {"key":"summary","sources":[["A214:1012","actual_input"],["A214:1014-1069","actual_input"],["B214:972","actual_input"],["B214:974-981","actual_input"],["B214:983-990","actual_input"],["B214:992-999","actual_input"],["B214:1001-1008","actual_input"],["B214:1010-1017","actual_input"],["B214:1019-1026","actual_input"],["B214:1028-1035","actual_input"],["D214:2938","actual_input"],["T214:1121","actual_input"],["D214:3116","actual_input"],["D214:3117","actual_input"],["D214:3118","actual_input"],["D214:3119","actual_input"],["D214:3120","actual_input"]]}
  "397": {"key":"scope","sources":[["OWNER:1-42","actual_input"],["WO:515-610","actual_input"],["C284:891-913","actual_input"],["CP213:86-109","actual_input"],["AD213:83-95","actual_input"],["Z213:2","actual_input"],["DISP:1-17","actual_input"],["G00214:1-231","actual_input"]]}
  "398": {"key":"reading","sources":[["READ:1-699","actual_input"],["C284:898","actual_input"],["C284:1167","actual_input"]]}
  "399": {"key":"startup","sources":[["CONV:6","actual_input"],["PRO:56-66","actual_input"]]}
  "400": {"key":"quotes","sources":[["E214:2248","actual_input"],["E214:2259","actual_input"],["E214:2268","actual_input"],["E214:2277","actual_input"],["E214:2286","actual_input"],["E214:2293","actual_input"],["E214:2354","actual_input"],["PRO:56-66","actual_input"]]}
  "403": {"key":"branch/time","sources":[["OPT:41","actual_input"],["PAN:79","actual_input"],["PRO:34-48","actual_input"]]}
  "404": {"key":"branch/direct_master","sources":[["DOPT:41","actual_input"],["DPAN:79","actual_input"],["PRO:34-48","actual_input"]]}
  "405": {"key":"branch/historical_master","sources":[["HOPT:40","actual_input"],["HPAN:79","actual_input"],["PRO:34-48","actual_input"]]}
  "406": {"key":"branch/conclusion","sources":[["OPT:41","actual_input"],["DOPT:41","actual_input"],["HOPT:40","actual_input"],["PAN:79","actual_input"],["DPAN:79","actual_input"],["HPAN:79","actual_input"],["C284:1183","actual_input"]]}
  "412": {"key":null,"sources":[["C284:1156-1159","actual_input"]]}
  "413": {"key":"files/T214","sources":[["T214:1-1198","actual_input"]]}
  "414": {"key":"files/A214","sources":[["A214:1-1069","actual_input"]]}
  "415": {"key":"files/B214","sources":[["B214:1-1036","actual_input"]]}
  "416": {"key":"files/D214","sources":[["D214:1-3213","actual_input"]]}
  "417": {"key":"files/E214","sources":[["E214:1-2757","actual_input"]]}
  "420": {"key":"totals/A214/graph","sources":[["A214:1012","actual_input"],["A214:1014-1069","actual_input"]]}
  "421": {"key":"totals/A214/S","sources":[["A214:1011","actual_input"],["A214:600-628","actual_input"],["A214:632-640","actual_input"],["A214:644-652","actual_input"],["A214:656-664","actual_input"],["A214:668-676","actual_input"],["A214:680-689","actual_input"],["A214:693-700","actual_input"]]}
  "422": {"key":"totals/A214/W","sources":[["A214:1011","actual_input"],["A214:704-710","actual_input"],["A214:714-732","actual_input"],["A214:736-754","actual_input"],["A214:758-776","actual_input"],["A214:780-798","actual_input"],["A214:802-820","actual_input"],["A214:824-842","actual_input"],["A214:846-864","actual_input"]]}
  "423": {"key":"totals/A214/C","sources":[["A214:1011","actual_input"],["A214:868-893","actual_input"],["A214:897-961","actual_input"],["A214:965-976","actual_input"],["A214:980-988","actual_input"],["A214:992-1010","actual_input"]]}
  "424": {"key":"totals/B214/graph","sources":[["B214:972","actual_input"],["B214:974-981","actual_input"],["B214:983-990","actual_input"],["B214:992-999","actual_input"],["B214:1001-1008","actual_input"],["B214:1010-1017","actual_input"],["B214:1019-1026","actual_input"],["B214:1028-1035","actual_input"]]}
  "425": {"key":"totals/B214/S","sources":[["B214:971","actual_input"],["B214:598-626","actual_input"],["B214:628-636","actual_input"],["B214:638-646","actual_input"],["B214:648-656","actual_input"],["B214:658-666","actual_input"],["B214:668-677","actual_input"],["B214:679-686","actual_input"]]}
  "426": {"key":"totals/B214/W","sources":[["B214:971","actual_input"],["B214:688-694","actual_input"],["B214:696-714","actual_input"],["B214:716-734","actual_input"],["B214:736-754","actual_input"],["B214:756-774","actual_input"],["B214:776-794","actual_input"],["B214:796-814","actual_input"],["B214:816-834","actual_input"]]}
  "427": {"key":"totals/B214/C","sources":[["B214:971","actual_input"],["B214:836-861","actual_input"],["B214:863-927","actual_input"],["B214:929-940","actual_input"],["B214:942-950","actual_input"],["B214:952-970","actual_input"]]}
  "428": {"key":"W_actual_returns","sources":[["A214:710","actual_input"],["A214:732","actual_input"],["A214:754","actual_input"],["A214:776","actual_input"],["A214:798","actual_input"],["A214:820","actual_input"],["A214:842","actual_input"],["A214:864","actual_input"],["B214:694","actual_input"],["B214:714","actual_input"],["B214:734","actual_input"],["B214:754","actual_input"],["B214:774","actual_input"],["B214:794","actual_input"],["B214:814","actual_input"],["B214:834","actual_input"],["A214:702","actual_input"],["A214:1014","actual_input"],["A214:1015","actual_input"],["A214:1016","actual_input"],["A214:1017","actual_input"],["A214:1018","actual_input"],["A214:1019","actual_input"],["A214:1020","actual_input"],["A214:712","actual_input"],["A214:1021","actual_input"],["A214:1022","actual_input"],["A214:1023","actual_input"],["A214:1024","actual_input"],["A214:1025","actual_input"],["A214:1026","actual_input"],["A214:1027","actual_input"],["A214:734","actual_input"],["A214:1028","actual_input"],["A214:1029","actual_input"],["A214:1030","actual_input"],["A214:1031","actual_input"],["A214:1032","actual_input"],["A214:1033","actual_input"],["A214:1034","actual_input"],["A214:756","actual_input"],["A214:1035","actual_input"],["A214:1036","actual_input"],["A214:1037","actual_input"],["A214:1038","actual_input"],["A214:1039","actual_input"],["A214:1040","actual_input"],["A214:1041","actual_input"],["A214:778","actual_input"],["A214:1042","actual_input"],["A214:1043","actual_input"],["A214:1044","actual_input"],["A214:1045","actual_input"],["A214:1046","actual_input"],["A214:1047","actual_input"],["A214:1048","actual_input"],["A214:800","actual_input"],["A214:1049","actual_input"],["A214:1050","actual_input"],["A214:1051","actual_input"],["A214:1052","actual_input"],["A214:1053","actual_input"],["A214:1054","actual_input"],["A214:1055","actual_input"],["A214:822","actual_input"],["A214:1056","actual_input"],["A214:1057","actual_input"],["A214:1058","actual_input"],["A214:1059","actual_input"],["A214:1060","actual_input"],["A214:1061","actual_input"],["A214:1062","actual_input"],["A214:844","actual_input"],["A214:1063","actual_input"],["A214:1064","actual_input"],["A214:1065","actual_input"],["A214:1066","actual_input"],["A214:1067","actual_input"],["A214:1068","actual_input"],["A214:1069","actual_input"],["B214:687","actual_input"],["B214:974","actual_input"],["B214:983","actual_input"],["B214:992","actual_input"],["B214:1001","actual_input"],["B214:1010","actual_input"],["B214:1019","actual_input"],["B214:1028","actual_input"],["B214:695","actual_input"],["B214:975","actual_input"],["B214:984","actual_input"],["B214:993","actual_input"],["B214:1002","actual_input"],["B214:1011","actual_input"],["B214:1020","actual_input"],["B214:1029","actual_input"],["B214:715","actual_input"],["B214:976","actual_input"],["B214:985","actual_input"],["B214:994","actual_input"],["B214:1003","actual_input"],["B214:1012","actual_input"],["B214:1021","actual_input"],["B214:1030","actual_input"],["B214:735","actual_input"],["B214:977","actual_input"],["B214:986","actual_input"],["B214:995","actual_input"],["B214:1004","actual_input"],["B214:1013","actual_input"],["B214:1022","actual_input"],["B214:1031","actual_input"],["B214:755","actual_input"],["B214:978","actual_input"],["B214:987","actual_input"],["B214:996","actual_input"],["B214:1005","actual_input"],["B214:1014","actual_input"],["B214:1023","actual_input"],["B214:1032","actual_input"],["B214:775","actual_input"],["B214:979","actual_input"],["B214:988","actual_input"],["B214:997","actual_input"],["B214:1006","actual_input"],["B214:1015","actual_input"],["B214:1024","actual_input"],["B214:1033","actual_input"],["B214:795","actual_input"],["B214:980","actual_input"],["B214:989","actual_input"],["B214:998","actual_input"],["B214:1007","actual_input"],["B214:1016","actual_input"],["B214:1025","actual_input"],["B214:1034","actual_input"],["B214:815","actual_input"],["B214:981","actual_input"],["B214:990","actual_input"],["B214:999","actual_input"],["B214:1008","actual_input"],["B214:1017","actual_input"],["B214:1026","actual_input"],["B214:1035","actual_input"]]}
  "429": {"key":"totals/writes","sources":[["A214:1011","actual_input"],["A214:600-628","actual_input"],["A214:632-640","actual_input"],["A214:644-652","actual_input"],["A214:656-664","actual_input"],["A214:668-676","actual_input"],["A214:680-689","actual_input"],["A214:693-700","actual_input"],["A214:704-710","actual_input"],["A214:714-732","actual_input"],["A214:736-754","actual_input"],["A214:758-776","actual_input"],["A214:780-798","actual_input"],["A214:802-820","actual_input"],["A214:824-842","actual_input"],["A214:846-864","actual_input"],["A214:868-893","actual_input"],["A214:897-961","actual_input"],["A214:965-976","actual_input"],["A214:980-988","actual_input"],["A214:992-1010","actual_input"],["B214:971","actual_input"],["B214:598-626","actual_input"],["B214:628-636","actual_input"],["B214:638-646","actual_input"],["B214:648-656","actual_input"],["B214:658-666","actual_input"],["B214:668-677","actual_input"],["B214:679-686","actual_input"],["B214:688-694","actual_input"],["B214:696-714","actual_input"],["B214:716-734","actual_input"],["B214:736-754","actual_input"],["B214:756-774","actual_input"],["B214:776-794","actual_input"],["B214:796-814","actual_input"],["B214:816-834","actual_input"],["B214:836-861","actual_input"],["B214:863-927","actual_input"],["B214:929-940","actual_input"],["B214:942-950","actual_input"],["B214:952-970","actual_input"]]}
  "430": {"key":"old_corrections","sources":[["D214:3116","actual_input"],["D214:3117","actual_input"],["D214:3118","actual_input"],["D214:3119","actual_input"],["D214:3120","actual_input"],["E214:2405","actual_input"],["I213:162-178","actual_input"]]}
  "436": {"key":"protocol/P1","sources":[["PRO:12-16","actual_input"],["C284:1165-1183","actual_input"]]}
  "437": {"key":"protocol/P2","sources":[["PRO:18-33","actual_input"],["C284:1165-1183","actual_input"]]}
  "438": {"key":"protocol/P3","sources":[["PRO:34-41","actual_input"],["C284:1165-1183","actual_input"]]}
  "439": {"key":"protocol/P4","sources":[["PRO:43-46","actual_input"],["C284:1165-1183","actual_input"]]}
  "440": {"key":"protocol/P5","sources":[["PRO:49-54","actual_input"],["C284:1165-1183","actual_input"]]}
  "441": {"key":"protocol/P6","sources":[["PRO:56-66","actual_input"],["C284:1165-1183","actual_input"]]}
  "442": {"key":"protocol/P7","sources":[["PRO:67-69","actual_input"],["C284:1165-1183","actual_input"]]}
  "443": {"key":"protocol/P8","sources":[["PRO:71-76","actual_input"],["C284:1165-1183","actual_input"]]}
  "444": {"key":"protocol/P9","sources":[["PRO:78-91","actual_input"],["C284:1165-1183","actual_input"]]}
  "445": {"key":"protocol/P10","sources":[["PRO:93-100","actual_input"],["C284:1165-1183","actual_input"]]}
  "446": {"key":"protocol/P11","sources":[["PRO:102-107","actual_input"],["C284:1165-1183","actual_input"]]}
  "447": {"key":"protocol/P12","sources":[["PRO:109-113","actual_input"],["C284:1165-1183","actual_input"]]}
  "448": {"key":"protocol/P13","sources":[["PRO:115-117","actual_input"],["C284:1165-1183","actual_input"]]}
  "452": {"key":"mechanical/1","sources":[["PRO:79","actual_input"],["C284:1167","actual_input"]]}
  "453": {"key":"mechanical/2","sources":[["PRO:80","actual_input"],["C284:1167","actual_input"]]}
  "454": {"key":"mechanical/3","sources":[["PRO:81","actual_input"],["C284:1167","actual_input"]]}
  "455": {"key":"mechanical/4","sources":[["PRO:82","actual_input"],["C284:1167","actual_input"]]}
  "456": {"key":"mechanical/5","sources":[["PRO:83","actual_input"],["C284:1167","actual_input"]]}
  "457": {"key":"mechanical/6","sources":[["PRO:84","actual_input"],["C284:1167","actual_input"]]}
  "458": {"key":"mechanical/7","sources":[["PRO:85","actual_input"],["C284:1167","actual_input"]]}
  "459": {"key":"mechanical/8","sources":[["PRO:86","actual_input"],["C284:1167","actual_input"]]}
  "460": {"key":"mechanical/9","sources":[["PRO:87","actual_input"],["C284:1167","actual_input"]]}
  "461": {"key":"mechanical/10","sources":[["PRO:88","actual_input"],["C284:1167","actual_input"]]}
  "462": {"key":"mechanical/11","sources":[["PRO:89","actual_input"],["C284:1167","actual_input"]]}
  "463": {"key":"mechanical/12","sources":[["PRO:90","actual_input"],["C284:1167","actual_input"]]}
  "464": {"key":"mechanical/13","sources":[["PRO:91","actual_input"],["C284:1167","actual_input"]]}
  "465": {"key":"scope/end","sources":[["C284:1167","actual_input"],["C284:1188-1196","actual_input"],["RET:40-56","actual_input"]]}
  "466": {"key":"usage","sources":[["DISP:1-17","actual_input"]]}
---

# 第 214 批作者交付清单

完成 hlist 挂接、迁移和摘除的两路固定源码推演。7 个连续快照、8 个独立摘除案、3 个对照组。每图 56/35/21/35，样本 21/12/9/12。五项旧文档补正候选待独审，本次台账 84/5/64。

## 授权、本人读取与发表起点
Owner 恢复第 211–215 批，工作令第 30、31 条与现行决定生效。X16 为唯一协调及发表人。第 214 批作者为 EXEC-74，原生任务与可见档位见头。本人 G00 在上海 20:46:35 取回，核 559 个唯一正标记、1058 个零命中负标记，PR16、17 分页到空及结果目录为空。正式 284、213 裁定及检查点已由实际提交复开。
本人读到 28 项、第 13 段末行，并单独确认末段。按阶段 2 的固定文本与普通值工作。
P6 开工原句 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
P6 新六窗 6/6/0。旧 213 六窗保持原申报，历史证据仅在 E 的旧来源区复开。

## 固定对象及金丝雀
time {"ref":"refs/remotes/origin/time","commit_short12":"a039d9803ade","options":{"ref":"OPT:41","bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"},"panic":{"ref":"PAN:79","bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"},"options_blob_short12":"6019436417ad","panic_blob_short12":"2e9d5b195559"}
direct_master {"ref":"refs/remotes/origin/master","commit_short12":"265f8a5a04cd","options":{"ref":"DOPT:41","bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"},"panic":{"ref":"DPAN:79","bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"},"options_blob_short12":"6019436417ad","panic_blob_short12":"2e9d5b195559"}
historical_master {"ref":"refs/heads/master","commit_short12":"e8e60cd19540","options":{"ref":"HOPT:40","bytes":29,"LF":1,"sha256_short12":"c507a180ec1d"},"panic":{"ref":"HPAN:79","bytes":36,"LF":1,"sha256_short12":"274d8814828a"},"options_blob_short12":"69f129d529fe","panic_blob_short12":"a66882bf491d"}
time 与直接 master 的 flags、panic 两处完整 Blob 各自相等。历史 master 的同路径完整 Blob 各自不同。time flags 用 kernel、fno-pie、fno-pic，panic 取 smp_processor_id()。历史配对用 large、fPIE 和 raw_smp_processor_id()。

## 六件与消费入口

| 文件 | 内容 |
|---|---|
| MANIFEST.md | 授权、署名、证据门和冻结摘要 |
| kernel-hlist-membership.md | 成员槽、动作与两处实际调用。{"bytes":156503,"LF":1198,"sha256_short12":"4943f0f340e9","git_blob_short12":"eec9ac6ede49"} |
| facts-and-boundaries.yaml | 按源码槽写与条件推导的 YAML。{"bytes":311366,"LF":1069,"sha256_short12":"51a2ffb89218","git_blob_short12":"e44205faed70"} |
| kernel-hlist-membership-paths.dot | 按独立相邻链复算的真实 DOT 箭头、各案属性与第二套事件。{"bytes":322044,"LF":1036,"sha256_short12":"12eb2d156e8f","git_blob_short12":"ccba3b5f39ae"} |
| deferred-findings.yaml | 五候选与 153 项限定 ID，历史签闭、待证与观察门。{"bytes":922839,"LF":3213,"sha256_short12":"11a17f1313d4","git_blob_short12":"44c196272970"} |
| evidence.md | 六个短窗、两组 21 格与旧原件逐点复查。{"bytes":1043160,"LF":2757,"sha256_short12":"657015bfaa16","git_blob_short12":"3b11f02464cf"} |

## 分母与接续
A214 有向图 {"whole":[56,35,21,35],"sample_W01_W04_W07":[21,12,9,12],"by_edge":{"E1":{"source_visits":8,"taken":8},"E2":{"source_visits":8,"taken":1},"E3":{"source_visits":8,"taken":7},"E4":{"source_visits":7,"taken":2},"E5":{"source_visits":7,"taken":5},"E6":{"source_visits":5,"taken":5},"E7":{"source_visits":7,"taken":7}},"paths":{"W01":["E1","E2"],"W02":["E1","E3","E4","E7"],"W03":["E1","E3","E4","E7"],"W04":["E1","E3","E5","E6","E7"],"W05":["E1","E3","E5","E6","E7"],"W06":["E1","E3","E5","E6","E7"],"W07":["E1","E3","E5","E6","E7"],"W08":["E1","E3","E5","E6","E7"]},"zero_source_reached":15,"zero_source_unreached":6,"all_source_visits":50,"terminal_counts":{"VOID":8},"isolated":[]}
A214 S 组 {"cases":7,"trace_units":7,"event_rows":83,"actual_rows":80,"fixture_entry":14,"inner_call":0,"inner_return":0,"top_return":11,"macro_result":3,"read":12,"write":32,"local_assign":2,"tested":6,"not_evaluated":3,"writes":{"equal_known":17,"different_known":15,"allocation_old_unspecified":0,"first_assign":2},"structure_writes":{"equal_known":17,"different_known":15,"allocation_old_unspecified":0,"first_assign":0},"local_writes":{"equal_known":0,"different_known":0,"allocation_old_unspecified":0,"first_assign":2},"known_comparable":32}
A214 W 组 {"cases":8,"trace_units":8,"event_rows":140,"actual_rows":137,"fixture_entry":8,"inner_call":22,"inner_return":22,"top_return":8,"macro_result":0,"read":22,"write":26,"local_assign":14,"tested":15,"not_evaluated":3,"writes":{"equal_known":2,"different_known":24,"allocation_old_unspecified":0,"first_assign":14},"structure_writes":{"equal_known":2,"different_known":24,"allocation_old_unspecified":0,"first_assign":0},"local_writes":{"equal_known":0,"different_known":0,"allocation_old_unspecified":0,"first_assign":14},"known_comparable":26}
A214 C 组 {"cases":3,"trace_units":5,"event_rows":131,"actual_rows":125,"fixture_entry":19,"inner_call":7,"inner_return":7,"top_return":19,"macro_result":0,"read":31,"write":14,"local_assign":5,"tested":23,"not_evaluated":6,"writes":{"equal_known":1,"different_known":13,"allocation_old_unspecified":0,"first_assign":5},"structure_writes":{"equal_known":1,"different_known":13,"allocation_old_unspecified":0,"first_assign":0},"local_writes":{"equal_known":0,"different_known":0,"allocation_old_unspecified":0,"first_assign":5},"known_comparable":14}
B214 有向图 {"whole":[56,35,21,35],"sample_W01_W04_W07":[21,12,9,12],"by_edge":{"E1":{"source_visits":8,"taken":8},"E2":{"source_visits":8,"taken":1},"E3":{"source_visits":8,"taken":7},"E4":{"source_visits":7,"taken":2},"E5":{"source_visits":7,"taken":5},"E6":{"source_visits":5,"taken":5},"E7":{"source_visits":7,"taken":7}},"paths":{"W01":["E1","E2"],"W02":["E1","E3","E4","E7"],"W03":["E1","E3","E4","E7"],"W04":["E1","E3","E5","E6","E7"],"W05":["E1","E3","E5","E6","E7"],"W06":["E1","E3","E5","E6","E7"],"W07":["E1","E3","E5","E6","E7"],"W08":["E1","E3","E5","E6","E7"]},"zero_source_reached":15,"zero_source_unreached":6,"all_source_visits":50,"terminal_counts":{"VOID":8},"isolated":[]}
B214 S 组 {"cases":7,"trace_units":7,"event_rows":83,"actual_rows":80,"fixture_entry":14,"inner_call":0,"inner_return":0,"top_return":11,"macro_result":3,"read":12,"write":32,"local_assign":2,"tested":6,"not_evaluated":3,"writes":{"equal_known":17,"different_known":15,"allocation_old_unspecified":0,"first_assign":2},"structure_writes":{"equal_known":17,"different_known":15,"allocation_old_unspecified":0,"first_assign":0},"local_writes":{"equal_known":0,"different_known":0,"allocation_old_unspecified":0,"first_assign":2},"known_comparable":32}
B214 W 组 {"cases":8,"trace_units":8,"event_rows":140,"actual_rows":137,"fixture_entry":8,"inner_call":22,"inner_return":22,"top_return":8,"macro_result":0,"read":22,"write":26,"local_assign":14,"tested":15,"not_evaluated":3,"writes":{"equal_known":2,"different_known":24,"allocation_old_unspecified":0,"first_assign":14},"structure_writes":{"equal_known":2,"different_known":24,"allocation_old_unspecified":0,"first_assign":0},"local_writes":{"equal_known":0,"different_known":0,"allocation_old_unspecified":0,"first_assign":14},"known_comparable":26}
B214 C 组 {"cases":3,"trace_units":5,"event_rows":131,"actual_rows":125,"fixture_entry":19,"inner_call":7,"inner_return":7,"top_return":19,"macro_result":0,"read":31,"write":14,"local_assign":5,"tested":23,"not_evaluated":6,"writes":{"equal_known":1,"different_known":13,"allocation_old_unspecified":0,"first_assign":5},"structure_writes":{"equal_known":1,"different_known":13,"allocation_old_unspecified":0,"first_assign":0},"local_writes":{"equal_known":0,"different_known":0,"allocation_old_unspecified":0,"first_assign":5},"known_comparable":14}
各 W 案有类型顶返由两图实际事件取得。八案顶返均为 void，W01 只经历 guard 并保留脱链状态，W02–W08 真正进入摘除与重新初始化。
两图的 S/W/C 结构写为 32/26/14，各组可比同值 17/2/1，异值 15/24/13。局部首次赋值分别 2/14/5，分配旧值未指定为 0。
R211-02 的 37 处用途已回到 M/T 的旧索引、两图实际 result、时序和格。R211-03 的八处外层日期与签署、提交、回读时点已绑定。R213-01 W08 E2 空返另给两路按原格生成的候选。R213-02 原 690 笔明确分母，R213-03 两路分别补齐五案实查。五项留待独审，三项 R212 已由 213 独审签闭。

## 协议与阶段边界

| 条款 | 本次静态自检 |
|---|---|
| P1 | 公开六件扫描连续 40 位十六进制和私人路径／密钥样式 |
| P2 | 六强制标签逐字核固定定义，原窗一到五行 |
| P3 | 记录读取通道，两处三组完整 Blob 查到提交 |
| P4 | 消极命题限有效符号输入、已读源和选项。无全树调用断言 |
| P5 | 仓库事实与固定内部出处逐件登记。无外部研究事实 |
| P6 | 标签及复开各六，降级零。启动原句按公约 |
| P7 | 缺证逐项留原门，具体需观察的场景留台账 |
| P8 | 原成果保持冻结，本批候选增量限定六件 |
| P9 | 按下表逐项记录静态检查。完整本地 P9 为 NOT_RUN |
| P10 | 本批六件均是文档与数据，代码改动项不适用 |
| P11 | 第一波分析断言未作本批证据 |
| P12 | 合同 S/W/C、全部图格与一切补正候选齐备，范围见正文 |
| P13 | 客户端档位、原生任务、作者、协调者与后台认证分列 |

| P9 项 | 静态状态 |
|---|---|
| 1 | 六件长串与私有位置为 0 |
| 2 | 强制引文 6/6，定义内 |
| 3 | 输入路径和同批物理来源齐备 |
| 4 | 闭区间内行端与含 LF 摘要 |
| 5 | 数字独立从最终两份成品的事件、结果和格回算 |
| 6 | 外部研究引用不适用 |
| 7 | 两处金丝雀与三组 Git 对象 |
| 8 | 公约原句及读取通道 |
| 9 | 限固定符号、别名及用到的类型。全树本地闸门未运行 |
| 10 | 补丁不适用 |
| 11 | 阶段 2 运行边界 |
| 12 | 降级交付不适用 |
| 13 | 强制锚点 6/6 |
完整本地 P9、项目程序或脚本、预处理、编译链接、Graphviz、QEMU、实机、真实 I/O 和安全测试均为 NOT_RUN。候选六件等待 X16 发表，作者 G04 和正式验收待后续实际回读。
冻结前用量取样 {"sample_at":"2026-12-19T13:13:18.491Z","ordinal":462,"total_token_usage":{"input_tokens":13357625,"cached_input_tokens":12987821,"cache_write_input_tokens":0,"output_tokens":74498,"reasoning_output_tokens":19729,"total_tokens":13432123},"source":"本人原生任务 token_count，冻结前取样。缓存计入输入，推理计入输出","shared_account_usage":"由 X16 按实际重置窗口记录"}
