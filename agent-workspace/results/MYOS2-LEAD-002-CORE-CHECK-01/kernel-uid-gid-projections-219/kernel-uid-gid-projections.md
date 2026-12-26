---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-UID-GID-PROJECTIONS-219"
batch: 219
record_type: "bounded_uid_gid_projection_analysis"
evidence_class: "两格式冻结图与有类型普通值的源码复算"
produced_by: "gpt-6.2-sol"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-79"
author_task_id: "01a2916a-8273-7bd1-96cc-515c57a033bf"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
subscription: "existing_only"
publication_assignment: "MYOS2-A-X16"
date: "2026-12-20"
date_timezone: "Asia/Shanghai"
base_snapshot: "time（分支名）@ a039d9803ade（短12）"
phase: 2
status: "author_frozen"
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
open_questions: ["CORE-KERNEL-FAT-MODE-ATTRS-218::R218-01","CORE-KERNEL-FAT-MODE-ATTRS-218::R218-02","CORE-KERNEL-FAT-MODE-ATTRS-218::R218-03","MyOS2:219:U219-01"]
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md","mykernel/include/linux/kernel/uidgid.h","mykernel/include/linux/kernel/types.h","mykernel/include/uapi/asm-generic/posix_types.h","mykernel/include/uapi/asm-generic/int-ll64.h","mykernel/drivers/base/devtmpfs.c","mykernel/include/linux/fs/fs.h","mykernel/include/linux/kernel/stat.h","agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md","agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md","agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md","snapshots/window-216-220/round-218/reviewer-notes/original.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot"]
source_key_format: "工作根相对本机留件或仓库正规路径、固定版本、Git Blob 短12、原字节 SHA-256 短12；物理窗含原行尾。各件范围按实际用途登记。"
source_versions:
  C289: {"path":"agent-workspace/lead/MYOS2-LEAD-002/289-kernel-uid-gid-projections-contract.md","version":"4efb1ded810c","bytes":47844,"LF":417,"TAB":0,"sha256_short12":"343118520c2b","blob":"ed6bc0b5f979","physical_lines":417}
  U: {"path":"mykernel/include/linux/kernel/uidgid.h","version":"a039d9803ade","bytes":4536,"LF":189,"TAB":251,"sha256_short12":"0c10768660f1","blob":"d689b286b997","physical_lines":190}
  K: {"path":"mykernel/include/linux/kernel/types.h","version":"a039d9803ade","bytes":6524,"LF":240,"TAB":521,"sha256_short12":"455ddf978d1c","blob":"ef531baa8317","physical_lines":241}
  P: {"path":"mykernel/include/uapi/asm-generic/posix_types.h","version":"a039d9803ade","bytes":2559,"LF":101,"TAB":189,"sha256_short12":"7777dfce7eee","blob":"0246766d9a75","physical_lines":102}
  I32: {"path":"mykernel/include/uapi/asm-generic/int-ll64.h","version":"a039d9803ade","bytes":874,"LF":38,"TAB":53,"sha256_short12":"99eec9bd74a3","blob":"14802a5ae5f4","physical_lines":39}
  V: {"path":"mykernel/drivers/base/devtmpfs.c","version":"a039d9803ade","bytes":9781,"LF":445,"TAB":487,"sha256_short12":"56803d8e838f","blob":"633678e473c0","physical_lines":445}
  F: {"path":"mykernel/include/linux/fs/fs.h","version":"a039d9803ade","bytes":121597,"LF":3508,"TAB":6577,"sha256_short12":"a05313d1cfc5","blob":"fe527991618b","physical_lines":3509}
  S: {"path":"mykernel/include/linux/kernel/stat.h","version":"a039d9803ade","bytes":1299,"LF":50,"TAB":172,"sha256_short12":"7bf3f7360c7f","blob":"e88b4aadd1dc","physical_lines":51}
  C278: {"path":"agent-workspace/lead/MYOS2-LEAD-002/278-kernel-tmpfs-inode-creation-contract.md","version":"4efb1ded810c","bytes":60743,"LF":496,"TAB":0,"sha256_short12":"3713126bfad7","blob":"8d11722107db","physical_lines":496}
  C281: {"path":"agent-workspace/lead/MYOS2-LEAD-002/281-kernel-devtmpfs-mount-context-contract.md","version":"4efb1ded810c","bytes":101783,"LF":1034,"TAB":0,"sha256_short12":"dc5544fabf08","blob":"1d692a452496","physical_lines":1034}
  C288: {"path":"agent-workspace/lead/MYOS2-LEAD-002/288-kernel-fat-mode-attrs-contract.md","version":"4efb1ded810c","bytes":47740,"LF":395,"TAB":0,"sha256_short12":"b5bd3cffb820","blob":"8c69b05cae85","physical_lines":395}
  I218: {"path":"snapshots/window-216-220/round-218/reviewer-notes/original.md","version":"signed-local","bytes":42552,"LF":406,"TAB":0,"sha256_short12":"f5b4c63283e7","blob":"1ca88709e880","physical_lines":406}
  A: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/facts-and-boundaries.yaml","version":"author-frozen","bytes":171420,"LF":124,"TAB":0,"sha256_short12":"ce9aadba939e","blob":"5f9492468d24","physical_lines":124}
  B: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-uid-gid-projections-219/kernel-uid-gid-projections-paths.dot","version":"author-frozen","bytes":198913,"LF":140,"TAB":0,"sha256_short12":"96f741cb6aa6","blob":"0b7210bf4f75","physical_lines":140}
source_ranges:
  C289: [{"lines":[277,279],"bytes":1559,"LF":3,"TAB":0,"sha256_short12":"e65e9127b435"},{"lines":[283,290],"bytes":487,"LF":8,"TAB":0,"sha256_short12":"f9aa565d6f10"},{"lines":[292,318],"bytes":4158,"LF":27,"TAB":0,"sha256_short12":"09177b18aaaa"}]
  U: [{"lines":[15,15],"bytes":33,"LF":1,"TAB":1,"sha256_short12":"8776efa0ae8c"},{"lines":[20,30],"bytes":177,"LF":11,"TAB":10,"sha256_short12":"a6aab9180390"},{"lines":[32,58],"bytes":470,"LF":27,"TAB":43,"sha256_short12":"b3aacce74c61"},{"lines":[60,118],"bytes":1267,"LF":59,"TAB":60,"sha256_short12":"daf57bcfbfd8"},{"lines":[120,188],"bytes":1930,"LF":69,"TAB":125,"sha256_short12":"87eb9c9f3490"},{"lines":[35,35],"bytes":19,"LF":1,"TAB":3,"sha256_short12":"5a2a0991afb5"},{"lines":[40,40],"bytes":19,"LF":1,"TAB":3,"sha256_short12":"44d4bfbba6f8"},{"lines":[45,45],"bytes":13,"LF":1,"TAB":3,"sha256_short12":"f00cecc26446"},{"lines":[50,50],"bytes":13,"LF":1,"TAB":3,"sha256_short12":"f00cecc26446"},{"lines":[62,62],"bytes":48,"LF":1,"TAB":2,"sha256_short12":"7e4cda6e16af"},{"lines":[67,67],"bytes":48,"LF":1,"TAB":2,"sha256_short12":"a0df4f80410d"},{"lines":[72,72],"bytes":47,"LF":1,"TAB":2,"sha256_short12":"7688348d4546"},{"lines":[77,77],"bytes":47,"LF":1,"TAB":2,"sha256_short12":"9f374c3eb2ec"},{"lines":[82,82],"bytes":48,"LF":1,"TAB":2,"sha256_short12":"a6522f34e381"},{"lines":[87,87],"bytes":48,"LF":1,"TAB":2,"sha256_short12":"5fa72842f55a"},{"lines":[92,92],"bytes":47,"LF":1,"TAB":2,"sha256_short12":"9f636e4eded0"},{"lines":[97,97],"bytes":47,"LF":1,"TAB":2,"sha256_short12":"3b65643d086f"},{"lines":[102,102],"bytes":48,"LF":1,"TAB":2,"sha256_short12":"e7a9929edaa9"},{"lines":[107,107],"bytes":48,"LF":1,"TAB":2,"sha256_short12":"42d4d4186b4b"},{"lines":[112,112],"bytes":40,"LF":1,"TAB":2,"sha256_short12":"00c1e101a1d6"},{"lines":[117,117],"bytes":40,"LF":1,"TAB":2,"sha256_short12":"979000b56ec3"}]
  K: [{"lines":[46,46],"bytes":25,"LF":1,"TAB":6,"sha256_short12":"476d2340cfe1"},{"lines":[48,49],"bytes":68,"LF":2,"TAB":6,"sha256_short12":"5743a04ab44e"}]
  P: [{"lines":[49,52],"bytes":116,"LF":4,"TAB":8,"sha256_short12":"c89b1950b6c4"}]
  I32: [{"lines":[26,27],"bytes":59,"LF":2,"TAB":7,"sha256_short12":"c6d2ebfc9541"}]
  V: [{"lines":[45,56],"bytes":219,"LF":12,"TAB":30,"sha256_short12":"bc1437ab6ee3"},{"lines":[53,54],"bytes":30,"LF":2,"TAB":8,"sha256_short12":"c567118e0e04"},{"lines":[109,116],"bytes":192,"LF":8,"TAB":5,"sha256_short12":"b70539f50811"},{"lines":[115,116],"bytes":58,"LF":2,"TAB":2,"sha256_short12":"673d659ae75f"}]
  F: [{"lines":[18,18],"bytes":34,"LF":1,"TAB":1,"sha256_short12":"bb58abc075c4"},{"lines":[545,552],"bytes":137,"LF":8,"TAB":31,"sha256_short12":"f6b0589c808a"},{"lines":[551,552],"bytes":38,"LF":2,"TAB":12,"sha256_short12":"ed74a6bde932"},{"lines":[1479,1497],"bytes":471,"LF":19,"TAB":20,"sha256_short12":"e2ba1289f7d0"}]
  S: [{"lines":[18,21],"bytes":92,"LF":4,"TAB":3,"sha256_short12":"611814c95614"},{"lines":[40,41],"bytes":30,"LF":2,"TAB":8,"sha256_short12":"ed7ff18c48ba"}]
  C278: [{"lines":[385,395],"bytes":6479,"LF":11,"TAB":0,"sha256_short12":"8a3375e407a4"}]
  C281: [{"lines":[911,924],"bytes":11019,"LF":14,"TAB":0,"sha256_short12":"ad8f0e290097"}]
  C288: [{"lines":[279,283],"bytes":1688,"LF":5,"TAB":0,"sha256_short12":"3acb1e787fb0"}]
  I218: [{"lines":[201,209],"bytes":3493,"LF":9,"TAB":0,"sha256_short12":"63776545bfc7"}]
  A: [{"lines":[51,51],"bytes":8393,"LF":1,"TAB":0,"sha256_short12":"b0e032213cff"},{"lines":[52,52],"bytes":8374,"LF":1,"TAB":0,"sha256_short12":"aa51c7b53372"},{"lines":[53,53],"bytes":8393,"LF":1,"TAB":0,"sha256_short12":"5ebb115bbc3e"},{"lines":[54,54],"bytes":8375,"LF":1,"TAB":0,"sha256_short12":"365addde980b"},{"lines":[55,55],"bytes":8675,"LF":1,"TAB":0,"sha256_short12":"9c88de277284"},{"lines":[56,56],"bytes":8486,"LF":1,"TAB":0,"sha256_short12":"4179a8165b09"},{"lines":[57,57],"bytes":8588,"LF":1,"TAB":0,"sha256_short12":"2c300d74987f"},{"lines":[58,58],"bytes":8804,"LF":1,"TAB":0,"sha256_short12":"f722e26d07d8"},{"lines":[60,123],"bytes":94948,"LF":64,"TAB":0,"sha256_short12":"1d51b5f0c298"},{"lines":[124,124],"bytes":2165,"LF":1,"TAB":0,"sha256_short12":"927d89158c9c"},{"lines":[68,68],"bytes":927,"LF":1,"TAB":0,"sha256_short12":"f9019e7d53e4"},{"lines":[69,69],"bytes":1084,"LF":1,"TAB":0,"sha256_short12":"5fc7e985b288"},{"lines":[70,70],"bytes":923,"LF":1,"TAB":0,"sha256_short12":"d40dce3e240f"},{"lines":[71,71],"bytes":1080,"LF":1,"TAB":0,"sha256_short12":"5fd38c108121"},{"lines":[72,72],"bytes":2490,"LF":1,"TAB":0,"sha256_short12":"183507780718"},{"lines":[73,73],"bytes":1371,"LF":1,"TAB":0,"sha256_short12":"a9f40ca19c63"},{"lines":[74,74],"bytes":2490,"LF":1,"TAB":0,"sha256_short12":"5b9dc5892ace"},{"lines":[75,75],"bytes":1371,"LF":1,"TAB":0,"sha256_short12":"6030cba9b6bb"},{"lines":[92,92],"bytes":1136,"LF":1,"TAB":0,"sha256_short12":"f8fb76903959"},{"lines":[93,93],"bytes":959,"LF":1,"TAB":0,"sha256_short12":"11f246c15231"},{"lines":[94,94],"bytes":1097,"LF":1,"TAB":0,"sha256_short12":"871c781b5a6f"},{"lines":[95,95],"bytes":929,"LF":1,"TAB":0,"sha256_short12":"9c51ca966e54"},{"lines":[96,96],"bytes":2600,"LF":1,"TAB":0,"sha256_short12":"24bb0fe6f705"},{"lines":[97,97],"bytes":1409,"LF":1,"TAB":0,"sha256_short12":"24fc60fdb499"},{"lines":[98,98],"bytes":2546,"LF":1,"TAB":0,"sha256_short12":"31b4a3f98f0f"},{"lines":[99,99],"bytes":1391,"LF":1,"TAB":0,"sha256_short12":"b7579d10c818"},{"lines":[116,116],"bytes":1185,"LF":1,"TAB":0,"sha256_short12":"0297be7b6d76"},{"lines":[117,117],"bytes":1025,"LF":1,"TAB":0,"sha256_short12":"47bd7167762b"},{"lines":[118,118],"bytes":1180,"LF":1,"TAB":0,"sha256_short12":"ff47e660814c"},{"lines":[119,119],"bytes":1021,"LF":1,"TAB":0,"sha256_short12":"9003dc014f60"},{"lines":[120,120],"bytes":2498,"LF":1,"TAB":0,"sha256_short12":"d6c669cc2743"},{"lines":[121,121],"bytes":1374,"LF":1,"TAB":0,"sha256_short12":"35954181dd09"},{"lines":[122,122],"bytes":2492,"LF":1,"TAB":0,"sha256_short12":"18e11e7bc3e4"},{"lines":[123,123],"bytes":1372,"LF":1,"TAB":0,"sha256_short12":"b0197ab3c599"}]
  B: [{"lines":[59,59],"bytes":9799,"LF":1,"TAB":0,"sha256_short12":"f718ed1c351d"},{"lines":[60,60],"bytes":9780,"LF":1,"TAB":0,"sha256_short12":"c4b319ed4b03"},{"lines":[61,61],"bytes":9799,"LF":1,"TAB":0,"sha256_short12":"de14daf45e59"},{"lines":[62,62],"bytes":9781,"LF":1,"TAB":0,"sha256_short12":"14b89d294674"},{"lines":[63,63],"bytes":10081,"LF":1,"TAB":0,"sha256_short12":"ec5d300212a1"},{"lines":[64,64],"bytes":9892,"LF":1,"TAB":0,"sha256_short12":"d0b5d0a1fef4"},{"lines":[65,65],"bytes":9994,"LF":1,"TAB":0,"sha256_short12":"656e663871e3"},{"lines":[66,66],"bytes":10258,"LF":1,"TAB":0,"sha256_short12":"e5f1c55e1f03"},{"lines":[68,138],"bytes":111014,"LF":71,"TAB":0,"sha256_short12":"397204dd87d9"},{"lines":[139,139],"bytes":2170,"LF":1,"TAB":0,"sha256_short12":"30d6ea99202b"},{"lines":[67,67],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"7e4cc34f1265"},{"lines":[76,76],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"7c539f15a063"},{"lines":[85,85],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"f3362afc0dac"},{"lines":[94,94],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"554b37f66b29"},{"lines":[103,103],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"9026964d0657"},{"lines":[112,112],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"4db719254acd"},{"lines":[121,121],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"4b3ce65a4d00"},{"lines":[130,130],"bytes":38,"LF":1,"TAB":0,"sha256_short12":"a892727d68fb"},{"lines":[69,69],"bytes":1080,"LF":1,"TAB":0,"sha256_short12":"7149c5f07c4a"},{"lines":[72,72],"bytes":1319,"LF":1,"TAB":0,"sha256_short12":"b8dca3317111"},{"lines":[75,75],"bytes":1381,"LF":1,"TAB":0,"sha256_short12":"1b8d7860c3bf"},{"lines":[78,78],"bytes":1267,"LF":1,"TAB":0,"sha256_short12":"ef8f3935c785"},{"lines":[81,81],"bytes":1112,"LF":1,"TAB":0,"sha256_short12":"627b15b85576"},{"lines":[84,84],"bytes":1191,"LF":1,"TAB":0,"sha256_short12":"16edfe40d562"},{"lines":[87,87],"bytes":1076,"LF":1,"TAB":0,"sha256_short12":"9bcc064741d0"},{"lines":[90,90],"bytes":1280,"LF":1,"TAB":0,"sha256_short12":"cc3e87db4836"},{"lines":[93,93],"bytes":1376,"LF":1,"TAB":0,"sha256_short12":"9af2e11e1756"},{"lines":[96,96],"bytes":1263,"LF":1,"TAB":0,"sha256_short12":"5266a0cd2c41"},{"lines":[99,99],"bytes":1082,"LF":1,"TAB":0,"sha256_short12":"c8af746418d8"},{"lines":[102,102],"bytes":1187,"LF":1,"TAB":0,"sha256_short12":"e886b4db07be"},{"lines":[105,105],"bytes":2911,"LF":1,"TAB":0,"sha256_short12":"b15971fa52b3"},{"lines":[108,108],"bytes":3021,"LF":1,"TAB":0,"sha256_short12":"2dbcd9b2c915"},{"lines":[111,111],"bytes":2920,"LF":1,"TAB":0,"sha256_short12":"4eb9cb101ce2"},{"lines":[114,114],"bytes":1598,"LF":1,"TAB":0,"sha256_short12":"a1ef036ba9c4"},{"lines":[117,117],"bytes":1636,"LF":1,"TAB":0,"sha256_short12":"a5cb561e1b17"},{"lines":[120,120],"bytes":1602,"LF":1,"TAB":0,"sha256_short12":"4d7451173685"},{"lines":[123,123],"bytes":2911,"LF":1,"TAB":0,"sha256_short12":"96dd2262bb8a"},{"lines":[126,126],"bytes":2967,"LF":1,"TAB":0,"sha256_short12":"930cbe3d7c43"},{"lines":[129,129],"bytes":2914,"LF":1,"TAB":0,"sha256_short12":"a10b65320a48"},{"lines":[132,132],"bytes":1598,"LF":1,"TAB":0,"sha256_short12":"2d2ad11c0f61"},{"lines":[135,135],"bytes":1618,"LF":1,"TAB":0,"sha256_short12":"78210c9d5628"},{"lines":[138,138],"bytes":1600,"LF":1,"TAB":0,"sha256_short12":"6b852bceabc3"}]
source_uses:
  C289: "宽度和宏夹具约定、8 个独立输入行、投影及图义"
  U: "两个成员和命名常量、四个投影函数体及十二个谓词定义与用处；注释区只划界"
  K: "bool 是 _Bool，uid_t/gid_t 两条别名"
  P: "该保护区内分别为 unsigned int"
  I32: "明确的 __s32/__u32 定义为本夹具无符号 32 位模型的旁证"
  V: "W08 左侧的具名宏、请求对象字段以及两条实际赋值"
  F: "inode 与四个仅含注释操作的包装体"
  S: "kstat 两类各自的结构字段"
  C278: "前题起于 tmpfs 子 inode 建立，限定邻题边界"
  C281: "前题追踪 devtmpfs 两种挂载上下文"
  C288: "前题 FAT mode/attrs 主题范围"
  I218: "本批三项文档开放的具名原判及关门条件"
  A: "A 冻结后重开原案行、各案属性、汇总及实际使用的格。"
  B: "B 冻结后重开原案行、实际箭头及各案属性、汇总及实际使用的格。"
graph_recheck: {"A219":{"full":{"cells":[64,48,16,48],"per_case":{"W01":[8,6,2,6],"W02":[8,6,2,6],"W03":[8,6,2,6],"W04":[8,6,2,6],"W05":[8,6,2,6],"W06":[8,6,2,6],"W07":[8,6,2,6],"W08":[8,6,2,6]},"per_edge":{"H1":{"cells":[8,6,2,6],"selected_cases":["W01","W03","W04","W05","W07","W08"],"unselected_cases":["W02","W06"]},"H2":{"cells":[8,2,6,2],"selected_cases":["W02","W06"],"unselected_cases":["W01","W03","W04","W05","W07","W08"]},"H3":{"cells":[8,6,2,6],"selected_cases":["W01","W03","W04","W05","W07","W08"],"unselected_cases":["W02","W06"]},"H4":{"cells":[8,2,6,2],"selected_cases":["W02","W06"],"unselected_cases":["W01","W03","W04","W05","W07","W08"]},"H5":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]},"H6":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]},"H7":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]},"H8":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]}},"projection_source_uses":{"UID":96,"GID":96},"return_components":{"RU":40,"RG":40,"VU":16,"VG":16}},"sample":{"cells":[24,18,6,18],"per_case":{"W02":[8,6,2,6],"W05":[8,6,2,6],"W08":[8,6,2,6]},"per_edge":{"H1":{"cells":[3,2,1,2],"selected_cases":["W05","W08"],"unselected_cases":["W02"]},"H2":{"cells":[3,1,2,1],"selected_cases":["W02"],"unselected_cases":["W05","W08"]},"H3":{"cells":[3,2,1,2],"selected_cases":["W05","W08"],"unselected_cases":["W02"]},"H4":{"cells":[3,1,2,1],"selected_cases":["W02"],"unselected_cases":["W05","W08"]},"H5":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]},"H6":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]},"H7":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]},"H8":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]}},"projection_source_uses":{"UID":36,"GID":36},"return_components":{"RU":15,"RG":15,"VU":6,"VG":6}},"order":["cells","selected","unselected","takes"],"sample_cases":["W02","W05","W08"]},"B219":{"full":{"cells":[64,48,16,48],"per_case":{"W01":[8,6,2,6],"W02":[8,6,2,6],"W03":[8,6,2,6],"W04":[8,6,2,6],"W05":[8,6,2,6],"W06":[8,6,2,6],"W07":[8,6,2,6],"W08":[8,6,2,6]},"per_edge":{"H1":{"cells":[8,6,2,6],"selected_cases":["W01","W03","W04","W05","W07","W08"],"unselected_cases":["W02","W06"]},"H2":{"cells":[8,2,6,2],"selected_cases":["W02","W06"],"unselected_cases":["W01","W03","W04","W05","W07","W08"]},"H3":{"cells":[8,6,2,6],"selected_cases":["W01","W03","W04","W05","W07","W08"],"unselected_cases":["W02","W06"]},"H4":{"cells":[8,2,6,2],"selected_cases":["W02","W06"],"unselected_cases":["W01","W03","W04","W05","W07","W08"]},"H5":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]},"H6":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]},"H7":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]},"H8":{"cells":[8,8,0,8],"selected_cases":["W01","W02","W03","W04","W05","W06","W07","W08"],"unselected_cases":[]}},"projection_source_uses":{"UID":96,"GID":96},"return_components":{"RU":40,"RG":40,"VU":16,"VG":16}},"sample":{"cells":[24,18,6,18],"per_case":{"W02":[8,6,2,6],"W05":[8,6,2,6],"W08":[8,6,2,6]},"per_edge":{"H1":{"cells":[3,2,1,2],"selected_cases":["W05","W08"],"unselected_cases":["W02"]},"H2":{"cells":[3,1,2,1],"selected_cases":["W02"],"unselected_cases":["W05","W08"]},"H3":{"cells":[3,2,1,2],"selected_cases":["W05","W08"],"unselected_cases":["W02"]},"H4":{"cells":[3,1,2,1],"selected_cases":["W02"],"unselected_cases":["W05","W08"]},"H5":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]},"H6":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]},"H7":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]},"H8":{"cells":[3,3,0,3],"selected_cases":["W02","W05","W08"],"unselected_cases":[]}},"projection_source_uses":{"UID":36,"GID":36},"return_components":{"RU":15,"RG":15,"VU":6,"VG":6}},"order":["cells","selected","unselected","takes"],"sample_cases":["W02","W05","W08"]}}
---

# 第 219 批　UID/GID 存储、投影和比较

固定 time 上，UID/GID 的包装结构各自保存一个无符号成员。宏已定义时，比较读取这个成员。宏未定义时，两家族的投影都返回同类型的零。因此，在未定义支，非零存储也会产生相等和双侧有效的谓词结果。

## 存储、投影和返回

U L20–30 分别以 kuid_t、kgid_t 带各自的 val，KUIDT_INIT 和 KGIDT_INIT 初始化各自结构。K L48–49 和 P L49–52 给出 uid_t→__kernel_uid32_t、gid_t→__kernel_gid32_t，两者在该保护区均为 unsigned int。I32 L26–27 给出 int 家族的定宽别名旁证。题设采用普通 32 位无符号模型，最大值 4294967295，PREV 为 4294967294。
U L54–58 的 GLOBAL_ROOT_UID、GLOBAL_ROOT_GID 各从相应宏初始化 0。INVALID_UID 和 INVALID_GID 中的 -1 先按各自无符号成员类型转换为 4294967295。初始化后四个存储成员一直保持原值。W05 和 W06 的字面 GID 0 在夹具中用 KGIDT_INIT(0)，W08 的两个左值来自 V L115、116 的源码赋值，两条声明在 V L53、54。W08 右值和比较动作全部来自独立夹具。
U L32 是 #ifdef CONFIG_MULTIUSER。D1 和 D0 都走 U L35/L40，N 走 L45/L50，返回类型分别 uid_t 和 gid_t。固定整树按完整词查询 CONFIG_MULTIUSER，位置仅 U L32。外部定义、翻译单元和宏真实取效待证。U L120–188 记录在注释中。F L551–552、S L40–41 给出 inode/kstat 的字段背景，F L1479–1497 的四个包装体只留了注释操作，本表的返回直接来自 U 的活动定义。

| 家族 | 指定返回类型 | eq | gt | gte | lt | lte | valid |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| UID | bool（_Bool） | U62 | U72 | U82 | U92 | U102 | U112 |
| GID | bool（_Bool） | U67 | U77 | U87 | U97 | U107 | U117 |

五个二元函数依次完成 ==、>、>=、<、<=。两个 valid 函数分别与 (uid_t) -1、(gid_t) -1 作 !=。各侧比较都消费投影值。十个二元返回与四个逐侧 valid 返回均为布尔。每案每家族五个二元源式各有两次投影用途、两个一元取样各一次，共 12。机器调用次数和操作数求值顺序待证。

## 八案完整结果

SU 表示左右 kuid_t 的 val，SG 表示左右 kgid_t 的 val。PU/PG 为左右 uid_t/gid_t 投影。RU/RG 依 eq、gt、gte、lt、lte，VU/VG 依左、右。T/F 为 bool 真/假。数值 0、未选格的 null 和缺键分别保留。

| 案与题面 | 宏 | SU | SG | PU | PG | RU | RG | VU | VG |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| W01 · C289 L283 | D1 | 17 / 42 | 70 / 7 | 17 / 42 | 70 / 7 | F F F T T | F T T F F | T T | T T |
| W02 · C289 L284 | N | 17 / 42 | 70 / 7 | 0 / 0 | 0 / 0 | T F T F T | T F T F T | T T | T T |
| W03 · C289 L285 | D0 | 17 / 42 | 70 / 7 | 17 / 42 | 70 / 7 | F F F T T | F T T F F | T T | T T |
| W04 · C289 L286 | D1 | 42 / 42 | 7 / 7 | 42 / 42 | 7 / 7 | T F T F T | T F T F T | T T | T T |
| W05 · C289 L287 | D1 | 4294967295 / 4294967294 | 0 / 4294967295 | 4294967295 / 4294967294 | 0 / 4294967295 | F T T F F | F F F T T | F T | T F |
| W06 · C289 L288 | N | 4294967295 / 4294967294 | 0 / 4294967295 | 0 / 0 | 0 / 0 | T F T F T | T F T F T | T T | T T |
| W07 · C289 L289 | D1 | 65535 / 65536 | 65536 / 65535 | 65535 / 65536 | 65536 / 65535 | F F F T T | F T T F F | T T | T T |
| W08 · C289 L290 | D1 | 0 / 17 | 0 / 7 | 0 / 17 | 0 / 7 | F F F T T | F F F T T | T T | T T |

### 成对控制

- W01 → W02。同一四个存储值；宏从定义为 1 改为未定义；两族投影归零，比较均变为等，valid 保持。
- W01 → W03。同一四个存储值；宏替换值 1 改为 0，仍已定义；投影、十个比较、四个 valid 均保持。
- W01 → W04。宏保持已定义为 1；UID 左 17→42、GID 左 70→7，两个右值不动；两族均转为相等，valid 保持。
- W05 → W06。四个存储值含两种哨兵并分别保持；宏从定义为 1 改为未定义；四个投影均零、两族转为等，UID 左与 GID 右 valid 从 false 到 true。
- W07 跨越 16 位边界，两家族方向相反，投影保留 65536。W08 的两个具名零保留各自类型。

## 两路值依赖的回读

A 从每个结构的成员和所选投影函数正推。B 从同一题面重新选支，以左右三态还原五元谓词，以逐侧小于类型最大值判 valid。两图核得 eq、gt、lt 恰一真，gte = gt || eq，lte = lt || eq。W02、W06 的相等来自投影同归为零，W04 的相等来自存储值相等。
H1/H2 同为 SU→PU，H3/H4 同为 SG→PG，各对在一案内恰选一条。H5/H6 到 RU/VU，H7/H8 到 RG/VG。每个实选值组 takes=1，适用于各分量为 false 或标量为 0 的情形。未选格 takes=0，结果为 null。两份冻结图分别记录实际箭头、案和端点。

| 图 | 范围 | 候选格 | 选中 | 未选 | takes | 源级投影用途 UID/GID |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| A | 全组 | 64 | 48 | 16 | 48 | 96/96 |
| A | W02 / W05 / W08 | 24 | 18 | 6 | 18 | 36/36 |
| B | 全组 | 64 | 48 | 16 | 48 | 96/96 |
| B | W02 / W05 / W08 | 24 | 18 | 6 | 18 | 36/36 |

## 相邻题与补正

C278 涉及 tmpfs 子节点构造，C281 涉及两类 devtmpfs 挂载上下文，C288 涉及 FAT 模式和私有属性。第 219 批限于两种包装值及其普通数值比较。真实构建、命名空间、凭据、权限决策、设备动作及运行均在本批范围外。
I218 L201–209 的三项文档补正均列为待独审。证据件给出 24 格历史对象和原作者签署时序，延期件给出 U211-01 的四个有类型空串及两案的空列表、真值。
