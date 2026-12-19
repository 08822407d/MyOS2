---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCI-HEADER-FIELDS-217
batch: 217
packet: 287
record_type: successor_contract
evidence_class: 固定源码、普通有类型值与具名文档裁定
produced_by: MYOS2-LEAD-002-CODEX-DESIGN-217
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-217
design_task_id: 01a28fc0-f28c-7801-91ec-1c60e0709296
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
coordination_and_publication: MYOS2-A-X16
parent_thread: 01a2774a-a608-7312-9911-47c115a34886
subscription: existing_only
date: '2026-12-20'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: d4b4805b5cd6
previous_lead_short12: 10d0cab62e60
adopted_independent_original_sha256_short12: 3a80aea1dbf5
phase: 2
status: frozen_designer_original
execution_status: AWAITING_PUBLICATION_READBACK_AND_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
actual_publication_commit: PENDING_X16_PUBLICATION
actual_G04: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
design_P6: 0/0/0
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/
six:
- MANIFEST.md
- kernel-pci-header-fields.md
- facts-and-boundaries.yaml
- kernel-pci-header-fields-paths.dot
- deferred-findings.yaml
- evidence.md
next_release_inputs:
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md
- agent-workspace/lead/MYOS2-LEAD-002/287-kernel-pci-header-fields-contract.md
inputs_read:
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/device/pci.h
- mykernel/include/uapi/asm-generic/pci_regs.h
- agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- mykernel/lib/list/double_list.h
- snapshots/window-216-220/owner-resume.bound.json
- snapshots/window-216-220/resume-check.json
- snapshots/window-216-220/round-216/dispatches/design.json
- snapshots/window-216-220/roles.md
- snapshots/window-216-220/round-216/package.json
- snapshots/window-216-220/round-216/review-handback.json
- snapshots/window-216-220/round-216/state.json
- snapshots/window-216-220/round-216/author-stop.json
- snapshots/window-216-220/round-216/after-exec/verified.json
- snapshots/window-211-215/round-215/reviewer-notes/original.md
- snapshots/window-216-220/round-216/reviewer-notes/original.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot
open_questions:
- R215-04 在 T 的十二个动作补正消费行区分直接有值来源、导航与交叉核对，补齐相应 D215/E215 和原图实取行登记。
- R216-01 按真实场景修正两图四次 S/C 区间移尾的入口出处，并把 W 表中准备、删除各自绑定到两路实际操作。
- R216-02 逐件补全 U216-01 的 28 份见证、42 个操作摘要的结果字段和逐步载荷省略差集。
- 66 项技术待证继续按各自可信同实例证据与另授观察范围重开。
- 真实装入的 PCI 设置与扩展查询字段归属待同实例证据和另授观察范围。
source_key_format: 各 source_versions 为 path/version/blob/sha256/bytes/LF；source_ranges 的值为含原行尾的字节/LF/SHA-256短12。
source_versions:
  P: {"path":"mykernel/drivers/pci/probe.c","version":"a039d9803ade","blob":"e808a2e9aa98","sha256":"95278ad0ab1f","bytes":8664,"LF":301}
  H: {"path":"mykernel/include/linux/device/pci.h","version":"a039d9803ade","blob":"ea7f708f9879","sha256":"775cc51862f7","bytes":105777,"LF":2815}
  R: {"path":"mykernel/include/uapi/asm-generic/pci_regs.h","version":"a039d9803ade","blob":"c94ea649681d","sha256":"2b63a298f700","bytes":61841,"LF":1136}
  C252: {"path":"agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md","version":"10d0cab62e60","blob":"c52b3fdee126","sha256":"1d1782880b42","bytes":41953,"LF":367}
  C286: {"path":"agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md","version":"10d0cab62e60","blob":"037ada80eae5","sha256":"630dbcf04ae1","bytes":79063,"LF":927}
  AD215: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","version":"10d0cab62e60","blob":"270de851754f","sha256":"6157cb915525","bytes":53787,"LF":493}
  K215: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md","version":"10d0cab62e60","blob":"a7ee67c50520","sha256":"ed97a5967aef","bytes":12111,"LF":191}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","version":"10d0cab62e60","blob":"ddc6117ded77","sha256":"199d80aca4e3","bytes":90690,"LF":610}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","version":"10d0cab62e60","blob":"ebb0e304cf48","sha256":"3a38f239f4a8","bytes":10239,"LF":117}
  CONV: {"path":"agent-workspace/conventions.md","version":"10d0cab62e60","blob":"ca21465d1319","sha256":"78cf52c177ed","bytes":6041,"LF":63}
  RETRY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","version":"10d0cab62e60","blob":"2dd70d822b3b","sha256":"a60f26834a71","bytes":6281,"LF":79}
  OPT: {"path":"mykernel/scripts/options_flags.cmake","version":"a039d9803ade","blob":"6019436417ad","sha256":"67d64e8ae02f","bytes":2658,"LF":84}
  PAN: {"path":"mykernel/debug/panic.c","version":"a039d9803ade","blob":"2e9d5b195559","sha256":"08104a5fa836","bytes":6472,"LF":213}
  DOPT: {"path":"mykernel/scripts/options_flags.cmake","version":"265f8a5a04cd","blob":"6019436417ad","sha256":"67d64e8ae02f","bytes":2658,"LF":84}
  DPAN: {"path":"mykernel/debug/panic.c","version":"265f8a5a04cd","blob":"2e9d5b195559","sha256":"08104a5fa836","bytes":6472,"LF":213}
  HOPT: {"path":"mykernel/scripts/options_flags.cmake","version":"e8e60cd19540","blob":"69f129d529fe","sha256":"fb42dce04a4a","bytes":2546,"LF":78}
  HPAN: {"path":"mykernel/debug/panic.c","version":"e8e60cd19540","blob":"a66882bf491d","sha256":"45f2862ffa29","bytes":6476,"LF":213}
  DL: {"path":"mykernel/lib/list/double_list.h","version":"a039d9803ade","blob":"6e3e1aa8e724","sha256":"b6922e81da76","bytes":19400,"LF":694}
  OWNER: {"path":"snapshots/window-216-220/owner-resume.bound.json","version":"signed-local","blob":"19c701a9dd06","sha256":"6e0f403ec199","bytes":1723,"LF":42}
  RESUME: {"path":"snapshots/window-216-220/resume-check.json","version":"signed-local","blob":"0b2b677d5f6c","sha256":"7dabc7171739","bytes":3346,"LF":77}
  DISP: {"path":"snapshots/window-216-220/round-216/dispatches/design.json","version":"signed-local","blob":"fd2b3e839a67","sha256":"458f3645c140","bytes":549,"LF":16}
  ROLE: {"path":"snapshots/window-216-220/roles.md","version":"signed-local","blob":"661ad187639e","sha256":"ca09e9f30b1e","bytes":6650,"LF":22}
  PKG: {"path":"snapshots/window-216-220/round-216/package.json","version":"signed-local","blob":"0a536e1438b8","sha256":"6ecab2817749","bytes":466,"LF":14}
  REVIEW: {"path":"snapshots/window-216-220/round-216/review-handback.json","version":"signed-local","blob":"a201c3a0e9ef","sha256":"7e0f8b17449a","bytes":1635,"LF":32}
  STATE: {"path":"snapshots/window-216-220/round-216/state.json","version":"signed-local","blob":"7698e1de0dde","sha256":"e7ee8af0d533","bytes":23398,"LF":533}
  STOP: {"path":"snapshots/window-216-220/round-216/author-stop.json","version":"signed-local","blob":"fd82ecaba1b6","sha256":"14de32c80901","bytes":9307,"LF":304}
  XG04: {"path":"snapshots/window-216-220/round-216/after-exec/verified.json","version":"signed-local","blob":"a2760420d5a7","sha256":"0e225b99c11e","bytes":4304,"LF":232}
  I215: {"path":"snapshots/window-211-215/round-215/reviewer-notes/original.md","version":"signed-local","blob":"fded31217f65","sha256":"f32bd6017059","bytes":49396,"LF":399}
  I216: {"path":"snapshots/window-216-220/round-216/reviewer-notes/original.md","version":"signed-local","blob":"9f281ada2bb2","sha256":"3a80aea1dbf5","bytes":38794,"LF":385}
  M216: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/MANIFEST.md","version":"d4b4805b5cd6","blob":"407b34fbdaed","sha256":"8a7977f01cc4","bytes":21611,"LF":109}
  T216: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md","version":"d4b4805b5cd6","blob":"cf6eb2b4a45e","sha256":"4901bda5ab2f","bytes":235626,"LF":1255}
  A216: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml","version":"d4b4805b5cd6","blob":"24deece3c901","sha256":"6deeb30b5ca9","bytes":244657,"LF":1359}
  B216: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot","version":"d4b4805b5cd6","blob":"9ac10766d951","sha256":"b5cca1a6ac82","bytes":264143,"LF":1285}
  D216: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","version":"d4b4805b5cd6","blob":"cbb2c3667c7d","sha256":"72272935a77f","bytes":2152991,"LF":3771}
  E216: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md","version":"d4b4805b5cd6","blob":"e8f51db56b81","sha256":"46f8924dfb15","bytes":1404180,"LF":3269}
  T215: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md","version":"db74f81d30f9","blob":"d4b45de10e8d","sha256":"626905dab866","bytes":28977,"LF":363}
  D215: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","version":"db74f81d30f9","blob":"a7db623e07f0","sha256":"57a495c5ff25","bytes":1721828,"LF":4930}
  E215: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md","version":"db74f81d30f9","blob":"ae77a65ab32c","sha256":"4c47b32963b6","bytes":1188993,"LF":4772}
  A214: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml","version":"ab5082b86f47","blob":"e44205faed70","sha256":"51a2ffb89218","bytes":311366,"LF":1069}
  B214: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot","version":"ab5082b86f47","blob":"ccba3b5f39ae","sha256":"12eb2d156e8f","bytes":322044,"LF":1036}
source_ranges:
  P: {"9-9":"30/1/2f85ca88eefe","23-23":"17/1/bf35e00ba104","26-26":"39/1/4406eaa66c56","40-51":"329/12/6a8582aebd03","53-78":"639/26/7ed0b9323331","80-85":"125/6/386ca9038914","87-98":"323/12/c1135933a813","111-120":"181/10/111e844d92d0","125-126":"77/2/305e06f0ea9e","141-141":"29/1/d55d9b0beb5c","147-150":"108/4/12ab2ca6dfb1","155-156":"79/2/74718165e47a","189-196":"313/8/47d0c4e57ef1","242-257":"672/16/fe5d4c4d6125","260-266":"344/7/6656457b4c2f","269-282":"413/14/3797d8892e0a","288-301":"316/14/b77c7ac519ec","96-97":"74/2/1dc37e3e92a9","89-90":"115/2/07b2288ceccc","77-77":"28/1/e2e26e5fff5c","45-46":"98/2/5657aefabefd","50-50":"32/1/ae53c6eadc6a"}
  H: {"500-500":"26/1/277966a51dee","512-516":"260/5/bcb990270690","536-537":"112/2/a871dc997d77","583-583":"49/1/a7691c7bab03","599-599":"61/1/96667057eacf","915-919":"210/5/00adb22e6a38","1387-1389":"210/3/947177ee16bf","2802-2807":"352/6/d9861cf1d7f6"}
  R: {"29-30":"72/2/8dd67be98239","71-71":"80/1/1d8fb238d7a4","78-82":"192/5/d4cd76db950d","115-116":"72/2/bf0ed0d392b6"}
  C252: {"267-276":"2025/10/f7ad577a708e","293-297":"2422/5/956c1e21be1e"}
  C286: {"718-726":"2702/9/be2da960481c","751-766":"1660/16/fd4c7e13f787","770-770":"1014/1/cccd64e4da04","772-772":"1632/1/dedb58be951f","873-885":"2377/13/dd8f6764ad12"}
  AD215: {"89-95":"443/7/8b8597b3bd2e","232-232":"532/1/9bf230e5d9e9","472-472":"114/1/5247f0203af0","493-493":"152/1/f5d13492ba92"}
  K215: {"116-117":"150/2/96fbcac3bc0c"}
  WO: {"577-610":"6559/34/c6043d57407f"}
  PRO: {"15-34":"1618/20/eeffe085a138","34-47":"1458/14/854f0642b23f","48-77":"2109/30/4f97d17b0042","77-117":"4134/41/7a8b6a30de71"}
  CONV: {"6-6":"196/1/35a326e1d050"}
  RETRY: {"72-75":"411/4/3e7cbd13484f"}
  OPT: {"41-41":"42/1/cbbe2a0a6613"}
  PAN: {"79-79":"32/1/fbc05cdd7f27"}
  DOPT: {"41-41":"42/1/cbbe2a0a6613"}
  DPAN: {"79-79":"32/1/fbc05cdd7f27"}
  HOPT: {"40-40":"29/1/c507a180ec1d"}
  HPAN: {"79-79":"36/1/274d8814828a"}
  DL: {"381-392":"275/12/c61b14b4c269"}
  OWNER: {"1-42":"1723/42/6e0f403ec199"}
  RESUME: {"1-77":"3346/77/7dabc7171739"}
  DISP: {"1-16":"549/16/458f3645c140"}
  ROLE: {"1-20":"6452/20/b846a93527ed"}
  PKG: {"1-14":"466/14/6ecab2817749"}
  REVIEW: {"1-32":"1635/32/7e0f8b17449a"}
  STATE: {"192-200":"352/9/9635b7dd6bfa","504-532":"1467/29/7e20de733094"}
  STOP: {"1-17":"694/17/700ab4f8c87b","285-285":"44/1/864062fe8f8e"}
  XG04: {"1-11":"329/11/4a97d34e846d"}
  I215: {"138-138":"532/1/9bf230e5d9e9","378-378":"114/1/5247f0203af0","399-399":"152/1/f5d13492ba92"}
  I216: {"71-100":"4262/30/a2244a59cce0","148-160":"1009/13/432a911a116e","385-385":"152/1/8ba3fb029ff1","172-172":"756/1/6f7cf3fb52f3","178-184":"2740/7/b3b887606adf","188-188":"929/1/1e7a30c90db5","190-192":"1249/3/52c75190887d","194-219":"1843/26/ffc393a268df","219-381":"16440/163/30fd0336eb30","383-385":"659/3/6bc9675e284e"}
  M216: {"1-1":"4/1/f52d711103d5"}
  T216: {"1-1":"4/1/f52d711103d5","30-31":"39838/2/1d908bfba983","1166-1166":"252/1/51918416c4df","1226-1237":"2226/12/051ef2b9a594","1084-1091":"1480/8/0fe15b00ed15"}
  A216: {"1-1":"40/1/b912f52cb5b5","731-731":"134/1/14f518801e60","1003-1003":"138/1/90718bef2400","1169-1169":"138/1/0a1c3e4ab0bb","1263-1263":"138/1/0a1c3e4ab0bb","136-148":"2409/13/f6642aa7be8d","149-195":"6654/47/06c8fcb2fcc2","206-218":"3110/13/c21b59ae8266","219-272":"8202/54/054290b286e1","283-295":"3110/13/3e355b7abffe","296-377":"11762/82/b1e4250eea98","388-400":"3107/13/cbc7a8c54eb5","401-459":"8365/59/5405bd48a25a","470-482":"3110/13/918cef0ead2f","483-564":"11762/82/f17149af5b09","575-587":"3110/13/d24624a56efd","588-646":"8365/59/516eb1a5b7a6","657-669":"3109/13/8976bdeb7f2f","670-716":"7312/47/ae8172b9de8e","727-739":"2940/13/7d57eadda690","740-779":"6150/40/759e98c98915","780-819":"6074/40/9284b0ee1d16","820-857":"5332/38/5a1f43ce7d9c","858-897":"5998/40/160bebe730a5","898-937":"5922/40/0aea58929c95","938-977":"5848/40/0b4d7a96a9cc","978-986":"1435/9/c5472db38e09","987-994":"1429/8/3c5d387bcf39","999-1011":"3138/13/f29b92f79d60","1013-1062":"7928/50/4642f955edd4","1063-1112":"7928/50/f3a1be4a2d81","1113-1162":"7924/50/048e144cf51c"}
  B216: {"1-1":"3/1/8732775eee77","700-700":"142/1/82f9f7283f36","951-951":"153/1/13e81f0e219c","1106-1106":"157/1/6199fb7a1e59","1193-1193":"157/1/41c62b30a260","204-214":"2499/11/49d5e98aeae1","215-259":"7243/45/e6355aac0216","260-270":"3200/11/0575289c64e6","271-322":"8889/52/45e2072e8e4d","323-333":"3200/11/c76427482e11","334-413":"12841/80/3c7c7188d4da","414-424":"3197/11/62586635dc7b","425-481":"9122/57/8354685af1b0","482-492":"3200/11/1846cb991c29","493-572":"12841/80/1fa783d8d001","573-583":"3200/11/50c4c77361fb","584-640":"9122/57/946024042b16","641-651":"3199/11/8c833250bde6","652-696":"7901/45/9883e0ec1909","697-707":"2994/11/ce072c9ddf71","708-745":"6420/38/36f177110a92","746-783":"6344/38/bf6495a4aff6","784-819":"5586/36/1b46215d2b65","820-857":"6268/38/2241c822f3f2","858-895":"6192/38/3ce74be0375e","896-933":"6118/38/e86bdbce3467","934-940":"1457/7/386ec7b56634","941-947":"1457/7/7b40c9604df2","948-958":"3255/11/ab80b70e3def","959-1006":"8845/48/c6cf36d0b602","1007-1054":"8845/48/51050244e6d3","1055-1102":"8845/48/7a5f60545e35"}
  D216: {"1-1":"40/1/b912f52cb5b5","3766-3771":"613793/6/3974163e9793","3735-3735":"944/1/f5251389869a","3737-3764":"109528/28/24ac40a6313a"}
  E216: {"1-1":"4/1/f52d711103d5","2931-2942":"92529/12/d8ae3f9243c4"}
  T215: {"308-308":"171/1/0ddd437a30ee","362-363":"395/2/9238093090f9"}
  D215: {"4904-4915":"186142/12/9937be0e1bd5"}
  E215: {"4183-4194":"9220/12/10f20d89a343"}
  A214: {"654-654":"4883/1/55d4626a1fa8","656-664":"1582/9/9573f50a80c8","666-666":"4886/1/47533336bfc8","668-676":"1512/9/f6a71b5bb546","678-678":"4901/1/658ca8564a24","680-689":"1719/10/ae386f88bdba","756-756":"4876/1/4e613d99cb91","758-776":"3045/19/75c7f8125443","800-800":"4876/1/b38d531c58f9","802-820":"3045/19/1059652385cb","822-822":"4891/1/fa62bd783009","824-842":"3039/19/609093309087"}
  B214: {"647-647":"4884/1/aa997792393f","648-656":"1636/9/4f9b86745207","657-657":"4887/1/bf57300d5e0b","658-666":"1566/9/6c24dc644de2","667-667":"4902/1/e55b53219117","668-677":"1779/10/ae288221c58a","735-735":"4878/1/ee6dfcfb9675","736-754":"3178/19/ac73b2061fb2","775-775":"4878/1/214b5cd09eb7","776-794":"3178/19/a511f8043003","795-795":"4893/1/68c80d0beceb","796-814":"3172/19/751258375bf5"}
source_uses:
  P: {"§2 配置字段和返回":["9-9","23-23","26-26","40-51","53-78","80-85","87-98","111-120","125-126","141-141","147-150","155-156","189-196","242-257","260-266","269-282","288-301"],"§5 未来 E217 六个定义体窗":["96-97","125-126","89-90","77-77","45-46","50-50"]}
  H: {"§2 成员类型、包装器与返回状态":["500-500","512-516","536-537","583-583","599-599","915-919","1387-1389","2802-2807"]}
  R: {"§2 常量、宽度与偏移":["29-30","71-71","78-82","115-116"]}
  C252: {"§2 已有 182 的边界":["267-276","293-297"]}
  C286: {"§1 原合同与 §3 补正":["718-726","751-766","770-770","772-772","873-885"]}
  AD215: {"§1/3 旧签署与采纳":["89-95","232-232","472-472","493-493"]}
  K215: {"§1/3 历史结论与时点":["116-117"]}
  WO: {"§1 角色与实际发令":["577-610"]}
  PRO: {"§5 十三条及 P2 原题":["15-34","34-47","48-77","77-117"]}
  CONV: {"§5 启动自检原行":["6-6"]}
  RETRY: {"§5 写入回读":["72-75"]}
  OPT: {"§5 配对哨兵":["41-41"]}
  PAN: {"§5 配对哨兵":["79-79"]}
  DOPT: {"§5 配对哨兵":["41-41"]}
  DPAN: {"§5 配对哨兵":["79-79"]}
  HOPT: {"§5 配对哨兵":["40-40"]}
  HPAN: {"§5 配对哨兵":["79-79"]}
  DL: {"§3.2 实现写入":["381-392"]}
  OWNER: {"§1 现行现场决定":["1-42"]}
  RESUME: {"§1 恢复和节拍":["1-77"]}
  DISP: {"§1/5 设计绑定":["1-16"]}
  ROLE: {"§1/5 角色及限制":["1-20"]}
  PKG: {"§1 执行包":["1-14"]}
  REVIEW: {"§1/3 裁定回单":["1-32"]}
  STATE: {"§1/3 采纳及回读":["192-200","504-532"]}
  STOP: {"§1 本人停笔":["1-17","285-285"]}
  XG04: {"§1 协调发表回读":["1-11"]}
  I215: {"§1/3 旧具名时间及既有签闭":["138-138","378-378","399-399"]}
  I216: {"§1 216 具名审定和取回事实":["71-100","148-160","385-385"],"§3.1 R215-04":["172-172","178-184"],"§3.2 R216-01":["188-188"],"§3.3 R216-02":["190-192"],"§4 限定 ID 与两层时点":["194-219","219-381","383-385"]}
  M216: {"§1 执行件身份":["1-1"]}
  T216: {"§1 执行件身份":["1-1"],"§3.1 旧声明及 T 直取行":["30-31","1166-1166","1226-1237"],"§3.2 旧准备、删除表":["1084-1091"]}
  A216: {"§1 执行件身份":["1-1"],"§3.2 八个入口":["731-731","1003-1003","1169-1169","1263-1263"],"§3.2 W02 准备与删除":["136-148","149-195"],"§3.2 W03 准备与删除":["206-218","219-272"],"§3.2 W04 准备与删除":["283-295","296-377"],"§3.2 W05 准备与删除":["388-400","401-459"],"§3.2 W06 准备与删除":["470-482","483-564"],"§3.2 W07 准备与删除":["575-587","588-646"],"§3.2 W08 准备与删除":["657-669","670-716"],"§3.3 W02 技术摘要原操作":["136-148","149-195"],"§3.3 W03 技术摘要原操作":["206-218","219-272"],"§3.3 W05 技术摘要原操作":["388-400","401-459"],"§3.3 W07 技术摘要原操作":["575-587","588-646"],"§3.3 S1 技术摘要原操作":["727-739"],"§3.3 S2 技术摘要原操作":["740-779"],"§3.3 S3 技术摘要原操作":["780-819"],"§3.3 S4 技术摘要原操作":["820-857"],"§3.3 S5 技术摘要原操作":["858-897"],"§3.3 S6 技术摘要原操作":["898-937"],"§3.3 S7 技术摘要原操作":["938-977"],"§3.3 S8 技术摘要原操作":["978-986"],"§3.3 S9 技术摘要原操作":["987-994"],"§3.3 C01 技术摘要原操作":["999-1011","1013-1062","1063-1112","1113-1162"]}
  B216: {"§1 执行件身份":["1-1"],"§3.2 八个入口":["700-700","951-951","1106-1106","1193-1193"],"§3.2 W02 准备与删除":["204-214","215-259"],"§3.2 W03 准备与删除":["260-270","271-322"],"§3.2 W04 准备与删除":["323-333","334-413"],"§3.2 W05 准备与删除":["414-424","425-481"],"§3.2 W06 准备与删除":["482-492","493-572"],"§3.2 W07 准备与删除":["573-583","584-640"],"§3.2 W08 准备与删除":["641-651","652-696"],"§3.3 W02 技术摘要原操作":["204-214","215-259"],"§3.3 W03 技术摘要原操作":["260-270","271-322"],"§3.3 W05 技术摘要原操作":["414-424","425-481"],"§3.3 W07 技术摘要原操作":["573-583","584-640"],"§3.3 S1 技术摘要原操作":["697-707"],"§3.3 S2 技术摘要原操作":["708-745"],"§3.3 S3 技术摘要原操作":["746-783"],"§3.3 S4 技术摘要原操作":["784-819"],"§3.3 S5 技术摘要原操作":["820-857"],"§3.3 S6 技术摘要原操作":["858-895"],"§3.3 S7 技术摘要原操作":["896-933"],"§3.3 S8 技术摘要原操作":["934-940"],"§3.3 S9 技术摘要原操作":["941-947"],"§3.3 C01 技术摘要原操作":["948-958","959-1006","1007-1054","1055-1102"]}
  D216: {"§1 执行件身份":["1-1"],"§3.1 216 的转引层":["3766-3771"],"§3.3 216 技术原门与 28 份见证":["3735-3735","3737-3764"]}
  E216: {"§1 执行件身份":["1-1"],"§3.1 216 的转引层":["2931-2942"]}
  T215: {"§3.1 十二案来源":["308-308","362-363"]}
  D215: {"§3.1 十二案来源":["4904-4915"]}
  E215: {"§3.1 十二案来源":["4183-4194"]}
  A214: {"§3.1 十二案来源":["654-654","656-664","666-666","668-676","678-678","680-689","756-756","758-776","800-800","802-820","822-822","824-842"]}
  B214: {"§3.1 十二案来源":["647-647","648-656","657-657","658-666","667-667","668-677","735-735","736-754","775-775","776-794","795-795","796-814"]}
---

# 287 号合同　PCI 设备配置头字段与配置空间长度

## 1　发令、生效与计数

工作令第 30、31 条和 Owner 在 X16 原处的 216–220 恢复令为执行源。MA 1.1-r10.359 是本轨采用的规范。恢复原生轮 01a28f8f-9d6b-75d3-944c-69430bd76e48，上海时间 2026-12-20 02:28:03.631。五批及换代节拍来自原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13。仅现有订阅，MYOS2-A-X16 为唯一协调与发表人，客户端 gpt-6.3-astra / ultra。本人按设计派单实读 28 项，13 段均有独立原生确认。本人只签本合同。 [工作令](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md)

216 作者 MYOS2-LEAD-002-CODEX-EXEC-76，01a28f92-1e91-7df3-a458-69e8cd9f1aec，gpt-6.2-sol / max。执行提交 d4b4805b5cd6 的唯一父为 db74f81d30f9，旧树 2620 项原样保留，增加六件共 4323208 字节。X16 于 02:58:13 回读，作者于 02:59:06 独立 G04，02:59:51 签 STOP_WRITING。本席把两套留存的活动及固定 Contents、独立 API Blob 各自与执行提交的六个 Blob 对回。D216、E216 在两套的固定和活动 Contents 都是 encoding=none，各取对应通道与 ref 的 raw。冻结时的待回读、待采纳保留原时点。 [216 唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7872888110)

216 独审 MYOS2-LEAD-002-CODEX-REVIEW-216，01a28fad-39db-7711-809f-7c671135caf1，gpt-6.2-astra / max，于上海时间 03:20:23 签 I216，385 个 LF，SHA-256 短 12 为 3a80aea1dbf5。X16 采纳 PASS_BOUNDED_SOURCE_MODEL 与正式 RETURN_DOCUMENTATION。216 每图 64 格、41 实、23 零、98 次，样本 24 格、15 实、9 零、31 次。作者和独审 P6 都是 6/6/0。216 签闭 R214-01、R214-02、R215-01、R215-02、R215-03，续开 R215-04，新开 R216-01 和 R216-02。设计、作者、独审及协调的后台认证均为 UNATTESTED。

lead@10d0cab62e60 上 286、AD215、K215 的 Blob 短值分别为 037ada80eae5、270de851754f、a7ee67c50520。I215 于 12 月 19 日 22:58:44 签署，在 AD215 唯一嵌入，行偏移 +94。217 生效时须从同次实际 lead 提交重取下列两件和本合同，核 I216 原字节在 AD216 唯一完整出现，计算其实际物理偏移、内层署名、外层采纳时间及检查点。本文按私下已采纳原件编写，同轮发表提交与 G04 待 X16 实取。 [此前 286](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md) [此前采纳](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md) [此前检查点](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md) [同轮 216 具名裁定](reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md) [同轮检查点](checkpoints/2026-12-20-list-range-dequeue216-reviewed-pci-header-fields217.md)

|计数时点|本窗|X16 累计|换代进度|
|---|---|---|---|
|216 裁定、检查点、287 尚未发表回读|0/5|15|15/20|
|三件实际发表并回读|1/5|16|16/20|
|220 裁定、检查点、221 合同实际发表回读，全席收尾|5/5|20|20/20|

历史 C12=9、C13=1、X14=22、X15=10。217 没有五批暂停。此刻作者与独审均未派、首次 G00 未取、结果目录未建。到 220 收尾后在派 221 作者前暂停。如分析仍在进行，于 220、240、260、280 收尾和回读后交接，300 或更早完成全部分析时停止。216 已有 TASK_RELEASE、FIVE_BATCH_HOLD 与作者原回执各保留原正项，本轮新的发表标记仅在实际发表时成立。

## 2　普通配置读数如何写入设备记录

维护者需要区分 pci_setup_device 写入的头类型、多功能位、子系统编号和长度，以及单独调用扩展长度帮手才有的长度结果。以固定 time 的 probe.c、PCI 头和寄存器头为题源，按已完成配置读取的普通有类型数值推演。第 182 批在独立的类别分派问题中取过 revision/class，这一对在此只用作中间写点和旧值对照。对固定 lead 主线子树 888 路径和固定 exec 工单子树 1456 路径查完整标识符，pci_hdr_type、pci_subsystem_ids、pci_cfg_space_size、pci_cfg_space_size_ext 在两树各零文件命中。pci_setup_device 分别命中 2 和 5 文件。新题统一验收一次设备记录的形成，另设独立长度对照。 [182 原范围](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/252-kernel-pci-class-dispatch-contract.md) [固定实现](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c) [字段与回调声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/device/pci.h) [配置偏移](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/pci_regs.h)

以正常单实例的 pci_dev_s 及可表示普通值为界。P L288–301 仅作调用入口定位。H L1387–1389 给函数声明，L2802–2807 给宽度 1、2、4 的读宏。登记 P L9、23、26 的包含关系以及实际 wrapper 表达的 bus、devfn、where、width 和输出槽身份；题面从对应宽度的已交付值出发。不得调用回调、访问端口、映射配置空间或推断某个驱动已装入。分别标出注释、声明、展开式的文本关系和真实字段写点。

每案用新的设备对象，八个被观察字段初值均为数值零，范围依 H L512–516、536–537、583、599。按 P 源序登记 hdr_type、multifunction、dma_mask、revision、class、cfg_size、subsystem_vendor、subsystem_device 和 int 返回。每次显式赋值均记事件，另记值是否变化。子系统的两次 word 输出要以不同 offset、次序和目标字段入账，保留 16 位值及其前导零。固定 dma_mask 的来源是 P L141 的常量。两个配置长度入口分别由 P L40–51、L53–78 定义。主路径 L156 取后者。注释中的配置类型 switch、桥条件和扩展帮手调用各自注明其文本范围，按活动语句追到 L196、L282。

每行含两个彼此独立的题设调用。第一笔 S 从配置头的 byte、类别/版本 dword、两次 subsystem word 四个给定的正常完成值推演 setup。第二笔 X 只把独立的 ext 读取返回码送入 pci_cfg_space_size_ext，入参 pos 取定义常量。Xword 是供比较的普通数据字，对所选返回值是否被消费须由作者判定。非成功返回时不声称回调写过出参。不得把 X 的结果写回 S，也不把 X 看作 S 的第五次读取。表内格均为十六进制，成功状态为 00。每一行都明确给出两个 16 位来源，编号碰巧相等亦要留两个来源。

|案|头 byte|类修订 dword|子系统厂商 word|子系统设备 word|X 返回码|Xword|
|---|---|---|---|---|---|---|
|W01|00|01080205|1234|5678|00|00000000|
|W02|80|01080205|1234|5678|00|00000000|
|W03|01|06040002|ab12|34cd|86|01020304|
|W04|81|06040002|ab12|34cd|86|01020304|
|W05|02|06070010|0021|0021|00|00112233|
|W06|82|06070010|0021|0021|00|00112233|
|W07|80|02000000|beef|0007|00|00654321|
|W08|80|02000000|beef|0007|86|00654321|

A 从调用和赋值语句向前计算。每案留下四个 S 输入的 offset、读取宽度、普通回送值、到达的 helper 和实际接收位置，以及八个字段的初值、赋值、末值、类型，S 和 X 各自的有类型返回。X 的码和输出字分列，记录分支取舍。B 从结果字段反向独立重建其唯一来源，以字节的商和余数重建高位、低七位和类修订两段，以配置 offset→参数→输出槽重建两次 word，分别读源码确认两个长度入口。B 写独立 DOT 的真实节点和有向边，不能用 A 的导出替代。B 的读题顺序不改变两图规定的边方向。W01/02、03/04、05/06 各只变原始头高位，W07/08 只变 X 的返回码。用这四对验证字段变化，另用 W05/06 验同值的两个来源及 W03/04 的子系统赋值路径。

两图固定比较以下八个有向数据关系。对 W01–08 全格给 (案、边、源节点、目标节点、选取次数、源值、目标值、取舍理由、题面行及实现原行)。次数计关系实际被选用，源值或结果数值为零也能沿边；未选边保留实有输入和未产生该终点的理由。八条比较边未单列的 dma_mask、S 返回、X 偏移/宽度仍随案保留。每图独立复原完整八字段和两个返回。

|边|源节点 → 目标节点|计量单位|
|---|---|---|
|E1|header_byte → hdr_type|一次低七位投影|
|E2|header_byte → multifunction|一次最高位布尔投影|
|E3|class_revision_word → revision_class_pair|一次双字段联合观察，内含两笔实际赋值|
|E4|standard_size_return → cfg_size|一次 S 长度赋值|
|E5|subsystem_vendor_word → subsystem_vendor|一次第一 word 输出|
|E6|subsystem_device_word → subsystem_device|一次第二 word 输出|
|E7|ext_read_rc → ext_success_size|一次独立 X 成功选支|
|E8|ext_read_rc → ext_fallback_size|一次独立 X 另支|

规模以 8 案 × 8 边计，每案 E1–E6 各一次，E7/E8 仅一支，预期 64 格、56 实、8 零、56 次。对 W02、W05、W08 各取八边，每图样本预期 24/21/3/21。另按每图 8 个 S、8 个 X 分列两条路径，64 个 S 字段赋值观察与 16 个函数返回，E3 的联合格只计一次。冻结后从 A 的有类型数据和 B 的真实箭头分别重算分母与和，核最终 M/T 的复述。每格值必须能定位到本案真实字段，即使全图合计相同也要逐格核方向、端点和次数。 [头字段写点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L120-L126) [子系统帮手](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L87-L91) [两个长度入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L40-L78)

## 3　历史文档补正及签闭

仅在 217 的新件记有签名的勘误，原件保留旧文字、旧值和时点。T217 建逐案补正表，D217 留三个完整限定 ID 和判闭依据，E217 从两份固定原图分别复核。按下列判据交给 217 独审逐项给出 CLOSED 或 OPEN、原行和理由。作者仍记 PENDING_INDEPENDENT_REVIEW。数据重复时可一次列固定版本的精确取值键和差异，以下三项分别验收。

### 3.1　CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215::R215-04

I216 L182–184 续开的原因在 T216。T215 L308、362–363 是旧索引及作者当时的断言。I215 L138、378，AD215 L232、472，K215 L116–117 保留 R211-02 后来的具名签闭及采纳，不再签闭一次。依 I216 原判保留已核的 37 组/15 动作/4 宏读/12 动作见证及 U215 两图各六份，保留旧源声明与当时签署。T216 L1166 声明直接取值，而 L1226–1237 的用处没有落在本件登记的 D215、E215 和原图相应行并集。其 E216 L2931–2942、D216 L3766–3771 可支持当批转引。 [T215 原作者](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md#L362-L363) [T216 十二行](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md#L1226-L1237)

下表列每案两条既有简表与实取图窗。D215 和 E215 每列从该对首行各顺增一行，前六 A 路、后六 B 路。T217 每格归入直接取值、用于导航或独立交叉核对之一。实际消费原件须在 T217 自己的来源头登记版本、行、含行尾字节及用途，再在正文落到唯一有类型字段、值或可由固定原物直接解出的键。E215 的指出省略和 D215 的有值行分别核回。原图的状态与逐步载荷按实际来源复开，不能把索引键算成已携带载荷。若 T 通过当批成果转引，在表头和消费行都标明具体转引关系。 [全量层](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml#L4904-L4915) [简表层](https://github.com/08822407d/MyOS2/blob/db74f81d30f9/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md#L4183-L4194)

|案|T216 行 A/B|D215 行 A/B|E215 行 A/B|A214 状态；逐步窗|B214 状态；逐步窗|每路事件|
|---|---|---|---|---|---|---|
|S3|1226/1232|4904/4910|4183/4189|654，656–664|647，648–656|9|
|S4|1227/1233|4905/4911|4184/4190|666，668–676|657，658–666|9|
|S5|1228/1234|4906/4912|4185/4191|678，680–689|667，668–677|10|
|W04|1229/1235|4907/4913|4186/4192|756，758–776|735，736–754|19|
|W06|1230/1236|4908/4914|4187/4193|800，802–820|775，776–794|19|
|W07|1231/1237|4909/4915|4188/4194|822，824–842|795，796–814|19|

独审从 T217 每个补正消费行反向打开原字节，再从上述十二组原行正向定位 T217 实际用处。每图共 85 步，三 W 的七格各五实二零，S 的格分类按原物处理。应完整复现值、类型及覆盖，并保持旧 37/15/4/12 组和签闭时点。存在一处直接用源未登记、转引冒作实取、无值键冒作有值或物理行错配即续开此项。 [A214 图](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml) [B214 图](https://github.com/08822407d/MyOS2/blob/ab5082b86f47/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot)

### 3.2　CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-01

A216、B216 的四个 v001 把 S/C 夹具错引为 C286 L751–766。该段定义 W。S1(B..C) 取 C286 L770；C01/range/op1(B..D)、C02/tail_head/op1(E..F)、C02/head_tail/op1(E..F) 分别取 L772 的相应独立副本。错引的 A216 原行依次 731、1003、1169、1263，B216 依次 700、951、1106、1193。逐条登记头 h、first、last、旧指针、纠正来源和场景位置。DL L381–392 是实现，实际六赋值在 384、385、387、388、390、391。将夹具、函数定义和有序赋值列入各自的出处。 [原夹具](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md#L751-L772) [固定实现](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/lib/list/double_list.h#L381-L392)

T216 L1085–1091 的 W02–08 报告准备/删除两类数字，行末只给删除窗。下表为固定操作归档窗。窗口尾部有相邻结构键时，须据实际事件 ID 与类型确定边界。每项从两图各自的 operation、before、after 和 events 还原准备的六笔槽写及同值笔数、删除的实比序列/选边、摘除写入/同值笔数、返回及终态。W01 无准备，保留对照。 [T216 原表](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue.md#L1084-L1091) [A216](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml) [B216](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot)

|W|A216 准备|A216 删除|B216 准备|B216 删除|
|---|---|---|---|---|
|W02|136–148|149–195|204–214|215–259|
|W03|206–218|219–272|260–270|271–322|
|W04|283–295|296–377|323–333|334–413|
|W05|388–400|401–459|414–424|425–481|
|W06|470–482|483–564|482–492|493–572|
|W07|575–587|588–646|573–583|584–640|
|W08|657–669|670–716|641–651|652–696|

独审覆盖八个错误入口和七行 × 两动作 × 两图，逐行核真实实参、两图每笔写时旧值及结果，保留七次准备共 42 写、6 同值及三次完整拓扑前后相同。把真实夹具与实现、准备与删除分开后方可签闭。原 216 轨迹的有界技术结论继续保留。

### 3.3　CORE-KERNEL-LIST-RANGE-DEQUEUE-216::R216-02

D216 L3735 登 U216-01，L3737–3750 为 A、3751–3764 为 B，两路各有 W02/W03/W05/W07、S1–S9、C01 共 14 份见证。C286 L885 允许摘要配全件键，要求准确列出省略字段和步骤。逐行以该图自己的冻结操作记录为全集，按见证与操作键比较 D216 摘要。28 份共 42 个操作，bulk 12、delete 10、pop 14、move 6。W 的 bulk/delete 各自算操作，C01 有一路区间和三次逐节点动作。 [技术门与原摘要](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml#L3735-L3764) [原合同](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md#L885)

D217 定义共享的结果/事件字段模式，按 28 个见证、42 个操作逐件记录源图、原 D 行、操作键、真实源窗与所适用的具体字段差异。将摘要中实际展示的路径/值、仅列名或键路径，以及原操作/事件中未展示的叶子字段分列，保留类型和嵌套位置。before/after、真实 return、有序事件键、每步 id/kind/其余原载荷、W 八格的值与来源、S/C 无 W 格的理由分别核。两图原键按实际拼写登记。即使值在另一个格可回看，也要标明当前操作摘要自身展示了什么。每个差异给原值或准确读到这个值的固定路径、行和含行尾摘要，标明缺键、显式空、空序列、零与布尔的区别。

两路全 42 操作均须覆盖 operation、args，另核 bulk.partition_order（含 same_complete_topology）、delete 的 visited、traversal、terminal 及 pop、move 各自真实返回和实参。W03 的 A 行 3738、B 行 3752，各自独立连到上表准备/删除窗；核区间内外顺序、相同拓扑位、删除实比 A/E、终点及选边。S4 以实际删除遍历验无 W 格。E217 按 D216 各原行重开 A/B 的原操作及逐步记录，给每案两侧可复核的差集，包括未展开步骤的数目与顺序。可共用结果模式和取值坐标；一条“完整载荷见图”不足以判闭。独审亲自取两路原操作与新差集，逐操作及逐步求差，28/42 和分类数均对上、所有保留和省略字段可解析才可签闭。U216-01 保持技术待证。 [A 的 W03](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml#L206-L272) [B 的 W03](https://github.com/08822407d/MyOS2/blob/d4b4805b5cd6/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot#L260-L322)

## 4　延期账和真实归属

I216 L219–381 是 163 个互异限定 ID 的签署索引。顺序、原字、批次、原作者冻结、内层具名判断与外层采纳分别保留。当批作者冻结为 89 闭文档 / 6 开文档 / 66 技术，共 161；216 审后为 94/3/66，共 163。旧时点按 I216 L200–213 复开，D00 只是开文档的子项合计。过去 89 个维持已闭、5 个本审签闭、1 个文档续开、2 个文档新增，65 个技术维持、1 个技术新增。R215-04、R216-01、R216-02 的作者补正各待独审，不自动销账。历史 R211-02 的签闭时点保留。

D217 只保存一份不可变基础索引和本批差量。基础用 I216 的嵌入位置、实际发表提交/Blob、L219–381 的原签行和行顺序表达。可用一个连续范围加行号偏移映射。每个限定 ID 依自身原行返回旧 D/E 的对应键、原签结论及当时原值。已有状态缺字段、显式 null/false、外层与内层原签不一致的层次保留原义。恢复原始门时定位到旧批真正登记的对象和字段，不能用历史摘要当首登。变化的三项与新技术门列明本次增量、签署人、时点、状态、原案及补正见证。E 中只存本件实际用于复核的固定引用、差异和样本。不得逐代把旧 D/E 全文、祖先的来源表、全部旧事件载荷拷贝到新图、证据和每一件表头。两图本身只承载本题结果；若引用旧物，限定到实际消费的原件和行。独审以基础和增量展开一次，检查原有 163 个 ID 均能解析并维持唯一、历史原值可回到当时原物。 [216 审后原件](reviews/CORE-KERNEL-LIST-RANGE-DEQUEUE-216-review.md)

本合同预留唯一新技术门 MyOS2:217:U217-01，类别 TECHNICAL_DEFERRED，状态 needs_evidence。阻断真实机器中某次 PCI 设置/扩展查询的字段和值归属，允许继续有界普通值工作。受派作者初登时需分别填授权、证据、阻断范围、重开条件和静态见证。Owner 另授观察范围且有同一构建、配置、翻译单元、实际装入实现、同一设备和 bus/devfn、同一次调用与所走入口、对应 offset/width 的可信已完成输出及返回码、结构字段前后值、时间顺序与函数返回的原始资料，方由另一实例按有证的入口和字段重开。独立 X 的实际调用须有自身同实例记录。此前各门仍按自身既有条件。D217 在 A、B 分别冻结后各取 W02、W05、W08 的静态见证，至少包括两次调用的真实字段/返回、八格键值及取值地址；直接用有类型值或精确到原字段和事件的固定行键，按实际写明已展示、仅列键与省略项。217 若按本合同冻结，预期为 94/3/67，共 164。本设计无实际 217 技术登记或签闭。

## 5　六件、引文与发表回读

结果目录为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-header-fields-217/。下列为将来的全部新增文件。各件按实际使用填独立元数据，含 task_id、track_id、followup_id、record_type、evidence_class、produced_by、model_per_owner、date、base_snapshot、inputs_read、status、open_questions、真实角色实例、档位、后台认证和阶段。证据头的现行输入与历史导航分开，各用途连回本件的固定路径、版本、短 Blob、实取行段及含行尾字节/LF/短摘要，并在正文或字段名反向指到同一用途；全件统计与旧物本身的短摘要分列。公共数据只用仓库相对路径、短 12 与有签名的可定位收据。实际签闭和发表读数归各次原件。

|文件|基本交付和验收入口|
|---|---|
|MANIFEST.md|六件清单、P1–P13、启动原句、实际读渠道、身份及 G00，源表及分母均能回到真实明细。列作者冻结和等待回读的时点。|
|kernel-pci-header-fields.md|八案两种推导、两调用的写点和返回、四对控制、与 182 的接口，以及 §3 的三项具名勘误，尤其是十二份来源的双向对照。|
|facts-and-boundaries.yaml|A 的案例、初态、源序、字段类型、函数边界、输入到字段的原行、返回及 E1–E8 的逐格计量。|
|kernel-pci-header-fields-paths.dot|B 的反向求源结果以有向图表达，保留真实节点、边、带引号属性、案/边坐标及有值字段与终点。仅按 DOT 原文读图。|
|deferred-findings.yaml|基础账和差量、三个独立待审补正、28 份历史见证的字段差集、一个新技术门及可按原物取回的静态见证。|
|evidence.md|六个定义体窗、两个独立冻结图的版本与确切取数行，W02/W05/W08 各八格、三项历史补正的独立复开和差异。|

A/B 先分别冻结，再在 E 的头和每个消费处记各自实际 Blob、字段地址、物理行与短摘要。结构、JSON 或 DOT 的解析从各自最终字节开始，B 要核真实箭头方向、端点、边属性和案例。回查 M、T、D、E 的数字与基础明细。D/E 之间的数据依赖维持单向，不让自身摘要落入自身正文，也不要提前写新的执行提交。

P2 的正式断言只放 E217，作者和独审分别按原有 TAB、空格、LF、定义符号、1–5 行原文和断言范围复核。六个强制窗直接来自 time 的 P；精确字节度量见表，同文件邻近注释、声明、类型、宏表、调用导航和本合同的定位均不计为额外正式断言。各成品 P2 正式条数计划 M/T/A/B/D/E = 0/0/0/0/0/6。引用未复核的降级并记录，按 P6 分列 verified_claims、quotes_reconfirmed、downgraded_to_inferred。本设计 P6=0/0/0。 [协议 v2](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/tasks/00-gpt-task-protocol-v2.md)

|定义符号|定义体内实际窗|字节 / LF / TAB / SHA-256 短 12|拟支持的有限事实|
|---|---|---|---|
|pci_hdr_type|[P L96–97](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L96-L97)|74 / 2 / 2 / 1dc37e3e92a9|帮手向指定 byte 槽请求配置值并将该量返回。|
|pci_setup_device|[P L125–126](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L125-L126)|77 / 2 / 2 / 305e06f0ea9e|保存类型低七位及最高位的布尔投影。|
|pci_subsystem_ids|[P L89–90](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L89-L90)|115 / 2 / 2 / 07b2288ceccc|按顺序向厂商、设备两个不同输出槽请求 word。|
|pci_cfg_space_size|[P L77](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L77)|28 / 1 / 1 / e2e26e5fff5c|普通长度入口到达此处返回标准长度常量。|
|pci_cfg_space_size_ext|[P L45–46](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L45-L46)|98 / 2 / 3 / 5657aefabefd|不同于成功码时返回标准长度常量。|
|pci_cfg_space_size_ext|[P L50](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/pci/probe.c#L50)|32 / 1 / 1 / ae53c6eadc6a|到达此返回点时返回扩展长度常量。|

P1 逐件扫描连续四十位十六进制、私人绝对路径与敏感材料。P3 核完整 ref 和实际 commit 对象。refs/remotes/origin/time 指 a039d9803ade，实时 refs/remotes/origin/master 指 265f8a5a04cd，历史源 refs/heads/master 指 e8e60cd19540。time 与实时 master 都读 options_flags.cmake L41 和 panic.c L79，Blob 为 6019436417ad、2e9d5b195559；历史配对为 L40、L79 和 69f129d529fe、a66882bf491d。PR base 元数据另记。M 按三组实际哨兵和 PRO/CONV 原文记录固定通道与自检，startup_selfcheck_quote 按 CONV L6 完整原行，P2 标题按 PRO L22。P4 的否定和配置断言限所读固定范围，配置结论核实际配置行。P5 外部结论回到原物，P7 缺证入 open_questions，P8 保全旧稿仅增六件，P9 建静态验收矩阵并如实列实际工具。P10 交文档，P11 首波仅作导航，P12 说明旧范围、新增规模、未核值，P13 实署及据实计量。完整本地 P9 和项目运行均 NOT_RUN。阶段 2 限固定文本、原始字节和普通值，禁止运行项目程序、脚本、编译预处理、链接、Graphviz、QEMU、实机、真实 I/O 或安全测试。 [公约](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/conventions.md) [固定哨兵一](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) [固定哨兵二](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) [历史哨兵一](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) [历史哨兵二](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79)

X16 正式发表与回读 216 裁定、检查点、287 后，另行实派 217。作者席在独立实读后亲取本人首次 G00，核四路完整 ref/提交（lead、exec、time、direct master）及历史配对、干净树、原 PR 16/17 的 head/base/open/草稿状态、issue comments/inline/reviews 各自至空页、历史正项各一次/应缺项为零、结果目录不存在、无写锁或在途写。重开上述三件实际发表版本及 I216 唯一嵌入。按 G01–G03 准备本合同六件。X16 作为唯一远端发表人按 expected-head、force=false 在原 PR/分支办理，先核旧树和发表前实际父。取固定和活动 Contents；遇 encoding=none 为各自通道按原 ref 另取原始 Contents，再逐件以独立 API Blob 和固定提交比对。两路 G04 实取后分别署名。作者核本人冻结稿、实际新六 Blob、完整旧树、唯一作者回执、全部正负标记和讨论到空页，签 STOP_WRITING 后才交另一席独审。独审按本合同重算，有界技术上限 PASS_BOUNDED_SOURCE_MODEL；文档未达逐项判据为 RETURN_DOCUMENTATION，其余静态门通过且完整 P9 未跑时正式上限 PASS_PENDING_LOCAL。实耗、父子去重与上下文峰值据可见原记录，缺项标未测。

63 号原文如下。

“GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

[63 号原件](https://github.com/08822407d/MyOS2/blob/10d0cab62e60/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

设计署名　MYOS2-LEAD-002-CODEX-DESIGN-217　01a28fc0-f28c-7801-91ec-1c60e0709296　gpt-6.2-astra / max　UNATTESTED　2026-12-20T03:35:02+08:00（上海）。
