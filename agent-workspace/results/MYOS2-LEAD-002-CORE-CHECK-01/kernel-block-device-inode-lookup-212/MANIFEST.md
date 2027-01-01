---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212"
batch: 212
evidence_class: "阶段 2 固定源码、普通对象与原始字节"
produced_by: "gpt-6.2-sol"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-72"
author_task_id: "01a28dea-be2f-7470-8a68-8d81fe301f45"
model_per_owner: "gpt-6.2-sol / max"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X16"
date: "2026-12-19"
date_timezone: "Asia/Shanghai"
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
lead_release_short12: "435d601a7cec"
exec_parent_short12: "65bdd0f9361d"
phase: 2
status: "final"
publication_state: "AUTHOR_FROZEN_PENDING_X16_PUBLICATION"
actual_G04: "PENDING_POST_PUBLICATION"
mainline_acceptance: "PENDING"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R210-03 待独立审阅","R211-01 待独立审阅","R211-02 待独立审阅","R211-03 待独立审阅","MyOS2:212:U212-01 同构建观察待授权及实证"]
record_type: "manifest"
read_channel: "mixed"
read_channel_detail: "本人 13 段原生完整返回、固定 Git 对象与已存发表原件、本人首次 G00 从 GitHub API 取回；发表后本人 G04 待执行。"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
self_check: {"verified_claims":6,"quotes_reconfirmed":6,"downgraded_to_inferred":0}
formal_label_count_by_file: {"MANIFEST.md":0,"kernel-block-device-inode-lookup.md":0,"facts-and-boundaries.yaml":0,"kernel-block-device-inode-lookup-paths.dot":0,"deferred-findings.yaml":0,"evidence.md":6}
branch_canary_quotes: {"time":["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\","\tthis_cpu = smp_processor_id();"],"direct_master":["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\","\tthis_cpu = smp_processor_id();"],"historical_master":["\t-m64 -mcmodel=large -fPIE \\","\tthis_cpu = raw_smp_processor_id();"]}
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot","agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md","agent-workspace/conventions.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","snapshots/window-211-215/round-212/dispatches/author.json","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md","snapshots/window-211-215/round-212/author-g00/verified.json","snapshots/window-211-215/round-211/reviewer-notes/original.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md","snapshots/window-211-215/work-212/author/read-ledger.json","snapshots/window-211-215/round-212/author-g00/comment-7865636496.json","snapshots/window-211-215/owner-resume.bound.json","snapshots/window-211-215/round-212/package.json","agent-workspace/tasks/00-gpt-task-protocol-v2.md","snapshots/window-211-215/round-211/after-lead/verified.json","snapshots/window-211-215/round-211/after-lead/objects/verified.json","snapshots/window-211-215/resume-check.json","snapshots/window-211-215/round-212/author-g00/comment-7865635000.json","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md"]
source_versions:
  A212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml","commit_short12":null,"identity":"FROZEN_212_CANDIDATE","git_blob_short12":"62368b3a7c6a","physical_lines":1736,"bytes":251217,"LF":1736,"sha256_short12":"e22fcbfaadee"}
  AD211: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","commit_short12":"435d601a7cec","identity":"FIXED_GIT_OBJECT","git_blob_short12":"e4ba0b1ba871","physical_lines":447,"bytes":62364,"LF":447,"sha256_short12":"830506b93c13"}
  B212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot","commit_short12":null,"identity":"FROZEN_212_CANDIDATE","git_blob_short12":"3bb4229ab357","physical_lines":1769,"bytes":257588,"LF":1769,"sha256_short12":"23899779a0c6"}
  C282: {"path":"agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md","commit_short12":"435d601a7cec","identity":"FIXED_GIT_OBJECT","git_blob_short12":"83f0730afa2f","physical_lines":557,"bytes":94862,"LF":557,"sha256_short12":"50c5ac27e4a7"}
  CONV: {"path":"agent-workspace/conventions.md","commit_short12":"5e5f8bf45a27","identity":"FIXED_GIT_OBJECT","git_blob_short12":"ca21465d1319","physical_lines":63,"bytes":6041,"LF":63,"sha256_short12":"78cf52c177ed"}
  D212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","commit_short12":null,"identity":"FROZEN_212_CANDIDATE","git_blob_short12":"929aa725b8da","physical_lines":505,"bytes":789007,"LF":505,"sha256_short12":"94b0e5417ead"}
  DISPATCH: {"path":"snapshots/window-211-215/round-212/dispatches/author.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":17,"bytes":657,"LF":17,"sha256_short12":"4230bb58ef09"}
  DOPT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"265f8a5a04cd","identity":"FIXED_GIT_OBJECT","git_blob_short12":"6019436417ad","physical_lines":85,"bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f"}
  DPAN: {"path":"mykernel/debug/panic.c","commit_short12":"265f8a5a04cd","identity":"FIXED_GIT_OBJECT","git_blob_short12":"2e9d5b195559","physical_lines":214,"bytes":6472,"LF":213,"sha256_short12":"08104a5fa836"}
  E212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md","commit_short12":null,"identity":"FROZEN_212_CANDIDATE","git_blob_short12":"9c7a4bcf45c5","physical_lines":1177,"bytes":1132145,"LF":1177,"sha256_short12":"6414c5c740c7"}
  G00N: {"path":"snapshots/window-211-215/round-212/author-g00/verified.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":225,"bytes":4384,"LF":225,"sha256_short12":"23aa4bfbc7b7"}
  HOPT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"e8e60cd19540","identity":"FIXED_GIT_OBJECT","git_blob_short12":"69f129d529fe","physical_lines":79,"bytes":2546,"LF":78,"sha256_short12":"fb42dce04a4a"}
  HPAN: {"path":"mykernel/debug/panic.c","commit_short12":"e8e60cd19540","identity":"FIXED_GIT_OBJECT","git_blob_short12":"a66882bf491d","physical_lines":214,"bytes":6476,"LF":213,"sha256_short12":"45f2862ffa29"}
  I211: {"path":"snapshots/window-211-215/round-211/reviewer-notes/original.md","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":356,"bytes":57983,"LF":356,"sha256_short12":"71fd23fdcca5"}
  K211: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md","commit_short12":"435d601a7cec","identity":"FIXED_GIT_OBJECT","git_blob_short12":"14c6faea706e","physical_lines":178,"bytes":11422,"LF":178,"sha256_short12":"6b04d3b0cdea"}
  LANE: {"path":"snapshots/window-211-215/work-212/author/read-ledger.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":699,"bytes":19452,"LF":699,"sha256_short12":"d6bddc3b357f"}
  NAV212: {"path":"snapshots/window-211-215/round-212/author-g00/comment-7865636496.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":47,"bytes":2229,"LF":47,"sha256_short12":"2eebacfbe753"}
  OPT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"a039d9803ade","identity":"FIXED_GIT_OBJECT","git_blob_short12":"6019436417ad","physical_lines":85,"bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f"}
  OWNER: {"path":"snapshots/window-211-215/owner-resume.bound.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":42,"bytes":1723,"LF":42,"sha256_short12":"7395856a83dd"}
  PACKAGE: {"path":"snapshots/window-211-215/round-212/package.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":14,"bytes":501,"LF":14,"sha256_short12":"e8b636d613aa"}
  PAN: {"path":"mykernel/debug/panic.c","commit_short12":"a039d9803ade","identity":"FIXED_GIT_OBJECT","git_blob_short12":"2e9d5b195559","physical_lines":214,"bytes":6472,"LF":213,"sha256_short12":"08104a5fa836"}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","commit_short12":"5e5f8bf45a27","identity":"FIXED_GIT_OBJECT","git_blob_short12":"ebb0e304cf48","physical_lines":117,"bytes":10239,"LF":117,"sha256_short12":"3a38f239f4a8"}
  PUB211: {"path":"snapshots/window-211-215/round-211/after-lead/verified.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":219,"bytes":4095,"LF":219,"sha256_short12":"8f0afa8cef95"}
  PUBOBJ: {"path":"snapshots/window-211-215/round-211/after-lead/objects/verified.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":36,"bytes":1112,"LF":36,"sha256_short12":"7c7879d3487b"}
  RCHK: {"path":"snapshots/window-211-215/resume-check.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":74,"bytes":3301,"LF":74,"sha256_short12":"1899c8516232"}
  REL212: {"path":"snapshots/window-211-215/round-212/author-g00/comment-7865635000.json","commit_short12":null,"identity":"PRIVATE_FROZEN_OR_RECEIPT","git_blob_short12":null,"physical_lines":47,"bytes":4288,"LF":47,"sha256_short12":"90b6f01dffba"}
  RETRY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","commit_short12":"5e5f8bf45a27","identity":"FIXED_GIT_OBJECT","git_blob_short12":"2dd70d822b3b","physical_lines":79,"bytes":6281,"LF":79,"sha256_short12":"a60f26834a71"}
  T212: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md","commit_short12":null,"identity":"FROZEN_212_CANDIDATE","git_blob_short12":"6442d5c4ccf8","physical_lines":210,"bytes":46177,"LF":210,"sha256_short12":"6831bb68918e"}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","commit_short12":"5e5f8bf45a27","identity":"FIXED_GIT_OBJECT","git_blob_short12":"ddc6117ded77","physical_lines":610,"bytes":90690,"LF":610,"sha256_short12":"199d80aca4e3"}
source_ranges:
  A212: {"A212:1-1736":{"bytes":251217,"LF":1736,"sha256_short12":"e22fcbfaadee","roles":["actual_input"]},"A212:1028-1039":{"bytes":1364,"LF":12,"sha256_short12":"ec3e80c92c7f","roles":["actual_input"]},"A212:1040-1129":{"bytes":13760,"LF":90,"sha256_short12":"2228dcf16807","roles":["actual_input"]},"A212:1130-1141":{"bytes":1364,"LF":12,"sha256_short12":"52a4e846be26","roles":["actual_input"]},"A212:1142-1231":{"bytes":13759,"LF":90,"sha256_short12":"84a58f21bae3","roles":["actual_input"]},"A212:1232-1243":{"bytes":1364,"LF":12,"sha256_short12":"1faaebc57c71","roles":["actual_input"]},"A212:1245-1275":{"bytes":5739,"LF":31,"sha256_short12":"3ad33fa0b20f","roles":["actual_input"]},"A212:1276-1316":{"bytes":7432,"LF":41,"sha256_short12":"990e4044346a","roles":["actual_input"]},"A212:1317-1357":{"bytes":7432,"LF":41,"sha256_short12":"1963458c8797","roles":["actual_input"]},"A212:1358-1405":{"bytes":9049,"LF":48,"sha256_short12":"0416e773ffcc","roles":["actual_input"]},"A212:1406-1450":{"bytes":8972,"LF":45,"sha256_short12":"e084921dbaf0","roles":["actual_input"]},"A212:1451-1498":{"bytes":9049,"LF":48,"sha256_short12":"2fb3f134c308","roles":["actual_input"]},"A212:1499-1550":{"bytes":10572,"LF":52,"sha256_short12":"694cd2ba068b","roles":["actual_input"]},"A212:1551-1605":{"bytes":10667,"LF":55,"sha256_short12":"375a53125f47","roles":["actual_input"]},"A212:1607-1623":{"bytes":2836,"LF":17,"sha256_short12":"0b3f6bf9a2ec","roles":["actual_input"]},"A212:1624-1642":{"bytes":3364,"LF":19,"sha256_short12":"85c9bf593ba1","roles":["actual_input"]},"A212:1643-1651":{"bytes":1005,"LF":9,"sha256_short12":"9f1c361c150e","roles":["actual_input"]},"A212:1652":{"bytes":1786,"LF":1,"sha256_short12":"623932e0c766","roles":["actual_input"]},"A212:1653":{"bytes":3188,"LF":1,"sha256_short12":"1a28edaff657","roles":["actual_input"]},"A212:1655":{"bytes":453,"LF":1,"sha256_short12":"8ddb0c9e82d9","roles":["actual_input"]},"A212:909-937":{"bytes":4318,"LF":29,"sha256_short12":"848bb8183c1b","roles":["actual_input"]},"A212:938-1027":{"bytes":13759,"LF":90,"sha256_short12":"ac80d9d594ce","roles":["actual_input"]}}
  AD211: {"AD211:1-447":{"bytes":62364,"LF":447,"sha256_short12":"830506b93c13","roles":["actual_input"]},"AD211:272-283":{"bytes":2938,"LF":12,"sha256_short12":"badfbb8b3f12","roles":["actual_input"]}}
  B212: {"B212:1-1769":{"bytes":257588,"LF":1769,"sha256_short12":"23899779a0c6","roles":["actual_input"]},"B212:1040-1051":{"bytes":1364,"LF":12,"sha256_short12":"ec3e80c92c7f","roles":["actual_input"]},"B212:1052-1141":{"bytes":13760,"LF":90,"sha256_short12":"2228dcf16807","roles":["actual_input"]},"B212:1142-1153":{"bytes":1364,"LF":12,"sha256_short12":"52a4e846be26","roles":["actual_input"]},"B212:1154-1243":{"bytes":13759,"LF":90,"sha256_short12":"84a58f21bae3","roles":["actual_input"]},"B212:1244-1255":{"bytes":1364,"LF":12,"sha256_short12":"1faaebc57c71","roles":["actual_input"]},"B212:1257-1287":{"bytes":5739,"LF":31,"sha256_short12":"3ad33fa0b20f","roles":["actual_input"]},"B212:1288-1328":{"bytes":7432,"LF":41,"sha256_short12":"990e4044346a","roles":["actual_input"]},"B212:1329-1369":{"bytes":7432,"LF":41,"sha256_short12":"1963458c8797","roles":["actual_input"]},"B212:1370-1417":{"bytes":9049,"LF":48,"sha256_short12":"0416e773ffcc","roles":["actual_input"]},"B212:1418-1462":{"bytes":8972,"LF":45,"sha256_short12":"e084921dbaf0","roles":["actual_input"]},"B212:1463-1510":{"bytes":9049,"LF":48,"sha256_short12":"2fb3f134c308","roles":["actual_input"]},"B212:1511-1562":{"bytes":10572,"LF":52,"sha256_short12":"694cd2ba068b","roles":["actual_input"]},"B212:1563-1617":{"bytes":10667,"LF":55,"sha256_short12":"375a53125f47","roles":["actual_input"]},"B212:1619-1635":{"bytes":2836,"LF":17,"sha256_short12":"0b3f6bf9a2ec","roles":["actual_input"]},"B212:1636-1654":{"bytes":3364,"LF":19,"sha256_short12":"85c9bf593ba1","roles":["actual_input"]},"B212:1655-1663":{"bytes":1005,"LF":9,"sha256_short12":"9f1c361c150e","roles":["actual_input"]},"B212:1664":{"bytes":1786,"LF":1,"sha256_short12":"623932e0c766","roles":["actual_input"]},"B212:1665":{"bytes":3188,"LF":1,"sha256_short12":"1a28edaff657","roles":["actual_input"]},"B212:1679":{"bytes":33,"LF":1,"sha256_short12":"def40c0bb6d0","roles":["actual_input"]},"B212:1688":{"bytes":32,"LF":1,"sha256_short12":"191cd3fa7529","roles":["actual_input"]},"B212:1697":{"bytes":34,"LF":1,"sha256_short12":"2c451d6a5d6d","roles":["actual_input"]},"B212:1706":{"bytes":35,"LF":1,"sha256_short12":"e0ba90f588ff","roles":["actual_input"]},"B212:1715":{"bytes":33,"LF":1,"sha256_short12":"2ee143cf26d0","roles":["actual_input"]},"B212:1724":{"bytes":34,"LF":1,"sha256_short12":"72ccb98d4054","roles":["actual_input"]},"B212:1733":{"bytes":30,"LF":1,"sha256_short12":"42c5d6eae78b","roles":["actual_input"]},"B212:1742":{"bytes":35,"LF":1,"sha256_short12":"3389373ee162","roles":["actual_input"]},"B212:1751":{"bytes":36,"LF":1,"sha256_short12":"3aec5d5eb783","roles":["actual_input"]},"B212:1760":{"bytes":38,"LF":1,"sha256_short12":"7ce8e7f97567","roles":["actual_input"]},"B212:921-949":{"bytes":4318,"LF":29,"sha256_short12":"848bb8183c1b","roles":["actual_input"]},"B212:950-1039":{"bytes":13759,"LF":90,"sha256_short12":"ac80d9d594ce","roles":["actual_input"]}}
  C282: {"C282:1-557":{"bytes":94862,"LF":557,"sha256_short12":"50c5ac27e4a7","roles":["actual_input"]},"C282:124-155":{"bytes":3339,"LF":32,"sha256_short12":"d80abd1708c6","roles":["actual_input"]},"C282:371-387":{"bytes":4059,"LF":17,"sha256_short12":"bad802ea8f45","roles":["actual_input"]},"C282:402-456":{"bytes":11112,"LF":55,"sha256_short12":"dea17e269d36","roles":["actual_input"]},"C282:458-496":{"bytes":25425,"LF":39,"sha256_short12":"045a3b9c5c0f","roles":["actual_input"]},"C282:490-526":{"bytes":9490,"LF":37,"sha256_short12":"29a2fe1c06d5","roles":["actual_input"]},"C282:498-511":{"bytes":3117,"LF":14,"sha256_short12":"cb9553d9eeb9","roles":["actual_input"]},"C282:515-524":{"bytes":2027,"LF":10,"sha256_short12":"a372f7b62a7d","roles":["actual_input"]},"C282:528":{"bytes":1085,"LF":1,"sha256_short12":"28376637af36","roles":["actual_input"]},"C282:530-538":{"bytes":3270,"LF":9,"sha256_short12":"d9ee114ca9b4","roles":["actual_input"]},"C282:536-544":{"bytes":2462,"LF":9,"sha256_short12":"da80367e943e","roles":["actual_input"]}}
  CONV: {"CONV:6":{"bytes":196,"LF":1,"sha256_short12":"35a326e1d050","roles":["actual_input"]}}
  D212: {"D212:1-505":{"bytes":789007,"LF":505,"sha256_short12":"94b0e5417ead","roles":["actual_input"]}}
  DISPATCH: {"DISPATCH:1-17":{"bytes":657,"LF":17,"sha256_short12":"4230bb58ef09","roles":["actual_input"]}}
  DOPT: {"DOPT:41":{"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}}
  DPAN: {"DPAN:79":{"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}}
  E212: {"E212:1-1177":{"bytes":1132145,"LF":1177,"sha256_short12":"6414c5c740c7","roles":["actual_input"]}}
  G00N: {"G00N:1-225":{"bytes":4384,"LF":225,"sha256_short12":"23aa4bfbc7b7","roles":["actual_input"]}}
  HOPT: {"HOPT:40":{"bytes":29,"LF":1,"sha256_short12":"c507a180ec1d","roles":["actual_input"]}}
  HPAN: {"HPAN:79":{"bytes":36,"LF":1,"sha256_short12":"274d8814828a","roles":["actual_input"]}}
  I211: {"I211:196-339":{"bytes":9920,"LF":144,"sha256_short12":"ffde241da537","roles":["actual_input"]}}
  K211: {"K211:1-178":{"bytes":11422,"LF":178,"sha256_short12":"6b04d3b0cdea","roles":["actual_input"]},"K211:103-106":{"bytes":494,"LF":4,"sha256_short12":"a18bc7c93152","roles":["actual_input"]},"K211:104-119":{"bytes":1253,"LF":16,"sha256_short12":"b236a2de253a","roles":["actual_input"]}}
  LANE: {"LANE:1-699":{"bytes":19452,"LF":699,"sha256_short12":"d6bddc3b357f","roles":["actual_input"]}}
  NAV212: {"NAV212:1-47":{"bytes":2229,"LF":47,"sha256_short12":"2eebacfbe753","roles":["actual_input"]}}
  OPT: {"OPT:16-23":{"bytes":242,"LF":8,"sha256_short12":"04510170d75f","roles":["actual_input"]},"OPT:41":{"bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613","roles":["actual_input"]}}
  OWNER: {"OWNER:1-42":{"bytes":1723,"LF":42,"sha256_short12":"7395856a83dd","roles":["actual_input"]}}
  PACKAGE: {"PACKAGE:1-14":{"bytes":501,"LF":14,"sha256_short12":"e8b636d613aa","roles":["actual_input"]}}
  PAN: {"PAN:79":{"bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27","roles":["actual_input"]}}
  PRO: {"PRO:107-113":{"bytes":675,"LF":7,"sha256_short12":"4aba62297484","roles":["actual_input"]},"PRO:115-117":{"bytes":291,"LF":3,"sha256_short12":"b30331519563","roles":["actual_input"]},"PRO:15-21":{"bytes":675,"LF":7,"sha256_short12":"9e2c5c8841e0","roles":["actual_input"]},"PRO:23-33":{"bytes":830,"LF":11,"sha256_short12":"34a46d68e980","roles":["actual_input"]},"PRO:34-44":{"bytes":1206,"LF":11,"sha256_short12":"57e5d7c9bb09","roles":["actual_input"]},"PRO:46-49":{"bytes":274,"LF":4,"sha256_short12":"95cd68f0b75c","roles":["actual_input"]},"PRO:51-53":{"bytes":413,"LF":3,"sha256_short12":"b3dbbcb926b3","roles":["actual_input"]},"PRO:55-65":{"bytes":722,"LF":11,"sha256_short12":"f3b00d9d6555","roles":["actual_input"]},"PRO:67-69":{"bytes":179,"LF":3,"sha256_short12":"8bb8b1d7e473","roles":["actual_input"]},"PRO:69":{"bytes":144,"LF":1,"sha256_short12":"c7c06dcaf4b5","roles":["actual_input"]},"PRO:71-76":{"bytes":497,"LF":6,"sha256_short12":"3f60cf45a17f","roles":["actual_input"]},"PRO:78-91":{"bytes":1445,"LF":14,"sha256_short12":"644887a5baa2","roles":["actual_input"]},"PRO:79":{"bytes":53,"LF":1,"sha256_short12":"6edf62e31e2f","roles":["actual_input"]},"PRO:80":{"bytes":231,"LF":1,"sha256_short12":"8504f3fa4229","roles":["actual_input"]},"PRO:81":{"bytes":106,"LF":1,"sha256_short12":"d4cbe649db06","roles":["actual_input"]},"PRO:82":{"bytes":57,"LF":1,"sha256_short12":"8d2ba85609cd","roles":["actual_input"]},"PRO:83":{"bytes":139,"LF":1,"sha256_short12":"3b11a9c0b56d","roles":["actual_input"]},"PRO:84":{"bytes":94,"LF":1,"sha256_short12":"caa6ddaa5733","roles":["actual_input"]},"PRO:85":{"bytes":104,"LF":1,"sha256_short12":"196cdcee912d","roles":["actual_input"]},"PRO:86":{"bytes":96,"LF":1,"sha256_short12":"7e4a1b2ec773","roles":["actual_input"]},"PRO:87":{"bytes":161,"LF":1,"sha256_short12":"bd8574a96e44","roles":["actual_input"]},"PRO:88":{"bytes":119,"LF":1,"sha256_short12":"63ea91098d31","roles":["actual_input"]},"PRO:89":{"bytes":118,"LF":1,"sha256_short12":"f664bff52075","roles":["actual_input"]},"PRO:90":{"bytes":116,"LF":1,"sha256_short12":"33cec306685b","roles":["actual_input"]},"PRO:91":{"bytes":50,"LF":1,"sha256_short12":"dadeaa58c509","roles":["actual_input"]},"PRO:93-97":{"bytes":732,"LF":5,"sha256_short12":"b1dda1558f9d","roles":["actual_input"]},"PRO:99-105":{"bytes":674,"LF":7,"sha256_short12":"9723061ab5d6","roles":["actual_input"]}}
  PUB211: {"PUB211:1-219":{"bytes":4095,"LF":219,"sha256_short12":"8f0afa8cef95","roles":["actual_input"]}}
  PUBOBJ: {"PUBOBJ:1-36":{"bytes":1112,"LF":36,"sha256_short12":"7c7879d3487b","roles":["actual_input"]}}
  RCHK: {"RCHK:1-74":{"bytes":3301,"LF":74,"sha256_short12":"1899c8516232","roles":["actual_input"]}}
  REL212: {"REL212:1-47":{"bytes":4288,"LF":47,"sha256_short12":"90b6f01dffba","roles":["actual_input"]}}
  RETRY: {"RETRY:1-79":{"bytes":6281,"LF":79,"sha256_short12":"a60f26834a71","roles":["actual_input"]}}
  T212: {"T212:1-210":{"bytes":46177,"LF":210,"sha256_short12":"6831bb68918e","roles":["actual_input"]}}
  WO: {"WO:515-610":{"bytes":17970,"LF":96,"sha256_short12":"86d337d07935","roles":["actual_input"]},"WO:593-610":{"bytes":5024,"LF":18,"sha256_short12":"ecc127d8e0f4","roles":["actual_input"]}}
consumption_index:
  "155": [["C282:402-456","actual_input"],["C282:458-496","actual_input"]]
  "161": [["T212:1-210","actual_input"]]
  "162": [["A212:1-1736","actual_input"]]
  "163": [["B212:1-1769","actual_input"]]
  "164": [["D212:1-505","actual_input"]]
  "165": [["E212:1-1177","actual_input"]]
  "168": [["G00N:1-225","actual_input"]]
  "169": [["AD211:1-447","actual_input"],["C282:1-557","actual_input"],["K211:1-178","actual_input"],["NAV212:1-47","actual_input"],["PUB211:1-219","actual_input"],["PUBOBJ:1-36","actual_input"],["REL212:1-47","actual_input"]]
  "170": [["C282:124-155","actual_input"],["LANE:1-699","actual_input"],["WO:515-610","actual_input"]]
  "171": [["C282:371-387","actual_input"],["DISPATCH:1-17","actual_input"],["K211:104-119","actual_input"],["OWNER:1-42","actual_input"],["PACKAGE:1-14","actual_input"],["RCHK:1-74","actual_input"],["WO:515-610","actual_input"]]
  "172": [["C282:536-544","actual_input"],["RETRY:1-79","actual_input"]]
  "173": [["DOPT:41","actual_input"],["DPAN:79","actual_input"],["HOPT:40","actual_input"],["HPAN:79","actual_input"],["OPT:41","actual_input"],["PAN:79","actual_input"]]
  "176": [["A212:1652","actual_input"],["A212:1653","actual_input"],["A212:1655","actual_input"]]
  "177": [["A212:1028-1039","actual_input"],["A212:1040-1129","actual_input"],["A212:1130-1141","actual_input"],["A212:1142-1231","actual_input"],["A212:1232-1243","actual_input"],["A212:1652","actual_input"],["A212:909-937","actual_input"],["A212:938-1027","actual_input"]]
  "178": [["A212:1245-1275","actual_input"],["A212:1276-1316","actual_input"],["A212:1317-1357","actual_input"],["A212:1358-1405","actual_input"],["A212:1406-1450","actual_input"],["A212:1451-1498","actual_input"],["A212:1499-1550","actual_input"],["A212:1551-1605","actual_input"],["A212:1652","actual_input"]]
  "179": [["A212:1607-1623","actual_input"],["A212:1624-1642","actual_input"],["A212:1643-1651","actual_input"],["A212:1652","actual_input"]]
  "180": [["B212:1664","actual_input"],["B212:1665","actual_input"],["B212:1679","actual_input"],["B212:1688","actual_input"],["B212:1697","actual_input"],["B212:1706","actual_input"],["B212:1715","actual_input"],["B212:1724","actual_input"],["B212:1733","actual_input"],["B212:1742","actual_input"],["B212:1751","actual_input"],["B212:1760","actual_input"]]
  "181": [["B212:1040-1051","actual_input"],["B212:1052-1141","actual_input"],["B212:1142-1153","actual_input"],["B212:1154-1243","actual_input"],["B212:1244-1255","actual_input"],["B212:1664","actual_input"],["B212:921-949","actual_input"],["B212:950-1039","actual_input"]]
  "182": [["B212:1257-1287","actual_input"],["B212:1288-1328","actual_input"],["B212:1329-1369","actual_input"],["B212:1370-1417","actual_input"],["B212:1418-1462","actual_input"],["B212:1463-1510","actual_input"],["B212:1511-1562","actual_input"],["B212:1563-1617","actual_input"],["B212:1664","actual_input"]]
  "183": [["B212:1619-1635","actual_input"],["B212:1636-1654","actual_input"],["B212:1655-1663","actual_input"],["B212:1664","actual_input"]]
  "187": [["A212:1653","actual_input"],["A212:1655","actual_input"]]
  "188": [["B212:1665","actual_input"],["B212:1679","actual_input"],["B212:1688","actual_input"],["B212:1697","actual_input"],["B212:1706","actual_input"],["B212:1715","actual_input"],["B212:1724","actual_input"],["B212:1733","actual_input"],["B212:1742","actual_input"],["B212:1751","actual_input"],["B212:1760","actual_input"]]
  "190": [["A212:1652","actual_input"],["B212:1664","actual_input"]]
  "191": [["AD211:272-283","actual_input"],["C282:490-526","actual_input"],["D212:1-505","actual_input"],["E212:1-1177","actual_input"],["I211:196-339","actual_input"]]
  "194": [["CONV:6","actual_input"]]
  "196": [["PRO:69","actual_input"]]
  "200": [["PRO:15-21","actual_input"]]
  "201": [["C282:515-524","actual_input"],["PRO:23-33","actual_input"]]
  "202": [["C282:528","actual_input"],["PRO:34-44","actual_input"]]
  "203": [["OPT:16-23","actual_input"],["PRO:46-49","actual_input"]]
  "204": [["PRO:51-53","actual_input"]]
  "205": [["PRO:55-65","actual_input"]]
  "206": [["PRO:67-69","actual_input"],["PRO:69","actual_input"]]
  "207": [["C282:498-511","actual_input"],["PRO:71-76","actual_input"]]
  "208": [["PRO:78-91","actual_input"]]
  "209": [["PRO:93-97","actual_input"]]
  "210": [["PRO:99-105","actual_input"]]
  "211": [["PRO:107-113","actual_input"]]
  "212": [["PRO:115-117","actual_input"],["WO:593-610","actual_input"]]
  "216": [["PRO:79","actual_input"]]
  "217": [["PRO:80","actual_input"]]
  "218": [["PRO:81","actual_input"]]
  "219": [["PRO:82","actual_input"]]
  "220": [["PRO:83","actual_input"]]
  "221": [["PRO:84","actual_input"]]
  "222": [["PRO:85","actual_input"]]
  "223": [["PRO:86","actual_input"]]
  "224": [["PRO:87","actual_input"]]
  "225": [["PRO:88","actual_input"]]
  "226": [["PRO:89","actual_input"]]
  "227": [["PRO:90","actual_input"]]
  "228": [["PRO:91","actual_input"]]
  "230": [["C282:530-538","actual_input"],["K211:103-106","actual_input"]]
---

# 第 212 批　块设备 inode 的创建、设备号与查找

inode 分配成功先进入超级块链，随后三个设备号字段按序登记。双路各复核 7 个构造和登记步骤、8 个查找、3 个独立对照。四项旧文补正各待独审。作者冻结账为 79/4/62。

## 六件
| 文件 | 内容 | 字节 | LF | SHA-256 短12 |
|---|---|---:|---:|---|
| [MANIFEST.md](MANIFEST.md) | 交付、出处、授权和自检 | 44494 | 230 | 摘要见冻结回单 |
| [kernel-block-device-inode-lookup.md](kernel-block-device-inode-lookup.md) | 对象、链序与返回 | 46177 | 210 | 6831bb68918e |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 有序字段动作、快照和 80 个 YAML 格 | 251217 | 1736 | e22fcbfaadee |
| [kernel-block-device-inode-lookup-paths.dot](kernel-block-device-inode-lookup-paths.dot) | 链结关系、10 条实边及其 80 个属性 | 257588 | 1769 | 23899779a0c6 |
| [deferred-findings.yaml](deferred-findings.yaml) | 逐 ID 历史、未结和观察门 | 789007 | 505 | 94b0e5417ead |
| [evidence.md](evidence.md) | 引文、旧窗、双图取样与补正 | 1132145 | 1177 | 6414c5c740c7 |

## 实际启动与授权
first_G00: {"at":"2026-12-19T18:49:04+08:00","refs_short12":{"lead":"435d601a7cec","exec":"65bdd0f9361d","time":"a039d9803ade","master":"265f8a5a04cd"},"markers_unique":534,"markers_absent":964,"empty":true,"lock_free":true,"prs":{"16":{"pages":{"issue-comments":[49,0],"inline-comments":[0],"reviews":[1,0]},"counts":{"issue-comments":49,"inline-comments":0,"reviews":1},"fourfield_fingerprint":"87d5f78f3d7c9ee4","body_fingerprint":"3c8e3dd980873053"},"17":{"pages":{"issue-comments":[100,100,100,100,25,0],"inline-comments":[0],"reviews":[30,0]},"counts":{"issue-comments":425,"inline-comments":0,"reviews":30},"fourfield_fingerprint":"ee265fac22d9184d","body_fingerprint":"e242a2cbaab799f2"}}}
published_predecessor: {"commit_short12":"435d601a7cec","parent_short12":"5e5f8bf45a27","prior_release_readback":"2026-12-19T18:48:07+08:00","prior_object_readback":"2026-12-19T18:47:38+08:00","refs_short12":{"lead":"435d601a7cec","exec":"65bdd0f9361d","time":"a039d9803ade","master":"265f8a5a04cd"},"non_tree_counts":{"lead":2025,"exec":2596,"time":1107,"master":1256,"old_target":2022},"fixed_active_API_bytes_equal":true,"three_frozen_inputs":[{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVTMPFS-MOUNT-CONTEXT-211-review.md","commit_short12":"435d601a7cec","identity":"FIXED_GIT_OBJECT","git_blob_short12":"e4ba0b1ba871","physical_lines":447,"bytes":62364,"LF":447,"sha256_short12":"830506b93c13"},{"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-devtmpfs-mount-context211-reviewed-block-device-inode-lookup212.md","commit_short12":"435d601a7cec","identity":"FIXED_GIT_OBJECT","git_blob_short12":"14c6faea706e","physical_lines":178,"bytes":11422,"LF":178,"sha256_short12":"6b04d3b0cdea"},{"path":"agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md","commit_short12":"435d601a7cec","identity":"FIXED_GIT_OBJECT","git_blob_short12":"83f0730afa2f","physical_lines":557,"bytes":94862,"LF":557,"sha256_short12":"50c5ac27e4a7"}],"reads":["C282:1-557","AD211:1-447","K211:1-178","PUBOBJ:1-36","PUB211:1-219","REL212:1-47","NAV212:1-47"],"release_comment":"https://github.com/08822407d/MyOS2/pull/17#issuecomment-7865635000","nav_comment":"https://github.com/08822407d/MyOS2/pull/16#issuecomment-7865636496"}
rule_book: {"entries":28,"project_rules":16,"native_groups":13,"MA":"1.1-r10.359 共用十五条全文及配套","Mne":"任务局部接收与命名范围","last_line":572,"own_readback_sha256":"d6bddc3b357f"}
owner_and_authorization: {"owner_turn":"01a28dbb-f36d-7af1-837b-1b74b87df415","cadence_turn":"01a277b3-3e3d-7212-8fe0-8889d75dea13","window":"211–215","current_window":"1/5","coordinator_X16":11,"handover":"11/20","publisher":"MYOS2-A-X16","visibility":"gpt-6.2-sol / max","backend":"UNATTESTED","author_role":"阶段 2 席，订阅内静态分析。"}
write_retry_log: {"logical_operation":"本席冻结候选及本机交回","attempt":0,"error_kind":"not_needed","remote_head_before_retry":null,"remote_effect_observed":null,"delay_or_intervening_work":null,"retry_action":"NOT_NEEDED","final_readback":"PENDING_POST_PUBLICATION"}
branch_ref_and_objects: {"time":{"ref":"refs/remotes/origin/time","commit_short12":"a039d9803ade","object_kind":"commit","tree_short12":"fa8d26ffa2cf","windows":[{"ref":"OPT:41","bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"},{"ref":"PAN:79","bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"}],"quotes":["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\","\tthis_cpu = smp_processor_id();"]},"direct_master":{"ref":"refs/remotes/origin/master","commit_short12":"265f8a5a04cd","object_kind":"commit","tree_short12":"6573fbc8756d","windows":[{"ref":"DOPT:41","bytes":42,"LF":1,"sha256_short12":"cbbe2a0a6613"},{"ref":"DPAN:79","bytes":32,"LF":1,"sha256_short12":"fbc05cdd7f27"}],"quotes":["\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\","\tthis_cpu = smp_processor_id();"]},"historical_master":{"ref":"refs/heads/master","commit_short12":"e8e60cd19540","object_kind":"commit","tree_short12":"80e16693f6cf","windows":[{"ref":"HOPT:40","bytes":29,"LF":1,"sha256_short12":"c507a180ec1d"},{"ref":"HPAN:79","bytes":36,"LF":1,"sha256_short12":"274d8814828a"}],"quotes":["\t-m64 -mcmodel=large -fPIE \\","\tthis_cpu = raw_smp_processor_id();"]}}

## 两路实读汇总
A212_totals: {"origins":{"group_totals":{"ref":"A212:1652","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"graph_totals":{"ref":"A212:1653","bytes":3188,"LF":1,"sha256_short12":"1a28edaff657"},"edges":{"E1":"A212:1655","E2":"A212:1655","E3":"A212:1655","E4":"A212:1655","E5":"A212:1655","E6":"A212:1655","E7":"A212:1655","E8":"A212:1655","E9":"A212:1655","E10":"A212:1655"}},"W":[80,53,27,85],"sample":[30,19,11,32],"terminal":{"RETURN_NULL":3,"RETURN_BDEV":5}}
A212_S_scope: {"group_totals":{"ref":"A212:1652","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"actual":{"cases":7,"event_rows":314,"active":314,"by_kind":{"argument":27,"call":46,"member_read":36,"local_write":26,"test":48,"return":53,"memory_write":3,"conversion":15,"member_write":60},"unevaluated_tests":0,"calls":{"BDEV_I":3,"INIT_LIST_S":3,"I_BDEV":3,"__list_add_between":3,"__list_add_valid":3,"alloc_inode":4,"bdev_alloc_inode":4,"inode_init_always":3,"inode_sb_list_add":3,"kmem_cache_alloc":4,"list_add_to_prev":3,"list_header_add_to_tail":3,"memset":3,"new_inode":4},"nested_returns":46,"top_returns":7,"equal_member_writes":8,"observed_entities":0,"anchor_tests":0,"number_tests":0,"super_tests":0,"typed_top_results":[["blk_dev_s *","NULL"],["blk_dev_s *","A0"],["void","VOID"],["blk_dev_s *","A1"],["void","VOID"],["blk_dev_s *","A2"],["void","VOID"]]},"consulted_cases":[{"ref":"A212:909-937","bytes":4318,"LF":29,"sha256_short12":"848bb8183c1b"},{"ref":"A212:938-1027","bytes":13759,"LF":90,"sha256_short12":"ac80d9d594ce"},{"ref":"A212:1028-1039","bytes":1364,"LF":12,"sha256_short12":"ec3e80c92c7f"},{"ref":"A212:1040-1129","bytes":13760,"LF":90,"sha256_short12":"2228dcf16807"},{"ref":"A212:1130-1141","bytes":1364,"LF":12,"sha256_short12":"52a4e846be26"},{"ref":"A212:1142-1231","bytes":13759,"LF":90,"sha256_short12":"84a58f21bae3"},{"ref":"A212:1232-1243","bytes":1364,"LF":12,"sha256_short12":"1faaebc57c71"}]}
A212_W_scope: {"group_totals":{"ref":"A212:1652","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"actual":{"cases":8,"event_rows":337,"active":314,"by_kind":{"argument":32,"conversion":43,"call":26,"local_write":62,"member_read":52,"test":65,"return":34},"unevaluated_tests":23,"calls":{"BDEV_I":5,"find_inode_fast":8,"ilookup":8,"iput":5},"nested_returns":26,"top_returns":8,"equal_member_writes":0,"observed_entities":22,"anchor_tests":25,"number_tests":22,"super_tests":5,"typed_top_results":[["blk_dev_s *","NULL"],["blk_dev_s *","A0"],["blk_dev_s *","A0"],["blk_dev_s *","A1"],["blk_dev_s *","NULL"],["blk_dev_s *","A1"],["blk_dev_s *","NULL"],["blk_dev_s *","A2"]]},"consulted_cases":[{"ref":"A212:1245-1275","bytes":5739,"LF":31,"sha256_short12":"3ad33fa0b20f"},{"ref":"A212:1276-1316","bytes":7432,"LF":41,"sha256_short12":"990e4044346a"},{"ref":"A212:1317-1357","bytes":7432,"LF":41,"sha256_short12":"1963458c8797"},{"ref":"A212:1358-1405","bytes":9049,"LF":48,"sha256_short12":"0416e773ffcc"},{"ref":"A212:1406-1450","bytes":8972,"LF":45,"sha256_short12":"e084921dbaf0"},{"ref":"A212:1451-1498","bytes":9049,"LF":48,"sha256_short12":"2fb3f134c308"},{"ref":"A212:1499-1550","bytes":10572,"LF":52,"sha256_short12":"694cd2ba068b"},{"ref":"A212:1551-1605","bytes":10667,"LF":55,"sha256_short12":"375a53125f47"}]}
A212_C_scope: {"group_totals":{"ref":"A212:1652","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"actual":{"cases":3,"event_rows":36,"active":34,"by_kind":{"argument":4,"call":4,"local_write":8,"member_read":4,"conversion":4,"test":4,"return":6},"unevaluated_tests":2,"calls":{"BDEV_I":1,"I_BDEV":1,"find_inode_fast":2},"nested_returns":3,"top_returns":3,"equal_member_writes":0,"observed_entities":1,"anchor_tests":2,"number_tests":1,"super_tests":1,"typed_top_results":[["inode_s *","NULL"],["inode_s *","Ix"],["blk_dev_s *","A1"]]},"consulted_cases":[{"ref":"A212:1607-1623","bytes":2836,"LF":17,"sha256_short12":"0b3f6bf9a2ec"},{"ref":"A212:1624-1642","bytes":3364,"LF":19,"sha256_short12":"85c9bf593ba1"},{"ref":"A212:1643-1651","bytes":1005,"LF":9,"sha256_short12":"9f1c361c150e"}]}
B212_totals: {"origins":{"group_totals":{"ref":"B212:1664","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"graph_totals":{"ref":"B212:1665","bytes":3188,"LF":1,"sha256_short12":"1a28edaff657"},"edges":{"E1":"B212:1679","E2":"B212:1688","E3":"B212:1697","E4":"B212:1706","E5":"B212:1715","E6":"B212:1724","E7":"B212:1733","E8":"B212:1742","E9":"B212:1751","E10":"B212:1760"}},"W":[80,53,27,85],"sample":[30,19,11,32],"terminal":{"RETURN_NULL":3,"RETURN_BDEV":5}}
B212_S_scope: {"group_totals":{"ref":"B212:1664","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"actual":{"cases":7,"event_rows":314,"active":314,"by_kind":{"argument":27,"call":46,"member_read":36,"local_write":26,"test":48,"return":53,"memory_write":3,"conversion":15,"member_write":60},"unevaluated_tests":0,"calls":{"BDEV_I":3,"INIT_LIST_S":3,"I_BDEV":3,"__list_add_between":3,"__list_add_valid":3,"alloc_inode":4,"bdev_alloc_inode":4,"inode_init_always":3,"inode_sb_list_add":3,"kmem_cache_alloc":4,"list_add_to_prev":3,"list_header_add_to_tail":3,"memset":3,"new_inode":4},"nested_returns":46,"top_returns":7,"equal_member_writes":8,"observed_entities":0,"anchor_tests":0,"number_tests":0,"super_tests":0,"typed_top_results":[["blk_dev_s *","NULL"],["blk_dev_s *","A0"],["void","VOID"],["blk_dev_s *","A1"],["void","VOID"],["blk_dev_s *","A2"],["void","VOID"]]},"consulted_cases":[{"ref":"B212:921-949","bytes":4318,"LF":29,"sha256_short12":"848bb8183c1b"},{"ref":"B212:950-1039","bytes":13759,"LF":90,"sha256_short12":"ac80d9d594ce"},{"ref":"B212:1040-1051","bytes":1364,"LF":12,"sha256_short12":"ec3e80c92c7f"},{"ref":"B212:1052-1141","bytes":13760,"LF":90,"sha256_short12":"2228dcf16807"},{"ref":"B212:1142-1153","bytes":1364,"LF":12,"sha256_short12":"52a4e846be26"},{"ref":"B212:1154-1243","bytes":13759,"LF":90,"sha256_short12":"84a58f21bae3"},{"ref":"B212:1244-1255","bytes":1364,"LF":12,"sha256_short12":"1faaebc57c71"}]}
B212_W_scope: {"group_totals":{"ref":"B212:1664","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"actual":{"cases":8,"event_rows":337,"active":314,"by_kind":{"argument":32,"conversion":43,"call":26,"local_write":62,"member_read":52,"test":65,"return":34},"unevaluated_tests":23,"calls":{"BDEV_I":5,"find_inode_fast":8,"ilookup":8,"iput":5},"nested_returns":26,"top_returns":8,"equal_member_writes":0,"observed_entities":22,"anchor_tests":25,"number_tests":22,"super_tests":5,"typed_top_results":[["blk_dev_s *","NULL"],["blk_dev_s *","A0"],["blk_dev_s *","A0"],["blk_dev_s *","A1"],["blk_dev_s *","NULL"],["blk_dev_s *","A1"],["blk_dev_s *","NULL"],["blk_dev_s *","A2"]]},"consulted_cases":[{"ref":"B212:1257-1287","bytes":5739,"LF":31,"sha256_short12":"3ad33fa0b20f"},{"ref":"B212:1288-1328","bytes":7432,"LF":41,"sha256_short12":"990e4044346a"},{"ref":"B212:1329-1369","bytes":7432,"LF":41,"sha256_short12":"1963458c8797"},{"ref":"B212:1370-1417","bytes":9049,"LF":48,"sha256_short12":"0416e773ffcc"},{"ref":"B212:1418-1462","bytes":8972,"LF":45,"sha256_short12":"e084921dbaf0"},{"ref":"B212:1463-1510","bytes":9049,"LF":48,"sha256_short12":"2fb3f134c308"},{"ref":"B212:1511-1562","bytes":10572,"LF":52,"sha256_short12":"694cd2ba068b"},{"ref":"B212:1563-1617","bytes":10667,"LF":55,"sha256_short12":"375a53125f47"}]}
B212_C_scope: {"group_totals":{"ref":"B212:1664","bytes":1786,"LF":1,"sha256_short12":"623932e0c766"},"actual":{"cases":3,"event_rows":36,"active":34,"by_kind":{"argument":4,"call":4,"local_write":8,"member_read":4,"conversion":4,"test":4,"return":6},"unevaluated_tests":2,"calls":{"BDEV_I":1,"I_BDEV":1,"find_inode_fast":2},"nested_returns":3,"top_returns":3,"equal_member_writes":0,"observed_entities":1,"anchor_tests":2,"number_tests":1,"super_tests":1,"typed_top_results":[["inode_s *","NULL"],["inode_s *","Ix"],["blk_dev_s *","A1"]]},"consulted_cases":[{"ref":"B212:1619-1635","bytes":2836,"LF":17,"sha256_short12":"0b3f6bf9a2ec"},{"ref":"B212:1636-1654","bytes":3364,"LF":19,"sha256_short12":"85c9bf593ba1"},{"ref":"B212:1655-1663","bytes":1005,"LF":9,"sha256_short12":"9f1c361c150e"}]}

| 推演 | 全图格/正/零/穿越 | W01/W04/W07 样本 | 返回设备 / NULL |
|---|---:|---:|---:|
| A212 | 80/53/27/85 | 30/19/11/32 | 5 / 3 |
| B212 | 80/53/27/85 | 30/19/11/32 | 5 / 3 |

S 的 7 个顶层返回包括四个块设备指针型返回及三个 void 末尾。W 的 8 个顶层返回为 5 个成员指针和 3 个空指针，三个 C 对照单列。
210、211 各六窗列入旧件回读。R210-03、R211-01、R211-02、R211-03 维持待独审。211 作者冻结 77/3/61，独审后 79/4/61。212 作者冻结增加 U212-01，独立签闭仍待后续。

## 协议与文本闸门
2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

P7 原句。读不到输入、找不到证据、拿不到出处——写成 open_questions 或直接停止报告。**编造一条＝整份产出作废**。 [PRO L69](https://github.com/08822407d/MyOS2/blob/5e5f8bf45a27/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L69)

| 协议 | 本批证据 |
|---|---|
| P1 | 逐件查公开禁串、私人绝对路径和密钥样式。 |
| P2 | 六个定义体原窗的原字节、TAB 与端点均回读。 |
| P3 | 本人原生读、Git 固定对象和首次真实 G00。三处分支按 ref 和对象定位。 |
| P4 | 输入限定普通夹具。条件、未触达和注释各按出处。 |
| P5 | 技术证据均由固定仓库或本轮授权与核收记录给出。 |
| P6 | 六件总计 6/6/0，旧十二窗另账。 |
| P7 | 缺件与结论据实留开放状态。 |
| P8 | 候选六新增，历史原件按原指纹消费。 |
| P9 | 下表列逐项文本自检。完整本地 P9 为 NOT_RUN。 |
| P10 | 分析与数据件，代码与改动块条款不适用。 |
| P11 | 固定源码及逐件原证，按原归属使用历史。 |
| P12 | 正常六文件交付，候选发表由单一协调者办理。 |
| P13 | 署名、真实 UUID、可见型号/档位留据，后台认证 UNATTESTED。用量按主线实录。 |

| P9 | 文本自检 | 对应内容 |
|---|---|---|
| 1 | PASS_TEXT | P1 六件逐个扫各模式 |
| 2 | PASS_TEXT | P2 六个标签紧邻逐字围栏、在定义体内 |
| 3 | PASS_TEXT | 每件源版本、物理窗及路径回读 |
| 4 | PASS_TEXT | 行端点与含行尾摘要逐项复算 |
| 5 | PASS_TEXT | P6 六标签、六原引、零降级；模型与图重算 |
| 6 | N/A_NO_EXTERNAL | 固定仓库与本轮控制证据 |
| 7 | PASS_BOUNDED | 完整 ref、commit、树和配对原行 |
| 8 | PASS_TEXT | CONV L6 原句、mixed 及读取通道 |
| 9 | N/A_NO_CODE_DELIVERY | 活跃符号同固定分析窗回开 |
| 10 | N/A_NO_PATCH | 分析六件 |
| 11 | PASS_TEXT | 阶段 2 及完整本地 P9 和运行状态 |
| 12 | N/A_NO_DEGRADED_DELIVERY | 正常提交六件 |
| 13 | PASS_TEXT | Q1 至 Q6 独立回切 |

完整本地 P9、项目程序、项目脚本、预处理、编译链接、Graphviz、QEMU、实机和真实 I/O 均为 NOT_RUN。候选提交主线后，在发表通知下一轮取作者 G04。
