---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215"
batch: 215
record_type: "author_manifest"
evidence_class: "阶段 2 固定源码、普通有界对象、历史冻结及具名裁定"
produced_by: "gpt-6.2-sol"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-75"
author_task_id: "01a28e9e-51c4-7ad3-951b-80f1fa028263"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
published_by_expected: "MYOS2-A-X16"
subscription: "existing"
date: "2026-12-19"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade"
source_pin_short12: "a039d9803ade"
lead_release_short12: "37b5348b63c1"
exec_parent_short12: "ab5082b86f47"
status: "AUTHOR_FROZEN_PENDING_PUBLICATION"
mainline_acceptance: "PENDING"
actual_G04: "PENDING_POST_PUBLICATION"
phase: 2
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["R211-02、R214-01、R214-02 的候选补正等独立审查。","MyOS2:215:U215-01 需另授同一构建、配置和实例的定点观察与可信记录。"]
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
read_channel: "本机固定 Git commits、实际发表的活动/固定 Contents 与其独立 raw、Blob API 留存、角色原笔"
self_check: {"verified_claims":6,"quotes_reconfirmed":6,"downgraded_to_inferred":0}
actual_initial_G00: "PASS"
initial_G00_at: "2026-12-19T22:05:36+08:00"
task_received: true
write_retry_log: {"logical_operation":"作者私有冻结","attempt":0,"error_kind":"not_needed","remote_head_before_retry":null,"remote_effect_observed":false,"delay_or_intervening_work":null,"retry_action":"not_needed","final_readback":"待实际发表，由本席另轮执行 G04"}
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot","agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md","agent-workspace/conventions.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-hlist-membership214-reviewed-block-capacity-views215.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","snapshots/window-211-215/round-215/dispatches/author.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md","snapshots/window-211-215/round-215/author-g00/verified.json","snapshots/window-211-215/round-214/reviewer-notes/original.md","snapshots/window-211-215/round-214/after-lead/objects/verified.json","snapshots/window-211-215/round-214/after-lead/verified.json","snapshots/window-211-215/owner-resume.bound.json","snapshots/window-211-215/round-215/package.json","agent-workspace/tasks/00-gpt-task-protocol-v2.md","snapshots/window-211-215/work-215/author/read-ledger.json","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md"]
source_index_note: "键对应本件实际物理行。源窗数组依次为字节、LF、含末 LF 的 SHA-256 短 12。来源数组依次为源窗、用途编号、可选字段。独审内嵌源行按实际偏移换算。"
source_versions:
  "A": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"e4e68921edce","bytes":198386,"LF":997,"sha256_short12":"ebb26c94906d","kind":"same_author_frozen_bytes"}
  "AD214": {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md","version":"37b5348b63c1","git_blob_of_bytes_short12":"31535ef4d036","bytes":50279,"LF":430,"sha256_short12":"1048e946d243","kind":"fixed_git_blob"}
  "B": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"4df985434574","bytes":205773,"LF":966,"sha256_short12":"563ce91fd1d7","kind":"same_author_frozen_bytes"}
  "C285": {"path":"agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md","version":"37b5348b63c1","git_blob_of_bytes_short12":"88b176c2957b","bytes":70049,"LF":1040,"sha256_short12":"cdad2bb81e0c","kind":"fixed_git_blob"}
  "CONV": {"path":"agent-workspace/conventions.md","version":"00e629e46a3a","git_blob_of_bytes_short12":"ca21465d1319","bytes":6041,"LF":63,"sha256_short12":"78cf52c177ed","kind":"fixed_git_blob"}
  "CP214": {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-hlist-membership214-reviewed-block-capacity-views215.md","version":"37b5348b63c1","git_blob_of_bytes_short12":"6c9f1e52c3ae","bytes":11292,"LF":182,"sha256_short12":"62423f1072f0","kind":"fixed_git_blob"}
  "D": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"a7db623e07f0","bytes":1721828,"LF":4930,"sha256_short12":"57a495c5ff25","kind":"same_author_frozen_bytes"}
  "DOPT": {"path":"mykernel/scripts/options_flags.cmake","version":"265f8a5a04cd","git_blob_of_bytes_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f","kind":"fixed_git_blob"}
  "DPAN": {"path":"mykernel/debug/panic.c","version":"265f8a5a04cd","git_blob_of_bytes_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836","kind":"fixed_git_blob"}
  "DSPA": {"path":"snapshots/window-211-215/round-215/dispatches/author.json","version":"留存原件","git_blob_of_bytes_short12":"3f682ec1266a","bytes":647,"LF":17,"sha256_short12":"863081c0579f","kind":"retained_bytes"}
  "E": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"ae77a65ab32c","bytes":1188993,"LF":4772,"sha256_short12":"4c47b32963b6","kind":"same_author_frozen_bytes"}
  "G00": {"path":"snapshots/window-211-215/round-215/author-g00/verified.json","version":"留存原件","git_blob_of_bytes_short12":"cd1c9446207a","bytes":4529,"LF":234,"sha256_short12":"956dc33b41fb","kind":"retained_bytes"}
  "HOPT": {"path":"mykernel/scripts/options_flags.cmake","version":"e8e60cd19540","git_blob_of_bytes_short12":"69f129d529fe","bytes":2546,"LF":78,"sha256_short12":"fb42dce04a4a","kind":"fixed_git_blob"}
  "HPAN": {"path":"mykernel/debug/panic.c","version":"e8e60cd19540","git_blob_of_bytes_short12":"a66882bf491d","bytes":6476,"LF":213,"sha256_short12":"45f2862ffa29","kind":"fixed_git_blob"}
  "I214": {"path":"snapshots/window-211-215/round-214/reviewer-notes/original.md","version":"留存原件","git_blob_of_bytes_short12":"9e2f771842d1","bytes":46221,"LF":339,"sha256_short12":"d3e6b8bd40ba","kind":"retained_bytes","published_sha256_short12":"1048e946d243","published_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md","published_version":"37b5348b63c1","published_line_offset":91}
  "LO214": {"path":"snapshots/window-211-215/round-214/after-lead/objects/verified.json","version":"留存原件","git_blob_of_bytes_short12":"244e4b1885ef","bytes":1091,"LF":36,"sha256_short12":"6541396f0d48","kind":"retained_bytes"}
  "LR214": {"path":"snapshots/window-211-215/round-214/after-lead/verified.json","version":"留存原件","git_blob_of_bytes_short12":"d7c2c43d9ab7","bytes":4240,"LF":228,"sha256_short12":"82647bdfa6d7","kind":"retained_bytes"}
  "OPT": {"path":"mykernel/scripts/options_flags.cmake","version":"a039d9803ade","git_blob_of_bytes_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f","kind":"fixed_git_blob"}
  "OWNER": {"path":"snapshots/window-211-215/owner-resume.bound.json","version":"留存原件","git_blob_of_bytes_short12":"6451ea063441","bytes":1723,"LF":42,"sha256_short12":"7395856a83dd","kind":"retained_bytes"}
  "PAN": {"path":"mykernel/debug/panic.c","version":"a039d9803ade","git_blob_of_bytes_short12":"2e9d5b195559","bytes":6472,"LF":213,"sha256_short12":"08104a5fa836","kind":"fixed_git_blob"}
  "PKG": {"path":"snapshots/window-211-215/round-215/package.json","version":"留存原件","git_blob_of_bytes_short12":"f8fe3849c1a6","bytes":476,"LF":14,"sha256_short12":"ff8ee30b6703","kind":"retained_bytes"}
  "PRO": {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","version":"00e629e46a3a","git_blob_of_bytes_short12":"ebb0e304cf48","bytes":10239,"LF":117,"sha256_short12":"3a38f239f4a8","kind":"fixed_git_blob"}
  "RDL": {"path":"snapshots/window-211-215/work-215/author/read-ledger.json","version":"留存原件","git_blob_of_bytes_short12":"a32c10d4c996","bytes":19459,"LF":699,"sha256_short12":"c14139c4bdce","kind":"retained_bytes"}
  "T": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"d4b45de10e8d","bytes":28977,"LF":363,"sha256_short12":"626905dab866","kind":"same_author_frozen_bytes"}
  "WO": {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","version":"00e629e46a3a","git_blob_of_bytes_short12":"ddc6117ded77","bytes":90690,"LF":610,"sha256_short12":"199d80aca4e3","kind":"fixed_git_blob"}
source_ranges:
  "A:1-997": [198386,997,"ebb26c94906d"]
  "A:995": [206,1,"831393723db7"]
  "A:997": [749,1,"55124526a8e1"]
  "AD214:82-92": [801,11,"c848240a6712"]
  "B:1-966": [205773,966,"563ce91fd1d7"]
  "B:963": [210,1,"64b783221b2a"]
  "B:965": [753,1,"404dfac63619"]
  "C285:1010": [973,1,"43968db84c36"]
  "C285:1021-1027": [2193,7,"b02e085f2dc0"]
  "C285:1021-1039": [3879,19,"52822390781b"]
  "C285:763": [301,1,"f6548ee0cd7f"]
  "C285:765-782": [4528,18,"f55e886083e0"]
  "C285:782": [579,1,"b8478feb3824"]
  "C285:989": [92,1,"92fb92e3c7cc"]
  "C285:991-1004": [2711,14,"8ec326dde8f8"]
  "C285:993-1027": [8794,35,"9db7fc8ca28a"]
  "CONV:6": [196,1,"35a326e1d050"]
  "CP214:83-106": [2020,24,"aad8ef523c47"]
  "D:1-4930": [1721828,4930,"57a495c5ff25"]
  "D:4677": [37,1,"f3ad1606d408"]
  "DOPT:41": [42,1,"cbbe2a0a6613"]
  "DPAN:79": [32,1,"fbc05cdd7f27"]
  "DSPA:2-16": [643,15,"faff724ad496"]
  "E:1-4772": [1188993,4772,"4c47b32963b6"]
  "G00:2-70": [1635,69,"93814807454b"]
  "G00:218-234": [500,17,"decb592b3222"]
  "HOPT:40": [29,1,"c507a180ec1d"]
  "HPAN:79": [36,1,"274d8814828a"]
  "I214:171-173": [3555,3,"961304c11c95"]
  "I214:175-181": [1967,7,"de1fbc6c5842"]
  "I214:339": [152,1,"831b27e90909"]
  "LO214:2-36": [1089,35,"ce01e2523b73"]
  "LR214:2": [37,1,"9c6bea2a747b"]
  "OPT:41": [42,1,"cbbe2a0a6613"]
  "OWNER:2-9": [426,8,"db42307b8864"]
  "PAN:79": [32,1,"fbc05cdd7f27"]
  "PKG:2-12": [376,11,"44b5135c52df"]
  "PRO:1-117": [10239,117,"3a38f239f4a8"]
  "PRO:83-97": [1730,15,"5fe8ea13365f"]
  "RDL:1-699": [19459,699,"c14139c4bdce"]
  "T:1-363": [28977,363,"626905dab866"]
  "WO:598-610": [3832,13,"50561e560ffe"]
source_uses: {"1":"范围与实际旧裁定","2":"作者冻结分母","3":"授权、派单及实际发表","4":"本人读取与首 G00 回执","5":"各分支实际原行、Blob 与提交身份","6":"开工自检原句完整复制","7":"规定六件与索引职责","8":"该文件实际已冻结的精确字节","9":"本图冻结分母","10":"真实对照层级","11":"对应协议条款与本批交付","12":"P9 静态子项","13":"阶段约束、回读和本窗停点"}
consumption_index:
  "summary": {"本件行":[159,160],"来源":[["C285:763",1],["C285:989",1],["I214:175-181",1],["I214:171-173",1],["D:4677",2]]}
  "authority": {"本件行":[163,164],"来源":[["WO:598-610",3],["OWNER:2-9",3],["DSPA:2-16",3],["C285:765-782",3],["AD214:82-92",3],["CP214:83-106",3],["I214:339",3],["LR214:2",3],["LO214:2-36",3]]}
  "reading_G00": {"本件行":[165,166],"来源":[["RDL:1-699",4],["G00:2-70",4],["G00:218-234",4],["PKG:2-12",4],["C285:1021-1027",4]]}
  "canaries": {"本件行":[169,184],"来源":[["OPT:41",5],["PAN:79",5],["DOPT:41",5],["DPAN:79",5],["HOPT:40",5],["HPAN:79",5],["C285:1010",5]]}
  "start_quote": {"本件行":[185,186],"来源":[["CONV:6",6]]}
  "file/M": {"本件行":[192,192],"来源":[["C285:991-1004",7]]}
  "file/T": {"本件行":[193,193],"来源":[["T:1-363",8]]}
  "file/A": {"本件行":[194,194],"来源":[["A:1-997",8]]}
  "file/B": {"本件行":[195,195],"来源":[["B:1-966",8]]}
  "file/D": {"本件行":[196,196],"来源":[["D:1-4930",8]]}
  "file/E": {"本件行":[197,197],"来源":[["E:1-4772",8]]}
  "summary/全图（格/实取格/零格/次数）": {"本件行":[203,203],"来源":[["A:997",9,"totals"],["B:965",9,"totals"]]}
  "summary/样本（格/实取格/零格/次数）": {"本件行":[204,204],"来源":[["A:997",9,"totals"],["B:965",9,"totals"]]}
  "summary/W 准备写（总/同值/异值）": {"本件行":[205,205],"来源":[["A:997",9,"totals"],["B:965",9,"totals"]]}
  "summary/W 登记写（总/同值/异值）": {"本件行":[206,206],"来源":[["A:997",9,"totals"],["B:965",9,"totals"]]}
  "summary/W 查询（普通/错误/跳过）": {"本件行":[207,207],"来源":[["A:997",9,"totals"],["B:965",9,"totals"]]}
  "summary/W 观察（快照/外部观察函数返回）": {"本件行":[208,208],"来源":[["A:997",9,"totals"],["B:965",9,"totals"]]}
  "summary/C01 写（总/同值/异值）": {"本件行":[209,209],"来源":[["A:997",9,"totals"],["B:965",9,"totals"]]}
  "summary/C02（查询/包装返回/登记返回）": {"本件行":[210,210],"来源":[["A:997",9,"totals"],["B:965",9,"totals"],["A:995",10,"C02/returns"],["B:963",10,"C02/returns"]]}
  "P1": {"本件行":[216,216],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P2": {"本件行":[217,217],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P3": {"本件行":[218,218],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P4": {"本件行":[219,219],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P5": {"本件行":[220,220],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P6": {"本件行":[221,221],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P7": {"本件行":[222,222],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P8": {"本件行":[223,223],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P9": {"本件行":[224,224],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P10": {"本件行":[225,225],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P11": {"本件行":[226,226],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P12": {"本件行":[227,227],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P13": {"本件行":[228,228],"来源":[["PRO:1-117",11],["C285:993-1027",11]]}
  "P9/1": {"本件行":[232,232],"来源":[["PRO:83-97",12]]}
  "P9/2": {"本件行":[233,233],"来源":[["PRO:83-97",12]]}
  "P9/3": {"本件行":[234,234],"来源":[["PRO:83-97",12]]}
  "P9/4": {"本件行":[235,235],"来源":[["PRO:83-97",12]]}
  "P9/5": {"本件行":[236,236],"来源":[["PRO:83-97",12]]}
  "P9/6": {"本件行":[237,237],"来源":[["PRO:83-97",12]]}
  "P9/7": {"本件行":[238,238],"来源":[["PRO:83-97",12]]}
  "P9/8": {"本件行":[239,239],"来源":[["PRO:83-97",12]]}
  "P9/9": {"本件行":[240,240],"来源":[["PRO:83-97",12]]}
  "P9/10": {"本件行":[241,241],"来源":[["PRO:83-97",12]]}
  "P9/11": {"本件行":[242,242],"来源":[["PRO:83-97",12]]}
  "P9/12": {"本件行":[243,243],"来源":[["PRO:83-97",12]]}
  "P9/13": {"本件行":[244,244],"来源":[["PRO:83-97",12]]}
  "stage_scope": {"本件行":[245,246],"来源":[["C285:782",13],["C285:1021-1039",13]]}
---

# 第 215 批交付索引

本席已完成块设备容量、字节和 inode 视图，以及登记后缀的静态分析。三个旧文档补正待独审。当前作者冻结台账为 88 项已闭文档、3 项开放文档、65 项技术待证。

## 执行依据与现场

工作令第 30、31 条和 Owner 原轮允许当前窗口。正式 285、214 裁定及检查点同在 37b5348b63c1，均重开固定 Git、活动/固定 Contents 与独立 Blob API。I214 逐字嵌入仅一次，原笔行加 91 为对应公开行。实际派工为 MYOS2-LEAD-002-CODEX-EXEC-75，原生任务 01a28e9e-51c4-7ad3-951b-80f1fa028263，可见 gpt-6.2-sol / max，后台 UNATTESTED。X16 协调并发表。

本人实读 28 项，13 段均经原生输出确认，末项 L572。读账 SHA-256 短 12 为 c14139c4bdce。首次 G00 于上海时间 2026-12-19T22:05:36+08:00 留存，核实两个原 PR 每类分页至空、四 ref、旧状态与空结果目录。PR16/17 普通评论 52/431，正项 572 次唯一，负项 1102 项零命中。作者冻结后待 X16 发表，作者 G04 待随后实际回读。

## 固定分支与自检原句

refs/remotes/origin/time @ a039d9803ade 与 refs/remotes/origin/master @ 265f8a5a04cd 的两处金丝雀 Blob 相同。历史 source-master 工作副本的 refs/heads/master @ e8e60cd19540 两处原行均不同。三个 ref 分别核提交对象。

固定 time 原行

```text
	-m64 -mcmodel=kernel -fno-pie -fno-pic \
	this_cpu = smp_processor_id();
```

历史配对 master 原行

```text
	-m64 -mcmodel=large -fPIE \
	this_cpu = raw_smp_processor_id();
```

2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

## 六件成品

| 文件 | 入口 | 字节 | LF | Blob 短12 | SHA-256 短12 |
|---|---|---:|---:|---|---|
| MANIFEST.md | 本索引、范围与交付状态 | — | — | — | — |
| kernel-block-capacity-views.md | 八案、两对照、三层返回及补正摘要 | 28977 | 363 | d4b45de10e8d | 626905dab866 |
| facts-and-boundaries.yaml | 可解析邻接、事件和有值表 | 198386 | 997 | e4e68921edce | ebb26c94906d |
| kernel-block-capacity-views-paths.dot | 独立对象表、时序及真箭头属性 | 205773 | 966 | 4df985434574 | 563ce91fd1d7 |
| deferred-findings.yaml | 待证逐 ID 与补正机器记录 | 1721828 | 4930 | a7db623e07f0 | 57a495c5ff25 |
| evidence.md | 六个源窗、两份样本及旧原件 | 1188993 | 4772 | ae77a65ab32c | 4c47b32963b6 |

## 本批静态实数

| 计数 | 每图 |
|---|---|
| 全图（格/实取格/零格/次数） | 64 / 36 / 28 / 36 |
| 样本（格/实取格/零格/次数） | 24 / 13 / 11 / 13 |
| W 准备写（总/同值/异值） | 12 / 1 / 11 |
| W 登记写（总/同值/异值） | 24 / 0 / 24 |
| W 查询（普通/错误/跳过） | 4 / 2 / 2 |
| W 观察（快照/外部观察函数返回） | 28 / 252 |
| C01 写（总/同值/异值） | 6 / 0 / 6 |
| C02（查询/包装返回/登记返回） | 1 / -6 / 无 |

## 协议及阶段 2

| 条款 | 本席核查 |
|---|---|
| P1 | 六件最终原字节扫描长十六进制串、私人路径和敏感字段。 |
| P2 | E 中六个定义内短窗按行尾及 TAB 回源。 |
| P3 | 固定 Git、留存 Contents/Raw、Blob API 与三个 ref 的金丝雀身份。 |
| P4 | 结论限定所读固定快照和常规输入。 |
| P5 | 仓内原据与合同夹具。 |
| P6 | 逐件统计 0/0/0/0/0/6，共 6/6/0。 |
| P7 | 三个文档候选待独审，新旧技术待证按各自证据门登记。 |
| P8 | 本批候选六新增，历史成果链接以固定旧件为准。 |
| P9 | 静态机械子集由作者自检。完整本地 P9 NOT_RUN。 |
| P10 | 交付只含文档和文本图。 |
| P11 | 仅固定源及已签历史证据。 |
| P12 | 合同全八案、两对照、三项补正候选。 |
| P13 | 每件带实际作者、UUID、可见档位和未认证后端。 |

| P9 子项 | 有界静态处理 |
|---|---|
| 1 | 长十六进制与私人路径零命中 |
| 2 | 六个定义体引文逐字比 |
| 3 | 固定路径、引用位置逐件开回 |
| 4 | 物理范围检查 |
| 5 | 六标签及计数一致 |
| 6 | 仓内固定来源与夹具推演 |
| 7 | 三路提交对象与金丝雀 |
| 8 | 公约原句与实际通道 |
| 9 | 文档件，不适用代码符号表门 |
| 10 | 文档件，不适用补丁门 |
| 11 | 运行状态按未做明确标示 |
| 12 | 本机文件，降级围栏路径不适用 |
| 13 | 六个强制短窗齐全 |

项目程序或脚本、预处理、编译、链接、Graphviz、VM、实机、QEMU、真实 I/O、安全测试及完整本地 P9 为 NOT_RUN。目前待 X16 实际发表，随后作者本人回读 G04。独审按三项各自条件作裁定。215 裁定和 216 合同发表回读后到 5/5 并暂停。
