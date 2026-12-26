---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215"
batch: 215
record_type: "bounded_source_analysis"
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
P6: "0/0/0"
D00: ["R211-02","R214-01","R214-02"]
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml","mykernel/drivers/ata/myos_libata.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot","mykernel/block/bdev.c","mykernel/include/linux/block/blk_types.h","agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md","agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md","agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md","agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md","mykernel/drivers/base/core.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md","mykernel/include/uapi/asm-generic/errno-base.h","mykernel/include/linux/kernel/err.h","mykernel/include/linux/fs/fs.h","mykernel/block/genhd.c","mykernel/include/linux/block/genhd.h","snapshots/window-211-215/round-214/reviewer-notes/original.md","mykernel/include/linux/kernel/kdev_t.h","mykernel/include/linux/kernel/asm-generic/int-ll64.h","mykernel/block/part_core.c","mykernel/include/uapi/asm-generic/posix_types.h","mykernel/include/linux/kernel/types.h","mykernel/include/uapi/asm-generic/int-ll64.h"]
source_index_note: "键对应本件实际物理行。源窗数组依次为字节、LF、含末 LF 的 SHA-256 短 12。来源数组依次为源窗、用途编号、可选字段。独审内嵌源行按实际偏移换算。"
source_versions:
  "A": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"e4e68921edce","bytes":198386,"LF":997,"sha256_short12":"ebb26c94906d","kind":"same_author_frozen_bytes"}
  "ATA": {"path":"mykernel/drivers/ata/myos_libata.c","version":"a039d9803ade","git_blob_of_bytes_short12":"a0e718a2336a","bytes":11333,"LF":451,"sha256_short12":"6d45c66d746b","kind":"fixed_git_blob"}
  "B": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"4df985434574","bytes":205773,"LF":966,"sha256_short12":"563ce91fd1d7","kind":"same_author_frozen_bytes"}
  "BD": {"path":"mykernel/block/bdev.c","version":"a039d9803ade","git_blob_of_bytes_short12":"8f675b9d5573","bytes":9504,"LF":383,"sha256_short12":"3f5fe8bc1c48","kind":"fixed_git_blob"}
  "BT": {"path":"mykernel/include/linux/block/blk_types.h","version":"a039d9803ade","git_blob_of_bytes_short12":"a376f0aed591","bytes":17648,"LF":543,"sha256_short12":"7b9303e8ab77","kind":"fixed_git_blob"}
  "C251": {"path":"agent-workspace/lead/MYOS2-LEAD-002/251-kernel-device-number-fields-contract.md","version":"00e629e46a3a","git_blob_of_bytes_short12":"09d94413b4d8","bytes":40217,"LF":396,"sha256_short12":"1af29e9f1ae5","kind":"fixed_git_blob"}
  "C258": {"path":"agent-workspace/lead/MYOS2-LEAD-002/258-kernel-ata-identify-capacity-contract.md","version":"00e629e46a3a","git_blob_of_bytes_short12":"fe76ea68b23b","bytes":35453,"LF":264,"sha256_short12":"414671a75c22","kind":"fixed_git_blob"}
  "C282": {"path":"agent-workspace/lead/MYOS2-LEAD-002/282-kernel-block-device-inode-lookup-contract.md","version":"00e629e46a3a","git_blob_of_bytes_short12":"83f0730afa2f","bytes":94862,"LF":557,"sha256_short12":"50c5ac27e4a7","kind":"fixed_git_blob"}
  "C285": {"path":"agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md","version":"37b5348b63c1","git_blob_of_bytes_short12":"88b176c2957b","bytes":70049,"LF":1040,"sha256_short12":"cdad2bb81e0c","kind":"fixed_git_blob"}
  "DEV": {"path":"mykernel/drivers/base/core.c","version":"a039d9803ade","git_blob_of_bytes_short12":"8c270d2f2e7e","bytes":7471,"LF":259,"sha256_short12":"44aa9cbca770","kind":"fixed_git_blob"}
  "E": {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md","version":"215 作者本次冻结候选","git_blob_of_bytes_short12":"ae77a65ab32c","bytes":1188993,"LF":4772,"sha256_short12":"4c47b32963b6","kind":"same_author_frozen_bytes"}
  "ENO": {"path":"mykernel/include/uapi/asm-generic/errno-base.h","version":"a039d9803ade","git_blob_of_bytes_short12":"8705e60aee51","bytes":1665,"LF":42,"sha256_short12":"14ba3fde1b5a","kind":"fixed_git_blob"}
  "ERR": {"path":"mykernel/include/linux/kernel/err.h","version":"a039d9803ade","git_blob_of_bytes_short12":"7cef4a3857f9","bytes":1620,"LF":71,"sha256_short12":"857d62af480e","kind":"fixed_git_blob"}
  "FS": {"path":"mykernel/include/linux/fs/fs.h","version":"a039d9803ade","git_blob_of_bytes_short12":"fe527991618b","bytes":121597,"LF":3508,"sha256_short12":"a05313d1cfc5","kind":"fixed_git_blob"}
  "GH": {"path":"mykernel/block/genhd.c","version":"a039d9803ade","git_blob_of_bytes_short12":"605a982b099a","bytes":4742,"LF":203,"sha256_short12":"4ef990e4073b","kind":"fixed_git_blob"}
  "GHd": {"path":"mykernel/include/linux/block/genhd.h","version":"a039d9803ade","git_blob_of_bytes_short12":"6d9b3ba5295b","bytes":8712,"LF":291,"sha256_short12":"4e3a69a47149","kind":"fixed_git_blob"}
  "I214": {"path":"snapshots/window-211-215/round-214/reviewer-notes/original.md","version":"留存原件","git_blob_of_bytes_short12":"9e2f771842d1","bytes":46221,"LF":339,"sha256_short12":"d3e6b8bd40ba","kind":"retained_bytes","published_sha256_short12":"1048e946d243","published_path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-HLIST-MEMBERSHIP-214-review.md","published_version":"37b5348b63c1","published_line_offset":91}
  "KD": {"path":"mykernel/include/linux/kernel/kdev_t.h","version":"a039d9803ade","git_blob_of_bytes_short12":"bf05dd06471e","bytes":2075,"LF":82,"sha256_short12":"36d955513261","kind":"fixed_git_blob"}
  "LL": {"path":"mykernel/include/linux/kernel/asm-generic/int-ll64.h","version":"a039d9803ade","git_blob_of_bytes_short12":"101d49bbd30f","bytes":906,"LF":41,"sha256_short12":"e169e4f1c4f8","kind":"fixed_git_blob"}
  "PC": {"path":"mykernel/block/part_core.c","version":"a039d9803ade","git_blob_of_bytes_short12":"0fd1d52241a7","bytes":7084,"LF":293,"sha256_short12":"59967c4e1245","kind":"fixed_git_blob"}
  "POS": {"path":"mykernel/include/uapi/asm-generic/posix_types.h","version":"a039d9803ade","git_blob_of_bytes_short12":"0246766d9a75","bytes":2559,"LF":101,"sha256_short12":"7777dfce7eee","kind":"fixed_git_blob"}
  "TYP": {"path":"mykernel/include/linux/kernel/types.h","version":"a039d9803ade","git_blob_of_bytes_short12":"ef531baa8317","bytes":6524,"LF":240,"sha256_short12":"455ddf978d1c","kind":"fixed_git_blob"}
  "ULL": {"path":"mykernel/include/uapi/asm-generic/int-ll64.h","version":"a039d9803ade","git_blob_of_bytes_short12":"14802a5ae5f4","bytes":874,"LF":38,"sha256_short12":"99eec9bd74a3","kind":"fixed_git_blob"}
source_ranges:
  "A:575": [279,1,"63fb77f41b2f"]
  "A:579": [1905,1,"116c72fa0db7"]
  "A:609": [228,1,"6926fb627b7d"]
  "A:611": [164,1,"2d920eb3c8ef"]
  "A:612": [113,1,"9ecdc7a4460f"]
  "A:613": [135,1,"09b6af80dcb1"]
  "A:614": [133,1,"93214881cdf2"]
  "A:618": [1902,1,"38342f97415e"]
  "A:635": [294,1,"e55c5e168c8d"]
  "A:637": [164,1,"a97bafb57a37"]
  "A:638": [113,1,"9ecdc7a4460f"]
  "A:639": [135,1,"0c1bd2c25115"]
  "A:640": [133,1,"93214881cdf2"]
  "A:644": [1904,1,"e55400d61523"]
  "A:674": [306,1,"fbd5a6d7f3ea"]
  "A:676": [165,1,"ccfff5255670"]
  "A:677": [113,1,"9ecdc7a4460f"]
  "A:678": [136,1,"38476f442f7c"]
  "A:679": [133,1,"93214881cdf2"]
  "A:683": [1911,1,"3b73bf3a510a"]
  "A:715": [230,1,"80013c6951d2"]
  "A:717": [172,1,"51ce8ee6be84"]
  "A:718": [258,1,"4a6ab419a4a8"]
  "A:719": [130,1,"d05b03cb00b2"]
  "A:720": [134,1,"894d86da5195"]
  "A:721": [135,1,"1593fc68e9f0"]
  "A:722": [140,1,"d97ff3d2c64b"]
  "A:727": [1896,1,"de2f01749b1b"]
  "A:744": [317,1,"d4c1dcfe1a40"]
  "A:746": [182,1,"0fb72bdfb4d5"]
  "A:747": [270,1,"3347c1f089c5"]
  "A:748": [142,1,"417ae2c3f0ce"]
  "A:749": [134,1,"894d86da5195"]
  "A:750": [145,1,"60a074cde163"]
  "A:751": [140,1,"d97ff3d2c64b"]
  "A:756": [1982,1,"02b1ca1112ec"]
  "A:788": [296,1,"6731bac896e5"]
  "A:790": [172,1,"201c2b4b4bff"]
  "A:791": [260,1,"298c5391b8ad"]
  "A:792": [131,1,"27241f7fdf87"]
  "A:793": [134,1,"894d86da5195"]
  "A:794": [135,1,"deb9d3b4bb40"]
  "A:795": [140,1,"d97ff3d2c64b"]
  "A:800": [1912,1,"cdb42428a6fb"]
  "A:830": [312,1,"703755066c02"]
  "A:832": [172,1,"f7a2a9a8cf39"]
  "A:833": [261,1,"d7e831e5cc32"]
  "A:834": [133,1,"296e7416d9f9"]
  "A:835": [134,1,"894d86da5195"]
  "A:836": [135,1,"cd00d18480f0"]
  "A:837": [140,1,"d97ff3d2c64b"]
  "A:838": [164,1,"3a8bf20ff02d"]
  "A:839": [113,1,"69bd263ed696"]
  "A:840": [134,1,"5066c9f62646"]
  "A:841": [134,1,"c7f030ced1aa"]
  "A:847": [1905,1,"be74401b4827"]
  "A:965": [1876,1,"569601852a0f"]
  "A:966": [1878,1,"a2d5e86e85fc"]
  "A:967": [1908,1,"e6015d5f9c30"]
  "A:968": [1882,1,"4a9582e1a415"]
  "A:969": [1908,1,"cfcefd451254"]
  "A:970": [1885,1,"5cececfa29b5"]
  "A:971": [1885,1,"5ab2fc15fafb"]
  "A:977": [195,1,"9f65f3b0ffca"]
  "A:978": [171,1,"bd416e4cd65b"]
  "A:979": [180,1,"c66555fbd6b0"]
  "A:980": [113,1,"fb86dd13a7f5"]
  "A:981": [137,1,"97c86f4654b1"]
  "A:982": [161,1,"050f6bc191a1"]
  "A:983": [163,1,"798b0cb88c25"]
  "A:984": [153,1,"00082472412e"]
  "A:985": [131,1,"2ae82a6e5a14"]
  "A:986": [229,1,"f9c200ca3bce"]
  "A:987": [129,1,"1fd170524a7b"]
  "A:988": [111,1,"0ad665396b0e"]
  "A:989": [133,1,"9949e136a7bc"]
  "A:990": [128,1,"8fd0c538ed06"]
  "A:991": [141,1,"c7dfbf877f62"]
  "A:997": [749,1,"55124526a8e1"]
  "ATA:317": [36,1,"ae1ffbb56261"]
  "ATA:415-419": [92,5,"7091a7aa13d1"]
  "B:566": [281,1,"1693aa8299b1"]
  "B:568": [1916,1,"474fc4cd4041"]
  "B:596": [230,1,"a98aad0c30ff"]
  "B:597": [177,1,"77342780bbab"]
  "B:598": [126,1,"895339b2c870"]
  "B:599": [148,1,"37c1e676cc1c"]
  "B:600": [146,1,"acc2f5eee82d"]
  "B:603": [1913,1,"30f2d2ae2797"]
  "B:618": [296,1,"b2212dfbac72"]
  "B:619": [177,1,"8d0c0e905783"]
  "B:620": [126,1,"de7d3e2cc5b8"]
  "B:621": [148,1,"1d81c7fa3873"]
  "B:622": [146,1,"489d3ad8639a"]
  "B:625": [1915,1,"0c2ad1ba3949"]
  "B:653": [308,1,"169e653e4929"]
  "B:654": [178,1,"8a9e0c5d331f"]
  "B:655": [126,1,"631ea70ca905"]
  "B:656": [149,1,"2aa9fa63385d"]
  "B:657": [146,1,"57740becc512"]
  "B:660": [1922,1,"999a6788b9bb"]
  "B:690": [232,1,"c24697d39a25"]
  "B:691": [185,1,"67ea25b36c29"]
  "B:692": [271,1,"b4d8435fccc7"]
  "B:693": [143,1,"b5c009a1e8a7"]
  "B:694": [147,1,"d437f99fa7f3"]
  "B:695": [148,1,"cd7e998ffe02"]
  "B:696": [153,1,"04ca639f8360"]
  "B:700": [1907,1,"ecd02bbf975a"]
  "B:715": [319,1,"0a03ba89eb72"]
  "B:716": [195,1,"83b6a337d255"]
  "B:717": [283,1,"c8cbd7b60774"]
  "B:718": [155,1,"2f18c619c62e"]
  "B:719": [147,1,"ae6283b864bd"]
  "B:720": [158,1,"fd45421d7b81"]
  "B:721": [153,1,"3f1b38563c44"]
  "B:725": [1993,1,"78b19b3f0653"]
  "B:755": [298,1,"6520e2e027d6"]
  "B:756": [185,1,"478d318490d0"]
  "B:757": [273,1,"cd9d672d23b8"]
  "B:758": [144,1,"0f0a9707d6b8"]
  "B:759": [147,1,"1a6b1a18827a"]
  "B:760": [148,1,"5862acc4b564"]
  "B:761": [153,1,"7fed8bc2821e"]
  "B:765": [1923,1,"94bc0f97c708"]
  "B:793": [314,1,"5845ad9376b9"]
  "B:794": [185,1,"3890a388fc91"]
  "B:795": [274,1,"66a479bc037e"]
  "B:796": [146,1,"626242462a81"]
  "B:797": [147,1,"b3d4b411f8b8"]
  "B:798": [148,1,"f8385e163b04"]
  "B:799": [153,1,"c52a5fbc2f8b"]
  "B:800": [177,1,"67c630ef77c4"]
  "B:801": [126,1,"2e2daccf734d"]
  "B:802": [147,1,"eac12b46de98"]
  "B:803": [147,1,"372d5f1b1fc1"]
  "B:808": [1916,1,"69330524e399"]
  "B:936": [1887,1,"b37f97370212"]
  "B:937": [1889,1,"fd707749a72d"]
  "B:938": [1919,1,"f5128dbe2a92"]
  "B:939": [1893,1,"171388d89736"]
  "B:940": [1919,1,"3eeb3927e7cd"]
  "B:941": [1896,1,"98b4cd3285aa"]
  "B:942": [1896,1,"c44acaec4646"]
  "B:946": [204,1,"198371e83e33"]
  "B:947": [180,1,"0e85305e17c6"]
  "B:948": [189,1,"93ac2ca089f7"]
  "B:949": [122,1,"af5ed76a954d"]
  "B:950": [146,1,"87de1322bc2c"]
  "B:951": [170,1,"fd24b85878a9"]
  "B:952": [172,1,"f6c2f4d72bba"]
  "B:953": [162,1,"ac386c63efff"]
  "B:954": [140,1,"319d72e5bd7e"]
  "B:955": [238,1,"d43efba91e40"]
  "B:956": [138,1,"bf8f31fae115"]
  "B:957": [120,1,"0b801d547181"]
  "B:958": [142,1,"bb4ee0138cc2"]
  "B:959": [137,1,"b596fabbebf9"]
  "B:960": [150,1,"faecac346e55"]
  "B:965": [753,1,"404dfac63619"]
  "BD:153-155": [82,3,"5671196eb9e7"]
  "BD:292-294": [71,3,"8b8692da6505"]
  "BD:337": [14,1,"361e85184799"]
  "BT:32-37": [128,6,"96507c7cef8d"]
  "BT:43-54": [357,12,"bcf717e45ae1"]
  "BT:44-45": [54,2,"a2b6478a335e"]
  "BT:51": [38,1,"3015f5c22f7a"]
  "C251:275-283": [745,9,"e0f7dd8386fa"]
  "C258:158-160": [662,3,"b31922acc0bf"]
  "C282:408-420": [3054,13,"e87dce28e7c4"]
  "C285:817": [667,1,"21b84ef2c3e6"]
  "C285:821": [613,1,"ceb9bbe5a1ba"]
  "C285:823": [654,1,"8b0e2648fc3b"]
  "C285:836": [618,1,"1aa1dc12401f"]
  "C285:859-977": [18948,119,"d5b67fc4b0e6"]
  "DEV:145-147": [42,3,"34630fae747a"]
  "DEV:65-67": [54,3,"3d69faf93266"]
  "DEV:77-89": [241,13,"d95cc45eef47"]
  "DEV:99-109": [242,11,"b999a4fdca67"]
  "E:4172": [2560,1,"4f91c8d7771f"]
  "E:4173": [2570,1,"7f10f656de0d"]
  "E:4174": [2570,1,"c6066ef19bec"]
  "E:4175": [2560,1,"66083be8e49a"]
  "ENO:12": [50,1,"ea7ca1d6c9f1"]
  "ENO:28": [43,1,"e4a274862462"]
  "ERR:15": [24,1,"f8151a101a23"]
  "ERR:18-20": [92,3,"ca7c2d0feeff"]
  "ERR:26-29": [77,4,"cd5ac27293a0"]
  "ERR:31-34": [76,4,"12404dc0d5c9"]
  "ERR:36-39": [90,4,"fefdb1eea752"]
  "FS:569": [18,1,"a79b1bd53699"]
  "FS:581-582": [39,2,"3665b57d8a76"]
  "FS:582": [20,1,"ed0f485ce4c9"]
  "FS:61": [45,1,"be0e88b1f435"]
  "FS:801-803": [85,3,"5493aadb199c"]
  "GH:108": [54,1,"8e6452ddcb77"]
  "GH:109": [25,1,"516156c0a696"]
  "GH:112-117": [118,6,"c5af88355f0d"]
  "GH:35-43": [263,9,"fe4ed08a8c94"]
  "GH:46-61": [390,16,"675437598f09"]
  "GH:74": [37,1,"26e2f8aed94f"]
  "GH:84-94": [302,11,"9c897eb79a87"]
  "GHd:105": [20,1,"d8bc1ac15646"]
  "GHd:151": [57,1,"95debb376940"]
  "GHd:159-161": [101,3,"50006d67119f"]
  "GHd:199-201": [91,3,"9b8b893e4a5e"]
  "GHd:203-205": [92,3,"4de02b24e085"]
  "GHd:203-213": [306,11,"a64a70754971"]
  "GHd:207-209": [114,3,"f9c7ac64caf4"]
  "GHd:211-213": [98,3,"a373ac4bc08b"]
  "GHd:24": [30,1,"21c2b3be5b70"]
  "GHd:86-105": [522,20,"e7fd4770aeca"]
  "I214:143-147": [4888,5,"cc1f13041755"]
  "I214:171-179": [5471,9,"1f0a629effcc"]
  "KD:12": [51,1,"8f5fda4286d2"]
  "KD:7-8": [67,2,"8db2d58d0197"]
  "LL:21": [21,1,"4fe476009c20"]
  "PC:93-99": [241,7,"a44425ab35e8"]
  "POS:89": [38,1,"05335d4d6768"]
  "TYP:143": [25,1,"5eee44f97026"]
  "TYP:168": [42,1,"a5b10255ba01"]
  "TYP:29-32": [99,4,"eec5fdd82dc3"]
  "TYP:61-63": [69,3,"4b9988d34e3c"]
  "ULL:30-34": [152,5,"53f286e8fd89"]
source_uses: {"1":"固定实现","2":"对象、类型、已有范围或真实调用点","3":"常规夹具前缀、设备号、字段目标与三层返回","4":"路径与三层返回","5":"字段及 typed 观察","6":"准备写及同值分母","7":"支撑本行读值与字段","8":"同值赋值的实际事件","9":"两个对象及 inode 的实际前后值","10":"直接调用查询、判断及分层返回","11":"对照实际未调用和外返","12":"本图实际总数","13":"两图各自完整分母","14":"历史状态与判闭条件","15":"本次四次宏实参的实物与值"}
consumption_index:
  "executive_summary": {"本件行":[312,313],"来源":[["GH:35-43",1],["PC:93-99",1],["GHd:203-213",1],["GH:109",1],["GH:112-117",1]]}
  "object_units": {"本件行":[316,317],"来源":[["C285:836",2],["GHd:199-201",2],["GHd:203-205",2],["GHd:207-209",2],["GHd:211-213",2],["BT:32-37",2],["BT:44-45",2],["BT:51",2],["GHd:105",2],["FS:582",2],["FS:801-803",2],["TYP:61-63",2],["TYP:143",2],["LL:21",2],["ULL:30-34",2],["POS:89",2],["C285:817",2],["PC:93-99",2],["ATA:317",2],["ATA:415-419",2],["GH:35-43",2],["C258:158-160",2]]}
  "registration_boundary": {"本件行":[318,319],"来源":[["C285:817",3],["C285:821",3],["C285:823",3],["GHd:86-105",3],["GHd:151",3],["GH:74",3],["GH:109",3],["BT:43-54",3],["FS:569",3],["FS:581-582",3],["DEV:65-67",3],["DEV:77-89",3],["DEV:99-109",3],["DEV:145-147",3],["GH:84-94",3],["GH:108",3],["GHd:24",3],["KD:7-8",3],["KD:12",3],["ENO:28",3],["GH:46-61",3],["GHd:159-161",3],["FS:61",3],["ERR:15",3],["ERR:18-20",3],["ERR:26-29",3],["ERR:31-34",3],["ERR:36-39",3],["ENO:12",3],["BD:292-294",3],["BD:337",3],["TYP:29-32",3],["TYP:168",3],["C251:275-283",3],["C282:408-420",3],["C258:158-160",3],["GH:112-117",3],["BD:153-155",3]]}
  "W/W01": {"本件行":[327,327],"来源":[["A:575",4,"W01/result"],["A:579",5,"W01/snapshots/2"],["B:566",4,"W01/result"],["B:568",5,"W01/snapshots/2"]]}
  "W/W02": {"本件行":[328,328],"来源":[["A:609",4,"W02/result"],["A:618",5,"W02/snapshots/3"],["A:611",6,"W02/preparation/1"],["A:612",6,"W02/preparation/2"],["A:613",6,"W02/preparation/3"],["A:614",6,"W02/preparation/4"],["B:596",4,"W02/result"],["B:603",5,"W02/snapshots/3"],["B:597",6,"W02/preparation/1"],["B:598",6,"W02/preparation/2"],["B:599",6,"W02/preparation/3"],["B:600",6,"W02/preparation/4"]]}
  "W/W03": {"本件行":[329,329],"来源":[["A:635",4,"W03/result"],["A:644",5,"W03/snapshots/3"],["A:637",6,"W03/preparation/1"],["A:638",6,"W03/preparation/2"],["A:639",6,"W03/preparation/3"],["A:640",6,"W03/preparation/4"],["B:618",4,"W03/result"],["B:625",5,"W03/snapshots/3"],["B:619",6,"W03/preparation/1"],["B:620",6,"W03/preparation/2"],["B:621",6,"W03/preparation/3"],["B:622",6,"W03/preparation/4"]]}
  "W/W04": {"本件行":[330,330],"来源":[["A:674",4,"W04/result"],["A:683",5,"W04/snapshots/3"],["A:676",6,"W04/preparation/1"],["A:677",6,"W04/preparation/2"],["A:678",6,"W04/preparation/3"],["A:679",6,"W04/preparation/4"],["B:653",4,"W04/result"],["B:660",5,"W04/snapshots/3"],["B:654",6,"W04/preparation/1"],["B:655",6,"W04/preparation/2"],["B:656",6,"W04/preparation/3"],["B:657",6,"W04/preparation/4"]]}
  "W/W05": {"本件行":[331,331],"来源":[["A:715",4,"W05/result"],["A:727",5,"W05/snapshots/4"],["A:717",6,"W05/preparation/1"],["A:718",6,"W05/preparation/2"],["A:719",6,"W05/preparation/3"],["A:720",6,"W05/preparation/4"],["A:721",6,"W05/preparation/5"],["A:722",6,"W05/preparation/6"],["B:690",4,"W05/result"],["B:700",5,"W05/snapshots/4"],["B:691",6,"W05/preparation/1"],["B:692",6,"W05/preparation/2"],["B:693",6,"W05/preparation/3"],["B:694",6,"W05/preparation/4"],["B:695",6,"W05/preparation/5"],["B:696",6,"W05/preparation/6"]]}
  "W/W06": {"本件行":[332,332],"来源":[["A:744",4,"W06/result"],["A:756",5,"W06/snapshots/4"],["A:746",6,"W06/preparation/1"],["A:747",6,"W06/preparation/2"],["A:748",6,"W06/preparation/3"],["A:749",6,"W06/preparation/4"],["A:750",6,"W06/preparation/5"],["A:751",6,"W06/preparation/6"],["B:715",4,"W06/result"],["B:725",5,"W06/snapshots/4"],["B:716",6,"W06/preparation/1"],["B:717",6,"W06/preparation/2"],["B:718",6,"W06/preparation/3"],["B:719",6,"W06/preparation/4"],["B:720",6,"W06/preparation/5"],["B:721",6,"W06/preparation/6"]]}
  "W/W07": {"本件行":[333,333],"来源":[["A:788",4,"W07/result"],["A:800",5,"W07/snapshots/4"],["A:790",6,"W07/preparation/1"],["A:791",6,"W07/preparation/2"],["A:792",6,"W07/preparation/3"],["A:793",6,"W07/preparation/4"],["A:794",6,"W07/preparation/5"],["A:795",6,"W07/preparation/6"],["B:755",4,"W07/result"],["B:765",5,"W07/snapshots/4"],["B:756",6,"W07/preparation/1"],["B:757",6,"W07/preparation/2"],["B:758",6,"W07/preparation/3"],["B:759",6,"W07/preparation/4"],["B:760",6,"W07/preparation/5"],["B:761",6,"W07/preparation/6"]]}
  "W/W08": {"本件行":[334,334],"来源":[["A:830",4,"W08/result"],["A:847",5,"W08/snapshots/5"],["A:832",6,"W08/preparation/1"],["A:833",6,"W08/preparation/2"],["A:834",6,"W08/preparation/3"],["A:835",6,"W08/preparation/4"],["A:836",6,"W08/preparation/5"],["A:837",6,"W08/preparation/6"],["A:838",6,"W08/preparation/7"],["A:839",6,"W08/preparation/8"],["A:840",6,"W08/preparation/9"],["A:841",6,"W08/preparation/10"],["B:793",4,"W08/result"],["B:808",5,"W08/snapshots/5"],["B:794",6,"W08/preparation/1"],["B:795",6,"W08/preparation/2"],["B:796",6,"W08/preparation/3"],["B:797",6,"W08/preparation/4"],["B:798",6,"W08/preparation/5"],["B:799",6,"W08/preparation/6"],["B:800",6,"W08/preparation/7"],["B:801",6,"W08/preparation/8"],["B:802",6,"W08/preparation/9"],["B:803",6,"W08/preparation/10"]]}
  "notable_W": {"本件行":[335,336],"来源":[["A:618",7,"B0/P 容量、inode 字节和 G.get_capacity"],["A:727",7,"B0/P 容量、inode 字节和 G.get_capacity"],["A:756",7,"B0/P 容量、inode 字节和 G.get_capacity"],["A:800",7,"B0/P 容量、inode 字节和 G.get_capacity"],["A:847",7,"B0/P 容量、inode 字节和 G.get_capacity"],["B:603",7,"B0/P 容量、inode 字节和 G.get_capacity"],["B:700",7,"B0/P 容量、inode 字节和 G.get_capacity"],["B:725",7,"B0/P 容量、inode 字节和 G.get_capacity"],["B:765",7,"B0/P 容量、inode 字节和 G.get_capacity"],["B:808",7,"B0/P 容量、inode 字节和 G.get_capacity"],["A:840",8,"W08/preparation/9"],["B:802",8,"W08/preparation/9"]]}
  "C01/1": {"本件行":[342,342],"来源":[["A:965",9,"C01/snapshots/1"],["B:936",9,"C01/snapshots/1"]]}
  "C01/2": {"本件行":[343,343],"来源":[["A:966",9,"C01/snapshots/2"],["B:937",9,"C01/snapshots/2"]]}
  "C01/3": {"本件行":[344,344],"来源":[["A:967",9,"C01/snapshots/3"],["B:938",9,"C01/snapshots/3"]]}
  "C01/4": {"本件行":[345,345],"来源":[["A:968",9,"C01/snapshots/4"],["B:939",9,"C01/snapshots/4"]]}
  "C01/5": {"本件行":[346,346],"来源":[["A:969",9,"C01/snapshots/5"],["B:940",9,"C01/snapshots/5"]]}
  "C01/6": {"本件行":[347,347],"来源":[["A:970",9,"C01/snapshots/6"],["B:941",9,"C01/snapshots/6"]]}
  "C01/7": {"本件行":[348,348],"来源":[["A:971",9,"C01/snapshots/7"],["B:942",9,"C01/snapshots/7"]]}
  "C02": {"本件行":[349,350],"来源":[["A:977",10,"C02/wrapper/1"],["A:978",10,"C02/wrapper/2"],["A:979",10,"C02/wrapper/3"],["A:980",10,"C02/wrapper/4"],["A:981",10,"C02/wrapper/5"],["A:982",10,"C02/wrapper/6"],["A:983",10,"C02/wrapper/7"],["A:984",10,"C02/wrapper/8"],["A:985",10,"C02/wrapper/9"],["A:986",10,"C02/wrapper/10"],["A:987",10,"C02/wrapper/11"],["A:988",10,"C02/wrapper/12"],["A:989",10,"C02/wrapper/13"],["A:990",10,"C02/wrapper/14"],["A:991",10,"C02/wrapper/15"],["A:609",11,"W02/result"],["B:946",10,"C02/wrapper/1"],["B:947",10,"C02/wrapper/2"],["B:948",10,"C02/wrapper/3"],["B:949",10,"C02/wrapper/4"],["B:950",10,"C02/wrapper/5"],["B:951",10,"C02/wrapper/6"],["B:952",10,"C02/wrapper/7"],["B:953",10,"C02/wrapper/8"],["B:954",10,"C02/wrapper/9"],["B:955",10,"C02/wrapper/10"],["B:956",10,"C02/wrapper/11"],["B:957",10,"C02/wrapper/12"],["B:958",10,"C02/wrapper/13"],["B:959",10,"C02/wrapper/14"],["B:960",10,"C02/wrapper/15"],["B:596",11,"W02/result"]]}
  "total/grid": {"本件行":[356,356],"来源":[["A:997",12,"totals"],["B:965",12,"totals"]]}
  "total/sample": {"本件行":[357,357],"来源":[["A:997",12,"totals"],["B:965",12,"totals"]]}
  "write_and_read_totals": {"本件行":[358,359],"来源":[["A:997",13,"totals"],["B:965",13,"totals"]]}
  "historic_items": {"本件行":[362,363],"来源":[["C285:859-977",14],["I214:143-147",14],["I214:171-179",14],["E:4172",15],["E:4173",15],["E:4174",15],["E:4175",15]]}
---

# 块设备容量的扇区数、字节视图与登记扫描

整盘容量读 G.part0 的扇区数。set_capacity 只写该计数，独立的 bdev_set_nr_sectors 先写 inode 的字节大小，再写同一块设备的计数。登记后缀只在整盘计数非零时发出扫描，外层返回入口保存的 ret。

## 对象、单位与调用边界

G.part0 指向 B0，B0.bd_inode 指向 I0。P 与 Ip 是同盘另一个分区及其 inode。夹具取 SECTOR_SHIFT=9、无符号 64 位 sector_t 与有符号 64 位 loff_t。每个扇区数先转 loff_t 再左移 9 位。起始扇区与 inode 的 i_size 各按自身字段读取。带 inode 写的 setter 在两个赋值之间留中间态。ATA 调用点把 disk->n_sectors 交给 set_capacity，重校验调用在登记调用之前。

入口交付已走完 GH L109，ret 为 int −22，ddev 绑定 &B0.bd_device。major=8、first_minor=3、minors=16 合于固定分支的取值范围。bdev_add 将 dev_t 8388611（0x00800003）依次写 B0.bd_dev、I0.i_rdev、I0.i_ino，最后一格类型为 ulong。GH L112 的两个实参和 PC L96 的两个实参各只记依赖。GH L56 查询收到 dev_t 8388611 和 fmode_t 1，普通 &Q 得扫描 int 0，错误指针经 long −6 返回 int −6。容量为零时查询和扫描均无实际返回。已有登记前缀分析见 181 和 212，ATA 扇区来源见 188。

## 八案明细

四元组依次为起始扇区 / 扇区数 / 字节视图 / inode.i_size。八案每一次的前态、准备后、中间态与登记后状态均在两个图的 snapshots。

| 案 | 登记后 B0 | 登记后 P | G 扇区 | 查询指针 | 扫描 int | 登记 int | 取边 | 准备写数 / 同值 |
|---|---|---|---:|---|---:|---:|---|---|
| W01 | 7/4/2048/3072 | 11/3/1536/17 | 4 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 0 / 0 |
| W02 | 7/0/0/3072 | 11/3/1536/17 | 0 | 未调用 | 未调用 | -22 | E1 E2 E3 | 1 / 0 |
| W03 | 7/1/512/3072 | 11/3/1536/17 | 1 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 1 / 0 |
| W04 | 7/33/16896/3072 | 11/3/1536/17 | 33 | ERR_PTR(-ENXIO) | -6 | -22 | E1 E2 E4 E6 E8 | 1 / 0 |
| W05 | 7/0/0/0 | 11/3/1536/17 | 0 | 未调用 | 未调用 | -22 | E1 E2 E3 | 2 / 0 |
| W06 | 7/17179869185/8796093022720/8796093022720 | 11/3/1536/17 | 17179869185 | ERR_PTR(-ENXIO) | -6 | -22 | E1 E2 E4 E6 E8 | 2 / 0 |
| W07 | 7/4/2048/3072 | 11/16/8192/8192 | 4 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 2 / 0 |
| W08 | 7/7/3584/3584 | 11/3/1536/17 | 7 | &Q | 0 | -22 | E1 E2 E4 E5 E7 | 3 / 1 |

W02 与 W05 均使 B0 的扇区数和字节视图归零。W02 的 I0.i_size 仍为 3072，W05 为 0。W06 的 17179869185 个扇区对应 8796093022720 字节。W07 对 P 和 Ip 的写入保留 B0 的四个扇区，容量读取仍走 B0。W08 先把 I0 写为 3584 字节、B0 写为 7 扇区，随后对 B0 实行一次 7→7 的赋值。

## 两个独立对照

| C01 时点 | B0 四元组 | P 四元组 | G 扇区 |
|---|---|---|---:|
| initial | 7/4/2048/3072 | 11/3/1536/17 | 4 |
| prep_1_after | 7/0/0/3072 | 11/3/1536/17 | 0 |
| prep_2_between_inode_and_sector_writes | 7/0/0/3072 | 11/3/1536/4608 | 0 |
| prep_2_after | 7/0/0/3072 | 11/9/4608/4608 | 0 |
| prep_3_between_inode_and_sector_writes | 7/0/0/2048 | 11/9/4608/4608 | 0 |
| prep_3_after | 7/4/2048/2048 | 11/9/4608/4608 | 4 |
| prep_4_after | 7/5/2560/2048 | 11/9/4608/4608 | 5 |

C02 直接以 W02 准备后的 G 调用 disk_scan_partitions，实参为 dev_t 8388611、fmode_t 1。题给查询返回 ERR_PTR(−ENXIO)，PTR_ERR 为 long −6，包装器返回 int −6。该直接调用没有登记外返。W02 正常登记先检查零容量，查询和扫描均跳过，登记仍返回 int −22。

## 图与分母

| 范围 | 每图格 / 实取格 / 零格 / 次数 |
|---|---|
| 八案全图 | 64/36/28/36 |
| W02/W04/W07 取样 | 24/13/11/13 |

每图 W 准备写 12 笔，同值 1 笔。登记三写各执行八次，共 24 笔。W 后缀实际查询 6 次，普通 4 次、错误 2 次，扫描结果均被弃用。W 观察快照 28 个，产生 252 个外部观察函数返回，内层 bdev_nr_sectors 另列在观察项中。

## 补正与当前待证

R211-02 的案名原字和有值结果分别取源，214 十四次判定及一次迁移逐笔对应。R214-01 的四次宏调用都传入 h->first，经宏取地址后读出指针，前 J/K 返回 0/1，后 J/K 返回 1/0。R214-02 对旧十二案动作摘录给出完整键和补正全步。三项均待独审。当前新增 MyOS2:215:U215-01，真实构建和实际 I/O 仍待可信证据。
