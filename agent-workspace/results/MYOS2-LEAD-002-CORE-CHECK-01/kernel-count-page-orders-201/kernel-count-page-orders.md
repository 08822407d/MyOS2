---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-COUNT-PAGE-ORDERS-201"
batch: 201
record_type: "bounded_source_model_report"
evidence_class: "固定对象、原字节与普通值模型"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-61"
author_task_id: "01a277b6-465d-7ee1-a10c-2bd05650a6b4"
produced_by: "gpt-6.2-sol"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X16"
coordinator_task_id: "01a2774a-a608-7312-9911-47c115a34886"
coordinator_model_per_owner: "gpt-6.3-astra / ultra"
publication_state: "AWAITING_X16_PUBLICATION"
date: "2026-12-15"
date_timezone: "Asia/Shanghai"
phase: 2
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
contract_short12: "d2e3f4811b40"
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md","mykernel/include/linux/kernel/bitops.h","mykernel/include/linux/kernel/asm-generic/getorder.h","mykernel/include/linux/kernel/log2.h","mykernel/arch/x86_64/insns/bitops_arch.h","mykernel/arch/x86_64/mm/page/page_const_arch.h","mykernel/include/linux/kernel/asm-generic/bitsperlong.h","mykernel/mm/kmalloc/slab_common.c","mykernel/include/uapi/linux/const.h","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml"]
status: "final"
open_questions: ["同版本同次调用的运行证据按 MyOS2:201:U201-01 保留。"]
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
summary_trace: {"count":{"totals":[{"source":"F201","lines":[269,269],"sha256_short12":"39abd358a99a"},{"source":"F201","lines":[270,270],"sha256_short12":"ca14e48b47a8"},{"source":"F201","lines":[271,271],"sha256_short12":"5f9dfc0febff"}],"per_case":[{"source":"F201","lines":[179,192],"sha256_short12":"f042871125bd"},{"source":"F201","lines":[194,207],"sha256_short12":"2acde94d7d71"},{"source":"F201","lines":[209,222],"sha256_short12":"01376933b347"}]},"page":{"totals":[{"source":"F201","lines":[274,274],"sha256_short12":"64d3aa98b621"},{"source":"F201","lines":[275,275],"sha256_short12":"a4ff0821675d"}],"per_case":[{"source":"F201","lines":[224,237],"sha256_short12":"3e58ae0037b9"},{"source":"F201","lines":[239,252],"sha256_short12":"1261d8fb32da"},{"source":"F201","lines":[254,267],"sha256_short12":"a99171f513dd"}]}}
source_versions:
  C271: {"path":"agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md","commit_short12":"d2e3f4811b40","blob_short12":"aae41fc5e242","sha256_short12":"c8c3239d5f69","bytes":74176,"LF":421,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"C271","lines":[7,16],"sha256_short12":"a9e32e6da730"},"identity_hint":"authored_by: MYOS2-LEAD-002-CODEX-DESIGN-201"}
  BO: {"path":"mykernel/include/linux/kernel/bitops.h","commit_short12":"a039d9803ade","blob_short12":"4b867c99cee0","sha256_short12":"32c38d217ce8","bytes":8259,"LF":314,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"BO","lines":[1,3],"sha256_short12":"d5e18cf33a7c"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  GO: {"path":"mykernel/include/linux/kernel/asm-generic/getorder.h","commit_short12":"a039d9803ade","blob_short12":"af126779d473","sha256_short12":"caa81c81ecff","bytes":1292,"LF":48,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"GO","lines":[1,3],"sha256_short12":"0924f0a117b4"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  LG: {"path":"mykernel/include/linux/kernel/log2.h","commit_short12":"a039d9803ade","blob_short12":"2a356cdf8877","sha256_short12":"8d8ba1089305","bytes":6968,"LF":250,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"LG","lines":[1,6],"sha256_short12":"a36d547b0c1d"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0-or-later */"}
  ARCH: {"path":"mykernel/arch/x86_64/insns/bitops_arch.h","commit_short12":"a039d9803ade","blob_short12":"87ae81db82d1","sha256_short12":"40b7d0f4a43e","bytes":12416,"LF":492,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"ARCH","lines":[8,9],"sha256_short12":"ae62c42f1f77"},"identity_hint":"/*"}
  PAGE: {"path":"mykernel/arch/x86_64/mm/page/page_const_arch.h","commit_short12":"a039d9803ade","blob_short12":"b10e280f26f0","sha256_short12":"e49343eb658e","bytes":3704,"LF":104,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"PAGE","lines":[1,3],"sha256_short12":"6747b8c5956f"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  WIDTH: {"path":"mykernel/include/linux/kernel/asm-generic/bitsperlong.h","commit_short12":"a039d9803ade","blob_short12":"56f71a53ad49","sha256_short12":"f52d1af17721","bytes":1172,"LF":33,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"WIDTH","lines":[1,3],"sha256_short12":"3e5e716ca0ff"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  USE: {"path":"mykernel/mm/kmalloc/slab_common.c","commit_short12":"a039d9803ade","blob_short12":"2ce4f5932db5","sha256_short12":"9cdcd3105363","bytes":7625,"LF":287,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"USE","lines":[1,3],"sha256_short12":"f7a6a6943e68"},"identity_hint":"// SPDX-License-Identifier: GPL-2.0"}
  AC: {"path":"mykernel/include/uapi/linux/const.h","commit_short12":"a039d9803ade","blob_short12":"d8bcaf7e3151","sha256_short12":"1865860ade90","bytes":1091,"LF":38,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"AC","lines":[1,3],"sha256_short12":"4242d8b1d6d2"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note */"}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","commit_short12":"42ee771ca3c9","blob_short12":"ddc6117ded77","sha256_short12":"199d80aca4e3","bytes":90690,"LF":610,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"WO","lines":[1,12],"sha256_short12":"d4390a3c7927"},"identity_hint":"produced_by: \"newest gpt6\""}
  F201: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml","commit_short12":null,"blob_short12":"570e3d7344a4","sha256_short12":"d00dcf8acbfa","bytes":210686,"LF":301,"version_state":"FROZEN_201_CANDIDATE","identity_or_file_header":{"source":"F201","lines":[7,16],"sha256_short12":"e77e51e3fa13"},"identity_hint":"MYOS2-LEAD-002-CODEX-EXEC-61"}
direct_source_uses:
  - {"use":"271 固定交付范围与同轮文件","source":"C271","lines":[75,86],"sha256_short12":"5ffe89800545"}
  - {"use":"作者、独审、发表的工序和权限","source":"WO","lines":[604,607],"sha256_short12":"0f80b00e26a7"}
  - {"use":"阶段 2 许可","source":"WO","lines":[574,574],"sha256_short12":"c21fbfce9a6a"}
  - {"use":"A 路","source":"F201","lines":[179,179],"sha256_short12":"71c98ca73c14"}
  - {"use":"B 路","source":"F201","lines":[194,194],"sha256_short12":"26bd38acda3d"}
  - {"use":"对照","source":"F201","lines":[209,209],"sha256_short12":"4d69fdac7c3f"}
  - {"use":"A 路","source":"F201","lines":[180,180],"sha256_short12":"cce77e4e5863"}
  - {"use":"B 路","source":"F201","lines":[195,195],"sha256_short12":"acf8c4d5e2e9"}
  - {"use":"对照","source":"F201","lines":[210,210],"sha256_short12":"7821c9839dc8"}
  - {"use":"A 路","source":"F201","lines":[181,181],"sha256_short12":"b808d79c2d25"}
  - {"use":"B 路","source":"F201","lines":[196,196],"sha256_short12":"65fe624657e8"}
  - {"use":"对照","source":"F201","lines":[211,211],"sha256_short12":"0475d2611b68"}
  - {"use":"A 路","source":"F201","lines":[182,182],"sha256_short12":"463163513aa6"}
  - {"use":"B 路","source":"F201","lines":[197,197],"sha256_short12":"715dba62a9c3"}
  - {"use":"对照","source":"F201","lines":[212,212],"sha256_short12":"04d4671f564f"}
  - {"use":"A 路","source":"F201","lines":[183,183],"sha256_short12":"bccdf78c5cf4"}
  - {"use":"B 路","source":"F201","lines":[198,198],"sha256_short12":"2ad7dfb4e337"}
  - {"use":"对照","source":"F201","lines":[213,213],"sha256_short12":"9feadb23254b"}
  - {"use":"A 路","source":"F201","lines":[184,184],"sha256_short12":"ba52f61e8262"}
  - {"use":"B 路","source":"F201","lines":[199,199],"sha256_short12":"26d801a05d38"}
  - {"use":"对照","source":"F201","lines":[214,214],"sha256_short12":"5e267d14b6b1"}
  - {"use":"A 路","source":"F201","lines":[185,185],"sha256_short12":"9b341ad7c41a"}
  - {"use":"B 路","source":"F201","lines":[200,200],"sha256_short12":"8b646d087368"}
  - {"use":"对照","source":"F201","lines":[215,215],"sha256_short12":"de99fa9ad5e7"}
  - {"use":"A 路","source":"F201","lines":[186,186],"sha256_short12":"e355fdfd05ca"}
  - {"use":"B 路","source":"F201","lines":[201,201],"sha256_short12":"fe18a8ea0c9a"}
  - {"use":"对照","source":"F201","lines":[216,216],"sha256_short12":"5949c095cd14"}
  - {"use":"A 路","source":"F201","lines":[187,187],"sha256_short12":"333a41ae4ad7"}
  - {"use":"B 路","source":"F201","lines":[202,202],"sha256_short12":"9653152b973f"}
  - {"use":"对照","source":"F201","lines":[217,217],"sha256_short12":"dead39ca35d5"}
  - {"use":"A 路","source":"F201","lines":[188,188],"sha256_short12":"bed11d94ab6c"}
  - {"use":"B 路","source":"F201","lines":[203,203],"sha256_short12":"384aedf06434"}
  - {"use":"对照","source":"F201","lines":[218,218],"sha256_short12":"7941921dc5f6"}
  - {"use":"A 路","source":"F201","lines":[189,189],"sha256_short12":"702fa9cb0e4f"}
  - {"use":"B 路","source":"F201","lines":[204,204],"sha256_short12":"576b344cc6d3"}
  - {"use":"对照","source":"F201","lines":[219,219],"sha256_short12":"958fd71b3e62"}
  - {"use":"A 路","source":"F201","lines":[190,190],"sha256_short12":"ceb39079e722"}
  - {"use":"B 路","source":"F201","lines":[205,205],"sha256_short12":"21501dc4d52d"}
  - {"use":"对照","source":"F201","lines":[220,220],"sha256_short12":"70dbb0838882"}
  - {"use":"A 路","source":"F201","lines":[191,191],"sha256_short12":"3c963f1005d3"}
  - {"use":"B 路","source":"F201","lines":[206,206],"sha256_short12":"98d8e3845d81"}
  - {"use":"对照","source":"F201","lines":[221,221],"sha256_short12":"bc1656992e40"}
  - {"use":"A 路","source":"F201","lines":[192,192],"sha256_short12":"01a3aeed7ff5"}
  - {"use":"B 路","source":"F201","lines":[207,207],"sha256_short12":"f461209c4b52"}
  - {"use":"对照","source":"F201","lines":[222,222],"sha256_short12":"73d793a7a592"}
  - {"use":"计数汇总 get_bitmask_order","source":"F201","lines":[269,269],"sha256_short12":"39abd358a99a"}
  - {"use":"逐入口实数","source":"F201","lines":[269,269],"sha256_short12":"39abd358a99a"}
  - {"use":"计数汇总 get_count_order","source":"F201","lines":[270,270],"sha256_short12":"ca14e48b47a8"}
  - {"use":"逐入口实数","source":"F201","lines":[270,270],"sha256_short12":"ca14e48b47a8"}
  - {"use":"计数汇总 get_count_order_long","source":"F201","lines":[271,271],"sha256_short12":"5f9dfc0febff"}
  - {"use":"逐入口实数","source":"F201","lines":[271,271],"sha256_short12":"5f9dfc0febff"}
  - {"use":"对照","source":"F201","lines":[254,254],"sha256_short12":"88ea1fe50a3c"}
  - {"use":"K/V","source":"F201","lines":[224,224],"sha256_short12":"da1105613de9"}
  - {"use":"页需求","source":"F201","lines":[239,239],"sha256_short12":"8f1e2005cedc"}
  - {"use":"对照","source":"F201","lines":[255,255],"sha256_short12":"8e36f1a75feb"}
  - {"use":"K/V","source":"F201","lines":[225,225],"sha256_short12":"06c24115c455"}
  - {"use":"页需求","source":"F201","lines":[240,240],"sha256_short12":"b4ff6b3fc51f"}
  - {"use":"对照","source":"F201","lines":[256,256],"sha256_short12":"0c986114ebd0"}
  - {"use":"K/V","source":"F201","lines":[226,226],"sha256_short12":"73e2f340f480"}
  - {"use":"页需求","source":"F201","lines":[241,241],"sha256_short12":"55edc62658f6"}
  - {"use":"对照","source":"F201","lines":[257,257],"sha256_short12":"7142805e2627"}
  - {"use":"K/V","source":"F201","lines":[227,227],"sha256_short12":"bc409775b5bc"}
  - {"use":"页需求","source":"F201","lines":[242,242],"sha256_short12":"06b9b3676f73"}
  - {"use":"对照","source":"F201","lines":[258,258],"sha256_short12":"c1d1a9cfaac7"}
  - {"use":"K/V","source":"F201","lines":[228,228],"sha256_short12":"f91c78c4a236"}
  - {"use":"页需求","source":"F201","lines":[243,243],"sha256_short12":"0ae2af8f4612"}
  - {"use":"对照","source":"F201","lines":[259,259],"sha256_short12":"51a7ed1beb5e"}
  - {"use":"K/V","source":"F201","lines":[229,229],"sha256_short12":"2afdd222d90a"}
  - {"use":"页需求","source":"F201","lines":[244,244],"sha256_short12":"b4a9c58675fc"}
  - {"use":"对照","source":"F201","lines":[260,260],"sha256_short12":"f1f659baed98"}
  - {"use":"K/V","source":"F201","lines":[230,230],"sha256_short12":"4e9352ac536a"}
  - {"use":"页需求","source":"F201","lines":[245,245],"sha256_short12":"14ca8bbb55b9"}
  - {"use":"对照","source":"F201","lines":[261,261],"sha256_short12":"b02c9dcc0935"}
  - {"use":"K/V","source":"F201","lines":[231,231],"sha256_short12":"c66d6d802703"}
  - {"use":"页需求","source":"F201","lines":[246,246],"sha256_short12":"a22b301ac059"}
  - {"use":"对照","source":"F201","lines":[262,262],"sha256_short12":"3a19fe262bd3"}
  - {"use":"K/V","source":"F201","lines":[232,232],"sha256_short12":"5c2c9a2f1aad"}
  - {"use":"页需求","source":"F201","lines":[247,247],"sha256_short12":"cbe7fd78e292"}
  - {"use":"对照","source":"F201","lines":[263,263],"sha256_short12":"5b1f893e38f7"}
  - {"use":"K/V","source":"F201","lines":[233,233],"sha256_short12":"400e5bae43c6"}
  - {"use":"页需求","source":"F201","lines":[248,248],"sha256_short12":"1eb272595b6b"}
  - {"use":"对照","source":"F201","lines":[264,264],"sha256_short12":"1013ff35e877"}
  - {"use":"K/V","source":"F201","lines":[234,234],"sha256_short12":"84236d2c5b17"}
  - {"use":"页需求","source":"F201","lines":[249,249],"sha256_short12":"da9f61b8d168"}
  - {"use":"对照","source":"F201","lines":[265,265],"sha256_short12":"192d1ba2d4f0"}
  - {"use":"K/V","source":"F201","lines":[235,235],"sha256_short12":"3a2a3ee51d33"}
  - {"use":"页需求","source":"F201","lines":[250,250],"sha256_short12":"da646fb73cce"}
  - {"use":"对照","source":"F201","lines":[266,266],"sha256_short12":"b61c62978a6e"}
  - {"use":"K/V","source":"F201","lines":[236,236],"sha256_short12":"2dccf7bcfc10"}
  - {"use":"页需求","source":"F201","lines":[251,251],"sha256_short12":"23272d27ab2a"}
  - {"use":"对照","source":"F201","lines":[267,267],"sha256_short12":"489b01dfb7c6"}
  - {"use":"K/V","source":"F201","lines":[237,237],"sha256_short12":"284378aaa34d"}
  - {"use":"页需求","source":"F201","lines":[252,252],"sha256_short12":"e14870d886ba"}
  - {"use":"页阶汇总 K","source":"F201","lines":[274,274],"sha256_short12":"64d3aa98b621"}
  - {"use":"逐模式实数","source":"F201","lines":[274,274],"sha256_short12":"64d3aa98b621"}
  - {"use":"页阶汇总 V","source":"F201","lines":[275,275],"sha256_short12":"a4ff0821675d"}
  - {"use":"逐模式实数","source":"F201","lines":[275,275],"sha256_short12":"a4ff0821675d"}
  - {"use":"count_A 的每案基础明细","source":"F201","lines":[179,192],"sha256_short12":"f042871125bd"}
  - {"use":"count_B 的每案基础明细","source":"F201","lines":[194,207],"sha256_short12":"2acde94d7d71"}
  - {"use":"count_comparisons 的每案基础明细","source":"F201","lines":[209,222],"sha256_short12":"01376933b347"}
  - {"use":"page_A 的每案基础明细","source":"F201","lines":[224,237],"sha256_short12":"3e58ae0037b9"}
  - {"use":"page_B 的每案基础明细","source":"F201","lines":[239,252],"sha256_short12":"1261d8fb32da"}
  - {"use":"page_comparisons 的每案基础明细","source":"F201","lines":[254,267],"sha256_short12":"a99171f513dd"}
  - {"use":"共同计数汇总","source":"F201","lines":[272,272],"sha256_short12":"91e23f4df095"}
  - {"use":"K 汇总","source":"F201","lines":[274,274],"sha256_short12":"64d3aa98b621"}
  - {"use":"V 汇总","source":"F201","lines":[275,275],"sha256_short12":"a4ff0821675d"}
  - {"use":"接口定义域","source":"GO","lines":[24,27],"sha256_short12":"0cc2bf7696e5"}
  - {"use":"输入类型、位宽和题设条件","source":"C271","lines":[308,314],"sha256_short12":"98f049550633"}
  - {"use":"位长入参和返回","source":"BO","lines":[40,45],"sha256_short12":"a91b71e531b6"}
  - {"use":"窄计数入参和返回","source":"BO","lines":[164,170],"sha256_short12":"1bc0ac5a0f66"}
  - {"use":"宽计数入参和返回","source":"BO","lines":[178,183],"sha256_short12":"81bf3e0d053f"}
  - {"use":"零元素 分组","source":"F201","lines":[277,277],"sha256_short12":"951eeb79cc78"}
  - {"use":"正二次幂 分组","source":"F201","lines":[278,278],"sha256_short12":"db3d78bbf6e9"}
  - {"use":"其他正整数 分组","source":"F201","lines":[279,279],"sha256_short12":"0c30560b44ba"}
  - {"use":"C01 原轨迹","source":"F201","lines":[179,179],"sha256_short12":"71c98ca73c14"}
  - {"use":"C02 原轨迹","source":"F201","lines":[180,180],"sha256_short12":"cce77e4e5863"}
  - {"use":"fls_long 声明与宽度选择","source":"BO","lines":[157,162],"sha256_short12":"4d11cc24a686"}
  - {"use":"宽计数使用和显式转换","source":"BO","lines":[182,182],"sha256_short12":"9cff047aa508"}
  - {"use":"fls 文本及返回","source":"ARCH","lines":[208,223],"sha256_short12":"a1566ee57b55"}
  - {"use":"fls64 文本及返回","source":"ARCH","lines":[239,249],"sha256_short12":"e376ae8a8f25"}
  - {"use":"页移位与页大小定义","source":"PAGE","lines":[9,10],"sha256_short12":"838bcca5dd0f"}
  - {"use":"C 常量后缀","source":"AC","lines":[19,21],"sha256_short12":"5aeaa7f8309c"}
  - {"use":"K 的比较、返回及宏调用","source":"GO","lines":[35,38],"sha256_short12":"b96c9bd97769"}
  - {"use":"V 的减、移、调用","source":"GO","lines":[40,43],"sha256_short12":"0509bf698041"}
  - {"use":"ilog2 常量选支","source":"LG","lines":[149,152],"sha256_short12":"5c5620037441"}
  - {"use":"覆盖和统计口径","source":"C271","lines":[358,360],"sha256_short12":"5ac7c3ec58a5"}
  - {"use":"P01 两段文本位置","source":"F201","lines":[224,224],"sha256_short12":"da1105613de9"}
  - {"use":"定义域及常量零值文本","source":"GO","lines":[24,38],"sha256_short12":"a05a7ea7ddf2"}
  - {"use":"非常量文本","source":"GO","lines":[40,43],"sha256_short12":"0509bf698041"}
  - {"use":"P04 容量","source":"F201","lines":[242,242],"sha256_short12":"06b9b3676f73"}
  - {"use":"P05 容量","source":"F201","lines":[243,243],"sha256_short12":"0ae2af8f4612"}
  - {"use":"P07 容量","source":"F201","lines":[245,245],"sha256_short12":"14ca8bbb55b9"}
  - {"use":"P08 容量","source":"F201","lines":[246,246],"sha256_short12":"a22b301ac059"}
  - {"use":"P11 容量","source":"F201","lines":[249,249],"sha256_short12":"da9f61b8d168"}
  - {"use":"P12 容量","source":"F201","lines":[250,250],"sha256_short12":"da646fb73cce"}
  - {"use":"P04 的 K/V 轨迹","source":"F201","lines":[227,227],"sha256_short12":"bc409775b5bc"}
  - {"use":"数学容量原行","source":"F201","lines":[252,252],"sha256_short12":"e14870d886ba"}
  - {"use":"源宽轨迹原行","source":"F201","lines":[237,237],"sha256_short12":"284378aaa34d"}
  - {"use":"入参及使用","source":"GO","lines":[29,43],"sha256_short12":"3cb67864e34c"}
  - {"use":"源位宽","source":"WIDTH","lines":[7,7],"sha256_short12":"9d0fa8a4590c"}
  - {"use":"kmalloc_large 形参","source":"USE","lines":[265,265],"sha256_short12":"e68ad6205fe2"}
  - {"use":"阶数消费行","source":"USE","lines":[268,268],"sha256_short12":"ee588d75d081"}
  - {"use":"同版本同次调用的重开条件","source":"C271","lines":[407,407],"sha256_short12":"186a2c2b7009"}
---

# 内核计数位长、计数阶和字节页阶

固定 time 普通值模型得到 10 个窄、宽共同计数输入的相同计数阶。13 个正字节输入的 K、V 页阶及对所需页数计算的宽计数阶也逐案相同。零字节留在接口文档定义域外。 [共同计数汇总](facts-and-boundaries.yaml#L272) [K 汇总](facts-and-boundaries.yaml#L274) [V 汇总](facts-and-boundaries.yaml#L275) [接口定义域](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L24-L27)

## 元素计数

元素数用同一原数的独立副本输入。32 位入口的四个域外输入保留原题值，并按入口各自标记。表中三个入口的域内返回均为 int。零早退及位置函数接收零分别计数。 [输入类型、位宽和题设条件](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L308-L314) [位长入参和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L40-L45) [窄计数入参和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L164-L170) [宽计数入参和返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L178-L183)

| 案 | 原元素数 | 位长 | 窄计数阶 | 宽计数阶 | 位长减窄阶 | 原案 |
| --- | --- | --- | --- | --- | --- | --- |
| C01 | 0 | 0 | -1 | -1 | 1 | [A 路](facts-and-boundaries.yaml#L179) · [B 路](facts-and-boundaries.yaml#L194) · [对照](facts-and-boundaries.yaml#L209) |
| C02 | 1 | 1 | 0 | 0 | 1 | [A 路](facts-and-boundaries.yaml#L180) · [B 路](facts-and-boundaries.yaml#L195) · [对照](facts-and-boundaries.yaml#L210) |
| C03 | 2 | 2 | 1 | 1 | 1 | [A 路](facts-and-boundaries.yaml#L181) · [B 路](facts-and-boundaries.yaml#L196) · [对照](facts-and-boundaries.yaml#L211) |
| C04 | 3 | 2 | 2 | 2 | 0 | [A 路](facts-and-boundaries.yaml#L182) · [B 路](facts-and-boundaries.yaml#L197) · [对照](facts-and-boundaries.yaml#L212) |
| C05 | 4 | 3 | 2 | 2 | 1 | [A 路](facts-and-boundaries.yaml#L183) · [B 路](facts-and-boundaries.yaml#L198) · [对照](facts-and-boundaries.yaml#L213) |
| C06 | 5 | 3 | 3 | 3 | 0 | [A 路](facts-and-boundaries.yaml#L184) · [B 路](facts-and-boundaries.yaml#L199) · [对照](facts-and-boundaries.yaml#L214) |
| C07 | 0x7FFFFFFF | 31 | 31 | 31 | 0 | [A 路](facts-and-boundaries.yaml#L185) · [B 路](facts-and-boundaries.yaml#L200) · [对照](facts-and-boundaries.yaml#L215) |
| C08 | 0x80000000 | 32 | 31 | 31 | 1 | [A 路](facts-and-boundaries.yaml#L186) · [B 路](facts-and-boundaries.yaml#L201) · [对照](facts-and-boundaries.yaml#L216) |
| C09 | 0x80000001 | 32 | 32 | 32 | 0 | [A 路](facts-and-boundaries.yaml#L187) · [B 路](facts-and-boundaries.yaml#L202) · [对照](facts-and-boundaries.yaml#L217) |
| C10 | 0xFFFFFFFF | 32 | 32 | 32 | 0 | [A 路](facts-and-boundaries.yaml#L188) · [B 路](facts-and-boundaries.yaml#L203) · [对照](facts-and-boundaries.yaml#L218) |
| C11 | 0x0000000100000000 | OUTSIDE_U32 | OUTSIDE_U32 | 32 | — | [A 路](facts-and-boundaries.yaml#L189) · [B 路](facts-and-boundaries.yaml#L204) · [对照](facts-and-boundaries.yaml#L219) |
| C12 | 0x0000000100000001 | OUTSIDE_U32 | OUTSIDE_U32 | 33 | — | [A 路](facts-and-boundaries.yaml#L190) · [B 路](facts-and-boundaries.yaml#L205) · [对照](facts-and-boundaries.yaml#L220) |
| C13 | 0x8000000000000000 | OUTSIDE_U32 | OUTSIDE_U32 | 63 | — | [A 路](facts-and-boundaries.yaml#L191) · [B 路](facts-and-boundaries.yaml#L206) · [对照](facts-and-boundaries.yaml#L221) |
| C14 | 0xFFFFFFFFFFFFFFFF | OUTSIDE_U32 | OUTSIDE_U32 | 64 | — | [A 路](facts-and-boundaries.yaml#L192) · [B 路](facts-and-boundaries.yaml#L207) · [对照](facts-and-boundaries.yaml#L222) |

| 入口 | 入参位宽 | 适用 | 域外 | 零早退 | 前减 | 位置调用 | 传零位置 | 可比返回 | 值型同 | 值型异 | 域同 | 取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| get_bitmask_order | 32 | 10 | 4 | 0 | 0 | 10 | 1 | 10 | 10 | 0 | 14 | [逐入口实数](facts-and-boundaries.yaml#L269) |
| get_count_order | 32 | 10 | 4 | 1 | 9 | 9 | 1 | 10 | 10 | 0 | 14 | [逐入口实数](facts-and-boundaries.yaml#L270) |
| get_count_order_long | 64 | 14 | 0 | 1 | 13 | 13 | 1 | 14 | 14 | 0 | 14 | [逐入口实数](facts-and-boundaries.yaml#L271) |

- 零元素。位长为 0，两个计数入口均返回 -1。位长调用位置函数，计数各自早退。共同域见证为 C01。[零元素 分组](facts-and-boundaries.yaml#L277)
- 正二次幂。共同域里的位长比计数阶大 1。位长区间从该幂开始，容量阶以该幂结束。共同域见证为 C02、C03、C05、C08。[正二次幂 分组](facts-and-boundaries.yaml#L278)
- 其他正整数。共同域中的位长与计数阶相同。该原数位于相邻两个幂之间。共同域见证为 C04、C06、C07、C09、C10。[其他正整数 分组](facts-and-boundaries.yaml#L279)

C01 的位长位置调用取原数零。C02 的两种计数调用取前减后的零。宽入口按题设 64 位 long 走 fls_long 选中的 fls64，包装器为 unsigned int，外层显式转 int。源码中的 bsrl、bsrq、输入输出与零值条件留作固定文本证据。 [C01 原轨迹](facts-and-boundaries.yaml#L179) [C02 原轨迹](facts-and-boundaries.yaml#L180) [fls_long 声明与宽度选择](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L157-L162) [宽计数使用和显式转换](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L182) [fls 文本及返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L208-L223) [fls64 文本及返回](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/insns/bitops_arch.h#L239-L249)

## 字节数、最小容量和页阶

4,096 字节一页，PAGE_SHIFT 为 12。K 走题设的外层及内层常量选支，V 走非常量选支。页数用 B 路自然数整除与余数取得，再从一页倍增。覆盖范围按字节列下界和上界。阶为零的覆盖区间以 1 字节为下界。 [页移位与页大小定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/mm/page/page_const_arch.h#L9-L10) [C 常量后缀](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/const.h#L19-L21) [K 的比较、返回及宏调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L35-L38) [V 的减、移、调用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L40-L43) [ilog2 常量选支](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/log2.h#L149-L152) [覆盖和统计口径](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L358-L360)

| 案 | 原字节数 | 定义域 | K int | V int | 所需页 | 覆盖容量区间（字节） | 上一档（字节） | 按页长计数 int | 取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | 0 | OUTSIDE_DOCUMENTED_DOMAIN | — | — | — | — | — | — | [K/V](facts-and-boundaries.yaml#L224) · [页需求](facts-and-boundaries.yaml#L239) · [对照](facts-and-boundaries.yaml#L254) |
| P02 | 1 | IN_DOMAIN | 0 | 0 | 1 | 1–4096 | — | 0 | [K/V](facts-and-boundaries.yaml#L225) · [页需求](facts-and-boundaries.yaml#L240) · [对照](facts-and-boundaries.yaml#L255) |
| P03 | 4095 | IN_DOMAIN | 0 | 0 | 1 | 1–4096 | — | 0 | [K/V](facts-and-boundaries.yaml#L226) · [页需求](facts-and-boundaries.yaml#L241) · [对照](facts-and-boundaries.yaml#L256) |
| P04 | 4096 | IN_DOMAIN | 0 | 0 | 1 | 1–4096 | — | 0 | [K/V](facts-and-boundaries.yaml#L227) · [页需求](facts-and-boundaries.yaml#L242) · [对照](facts-and-boundaries.yaml#L257) |
| P05 | 4097 | IN_DOMAIN | 1 | 1 | 2 | 4097–8192 | 4096 | 1 | [K/V](facts-and-boundaries.yaml#L228) · [页需求](facts-and-boundaries.yaml#L243) · [对照](facts-and-boundaries.yaml#L258) |
| P06 | 8191 | IN_DOMAIN | 1 | 1 | 2 | 4097–8192 | 4096 | 1 | [K/V](facts-and-boundaries.yaml#L229) · [页需求](facts-and-boundaries.yaml#L244) · [对照](facts-and-boundaries.yaml#L259) |
| P07 | 8192 | IN_DOMAIN | 1 | 1 | 2 | 4097–8192 | 4096 | 1 | [K/V](facts-and-boundaries.yaml#L230) · [页需求](facts-and-boundaries.yaml#L245) · [对照](facts-and-boundaries.yaml#L260) |
| P08 | 8193 | IN_DOMAIN | 2 | 2 | 3 | 8193–16384 | 8192 | 2 | [K/V](facts-and-boundaries.yaml#L231) · [页需求](facts-and-boundaries.yaml#L246) · [对照](facts-and-boundaries.yaml#L261) |
| P09 | 12288 | IN_DOMAIN | 2 | 2 | 3 | 8193–16384 | 8192 | 2 | [K/V](facts-and-boundaries.yaml#L232) · [页需求](facts-and-boundaries.yaml#L247) · [对照](facts-and-boundaries.yaml#L262) |
| P10 | 0x0000000100000000 | IN_DOMAIN | 20 | 20 | 1048576 | 2147483649–4294967296 | 2147483648 | 20 | [K/V](facts-and-boundaries.yaml#L233) · [页需求](facts-and-boundaries.yaml#L248) · [对照](facts-and-boundaries.yaml#L263) |
| P11 | 0x0000100000000000 | IN_DOMAIN | 32 | 32 | 4294967296 | 8796093022209–17592186044416 | 8796093022208 | 32 | [K/V](facts-and-boundaries.yaml#L234) · [页需求](facts-and-boundaries.yaml#L249) · [对照](facts-and-boundaries.yaml#L264) |
| P12 | 0x0000100000000001 | IN_DOMAIN | 33 | 33 | 4294967297 | 17592186044417–35184372088832 | 17592186044416 | 33 | [K/V](facts-and-boundaries.yaml#L235) · [页需求](facts-and-boundaries.yaml#L250) · [对照](facts-and-boundaries.yaml#L265) |
| P13 | 0x8000000000000000 | IN_DOMAIN | 51 | 51 | 2251799813685248 | 4611686018427387905–9223372036854775808 | 4611686018427387904 | 51 | [K/V](facts-and-boundaries.yaml#L236) · [页需求](facts-and-boundaries.yaml#L251) · [对照](facts-and-boundaries.yaml#L266) |
| P14 | 0xFFFFFFFFFFFFFFFF | IN_DOMAIN | 52 | 52 | 4503599627370496 | 9223372036854775809–18446744073709551616 | 9223372036854775808 | 52 | [K/V](facts-and-boundaries.yaml#L237) · [页需求](facts-and-boundaries.yaml#L252) · [对照](facts-and-boundaries.yaml#L267) |

| 模式 | 域外 | 有值 | 小值返回 | ilog2 | 宏小参数 | fls64 | fls64 实参零 | 覆盖 | 最小 | 值型同 | 值型异 | 域同 | 同宽计数 | 取数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| K | 1 | 13 | 2 | 11 | 0 | 0 | 0 | 13 | 13 | 13 | 0 | 14 | 13 | [逐模式实数](facts-and-boundaries.yaml#L274) |
| V | 1 | 13 | 0 | 0 | 0 | 13 | 3 | 13 | 13 | 13 | 0 | 14 | 13 | [逐模式实数](facts-and-boundaries.yaml#L275) |

P01 的两个结果均为空。源码的常量零值返回式以及非常量减一、移位和位置函数是各自可定位的文本。 [P01 两段文本位置](facts-and-boundaries.yaml#L224) [定义域及常量零值文本](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L24-L38) [非常量文本](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L40-L43)

P04 到 P05 从 4,096 到 4,097 字节，覆盖档从 1 页到 2 页。K 在两案都走宏路径，P04 的 K 返回 0 与 V 一致。P07 到 P08 从 2 页容量跨为 3 页需求，最小覆盖档从 2 页到 4 页。P11 到 P12 把相同的边界推到所需 2^32 页附近。 [P04 容量](facts-and-boundaries.yaml#L242) [P05 容量](facts-and-boundaries.yaml#L243) [P07 容量](facts-and-boundaries.yaml#L245) [P08 容量](facts-and-boundaries.yaml#L246) [P11 容量](facts-and-boundaries.yaml#L249) [P12 容量](facts-and-boundaries.yaml#L250) [P04 的 K/V 轨迹](facts-and-boundaries.yaml#L227)

P14 的首个覆盖容量为 2^64 字节，属于数学整数。源入参、减后值和移位结果另按 unsigned long 的 64 位域保存。 [数学容量原行](facts-and-boundaries.yaml#L252) [源宽轨迹原行](facts-and-boundaries.yaml#L237) [入参及使用](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L29-L43) [源位宽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/bitsperlong.h#L7)

## 直接消费点与运行边界

kmalloc_large(size_t size, gfp_t flags) 将字节量交给 get_order，再将这个结果作为 alloc_pages 的阶参数。分析止于调用表达式。实际常量折叠、指令行为、装入对象及分配结果待证。 [kmalloc_large 形参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slab_common.c#L265) [阶数消费行](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/mm/kmalloc/slab_common.c#L268) [同版本同次调用的重开条件](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L407)
