---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-STATX-METADATA-VIEWS-264
record_type: statx_metadata_display_analysis
produced_by: gpt-6.2-sol
authored_by: MYOS2-LEAD-002-CODEX-EXEC-124
author_task_id: 01a2cf74-91bb-7541-994c-f029913dadcd
author_turn_id: 01a2cf74-9a67-7072-84d8-a47bb3a7d25f
model_per_owner: gpt-6.2-sol / max
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
evidence_class: 固定源码文字、合成普通值与既有公开原证
base_snapshot: time
source_pin_short12: a039d9803ade
published_contract_short12: d8fa3dc37ac5
date: '2027-01-01'
date_timezone: Asia/Shanghai
phase: 2
status: final
inputs_read:
- object: d8fa3dc37ac5:55305e8a9a1c
  key: 两路布局、顺序与事件
  lines:
  - 99
  - 104
  bytes:
  - 6891
  - 8457
  five:
  - 1566
  - 6
  - 0
  - 0
  - d1492c3ca1b3
  ref: refs/heads/agent/MYOS2-LEAD-002
  commit_short12: d8fa3dc37ac5
  path: agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md
  blob_short12: 55305e8a9a1c
  whole_five:
  - 60577
  - 645
  - 0
  - 0
  - 999920e502be
- object: d8fa3dc37ac5:55305e8a9a1c
  key: M 逐格规则
  lines:
  - 111
  - 119
  bytes:
  - 8740
  - 10165
  five:
  - 1425
  - 9
  - 0
  - 0
  - dddc717ea1e5
  ref: refs/heads/agent/MYOS2-LEAD-002
  commit_short12: d8fa3dc37ac5
  path: agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md
  blob_short12: 55305e8a9a1c
  whole_five:
  - 60577
  - 645
  - 0
  - 0
  - 999920e502be
- object: d8fa3dc37ac5:55305e8a9a1c
  key: M 具名输入与案覆盖 / 独立字节输入与案覆盖
  lines:
  - 123
  - 142
  bytes:
  - 10338
  - 11512
  five:
  - 1174
  - 20
  - 0
  - 0
  - 8ccb52aece5b
  ref: refs/heads/agent/MYOS2-LEAD-002
  commit_short12: d8fa3dc37ac5
  path: agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md
  blob_short12: 55305e8a9a1c
  whole_five:
  - 60577
  - 645
  - 0
  - 0
  - 999920e502be
- object: d8fa3dc37ac5:55305e8a9a1c
  key: T 逐格规则与两侧给值
  lines:
  - 146
  - 162
  bytes:
  - 11540
  - 12622
  five:
  - 1082
  - 17
  - 0
  - 0
  - 0c94ea61b620
  ref: refs/heads/agent/MYOS2-LEAD-002
  commit_short12: d8fa3dc37ac5
  path: agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md
  blob_short12: 55305e8a9a1c
  whole_five:
  - 60577
  - 645
  - 0
  - 0
  - 999920e502be
- object: d8fa3dc37ac5:55305e8a9a1c
  key: H 逐格规则与两侧给值
  lines:
  - 166
  - 175
  bytes:
  - 12659
  - 13674
  five:
  - 1015
  - 10
  - 0
  - 0
  - 21ff977cef0f
  ref: refs/heads/agent/MYOS2-LEAD-002
  commit_short12: d8fa3dc37ac5
  path: agent-workspace/lead/MYOS2-LEAD-002/334-kernel-statx-metadata-views-contract.md
  blob_short12: 55305e8a9a1c
  whole_five:
  - 60577
  - 645
  - 0
  - 0
  - 999920e502be
- object: a039d9803ade:b5e64e382942
  key: 条件守卫与模式字分类
  lines:
  - 7
  - 42
  bytes:
  - 152
  - 1772
  five:
  - 1620
  - 36
  - 0
  - 160
  - cb27199608df
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 时间成员类型与保留字段
  lines:
  - 54
  - 58
  bytes:
  - 2102
  - 2211
  five:
  - 109
  - 5
  - 0
  - 11
  - a6db853494d3
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 成员名、布局和 512 单位
  lines:
  - 97
  - 117
  bytes:
  - 3608
  - 4524
  five:
  - 916
  - 21
  - 0
  - 71
  - 21a8ac8bc43b
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 明确的普通字段位
  lines:
  - 139
  - 162
  bytes:
  - 5094
  - 6272
  five:
  - 1178
  - 24
  - 0
  - 80
  - 200f5eb0ddfd
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 逐位属性
  lines:
  - 179
  - 187
  bytes:
  - 6898
  - 7563
  five:
  - 665
  - 9
  - 0
  - 23
  - 8697402b74ac
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:edc30400f649
  key: 同步位类型和值
  lines:
  - 107
  - 110
  bytes:
  - 3824
  - 4159
  five:
  - 335
  - 4
  - 0
  - 15
  - e040c8b272bc
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/fcntl.h
  blob_short12: edc30400f649
  whole_five:
  - 4258
  - 113
  - 0
  - 238
  - 60083ea0d967
- object: a039d9803ade:14802a5ae5f4
  key: 非汇编别名与两条 long long 分支
  lines:
  - 14
  - 35
  bytes:
  - 296
  - 804
  five:
  - 508
  - 22
  - 0
  - 51
  - 8fedc3cbd469
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/asm-generic/int-ll64.h
  blob_short12: 14802a5ae5f4
  whole_five:
  - 874
  - 38
  - 0
  - 53
  - 99eec9bd74a3
- object: a039d9803ade:b5e64e382942
  key: 模式宏可见性条件
  lines:
  - 7
  - 7
  bytes:
  - 152
  - 219
  five:
  - 67
  - 1
  - 0
  - 1
  - f5435d8bb99e
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 时间的纪元、符号、纳秒、保留项
  lines:
  - 44
  - 58
  bytes:
  - 1773
  - 2211
  five:
  - 438
  - 15
  - 0
  - 21
  - e3b107c77014
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 请求、返回、兼容填值与近似值
  lines:
  - 64
  - 95
  bytes:
  - 2304
  - 3603
  five:
  - 1299
  - 32
  - 0
  - 32
  - 18aa6143e322
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 成员声明和偏移注释
  lines:
  - 97
  - 130
  bytes:
  - 3608
  - 4874
  five:
  - 1266
  - 34
  - 0
  - 104
  - 6c349b0e72ee
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 请求及返回文字
  lines:
  - 133
  - 138
  bytes:
  - 4902
  - 5094
  five:
  - 192
  - 6
  - 0
  - 6
  - 9a6679eb8687
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 旧 STATX_ALL 条件
  lines:
  - 156
  - 163
  bytes:
  - 6042
  - 6280
  five:
  - 238
  - 8
  - 0
  - 11
  - b54d841083a6
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:b5e64e382942
  key: 同一属性的支持和值字
  lines:
  - 165
  - 178
  bytes:
  - 6281
  - 6898
  five:
  - 617
  - 14
  - 0
  - 14
  - d44e508172d9
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/linux/stat.h
  blob_short12: b5e64e382942
  whole_five:
  - 7595
  - 188
  - 0
  - 449
  - 87110b99a8a1
- object: a039d9803ade:14802a5ae5f4
  key: 非汇编别名与两条 long long 分支
  lines:
  - 14
  - 35
  bytes:
  - 296
  - 804
  five:
  - 508
  - 22
  - 0
  - 51
  - 8fedc3cbd469
  ref: refs/remotes/origin/time
  commit_short12: a039d9803ade
  path: mykernel/include/uapi/asm-generic/int-ll64.h
  blob_short12: 14802a5ae5f4
  whole_five:
  - 874
  - 38
  - 0
  - 53
  - 99eec9bd74a3
open_questions:
- 活动构建、真实同一文件对象及消费者展示待独立原证。
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
---

# 第 264 批 · statx 文件元数据展示

19 个合成案例各求两路。两侧各 171 格，93 格有值、78 格为空、93 个静态展示事件。空格为 D 13、P 26、G 39。两侧都只按本案的数据和有序访问规则取值。

## 展示的字段和取值顺序

**请求字和返回字各有作用。** `m1` 把调用者的 q 分成原字、13 个具名位、保留位和余码。`m2` 同样处理回填 r。`m3` 对具名位给出两者均有、仅请求、仅返回的三组。后续普通载荷取值看 r。注释中的 `st_mask` 对应实际声明的 `stx_mask`。`STATX_BASIC_STATS` 为 `0x07FF`。旧用户侧 `STATX_ALL` 为 `0x0FFF`，等于 BASIC_STATS 加 BTIME，MNT_ID 是另一个位。兼容填值可能出现在返回位清零时，展示模型保留这个边界。

**模式、大小和访问提示。** `m4` 只取独立 f 的 `0x6000` 同步位，编码 0、`0x2000`、`0x4000` 分别记 AS_STAT、FORCE_SYNC、DONT_SYNC。组合 `0x6000` 保留为 RAW，其他原位保存在第三分量。`m5` 由 TYPE 选择 16 位 `stx_mode` 高四位和普通文件判断。M02 得目录 `0x4000`、false。`m6` 由 MODE 选择同字的低 12 位，再按特殊、用户、组、其他各三位输出。`m7` 独取 `stx_blksize`，单位字节，含义为一般 I/O 的首选大小。`m8` 由 SIZE 选择文件字节数。`m9` 由 BLOCKS 选择分配块数，以每块 512 字节作无截断乘法。M08 的块量折算为 `0x1000000000000000200` 字节。`m10` 从 m8 到 m9 顺取，M03 在先得大小零后才传播 m9 的守卫拒绝。

**四种时间。** `t1` 取回填 r。`t2`、`t3`、`t4`、`t5` 依次对应访问、创建、属性变更、数据修改时间。各自先读该位，再取有符号秒及无符号纳秒。给定布局按小端重组，秒的高位为 1 时减去 `2^64`。各时间结构占 16 字节，其中后四字节为保留项。T03.t2 的字节路已得秒 `-1` 和两字节纳秒前缀，首缺 `z+4A`，`z+4B` 未访。T03.t3 缺秒停于 `z+50`，纳秒零仍未访。T05.t4 是有型 `(0,0)`。

**属性显示。** `h1` 读 `stx_attributes_mask`，`h2` 读 `stx_attributes`。两格保留原字和具名位之外的余码。`h3` 至 `h11` 依次是 COMPRESSED、IMMUTABLE、APPEND、NODUMP、ENCRYPTED、AUTOMOUNT、MOUNT_ROOT、VERITY、DAX。各格先验该位的支持，才消费值字。同一案例里 h2 的独立取字与各属性格是否访问 h2 分别留痕。H03.h3 无展示，h4 为 false、h11 为 true。H06 两个受支持的格都传播缺字节 `z+0A`。本题只展示属性位值。

D 表示实际遇到直接缺输入，P 表示实际遇到无值上游并承接该上游的最终根，G 表示守卫资料齐备但未选中载荷。每个有类型的值发出一次静态展示事件，包含有型零、false 和整个元组。类型表和事件由两图各自给出，图也保存候选、主辅边、实访与未访。本模型采用题设的字节宽度、小端和二补码，范围为固定声明和合成输入。

## 有序格表

每条案行依原格顺序记录类型、值、首因、物理根与静态事件。数值表用 JSON 十进制，正文保留便于核对的十六进制示例。E 行集中列出本案 PAIR；每格另给确切子行。

## 原输入的直接定位

INPUT_USE {"case":"M01","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M01/A具名","lines":[135,135],"bytes":[10715,10753],"five":[38,1,0,0,"2fca163ff7ce"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M01/B字节或删窗","lines":[135,135],"bytes":[10715,10753],"five":[38,1,0,0,"2fca163ff7ce"]}]}
INPUT_USE {"case":"M02","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M02/A具名","lines":[136,136],"bytes":[10753,10877],"five":[124,1,0,0,"618cbc92e10f"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M02/B字节或删窗","lines":[136,136],"bytes":[10753,10877],"five":[124,1,0,0,"618cbc92e10f"]}]}
INPUT_USE {"case":"M03","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M03/A具名","lines":[137,137],"bytes":[10877,11014],"five":[137,1,0,0,"cd399196b931"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M03/B字节或删窗","lines":[137,137],"bytes":[10877,11014],"five":[137,1,0,0,"cd399196b931"]}]}
INPUT_USE {"case":"M04","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M04/A具名","lines":[138,138],"bytes":[11014,11192],"five":[178,1,0,0,"3962e82f17da"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M04/B字节或删窗","lines":[138,138],"bytes":[11014,11192],"five":[178,1,0,0,"3962e82f17da"]}]}
INPUT_USE {"case":"M05","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M05/A具名","lines":[139,139],"bytes":[11192,11246],"five":[54,1,0,0,"ebfea304062b"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M05/B字节或删窗","lines":[139,139],"bytes":[11192,11246],"five":[54,1,0,0,"ebfea304062b"]}]}
INPUT_USE {"case":"M06","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M06/A具名","lines":[140,140],"bytes":[11246,11296],"five":[50,1,0,0,"e3fcd678189f"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M06/B字节或删窗","lines":[140,140],"bytes":[11246,11296],"five":[50,1,0,0,"e3fcd678189f"]}]}
INPUT_USE {"case":"M07","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M07/A具名","lines":[141,141],"bytes":[11296,11365],"five":[69,1,0,0,"ce4d7854a89f"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M07/B字节或删窗","lines":[141,141],"bytes":[11296,11365],"five":[69,1,0,0,"ce4d7854a89f"]}]}
INPUT_USE {"case":"M08","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/A具名","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M08/A具名","lines":[142,142],"bytes":[11365,11512],"five":[147,1,0,0,"efeeae634019"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M底表/B字节或删窗","lines":[123,131],"bytes":[10338,10651],"five":[313,9,0,0,"f5c2032b9931"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"M08/B字节或删窗","lines":[142,142],"bytes":[11365,11512],"five":[147,1,0,0,"efeeae634019"]}]}
INPUT_USE {"case":"T01","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/A具名","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T01/A具名","lines":[158,158],"bytes":[12307,12345],"five":[38,1,0,0,"b21d140f191a"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/B字节或删窗","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T01/B字节或删窗","lines":[158,158],"bytes":[12307,12345],"five":[38,1,0,0,"b21d140f191a"]}]}
INPUT_USE {"case":"T02","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/A具名","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T02/A具名","lines":[159,159],"bytes":[12345,12413],"five":[68,1,0,0,"732f3f0aef43"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/B字节或删窗","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T02/B字节或删窗","lines":[159,159],"bytes":[12345,12413],"five":[68,1,0,0,"732f3f0aef43"]}]}
INPUT_USE {"case":"T03","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/A具名","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T03/A具名","lines":[160,160],"bytes":[12413,12519],"five":[106,1,0,0,"b48778d2846f"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/B字节或删窗","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T03/B字节或删窗","lines":[160,160],"bytes":[12413,12519],"five":[106,1,0,0,"b48778d2846f"]}]}
INPUT_USE {"case":"T04","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/A具名","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T04/A具名","lines":[161,161],"bytes":[12519,12549],"five":[30,1,0,0,"e41051760210"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/B字节或删窗","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T04/B字节或删窗","lines":[161,161],"bytes":[12519,12549],"five":[30,1,0,0,"e41051760210"]}]}
INPUT_USE {"case":"T05","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/A具名","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T05/A具名","lines":[162,162],"bytes":[12549,12622],"five":[73,1,0,0,"a21d34a9efa9"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T底表/B字节或删窗","lines":[148,154],"bytes":[11900,12256],"five":[356,7,0,0,"e15d5e95ded3"]},{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"T05/B字节或删窗","lines":[162,162],"bytes":[12549,12622],"five":[73,1,0,0,"a21d34a9efa9"]}]}
INPUT_USE {"case":"H01","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H01/A具名","lines":[170,170],"bytes":[13298,13368],"five":[70,1,0,0,"ec020304564e"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H01/B字节或删窗","lines":[170,170],"bytes":[13298,13368],"five":[70,1,0,0,"ec020304564e"]}]}
INPUT_USE {"case":"H02","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H02/A具名","lines":[171,171],"bytes":[13368,13468],"five":[100,1,0,0,"2b0f9c9e2575"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H02/B字节或删窗","lines":[171,171],"bytes":[13368,13468],"five":[100,1,0,0,"2b0f9c9e2575"]}]}
INPUT_USE {"case":"H03","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H03/A具名","lines":[172,172],"bytes":[13468,13538],"five":[70,1,0,0,"26a1529b5883"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H03/B字节或删窗","lines":[172,172],"bytes":[13468,13538],"five":[70,1,0,0,"26a1529b5883"]}]}
INPUT_USE {"case":"H04","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H04/A具名","lines":[173,173],"bytes":[13538,13578],"five":[40,1,0,0,"626a9b052b04"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H04/B字节或删窗","lines":[173,173],"bytes":[13538,13578],"five":[40,1,0,0,"626a9b052b04"]}]}
INPUT_USE {"case":"H05","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H05/A具名","lines":[174,174],"bytes":[13578,13618],"five":[40,1,0,0,"853f99092c7c"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H05/B字节或删窗","lines":[174,174],"bytes":[13578,13618],"five":[40,1,0,0,"853f99092c7c"]}]}
INPUT_USE {"case":"H06","A":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H06/A具名","lines":[175,175],"bytes":[13618,13674],"five":[56,1,0,0,"2cc23e9c9909"]}],"B":[{"object":"d8fa3dc37ac5:55305e8a9a1c","key":"H06/B字节或删窗","lines":[175,175],"bytes":[13618,13674],"five":[56,1,0,0,"2cc23e9c9909"]}]}

### A · 具名字段

| 路 | 案 | 格/有/D/P/G/空/事件 | E.PAIR | 顺序格数据 |
| --- | --- | --- | --- | --- |
| A | M01 | 10/10/0/0/0/0/10 | L590–599 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2047,2047,false,0],"first":null,"graph":"/cells/M01.m1","event":"A:M01.m1","graph_line":609,"pair_line":590,"pair_key":"M01.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1539,1539,false,0],"first":null,"graph":"/cells/M01.m2","event":"A:M01.m2","graph_line":610,"pair_line":591,"pair_key":"M01.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[1539,508,0],"first":null,"graph":"/cells/M01.m3","event":"A:M01.m3","graph_line":611,"pair_line":592,"pair_key":"M01.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"/cells/M01.m4","event":"A:M01.m4","graph_line":612,"pair_line":593,"pair_key":"M01.m4"},"m5":{"type":"tuple<u16,bool>","state":"V","value":[32768,true],"first":null,"graph":"/cells/M01.m5","event":"A:M01.m5","graph_line":613,"pair_line":594,"pair_key":"M01.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"V","value":[1440,2,6,4,0],"first":null,"graph":"/cells/M01.m6","event":"A:M01.m6","graph_line":614,"pair_line":595,"pair_key":"M01.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"/cells/M01.m7","event":"A:M01.m7","graph_line":615,"pair_line":596,"pair_key":"M01.m7"},"m8":{"type":"u64","state":"V","value":4660,"first":null,"graph":"/cells/M01.m8","event":"A:M01.m8","graph_line":616,"pair_line":597,"pair_key":"M01.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[16,8192],"first":null,"graph":"/cells/M01.m9","event":"A:M01.m9","graph_line":617,"pair_line":598,"pair_key":"M01.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"V","value":[4660,16,8192],"first":null,"graph":"/cells/M01.m10","event":"A:M01.m10","graph_line":618,"pair_line":599,"pair_key":"M01.m10"}}` |
| A | M02 | 10/7/0/1/2/3/7 | L603–612 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[512,512,false,0],"first":null,"graph":"/cells/M02.m1","event":"A:M02.m1","graph_line":619,"pair_line":603,"pair_key":"M02.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1025,1025,false,0],"first":null,"graph":"/cells/M02.m2","event":"A:M02.m2","graph_line":620,"pair_line":604,"pair_key":"M02.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[0,512,1025],"first":null,"graph":"/cells/M02.m3","event":"A:M02.m3","graph_line":621,"pair_line":605,"pair_key":"M02.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[8192,"FORCE_SYNC",4096],"first":null,"graph":"/cells/M02.m4","event":"A:M02.m4","graph_line":622,"pair_line":606,"pair_key":"M02.m4"},"m5":{"type":"tuple<u16,bool>","state":"V","value":[16384,false],"first":null,"graph":"/cells/M02.m5","event":"A:M02.m5","graph_line":623,"pair_line":607,"pair_key":"M02.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M02.m6/guard","root":"/cells/M02.m6/guard","physical":"/cells/M02.m6/guard","logical_field":"MODE","category":"G"},"graph":"/cells/M02.m6","event":null,"graph_line":624,"pair_line":608,"pair_key":"M02.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"/cells/M02.m7","event":"A:M02.m7","graph_line":625,"pair_line":609,"pair_key":"M02.m7"},"m8":{"type":"u64","state":"G","value":null,"first":{"state":"G","instant":"/cells/M02.m8/guard","root":"/cells/M02.m8/guard","physical":"/cells/M02.m8/guard","logical_field":"SIZE","category":"G"},"graph":"/cells/M02.m8","event":null,"graph_line":626,"pair_line":610,"pair_key":"M02.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[0,0],"first":null,"graph":"/cells/M02.m9","event":"A:M02.m9","graph_line":627,"pair_line":611,"pair_key":"M02.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M02.m8","root":"/cells/M02.m8/guard","physical":"/cells/M02.m8/guard","logical_field":"SIZE","category":"G"},"graph":"/cells/M02.m10","event":null,"graph_line":628,"pair_line":612,"pair_key":"M02.m10"}}` |
| A | M03 | 10/7/0/1/2/3/7 | L616–625 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[0,0,false,0],"first":null,"graph":"/cells/M03.m1","event":"A:M03.m1","graph_line":629,"pair_line":616,"pair_key":"M03.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[514,514,false,0],"first":null,"graph":"/cells/M03.m2","event":"A:M03.m2","graph_line":630,"pair_line":617,"pair_key":"M03.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[0,0,514],"first":null,"graph":"/cells/M03.m3","event":"A:M03.m3","graph_line":631,"pair_line":618,"pair_key":"M03.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[16384,"DONT_SYNC",0],"first":null,"graph":"/cells/M03.m4","event":"A:M03.m4","graph_line":632,"pair_line":619,"pair_key":"M03.m4"},"m5":{"type":"tuple<u16,bool>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M03.m5/guard","root":"/cells/M03.m5/guard","physical":"/cells/M03.m5/guard","logical_field":"TYPE","category":"G"},"graph":"/cells/M03.m5","event":null,"graph_line":633,"pair_line":620,"pair_key":"M03.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"V","value":[0,0,0,0,0],"first":null,"graph":"/cells/M03.m6","event":"A:M03.m6","graph_line":634,"pair_line":621,"pair_key":"M03.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"/cells/M03.m7","event":"A:M03.m7","graph_line":635,"pair_line":622,"pair_key":"M03.m7"},"m8":{"type":"u64","state":"V","value":0,"first":null,"graph":"/cells/M03.m8","event":"A:M03.m8","graph_line":636,"pair_line":623,"pair_key":"M03.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M03.m9/guard","root":"/cells/M03.m9/guard","physical":"/cells/M03.m9/guard","logical_field":"BLOCKS","category":"G"},"graph":"/cells/M03.m9","event":null,"graph_line":637,"pair_line":624,"pair_key":"M03.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M03.m9","root":"/cells/M03.m9/guard","physical":"/cells/M03.m9/guard","logical_field":"BLOCKS","category":"G"},"graph":"/cells/M03.m10","event":null,"graph_line":638,"pair_line":625,"pair_key":"M03.m10"}}` |
| A | M04 | 10/10/0/0/0/0/10 | L629–638 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2147495935,4095,true,8192],"first":null,"graph":"/cells/M04.m1","event":"A:M04.m1","graph_line":639,"pair_line":629,"pair_key":"M04.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[5635,5635,false,0],"first":null,"graph":"/cells/M04.m2","event":"A:M04.m2","graph_line":640,"pair_line":630,"pair_key":"M04.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[1539,2556,4096],"first":null,"graph":"/cells/M04.m3","event":"A:M04.m3","graph_line":641,"pair_line":631,"pair_key":"M04.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[24576,"RAW",0],"first":null,"graph":"/cells/M04.m4","event":"A:M04.m4","graph_line":642,"pair_line":632,"pair_key":"M04.m4"},"m5":{"type":"tuple<u16,bool>","state":"V","value":[32768,true],"first":null,"graph":"/cells/M04.m5","event":"A:M04.m5","graph_line":643,"pair_line":633,"pair_key":"M04.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"V","value":[1440,2,6,4,0],"first":null,"graph":"/cells/M04.m6","event":"A:M04.m6","graph_line":644,"pair_line":634,"pair_key":"M04.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"/cells/M04.m7","event":"A:M04.m7","graph_line":645,"pair_line":635,"pair_key":"M04.m7"},"m8":{"type":"u64","state":"V","value":4294967299,"first":null,"graph":"/cells/M04.m8","event":"A:M04.m8","graph_line":646,"pair_line":636,"pair_key":"M04.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[8388609,4294967808],"first":null,"graph":"/cells/M04.m9","event":"A:M04.m9","graph_line":647,"pair_line":637,"pair_key":"M04.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"V","value":[4294967299,8388609,4294967808],"first":null,"graph":"/cells/M04.m10","event":"A:M04.m10","graph_line":648,"pair_line":638,"pair_key":"M04.m10"}}` |
| A | M05 | 10/6/3/1/0/4/6 | L642–651 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/M05/q","root":"/named_inputs/M05/q","physical":"q+[0x00,0x04)","logical_field":"q","category":"D"},"graph":"/cells/M05.m1","event":null,"graph_line":649,"pair_line":642,"pair_key":"M05.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1539,1539,false,0],"first":null,"graph":"/cells/M05.m2","event":"A:M05.m2","graph_line":650,"pair_line":643,"pair_key":"M05.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M05.m1","root":"/named_inputs/M05/q","physical":"q+[0x00,0x04)","logical_field":"q","category":"D"},"graph":"/cells/M05.m3","event":null,"graph_line":651,"pair_line":644,"pair_key":"M05.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"/cells/M05.m4","event":"A:M05.m4","graph_line":652,"pair_line":645,"pair_key":"M05.m4"},"m5":{"type":"tuple<u16,bool>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/M05/w","root":"/named_inputs/M05/w","physical":"z+[0x1C,0x1E)","logical_field":"w","category":"D"},"graph":"/cells/M05.m5","event":null,"graph_line":653,"pair_line":646,"pair_key":"M05.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/M05/w","root":"/named_inputs/M05/w","physical":"z+[0x1C,0x1E)","logical_field":"w","category":"D"},"graph":"/cells/M05.m6","event":null,"graph_line":654,"pair_line":647,"pair_key":"M05.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"/cells/M05.m7","event":"A:M05.m7","graph_line":655,"pair_line":648,"pair_key":"M05.m7"},"m8":{"type":"u64","state":"V","value":4660,"first":null,"graph":"/cells/M05.m8","event":"A:M05.m8","graph_line":656,"pair_line":649,"pair_key":"M05.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[16,8192],"first":null,"graph":"/cells/M05.m9","event":"A:M05.m9","graph_line":657,"pair_line":650,"pair_key":"M05.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"V","value":[4660,16,8192],"first":null,"graph":"/cells/M05.m10","event":"A:M05.m10","graph_line":658,"pair_line":651,"pair_key":"M05.m10"}}` |
| A | M06 | 10/2/2/6/0/8/2 | L655–664 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2047,2047,false,0],"first":null,"graph":"/cells/M06.m1","event":"A:M06.m1","graph_line":659,"pair_line":655,"pair_key":"M06.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/M06/r","root":"/named_inputs/M06/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/M06.m2","event":null,"graph_line":660,"pair_line":656,"pair_key":"M06.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M06.m2","root":"/named_inputs/M06/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/M06.m3","event":null,"graph_line":661,"pair_line":657,"pair_key":"M06.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/M06/f","root":"/named_inputs/M06/f","physical":"f+[0x00,0x04)","logical_field":"f","category":"D"},"graph":"/cells/M06.m4","event":null,"graph_line":662,"pair_line":658,"pair_key":"M06.m4"},"m5":{"type":"tuple<u16,bool>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M06.m2","root":"/named_inputs/M06/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/M06.m5","event":null,"graph_line":663,"pair_line":659,"pair_key":"M06.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M06.m2","root":"/named_inputs/M06/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/M06.m6","event":null,"graph_line":664,"pair_line":660,"pair_key":"M06.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"/cells/M06.m7","event":"A:M06.m7","graph_line":665,"pair_line":661,"pair_key":"M06.m7"},"m8":{"type":"u64","state":"P","value":null,"first":{"state":"P","instant":"/cells/M06.m2","root":"/named_inputs/M06/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/M06.m8","event":null,"graph_line":666,"pair_line":662,"pair_key":"M06.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M06.m2","root":"/named_inputs/M06/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/M06.m9","event":null,"graph_line":667,"pair_line":663,"pair_key":"M06.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M06.m8","root":"/named_inputs/M06/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/M06.m10","event":null,"graph_line":668,"pair_line":664,"pair_key":"M06.m10"}}` |
| A | M07 | 10/5/0/1/4/5/5 | L668–677 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[4095,4095,false,0],"first":null,"graph":"/cells/M07.m1","event":"A:M07.m1","graph_line":669,"pair_line":668,"pair_key":"M07.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[0,0,false,0],"first":null,"graph":"/cells/M07.m2","event":"A:M07.m2","graph_line":670,"pair_line":669,"pair_key":"M07.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[0,4095,0],"first":null,"graph":"/cells/M07.m3","event":"A:M07.m3","graph_line":671,"pair_line":670,"pair_key":"M07.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"/cells/M07.m4","event":"A:M07.m4","graph_line":672,"pair_line":671,"pair_key":"M07.m4"},"m5":{"type":"tuple<u16,bool>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M07.m5/guard","root":"/cells/M07.m5/guard","physical":"/cells/M07.m5/guard","logical_field":"TYPE","category":"G"},"graph":"/cells/M07.m5","event":null,"graph_line":673,"pair_line":672,"pair_key":"M07.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M07.m6/guard","root":"/cells/M07.m6/guard","physical":"/cells/M07.m6/guard","logical_field":"MODE","category":"G"},"graph":"/cells/M07.m6","event":null,"graph_line":674,"pair_line":673,"pair_key":"M07.m6"},"m7":{"type":"u32","state":"V","value":0,"first":null,"graph":"/cells/M07.m7","event":"A:M07.m7","graph_line":675,"pair_line":674,"pair_key":"M07.m7"},"m8":{"type":"u64","state":"G","value":null,"first":{"state":"G","instant":"/cells/M07.m8/guard","root":"/cells/M07.m8/guard","physical":"/cells/M07.m8/guard","logical_field":"SIZE","category":"G"},"graph":"/cells/M07.m8","event":null,"graph_line":676,"pair_line":675,"pair_key":"M07.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M07.m9/guard","root":"/cells/M07.m9/guard","physical":"/cells/M07.m9/guard","logical_field":"BLOCKS","category":"G"},"graph":"/cells/M07.m9","event":null,"graph_line":677,"pair_line":676,"pair_key":"M07.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M07.m8","root":"/cells/M07.m8/guard","physical":"/cells/M07.m8/guard","logical_field":"SIZE","category":"G"},"graph":"/cells/M07.m10","event":null,"graph_line":678,"pair_line":677,"pair_key":"M07.m10"}}` |
| A | M08 | 10/5/2/1/2/5/5 | L681–690 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2047,2047,false,0],"first":null,"graph":"/cells/M08.m1","event":"A:M08.m1","graph_line":679,"pair_line":681,"pair_key":"M08.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1536,1536,false,0],"first":null,"graph":"/cells/M08.m2","event":"A:M08.m2","graph_line":680,"pair_line":682,"pair_key":"M08.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[1536,511,0],"first":null,"graph":"/cells/M08.m3","event":"A:M08.m3","graph_line":681,"pair_line":683,"pair_key":"M08.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"/cells/M08.m4","event":"A:M08.m4","graph_line":682,"pair_line":684,"pair_key":"M08.m4"},"m5":{"type":"tuple<u16,bool>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M08.m5/guard","root":"/cells/M08.m5/guard","physical":"/cells/M08.m5/guard","logical_field":"TYPE","category":"G"},"graph":"/cells/M08.m5","event":null,"graph_line":683,"pair_line":685,"pair_key":"M08.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"G","value":null,"first":{"state":"G","instant":"/cells/M08.m6/guard","root":"/cells/M08.m6/guard","physical":"/cells/M08.m6/guard","logical_field":"MODE","category":"G"},"graph":"/cells/M08.m6","event":null,"graph_line":684,"pair_line":686,"pair_key":"M08.m6"},"m7":{"type":"u32","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/M08/i","root":"/named_inputs/M08/i","physical":"z+[0x04,0x08)","logical_field":"i","category":"D"},"graph":"/cells/M08.m7","event":null,"graph_line":685,"pair_line":687,"pair_key":"M08.m7"},"m8":{"type":"u64","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/M08/s","root":"/named_inputs/M08/s","physical":"z+[0x28,0x30)","logical_field":"s","category":"D"},"graph":"/cells/M08.m8","event":null,"graph_line":686,"pair_line":688,"pair_key":"M08.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[9223372036854775809,4722366482869645214208],"first":null,"graph":"/cells/M08.m9","event":"A:M08.m9","graph_line":687,"pair_line":689,"pair_key":"M08.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"/cells/M08.m8","root":"/named_inputs/M08/s","physical":"z+[0x28,0x30)","logical_field":"s","category":"D"},"graph":"/cells/M08.m10","event":null,"graph_line":688,"pair_line":690,"pair_key":"M08.m10"}}` |
| A | T01 | 5/5/0/0/0/0/5 | L694–698 | `{"t1":{"type":"u32","state":"V","value":2272,"first":null,"graph":"/cells/T01.t1","event":"A:T01.t1","graph_line":689,"pair_line":694,"pair_key":"T01.t1"},"t2":{"type":"tuple<s64,u32>","state":"V","value":[-1,999999999],"first":null,"graph":"/cells/T01.t2","event":"A:T01.t2","graph_line":690,"pair_line":695,"pair_key":"T01.t2"},"t3":{"type":"tuple<s64,u32>","state":"V","value":[0,0],"first":null,"graph":"/cells/T01.t3","event":"A:T01.t3","graph_line":691,"pair_line":696,"pair_key":"T01.t3"},"t4":{"type":"tuple<s64,u32>","state":"V","value":[1,42],"first":null,"graph":"/cells/T01.t4","event":"A:T01.t4","graph_line":692,"pair_line":697,"pair_key":"T01.t4"},"t5":{"type":"tuple<s64,u32>","state":"V","value":[4294967298,1],"first":null,"graph":"/cells/T01.t5","event":"A:T01.t5","graph_line":693,"pair_line":698,"pair_key":"T01.t5"}}` |
| A | T02 | 5/2/0/0/3/3/2 | L702–706 | `{"t1":{"type":"u32","state":"V","value":64,"first":null,"graph":"/cells/T02.t1","event":"A:T02.t1","graph_line":694,"pair_line":702,"pair_key":"T02.t1"},"t2":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"/cells/T02.t2/guard","root":"/cells/T02.t2/guard","physical":"/cells/T02.t2/guard","logical_field":"atime","category":"G"},"graph":"/cells/T02.t2","event":null,"graph_line":695,"pair_line":703,"pair_key":"T02.t2"},"t3":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"/cells/T02.t3/guard","root":"/cells/T02.t3/guard","physical":"/cells/T02.t3/guard","logical_field":"btime","category":"G"},"graph":"/cells/T02.t3","event":null,"graph_line":696,"pair_line":704,"pair_key":"T02.t3"},"t4":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"/cells/T02.t4/guard","root":"/cells/T02.t4/guard","physical":"/cells/T02.t4/guard","logical_field":"ctime","category":"G"},"graph":"/cells/T02.t4","event":null,"graph_line":697,"pair_line":705,"pair_key":"T02.t4"},"t5":{"type":"tuple<s64,u32>","state":"V","value":[4294967298,1],"first":null,"graph":"/cells/T02.t5","event":"A:T02.t5","graph_line":698,"pair_line":706,"pair_key":"T02.t5"}}` |
| A | T03 | 5/1/2/0/2/4/1 | L710–714 | `{"t1":{"type":"u32","state":"V","value":2080,"first":null,"graph":"/cells/T03.t1","event":"A:T03.t1","graph_line":699,"pair_line":710,"pair_key":"T03.t1"},"t2":{"type":"tuple<s64,u32>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/T03/atime.tv_nsec","root":"/named_inputs/T03/atime.tv_nsec","physical":"z+[0x48,0x4C)","logical_field":"atime.tv_nsec","category":"D"},"graph":"/cells/T03.t2","event":null,"graph_line":700,"pair_line":711,"pair_key":"T03.t2"},"t3":{"type":"tuple<s64,u32>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/T03/btime.tv_sec","root":"/named_inputs/T03/btime.tv_sec","physical":"z+[0x50,0x58)","logical_field":"btime.tv_sec","category":"D"},"graph":"/cells/T03.t3","event":null,"graph_line":701,"pair_line":712,"pair_key":"T03.t3"},"t4":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"/cells/T03.t4/guard","root":"/cells/T03.t4/guard","physical":"/cells/T03.t4/guard","logical_field":"ctime","category":"G"},"graph":"/cells/T03.t4","event":null,"graph_line":702,"pair_line":713,"pair_key":"T03.t4"},"t5":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"/cells/T03.t5/guard","root":"/cells/T03.t5/guard","physical":"/cells/T03.t5/guard","logical_field":"mtime","category":"G"},"graph":"/cells/T03.t5","event":null,"graph_line":703,"pair_line":714,"pair_key":"T03.t5"}}` |
| A | T04 | 5/0/1/4/0/5/0 | L718–722 | `{"t1":{"type":"u32","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/T04/r","root":"/named_inputs/T04/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/T04.t1","event":null,"graph_line":704,"pair_line":718,"pair_key":"T04.t1"},"t2":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"/cells/T04.t1","root":"/named_inputs/T04/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/T04.t2","event":null,"graph_line":705,"pair_line":719,"pair_key":"T04.t2"},"t3":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"/cells/T04.t1","root":"/named_inputs/T04/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/T04.t3","event":null,"graph_line":706,"pair_line":720,"pair_key":"T04.t3"},"t4":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"/cells/T04.t1","root":"/named_inputs/T04/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/T04.t4","event":null,"graph_line":707,"pair_line":721,"pair_key":"T04.t4"},"t5":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"/cells/T04.t1","root":"/named_inputs/T04/r","physical":"z+[0x00,0x04)","logical_field":"r","category":"D"},"graph":"/cells/T04.t5","event":null,"graph_line":708,"pair_line":722,"pair_key":"T04.t5"}}` |
| A | T05 | 5/4/0/0/1/1/4 | L726–730 | `{"t1":{"type":"u32","state":"V","value":2047,"first":null,"graph":"/cells/T05.t1","event":"A:T05.t1","graph_line":709,"pair_line":726,"pair_key":"T05.t1"},"t2":{"type":"tuple<s64,u32>","state":"V","value":[-1,999999999],"first":null,"graph":"/cells/T05.t2","event":"A:T05.t2","graph_line":710,"pair_line":727,"pair_key":"T05.t2"},"t3":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"/cells/T05.t3/guard","root":"/cells/T05.t3/guard","physical":"/cells/T05.t3/guard","logical_field":"btime","category":"G"},"graph":"/cells/T05.t3","event":null,"graph_line":711,"pair_line":728,"pair_key":"T05.t3"},"t4":{"type":"tuple<s64,u32>","state":"V","value":[0,0],"first":null,"graph":"/cells/T05.t4","event":"A:T05.t4","graph_line":712,"pair_line":729,"pair_key":"T05.t4"},"t5":{"type":"tuple<s64,u32>","state":"V","value":[4294967298,1],"first":null,"graph":"/cells/T05.t5","event":"A:T05.t5","graph_line":713,"pair_line":730,"pair_key":"T05.t5"}}` |
| A | H01 | 11/11/0/0/0/0/11 | L734–744 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[3160180,0],"first":null,"graph":"/cells/H01.h1","event":"A:H01.h1","graph_line":714,"pair_line":734,"pair_key":"H01.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[2107428,0],"first":null,"graph":"/cells/H01.h2","event":"A:H01.h2","graph_line":715,"pair_line":735,"pair_key":"H01.h2"},"h3":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H01.h3","event":"A:H01.h3","graph_line":716,"pair_line":736,"pair_key":"H01.h3"},"h4":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H01.h4","event":"A:H01.h4","graph_line":717,"pair_line":737,"pair_key":"H01.h4"},"h5":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H01.h5","event":"A:H01.h5","graph_line":718,"pair_line":738,"pair_key":"H01.h5"},"h6":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H01.h6","event":"A:H01.h6","graph_line":719,"pair_line":739,"pair_key":"H01.h6"},"h7":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H01.h7","event":"A:H01.h7","graph_line":720,"pair_line":740,"pair_key":"H01.h7"},"h8":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H01.h8","event":"A:H01.h8","graph_line":721,"pair_line":741,"pair_key":"H01.h8"},"h9":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H01.h9","event":"A:H01.h9","graph_line":722,"pair_line":742,"pair_key":"H01.h9"},"h10":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H01.h10","event":"A:H01.h10","graph_line":723,"pair_line":743,"pair_key":"H01.h10"},"h11":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H01.h11","event":"A:H01.h11","graph_line":724,"pair_line":744,"pair_key":"H01.h11"}}` |
| A | H02 | 11/11/0/0/0/0/11 | L748–758 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[4298127476,4294967296],"first":null,"graph":"/cells/H02.h1","event":"A:H02.h1","graph_line":725,"pair_line":748,"pair_key":"H02.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[8590987344,8589934592],"first":null,"graph":"/cells/H02.h2","event":"A:H02.h2","graph_line":726,"pair_line":749,"pair_key":"H02.h2"},"h3":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H02.h3","event":"A:H02.h3","graph_line":727,"pair_line":750,"pair_key":"H02.h3"},"h4":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H02.h4","event":"A:H02.h4","graph_line":728,"pair_line":751,"pair_key":"H02.h4"},"h5":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H02.h5","event":"A:H02.h5","graph_line":729,"pair_line":752,"pair_key":"H02.h5"},"h6":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H02.h6","event":"A:H02.h6","graph_line":730,"pair_line":753,"pair_key":"H02.h6"},"h7":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H02.h7","event":"A:H02.h7","graph_line":731,"pair_line":754,"pair_key":"H02.h7"},"h8":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H02.h8","event":"A:H02.h8","graph_line":732,"pair_line":755,"pair_key":"H02.h8"},"h9":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H02.h9","event":"A:H02.h9","graph_line":733,"pair_line":756,"pair_key":"H02.h9"},"h10":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H02.h10","event":"A:H02.h10","graph_line":734,"pair_line":757,"pair_key":"H02.h10"},"h11":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H02.h11","event":"A:H02.h11","graph_line":735,"pair_line":758,"pair_key":"H02.h11"}}` |
| A | H03 | 11/4/0/0/7/7/4 | L762–772 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[2097168,0],"first":null,"graph":"/cells/H03.h1","event":"A:H03.h1","graph_line":736,"pair_line":762,"pair_key":"H03.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[3145732,0],"first":null,"graph":"/cells/H03.h2","event":"A:H03.h2","graph_line":737,"pair_line":763,"pair_key":"H03.h2"},"h3":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H03.h3/guard","root":"/cells/H03.h3/guard","physical":"/cells/H03.h3/guard","logical_field":"attr3","category":"G"},"graph":"/cells/H03.h3","event":null,"graph_line":738,"pair_line":764,"pair_key":"H03.h3"},"h4":{"type":"bool","state":"V","value":false,"first":null,"graph":"/cells/H03.h4","event":"A:H03.h4","graph_line":739,"pair_line":765,"pair_key":"H03.h4"},"h5":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H03.h5/guard","root":"/cells/H03.h5/guard","physical":"/cells/H03.h5/guard","logical_field":"attr5","category":"G"},"graph":"/cells/H03.h5","event":null,"graph_line":740,"pair_line":766,"pair_key":"H03.h5"},"h6":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H03.h6/guard","root":"/cells/H03.h6/guard","physical":"/cells/H03.h6/guard","logical_field":"attr6","category":"G"},"graph":"/cells/H03.h6","event":null,"graph_line":741,"pair_line":767,"pair_key":"H03.h6"},"h7":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H03.h7/guard","root":"/cells/H03.h7/guard","physical":"/cells/H03.h7/guard","logical_field":"attr7","category":"G"},"graph":"/cells/H03.h7","event":null,"graph_line":742,"pair_line":768,"pair_key":"H03.h7"},"h8":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H03.h8/guard","root":"/cells/H03.h8/guard","physical":"/cells/H03.h8/guard","logical_field":"attr8","category":"G"},"graph":"/cells/H03.h8","event":null,"graph_line":743,"pair_line":769,"pair_key":"H03.h8"},"h9":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H03.h9/guard","root":"/cells/H03.h9/guard","physical":"/cells/H03.h9/guard","logical_field":"attr9","category":"G"},"graph":"/cells/H03.h9","event":null,"graph_line":744,"pair_line":770,"pair_key":"H03.h9"},"h10":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H03.h10/guard","root":"/cells/H03.h10/guard","physical":"/cells/H03.h10/guard","logical_field":"attr10","category":"G"},"graph":"/cells/H03.h10","event":null,"graph_line":745,"pair_line":771,"pair_key":"H03.h10"},"h11":{"type":"bool","state":"V","value":true,"first":null,"graph":"/cells/H03.h11","event":"A:H03.h11","graph_line":746,"pair_line":772,"pair_key":"H03.h11"}}` |
| A | H04 | 11/1/1/0/9/10/1 | L776–786 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[0,0],"first":null,"graph":"/cells/H04.h1","event":"A:H04.h1","graph_line":747,"pair_line":776,"pair_key":"H04.h1"},"h2":{"type":"tuple<u64,u64>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/H04/v","root":"/named_inputs/H04/v","physical":"z+[0x08,0x10)","logical_field":"v","category":"D"},"graph":"/cells/H04.h2","event":null,"graph_line":748,"pair_line":777,"pair_key":"H04.h2"},"h3":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h3/guard","root":"/cells/H04.h3/guard","physical":"/cells/H04.h3/guard","logical_field":"attr3","category":"G"},"graph":"/cells/H04.h3","event":null,"graph_line":749,"pair_line":778,"pair_key":"H04.h3"},"h4":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h4/guard","root":"/cells/H04.h4/guard","physical":"/cells/H04.h4/guard","logical_field":"attr4","category":"G"},"graph":"/cells/H04.h4","event":null,"graph_line":750,"pair_line":779,"pair_key":"H04.h4"},"h5":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h5/guard","root":"/cells/H04.h5/guard","physical":"/cells/H04.h5/guard","logical_field":"attr5","category":"G"},"graph":"/cells/H04.h5","event":null,"graph_line":751,"pair_line":780,"pair_key":"H04.h5"},"h6":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h6/guard","root":"/cells/H04.h6/guard","physical":"/cells/H04.h6/guard","logical_field":"attr6","category":"G"},"graph":"/cells/H04.h6","event":null,"graph_line":752,"pair_line":781,"pair_key":"H04.h6"},"h7":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h7/guard","root":"/cells/H04.h7/guard","physical":"/cells/H04.h7/guard","logical_field":"attr7","category":"G"},"graph":"/cells/H04.h7","event":null,"graph_line":753,"pair_line":782,"pair_key":"H04.h7"},"h8":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h8/guard","root":"/cells/H04.h8/guard","physical":"/cells/H04.h8/guard","logical_field":"attr8","category":"G"},"graph":"/cells/H04.h8","event":null,"graph_line":754,"pair_line":783,"pair_key":"H04.h8"},"h9":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h9/guard","root":"/cells/H04.h9/guard","physical":"/cells/H04.h9/guard","logical_field":"attr9","category":"G"},"graph":"/cells/H04.h9","event":null,"graph_line":755,"pair_line":784,"pair_key":"H04.h9"},"h10":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h10/guard","root":"/cells/H04.h10/guard","physical":"/cells/H04.h10/guard","logical_field":"attr10","category":"G"},"graph":"/cells/H04.h10","event":null,"graph_line":756,"pair_line":785,"pair_key":"H04.h10"},"h11":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H04.h11/guard","root":"/cells/H04.h11/guard","physical":"/cells/H04.h11/guard","logical_field":"attr11","category":"G"},"graph":"/cells/H04.h11","event":null,"graph_line":757,"pair_line":786,"pair_key":"H04.h11"}}` |
| A | H05 | 11/1/1/9/0/10/1 | L790–800 | `{"h1":{"type":"tuple<u64,u64>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/H05/u","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h1","event":null,"graph_line":758,"pair_line":790,"pair_key":"H05.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[0,0],"first":null,"graph":"/cells/H05.h2","event":"A:H05.h2","graph_line":759,"pair_line":791,"pair_key":"H05.h2"},"h3":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h3","event":null,"graph_line":760,"pair_line":792,"pair_key":"H05.h3"},"h4":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h4","event":null,"graph_line":761,"pair_line":793,"pair_key":"H05.h4"},"h5":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h5","event":null,"graph_line":762,"pair_line":794,"pair_key":"H05.h5"},"h6":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h6","event":null,"graph_line":763,"pair_line":795,"pair_key":"H05.h6"},"h7":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h7","event":null,"graph_line":764,"pair_line":796,"pair_key":"H05.h7"},"h8":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h8","event":null,"graph_line":765,"pair_line":797,"pair_key":"H05.h8"},"h9":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h9","event":null,"graph_line":766,"pair_line":798,"pair_key":"H05.h9"},"h10":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h10","event":null,"graph_line":767,"pair_line":799,"pair_key":"H05.h10"},"h11":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H05.h1","root":"/named_inputs/H05/u","physical":"z+[0x38,0x40)","logical_field":"u","category":"D"},"graph":"/cells/H05.h11","event":null,"graph_line":768,"pair_line":800,"pair_key":"H05.h11"}}` |
| A | H06 | 11/1/1/2/7/10/1 | L804–814 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[68,0],"first":null,"graph":"/cells/H06.h1","event":"A:H06.h1","graph_line":769,"pair_line":804,"pair_key":"H06.h1"},"h2":{"type":"tuple<u64,u64>","state":"D","value":null,"first":{"state":"D","instant":"/named_inputs/H06/v","root":"/named_inputs/H06/v","physical":"z+[0x08,0x10)","logical_field":"v","category":"D"},"graph":"/cells/H06.h2","event":null,"graph_line":770,"pair_line":805,"pair_key":"H06.h2"},"h3":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H06.h2","root":"/named_inputs/H06/v","physical":"z+[0x08,0x10)","logical_field":"v","category":"D"},"graph":"/cells/H06.h3","event":null,"graph_line":771,"pair_line":806,"pair_key":"H06.h3"},"h4":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H06.h4/guard","root":"/cells/H06.h4/guard","physical":"/cells/H06.h4/guard","logical_field":"attr4","category":"G"},"graph":"/cells/H06.h4","event":null,"graph_line":772,"pair_line":807,"pair_key":"H06.h4"},"h5":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H06.h5/guard","root":"/cells/H06.h5/guard","physical":"/cells/H06.h5/guard","logical_field":"attr5","category":"G"},"graph":"/cells/H06.h5","event":null,"graph_line":773,"pair_line":808,"pair_key":"H06.h5"},"h6":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"/cells/H06.h2","root":"/named_inputs/H06/v","physical":"z+[0x08,0x10)","logical_field":"v","category":"D"},"graph":"/cells/H06.h6","event":null,"graph_line":774,"pair_line":809,"pair_key":"H06.h6"},"h7":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H06.h7/guard","root":"/cells/H06.h7/guard","physical":"/cells/H06.h7/guard","logical_field":"attr7","category":"G"},"graph":"/cells/H06.h7","event":null,"graph_line":775,"pair_line":810,"pair_key":"H06.h7"},"h8":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H06.h8/guard","root":"/cells/H06.h8/guard","physical":"/cells/H06.h8/guard","logical_field":"attr8","category":"G"},"graph":"/cells/H06.h8","event":null,"graph_line":776,"pair_line":811,"pair_key":"H06.h8"},"h9":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H06.h9/guard","root":"/cells/H06.h9/guard","physical":"/cells/H06.h9/guard","logical_field":"attr9","category":"G"},"graph":"/cells/H06.h9","event":null,"graph_line":777,"pair_line":812,"pair_key":"H06.h9"},"h10":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H06.h10/guard","root":"/cells/H06.h10/guard","physical":"/cells/H06.h10/guard","logical_field":"attr10","category":"G"},"graph":"/cells/H06.h10","event":null,"graph_line":778,"pair_line":813,"pair_key":"H06.h10"},"h11":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"/cells/H06.h11/guard","root":"/cells/H06.h11/guard","physical":"/cells/H06.h11/guard","logical_field":"attr11","category":"G"},"graph":"/cells/H06.h11","event":null,"graph_line":779,"pair_line":814,"pair_key":"H06.h11"}}` |

### B · 独立字节

| 路 | 案 | 格/有/D/P/G/空/事件 | E.PAIR | 顺序格数据 |
| --- | --- | --- | --- | --- |
| B | M01 | 10/10/0/0/0/0/10 | L590–599 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2047,2047,false,0],"first":null,"graph":"M01_m1","event":"B:M01.m1","graph_line":1198,"pair_line":590,"pair_key":"M01.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1539,1539,false,0],"first":null,"graph":"M01_m2","event":"B:M01.m2","graph_line":1203,"pair_line":591,"pair_key":"M01.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[1539,508,0],"first":null,"graph":"M01_m3","event":"B:M01.m3","graph_line":1208,"pair_line":592,"pair_key":"M01.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"M01_m4","event":"B:M01.m4","graph_line":1211,"pair_line":593,"pair_key":"M01.m4"},"m5":{"type":"tuple<u16,bool>","state":"V","value":[32768,true],"first":null,"graph":"M01_m5","event":"B:M01.m5","graph_line":1216,"pair_line":594,"pair_key":"M01.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"V","value":[1440,2,6,4,0],"first":null,"graph":"M01_m6","event":"B:M01.m6","graph_line":1220,"pair_line":595,"pair_key":"M01.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"M01_m7","event":"B:M01.m7","graph_line":1224,"pair_line":596,"pair_key":"M01.m7"},"m8":{"type":"u64","state":"V","value":4660,"first":null,"graph":"M01_m8","event":"B:M01.m8","graph_line":1229,"pair_line":597,"pair_key":"M01.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[16,8192],"first":null,"graph":"M01_m9","event":"B:M01.m9","graph_line":1239,"pair_line":598,"pair_key":"M01.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"V","value":[4660,16,8192],"first":null,"graph":"M01_m10","event":"B:M01.m10","graph_line":1249,"pair_line":599,"pair_key":"M01.m10"}}` |
| B | M02 | 10/7/0/1/2/3/7 | L603–612 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[512,512,false,0],"first":null,"graph":"M02_m1","event":"B:M02.m1","graph_line":1252,"pair_line":603,"pair_key":"M02.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1025,1025,false,0],"first":null,"graph":"M02_m2","event":"B:M02.m2","graph_line":1257,"pair_line":604,"pair_key":"M02.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[0,512,1025],"first":null,"graph":"M02_m3","event":"B:M02.m3","graph_line":1262,"pair_line":605,"pair_key":"M02.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[8192,"FORCE_SYNC",4096],"first":null,"graph":"M02_m4","event":"B:M02.m4","graph_line":1265,"pair_line":606,"pair_key":"M02.m4"},"m5":{"type":"tuple<u16,bool>","state":"V","value":[16384,false],"first":null,"graph":"M02_m5","event":"B:M02.m5","graph_line":1270,"pair_line":607,"pair_key":"M02.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"G","value":null,"first":{"state":"G","instant":"M02_m6.guard","root":"M02_m6.guard","physical":"M02_m6.guard","logical_field":"MODE","category":"G"},"graph":"M02_m6","event":null,"graph_line":1274,"pair_line":608,"pair_key":"M02.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"M02_m7","event":"B:M02.m7","graph_line":1276,"pair_line":609,"pair_key":"M02.m7"},"m8":{"type":"u64","state":"G","value":null,"first":{"state":"G","instant":"M02_m8.guard","root":"M02_m8.guard","physical":"M02_m8.guard","logical_field":"SIZE","category":"G"},"graph":"M02_m8","event":null,"graph_line":1281,"pair_line":610,"pair_key":"M02.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[0,0],"first":null,"graph":"M02_m9","event":"B:M02.m9","graph_line":1283,"pair_line":611,"pair_key":"M02.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"M02_m8","root":"M02_m8.guard","physical":"M02_m8.guard","logical_field":"SIZE","category":"G"},"graph":"M02_m10","event":null,"graph_line":1293,"pair_line":612,"pair_key":"M02.m10"}}` |
| B | M03 | 10/7/0/1/2/3/7 | L616–625 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[0,0,false,0],"first":null,"graph":"M03_m1","event":"B:M03.m1","graph_line":1295,"pair_line":616,"pair_key":"M03.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[514,514,false,0],"first":null,"graph":"M03_m2","event":"B:M03.m2","graph_line":1300,"pair_line":617,"pair_key":"M03.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[0,0,514],"first":null,"graph":"M03_m3","event":"B:M03.m3","graph_line":1305,"pair_line":618,"pair_key":"M03.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[16384,"DONT_SYNC",0],"first":null,"graph":"M03_m4","event":"B:M03.m4","graph_line":1308,"pair_line":619,"pair_key":"M03.m4"},"m5":{"type":"tuple<u16,bool>","state":"G","value":null,"first":{"state":"G","instant":"M03_m5.guard","root":"M03_m5.guard","physical":"M03_m5.guard","logical_field":"TYPE","category":"G"},"graph":"M03_m5","event":null,"graph_line":1313,"pair_line":620,"pair_key":"M03.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"V","value":[0,0,0,0,0],"first":null,"graph":"M03_m6","event":"B:M03.m6","graph_line":1315,"pair_line":621,"pair_key":"M03.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"M03_m7","event":"B:M03.m7","graph_line":1319,"pair_line":622,"pair_key":"M03.m7"},"m8":{"type":"u64","state":"V","value":0,"first":null,"graph":"M03_m8","event":"B:M03.m8","graph_line":1324,"pair_line":623,"pair_key":"M03.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"G","value":null,"first":{"state":"G","instant":"M03_m9.guard","root":"M03_m9.guard","physical":"M03_m9.guard","logical_field":"BLOCKS","category":"G"},"graph":"M03_m9","event":null,"graph_line":1334,"pair_line":624,"pair_key":"M03.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"M03_m9","root":"M03_m9.guard","physical":"M03_m9.guard","logical_field":"BLOCKS","category":"G"},"graph":"M03_m10","event":null,"graph_line":1336,"pair_line":625,"pair_key":"M03.m10"}}` |
| B | M04 | 10/10/0/0/0/0/10 | L629–638 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2147495935,4095,true,8192],"first":null,"graph":"M04_m1","event":"B:M04.m1","graph_line":1339,"pair_line":629,"pair_key":"M04.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[5635,5635,false,0],"first":null,"graph":"M04_m2","event":"B:M04.m2","graph_line":1344,"pair_line":630,"pair_key":"M04.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[1539,2556,4096],"first":null,"graph":"M04_m3","event":"B:M04.m3","graph_line":1349,"pair_line":631,"pair_key":"M04.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[24576,"RAW",0],"first":null,"graph":"M04_m4","event":"B:M04.m4","graph_line":1352,"pair_line":632,"pair_key":"M04.m4"},"m5":{"type":"tuple<u16,bool>","state":"V","value":[32768,true],"first":null,"graph":"M04_m5","event":"B:M04.m5","graph_line":1357,"pair_line":633,"pair_key":"M04.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"V","value":[1440,2,6,4,0],"first":null,"graph":"M04_m6","event":"B:M04.m6","graph_line":1361,"pair_line":634,"pair_key":"M04.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"M04_m7","event":"B:M04.m7","graph_line":1365,"pair_line":635,"pair_key":"M04.m7"},"m8":{"type":"u64","state":"V","value":4294967299,"first":null,"graph":"M04_m8","event":"B:M04.m8","graph_line":1370,"pair_line":636,"pair_key":"M04.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[8388609,4294967808],"first":null,"graph":"M04_m9","event":"B:M04.m9","graph_line":1380,"pair_line":637,"pair_key":"M04.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"V","value":[4294967299,8388609,4294967808],"first":null,"graph":"M04_m10","event":"B:M04.m10","graph_line":1390,"pair_line":638,"pair_key":"M04.m10"}}` |
| B | M05 | 10/6/3/1/0/4/6 | L642–651 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"D","value":null,"first":{"state":"D","instant":"M05_q_02","root":"M05_q_02","physical":"q+02","logical_field":"q","category":"D"},"graph":"M05_m1","event":null,"graph_line":1393,"pair_line":642,"pair_key":"M05.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1539,1539,false,0],"first":null,"graph":"M05_m2","event":"B:M05.m2","graph_line":1397,"pair_line":643,"pair_key":"M05.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"P","value":null,"first":{"state":"P","instant":"M05_m1","root":"M05_q_02","physical":"q+02","logical_field":"q","category":"D"},"graph":"M05_m3","event":null,"graph_line":1402,"pair_line":644,"pair_key":"M05.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"M05_m4","event":"B:M05.m4","graph_line":1404,"pair_line":645,"pair_key":"M05.m4"},"m5":{"type":"tuple<u16,bool>","state":"D","value":null,"first":{"state":"D","instant":"M05_z_1C","root":"M05_z_1C","physical":"z+1C","logical_field":"w","category":"D"},"graph":"M05_m5","event":null,"graph_line":1409,"pair_line":646,"pair_key":"M05.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"D","value":null,"first":{"state":"D","instant":"M05_z_1C","root":"M05_z_1C","physical":"z+1C","logical_field":"w","category":"D"},"graph":"M05_m6","event":null,"graph_line":1412,"pair_line":647,"pair_key":"M05.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"M05_m7","event":"B:M05.m7","graph_line":1415,"pair_line":648,"pair_key":"M05.m7"},"m8":{"type":"u64","state":"V","value":4660,"first":null,"graph":"M05_m8","event":"B:M05.m8","graph_line":1420,"pair_line":649,"pair_key":"M05.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[16,8192],"first":null,"graph":"M05_m9","event":"B:M05.m9","graph_line":1430,"pair_line":650,"pair_key":"M05.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"V","value":[4660,16,8192],"first":null,"graph":"M05_m10","event":"B:M05.m10","graph_line":1440,"pair_line":651,"pair_key":"M05.m10"}}` |
| B | M06 | 10/2/2/6/0/8/2 | L655–664 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2047,2047,false,0],"first":null,"graph":"M06_m1","event":"B:M06.m1","graph_line":1443,"pair_line":655,"pair_key":"M06.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"D","value":null,"first":{"state":"D","instant":"M06_z_00","root":"M06_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"M06_m2","event":null,"graph_line":1448,"pair_line":656,"pair_key":"M06.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"P","value":null,"first":{"state":"P","instant":"M06_m2","root":"M06_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"M06_m3","event":null,"graph_line":1450,"pair_line":657,"pair_key":"M06.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"D","value":null,"first":{"state":"D","instant":"M06_f_00","root":"M06_f_00","physical":"f+00","logical_field":"f","category":"D"},"graph":"M06_m4","event":null,"graph_line":1453,"pair_line":658,"pair_key":"M06.m4"},"m5":{"type":"tuple<u16,bool>","state":"P","value":null,"first":{"state":"P","instant":"M06_m2","root":"M06_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"M06_m5","event":null,"graph_line":1455,"pair_line":659,"pair_key":"M06.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"P","value":null,"first":{"state":"P","instant":"M06_m2","root":"M06_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"M06_m6","event":null,"graph_line":1457,"pair_line":660,"pair_key":"M06.m6"},"m7":{"type":"u32","state":"V","value":4096,"first":null,"graph":"M06_m7","event":"B:M06.m7","graph_line":1459,"pair_line":661,"pair_key":"M06.m7"},"m8":{"type":"u64","state":"P","value":null,"first":{"state":"P","instant":"M06_m2","root":"M06_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"M06_m8","event":null,"graph_line":1464,"pair_line":662,"pair_key":"M06.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"M06_m2","root":"M06_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"M06_m9","event":null,"graph_line":1466,"pair_line":663,"pair_key":"M06.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"M06_m8","root":"M06_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"M06_m10","event":null,"graph_line":1468,"pair_line":664,"pair_key":"M06.m10"}}` |
| B | M07 | 10/5/0/1/4/5/5 | L668–677 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[4095,4095,false,0],"first":null,"graph":"M07_m1","event":"B:M07.m1","graph_line":1470,"pair_line":668,"pair_key":"M07.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[0,0,false,0],"first":null,"graph":"M07_m2","event":"B:M07.m2","graph_line":1475,"pair_line":669,"pair_key":"M07.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[0,4095,0],"first":null,"graph":"M07_m3","event":"B:M07.m3","graph_line":1480,"pair_line":670,"pair_key":"M07.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"M07_m4","event":"B:M07.m4","graph_line":1483,"pair_line":671,"pair_key":"M07.m4"},"m5":{"type":"tuple<u16,bool>","state":"G","value":null,"first":{"state":"G","instant":"M07_m5.guard","root":"M07_m5.guard","physical":"M07_m5.guard","logical_field":"TYPE","category":"G"},"graph":"M07_m5","event":null,"graph_line":1488,"pair_line":672,"pair_key":"M07.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"G","value":null,"first":{"state":"G","instant":"M07_m6.guard","root":"M07_m6.guard","physical":"M07_m6.guard","logical_field":"MODE","category":"G"},"graph":"M07_m6","event":null,"graph_line":1490,"pair_line":673,"pair_key":"M07.m6"},"m7":{"type":"u32","state":"V","value":0,"first":null,"graph":"M07_m7","event":"B:M07.m7","graph_line":1492,"pair_line":674,"pair_key":"M07.m7"},"m8":{"type":"u64","state":"G","value":null,"first":{"state":"G","instant":"M07_m8.guard","root":"M07_m8.guard","physical":"M07_m8.guard","logical_field":"SIZE","category":"G"},"graph":"M07_m8","event":null,"graph_line":1497,"pair_line":675,"pair_key":"M07.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"G","value":null,"first":{"state":"G","instant":"M07_m9.guard","root":"M07_m9.guard","physical":"M07_m9.guard","logical_field":"BLOCKS","category":"G"},"graph":"M07_m9","event":null,"graph_line":1499,"pair_line":676,"pair_key":"M07.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"M07_m8","root":"M07_m8.guard","physical":"M07_m8.guard","logical_field":"SIZE","category":"G"},"graph":"M07_m10","event":null,"graph_line":1501,"pair_line":677,"pair_key":"M07.m10"}}` |
| B | M08 | 10/5/2/1/2/5/5 | L681–690 | `{"m1":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[2047,2047,false,0],"first":null,"graph":"M08_m1","event":"B:M08.m1","graph_line":1503,"pair_line":681,"pair_key":"M08.m1"},"m2":{"type":"tuple<u32,u32,bool,u32>","state":"V","value":[1536,1536,false,0],"first":null,"graph":"M08_m2","event":"B:M08.m2","graph_line":1508,"pair_line":682,"pair_key":"M08.m2"},"m3":{"type":"tuple<u32,u32,u32>","state":"V","value":[1536,511,0],"first":null,"graph":"M08_m3","event":"B:M08.m3","graph_line":1513,"pair_line":683,"pair_key":"M08.m3"},"m4":{"type":"tuple<u32,statx_sync_class,u32>","state":"V","value":[0,"AS_STAT",0],"first":null,"graph":"M08_m4","event":"B:M08.m4","graph_line":1516,"pair_line":684,"pair_key":"M08.m4"},"m5":{"type":"tuple<u16,bool>","state":"G","value":null,"first":{"state":"G","instant":"M08_m5.guard","root":"M08_m5.guard","physical":"M08_m5.guard","logical_field":"TYPE","category":"G"},"graph":"M08_m5","event":null,"graph_line":1521,"pair_line":685,"pair_key":"M08.m5"},"m6":{"type":"tuple<u16,u8,u8,u8,u8>","state":"G","value":null,"first":{"state":"G","instant":"M08_m6.guard","root":"M08_m6.guard","physical":"M08_m6.guard","logical_field":"MODE","category":"G"},"graph":"M08_m6","event":null,"graph_line":1523,"pair_line":686,"pair_key":"M08.m6"},"m7":{"type":"u32","state":"D","value":null,"first":{"state":"D","instant":"M08_z_04","root":"M08_z_04","physical":"z+04","logical_field":"i","category":"D"},"graph":"M08_m7","event":null,"graph_line":1525,"pair_line":687,"pair_key":"M08.m7"},"m8":{"type":"u64","state":"D","value":null,"first":{"state":"D","instant":"M08_z_2F","root":"M08_z_2F","physical":"z+2F","logical_field":"s","category":"D"},"graph":"M08_m8","event":null,"graph_line":1527,"pair_line":688,"pair_key":"M08.m8"},"m9":{"type":"tuple<u64,nonnegative_integer>","state":"V","value":[9223372036854775809,4722366482869645214208],"first":null,"graph":"M08_m9","event":"B:M08.m9","graph_line":1537,"pair_line":689,"pair_key":"M08.m9"},"m10":{"type":"tuple<u64,u64,nonnegative_integer>","state":"P","value":null,"first":{"state":"P","instant":"M08_m8","root":"M08_z_2F","physical":"z+2F","logical_field":"s","category":"D"},"graph":"M08_m10","event":null,"graph_line":1547,"pair_line":690,"pair_key":"M08.m10"}}` |
| B | T01 | 5/5/0/0/0/0/5 | L694–698 | `{"t1":{"type":"u32","state":"V","value":2272,"first":null,"graph":"T01_t1","event":"B:T01.t1","graph_line":1549,"pair_line":694,"pair_key":"T01.t1"},"t2":{"type":"tuple<s64,u32>","state":"V","value":[-1,999999999],"first":null,"graph":"T01_t2","event":"B:T01.t2","graph_line":1554,"pair_line":695,"pair_key":"T01.t2"},"t3":{"type":"tuple<s64,u32>","state":"V","value":[0,0],"first":null,"graph":"T01_t3","event":"B:T01.t3","graph_line":1568,"pair_line":696,"pair_key":"T01.t3"},"t4":{"type":"tuple<s64,u32>","state":"V","value":[1,42],"first":null,"graph":"T01_t4","event":"B:T01.t4","graph_line":1582,"pair_line":697,"pair_key":"T01.t4"},"t5":{"type":"tuple<s64,u32>","state":"V","value":[4294967298,1],"first":null,"graph":"T01_t5","event":"B:T01.t5","graph_line":1596,"pair_line":698,"pair_key":"T01.t5"}}` |
| B | T02 | 5/2/0/0/3/3/2 | L702–706 | `{"t1":{"type":"u32","state":"V","value":64,"first":null,"graph":"T02_t1","event":"B:T02.t1","graph_line":1610,"pair_line":702,"pair_key":"T02.t1"},"t2":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"T02_t2.guard","root":"T02_t2.guard","physical":"T02_t2.guard","logical_field":"atime","category":"G"},"graph":"T02_t2","event":null,"graph_line":1615,"pair_line":703,"pair_key":"T02.t2"},"t3":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"T02_t3.guard","root":"T02_t3.guard","physical":"T02_t3.guard","logical_field":"btime","category":"G"},"graph":"T02_t3","event":null,"graph_line":1617,"pair_line":704,"pair_key":"T02.t3"},"t4":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"T02_t4.guard","root":"T02_t4.guard","physical":"T02_t4.guard","logical_field":"ctime","category":"G"},"graph":"T02_t4","event":null,"graph_line":1619,"pair_line":705,"pair_key":"T02.t4"},"t5":{"type":"tuple<s64,u32>","state":"V","value":[4294967298,1],"first":null,"graph":"T02_t5","event":"B:T02.t5","graph_line":1621,"pair_line":706,"pair_key":"T02.t5"}}` |
| B | T03 | 5/1/2/0/2/4/1 | L710–714 | `{"t1":{"type":"u32","state":"V","value":2080,"first":null,"graph":"T03_t1","event":"B:T03.t1","graph_line":1635,"pair_line":710,"pair_key":"T03.t1"},"t2":{"type":"tuple<s64,u32>","state":"D","value":null,"first":{"state":"D","instant":"T03_z_4A","root":"T03_z_4A","physical":"z+4A","logical_field":"atime.tv_nsec","category":"D"},"graph":"T03_t2","event":null,"graph_line":1640,"pair_line":711,"pair_key":"T03.t2"},"t3":{"type":"tuple<s64,u32>","state":"D","value":null,"first":{"state":"D","instant":"T03_z_50","root":"T03_z_50","physical":"z+50","logical_field":"btime.tv_sec","category":"D"},"graph":"T03_t3","event":null,"graph_line":1653,"pair_line":712,"pair_key":"T03.t3"},"t4":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"T03_t4.guard","root":"T03_t4.guard","physical":"T03_t4.guard","logical_field":"ctime","category":"G"},"graph":"T03_t4","event":null,"graph_line":1656,"pair_line":713,"pair_key":"T03.t4"},"t5":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"T03_t5.guard","root":"T03_t5.guard","physical":"T03_t5.guard","logical_field":"mtime","category":"G"},"graph":"T03_t5","event":null,"graph_line":1658,"pair_line":714,"pair_key":"T03.t5"}}` |
| B | T04 | 5/0/1/4/0/5/0 | L718–722 | `{"t1":{"type":"u32","state":"D","value":null,"first":{"state":"D","instant":"T04_z_00","root":"T04_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"T04_t1","event":null,"graph_line":1660,"pair_line":718,"pair_key":"T04.t1"},"t2":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"T04_t1","root":"T04_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"T04_t2","event":null,"graph_line":1662,"pair_line":719,"pair_key":"T04.t2"},"t3":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"T04_t1","root":"T04_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"T04_t3","event":null,"graph_line":1664,"pair_line":720,"pair_key":"T04.t3"},"t4":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"T04_t1","root":"T04_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"T04_t4","event":null,"graph_line":1666,"pair_line":721,"pair_key":"T04.t4"},"t5":{"type":"tuple<s64,u32>","state":"P","value":null,"first":{"state":"P","instant":"T04_t1","root":"T04_z_00","physical":"z+00","logical_field":"r","category":"D"},"graph":"T04_t5","event":null,"graph_line":1668,"pair_line":722,"pair_key":"T04.t5"}}` |
| B | T05 | 5/4/0/0/1/1/4 | L726–730 | `{"t1":{"type":"u32","state":"V","value":2047,"first":null,"graph":"T05_t1","event":"B:T05.t1","graph_line":1670,"pair_line":726,"pair_key":"T05.t1"},"t2":{"type":"tuple<s64,u32>","state":"V","value":[-1,999999999],"first":null,"graph":"T05_t2","event":"B:T05.t2","graph_line":1675,"pair_line":727,"pair_key":"T05.t2"},"t3":{"type":"tuple<s64,u32>","state":"G","value":null,"first":{"state":"G","instant":"T05_t3.guard","root":"T05_t3.guard","physical":"T05_t3.guard","logical_field":"btime","category":"G"},"graph":"T05_t3","event":null,"graph_line":1689,"pair_line":728,"pair_key":"T05.t3"},"t4":{"type":"tuple<s64,u32>","state":"V","value":[0,0],"first":null,"graph":"T05_t4","event":"B:T05.t4","graph_line":1691,"pair_line":729,"pair_key":"T05.t4"},"t5":{"type":"tuple<s64,u32>","state":"V","value":[4294967298,1],"first":null,"graph":"T05_t5","event":"B:T05.t5","graph_line":1705,"pair_line":730,"pair_key":"T05.t5"}}` |
| B | H01 | 11/11/0/0/0/0/11 | L734–744 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[3160180,0],"first":null,"graph":"H01_h1","event":"B:H01.h1","graph_line":1719,"pair_line":734,"pair_key":"H01.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[2107428,0],"first":null,"graph":"H01_h2","event":"B:H01.h2","graph_line":1728,"pair_line":735,"pair_key":"H01.h2"},"h3":{"type":"bool","state":"V","value":true,"first":null,"graph":"H01_h3","event":"B:H01.h3","graph_line":1737,"pair_line":736,"pair_key":"H01.h3"},"h4":{"type":"bool","state":"V","value":false,"first":null,"graph":"H01_h4","event":"B:H01.h4","graph_line":1740,"pair_line":737,"pair_key":"H01.h4"},"h5":{"type":"bool","state":"V","value":true,"first":null,"graph":"H01_h5","event":"B:H01.h5","graph_line":1743,"pair_line":738,"pair_key":"H01.h5"},"h6":{"type":"bool","state":"V","value":false,"first":null,"graph":"H01_h6","event":"B:H01.h6","graph_line":1746,"pair_line":739,"pair_key":"H01.h6"},"h7":{"type":"bool","state":"V","value":true,"first":null,"graph":"H01_h7","event":"B:H01.h7","graph_line":1749,"pair_line":740,"pair_key":"H01.h7"},"h8":{"type":"bool","state":"V","value":false,"first":null,"graph":"H01_h8","event":"B:H01.h8","graph_line":1752,"pair_line":741,"pair_key":"H01.h8"},"h9":{"type":"bool","state":"V","value":true,"first":null,"graph":"H01_h9","event":"B:H01.h9","graph_line":1755,"pair_line":742,"pair_key":"H01.h9"},"h10":{"type":"bool","state":"V","value":false,"first":null,"graph":"H01_h10","event":"B:H01.h10","graph_line":1758,"pair_line":743,"pair_key":"H01.h10"},"h11":{"type":"bool","state":"V","value":true,"first":null,"graph":"H01_h11","event":"B:H01.h11","graph_line":1761,"pair_line":744,"pair_key":"H01.h11"}}` |
| B | H02 | 11/11/0/0/0/0/11 | L748–758 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[4298127476,4294967296],"first":null,"graph":"H02_h1","event":"B:H02.h1","graph_line":1764,"pair_line":748,"pair_key":"H02.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[8590987344,8589934592],"first":null,"graph":"H02_h2","event":"B:H02.h2","graph_line":1773,"pair_line":749,"pair_key":"H02.h2"},"h3":{"type":"bool","state":"V","value":false,"first":null,"graph":"H02_h3","event":"B:H02.h3","graph_line":1782,"pair_line":750,"pair_key":"H02.h3"},"h4":{"type":"bool","state":"V","value":true,"first":null,"graph":"H02_h4","event":"B:H02.h4","graph_line":1785,"pair_line":751,"pair_key":"H02.h4"},"h5":{"type":"bool","state":"V","value":false,"first":null,"graph":"H02_h5","event":"B:H02.h5","graph_line":1788,"pair_line":752,"pair_key":"H02.h5"},"h6":{"type":"bool","state":"V","value":true,"first":null,"graph":"H02_h6","event":"B:H02.h6","graph_line":1791,"pair_line":753,"pair_key":"H02.h6"},"h7":{"type":"bool","state":"V","value":false,"first":null,"graph":"H02_h7","event":"B:H02.h7","graph_line":1794,"pair_line":754,"pair_key":"H02.h7"},"h8":{"type":"bool","state":"V","value":true,"first":null,"graph":"H02_h8","event":"B:H02.h8","graph_line":1797,"pair_line":755,"pair_key":"H02.h8"},"h9":{"type":"bool","state":"V","value":false,"first":null,"graph":"H02_h9","event":"B:H02.h9","graph_line":1800,"pair_line":756,"pair_key":"H02.h9"},"h10":{"type":"bool","state":"V","value":true,"first":null,"graph":"H02_h10","event":"B:H02.h10","graph_line":1803,"pair_line":757,"pair_key":"H02.h10"},"h11":{"type":"bool","state":"V","value":false,"first":null,"graph":"H02_h11","event":"B:H02.h11","graph_line":1806,"pair_line":758,"pair_key":"H02.h11"}}` |
| B | H03 | 11/4/0/0/7/7/4 | L762–772 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[2097168,0],"first":null,"graph":"H03_h1","event":"B:H03.h1","graph_line":1809,"pair_line":762,"pair_key":"H03.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[3145732,0],"first":null,"graph":"H03_h2","event":"B:H03.h2","graph_line":1818,"pair_line":763,"pair_key":"H03.h2"},"h3":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H03_h3.guard","root":"H03_h3.guard","physical":"H03_h3.guard","logical_field":"attr3","category":"G"},"graph":"H03_h3","event":null,"graph_line":1827,"pair_line":764,"pair_key":"H03.h3"},"h4":{"type":"bool","state":"V","value":false,"first":null,"graph":"H03_h4","event":"B:H03.h4","graph_line":1829,"pair_line":765,"pair_key":"H03.h4"},"h5":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H03_h5.guard","root":"H03_h5.guard","physical":"H03_h5.guard","logical_field":"attr5","category":"G"},"graph":"H03_h5","event":null,"graph_line":1832,"pair_line":766,"pair_key":"H03.h5"},"h6":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H03_h6.guard","root":"H03_h6.guard","physical":"H03_h6.guard","logical_field":"attr6","category":"G"},"graph":"H03_h6","event":null,"graph_line":1834,"pair_line":767,"pair_key":"H03.h6"},"h7":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H03_h7.guard","root":"H03_h7.guard","physical":"H03_h7.guard","logical_field":"attr7","category":"G"},"graph":"H03_h7","event":null,"graph_line":1836,"pair_line":768,"pair_key":"H03.h7"},"h8":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H03_h8.guard","root":"H03_h8.guard","physical":"H03_h8.guard","logical_field":"attr8","category":"G"},"graph":"H03_h8","event":null,"graph_line":1838,"pair_line":769,"pair_key":"H03.h8"},"h9":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H03_h9.guard","root":"H03_h9.guard","physical":"H03_h9.guard","logical_field":"attr9","category":"G"},"graph":"H03_h9","event":null,"graph_line":1840,"pair_line":770,"pair_key":"H03.h9"},"h10":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H03_h10.guard","root":"H03_h10.guard","physical":"H03_h10.guard","logical_field":"attr10","category":"G"},"graph":"H03_h10","event":null,"graph_line":1842,"pair_line":771,"pair_key":"H03.h10"},"h11":{"type":"bool","state":"V","value":true,"first":null,"graph":"H03_h11","event":"B:H03.h11","graph_line":1844,"pair_line":772,"pair_key":"H03.h11"}}` |
| B | H04 | 11/1/1/0/9/10/1 | L776–786 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[0,0],"first":null,"graph":"H04_h1","event":"B:H04.h1","graph_line":1847,"pair_line":776,"pair_key":"H04.h1"},"h2":{"type":"tuple<u64,u64>","state":"D","value":null,"first":{"state":"D","instant":"H04_z_08","root":"H04_z_08","physical":"z+08","logical_field":"v","category":"D"},"graph":"H04_h2","event":null,"graph_line":1856,"pair_line":777,"pair_key":"H04.h2"},"h3":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h3.guard","root":"H04_h3.guard","physical":"H04_h3.guard","logical_field":"attr3","category":"G"},"graph":"H04_h3","event":null,"graph_line":1858,"pair_line":778,"pair_key":"H04.h3"},"h4":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h4.guard","root":"H04_h4.guard","physical":"H04_h4.guard","logical_field":"attr4","category":"G"},"graph":"H04_h4","event":null,"graph_line":1860,"pair_line":779,"pair_key":"H04.h4"},"h5":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h5.guard","root":"H04_h5.guard","physical":"H04_h5.guard","logical_field":"attr5","category":"G"},"graph":"H04_h5","event":null,"graph_line":1862,"pair_line":780,"pair_key":"H04.h5"},"h6":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h6.guard","root":"H04_h6.guard","physical":"H04_h6.guard","logical_field":"attr6","category":"G"},"graph":"H04_h6","event":null,"graph_line":1864,"pair_line":781,"pair_key":"H04.h6"},"h7":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h7.guard","root":"H04_h7.guard","physical":"H04_h7.guard","logical_field":"attr7","category":"G"},"graph":"H04_h7","event":null,"graph_line":1866,"pair_line":782,"pair_key":"H04.h7"},"h8":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h8.guard","root":"H04_h8.guard","physical":"H04_h8.guard","logical_field":"attr8","category":"G"},"graph":"H04_h8","event":null,"graph_line":1868,"pair_line":783,"pair_key":"H04.h8"},"h9":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h9.guard","root":"H04_h9.guard","physical":"H04_h9.guard","logical_field":"attr9","category":"G"},"graph":"H04_h9","event":null,"graph_line":1870,"pair_line":784,"pair_key":"H04.h9"},"h10":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h10.guard","root":"H04_h10.guard","physical":"H04_h10.guard","logical_field":"attr10","category":"G"},"graph":"H04_h10","event":null,"graph_line":1872,"pair_line":785,"pair_key":"H04.h10"},"h11":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H04_h11.guard","root":"H04_h11.guard","physical":"H04_h11.guard","logical_field":"attr11","category":"G"},"graph":"H04_h11","event":null,"graph_line":1874,"pair_line":786,"pair_key":"H04.h11"}}` |
| B | H05 | 11/1/1/9/0/10/1 | L790–800 | `{"h1":{"type":"tuple<u64,u64>","state":"D","value":null,"first":{"state":"D","instant":"H05_z_38","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h1","event":null,"graph_line":1876,"pair_line":790,"pair_key":"H05.h1"},"h2":{"type":"tuple<u64,u64>","state":"V","value":[0,0],"first":null,"graph":"H05_h2","event":"B:H05.h2","graph_line":1878,"pair_line":791,"pair_key":"H05.h2"},"h3":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h3","event":null,"graph_line":1887,"pair_line":792,"pair_key":"H05.h3"},"h4":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h4","event":null,"graph_line":1889,"pair_line":793,"pair_key":"H05.h4"},"h5":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h5","event":null,"graph_line":1891,"pair_line":794,"pair_key":"H05.h5"},"h6":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h6","event":null,"graph_line":1893,"pair_line":795,"pair_key":"H05.h6"},"h7":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h7","event":null,"graph_line":1895,"pair_line":796,"pair_key":"H05.h7"},"h8":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h8","event":null,"graph_line":1897,"pair_line":797,"pair_key":"H05.h8"},"h9":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h9","event":null,"graph_line":1899,"pair_line":798,"pair_key":"H05.h9"},"h10":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h10","event":null,"graph_line":1901,"pair_line":799,"pair_key":"H05.h10"},"h11":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H05_h1","root":"H05_z_38","physical":"z+38","logical_field":"u","category":"D"},"graph":"H05_h11","event":null,"graph_line":1903,"pair_line":800,"pair_key":"H05.h11"}}` |
| B | H06 | 11/1/1/2/7/10/1 | L804–814 | `{"h1":{"type":"tuple<u64,u64>","state":"V","value":[68,0],"first":null,"graph":"H06_h1","event":"B:H06.h1","graph_line":1905,"pair_line":804,"pair_key":"H06.h1"},"h2":{"type":"tuple<u64,u64>","state":"D","value":null,"first":{"state":"D","instant":"H06_z_0A","root":"H06_z_0A","physical":"z+0A","logical_field":"v","category":"D"},"graph":"H06_h2","event":null,"graph_line":1914,"pair_line":805,"pair_key":"H06.h2"},"h3":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H06_h2","root":"H06_z_0A","physical":"z+0A","logical_field":"v","category":"D"},"graph":"H06_h3","event":null,"graph_line":1918,"pair_line":806,"pair_key":"H06.h3"},"h4":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H06_h4.guard","root":"H06_h4.guard","physical":"H06_h4.guard","logical_field":"attr4","category":"G"},"graph":"H06_h4","event":null,"graph_line":1921,"pair_line":807,"pair_key":"H06.h4"},"h5":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H06_h5.guard","root":"H06_h5.guard","physical":"H06_h5.guard","logical_field":"attr5","category":"G"},"graph":"H06_h5","event":null,"graph_line":1923,"pair_line":808,"pair_key":"H06.h5"},"h6":{"type":"bool","state":"P","value":null,"first":{"state":"P","instant":"H06_h2","root":"H06_z_0A","physical":"z+0A","logical_field":"v","category":"D"},"graph":"H06_h6","event":null,"graph_line":1925,"pair_line":809,"pair_key":"H06.h6"},"h7":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H06_h7.guard","root":"H06_h7.guard","physical":"H06_h7.guard","logical_field":"attr7","category":"G"},"graph":"H06_h7","event":null,"graph_line":1928,"pair_line":810,"pair_key":"H06.h7"},"h8":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H06_h8.guard","root":"H06_h8.guard","physical":"H06_h8.guard","logical_field":"attr8","category":"G"},"graph":"H06_h8","event":null,"graph_line":1930,"pair_line":811,"pair_key":"H06.h8"},"h9":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H06_h9.guard","root":"H06_h9.guard","physical":"H06_h9.guard","logical_field":"attr9","category":"G"},"graph":"H06_h9","event":null,"graph_line":1932,"pair_line":812,"pair_key":"H06.h9"},"h10":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H06_h10.guard","root":"H06_h10.guard","physical":"H06_h10.guard","logical_field":"attr10","category":"G"},"graph":"H06_h10","event":null,"graph_line":1934,"pair_line":813,"pair_key":"H06.h10"},"h11":{"type":"bool","state":"G","value":null,"first":{"state":"G","instant":"H06_h11.guard","root":"H06_h11.guard","physical":"H06_h11.guard","logical_field":"attr11","category":"G"},"graph":"H06_h11","event":null,"graph_line":1936,"pair_line":814,"pair_key":"H06.h11"}}` |

## 独立合计

指定 M03、M04、T03、H03 每侧 36 格，22 有值、14 空、22 事件。A 实际边 241 条，B 实际边 569 条。B 的 414 次字节访问中 401 次得到字节，13 次首缺。把成功的八字节读取合成有型值与静态事件单计。

COUNTS {"A":{"summary":[171,93,13,26,39,78,93],"sample":[36,22,2,1,11,14,22],"groups":{"M":[80,52,7,11,10,28,52],"T":[25,12,3,4,6,13,12],"H":[66,29,3,11,23,37,29]},"case_counts":{"M01":[10,10,0,0,0,0,10],"M02":[10,7,0,1,2,3,7],"M03":[10,7,0,1,2,3,7],"M04":[10,10,0,0,0,0,10],"M05":[10,6,3,1,0,4,6],"M06":[10,2,2,6,0,8,2],"M07":[10,5,0,1,4,5,5],"M08":[10,5,2,1,2,5,5],"T01":[5,5,0,0,0,0,5],"T02":[5,2,0,0,3,3,2],"T03":[5,1,2,0,2,4,1],"T04":[5,0,1,4,0,5,0],"T05":[5,4,0,0,1,1,4],"H01":[11,11,0,0,0,0,11],"H02":[11,11,0,0,0,0,11],"H03":[11,4,0,0,7,7,4],"H04":[11,1,1,0,9,10,1],"H05":[11,1,1,9,0,10,1],"H06":[11,1,1,2,7,10,1]},"by_column_typed":{"M":[7,7,6,7,3,3,7,4,5,3],"T":[4,2,1,2,3],"H":[5,4,2,3,2,2,2,2,2,2,3]},"payload_entered_complete":{"m5":[4,3],"m6":[4,3],"m8":[5,4],"m9":[5,5],"time":[10,8],"h2_by_display":[22,20]},"attributes_true_false":[10,10],"visit_counts":{"obtained":202,"visited_absent":39},"byte_reads":{}},"B":{"summary":[171,93,13,26,39,78,93],"sample":[36,22,2,1,11,14,22],"groups":{"M":[80,52,7,11,10,28,52],"T":[25,12,3,4,6,13,12],"H":[66,29,3,11,23,37,29]},"case_counts":{"M01":[10,10,0,0,0,0,10],"M02":[10,7,0,1,2,3,7],"M03":[10,7,0,1,2,3,7],"M04":[10,10,0,0,0,0,10],"M05":[10,6,3,1,0,4,6],"M06":[10,2,2,6,0,8,2],"M07":[10,5,0,1,4,5,5],"M08":[10,5,2,1,2,5,5],"T01":[5,5,0,0,0,0,5],"T02":[5,2,0,0,3,3,2],"T03":[5,1,2,0,2,4,1],"T04":[5,0,1,4,0,5,0],"T05":[5,4,0,0,1,1,4],"H01":[11,11,0,0,0,0,11],"H02":[11,11,0,0,0,0,11],"H03":[11,4,0,0,7,7,4],"H04":[11,1,1,0,9,10,1],"H05":[11,1,1,9,0,10,1],"H06":[11,1,1,2,7,10,1]},"by_column_typed":{"M":[7,7,6,7,3,3,7,4,5,3],"T":[4,2,1,2,3],"H":[5,4,2,3,2,2,2,2,2,2,3]},"payload_entered_complete":{"m5":[4,3],"m6":[4,3],"m8":[5,4],"m9":[5,5],"time":[10,8],"h2_by_display":[22,20]},"attributes_true_false":[10,10],"visit_counts":{"obtained":530,"visited_absent":39},"byte_reads":{"obtained":401,"visited_absent":13}},"both":{"summary":[342,186,26,52,78,156,186],"sample":[72,44,4,2,22,28,44]}}

完整本机 P9、项目运行、活动 ABI、同一对象的真实回填与展示均待以后相应授权及原证。
