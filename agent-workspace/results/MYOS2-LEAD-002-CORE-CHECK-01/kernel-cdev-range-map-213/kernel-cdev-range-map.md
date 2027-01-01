---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-CDEV-RANGE-MAP-213"
batch: 213
record_type: "字符设备号范围登记与按号查找"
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
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot","mykernel/block/bdev.c","mykernel/include/linux/block/blk_types.h","agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md","agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md","mykernel/include/linux/device/cdev.h","mykernel/drivers/char/char_dev.c","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","mykernel/fs/vfs/dcache.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md","mykernel/include/uapi/asm-generic/errno-base.h","mykernel/include/linux/fs/fs.h","mykernel/fs/vfs/inode.c","mykernel/include/linux/kernel/kdev_t.h","mykernel/include/linux/kernel/kobj_map.h","mykernel/include/linux/kernel/kobject.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/lib/list/double_list_types.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md","mykernel/include/uapi/linux/major.h","mykernel/drivers/base/map.c","mykernel/scripts/options_flags.cmake","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md","mykernel/drivers/char/tty_io.c","mykernel/include/linux/kernel/types.h","mykernel/include/uapi/asm-generic/int-ll64.h"]
source_index_convention: "键与物理行同定位。actual_input 为直接字节，navigation 为定位阅读。行尾 LF 纳入摘要。内嵌原笔另给发表物理行。"
source_versions:
  A: {"commit_short12":"213 本批成品，发表待办","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","git_blob_short12":"f7b45f750652","bytes":429576,"LF":3072,"sha256_short12":"8af01894f93a"}
  A212: {"commit_short12":"3c125777367a","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/facts-and-boundaries.yaml","git_blob_short12":"62368b3a7c6a","bytes":251217,"LF":1736,"sha256_short12":"e22fcbfaadee"}
  AD212: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","git_blob_short12":"4a910f0ea337","bytes":69325,"LF":479,"sha256_short12":"39e48f098e2b"}
  B: {"commit_short12":"213 本批成品，发表待办","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","git_blob_short12":"34d7273b3e78","bytes":441944,"LF":3055,"sha256_short12":"71a1f230624a"}
  B212: {"commit_short12":"3c125777367a","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup-paths.dot","git_blob_short12":"3bb4229ab357","bytes":257588,"LF":1769,"sha256_short12":"23899779a0c6"}
  BD: {"commit_short12":"a039d9803ade","path":"mykernel/block/bdev.c","git_blob_short12":"8f675b9d5573","bytes":9504,"LF":383,"sha256_short12":"3f5fe8bc1c48"}
  BT: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/block/blk_types.h","git_blob_short12":"a376f0aed591","bytes":17648,"LF":543,"sha256_short12":"7b9303e8ab77"}
  C282: {"commit_short12":"435d601a7cec","path":"agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md","git_blob_short12":"83f0730afa2f","bytes":94862,"LF":557,"sha256_short12":"50c5ac27e4a7"}
  C283: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/283-kernel-cdev-range-map-contract.md","git_blob_short12":"59b2fd277dd4","bytes":99265,"LF":479,"sha256_short12":"d4646982e37e"}
  CD: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/device/cdev.h","git_blob_short12":"ad7007b69529","bytes":792,"LF":34,"sha256_short12":"5965ec530984"}
  CH: {"commit_short12":"a039d9803ade","path":"mykernel/drivers/char/char_dev.c","git_blob_short12":"3458d28ee4ec","bytes":4124,"LF":188,"sha256_short12":"bbe1c9a44034"}
  CP212: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-device-inode-lookup212-reviewed-cdev-range-map213.md","git_blob_short12":"8ad8b178be34","bytes":11468,"LF":185,"sha256_short12":"5ad0a50fd7d1"}
  D211: {"commit_short12":"65bdd0f9361d","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-devtmpfs-mount-context-211/deferred-findings.yaml","git_blob_short12":"d9c39d4bd39f","bytes":919946,"LF":201,"sha256_short12":"7614e8786fd1"}
  D212: {"commit_short12":"3c125777367a","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/deferred-findings.yaml","git_blob_short12":"929aa725b8da","bytes":789007,"LF":505,"sha256_short12":"94b0e5417ead"}
  DC: {"commit_short12":"a039d9803ade","path":"mykernel/fs/vfs/dcache.c","git_blob_short12":"eca8e13627fa","bytes":10660,"LF":424,"sha256_short12":"c6d0e71c1642"}
  E212: {"commit_short12":"3c125777367a","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/evidence.md","git_blob_short12":"9c7a4bcf45c5","bytes":1132145,"LF":1177,"sha256_short12":"6414c5c740c7"}
  ENO: {"commit_short12":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/errno-base.h","git_blob_short12":"8705e60aee51","bytes":1665,"LF":42,"sha256_short12":"14ba3fde1b5a"}
  FS: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/fs/fs.h","git_blob_short12":"fe527991618b","bytes":121597,"LF":3508,"sha256_short12":"a05313d1cfc5"}
  I212: {"commit_short12":"c65c97b5e1a8","path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-DEVICE-INODE-LOOKUP-212-review.md","bytes":64990,"LF":386,"sha256_short12":"9d4655d36cee","embedded_at_offset":93}
  IN: {"commit_short12":"a039d9803ade","path":"mykernel/fs/vfs/inode.c","git_blob_short12":"a8dd59c50412","bytes":9874,"LF":394,"sha256_short12":"02595a62dbee"}
  KD: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/kernel/kdev_t.h","git_blob_short12":"bf05dd06471e","bytes":2075,"LF":82,"sha256_short12":"36d955513261"}
  KM: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/kernel/kobj_map.h","git_blob_short12":"6679875da5ef","bytes":631,"LF":23,"sha256_short12":"60ecd1790799"}
  KO: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/kernel/kobject.h","git_blob_short12":"c01fab8e15de","bytes":7786,"LF":226,"sha256_short12":"2d06bfca7176"}
  LL: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","git_blob_short12":"101d49bbd30f","bytes":906,"LF":41,"sha256_short12":"e169e4f1c4f8"}
  LT: {"commit_short12":"a039d9803ade","path":"mykernel/lib/list/double_list_types.h","git_blob_short12":"2ef93df3fe63","bytes":309,"LF":17,"sha256_short12":"d457017a2713"}
  M212: {"commit_short12":"3c125777367a","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/MANIFEST.md","git_blob_short12":"52bca07d4b92","bytes":44494,"LF":230,"sha256_short12":"2226325e76d5"}
  MAJ: {"commit_short12":"a039d9803ade","path":"mykernel/include/uapi/linux/major.h","git_blob_short12":"89cbcec1f41d","bytes":4932,"LF":177,"sha256_short12":"30bd41d7171f"}
  MAP: {"commit_short12":"a039d9803ade","path":"mykernel/drivers/base/map.c","git_blob_short12":"1a5c2c444442","bytes":3192,"LF":159,"sha256_short12":"b4bcd33843ec"}
  OPT: {"commit_short12":"a039d9803ade","path":"mykernel/scripts/options_flags.cmake","git_blob_short12":"6019436417ad","bytes":2658,"LF":84,"sha256_short12":"67d64e8ae02f"}
  T212: {"commit_short12":"3c125777367a","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-device-inode-lookup-212/kernel-block-device-inode-lookup.md","git_blob_short12":"6442d5c4ccf8","bytes":46177,"LF":210,"sha256_short12":"6831bb68918e"}
  TTY: {"commit_short12":"a039d9803ade","path":"mykernel/drivers/char/tty_io.c","git_blob_short12":"41084fc78b21","bytes":6441,"LF":226,"sha256_short12":"6066a8ff9738"}
  TYP: {"commit_short12":"a039d9803ade","path":"mykernel/include/linux/kernel/types.h","git_blob_short12":"ef531baa8317","bytes":6524,"LF":240,"sha256_short12":"455ddf978d1c"}
  ULL: {"commit_short12":"a039d9803ade","path":"mykernel/include/uapi/asm-generic/int-ll64.h","git_blob_short12":"14802a5ae5f4","bytes":874,"LF":38,"sha256_short12":"99eec9bd74a3"}
source_ranges:
  "A212:1028-1039": {"ref":"A212:1028-1039","bytes":1364,"LF":12,"sha256_short12":"ec3e80c92c7f","roles":["actual_input"]}
  "A212:1033": {"ref":"A212:1033","bytes":152,"LF":1,"sha256_short12":"49cd8661d707","roles":["actual_input"]}
  "A212:1035": {"ref":"A212:1035","bytes":152,"LF":1,"sha256_short12":"1ae7e7bfd74e","roles":["actual_input"]}
  "A212:1038": {"ref":"A212:1038","bytes":159,"LF":1,"sha256_short12":"8566fa68d125","roles":["actual_input"]}
  "A212:1130-1141": {"ref":"A212:1130-1141","bytes":1364,"LF":12,"sha256_short12":"52a4e846be26","roles":["actual_input"]}
  "A212:1135": {"ref":"A212:1135","bytes":152,"LF":1,"sha256_short12":"00f329ba5c7a","roles":["actual_input"]}
  "A212:1137": {"ref":"A212:1137","bytes":152,"LF":1,"sha256_short12":"d9b6ded78049","roles":["actual_input"]}
  "A212:1140": {"ref":"A212:1140","bytes":159,"LF":1,"sha256_short12":"9b64cdaca195","roles":["actual_input"]}
  "A212:1232-1243": {"ref":"A212:1232-1243","bytes":1364,"LF":12,"sha256_short12":"1faaebc57c71","roles":["actual_input"]}
  "A212:1237": {"ref":"A212:1237","bytes":152,"LF":1,"sha256_short12":"8cbbd57688d4","roles":["actual_input"]}
  "A212:1239": {"ref":"A212:1239","bytes":152,"LF":1,"sha256_short12":"acc3071d224f","roles":["actual_input"]}
  "A212:1242": {"ref":"A212:1242","bytes":159,"LF":1,"sha256_short12":"b06e19998fb1","roles":["actual_input"]}
  "A212:1256-1260": {"ref":"A212:1256-1260","bytes":832,"LF":5,"sha256_short12":"1fe3f920d200","roles":["actual_input"]}
  "A212:1270": {"ref":"A212:1270","bytes":155,"LF":1,"sha256_short12":"749db1952a5e","roles":["actual_input"]}
  "A212:1303": {"ref":"A212:1303","bytes":153,"LF":1,"sha256_short12":"637e972bca15","roles":["actual_input"]}
  "A212:1344": {"ref":"A212:1344","bytes":153,"LF":1,"sha256_short12":"637e972bca15","roles":["actual_input"]}
  "A212:1392": {"ref":"A212:1392","bytes":153,"LF":1,"sha256_short12":"7033f99be68b","roles":["actual_input"]}
  "A212:1445": {"ref":"A212:1445","bytes":155,"LF":1,"sha256_short12":"668b1edd2ed5","roles":["actual_input"]}
  "A212:1485": {"ref":"A212:1485","bytes":153,"LF":1,"sha256_short12":"7033f99be68b","roles":["actual_input"]}
  "A212:1545": {"ref":"A212:1545","bytes":155,"LF":1,"sha256_short12":"3ab2cfaca107","roles":["actual_input"]}
  "A212:1592": {"ref":"A212:1592","bytes":153,"LF":1,"sha256_short12":"eeaa3c19c757","roles":["actual_input"]}
  "A212:1607-1623": {"ref":"A212:1607-1623","bytes":2836,"LF":17,"sha256_short12":"0b3f6bf9a2ec","roles":["actual_input"]}
  "A212:1607-1652": {"ref":"A212:1607-1652","bytes":8991,"LF":46,"sha256_short12":"535dd4701ba5","roles":["actual_input"]}
  "A212:1624-1642": {"ref":"A212:1624-1642","bytes":3364,"LF":19,"sha256_short12":"85c9bf593ba1","roles":["actual_input"]}
  "A212:1643-1651": {"ref":"A212:1643-1651","bytes":1005,"LF":9,"sha256_short12":"9f1c361c150e","roles":["actual_input"]}
  "A212:1657": {"ref":"A212:1657","bytes":363,"LF":1,"sha256_short12":"d6a22e14c2c6","roles":["actual_input"]}
  "A212:1658": {"ref":"A212:1658","bytes":577,"LF":1,"sha256_short12":"cb2d19ca1ae8","roles":["actual_input"]}
  "A212:1666": {"ref":"A212:1666","bytes":477,"LF":1,"sha256_short12":"433cf7f4cd81","roles":["actual_input"]}
  "A212:1673": {"ref":"A212:1673","bytes":387,"LF":1,"sha256_short12":"62c664ab9713","roles":["actual_input"]}
  "A212:1675": {"ref":"A212:1675","bytes":451,"LF":1,"sha256_short12":"263f84094a30","roles":["actual_input"]}
  "A212:1683": {"ref":"A212:1683","bytes":387,"LF":1,"sha256_short12":"629cb822a290","roles":["actual_input"]}
  "A212:1685": {"ref":"A212:1685","bytes":451,"LF":1,"sha256_short12":"77ddc7c82112","roles":["actual_input"]}
  "A212:1693": {"ref":"A212:1693","bytes":389,"LF":1,"sha256_short12":"bdf074975e41","roles":["actual_input"]}
  "A212:1695": {"ref":"A212:1695","bytes":453,"LF":1,"sha256_short12":"089782069854","roles":["actual_input"]}
  "A212:1698": {"ref":"A212:1698","bytes":965,"LF":1,"sha256_short12":"b643981481f3","roles":["actual_input"]}
  "A212:1706": {"ref":"A212:1706","bytes":479,"LF":1,"sha256_short12":"abbe93e4ba3f","roles":["actual_input"]}
  "A212:1713": {"ref":"A212:1713","bytes":389,"LF":1,"sha256_short12":"732b1b21cf52","roles":["actual_input"]}
  "A212:1715": {"ref":"A212:1715","bytes":453,"LF":1,"sha256_short12":"660ce91181ff","roles":["actual_input"]}
  "A212:1718": {"ref":"A212:1718","bytes":1159,"LF":1,"sha256_short12":"74f0b206e13f","roles":["actual_input"]}
  "A212:1726": {"ref":"A212:1726","bytes":479,"LF":1,"sha256_short12":"80f1b16c6c19","roles":["actual_input"]}
  "A212:1733": {"ref":"A212:1733","bytes":389,"LF":1,"sha256_short12":"eae06b9ba9ea","roles":["actual_input"]}
  "A212:1735": {"ref":"A212:1735","bytes":453,"LF":1,"sha256_short12":"47445c845fb5","roles":["actual_input"]}
  "A:1611": {"ref":"A:1611","bytes":6,"LF":1,"sha256_short12":"4d472d3ce264","roles":["actual_input"]}
  "A:2399": {"ref":"A:2399","bytes":6,"LF":1,"sha256_short12":"9b46f50c1a6f","roles":["actual_input"]}
  "A:2463": {"ref":"A:2463","bytes":6,"LF":1,"sha256_short12":"6fd9bb3bf162","roles":["actual_input"]}
  "A:2508": {"ref":"A:2508","bytes":6,"LF":1,"sha256_short12":"4f7822568ba0","roles":["actual_input"]}
  "A:2553": {"ref":"A:2553","bytes":6,"LF":1,"sha256_short12":"d511abcfecf7","roles":["actual_input"]}
  "A:2608": {"ref":"A:2608","bytes":7,"LF":1,"sha256_short12":"42f6730b0019","roles":["actual_input"]}
  "A:2641": {"ref":"A:2641","bytes":7,"LF":1,"sha256_short12":"c98fcb36d06c","roles":["actual_input"]}
  "A:2674": {"ref":"A:2674","bytes":7,"LF":1,"sha256_short12":"74825ec671a1","roles":["actual_input"]}
  "A:2707": {"ref":"A:2707","bytes":7,"LF":1,"sha256_short12":"fa3e7546ef75","roles":["actual_input"]}
  "A:2762": {"ref":"A:2762","bytes":7,"LF":1,"sha256_short12":"a214e6867d12","roles":["actual_input"]}
  "A:2811": {"ref":"A:2811","bytes":7,"LF":1,"sha256_short12":"c5b84072c425","roles":["actual_input"]}
  "A:2914": {"ref":"A:2914","bytes":7,"LF":1,"sha256_short12":"3a349fd4cc1e","roles":["actual_input"]}
  "A:2947": {"ref":"A:2947","bytes":7,"LF":1,"sha256_short12":"7fba46ff65fe","roles":["actual_input"]}
  "A:2964": {"ref":"A:2964","bytes":7,"LF":1,"sha256_short12":"b667bea976c0","roles":["actual_input"]}
  "A:2974": {"ref":"A:2974","bytes":7,"LF":1,"sha256_short12":"4e0a3be3f049","roles":["actual_input"]}
  "A:2996": {"ref":"A:2996","bytes":1234,"LF":1,"sha256_short12":"bbc4e3765031","roles":["actual_input"]}
  "A:2997": {"ref":"A:2997","bytes":3005,"LF":1,"sha256_short12":"a0320744fb36","roles":["actual_input"]}
  "A:3001": {"ref":"A:3001","bytes":605,"LF":1,"sha256_short12":"6e3fd29d7857","roles":["actual_input"]}
  "A:3002": {"ref":"A:3002","bytes":554,"LF":1,"sha256_short12":"e332412a1ac1","roles":["actual_input"]}
  "A:3003": {"ref":"A:3003","bytes":597,"LF":1,"sha256_short12":"f9a3abf30409","roles":["actual_input"]}
  "A:3004": {"ref":"A:3004","bytes":566,"LF":1,"sha256_short12":"4b447537e75f","roles":["actual_input"]}
  "A:3005": {"ref":"A:3005","bytes":619,"LF":1,"sha256_short12":"55d2f946fb64","roles":["actual_input"]}
  "A:3006": {"ref":"A:3006","bytes":596,"LF":1,"sha256_short12":"e5e75d361b33","roles":["actual_input"]}
  "A:3007": {"ref":"A:3007","bytes":641,"LF":1,"sha256_short12":"eb5c901a1a05","roles":["actual_input"]}
  "A:3008": {"ref":"A:3008","bytes":567,"LF":1,"sha256_short12":"6dca321add65","roles":["actual_input"]}
  "A:3009": {"ref":"A:3009","bytes":541,"LF":1,"sha256_short12":"21f1ff272541","roles":["actual_input"]}
  "A:3010": {"ref":"A:3010","bytes":620,"LF":1,"sha256_short12":"b7dfb59d8e10","roles":["actual_input"]}
  "A:3011": {"ref":"A:3011","bytes":569,"LF":1,"sha256_short12":"94bb250abc5b","roles":["actual_input"]}
  "A:3012": {"ref":"A:3012","bytes":623,"LF":1,"sha256_short12":"63f10532bee2","roles":["actual_input"]}
  "A:3013": {"ref":"A:3013","bytes":581,"LF":1,"sha256_short12":"0cd035a21a47","roles":["actual_input"]}
  "A:3014": {"ref":"A:3014","bytes":645,"LF":1,"sha256_short12":"db77cf0a66d4","roles":["actual_input"]}
  "A:3015": {"ref":"A:3015","bytes":611,"LF":1,"sha256_short12":"a357b8e9c147","roles":["actual_input"]}
  "A:3016": {"ref":"A:3016","bytes":671,"LF":1,"sha256_short12":"579dc72aaba3","roles":["actual_input"]}
  "A:3017": {"ref":"A:3017","bytes":597,"LF":1,"sha256_short12":"e2736fa66c1f","roles":["actual_input"]}
  "A:3018": {"ref":"A:3018","bytes":556,"LF":1,"sha256_short12":"3f8297b699ad","roles":["actual_input"]}
  "A:3019": {"ref":"A:3019","bytes":632,"LF":1,"sha256_short12":"73a74b1df501","roles":["actual_input"]}
  "A:3020": {"ref":"A:3020","bytes":581,"LF":1,"sha256_short12":"badf93c92dbd","roles":["actual_input"]}
  "A:3021": {"ref":"A:3021","bytes":643,"LF":1,"sha256_short12":"5f5edfcd49ca","roles":["actual_input"]}
  "A:3022": {"ref":"A:3022","bytes":593,"LF":1,"sha256_short12":"9603b70c291e","roles":["actual_input"]}
  "A:3023": {"ref":"A:3023","bytes":665,"LF":1,"sha256_short12":"dc4e922c5557","roles":["actual_input"]}
  "A:3024": {"ref":"A:3024","bytes":623,"LF":1,"sha256_short12":"9a8d84e09776","roles":["actual_input"]}
  "A:3025": {"ref":"A:3025","bytes":695,"LF":1,"sha256_short12":"6b9a6a3e34d8","roles":["actual_input"]}
  "A:3026": {"ref":"A:3026","bytes":621,"LF":1,"sha256_short12":"8ad74a6ac466","roles":["actual_input"]}
  "A:3027": {"ref":"A:3027","bytes":568,"LF":1,"sha256_short12":"3f2c3c77081b","roles":["actual_input"]}
  "A:3028": {"ref":"A:3028","bytes":632,"LF":1,"sha256_short12":"fd4c61ccde89","roles":["actual_input"]}
  "A:3029": {"ref":"A:3029","bytes":1633,"LF":1,"sha256_short12":"236bc2511c05","roles":["actual_input"]}
  "A:3030": {"ref":"A:3030","bytes":1928,"LF":1,"sha256_short12":"15d322d01619","roles":["actual_input"]}
  "A:3031": {"ref":"A:3031","bytes":1902,"LF":1,"sha256_short12":"41105031e601","roles":["actual_input"]}
  "A:3032": {"ref":"A:3032","bytes":1736,"LF":1,"sha256_short12":"f88bc833834d","roles":["actual_input"]}
  "A:3033": {"ref":"A:3033","bytes":605,"LF":1,"sha256_short12":"7dfa9ce89590","roles":["actual_input"]}
  "A:3034": {"ref":"A:3034","bytes":651,"LF":1,"sha256_short12":"74bc52df9ab7","roles":["actual_input"]}
  "A:3035": {"ref":"A:3035","bytes":577,"LF":1,"sha256_short12":"af3c1de252b7","roles":["actual_input"]}
  "A:3036": {"ref":"A:3036","bytes":550,"LF":1,"sha256_short12":"9cb823052888","roles":["actual_input"]}
  "A:3037": {"ref":"A:3037","bytes":632,"LF":1,"sha256_short12":"937673671b4b","roles":["actual_input"]}
  "A:3038": {"ref":"A:3038","bytes":1289,"LF":1,"sha256_short12":"2b4f0359b935","roles":["actual_input"]}
  "A:3039": {"ref":"A:3039","bytes":1513,"LF":1,"sha256_short12":"d91478911f8b","roles":["actual_input"]}
  "A:3040": {"ref":"A:3040","bytes":1468,"LF":1,"sha256_short12":"ed8090257463","roles":["actual_input"]}
  "A:3041": {"ref":"A:3041","bytes":1381,"LF":1,"sha256_short12":"05328696391d","roles":["actual_input"]}
  "A:3042": {"ref":"A:3042","bytes":612,"LF":1,"sha256_short12":"bfbcb5e182d9","roles":["actual_input"]}
  "A:3043": {"ref":"A:3043","bytes":666,"LF":1,"sha256_short12":"09c75ea3f59f","roles":["actual_input"]}
  "A:3044": {"ref":"A:3044","bytes":592,"LF":1,"sha256_short12":"b765fb7ba647","roles":["actual_input"]}
  "A:3045": {"ref":"A:3045","bytes":557,"LF":1,"sha256_short12":"ddd7b9c3bf13","roles":["actual_input"]}
  "A:3046": {"ref":"A:3046","bytes":638,"LF":1,"sha256_short12":"4942cdc74c3b","roles":["actual_input"]}
  "A:3047": {"ref":"A:3047","bytes":3764,"LF":1,"sha256_short12":"78d18393af4e","roles":["actual_input"]}
  "A:3048": {"ref":"A:3048","bytes":4546,"LF":1,"sha256_short12":"884f58412af6","roles":["actual_input"]}
  "A:3049": {"ref":"A:3049","bytes":4487,"LF":1,"sha256_short12":"dcefa5cc773b","roles":["actual_input"]}
  "A:3050": {"ref":"A:3050","bytes":4000,"LF":1,"sha256_short12":"ed9398259c4c","roles":["actual_input"]}
  "A:3051": {"ref":"A:3051","bytes":1076,"LF":1,"sha256_short12":"9ff681ce1a78","roles":["actual_input"]}
  "A:3052": {"ref":"A:3052","bytes":1083,"LF":1,"sha256_short12":"1bf809ee3433","roles":["actual_input"]}
  "A:3053": {"ref":"A:3053","bytes":566,"LF":1,"sha256_short12":"737ebb28e082","roles":["actual_input"]}
  "A:3054": {"ref":"A:3054","bytes":661,"LF":1,"sha256_short12":"7813773c20bf","roles":["actual_input"]}
  "A:3055": {"ref":"A:3055","bytes":605,"LF":1,"sha256_short12":"330c89ff0982","roles":["actual_input"]}
  "A:3056": {"ref":"A:3056","bytes":554,"LF":1,"sha256_short12":"075a4ca64528","roles":["actual_input"]}
  "A:3057": {"ref":"A:3057","bytes":597,"LF":1,"sha256_short12":"451bcafe7ee1","roles":["actual_input"]}
  "A:3058": {"ref":"A:3058","bytes":566,"LF":1,"sha256_short12":"6ff9898c8f44","roles":["actual_input"]}
  "A:3059": {"ref":"A:3059","bytes":619,"LF":1,"sha256_short12":"f2ee43dc9ca9","roles":["actual_input"]}
  "A:3060": {"ref":"A:3060","bytes":596,"LF":1,"sha256_short12":"273ec93029bb","roles":["actual_input"]}
  "A:3061": {"ref":"A:3061","bytes":641,"LF":1,"sha256_short12":"91f918a0f375","roles":["actual_input"]}
  "A:3062": {"ref":"A:3062","bytes":567,"LF":1,"sha256_short12":"e01062644407","roles":["actual_input"]}
  "A:3063": {"ref":"A:3063","bytes":541,"LF":1,"sha256_short12":"feade995223e","roles":["actual_input"]}
  "A:3064": {"ref":"A:3064","bytes":599,"LF":1,"sha256_short12":"4bbbd952d1c2","roles":["actual_input"]}
  "A:3065": {"ref":"A:3065","bytes":945,"LF":1,"sha256_short12":"79165422a10d","roles":["actual_input"]}
  "A:3066": {"ref":"A:3066","bytes":920,"LF":1,"sha256_short12":"2ed912158255","roles":["actual_input"]}
  "A:3067": {"ref":"A:3067","bytes":631,"LF":1,"sha256_short12":"bea0b73c3a95","roles":["actual_input"]}
  "A:3068": {"ref":"A:3068","bytes":564,"LF":1,"sha256_short12":"55cd44d641a9","roles":["actual_input"]}
  "A:3069": {"ref":"A:3069","bytes":226,"LF":1,"sha256_short12":"0aab02302983","roles":["actual_input"]}
  "A:3070": {"ref":"A:3070","bytes":232,"LF":1,"sha256_short12":"0736c5dbb3ec","roles":["actual_input"]}
  "A:3071": {"ref":"A:3071","bytes":212,"LF":1,"sha256_short12":"ed85dcc4250a","roles":["actual_input"]}
  "A:3072": {"ref":"A:3072","bytes":223,"LF":1,"sha256_short12":"db8cb42e02c3","roles":["actual_input"]}
  "AD212:31-79": {"ref":"AD212:31-79","bytes":1466,"LF":49,"sha256_short12":"36cec3bb31ad","roles":["actual_input"]}
  "AD212:32-38": {"ref":"AD212:32-38","bytes":201,"LF":7,"sha256_short12":"4c2b11aae66c","roles":["actual_input"]}
  "AD212:84-92": {"ref":"AD212:84-92","bytes":765,"LF":9,"sha256_short12":"918332ffd3be","roles":["actual_input"]}
  "AD212:90": {"ref":"AD212:90","bytes":215,"LF":1,"sha256_short12":"9e9421a8217d","roles":["actual_input"]}
  "B212:1040-1051": {"ref":"B212:1040-1051","bytes":1364,"LF":12,"sha256_short12":"ec3e80c92c7f","roles":["actual_input"]}
  "B212:1045": {"ref":"B212:1045","bytes":152,"LF":1,"sha256_short12":"49cd8661d707","roles":["actual_input"]}
  "B212:1047": {"ref":"B212:1047","bytes":152,"LF":1,"sha256_short12":"1ae7e7bfd74e","roles":["actual_input"]}
  "B212:1050": {"ref":"B212:1050","bytes":159,"LF":1,"sha256_short12":"8566fa68d125","roles":["actual_input"]}
  "B212:1142-1153": {"ref":"B212:1142-1153","bytes":1364,"LF":12,"sha256_short12":"52a4e846be26","roles":["actual_input"]}
  "B212:1147": {"ref":"B212:1147","bytes":152,"LF":1,"sha256_short12":"00f329ba5c7a","roles":["actual_input"]}
  "B212:1149": {"ref":"B212:1149","bytes":152,"LF":1,"sha256_short12":"d9b6ded78049","roles":["actual_input"]}
  "B212:1152": {"ref":"B212:1152","bytes":159,"LF":1,"sha256_short12":"9b64cdaca195","roles":["actual_input"]}
  "B212:1244-1255": {"ref":"B212:1244-1255","bytes":1364,"LF":12,"sha256_short12":"1faaebc57c71","roles":["actual_input"]}
  "B212:1249": {"ref":"B212:1249","bytes":152,"LF":1,"sha256_short12":"8cbbd57688d4","roles":["actual_input"]}
  "B212:1251": {"ref":"B212:1251","bytes":152,"LF":1,"sha256_short12":"acc3071d224f","roles":["actual_input"]}
  "B212:1254": {"ref":"B212:1254","bytes":159,"LF":1,"sha256_short12":"b06e19998fb1","roles":["actual_input"]}
  "B212:1268-1272": {"ref":"B212:1268-1272","bytes":832,"LF":5,"sha256_short12":"1fe3f920d200","roles":["actual_input"]}
  "B212:1282": {"ref":"B212:1282","bytes":155,"LF":1,"sha256_short12":"749db1952a5e","roles":["actual_input"]}
  "B212:1315": {"ref":"B212:1315","bytes":153,"LF":1,"sha256_short12":"637e972bca15","roles":["actual_input"]}
  "B212:1356": {"ref":"B212:1356","bytes":153,"LF":1,"sha256_short12":"637e972bca15","roles":["actual_input"]}
  "B212:1404": {"ref":"B212:1404","bytes":153,"LF":1,"sha256_short12":"7033f99be68b","roles":["actual_input"]}
  "B212:1457": {"ref":"B212:1457","bytes":155,"LF":1,"sha256_short12":"668b1edd2ed5","roles":["actual_input"]}
  "B212:1497": {"ref":"B212:1497","bytes":153,"LF":1,"sha256_short12":"7033f99be68b","roles":["actual_input"]}
  "B212:1557": {"ref":"B212:1557","bytes":155,"LF":1,"sha256_short12":"3ab2cfaca107","roles":["actual_input"]}
  "B212:1604": {"ref":"B212:1604","bytes":153,"LF":1,"sha256_short12":"eeaa3c19c757","roles":["actual_input"]}
  "B212:1619-1635": {"ref":"B212:1619-1635","bytes":2836,"LF":17,"sha256_short12":"0b3f6bf9a2ec","roles":["actual_input"]}
  "B212:1619-1664": {"ref":"B212:1619-1664","bytes":8991,"LF":46,"sha256_short12":"535dd4701ba5","roles":["actual_input"]}
  "B212:1636-1654": {"ref":"B212:1636-1654","bytes":3364,"LF":19,"sha256_short12":"85c9bf593ba1","roles":["actual_input"]}
  "B212:1655-1663": {"ref":"B212:1655-1663","bytes":1005,"LF":9,"sha256_short12":"9f1c361c150e","roles":["actual_input"]}
  "B212:1680": {"ref":"B212:1680","bytes":428,"LF":1,"sha256_short12":"3ec340c27edd","roles":["actual_input"]}
  "B212:1689": {"ref":"B212:1689","bytes":672,"LF":1,"sha256_short12":"b01051d453b7","roles":["actual_input"]}
  "B212:1693": {"ref":"B212:1693","bytes":1116,"LF":1,"sha256_short12":"9a8e72008505","roles":["actual_input"]}
  "B212:1695": {"ref":"B212:1695","bytes":1338,"LF":1,"sha256_short12":"e88143bb812b","roles":["actual_input"]}
  "B212:1735": {"ref":"B212:1735","bytes":462,"LF":1,"sha256_short12":"0c398b36fbe1","roles":["actual_input"]}
  "B212:1736": {"ref":"B212:1736","bytes":462,"LF":1,"sha256_short12":"02acc5daf387","roles":["actual_input"]}
  "B212:1737": {"ref":"B212:1737","bytes":464,"LF":1,"sha256_short12":"0c0f83a9a940","roles":["actual_input"]}
  "B212:1739": {"ref":"B212:1739","bytes":464,"LF":1,"sha256_short12":"c5ebe7e4f00d","roles":["actual_input"]}
  "B212:1741": {"ref":"B212:1741","bytes":465,"LF":1,"sha256_short12":"f8813bbbad52","roles":["actual_input"]}
  "B212:1753": {"ref":"B212:1753","bytes":534,"LF":1,"sha256_short12":"b658548e2caf","roles":["actual_input"]}
  "B212:1754": {"ref":"B212:1754","bytes":534,"LF":1,"sha256_short12":"228ab8dc8977","roles":["actual_input"]}
  "B212:1755": {"ref":"B212:1755","bytes":536,"LF":1,"sha256_short12":"35f04108c423","roles":["actual_input"]}
  "B212:1757": {"ref":"B212:1757","bytes":536,"LF":1,"sha256_short12":"a971101e060e","roles":["actual_input"]}
  "B212:1759": {"ref":"B212:1759","bytes":537,"LF":1,"sha256_short12":"7f64e4350169","roles":["actual_input"]}
  "B212:1761": {"ref":"B212:1761","bytes":560,"LF":1,"sha256_short12":"95dcb15005d9","roles":["actual_input"]}
  "B212:1765": {"ref":"B212:1765","bytes":562,"LF":1,"sha256_short12":"793364f3f13d","roles":["actual_input"]}
  "B212:1767": {"ref":"B212:1767","bytes":562,"LF":1,"sha256_short12":"2cfcabd3dfea","roles":["actual_input"]}
  "B:1617": {"ref":"B:1617","bytes":358,"LF":1,"sha256_short12":"7607dfa9c984","roles":["actual_input"]}
  "B:2403": {"ref":"B:2403","bytes":4310,"LF":1,"sha256_short12":"0a55c7861e37","roles":["actual_input"]}
  "B:2465": {"ref":"B:2465","bytes":4215,"LF":1,"sha256_short12":"f2f2883b93dd","roles":["actual_input"]}
  "B:2508": {"ref":"B:2508","bytes":5163,"LF":1,"sha256_short12":"ca292aad4c34","roles":["actual_input"]}
  "B:2551": {"ref":"B:2551","bytes":6049,"LF":1,"sha256_short12":"344a42ebfdce","roles":["actual_input"]}
  "B:2604": {"ref":"B:2604","bytes":1116,"LF":1,"sha256_short12":"6cf6a0a9b0cc","roles":["actual_input"]}
  "B:2635": {"ref":"B:2635","bytes":1436,"LF":1,"sha256_short12":"6032eb31120d","roles":["actual_input"]}
  "B:2666": {"ref":"B:2666","bytes":1772,"LF":1,"sha256_short12":"9e878edfb957","roles":["actual_input"]}
  "B:2697": {"ref":"B:2697","bytes":2292,"LF":1,"sha256_short12":"be68276fdc19","roles":["actual_input"]}
  "B:2750": {"ref":"B:2750","bytes":2215,"LF":1,"sha256_short12":"b3d5c0538552","roles":["actual_input"]}
  "B:2797": {"ref":"B:2797","bytes":2854,"LF":1,"sha256_short12":"9728bb54a619","roles":["actual_input"]}
  "B:2898": {"ref":"B:2898","bytes":1122,"LF":1,"sha256_short12":"062d3bae8995","roles":["actual_input"]}
  "B:2929": {"ref":"B:2929","bytes":688,"LF":1,"sha256_short12":"b28dba27d9d3","roles":["actual_input"]}
  "B:2944": {"ref":"B:2944","bytes":678,"LF":1,"sha256_short12":"b24f40d55240","roles":["actual_input"]}
  "B:2952": {"ref":"B:2952","bytes":894,"LF":1,"sha256_short12":"b1510d509796","roles":["actual_input"]}
  "B:2972": {"ref":"B:2972","bytes":1238,"LF":1,"sha256_short12":"55237f567c4b","roles":["actual_input"]}
  "B:2973": {"ref":"B:2973","bytes":3009,"LF":1,"sha256_short12":"2b729b021ab3","roles":["actual_input"]}
  "B:2975": {"ref":"B:2975","bytes":716,"LF":1,"sha256_short12":"dfbccec4a88a","roles":["actual_input"]}
  "B:2976": {"ref":"B:2976","bytes":731,"LF":1,"sha256_short12":"8ccfae9e70a4","roles":["actual_input"]}
  "B:2977": {"ref":"B:2977","bytes":743,"LF":1,"sha256_short12":"2ececd07ba2e","roles":["actual_input"]}
  "B:2978": {"ref":"B:2978","bytes":743,"LF":1,"sha256_short12":"a3e946d91a7c","roles":["actual_input"]}
  "B:2979": {"ref":"B:2979","bytes":743,"LF":1,"sha256_short12":"7a81ead55bb1","roles":["actual_input"]}
  "B:2980": {"ref":"B:2980","bytes":749,"LF":1,"sha256_short12":"5c9e0aab700c","roles":["actual_input"]}
  "B:2981": {"ref":"B:2981","bytes":716,"LF":1,"sha256_short12":"a47ca07e944e","roles":["actual_input"]}
  "B:2982": {"ref":"B:2982","bytes":711,"LF":1,"sha256_short12":"6718cde15025","roles":["actual_input"]}
  "B:2984": {"ref":"B:2984","bytes":649,"LF":1,"sha256_short12":"2e761764c158","roles":["actual_input"]}
  "B:2985": {"ref":"B:2985","bytes":664,"LF":1,"sha256_short12":"c08adb13e9c3","roles":["actual_input"]}
  "B:2986": {"ref":"B:2986","bytes":676,"LF":1,"sha256_short12":"a93ca3dc7ffb","roles":["actual_input"]}
  "B:2987": {"ref":"B:2987","bytes":1878,"LF":1,"sha256_short12":"ced5a8db9ff5","roles":["actual_input"]}
  "B:2988": {"ref":"B:2988","bytes":1484,"LF":1,"sha256_short12":"9bc442081a4f","roles":["actual_input"]}
  "B:2989": {"ref":"B:2989","bytes":4309,"LF":1,"sha256_short12":"a35bc839ddf4","roles":["actual_input"]}
  "B:2990": {"ref":"B:2990","bytes":649,"LF":1,"sha256_short12":"5262133df505","roles":["actual_input"]}
  "B:2991": {"ref":"B:2991","bytes":1105,"LF":1,"sha256_short12":"fef72e706371","roles":["actual_input"]}
  "B:2993": {"ref":"B:2993","bytes":706,"LF":1,"sha256_short12":"90366d628336","roles":["actual_input"]}
  "B:2994": {"ref":"B:2994","bytes":732,"LF":1,"sha256_short12":"db84a7c721cf","roles":["actual_input"]}
  "B:2995": {"ref":"B:2995","bytes":752,"LF":1,"sha256_short12":"791385065000","roles":["actual_input"]}
  "B:2996": {"ref":"B:2996","bytes":2229,"LF":1,"sha256_short12":"7202fa26ec97","roles":["actual_input"]}
  "B:2997": {"ref":"B:2997","bytes":1750,"LF":1,"sha256_short12":"c2f87e893fc6","roles":["actual_input"]}
  "B:2998": {"ref":"B:2998","bytes":5231,"LF":1,"sha256_short12":"bb84f5b4aaae","roles":["actual_input"]}
  "B:2999": {"ref":"B:2999","bytes":706,"LF":1,"sha256_short12":"ff6e0b404bb4","roles":["actual_input"]}
  "B:3000": {"ref":"B:3000","bytes":1080,"LF":1,"sha256_short12":"a1fbb200f427","roles":["actual_input"]}
  "B:3002": {"ref":"B:3002","bytes":663,"LF":1,"sha256_short12":"dbb274c4af18","roles":["actual_input"]}
  "B:3003": {"ref":"B:3003","bytes":678,"LF":1,"sha256_short12":"c14c7458f91d","roles":["actual_input"]}
  "B:3004": {"ref":"B:3004","bytes":690,"LF":1,"sha256_short12":"8484b0236854","roles":["actual_input"]}
  "B:3005": {"ref":"B:3005","bytes":2199,"LF":1,"sha256_short12":"732a9e1fa513","roles":["actual_input"]}
  "B:3006": {"ref":"B:3006","bytes":1697,"LF":1,"sha256_short12":"476da3d0c0aa","roles":["actual_input"]}
  "B:3007": {"ref":"B:3007","bytes":5168,"LF":1,"sha256_short12":"8441a345825a","roles":["actual_input"]}
  "B:3008": {"ref":"B:3008","bytes":663,"LF":1,"sha256_short12":"182afd4e5764","roles":["actual_input"]}
  "B:3009": {"ref":"B:3009","bytes":745,"LF":1,"sha256_short12":"c3a416bb8caa","roles":["actual_input"]}
  "B:3011": {"ref":"B:3011","bytes":730,"LF":1,"sha256_short12":"10656e513d30","roles":["actual_input"]}
  "B:3012": {"ref":"B:3012","bytes":756,"LF":1,"sha256_short12":"af32c2c3704b","roles":["actual_input"]}
  "B:3013": {"ref":"B:3013","bytes":776,"LF":1,"sha256_short12":"24300a513d97","roles":["actual_input"]}
  "B:3014": {"ref":"B:3014","bytes":2005,"LF":1,"sha256_short12":"ab546bb65543","roles":["actual_input"]}
  "B:3015": {"ref":"B:3015","bytes":1596,"LF":1,"sha256_short12":"8ddaf3510fa6","roles":["actual_input"]}
  "B:3016": {"ref":"B:3016","bytes":4597,"LF":1,"sha256_short12":"83bdc0c99bb1","roles":["actual_input"]}
  "B:3017": {"ref":"B:3017","bytes":730,"LF":1,"sha256_short12":"b9a3fca20ea4","roles":["actual_input"]}
  "B:3018": {"ref":"B:3018","bytes":664,"LF":1,"sha256_short12":"bc0c7f6ffa09","roles":["actual_input"]}
  "B:3020": {"ref":"B:3020","bytes":695,"LF":1,"sha256_short12":"289e097d8b27","roles":["actual_input"]}
  "B:3021": {"ref":"B:3021","bytes":710,"LF":1,"sha256_short12":"a0ff98bc27fa","roles":["actual_input"]}
  "B:3022": {"ref":"B:3022","bytes":722,"LF":1,"sha256_short12":"269f48bf94b3","roles":["actual_input"]}
  "B:3023": {"ref":"B:3023","bytes":704,"LF":1,"sha256_short12":"96f5b37b5a80","roles":["actual_input"]}
  "B:3024": {"ref":"B:3024","bytes":711,"LF":1,"sha256_short12":"ac9689bfce24","roles":["actual_input"]}
  "B:3025": {"ref":"B:3025","bytes":1243,"LF":1,"sha256_short12":"7873f4af635c","roles":["actual_input"]}
  "B:3026": {"ref":"B:3026","bytes":695,"LF":1,"sha256_short12":"75683ad24bd0","roles":["actual_input"]}
  "B:3027": {"ref":"B:3027","bytes":272,"LF":1,"sha256_short12":"6d14ff6626b5","roles":["actual_input"]}
  "B:3029": {"ref":"B:3029","bytes":754,"LF":1,"sha256_short12":"26dd1a3e20eb","roles":["actual_input"]}
  "B:3030": {"ref":"B:3030","bytes":784,"LF":1,"sha256_short12":"8882fe5e07ab","roles":["actual_input"]}
  "B:3031": {"ref":"B:3031","bytes":808,"LF":1,"sha256_short12":"134797ce5d9e","roles":["actual_input"]}
  "B:3032": {"ref":"B:3032","bytes":764,"LF":1,"sha256_short12":"a3781cdbdd16","roles":["actual_input"]}
  "B:3033": {"ref":"B:3033","bytes":779,"LF":1,"sha256_short12":"7b6e68b9274e","roles":["actual_input"]}
  "B:3034": {"ref":"B:3034","bytes":1250,"LF":1,"sha256_short12":"c29fcb1bfa21","roles":["actual_input"]}
  "B:3035": {"ref":"B:3035","bytes":754,"LF":1,"sha256_short12":"3992a7868c9e","roles":["actual_input"]}
  "B:3036": {"ref":"B:3036","bytes":278,"LF":1,"sha256_short12":"3a0759b1b7b6","roles":["actual_input"]}
  "B:3038": {"ref":"B:3038","bytes":676,"LF":1,"sha256_short12":"3b6a716ae705","roles":["actual_input"]}
  "B:3039": {"ref":"B:3039","bytes":706,"LF":1,"sha256_short12":"c24e97b2064d","roles":["actual_input"]}
  "B:3040": {"ref":"B:3040","bytes":730,"LF":1,"sha256_short12":"5e095adfa174","roles":["actual_input"]}
  "B:3041": {"ref":"B:3041","bytes":686,"LF":1,"sha256_short12":"39f8b9ef25a6","roles":["actual_input"]}
  "B:3042": {"ref":"B:3042","bytes":701,"LF":1,"sha256_short12":"5c8416ab96e9","roles":["actual_input"]}
  "B:3043": {"ref":"B:3043","bytes":661,"LF":1,"sha256_short12":"3cdf6b900e75","roles":["actual_input"]}
  "B:3044": {"ref":"B:3044","bytes":676,"LF":1,"sha256_short12":"bf4d4696c95b","roles":["actual_input"]}
  "B:3045": {"ref":"B:3045","bytes":258,"LF":1,"sha256_short12":"5d314776d647","roles":["actual_input"]}
  "B:3047": {"ref":"B:3047","bytes":636,"LF":1,"sha256_short12":"06edfd3ccabc","roles":["actual_input"]}
  "B:3048": {"ref":"B:3048","bytes":651,"LF":1,"sha256_short12":"55a0292b1586","roles":["actual_input"]}
  "B:3049": {"ref":"B:3049","bytes":663,"LF":1,"sha256_short12":"b9035ff48aad","roles":["actual_input"]}
  "B:3050": {"ref":"B:3050","bytes":645,"LF":1,"sha256_short12":"5beb1e58d1bd","roles":["actual_input"]}
  "B:3051": {"ref":"B:3051","bytes":652,"LF":1,"sha256_short12":"afa130ff839a","roles":["actual_input"]}
  "B:3052": {"ref":"B:3052","bytes":770,"LF":1,"sha256_short12":"184fafc51d12","roles":["actual_input"]}
  "B:3053": {"ref":"B:3053","bytes":636,"LF":1,"sha256_short12":"0ade759b4785","roles":["actual_input"]}
  "B:3054": {"ref":"B:3054","bytes":269,"LF":1,"sha256_short12":"46d7d8af9b18","roles":["actual_input"]}
  "BD:151-157": {"ref":"BD:151-157","bytes":167,"LF":7,"sha256_short12":"bcf6d0cdab82","roles":["actual_input"]}
  "BD:153": {"ref":"BD:153","bytes":21,"LF":1,"sha256_short12":"197b0b4672eb","roles":["actual_input"]}
  "BD:154": {"ref":"BD:154","bytes":31,"LF":1,"sha256_short12":"aa0a1e2baeed","roles":["actual_input"]}
  "BD:155": {"ref":"BD:155","bytes":30,"LF":1,"sha256_short12":"b1f3bb21eb75","roles":["actual_input"]}
  "BD:231-250": {"ref":"BD:231-250","bytes":452,"LF":20,"sha256_short12":"796f700f791e","roles":["actual_input"]}
  "BD:42-50": {"ref":"BD:42-50","bytes":178,"LF":9,"sha256_short12":"c73066ceaae8","roles":["actual_input"]}
  "BT:49-51": {"ref":"BT:49-51","bytes":80,"LF":3,"sha256_short12":"8dde1571589f","roles":["actual_input"]}
  "C282:399-400": {"ref":"C282:399-400","bytes":2629,"LF":2,"sha256_short12":"3398d531efdb","roles":["actual_input"]}
  "C282:433-439": {"ref":"C282:433-439","bytes":3859,"LF":7,"sha256_short12":"7684d0c803de","roles":["actual_input"]}
  "C283:304-329": {"ref":"C283:304-329","bytes":10750,"LF":26,"sha256_short12":"d2b9f0013a54","roles":["actual_input"]}
  "C283:320-354": {"ref":"C283:320-354","bytes":8612,"LF":35,"sha256_short12":"cce5298e8e82","roles":["actual_input"]}
  "C283:327-339": {"ref":"C283:327-339","bytes":1649,"LF":13,"sha256_short12":"53a319013881","roles":["actual_input"]}
  "C283:339-352": {"ref":"C283:339-352","bytes":1742,"LF":14,"sha256_short12":"cde586729c7c","roles":["actual_input"]}
  "C283:354": {"ref":"C283:354","bytes":980,"LF":1,"sha256_short12":"9de6ec130534","roles":["actual_input"]}
  "C283:356-376": {"ref":"C283:356-376","bytes":5549,"LF":21,"sha256_short12":"4a3f4df0f65c","roles":["actual_input"]}
  "C283:378-429": {"ref":"C283:378-429","bytes":37119,"LF":52,"sha256_short12":"72c7aacb6d98","roles":["actual_input"]}
  "C283:396-411": {"ref":"C283:396-411","bytes":13369,"LF":16,"sha256_short12":"45a015b050d9","roles":["actual_input"]}
  "C283:413-417": {"ref":"C283:413-417","bytes":2926,"LF":5,"sha256_short12":"38b83578a9f7","roles":["actual_input"]}
  "C283:419-423": {"ref":"C283:419-423","bytes":3482,"LF":5,"sha256_short12":"cf282ad1a597","roles":["actual_input"]}
  "C283:425-429": {"ref":"C283:425-429","bytes":2991,"LF":5,"sha256_short12":"adaa6f734000","roles":["actual_input"]}
  "C283:469-477": {"ref":"C283:469-477","bytes":3230,"LF":9,"sha256_short12":"bde747baa709","roles":["actual_input"]}
  "CD:10-17": {"ref":"CD:10-17","bytes":155,"LF":8,"sha256_short12":"4f95892b15fe","roles":["actual_input"]}
  "CH:100-104": {"ref":"CH:100-104","bytes":102,"LF":5,"sha256_short12":"7c4c59fe41b7","roles":["actual_input"]}
  "CH:116-131": {"ref":"CH:116-131","bytes":244,"LF":16,"sha256_short12":"d55c24918140","roles":["actual_input"]}
  "CH:178-184": {"ref":"CH:178-184","bytes":243,"LF":7,"sha256_short12":"da1c95841f4b","roles":["actual_input"]}
  "CH:186-189": {"ref":"CH:186-189","bytes":65,"LF":3,"sha256_short12":"b55c2e46f26e","roles":["actual_input"]}
  "CH:30": {"ref":"CH:30","bytes":29,"LF":1,"sha256_short12":"9c87e4622ae6","roles":["actual_input"]}
  "CH:43-51": {"ref":"CH:43-51","bytes":214,"LF":9,"sha256_short12":"9d7f6bd274aa","roles":["navigation"]}
  "CP212:85-108": {"ref":"CP212:85-108","bytes":1956,"LF":24,"sha256_short12":"9800e3b53691","roles":["actual_input"]}
  "D211:8-16": {"ref":"D211:8-16","bytes":317,"LF":9,"sha256_short12":"194e534a04e9","roles":["actual_input"]}
  "D212:332-340": {"ref":"D212:332-340","bytes":3037,"LF":9,"sha256_short12":"34bea6725d0d","roles":["actual_input"]}
  "DC:108-129": {"ref":"DC:108-129","bytes":399,"LF":22,"sha256_short12":"de833f38c210","roles":["actual_input"]}
  "DC:412-424": {"ref":"DC:412-424","bytes":259,"LF":13,"sha256_short12":"955363ca25ca","roles":["navigation"]}
  "E212:721-728": {"ref":"E212:721-728","bytes":384,"LF":8,"sha256_short12":"e8c973a77dbf","roles":["actual_input"]}
  "ENO:18": {"ref":"ENO:18","bytes":40,"LF":1,"sha256_short12":"5ad3c59b34cb","roles":["actual_input"]}
  "ENO:22": {"ref":"ENO:22","bytes":49,"LF":1,"sha256_short12":"9f55e9d072e9","roles":["actual_input"]}
  "FS:158": {"ref":"FS:158","bytes":24,"LF":1,"sha256_short12":"68097115525d","roles":["actual_input"]}
  "FS:569": {"ref":"FS:569","bytes":18,"LF":1,"sha256_short12":"a79b1bd53699","roles":["actual_input"]}
  "FS:581": {"ref":"FS:581","bytes":19,"LF":1,"sha256_short12":"e8b91c512118","roles":["actual_input"]}
  "I212:142-148": {"ref":"I212:142-148","bytes":1270,"LF":7,"sha256_short12":"ee3450a0b1e0","published_lines":[235,241],"roles":["actual_input"]}
  "I212:169-175": {"ref":"I212:169-175","bytes":6666,"LF":7,"sha256_short12":"1c7bcdd57ebf","published_lines":[262,268],"roles":["actual_input"]}
  "I212:169-198": {"ref":"I212:169-198","bytes":15799,"LF":30,"sha256_short12":"0460ff400a7d","published_lines":[262,291],"roles":["actual_input"]}
  "I212:179-192": {"ref":"I212:179-192","bytes":3842,"LF":14,"sha256_short12":"9c10876b8914","published_lines":[272,285],"roles":["actual_input"]}
  "I212:194-196": {"ref":"I212:194-196","bytes":2933,"LF":3,"sha256_short12":"4587f89229f4","published_lines":[287,289],"roles":["actual_input"]}
  "I212:198": {"ref":"I212:198","bytes":2316,"LF":1,"sha256_short12":"c977d8e5341c","published_lines":[291,291],"roles":["actual_input"]}
  "I212:200-206": {"ref":"I212:200-206","bytes":1224,"LF":7,"sha256_short12":"a172683169c6","published_lines":[293,299],"roles":["actual_input"]}
  "I212:386": {"ref":"I212:386","bytes":149,"LF":1,"sha256_short12":"f88535bcf92d","published_lines":[479,479],"roles":["actual_input"]}
  "IN:238-244": {"ref":"IN:238-244","bytes":201,"LF":7,"sha256_short12":"e77bd1441b9c","roles":["actual_input"]}
  "IN:257-259": {"ref":"IN:257-259","bytes":33,"LF":3,"sha256_short12":"24b271eaf3db","roles":["actual_input"]}
  "IN:301-319": {"ref":"IN:301-319","bytes":438,"LF":19,"sha256_short12":"3dc2d25642ba","roles":["actual_input"]}
  "KD:5-12": {"ref":"KD:5-12","bytes":268,"LF":8,"sha256_short12":"80f564437763","roles":["actual_input"]}
  "KM:14-22": {"ref":"KM:14-22","bytes":395,"LF":9,"sha256_short12":"84d98361c29e","roles":["actual_input"]}
  "KO:59-77": {"ref":"KO:59-77","bytes":584,"LF":19,"sha256_short12":"b46a3960f8ea","roles":["actual_input"]}
  "LL:13-19": {"ref":"LL:13-19","bytes":144,"LF":7,"sha256_short12":"32898b06262b","roles":["actual_input"]}
  "LT:13-16": {"ref":"LT:13-16","bytes":57,"LF":4,"sha256_short12":"983043009a04","roles":["navigation"]}
  "LT:14": {"ref":"LT:14","bytes":18,"LF":1,"sha256_short12":"b40cc1c285d0","roles":["actual_input"]}
  "M212:179": {"ref":"M212:179","bytes":794,"LF":1,"sha256_short12":"0ec7f60665e6","roles":["actual_input"]}
  "M212:183": {"ref":"M212:183","bytes":794,"LF":1,"sha256_short12":"f751a3bdadd0","roles":["actual_input"]}
  "MAJ:19": {"ref":"MAJ:19","bytes":26,"LF":1,"sha256_short12":"a46edf23e170","roles":["actual_input"]}
  "MAP:108-128": {"ref":"MAP:108-128","bytes":465,"LF":21,"sha256_short12":"c6c09dc9306b","roles":["actual_input"]}
  "MAP:108-138": {"ref":"MAP:108-138","bytes":653,"LF":31,"sha256_short12":"139f12f0dab3","roles":["actual_input"]}
  "MAP:140-160": {"ref":"MAP:140-160","bytes":406,"LF":20,"sha256_short12":"dec1882a1290","roles":["actual_input"]}
  "MAP:23-41": {"ref":"MAP:23-41","bytes":308,"LF":19,"sha256_short12":"7545d0d6ba46","roles":["actual_input"]}
  "MAP:43-56": {"ref":"MAP:43-56","bytes":340,"LF":14,"sha256_short12":"23835a7444d2","roles":["actual_input"]}
  "MAP:43-76": {"ref":"MAP:43-76","bytes":705,"LF":34,"sha256_short12":"8b075dc54973","roles":["actual_input"]}
  "MAP:46-75": {"ref":"MAP:46-75","bytes":599,"LF":30,"sha256_short12":"8401b90ca9fe","roles":["actual_input"]}
  "OPT:38-43": {"ref":"OPT:38-43","bytes":181,"LF":6,"sha256_short12":"097ec61e1864","roles":["actual_input"]}
  "OPT:57-60": {"ref":"OPT:57-60","bytes":125,"LF":4,"sha256_short12":"724dc81e3810","roles":["actual_input"]}
  "T212:149-165": {"ref":"T212:149-165","bytes":2020,"LF":17,"sha256_short12":"223a44354475","roles":["actual_input"]}
  "T212:167-173": {"ref":"T212:167-173","bytes":654,"LF":7,"sha256_short12":"bbe9f01bc2cc","roles":["actual_input"]}
  "T212:194": {"ref":"T212:194","bytes":794,"LF":1,"sha256_short12":"0ec7f60665e6","roles":["actual_input"]}
  "T212:198": {"ref":"T212:198","bytes":794,"LF":1,"sha256_short12":"f751a3bdadd0","roles":["actual_input"]}
  "TTY:151": {"ref":"TTY:151","bytes":38,"LF":1,"sha256_short12":"1bc0e0dcf813","roles":["actual_input"]}
  "TTY:156-170": {"ref":"TTY:156-170","bytes":556,"LF":15,"sha256_short12":"0ea4f79e288b","roles":["actual_input"]}
  "TYP:104-105": {"ref":"TYP:104-105","bytes":62,"LF":2,"sha256_short12":"a96364ce9db6","roles":["actual_input"]}
  "TYP:28-32": {"ref":"TYP:28-32","bytes":100,"LF":5,"sha256_short12":"6da2a565398f","roles":["actual_input"]}
  "ULL:20-27": {"ref":"ULL:20-27","bytes":182,"LF":8,"sha256_short12":"54017a85a9cc","roles":["actual_input"]}
consumption_index:
  "480": {"key":null,"sources":[["C283:304-329","actual_input"],["CP212:85-108","actual_input"],["AD212:31-79","actual_input"],["AD212:84-92","actual_input"]]}
  "482": {"key":null,"sources":[["MAP:23-41","actual_input"],["MAP:43-76","actual_input"],["MAP:140-160","actual_input"],["CH:30","actual_input"],["CH:116-131","actual_input"],["CH:186-189","actual_input"],["TTY:151","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"],["MAP:108-138","actual_input"],["CH:100-104","actual_input"],["CH:178-184","actual_input"],["A:2996","actual_input"],["A:2997","actual_input"],["A:2399","actual_input"],["A:2608","actual_input"],["A:2641","actual_input"],["A:2964","actual_input"],["A:2974","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2403","actual_input"],["B:2604","actual_input"],["B:2635","actual_input"],["B:2944","actual_input"],["B:2952","actual_input"]]}
  "484": {"key":null,"sources":[["KD:5-12","actual_input"],["TYP:28-32","actual_input"],["TYP:104-105","actual_input"],["LL:13-19","actual_input"],["ULL:20-27","actual_input"],["OPT:38-43","actual_input"],["OPT:57-60","actual_input"],["KM:14-22","actual_input"],["CD:10-17","actual_input"],["KO:59-77","actual_input"],["MAP:23-41","actual_input"],["MAP:43-76","actual_input"],["MAP:140-160","actual_input"],["CH:30","actual_input"],["CH:116-131","actual_input"],["CH:186-189","actual_input"],["TTY:151","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"]]}
  "486": {"key":null,"sources":[["KD:5-12","actual_input"],["TYP:28-32","actual_input"],["TYP:104-105","actual_input"],["LL:13-19","actual_input"],["ULL:20-27","actual_input"],["OPT:38-43","actual_input"],["OPT:57-60","actual_input"],["KM:14-22","actual_input"],["CD:10-17","actual_input"],["KO:59-77","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"]]}
  "487": {"key":null,"sources":[["MAP:23-41","actual_input"],["MAP:43-76","actual_input"],["MAP:140-160","actual_input"],["CH:30","actual_input"],["CH:116-131","actual_input"],["CH:186-189","actual_input"],["TTY:151","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"],["KD:5-12","actual_input"],["TYP:28-32","actual_input"],["TYP:104-105","actual_input"],["LL:13-19","actual_input"],["ULL:20-27","actual_input"],["OPT:38-43","actual_input"],["OPT:57-60","actual_input"],["KM:14-22","actual_input"],["CD:10-17","actual_input"],["KO:59-77","actual_input"]]}
  "488": {"key":null,"sources":[["MAP:23-41","actual_input"],["MAP:43-76","actual_input"],["MAP:140-160","actual_input"],["CH:30","actual_input"],["CH:116-131","actual_input"],["CH:186-189","actual_input"],["TTY:151","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"],["CH:100-104","actual_input"],["CD:10-17","actual_input"],["KO:59-77","actual_input"]]}
  "489": {"key":null,"sources":[["C283:320-354","actual_input"],["CH:43-51","navigation"],["DC:412-424","navigation"]]}
  "491": {"key":null,"sources":[["C283:327-339","actual_input"],["MAP:23-41","actual_input"],["MAP:43-76","actual_input"],["MAP:140-160","actual_input"],["CH:30","actual_input"],["CH:116-131","actual_input"],["CH:186-189","actual_input"],["TTY:151","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"]]}
  "495": {"key":null,"sources":[["MAP:23-41","actual_input"],["MAP:43-76","actual_input"],["MAP:140-160","actual_input"],["CH:30","actual_input"],["CH:116-131","actual_input"],["CH:186-189","actual_input"],["TTY:151","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"],["A:2996","actual_input"],["A:2997","actual_input"],["A:1611","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:1617","actual_input"]]}
  "496": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2399","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2403","actual_input"],["MAP:46-75","actual_input"],["CH:116-131","actual_input"]]}
  "497": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2463","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2465","actual_input"],["MAP:46-75","actual_input"],["CH:116-131","actual_input"]]}
  "498": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2508","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2508","actual_input"],["MAP:46-75","actual_input"],["CH:116-131","actual_input"]]}
  "499": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2553","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2551","actual_input"],["MAP:46-75","actual_input"],["CH:116-131","actual_input"]]}
  "501": {"key":null,"sources":[["MAP:140-160","actual_input"],["MAP:108-128","actual_input"]]}
  "502": {"key":null,"sources":[["MAP:43-76","actual_input"],["CH:116-131","actual_input"],["A:2996","actual_input"],["A:2997","actual_input"],["A:2508","actual_input"],["A:2553","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2508","actual_input"],["B:2551","actual_input"]]}
  "504": {"key":null,"sources":[["C283:339-352","actual_input"],["MAP:108-138","actual_input"],["CH:100-104","actual_input"],["CH:178-184","actual_input"]]}
  "508": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3001","actual_input"],["A:3002","actual_input"],["A:3003","actual_input"],["A:3004","actual_input"],["A:3005","actual_input"],["A:3006","actual_input"],["A:3007","actual_input"],["A:3008","actual_input"],["A:3009","actual_input"],["A:2608","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2975","actual_input"],["B:2984","actual_input"],["B:2993","actual_input"],["B:3002","actual_input"],["B:3011","actual_input"],["B:3020","actual_input"],["B:3029","actual_input"],["B:3038","actual_input"],["B:3047","actual_input"],["B:2604","actual_input"]]}
  "509": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3010","actual_input"],["A:3011","actual_input"],["A:3012","actual_input"],["A:3013","actual_input"],["A:3014","actual_input"],["A:3015","actual_input"],["A:3016","actual_input"],["A:3017","actual_input"],["A:3018","actual_input"],["A:2641","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2976","actual_input"],["B:2985","actual_input"],["B:2994","actual_input"],["B:3003","actual_input"],["B:3012","actual_input"],["B:3021","actual_input"],["B:3030","actual_input"],["B:3039","actual_input"],["B:3048","actual_input"],["B:2635","actual_input"]]}
  "510": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3019","actual_input"],["A:3020","actual_input"],["A:3021","actual_input"],["A:3022","actual_input"],["A:3023","actual_input"],["A:3024","actual_input"],["A:3025","actual_input"],["A:3026","actual_input"],["A:3027","actual_input"],["A:2674","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2977","actual_input"],["B:2986","actual_input"],["B:2995","actual_input"],["B:3004","actual_input"],["B:3013","actual_input"],["B:3022","actual_input"],["B:3031","actual_input"],["B:3040","actual_input"],["B:3049","actual_input"],["B:2666","actual_input"]]}
  "511": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3028","actual_input"],["A:3029","actual_input"],["A:3030","actual_input"],["A:3031","actual_input"],["A:3032","actual_input"],["A:3033","actual_input"],["A:3034","actual_input"],["A:3035","actual_input"],["A:3036","actual_input"],["A:2707","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2978","actual_input"],["B:2987","actual_input"],["B:2996","actual_input"],["B:3005","actual_input"],["B:3014","actual_input"],["B:3023","actual_input"],["B:3032","actual_input"],["B:3041","actual_input"],["B:3050","actual_input"],["B:2697","actual_input"]]}
  "512": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3037","actual_input"],["A:3038","actual_input"],["A:3039","actual_input"],["A:3040","actual_input"],["A:3041","actual_input"],["A:3042","actual_input"],["A:3043","actual_input"],["A:3044","actual_input"],["A:3045","actual_input"],["A:2762","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2979","actual_input"],["B:2988","actual_input"],["B:2997","actual_input"],["B:3006","actual_input"],["B:3015","actual_input"],["B:3024","actual_input"],["B:3033","actual_input"],["B:3042","actual_input"],["B:3051","actual_input"],["B:2750","actual_input"]]}
  "513": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3046","actual_input"],["A:3047","actual_input"],["A:3048","actual_input"],["A:3049","actual_input"],["A:3050","actual_input"],["A:3051","actual_input"],["A:3052","actual_input"],["A:3053","actual_input"],["A:3054","actual_input"],["A:2811","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2980","actual_input"],["B:2989","actual_input"],["B:2998","actual_input"],["B:3007","actual_input"],["B:3016","actual_input"],["B:3025","actual_input"],["B:3034","actual_input"],["B:3043","actual_input"],["B:3052","actual_input"],["B:2797","actual_input"]]}
  "514": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3055","actual_input"],["A:3056","actual_input"],["A:3057","actual_input"],["A:3058","actual_input"],["A:3059","actual_input"],["A:3060","actual_input"],["A:3061","actual_input"],["A:3062","actual_input"],["A:3063","actual_input"],["A:2914","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2981","actual_input"],["B:2990","actual_input"],["B:2999","actual_input"],["B:3008","actual_input"],["B:3017","actual_input"],["B:3026","actual_input"],["B:3035","actual_input"],["B:3044","actual_input"],["B:3053","actual_input"],["B:2898","actual_input"]]}
  "515": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:3064","actual_input"],["A:3065","actual_input"],["A:3066","actual_input"],["A:3067","actual_input"],["A:3068","actual_input"],["A:3069","actual_input"],["A:3070","actual_input"],["A:3071","actual_input"],["A:3072","actual_input"],["A:2947","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2982","actual_input"],["B:2991","actual_input"],["B:3000","actual_input"],["B:3009","actual_input"],["B:3018","actual_input"],["B:3027","actual_input"],["B:3036","actual_input"],["B:3045","actual_input"],["B:3054","actual_input"],["B:2929","actual_input"]]}
  "517": {"key":null,"sources":[["MAP:108-138","actual_input"],["CH:100-104","actual_input"],["CH:178-184","actual_input"],["KD:5-12","actual_input"],["TYP:28-32","actual_input"],["TYP:104-105","actual_input"],["LL:13-19","actual_input"],["ULL:20-27","actual_input"],["OPT:38-43","actual_input"],["OPT:57-60","actual_input"],["KM:14-22","actual_input"],["CD:10-17","actual_input"],["KO:59-77","actual_input"]]}
  "518": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2608","actual_input"],["A:2641","actual_input"],["A:2707","actual_input"],["A:2762","actual_input"],["A:2914","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2604","actual_input"],["B:2635","actual_input"],["B:2697","actual_input"],["B:2750","actual_input"],["B:2898","actual_input"],["MAP:108-138","actual_input"],["CH:100-104","actual_input"],["CH:178-184","actual_input"]]}
  "519": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2811","actual_input"],["A:2947","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2797","actual_input"],["B:2929","actual_input"],["MAP:108-138","actual_input"],["CH:100-104","actual_input"],["CH:178-184","actual_input"]]}
  "521": {"key":null,"sources":[["C283:354","actual_input"],["MAP:23-41","actual_input"],["MAP:43-76","actual_input"],["MAP:140-160","actual_input"],["CH:30","actual_input"],["CH:116-131","actual_input"],["CH:186-189","actual_input"],["TTY:151","actual_input"],["TTY:156-170","actual_input"],["MAJ:19","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"]]}
  "523": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"],["A:2964","actual_input"],["A:2974","actual_input"],["B:2972","actual_input"],["B:2973","actual_input"],["B:2944","actual_input"],["B:2952","actual_input"],["FS:158","actual_input"],["ENO:18","actual_input"],["ENO:22","actual_input"],["CH:116-131","actual_input"],["MAP:43-56","actual_input"]]}
  "525": {"key":null,"sources":[["C283:356-376","actual_input"]]}
  "527": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "528": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "529": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "530": {"key":null,"sources":[["A:2996","actual_input"],["A:2997","actual_input"]]}
  "531": {"key":null,"sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "532": {"key":null,"sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "533": {"key":null,"sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "534": {"key":null,"sources":[["B:2972","actual_input"],["B:2973","actual_input"]]}
  "536": {"key":null,"sources":[["I212:169-198","actual_input"],["C283:378-429","actual_input"]]}
  "538": {"key":null,"sources":[["D211:8-16","actual_input"],["D212:332-340","actual_input"],["I212:169-175","actual_input"],["AD212:32-38","actual_input"],["AD212:90","actual_input"],["I212:386","actual_input"],["LT:14","actual_input"],["DC:108-129","actual_input"],["LT:13-16","navigation"]]}
  "540": {"key":null,"sources":[["C283:396-411","actual_input"],["I212:179-192","actual_input"],["IN:257-259","actual_input"],["IN:301-319","actual_input"]]}
  "544": {"key":null,"sources":[["A212:1270","actual_input"],["B212:1282","actual_input"],["A212:1658","actual_input"],["A212:1666","actual_input"],["B212:1689","actual_input"],["B212:1761","actual_input"],["IN:257-259","actual_input"]]}
  "545": {"key":null,"sources":[["A212:1303","actual_input"],["B212:1315","actual_input"],["A212:1673","actual_input"],["A212:1675","actual_input"],["B212:1735","actual_input"],["B212:1753","actual_input"],["IN:257-259","actual_input"]]}
  "546": {"key":null,"sources":[["A212:1344","actual_input"],["B212:1356","actual_input"],["A212:1683","actual_input"],["A212:1685","actual_input"],["B212:1736","actual_input"],["B212:1754","actual_input"],["IN:257-259","actual_input"]]}
  "547": {"key":null,"sources":[["A212:1392","actual_input"],["B212:1404","actual_input"],["A212:1693","actual_input"],["A212:1695","actual_input"],["B212:1737","actual_input"],["B212:1755","actual_input"],["IN:257-259","actual_input"]]}
  "548": {"key":null,"sources":[["A212:1445","actual_input"],["B212:1457","actual_input"],["A212:1698","actual_input"],["A212:1706","actual_input"],["B212:1693","actual_input"],["B212:1765","actual_input"],["IN:257-259","actual_input"]]}
  "549": {"key":null,"sources":[["A212:1485","actual_input"],["B212:1497","actual_input"],["A212:1713","actual_input"],["A212:1715","actual_input"],["B212:1739","actual_input"],["B212:1757","actual_input"],["IN:257-259","actual_input"]]}
  "550": {"key":null,"sources":[["A212:1545","actual_input"],["B212:1557","actual_input"],["A212:1718","actual_input"],["A212:1726","actual_input"],["B212:1695","actual_input"],["B212:1767","actual_input"],["IN:257-259","actual_input"]]}
  "551": {"key":null,"sources":[["A212:1592","actual_input"],["B212:1604","actual_input"],["A212:1733","actual_input"],["A212:1735","actual_input"],["B212:1741","actual_input"],["B212:1759","actual_input"],["IN:257-259","actual_input"]]}
  "552": {"key":null,"sources":[["A212:1256-1260","actual_input"],["A212:1657","actual_input"],["B212:1268-1272","actual_input"],["B212:1680","actual_input"],["C283:396-411","actual_input"],["I212:179-192","actual_input"],["IN:238-244","actual_input"],["IN:257-259","actual_input"],["IN:301-319","actual_input"],["BD:231-250","actual_input"]]}
  "554": {"key":null,"sources":[["C283:413-417","actual_input"],["I212:194-196","actual_input"],["IN:301-319","actual_input"],["BD:42-50","actual_input"]]}
  "558": {"key":null,"sources":[["A212:1607-1623","actual_input"],["B212:1619-1635","actual_input"],["C282:399-400","actual_input"],["C282:433-439","actual_input"],["IN:301-319","actual_input"],["BD:42-50","actual_input"]]}
  "559": {"key":null,"sources":[["A212:1624-1642","actual_input"],["B212:1636-1654","actual_input"],["C282:399-400","actual_input"],["C282:433-439","actual_input"],["IN:301-319","actual_input"],["BD:42-50","actual_input"]]}
  "560": {"key":null,"sources":[["A212:1643-1651","actual_input"],["B212:1655-1663","actual_input"],["C282:399-400","actual_input"],["C282:433-439","actual_input"],["IN:301-319","actual_input"],["BD:42-50","actual_input"]]}
  "561": {"key":null,"sources":[["A212:1607-1652","actual_input"],["B212:1619-1664","actual_input"],["M212:179","actual_input"],["M212:183","actual_input"],["T212:194","actual_input"],["T212:198","actual_input"],["I212:142-148","actual_input"],["I212:194-196","actual_input"]]}
  "563": {"key":null,"sources":[["C283:419-423","actual_input"],["T212:149-165","actual_input"],["I212:198","actual_input"],["BD:151-157","actual_input"],["BT:49-51","actual_input"],["FS:569","actual_input"],["FS:581","actual_input"],["TYP:104-105","actual_input"]]}
  "567": {"key":null,"sources":[["A212:1033","actual_input"],["B212:1045","actual_input"],["BD:153","actual_input"],["E212:721-728","actual_input"]]}
  "568": {"key":null,"sources":[["A212:1035","actual_input"],["B212:1047","actual_input"],["BD:154","actual_input"],["E212:721-728","actual_input"]]}
  "569": {"key":null,"sources":[["A212:1038","actual_input"],["B212:1050","actual_input"],["BD:155","actual_input"],["E212:721-728","actual_input"]]}
  "570": {"key":null,"sources":[["A212:1135","actual_input"],["B212:1147","actual_input"],["BD:153","actual_input"],["E212:721-728","actual_input"]]}
  "571": {"key":null,"sources":[["A212:1137","actual_input"],["B212:1149","actual_input"],["BD:154","actual_input"],["E212:721-728","actual_input"]]}
  "572": {"key":null,"sources":[["A212:1140","actual_input"],["B212:1152","actual_input"],["BD:155","actual_input"],["E212:721-728","actual_input"]]}
  "573": {"key":null,"sources":[["A212:1237","actual_input"],["B212:1249","actual_input"],["BD:153","actual_input"],["E212:721-728","actual_input"]]}
  "574": {"key":null,"sources":[["A212:1239","actual_input"],["B212:1251","actual_input"],["BD:154","actual_input"],["E212:721-728","actual_input"]]}
  "575": {"key":null,"sources":[["A212:1242","actual_input"],["B212:1254","actual_input"],["BD:155","actual_input"],["E212:721-728","actual_input"]]}
  "576": {"key":null,"sources":[["T212:149-165","actual_input"],["T212:167-173","actual_input"],["A212:1028-1039","actual_input"],["A212:1130-1141","actual_input"],["A212:1232-1243","actual_input"],["B212:1040-1051","actual_input"],["B212:1142-1153","actual_input"],["B212:1244-1255","actual_input"]]}
  "578": {"key":null,"sources":[["I212:200-206","actual_input"],["C283:425-429","actual_input"],["C283:469-477","actual_input"]]}
---

# 字符设备号范围登记与按号查找

同一字符设备号先命中宽范围，登记单号后优先命中单号。宽范围跨两个主号，两个数组项返回同一个内嵌对象。分配失败和保留号分流保留各自写入时点。

## 设备号与结点

dev_t → __kernel_dev_t → u32 → __u32 → unsigned int。LP64 夹具中 int/unsigned int 为 32 位，unsigned long 为 64 位。MINORBITS=20，M=1048575=0xfffff。TTY 的 MKDEV 实参来自整数宏和 0/1，移位结果仍在有符号 32 位内。Wide/Alias 的 u 夹具按 32 位无符号运算。MAJOR 右移后显转 unsigned int。
cdev_add 的 count 是无符号 32 位，传入映射函数时转换为无符号 64 位 range。dev + range − 1 在该无符号宽度计算后再拆主号。n 是两个 MAJOR 的差加一。所列 n 均小于 255。S1 两项各存同一区间及 data，数组下标不同。
D.probes[j] 是槽，&D.probes[j] 是槽址，槽值是 probe_s *。P(登记名,h) 是实际数组项，&P(...).next 是其后继指针槽。data 提供 cdev_s 身份，exact_match 返回同一对象内 kobj 的地址。
定位窗口 chrdev_open 与 vfs_caches_init 用来找到生产调用点。本批夹具从合同指定入口开始。

## S　登记和槽快照

| 步 | 起止设备号，十进制 / 十六进制 | n 与主号 | 改变的槽链 | 返回 |
| --- | --- | --- | --- | --- |
| S0 | 初始共用 B0，dev=1 | 两次成功分配 | 0…254 各存同一 B0，B0.next=NULL，data=NULL，get=base_probe | kobj_map_init 得 D，chrdev_init 为 void |
| S1 | 5242878 / 0x4ffffe → 5242882 / 0x500002 | 2，[4, 5] | D.probes[4]: P(Wide,0) → B0；D.probes[5]: P(Wide,1) → B0 | int map=0、cdev_add=0 |
| S2 | 5242880 / 0x500000 → 5242880 / 0x500000 | 1，[5, 5] | D.probes[5]: P(tty_cdev,0) → P(Wide,1) → B0 | int map=0、cdev_add=0 |
| S3 | 5242881 / 0x500001 → 5242881 / 0x500001 | 1，[5, 5] | D.probes[5]: P(console_cdev,0) → P(tty_cdev,0) → P(Wide,1) → B0 | int map=0、cdev_add=0 |
| S4 | 272629767 / 0x10400007 → 272629768 / 0x10400008 | 1，[260, 260] | D.probes[5]: P(console_cdev,0) → P(tty_cdev,0) → P(Alias,0) → P(Wide,1) → B0 | int map=0、cdev_add=0 |

初始化的 ~0 先是 int −1，赋给 unsigned long 后是 2⁶⁴−1。查询的 ~0UL 从表达式开始即为 unsigned long。B0.dev=1，右端表达式中加法先环回零、减一再回到 2⁶⁴−1。B0 的秩为 2⁶⁴−2。实体 B0 只有一份，255 项存放的是其地址。
每次成功 kmalloc 的大小为 n × sizeof(probe_s)。首循环写入各项的 get/dev/range/data，p 到达尾后一位。次循环 p -= n 回到首项，按主号模 255 取槽，原结点的 range 严格小于新 range 才沿后继槽走。接着先写新结点 next，再写选中的槽。S3 的 console 单号在等长 tty 之前。S4 的主号 260 进入槽 5，完整号的区间仍属于 260。

## W　独立查询

| 案 | 快照，主号:次号 | dev 十进制 / 十六进制 | 桶 / 选中 probe | 顶层 kobj_s * | out 前→后 | 遍历次数 A/B |
| --- | --- | --- | --- | --- | --- | ---: |
| W01 | S1，5:0 | 5242880 / 0x500000 | &D.probes[5] / P(Wide,1) | &Wide.kobj | −7→2 | 5/5 |
| W02 | S2，5:0 | 5242880 / 0x500000 | &D.probes[5] / P(tty_cdev,0) | &tty_cdev.kobj | −7→0 | 5/5 |
| W03 | S3，5:1 | 5242881 / 0x500001 | &D.probes[5] / P(console_cdev,0) | &console_cdev.kobj | −7→0 | 5/5 |
| W04 | S4，5:2 | 5242882 / 0x500002 | &D.probes[5] / P(Wide,1) | &Wide.kobj | −7→4 | 11/11 |
| W05 | S4，260:8 | 272629768 / 0x10400008 | &D.probes[5] / P(Alias,0) | &Alias.kobj | −7→1 | 9/9 |
| W06 | S4，5:3 | 5242883 / 0x500003 | &D.probes[5] / B0 | NULL | −7→5242882 | 24/24 |
| W07 | S4，4:1048574 | 5242878 / 0x4ffffe | &D.probes[4] / P(Wide,0) | &Wide.kobj | −7→0 | 5/5 |
| W08 | S0，0:0 | 0 / 0x0 | &D.probes[0] / 未调用 | NULL | −7→-7 | 4/4 |

查询先做 32 位左端比较。左端已排除时，右端和秩均未求值。其余结点以提升到无符号 64 位的右端式比较。命中区间后才比较 range − 1 和 best。可以改进时依次读 data、get，写 best，再将 dev − p->dev 的 32 位无符号结果转换为 int 写给 out，最后调用回调。
W01/W02 查同号。W01 用 Wide 第二项并得偏移 2，W02 用 tty 并得偏移 0。W04/W07 分别用 Wide 第二项和第一项，返回同一个 &Wide.kobj。W05 也在槽 5，按完整设备号选 Alias，偏移 1。
W06 首趟依次检查 console、tty、Alias、Wide、B0。Alias 左端已排除，跳过右端。B0 覆盖该号，写 best=2⁶⁴−2、out=5242882，底回调返空。第二趟重新取槽 5 的同一个头，复用 best 与 out。到 B0 时相同秩满足 >=，从 break 和顶层 NULL 返回。W08 的 dev=0 被 B0 的左端 1 排除，沿 next 到 NULL，循环耗尽后返回，out 仍为 −7。

## C　直接入口的普通对照

C01 从 S4 独立副本进入，F 的 (dev,count) 为 (9437191,7)。先写 (0,1)，到保留号返回 int −16。映射层及分配未到达，255 个槽保持。C02 也从 S4 独立进入，G 从 (9437191,7) 写为 (8388611,2)，在映射层 kmalloc 边界返 NULL，映射层与顶层各返 int −12，插入循环未到达。

## 新两图与事件口径

A 图全量 72/43/29/68，W04/W06/W08 样本 27/17/10/39。按 E1–E9 实遍历为 8/1/22/14/8/1/7/6/1，重复 25 次，零格中源已达 25 个、未达 4 个。FOUND 6，NULL_RETURN 2，孤点 0。
A S 组 5 案，事件行/实到 982/981，入口 5，内部调用/返 5/5，分配边界调用/返 6/6，顶层返 5，读/写/等值写 19/611/0，条件实测/未测 306/0。
A W 组 8 案，事件行/实到 332/328，入口 8，内部调用/返 7/7，分配边界调用/返 0/0，顶层返 8，读/写/等值写 99/72/0，条件实测/未测 78/4。
A C 组 2 案，事件行/实到 26/24，入口 2，内部调用/返 1/1，分配边界调用/返 1/1，顶层返 2，读/写/等值写 0/7/0，条件实测/未测 5/0。
B 图全量 72/43/29/68，W04/W06/W08 样本 27/17/10/39。按 E1–E9 实遍历为 8/1/22/14/8/1/7/6/1，重复 25 次，零格中源已达 25 个、未达 4 个。FOUND 6，NULL_RETURN 2，孤点 0。
B S 组 5 案，事件行/实到 982/981，入口 5，内部调用/返 5/5，分配边界调用/返 6/6，顶层返 5，读/写/等值写 19/611/0，条件实测/未测 306/0。
B W 组 8 案，事件行/实到 332/328，入口 8，内部调用/返 7/7，分配边界调用/返 0/0，顶层返 8，读/写/等值写 99/72/0，条件实测/未测 78/4。
B C 组 2 案，事件行/实到 26/24，入口 2，内部调用/返 1/1，分配边界调用/返 1/1，顶层返 2，读/写/等值写 0/7/0，条件实测/未测 5/0。

## 旧文档的补正候选

R211-02 的 dput 直接依据是完整 L108–129。三处锚类型用 LT L14 的成员声明，L13–16 用于结构定位。212 两图各声明四处导航，旧索引把它们列为直接输入。E 保留旧格、角色及逐处实核。R211-03 的 D211 作者字段位于 L8/9，L10 是型号，旧引用只取 L10。D 按事实层保留签署身份、原字和时间。212 内层在公开裁定中的偏移为 +93。

### R212-01　八案实际返回归边

| 案 | 应归边新范围 | 外层边新范围 | find_inode_fast 实际返回 | 游标和成员 |
| --- | --- | --- | --- | --- |
| W01 | E2 [20, 23] | E10 [24, 28] | inode_s * NULL（事件 23） | 成员 H，游标 anchor comparison only; no inode object |
| W02 | E7 [23, 25] | E9 [26, 38] | inode_s * I0（事件 25） | 成员 N0，游标 I0 |
| W03 | E7 [23, 25] | E9 [26, 38] | inode_s * I0（事件 25） | 成员 N0，游标 I0 |
| W04 | E7 [30, 32] | E9 [33, 45] | inode_s * I1（事件 32） | 成员 N1，游标 I1 |
| W05 | E2 [34, 37] | E10 [38, 42] | inode_s * NULL（事件 37） | 成员 H，游标 anchor comparison only; no inode object |
| W06 | E7 [30, 32] | E9 [33, 45] | inode_s * I1（事件 32） | 成员 N1，游标 I1 |
| W07 | E2 [41, 44] | E10 [45, 49] | inode_s * NULL（事件 44） | 成员 H，游标 anchor comparison only; no inode object |
| W08 | E7 [37, 39] | E9 [40, 52] | inode_s * I2（事件 39） | 成员 N2，游标 I2 |
旧 W01 初始 E1 从 H.next 读到 NR 的地址，再恢复实际 inode_s * R。终止位置是头锚 H，仅做成员地址比较。此处没有实体 inode。后续由 ilookup 接收并返回内层结果，块设备包装器另作处置。归边补正移动 E2/E7 缺少的连续动作，八案的技术返回和各边取次保持。

### R212-02　夹具入口、内部调用与两层返回

| 案 | 独立入口及实参 | 内部调用 | 内层返回 | 顶层返回 |
| --- | --- | --- | --- | --- |
| C01 | ilookup(Sempty, 8388608) | find_inode_fast（IN:307） | inode_s * NULL | inode_s * NULL |
| C02 | ilookup(Sother, 8388608) | find_inode_fast（IN:307） | inode_s * Ix | inode_s * Ix |
| C03 | I_BDEV(I1) | BDEV_I（BD:49） | bdev_inode_s * E1 | blk_dev_s * A1 |
旧 A、B C 组各 36 行，其中 34 行实到、2 项未测。旧 4 个 call 行含一次 direct 的 I_BDEV 入口。按同类动作重计，两图各是 3/3/3/3 个夹具入口、内部调用、内部返回和顶层返回。旧 M/T 保留原视图。

### R212-03　逐案三字段发布顺序

| 步与设备号 | 序号 | 对象.字段 | 类型 | 前值→后值 |
| --- | ---: | --- | --- | --- |
| S3 (8,0) | 1 | A0.bd_dev | dev_t | (dev_t)0 → (dev_t)8388608 |
| S3 (8,0) | 2 | I0.i_rdev | dev_t | (dev_t)0 → (dev_t)8388608 |
| S3 (8,0) | 3 | I0.i_ino | unsigned long | (unsigned long)0 → (unsigned long)8388608 |
| S5 (8,1) | 1 | A1.bd_dev | dev_t | (dev_t)0 → (dev_t)8388609 |
| S5 (8,1) | 2 | I1.i_rdev | dev_t | (dev_t)0 → (dev_t)8388609 |
| S5 (8,1) | 3 | I1.i_ino | unsigned long | (unsigned long)0 → (unsigned long)8388609 |
| S7 (8,16) | 1 | A2.bd_dev | dev_t | (dev_t)0 → (dev_t)8388624 |
| S7 (8,16) | 2 | I2.i_rdev | dev_t | (dev_t)0 → (dev_t)8388624 |
| S7 (8,16) | 3 | I2.i_ino | unsigned long | (unsigned long)0 → (unsigned long)8388624 |
分配后的三字段零值与登记写入分开。S3 环为 R I0，S5 为 R I0 I1，S7 为 R I0 I1 I2。每步只对当次对象赋这三处值，环及其余设备的字段取原状态。T212 L149 的原字段指代仍可在原件查看。

结论限于固定源码和夹具的普通值。五项待独立判定。技术待证本轮新增 U213-01。完整本地 P9 与项目运行均为 NOT_RUN。
