---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
record_type: raw_quotes_and_concrete_readback
evidence_class: 固定源码、已发表原字节、题给普通值和成品读回
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-47
author_task_id: 01a269ce-f2df-7c91-9468-50acad4075a6
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING
publication_exec_commit: PENDING_AT_FREEZE
author_G04: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_lead_short12: 0887d2907f15
exec_parent_short12: a920ec4d1014
status: final
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- mykernel/include/linux/fs/fat.h
- mykernel/fs/fat/namei_vfat.c
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
input_identities:
  I257:
    path: agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
    commit_short12: 0887d2907f15
    blob_short12: bac242a091f9
    sha256_short12: 9dac460c2c29
    bytes: 43920
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: R186-01、正式引文、187 正文版本和二图取数要求
    use_lines:
    - - 227
      - 236
    - - 254
      - 285
    - - 289
      - 307
  H:
    path: mykernel/include/linux/fs/fat.h
    commit_short12: a039d9803ade
    blob_short12: 2e27019fd65d
    sha256_short12: 14bde1c6a4a9
    bytes: 15739
    identity:
    - line: 235
      text: fat_checksum(const u8 *name) {
    use: 初值、十步和返回
    use_lines:
    - - 234
      - 243
  V:
    path: mykernel/fs/fat/namei_vfat.c
    commit_short12: a039d9803ade
    blob_short12: ab8f748f3b82
    sha256_short12: 6542e80090fd
    bytes: 7966
    identity:
    - line: 93
      text: static int myos_vfat_create_shortname(const char *name, int len, char *name_res)
    - line: 136
      text: static int vfat_build_slots(inode_s *dir, const unsigned char *name, int len,
    use: 短别名来源及从正常返回到短项的消费
    use_lines:
    - - 93
      - 125
    - - 136
      - 181
  M:
    path: mykernel/include/uapi/linux/msdos_fs.h
    commit_short12: a039d9803ade
    blob_short12: bab4f2fcbc97
    sha256_short12: fb6501783613
    bytes: 7817
    identity:
    - line: 55
      text: "#define MSDOS_NAME\t\t\t11\t\t\t\t/* maximum name length */"
    - line: 171
      text: typedef struct msdos_dir_entry {
    - line: 197
      text: typedef struct msdos_dir_slot {
    use: 别名常量、长短结构字段和类型
    use_lines:
    - - 55
      - 56
    - - 171
      - 175
    - - 196
      - 214
  T:
    path: mykernel/include/linux/kernel/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    blob_short12: 101d49bbd30f
    sha256_short12: e169e4f1c4f8
    bytes: 906
    identity:
    - line: 15
      text: "typedef __u8\tu8;"
    use: 可见的 u8 类型链
    use_lines:
    - - 11
      - 16
  U:
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    commit_short12: a039d9803ade
    blob_short12: 14802a5ae5f4
    sha256_short12: 99eec9bd74a3
    bytes: 874
    identity:
    - line: 21
      text: "typedef unsigned char\t__u8;"
    use: 可见的 __u8 类型链
    use_lines:
    - - 16
      - 24
  Main187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: fabccb98618e
    sha256_short12: 89134dc7deba
    bytes: 17955
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 逐案结果、槽位与合计行
    use_lines:
    - - 316
      - 322
    - - 332
      - 332
  Facts187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 9b85d338e083
    sha256_short12: 0f882f9f65e0
    bytes: 36774
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 逐案明细、合计及 YAML 节点与边
    use_lines:
    - - 195
      - 715
    - - 717
      - 728
    - - 749
      - 772
    - - 774
      - 1534
  Dot187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: cfd28cf2a2b0
    sha256_short12: a4f5272db77a
    bytes: 18659
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: DOT 节点与边的实际记录
    use_lines:
    - - 177
      - 184
    - - 185
      - 209
  Evidence186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md
    commit_short12: a920ec4d1014
    blob_short12: 6c56535d70d2
    sha256_short12: cbbc6866b5a5
    bytes: 36274
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    use: 旧消费端正文与旧头部的正确主表登记
    use_lines:
    - - 806
      - 835
    - - 817
      - 824
    - - 828
      - 828
    - - 832
      - 834
    - - 525
      - 553
    - - 611
      - 639
  Main186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
    commit_short12: a920ec4d1014
    blob_short12: 1b9eac4cf2ee
    sha256_short12: be7bb96aa731
    bytes: 28356
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    use: 旧八案、旧合计和 B08 三态的实际数据
    use_lines:
    - - 669
      - 676
    - - 682
      - 682
    - - 709
      - 711
  A186:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
    commit_short12: 0887d2907f15
    blob_short12: 2da8cfcd5815
    sha256_short12: 5d121d16803e
    bytes: 36684
    identity:
    - line: 29
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    - line: 91
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    - line: 101
      text: 'authored_by: MYOS2-LEAD-002-CODEX-REVIEW-186'
    use: 退回项原定位、独审条件及采纳
    use_lines:
    - - 78
      - 86
    - - 308
      - 312
open_questions:
- R186-01 与 R186-02 已补入规定位置，各自 OPEN，待独立审阅判闭。
- 活动翻译、位宽和实际链接产物，以及运行别名、槽内存字节和盘面观察待证。
self_check:
  verified_claims: 8
  quotes_reconfirmed: 8
  downgraded_to_inferred: 0
field_evidence:
  I257:
    source: I257
    lines: [254, 270]
  V:
    source: V
    lines: [136, 181]
  T:
    source: T
    lines: [11, 16]
  U:
    source: U
    lines: [16, 24]
  E01:
    source: H
    symbol: fat_checksum
    lines: [236, 236]
  E02:
    source: H
    symbol: fat_checksum
    lines: [237, 240]
  E03:
    source: H
    symbol: fat_checksum
    lines: [241, 242]
  E04:
    source: M
    symbol: MSDOS_NAME
    lines: [55, 55]
  E05:
    source: V
    symbol: vfat_build_slots
    lines: [159, 161]
  E06:
    source: V
    symbol: vfat_build_slots
    lines: [164, 168]
  E07:
    source: V
    symbol: vfat_build_slots
    lines: [175, 176]
  E08:
    source: V
    symbol: vfat_build_slots
    lines: [180, 181]
---

# FAT 校验与槽位的证据

## R186-01 旧证据读数

从旧证据正文 L806–835进入旧主表。下表给同一已发表提交下两件的各自版本。旧证据头部 L525–553 和 L611–639 的原登记准确，其时点照原件保留。当前作者补正为 `OPEN`，待独立审阅。

| 来源 | 仓库相对路径 | 版本 | Git Blob 短12 | SHA-256 短12 | 字节 | 原身份／物理行 | 实际取数物理行 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Evidence186 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md` | `a920ec4d1014` | `6c56535d70d2` | `cbbc6866b5a5` | 36274 | followup_id=CORE-KERNEL-BITMAP-COMPLEMENT-186 L4 | L806–L835, L817–L824, L828, L832–L834, L525–L553, L611–L639 | 旧消费端正文与旧头部的正确主表登记 |
| Main186 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md` | `a920ec4d1014` | `1b9eac4cf2ee` | `be7bb96aa731` | 28356 | followup_id=CORE-KERNEL-BITMAP-COMPLEMENT-186 L4 | L669–L676, L682, L709–L711 | 旧八案、旧合计和 B08 三态的实际数据 |

| 案 | 旧主件行 | 旧证据行 | 读/写 | 有效/整字/余位 | 末态四字 | 差异 |
| --- | --- | --- | --- | --- | --- | --- |
| B01 | 669 | 817 | 0/0 | 0/0/0 | 1111111111111111 2222222222222222 3333333333333333 4444444444444444 | 0 |
| B02 | 670 | 818 | 1/1 | 1/64/63 | 7ffffffffffffffe 2222222222222222 3333333333333333 4444444444444444 | 0 |
| B03 | 671 | 819 | 1/1 | 63/64/1 | 7ffffffffffffffe 2222222222222222 3333333333333333 4444444444444444 | 0 |
| B04 | 672 | 820 | 1/1 | 63/64/1 | 7ffffffffffffffe 2222222222222222 3333333333333333 4444444444444444 | 0 |
| B05 | 673 | 821 | 1/1 | 64/64/0 | 7ffffffffffffffe 2222222222222222 3333333333333333 4444444444444444 | 0 |
| B06 | 674 | 822 | 2/2 | 65/128/63 | 7ffffffffffffffe fedcba9876543210 3333333333333333 4444444444444444 | 0 |
| B07 | 675 | 823 | 3/3 | 129/192/63 | 7ffffffffffffffe fedcba9876543210 5555555555555555 7ffffffffffffffe | 0 |
| B08 | 676 | 824 | 4/4 | 256/256/0 | fbffffffffffffff 7ffffffffffffffe fffffffffffffffe 7fffffffffffffff | 0 |

| 旧主件行 | 旧证据行 | 案例 | 直接 | 辅助 | 循环 | 读 | 赋值 | 有效 | 整字 | 余位 | 另计清位 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 682 | 828 | 8 | 3 | 5 | 10 | 13 | 13 | 641 | 832 | 191 | 1 |

| B08 时点 | 旧主件行 | 旧证据行 | 集合大小 | 四字 | 成员位 0,57,58,64,127,128,129,254,255 | 差异 |
| --- | --- | --- | --- | --- | --- | --- |
| entry | 709 | 832 | 5 | 0400000000000000 8000000000000001 0000000000000001 8000000000000000 | 0 0 1 1 1 1 0 0 1 | 0 |
| after_complement | 710 | 833 | 251 | fbffffffffffffff 7ffffffffffffffe fffffffffffffffe 7fffffffffffffff | 1 1 0 0 0 0 1 1 0 | 0 |
| after_clear_zero | 711 | 834 | 250 | fbfffffffffffffe 7ffffffffffffffe fffffffffffffffe 7fffffffffffffff | 0 1 0 0 0 0 1 1 0 | 0 |

两件版本 2/2，八案 8/8，合计 1/1 且十列，三态 3/3 且四字和九个成员位逐行相同。差异均为 0。[旧消费处](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md#L806) [旧主表](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md#L669) [前轮判据](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md#L308)

## 187 成品取数

下列三条版本均以已冻结作者原字节绑定。发布后以作者 G04 回执将相同双摘要绑定到实发提交。物理行按 UTF-8 原文件行计。

| 来源 | 仓库相对路径 | 版本 | Git Blob 短12 | SHA-256 短12 | 字节 | 原身份／物理行 | 实际取数物理行 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Main187 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md` | `FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION` | `fabccb98618e` | `89134dc7deba` | 17955 | followup_id=CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 L4 | L316–L322, L332 | 逐案结果、槽位与合计行 |
| Facts187 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml` | `FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION` | `9b85d338e083` | `0f882f9f65e0` | 36774 | followup_id=CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 L3 | L195–L715, L717–L728, L749–L772, L774–L1534 | 逐案明细、合计及 YAML 节点与边 |
| Dot187 | `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot` | `FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION` | `cfd28cf2a2b0` | `a4f5272db77a` | 18659 | followup_id=CORE-KERNEL-FAT-ALIAS-CHECKSUM-187 L3 | L177–L184, L185–L209 | DOT 节点与边的实际记录 |

| 案 | 实际主件行 | 事实件明细行 | A/B 返回 | A/B 进位 | 长槽初始 id | 长槽终态 | 短槽下标 | 总槽 | 差异 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 316 | L195–L237 | 00/00 | 0/0 | 不适用 | 不适用 | 不适用 | 不适用 | 0 |
| C02 | 317 | L238–L280 | 2C/2C | 3/3 | 不适用 | 不适用 | 不适用 | 不适用 | 0 |
| C03 | 318 | L281–L365 | 91/91 | 0/0 | 1 | (0,41,91) | 1 | 2 | 0 |
| C04 | 319 | L366–L450 | 51/51 | 0/0 | 1 | (0,41,51) | 1 | 2 | 0 |
| C05 | 320 | L451–L535 | 29/29 | 1/1 | 1 | (0,41,29) | 1 | 2 | 0 |
| C06 | 321 | L536–L620 | F4/F4 | 3/3 | 1 | (0,41,F4) | 1 | 2 | 0 |
| C07 | 322 | L621–L715 | F4/F4 | 3/3 | 2,1 | (0,42,F4) (1,01,F4) | 2 | 3 | 0 |

| 汇总行 | 实际主件行 | 事实件明细行 | 案数 | 校验计算 | 构槽调用校验 | 读字节 | 初始化 | 递推 | A进位 | B进位 | 长槽校验写 | 短名拷贝 | 短名拷贝字节 | 槽总数 | 差异 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01–C07 合计 | 332 | L717–L728 | 7 | 7 | 5 | 77 | 7 | 70 | 10 | 10 | 6 | 5 | 55 | 11 | 0 |

| 图载体 | 节点物理行 | 边物理行 | 节点 | 边 | 重复 ID | 断端点 | 未解证据键 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| YAML | L749–L772 | L774–L1534 | 8 | 25 | 0 | 0 | 0 |
| DOT | L177–L184 | L185–L209 | 8 | 25 | 0 | 0 | 0 |

| 全量字段核对 | 匹配 | 总数 | 差异 |
| --- | --- | --- | --- |
| 节点顶层字段 | 24 | 24 | 0 |
| 边顶层字段 | 225 | 225 | 0 |
| 图边 | 25 | 25 | 0 |
| 下列两条边的两个载体摘录 | 4 | 4 | 0 |

同 ID 下端点、条件、值表达式、附加字段、嵌套值与证据键序逐项复读。下列 JSON 是从各载体解析后各自摘出的原字段。Graphviz 为 `NOT_RUN`。

### YAML `checksum.narrow.01` L793–L840

```json
{
  "id": "checksum.narrow.01",
  "source": "fs.fat.alias_update",
  "target": "fs.fat.alias_retained",
  "kind": "source_model",
  "condition": "索引 1",
  "value_expr": "((s << 7) + (s >> 1) + name[1]) mod 256",
  "evidence_keys": [
    "E02",
    "T",
    "U",
    "I257"
  ],
  "byte_index": 1,
  "cases": {
    "C01": {
      "s_entry": 0,
      "integer": 0,
      "s_out": 0,
      "low8_add_carry": 0
    },
    "C02": {
      "s_entry": 254,
      "integer": 32894,
      "s_out": 126,
      "low8_add_carry": 1
    },
    "C03": {
      "s_entry": 65,
      "integer": 8418,
      "s_out": 226,
      "low8_add_carry": 0
    },
    "C04": {
      "s_entry": 66,
      "integer": 8546,
      "s_out": 98,
      "low8_add_carry": 0
    },
    "C05": {
      "s_entry": 65,
      "integer": 8398,
      "s_out": 206,
      "low8_add_carry": 0
    },
    "C06": {
      "s_entry": 75,
      "integer": 9706,
      "s_out": 234,
      "low8_add_carry": 0
    },
    "C07": {
      "s_entry": 75,
      "integer": 9706,
      "s_out": 234,
      "low8_add_carry": 0
    }
  }
}
```

### YAML `c07.long` L1484–L1507

```json
{
  "id": "c07.long",
  "source": "fs.fat.alias_dispatch",
  "target": "fs.fat.alias_long_slots",
  "kind": "source_model",
  "condition": "C07，len=14",
  "value_expr": "ps 递增，id 初值递减，alias_checksum = cksum，首物理槽 id 加位 0x40",
  "evidence_keys": [
    "I257",
    "E05",
    "E06",
    "E07"
  ],
  "case": "C07",
  "checksum": 244,
  "writes": [
    {
      "physical": 0,
      "initial_id": 2,
      "final_id": 66,
      "alias_checksum": 244,
      "name_source_offset": 13
    },
    {
      "physical": 1,
      "initial_id": 1,
      "final_id": 1,
      "alias_checksum": 244,
      "name_source_offset": 0
    }
  ]
}
```

### DOT `checksum.narrow.01` L187

```json
{
  "id": "checksum.narrow.01",
  "source": "fs.fat.alias_update",
  "target": "fs.fat.alias_retained",
  "kind": "source_model",
  "condition": "索引 1",
  "value_expr": "((s << 7) + (s >> 1) + name[1]) mod 256",
  "evidence_keys": [
    "E02",
    "T",
    "U",
    "I257"
  ],
  "byte_index": 1,
  "cases": {
    "C01": {
      "s_entry": 0,
      "integer": 0,
      "s_out": 0,
      "low8_add_carry": 0
    },
    "C02": {
      "s_entry": 254,
      "integer": 32894,
      "s_out": 126,
      "low8_add_carry": 1
    },
    "C03": {
      "s_entry": 65,
      "integer": 8418,
      "s_out": 226,
      "low8_add_carry": 0
    },
    "C04": {
      "s_entry": 66,
      "integer": 8546,
      "s_out": 98,
      "low8_add_carry": 0
    },
    "C05": {
      "s_entry": 65,
      "integer": 8398,
      "s_out": 206,
      "low8_add_carry": 0
    },
    "C06": {
      "s_entry": 75,
      "integer": 9706,
      "s_out": 234,
      "low8_add_carry": 0
    },
    "C07": {
      "s_entry": 75,
      "integer": 9706,
      "s_out": 234,
      "low8_add_carry": 0
    }
  }
}
```

### DOT `c07.long` L208

```json
{
  "id": "c07.long",
  "source": "fs.fat.alias_dispatch",
  "target": "fs.fat.alias_long_slots",
  "kind": "source_model",
  "condition": "C07，len=14",
  "value_expr": "ps 递增，id 初值递减，alias_checksum = cksum，首物理槽 id 加位 0x40",
  "evidence_keys": [
    "I257",
    "E05",
    "E06",
    "E07"
  ],
  "case": "C07",
  "checksum": 244,
  "writes": [
    {
      "physical": 0,
      "initial_id": 2,
      "final_id": 66,
      "alias_checksum": 244,
      "name_source_offset": 13
    },
    {
      "physical": 1,
      "initial_id": 1,
      "final_id": 1,
      "alias_checksum": 244,
      "name_source_offset": 0
    }
  ]
}
```

## 八个正式源码引文

### E01 L236

取第0字节为初值。字节/TAB/LF `29/2/1`，SHA-256 短12 `70cf51ef1a58`。

[VERIFIED mykernel/include/linux/fs/fat.h::fat_checksum]
```c
		unsigned char s = name[0];
```

### E02 L237–L240

依次消费第1–8字节，每句重赋给s。字节/TAB/LF `256/12/4`，SHA-256 短12 `c75a0193ef11`。

[VERIFIED mykernel/include/linux/fs/fat.h::fat_checksum]
```c
		s = (s<<7) + (s>>1) + name[1];	s = (s<<7) + (s>>1) + name[2];
		s = (s<<7) + (s>>1) + name[3];	s = (s<<7) + (s>>1) + name[4];
		s = (s<<7) + (s>>1) + name[5];	s = (s<<7) + (s>>1) + name[6];
		s = (s<<7) + (s>>1) + name[7];	s = (s<<7) + (s>>1) + name[8];
```

### E03 L241–L242

依次消费第9、10字节，返回s。字节/TAB/LF `77/5/2`，SHA-256 短12 `b44cc15ec7b8`。

[VERIFIED mykernel/include/linux/fs/fat.h::fat_checksum]
```c
		s = (s<<7) + (s>>1) + name[9];	s = (s<<7) + (s>>1) + name[10];
		return s;
```

### E04 L55

短别名字段的字节数常量。字节/TAB/LF `54/8/1`，SHA-256 短12 `ae9c85f35349`。

[VERIFIED mykernel/include/uapi/linux/msdos_fs.h::MSDOS_NAME]
```c
	#define MSDOS_NAME			11				/* maximum name length */
```

### E05 L159–L161

以短别名算一次校验值并求长槽数。字节/TAB/LF `66/2/3`，SHA-256 短12 `5200f67e9cb4`。

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	cksum = fat_checksum(msdos_name);

	*nr_slots = (len + 12) / 13;
```

### E06 L164–L168

递减序号、递增槽指针、向每个长槽写同一值。字节/TAB/LF `140/9/5`，SHA-256 短12 `e5433e27072c`。

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	for (ps = slots, i = *nr_slots; i > 0; i--, ps++) {
		ps->id = i;
		ps->attr = ATTR_EXT;
		ps->reserved = 0;
		ps->alias_checksum = cksum;
```

### E07 L175–L176

首个物理长槽加结束位，随后取短槽位置。字节/TAB/LF `50/2/2`，SHA-256 短12 `b84117b4c428`。

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	slots[0].id |= 0x40;
	de = (msdos_dirent_s *)ps;
```

### E08 L180–L181

总槽数加一并向短项复制11字节别名。字节/TAB/LF `59/2/2`，SHA-256 短12 `e098f13f5a06`。

[VERIFIED mykernel/fs/fat/namei_vfat.c::vfat_build_slots]
```c
	(*nr_slots)++;
	memcpy(de->name, msdos_name, MSDOS_NAME);
```

