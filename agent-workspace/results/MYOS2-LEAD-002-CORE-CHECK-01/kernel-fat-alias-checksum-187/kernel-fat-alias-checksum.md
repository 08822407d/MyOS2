---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
record_type: maintainer_checksum_and_slot_notes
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
- agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
- agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md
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
    use: 固定七案和两个取数边界
    use_lines:
    - - 250
      - 270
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
  I256:
    path: agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md
    commit_short12: 8a9405be31cf
    blob_short12: 790d14586500
    sha256_short12: 26d0f35d4d14
    bytes: 40909
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    use: 三条旧导航关系的原合同
    use_lines:
    - - 261
      - 263
  Main186:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
    commit_short12: a920ec4d1014
    blob_short12: 1b9eac4cf2ee
    sha256_short12: be7bb96aa731
    bytes: 28356
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-BITMAP-COMPLEMENT-186'
    use: 三条导航的原行、两个旧端点及原用途
    use_lines:
    - - 651
      - 660
  E185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
    commit_short12: 3e453ef865ee
    blob_short12: c0ff9ca7c722
    sha256_short12: f7e03abc5ef4
    bytes: 34307
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185'
    use: 第一条消费端以及第三条输入端的锚点和上下文
    use_lines:
    - - 704
      - 714
    - - 718
      - 746
    - - 747
      - 756
    - - 777
      - 862
    - - 864
      - 951
  B185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
    commit_short12: 3e453ef865ee
    blob_short12: 342949f418a7
    sha256_short12: 2a922aecd6c1
    bytes: 23917
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185'
    use: 第一、二条输入端的锚点及各原取数段
    use_lines:
    - - 508
      - 514
    - - 516
      - 531
    - - 539
      - 544
    - - 550
      - 566
  D185:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
    commit_short12: 3e453ef865ee
    blob_short12: b0868cf01fcd
    sha256_short12: ac18921c7d91
    bytes: 62106
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ERRNO-NAME-LOOKUP-185'
    use: 第二、三条的消费端锚点及自检上下文
    use_lines:
    - - 656
      - 660
    - - 748
      - 750
  Facts187:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
    version: FROZEN_AUTHOR_BYTES_BEFORE_PUBLICATION
    blob_short12: 9b85d338e083
    sha256_short12: 0f882f9f65e0
    bytes: 36774
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187'
    use: 每案原别名、A/B 返回、进位、槽位、汇总及成对比较
    use_lines:
    - - 195
      - 715
    - - 717
      - 728
    - - 730
      - 746
  I57:
    path: agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md
    commit_short12: 8a9405be31cf
    blob_short12: 0908e699b1da
    sha256_short12: decc26df73ff
    bytes: 14373
    identity:
    - line: 7
      text: 'followup_id: CORE-USER-FAT-DIRECTORY-MUTATION-57'
    use: 旧批任务范围及生成槽边界
    use_lines:
    - - 45
      - 52
    - - 77
      - 84
  B57:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md
    commit_short12: a920ec4d1014
    blob_short12: 7d9998ff60ca
    sha256_short12: f86aa9e841a9
    bytes: 17243
    identity:
    - line: 3
      text: 'followup_id: CORE-USER-FAT-DIRECTORY-MUTATION-57'
    use: 旧主件说明校验值来源和槽语义
    use_lines:
    - - 29
      - 41
  E57:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md
    commit_short12: a920ec4d1014
    blob_short12: c99c08ce5a1d
    sha256_short12: 3bbd717dbef7
    bytes: 20661
    identity:
    - line: 3
      text: 'followup_id: CORE-USER-FAT-DIRECTORY-MUTATION-57'
    use: 旧证据的调用与写字段
    use_lines:
    - - 137
      - 160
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
    use: 旧 R185-01 独审签闭及主线采纳
    use_lines:
    - - 78
      - 86
    - - 209
      - 251
open_questions:
- R186-01 与 R186-02 已补入规定位置，各自 OPEN，待独立审阅判闭。
- 活动翻译、位宽和实际链接产物，以及运行别名、槽内存字节和盘面观察待证。
---

# FAT 短别名的校验和与目录槽

短别名的 11 个字节决定校验值，长名的长度决定写这个字节的长槽数。固定题设里，`kernelabc.txt` 和 `kernelabcd.txt` 的别名字节相同，校验均为 `F4`。长度从 13 增到 14 后，校验写入由 1 个长槽增为 2 个，短项在长槽之后。

## 范围与计算口径

采用 8 位 `unsigned char` 和 `u8`、32 位 `int`、ASCII 字节。对象有效、静止、足长，分配和拷贝成功。C01、C02 直接给校验输入。C03–C07 起于 `myos_vfat_create_shortname` 正常返回 0、已获得题给 `len` 与 `msdos_name` 的状态。原别名的列值是模型输入。槽位从零计，每案复位。C06、C07 以及其余构槽案的尾随短项在 `de->name` 字段止。[题设](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L254) [构槽入口](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L149) [u8 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h#L15) [__u8 声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h#L21)

源码先把第零字节直接赋给 `s`。索引 1–10 每步提升为 `int`，左移项至多 32640、右移项至多 127，加上题给字节后整数至多 33022，32 位 `int` 可容纳。赋回 8 位值取整数模 256。只保留低八位时，左右移组成一次循环右移。低八位的和至多 510，最高进位单独记录。原左移带出的高位属于整数表达式，报表的进位只计八位相加从位 7 传出的位。零、空格和点均按原位置取字节。[校验定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L235) [短别名长度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/msdos_fs.h#L55)

A 路每一步按 C 赋值顺序求左右移、整数和及窄化。B 路从零的八个位开始，每个索引先循环移位，再从低位到高位逐位加对应输入并记录最终进位。原别名、每案 11 态和汇总实取自同目录 `facts-and-boundaries.yaml` 的 `cases`、`totals`、`comparisons`。精确版本和范围见本件头部。

## 七案结果

长槽终态括号第一项是物理下标，第二、第三项是十六进制字节。初始序号列按物理顺序用十进制。每个适用案短项复制原别名列的 11 个字节。

| 案 | 原别名（十六进制） | len | A/B 返回（十六进制） | A/B 最高进位 | 校验读字节 | 递推次数 | 构槽内校验次数 | 长槽初始 id | 长槽终态（下标,十六进制 id,十六进制校验） | 短槽下标 | 总槽 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | `00 00 00 00 00 00 00 00 00 00 00` | — | `00/00` | 0/0 | 11 | 10 | 0 | 不适用 | 不适用 | 不适用 | 不适用 |
| C02 | `FE FF 80 7F 01 7E 81 00 20 2E 41` | — | `2C/2C` | 3/3 | 11 | 10 | 0 | 不适用 | 不适用 | 不适用 | 不适用 |
| C03 | `41 42 20 20 20 20 20 20 20 20 20` | 2 | `91/91` | 0/0 | 11 | 10 | 1 | 1 | `(0,41,91)` | 1 | 2 |
| C04 | `42 41 20 20 20 20 20 20 20 20 20` | 2 | `51/51` | 0/0 | 11 | 10 | 1 | 1 | `(0,41,51)` | 1 | 2 |
| C05 | `41 2E 42 20 20 20 20 20 20 20 20` | 3 | `29/29` | 1/1 | 11 | 10 | 1 | 1 | `(0,41,29)` | 1 | 2 |
| C06 | `4B 45 52 4E 45 4C 7E 31 54 58 54` | 13 | `F4/F4` | 3/3 | 11 | 10 | 1 | 1 | `(0,41,F4)` | 1 | 2 |
| C07 | `4B 45 52 4E 45 4C 7E 31 54 58 54` | 14 | `F4/F4` | 3/3 | 11 | 10 | 1 | 2,1 | `(0,42,F4) (1,01,F4)` | 2 | 3 |

C03 和 C04 的输入字节相同而顺序互换，字节和均为 419。从索引 0 的直接初值开始出现 `41` 与 `42`，最终为 `91` 与 `51`。C06 与 C07 的 11 个位置在 A、B 两路均完全重合，返回 `F4`。C05 对应的点为索引 1 的 `2E`。C02 的索引 7 即使为 `00` 仍进行递推。

按 A 路，`nr_slots=(len+12)/13`，物理指针递增，`i` 从长槽数递减。每次给 `ps->alias_checksum` 写同一次计算得到的值。`slots[0].id` 在循环毕加位 `0x40`。指针此时定位到尾随短项，总数加一，再复制原短别名。B 路直接按 13 个输入位置分组，从末组逆序生成物理布局，把首组标记加在首物理长槽上，再放同一 11 字节尾项。C07 两次取组偏移依次为 13、0。[计算与长槽](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L159) [首槽标位与短项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L175) [长项结构](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/msdos_fs.h#L197) [短项字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/linux/msdos_fs.h#L171)

## 七案汇总

| 范围 | 案数 | 校验计算 | 构槽调用校验 | 读字节 | 初始化 | 递推 | A进位 | B进位 | 长槽校验写 | 短名拷贝 | 短名拷贝字节 | 槽总数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01–C07 合计 | 7 | 7 | 5 | 77 | 7 | 70 | 10 | 10 | 6 | 5 | 55 | 11 |

## 历史三条导航

逐行恢复自已发表 186 主表 L655–657（`a920ec4d1014`），旧两端取固定 `3e453ef865ee`。对应 256 合同 L261–263。R185-01 的历史签闭见 186 具名独审。[旧导航原行](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md#L655) [256 三关系](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md#L261) [旧签闭](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md#L251)

| 关系 ID | 185 消费端 | 185 被消费端 | 原用途 | 186 来源行 | 256 行 |
| --- | --- | --- | --- | --- | --- |
| R185-01.1 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md#L508) | 证据件取主表七案末色与累计写／去重、两张表长度、13 次查询和由查询逐行合计的类别。 | L655 | L261 |
| R185-01.2 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L656) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md#L508) | 延期件第一次自检取七案末色，第二次取 T07 三笔、累计／去重／末写事件和两位置写入序列。 | L656 | L262 |
| R185-01.3 | [消费原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml#L659) | [输入原件](https://github.com/08822407d/MyOS2/blob/3e453ef865ee/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md#L704) | 延期件第一次取七例复核摘录，第二次取两图的版本与各自物理行和两段边字段摘录。 | L657 | L263 |

## 与第 57 批衔接

57 已记录构槽、短别名生产及目录修改背景。187 新增逐字节状态、进位和五组给定别名的长短消费位置。活动翻译、运行时实际输入、槽内存与盘面字节需要另有观测。完整本地 P9、构建、Graphviz 和项目运行均为 `NOT_RUN`。[57 任务范围](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md#L77) [57 主件](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md#L39) [57 调用](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md#L143) [57 写字段](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md#L160)
