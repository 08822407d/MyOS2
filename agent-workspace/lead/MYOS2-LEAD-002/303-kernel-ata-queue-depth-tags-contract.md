---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-QUEUE-DEPTH-TAGS-233
contract_number: 303
batch: 233
phase: 2
record_type: kernel_ata_queue_depth_tags_contract
evidence_class: 固定来源、具名裁定与两种独立普通值模型的验收条件
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-233
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-233
designer_task_id: 01a2b02e-b245-7f93-bd66-e38dfd6aa48f
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-26T10:41:59.070238+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 96d61c257a5b
preceding_release: eedaccd8a4c3
adopted_review_sha256_short12: 2c769b4ee5fa
sole_publisher: MYOS2-A-X17
coordinator_task_id: 01a291e4-a608-7b33-b178-45ff34624829
owner_order_turn: 01a2afdb-b5a9-7420-8285-46916593c667
execution_status: READY_FOR_DISPATCH
activation: AFTER_SAME_RELEASE_G04_AND_SEPARATE_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
result_directory_state: NOT_CREATED
business_writers: []
status: final
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-vfs-inode-superblock-flags231-reviewed-pci-root-ops-routing232.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/evidence.md
- 第232批具名独审原件（同轮裁定内嵌）
- U232-first-record.json
- mykernel/include/linux/drivers/ata.h
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata-core.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- 本席28项固定规约和派单、Owner 231–235 原处授权、第232批作者停笔、执行G04和独审回单
- 第174至232批按文内59件表和原签、原键回开的首次发表件
- 第223至232批按原图表回开的 A 与 B 固定件
source_versions: 正文固定源表、各初发件与原图表。原物理件按固定路径、直接提交与 Blob/SHA 定位。
source_ranges: 物理行从一开始，按原字节含尾计 B/LF/CR/TAB。类型值按原键顺序另取紧凑 UTF-8 JSON。
open_questions:
- R232-01 的四组原 DOT 属性键和 R232-02 的单行授权分别待独立判词，D00-232 单列待决。
- 82 个技术门仍各依原授权、同次证据和重开条件。
- 233 作者须在 X17 同轮发表并 G04 后另行实派。
---

# 303　ATA 队列深度、软件标签与内部命令槽

同一个数值 32 在这段内核里有三种来历。设备识别字的低五位可表示深度 32，普通软件标签的上界是 31，端口的内部命令槽下标是 32。维护者需要知道字段的类型、哪个表达式实际读取它，以及哪一处代码直接选中内部槽。第 233 批用十案合验三个识别字、标签判断和内部槽绑定前缀，一次覆盖同值异义、掩码与布尔值、逻辑短路及真实对象成员。批准的交付是固定文本上的普通功能模型。

## 原令、可用版本与前批裁定

Owner 在 X17 原处用户轮 01a2afdb-b5a9-7420-8285-46916593c667 的原文为“你继续推进下一个5批任务。” 工作令 §30、§31 及原生轮 01a277b3-3e3d-7212-8fe0-8889d75dea13 确定本窗 231–235、自第 201 批起每五批暂停和每二十批交接。仅现有订阅。MYOS2-A-X17，实例 01a291e4-a608-7b33-b178-45ff34624829，客户端 gpt-6.3-astra / ultra，唯一协调、采纳与发表。各席实际后端标记 UNATTESTED。

232 作者 MYOS2-LEAD-002-CODEX-EXEC-92，实例 01a2b00e-34ab-7e13-8a97-2e14298714f9，gpt-6.2-sol / max。独审 MYOS2-LEAD-002-CODEX-REVIEW-232，实例 01a2b020-a6d0-7a31-8e63-39cfcc561dd4，gpt-6.2-astra / max。X17 已采纳 I232，技术 PASS_BOUNDED_SOURCE_MODEL，正式文档 RETURN_DOCUMENTATION。作者与独审 P6 各 8/8/0。R231-01 已按五个原格签闭，D00-231 有单独关闭原签。232 作者冻结 123/1/82/206，独审后 124/2/82/208。四数依次为已闭文档、开放文档、技术待证和限定 ID 合计。当前文档开放 R232-01、R232-02，D00-232 为两项的汇总状态。

232 的执行提交 E 为 96d61c257a5b，唯一父为 93e971b89b89。已发表 lead L 为 eedaccd8a4c3，固定源码 T 为 a039d9803ade，直接 master M 为 265f8a5a04cd，历史 master H 为 e8e60cd19540。232 执行 G04 确认旧树 2716 项全部保留，六件新增合计 1931663 字节，现 2722 项。X17 于上海 10:11:53 实际回读，作者于 10:13:25 自行回读，10:13:57.161351 停笔。PR16 的 issue 评论、review、行评分页为 69/0、1/0、0。PR17 为 100/100/100/100/66/0、30/0、0。执行 G04 有 750 个唯一正项、1999 个零命中负项。[作者原回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8082137753)

232 的裁定 `agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-ROOT-OPS-ROUTING-232-review.md`、检查点 `agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-pci-root-ops-routing232-reviewed-ata-queue-depth-tags233.md` 与本合同 `agent-workspace/lead/MYOS2-LEAD-002/303-kernel-ata-queue-depth-tags-contract.md` 由 X17 同轮发表，实际 lead G04 后计本窗 2/5、本代 12/20、X17=12。发令前为 1/5、11/20、X17=11。作者序号 93 只记下一可用序号。当前作者和独审均未派，首次 G00 未取，233 结果目录未建，业务写者 0。233 在窗内，须由 X17 核同发表原件、G04 与后决后独立派单。235 裁定、检查点和 236 合同同轮发表并真实回读后计 5/5、15/20、X17=15，暂停在 236 作者之前。若主线继续，第 240、260、280 批收尾、回读后作交接。第 300 批或提前全部完成即止。历史计数 C12=9、C13=1、X14=22、X15=10、X16=20。

## 核心原件和选题覆盖

源码路径均相对于 MyOS2 仓库根。下列 B/LF/CR/TAB 以原始字节计，物理行从 1 起并含原行尾。摘要均为 SHA-256 短 12，Blob 为 Git 原对象的短 12。JSON 类型值按原键序、紧凑 UTF-8 另算。行窗、JSON 值和整件分别核算。

| 代号 | 固定版本、仓库内定位 | Blob | 整件 B/LF/CR/TAB · SHA |
| --- | --- | --- | --- |
| ID | `a039d9803ade` · [mykernel/include/linux/drivers/ata.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h) | 3914125da6b4 | 35708/1117/0/3255 · 5a395f378934 |
| TAG | `a039d9803ade` · [mykernel/include/linux/drivers/libata.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h) | 5dc4e0c52afc | 72567/2043/0/5463 · 6f97920a0ea2 |
| CORE | `a039d9803ade` · [mykernel/drivers/ata/libata-core.c](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c) | 7a887ba536b6 | 14040/514/0/660 · 024bf7b1c0ed |
| YT | `a039d9803ade` · [mykernel/include/linux/kernel/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/int-ll64.h) | 101d49bbd30f | 906/41/0/79 · e169e4f1c4f8 |
| UX | `a039d9803ade` · [mykernel/include/uapi/asm-generic/int-ll64.h](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/int-ll64.h) | 14802a5ae5f4 | 874/38/0/53 · 99eec9bd74a3 |
| C302 | `eedaccd8a4c3` · [agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md) | a0c0ee3ff816 | 71535/579/0/0 · 2e006180d292 |
| AD231 | `eedaccd8a4c3` · [agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-VFS-INODE-SUPERBLOCK-FLAGS-231-review.md) | d450540538dd | 122642/884/0/0 · 810d0b96f0c7 |
| K231 | `eedaccd8a4c3` · [agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-vfs-inode-superblock-flags231-reviewed-pci-root-ops-routing232.md](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-26-vfs-inode-superblock-flags231-reviewed-pci-root-ops-routing232.md) | fa721b30919b | 12370/181/0/0 · 66e564a861ef |

I232 以采纳原字节 SHA 2c769b4ee5fa、110487 B、958 LF 定版。233 作者未来从同一新 lead 固定提交打开裁定、检查点及 303 全文，在裁定中唯一按原字节包含 I232 时记录外层真实偏移、行段和原签。I232 的行号始终从独审自身起算。本设计时的 AD231 内层 I231 位于外层 L86–884，偏移 3981 字节，内层 118661 B、799 LF、SHA ea0b80afdeaf。FIRST232 为本机首登原件 U232-first-record.json，SHA 6df8bd761016、Blob 2b05065ae679、717073 B、34502 LF。用逻辑件名和上述指纹核对本人可用原件。

| E 中 232 实发件 | Blob | 整件 B/LF/CR/TAB · SHA | 原签行 |
| --- | --- | --- | --- |
| M232 · [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/96d61c257a5b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/MANIFEST.md) | dc2efaff8cca | 142864/449/0/0 · 61adad37b407 | 51 |
| T232 · [kernel-pci-root-ops-routing.md](https://github.com/08822407d/MyOS2/blob/96d61c257a5b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing.md) | df1139d5339d | 93519/311/0/0 · f1c90d17e283 | 34 |
| A232 · [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/96d61c257a5b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/facts-and-boundaries.yaml) | dd5e41c76aa5 | 85294/212/0/0 · 156132c5f1c6 | 212 |
| B232 · [kernel-pci-root-ops-routing-paths.dot](https://github.com/08822407d/MyOS2/blob/96d61c257a5b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/kernel-pci-root-ops-routing-paths.dot) | 7dc96a15eb1c | 92809/203/0/0 · ca46a97b6c85 | 35 |
| D232 · [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/96d61c257a5b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/deferred-findings.yaml) | 850cb82bdc8b | 1386207/4141/0/0 · 239a9e9833bb | 4141 |
| E232 · [evidence.md](https://github.com/08822407d/MyOS2/blob/96d61c257a5b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-root-ops-routing-232/evidence.md) | 2c4d394e2c64 | 130970/514/0/29 · de2036aacfbf | 37 |

在两代已发表 lead、两代执行树的 agent-workspace 中和 T 的 mykernel 中，按大小写整词逐文件、逐物理行计数。单元格为文件数/行数。历史交付出现过内部槽地址，五个新主符号在上述四份文档树均为零。在真实 233 首次 G00 单列新 lead 上 303 的自引用。本文指纹、选择与范围依据固定源码和原笔。

| 整词 | L@cc53830f3725 | L@eedaccd8a4c3 | E@93e971b89b89 | E@96d61c257a5b | T@a039d9803ade |
| --- | --- | --- | --- | --- | --- |
| `ata_id_queue_depth` | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| `ata_id_has_ncq` | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| `ata_id_has_ncq_autosense` | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 |
| `ata_tag_valid` | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 |
| `ata_tag_internal` | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 |
| `ATA_TAG_INTERNAL` | 3/3 | 3/3 | 9/18 | 9/18 | 2/3 |
| `ATA_MAX_QUEUE` | 0/0 | 0/0 | 0/0 | 0/0 | 1/7 |

识别字三宏在 ID 各有一处活动定义。TAG 中 ata_tag_valid 除定义外是 L1621、1734 两处注释，ata_tag_internal 的定义和 L1552 的调用均在活动文本。CORE L113 直接用枚举常量取槽，TAG L1731–1737 的通用按号取槽为注释。常量出现在定义、调用、数组形状、注释及历史链接的次数分开登记。此处的分类限定到已读原件。

邻近工作包含 191 的 IDENTIFY 多扇区计数、192 的任务文件地址、194 的协议值分派、195 的日志与 sense reporting、196 的 SATA 四特征和 197 的 W206。原合同标题分别在 [C261 L186](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L186)、[C262 L182](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md#L182)、[C264 L598](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/264-kernel-ata-protocol-classification-contract.md#L598)、[C265 L1148](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/265-kernel-ata-diagnostic-capabilities-contract.md#L1148)、[C266 L388](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/266-kernel-ata-sata-feature-validity-contract.md#L388)、[C267 L330](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/267-kernel-ata-sct-capabilities-contract.md#L330)。190–193 所引用的内部槽下标继续作为同一原取址旁证。233 新读 W75 深度、W76 的 NCQ 位、W78 的 NCQ autosense 位、按值接收 unsigned 标签的有效域与固定保留槽。既有协议分类和 196 的有效性守卫有各自原函数；每个新宏按自己定义中的取字与类型验收。

## 输入、工程边界与十案

I 表示分别求三个识别宏的值。给定稳定的 256 个 u16，表内 W75、W76、W78 是普通试算字，不对设备状态作前提。按固定 x86_64 C 类型，u16 为 unsigned short，三个宏表达式经过整型提升均为 int。深度为低五位加一，范围 1–32。另两项保留掩码 0/256 与 0/128。作为布尔条件时才另列零或真。三次独立求值各取自己的单字，不串联判守卫，也不使用其他字的位。W76/W78 为 0xffff 时仍按该表达式取位。

T 表示只求一次 ata_tag_valid(tag)。tag 已为 unsigned int。小于 32 时，源表达式按 || 短路，右侧调用次数为零。其余值才调用 ata_tag_internal(tag)，按等于 32 返回 bool。记录被调用的次数和实返值。普通标签即使大于等于本案设备报告的深度，源函数仍只按其软件常量求值。

S 表示单独研究 CORE L112–116 的前缀。各案有稳定有效设备 Dᵢ 及端口 Pᵢ，Dᵢ.ap=Pᵢ。Pᵢ.qcmd 具有 33 个已存在的元素，Qᵢ=Pᵢ.qcmd[32]。Qᵢ.ap、Qᵢ.dev 的可区别初值为 Poldᵢ、Doldᵢ。记录第一次成员读、以常量取址和两个指针字段的写入顺序，给出修改的槽号、前后对象及其余槽的写数。初值来自题设；单纯赋值不读原字段。只在 S 开启时考虑这段。T 即使为假，也无连到 S 的控制边。遇到 L117 的重新初始化即抵达出题边界。L123 仅作边界定位；本题合同的有界结论截止在两笔成员赋值。

I、T、S 是相互独立的观察入口；同一行并列呈现它们的普通模型结果。各案均由独立前态开始。未选入口填“未求值”，对应源读取、调用、写入为空。只有一个入口内部的求值顺序由原句约束。下表的字为十六进制，tag 和预期数值为十进制。

| 案 | 入口 | W75/W76/W78 | tag | I 的 int 三元组 | T 的右侧与 bool 返回 | S 修改槽 |
| --- | --- | --- | --- | --- | --- | --- |
| V01 | ITS | 0000/0000/0000 | 0 | 1/0/0 | 短路 / true | 32 |
| V02 | IT | 001f/0100/0080 | 31 | 32/256/128 | 短路 / true | — |
| V03 | ITS | fffe/ffff/ffff | 32 | 31/256/128 | true / true | 32 |
| V04 | IT | 00e0/0001/0001 | 33 | 1/0/0 | false / false | — |
| V05 | IT | 0010/0000/0080 | 16 | 17/0/128 | 短路 / true | — |
| V06 | I | ffff/0001/ff7f | — | 32/0/0 | — | — |
| V07 | T | — | 32 | — | true / true | — |
| V08 | TS | — | 63 | — | false / false | 32 |
| V09 | S | — | — | — | — | 32 |
| V10 | ITS | ffe0/0100/0000 | 31 | 1/256/0 | 短路 / true | 32 |

V02 的深度为 32，tag 31 经左项直接为真。V03 的深度为 31，tag 32 经内部号比较为真。V08 的 tag 63 得假，独立 S 前缀仍固定取第 32 槽。V06 只验识别值，V07 只验标签，V09 只验直接绑定，V10 用深度 1 配普通标签 31。不得由前三个掩码推定实际分配的命令数、用户可用标签、真实端口并发或实际 I/O。

## 两图、原引和签字条件

A 从每案选定入口向结果逐句推演，列独立 YAML 边定义和原生类型格。B 从三个整数结果、标签分类以及固定槽写回倒推必要入口与前驱，以真实 DOT 箭头和该边上的案属性表示。两份图各以自己的推导生成和重开。B 不从 A 的格或序列化明细复制，A 不读取 B 的汇总。候选图是允许多入口、可共用终点的有向关系。没有从 I 到 T、从 T 到 S 或由深度决定可用槽的隐含边。

| 边 | 方向 | 含义 | 候选出处 | 十案经过 |
| --- | --- | --- | --- | --- |
| E01 | identify → depth | I 取 W75，以低五位的值加一 | ID L68、561 | 7 |
| E02 | identify → ncq_mask | I 取 W76，保留位 8 的原整数掩码 | ID L69、560 | 7 |
| E03 | identify → sense_mask | I 取 W78，保留位 7 的原整数掩码 | ID L71、589–590 | 7 |
| E04 | tag_input → ordinary_test | T 先算 tag < 32 | TAG L63–64、1552 | 8 |
| E05 | ordinary_test → ordinary | 第一操作数为真，右操作数短路 | TAG L1552 | 4 |
| E06 | ordinary_test → internal_test | 第一操作数为假，进入同一次内部号比较 | TAG L1552、1548 | 4 |
| E07 | internal_test → reserved | 进入右侧，tag == 32 | TAG L1548、64 | 2 |
| E08 | internal_test → outside | 进入右侧，tag != 32 | TAG L1548、64 | 2 |
| E09 | ordinary → valid_true | 普通标签，bool true | TAG L1551–1553 | 4 |
| E10 | reserved → valid_true | 内部标签，bool true | TAG L1547–1553 | 2 |
| E11 | outside → valid_false | 范围外标签，bool false | TAG L1547–1553 | 2 |
| E12 | fixed_prefix → reserved_address | S 先读 dev->ap，再取该端口第 32 槽的对象地址 | CORE L112–113、TAG L63–64、762 | 5 |
| E13 | reserved_address → bindings | S 依次赋 qc->ap、qc->dev，记录同一槽及前后对象身份 | CORE L115–116 | 5 |

每份图恰 10 案 × 13 边 = 130 格，设计期交叉核算为 130/59/71/59。四数依次为候选格、非零格、零格、经过次数。指定三样 V02、V03、V08 各图为 39/21/18/21；逐案手算应走边号 V02=01/02/03/04/05/09，V03=01/02/03/04/06/07/10/12/13，V08=04/06/08/11/12/13。逐案经过数按 V01 至 V10 为 8/6/9/7/6/3/4/6/2/8。两图分别验算三种识别字各读 7 次，tag 左项 8 次，右侧比较 4 次，实际产生 true/false 为 2/2；标签最终 true/false 为 6/2。S 五次均读一次 dev->ap、形成一次对象地址、各写两个字段；端口对象数与读取命令元素个数要按 C 实际操作解释。题设的预期数用于查差，交付值来自两份签定成品。

每格登记案 ID、真实边 ID、端点、激活条件、有类型的输入与结果、候选出处、实际出处、经过数、实读与实写。零格区分入口未启用、左项短路、内部号不符等原因，实读、实写、实参和实际出处为空。S 的前态、指针值与单纯取址各有单独字段。A 保存映射键的精确拼法和含尾物理行。B 以真实箭头端点和 edge_id 定位，案键由第一个等号左侧取，按 DOT 外层转义和内部 JSON 逐层解码。汇总按两图各自真实坐标计算，三样含各自全部 39 格、零格和来源，不能只列经过的边。

本任务适用 `agent-workspace/tasks/00-gpt-task-protocol-v2.md` 全部十三条。233 的七个强制 P2 槽在 evidence.md 各给仓库相对路径::符号、1–5 行定义体或宏定义原引、原缩进和真实行尾，并解释单条引文能支撑的断言。P2 目录如下。设计本身不作正式源码断言计数，P6 为 0/0/0。

| 槽 | 符号 | 定义定位 | 强制实引 | B/LF/CR/TAB · SHA |
| --- | --- | --- | --- | --- |
| Q01 | `mykernel/include/linux/drivers/ata.h::ata_id_queue_depth` | ID L561 | [ID L561–561](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L561-L561) | 72/1/0/2 · 4ec85faaeb8f |
| Q02 | `mykernel/include/linux/drivers/ata.h::ata_id_has_ncq` | ID L560 | [ID L560–560](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L560-L560) | 71/1/0/3 · af484f3ba22e |
| Q03 | `mykernel/include/linux/drivers/ata.h::ata_id_has_ncq_autosense` | ID L589–590 | [ID L589–590](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/ata.h#L589-L590) | 84/2/0/6 · e4aad8f377bf |
| Q04 | `mykernel/include/linux/drivers/libata.h::ata_tag_internal` | TAG L1547–1549 | [TAG L1548–1548](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1548-L1548) | 34/1/0/2 · f4760e01d9f4 |
| Q05 | `mykernel/include/linux/drivers/libata.h::ata_tag_valid` | TAG L1551–1553 | [TAG L1552–1552](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1552-L1552) | 55/1/0/2 · e36aafd7ce6a |
| Q06 | `mykernel/drivers/ata/libata-core.c::myos_ata_exec_internal` | CORE L110–124 | [CORE L112–113](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L112-L113) | 77/2/0/2 · c7188e3df80a |
| Q07 | `mykernel/drivers/ata/libata-core.c::myos_ata_exec_internal` | CORE L110–124 | [CORE L115–116](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L115-L116) | 30/2/0/2 · def1d2ab4299 |

另列类型 YT L17、UX L24，字段序号 ID L39、68–71，枚举 TAG L62–64、数组声明 L762、注释对照 L1621、1731–1737。为负面范围判断另读 T 的编译选项文本，区分可见声明、活动表达式和注释，按 P4 限定到所读版本。宏中原整数值、转换为条件的真值、两个 bool 返回、数组容量、常量下标与实际指针赋值分别有独立列。

## R232-01　四组历史图的旧登记与真实属性

原缺口在 D232 L4120 的 /retained_historical_graphs/B，物理整行为 74583/1/0/0 · 68c7a6896299。I232 L91–190 已逐格给出 100 组原、实键和值及物理行摘要，整窗为 8684/100/0/0 · cde43a596a12，L192 是首登说明，L706 为六列原签，L958 是具名末签。三份固定原图如下，每个版本均指最初发表该图的提交。

| 原图 | 固定提交、仓库原文件 | Blob / SHA |
| --- | --- | --- |
| B223 | `f87b6085b1a0` · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot](https://github.com/08822407d/MyOS2/blob/f87b6085b1a0/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pending-signal-selection-223/kernel-pending-signal-selection-paths.dot) | fefa87fcdca2 / cead844c6285 |
| B224 | `1031eea0aeac` · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot](https://github.com/08822407d/MyOS2/blob/1031eea0aeac/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-first-cluster-fields-224/kernel-fat-first-cluster-fields-paths.dot) | 467724c2489a / f6c63a606845 |
| B226 | `24f58445072b` · [agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot](https://github.com/08822407d/MyOS2/blob/24f58445072b/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-workqueue-idle-threshold-226/kernel-workqueue-idle-threshold-paths.dot) | 0da279ca48d8 / ca428e74eb9e |

| D232 L4120 的 B 子根 | I232 原表 | 覆盖、箭头和属性物理行 | 原键 → 实键的首例 |
| --- | --- | --- | --- |
| original_223/sample_cells | L91–117 | N03/N06/N08 × L1…L9，共 27。第 j 边箭头 L57+10(j−1)，属性在箭头后第 i 行，i 为原案号的数值。 | L1/case_N03 → L1/N03，B223 L57/60 |
| original_224/sample_cells | L118–144 | C03/C05/C08 × E1…E9，共 27。箭头 L58+10(j−1)，属性在其后第 i 行。 | E1/case_C03 → E1/C03，B224 L58/61 |
| correction_224_of_223/replaced | L175–190 | N01…N08 × L1_R223、L4_R223，共 16。箭头分别为 L154、164，属性在其后第 i 行。D 的末级原格索引为 L1 或 L4。 | L1_R223/case_N01 → L1_R223/N01，B224 L154/155 |
| original_226/sample_cells | L145–174 | P02/P04/P05 × E1…E10，共 30。箭头 L52+11(j−1)，属性在其后第 i 行。 | E1/case_P02 → E1/P02，B226 L52/54 |

233 作者在 D233 以一条索引加四个差量组保留每个 D232 原子根和案/边原键。每格实记旧 key 字符串和类型/值指纹、来源行、原坐标对象、DOT 真实箭头及其两端、edge_id、属性行左侧的实际拼法、原行含尾计量/指纹，以及按外层字符串与内层 JSON 解出的原值类型、值指纹、实际 takes 和零格原因。若旧值大，保留可直读的原始物理行与类型指纹即可重开。旧键的 case_ 属于登记文本。修补仅加新映射，两边在同一行可见。B225 和 B227–232 各自从实际 DOT 行取键。

签闭条件分四组验。B223 原图 72/32/40/32、三样 27/12/15/12；B224 本题 72/36/36/36、三样 27/13/14/13；B226 原图 90/54/36/54、三样 30/19/11/19。对 B224 修 223，替换同案的 L1、L4 原格，补丁全部 16/12/4/12，三样 6/5/1/5，同其余 56 格合并后全图 72/32/40/32，三样 27/12/15/12。取原格时保留 B224 属性名的后缀、内层的历史边 ID 和 D232 的末层索引。233 作者在 D 留 REPAIRED_PENDING_INDEPENDENT_REVIEW。后签 T、E、M 分别读已签 D 中各组定位以及其实际引用的原图。独审重开 D232 原行、三份 B 的四段、100 个原属性和 D233 的实写行，独立重算每组与补丁合成图，核后签件引用后，具名对 R232-01 单独判词。

## R232-02　单行授权、首登原窗和真正的消费键

C302 L431 的完整实质条件如下。

> 第 232 批能否从静态路由推及实际调用，取决于 Owner 另授特定构建的证据范围，并取得同一次有效总线对象的实际根表绑定、当时两张操作表在选择前的身份、实际所选成员、传递参数及其返回值的直接消费者。

[同一固定合同的 L431–433](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/302-kernel-pci-root-ops-routing-contract.md#L431-L433)

| 需重开的实际位置 | 含尾窗或类型文义 |
| --- | --- |
| C302 L431 独立一行 | 280/1/0/0 · d5f2a330a267，只含上列原授权与同次证据条件。 |
| C302 L431–433 原宽窗 | 844/3/0/0 · 22437da444a2。L432 为空行，L433 是作者办理要求，其自身为 563/1/0/0 · 640b5f99f113。 |
| FIRST232 L23–97 /related_prior_scope | 原 dict 五键，值指纹 ea540bdfbcd4。L96 /related_prior_scope/source 为原字符串 C302.L431-433，物理行 30/1/0/0 · 0d1ba2705619。 |
| FIRST232 L32295–32310 /source_ranges/C302.L431-433 | 原登记含完整 uses 在内的物理窗 386/16/0/0 · 6b39715a604c。L32305 是宽窗摘要字段。 |
| D232 L39 /new_technical_gap/related_prior_scope/source | 原字符串亦为 C302.L431-433；L39 的原 20 键根值指纹 b5d39ecf57b4。L40 /new_technical_first_original/fields/related_prior_scope 指回 FIRST232 L23–97。 |
| D232 L3562 /source_ranges/C302.L431-433 | 宽窗的本件登记，含尾 178/1/0/0 · 272c8e3dddf5。两份来源表各有自己的 uses。 |
| D232 L4139 /prior_scope_comparison/authorized_scope | 冻结的第三处消费字符串 C302.L431-433；本行 38/1/0/0 · 2ee64c35d26c。 |
| I232 L194–205、L707、L709、L958 | 首登原因、R232-02 单项原签、D00-232 和末签。 |

233 作者须就上述真实消费位置同时登记原宽窗和新增精确单行窗，含物理计量、类型值和指纹。FIRST232 与 D232 用各自冻结版本，字段投影不等于首笔本人行。D233 的 R232-02 项并列逐键指回两份冻结件，不改原登记。T233、E233、M233 只为自己的结论列实际消费键，分别核 D233 补正项、原授权行、必要宽窗和原签。独审从 C302 原始字节独立切 L431 与 L431–433，再从 FIRST232 和 D232 解出上述原值、两份范围记录与签名，沿 D233 和各后签件逐个查回，单签 R232-02。另按两个文档判词的实结重开 I232 L709，单签 D00-232；一项仍开则汇总仍开。

U232-01 的原门单列。FIRST232 L2–22 含类别、作者身份和首时，L23–97 为关联门，L98–2055 为两份已签图的来源及三样，L2056 的 sample_count 为 6。上述 20 个实键与 D232 L39 逐键核同。首时 10:06:28.313459，D232 文件签时 10:06:44.604115，均为上海时间。两个阻断值 blocks_bounded_source_model=false、blocks_real_execution_inference=true，author_closed=false。只有在 Owner 另授指定构建和同一次有效 PCI 总线对象的观察权限，取得实际根表绑定、选择前两个槽的身份、所选成员、实际六参、实返值及直接消费者的同次原证后，再按原门独立重开。文档两项的签词与 U232-01 的状态分别登记。

## 可重开的 208 条签词、82 个技术门与原图

I232 L500–707 是 208 条六列具名原签，含尾 29778/208/0/0 · 4d45aebde0c2。以 1 起序号 i 取 I232 L499+i，六列分别为完整限定 ID、本次签词、前签或来源、前审内外层行或首笔、D232 相关行、本次复核依据。i=1…205 在 D232 L3738+i 的 /historical_signed_rows/{原限定ID} 可见上次签词、来源、签者和原冻结类型。前三层的原件固定于 I232、AD231@eedaccd8a4c3、D232@96d61c257a5b。上次 I231 行位于嵌入外层行减 85，前 203 条又可直接回 I230、AD230 与 D231 原签坐标；沿该行的原键打开旧值。取 i=205 见 I232 L704 的 R231-01 签闭，再取 L350、L709 的 D00-231 关闭。i=206、207、208 分别是 U232 首笔与两个新文档首签。末签 I232 L958，168/1/0/0 · 15873018067c。原签数按类为 123 维持已闭、1 本次签闭、81 维持技术待证、1 本批新增技术待证、2 本批新增开放文档。作者始终保留原六列原值和次序，在独立列登记本批处置。

81 个原技术门按 I232 L385–465 的第 j 行表项取 L384+j，同时在 D232 L3954+j 的 /technical_gates/{原限定ID}。根的 original 给原版、JSON 指针、范围、值类型及指纹，fields 给原字段或发表值与首笔值各自的指针。固定版文件按 D232 L43–149 的 /source_versions/{别名} 中原路径、version、Blob 及 SHA 逐件直接打开。第 82 门直接取 D232 L39 与 FIRST232 的同名原根字段。已亲自从 58 份初发件复核前 81 根的 1008 个有序字段，加 D232 首发的 20 字段，共 59 份、82 根、1028 个有序根字段。逐件计数不将 source_versions、source_ranges 或投影登记再算入根。下表先给初发文件和其原根大致行组。多根的**逐项精确**起讫、原字段、原值与指针以 I232 行和 D232 原键定位，每份文件都只展开当次实际消费的差量。

表内各子目录均位于 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/`，初发文件名均为 `deferred-findings.yaml`。别名 OD174…OD214、D215…D232 是固定源索引键。

| 批 / 门数 | 初发结果子目录 | 执行短版 | 首个与末个原根窗 | 原签索引 |
| --- | --- | --- | --- | --- |
| 174 / 2 | kernel-packed-bcd-174 | b1399c949365 | L51-67，L68-82 | D232 L4043 |
| 175 / 2 | kernel-rtc-calendar-fields-175 | 3221fd6694e9 | L527-546，L547-562 | D232 L4044 |
| 176 / 2 | kernel-wide-product-scaling-176 | bebc77514916 | L474-493，L494-508 | D232 L4045 |
| 177 / 2 | kernel-integer-rounding-177 | b96fa017a84c | L841-875，L876-898 | D232 L4046 |
| 178 / 4 | kernel-bit-rotation-sign-extension-178 | 44222d7c168a | L472-506，L570-602 | D232 L4047 |
| 179 / 2 | kernel-uuid-guid-field-layout-179 | 6ffe327fdab7 | L733-773，L774-814 | D232 L4048 |
| 180 / 2 | kernel-elf-info-fields-180 | 341c0ed276d6 | L507-545，L546-568 | D232 L4049 |
| 181 / 2 | kernel-device-number-fields-181 | f604678d9ef1 | L799-853，L854-904 | D232 L4050 |
| 182 / 2 | kernel-pci-class-dispatch-182 | 792c5000c8c5 | L777-793，L794-809 | D232 L4051 |
| 183 / 2 | kernel-keyboard-scancode-consumption-183 | e6afac9fce0a | L736-754，L755-770 | D232 L4052 |
| 184 / 3 | kernel-tty-positioned-output-184 | 2c5f2b3a0c4c | L1088-1098，L1110-1120 | D232 L4053 |
| 185 / 2 | kernel-errno-name-lookup-185 | 3e453ef865ee | L1869-1892，L1893-1908 | D232 L4054 |
| 186 / 3 | kernel-bitmap-complement-186 | a920ec4d1014 | L3733-3748，L3765-3781 | D232 L4055 |
| 187 / 2 | kernel-fat-alias-checksum-187 | c7ec472fb901 | L908-923，L924-939 | D232 L4056 |
| 188 / 2 | kernel-ata-identify-capacity-188 | 40460128d004 | L930-940，L941-951 | D232 L4057 |
| 189 / 2 | kernel-ata-disk-naming-189 | e8a607809191 | L2126-2160，L2161-2189 | D232 L4058 |
| 190 / 2 | kernel-ata-sector-geometry-190 | 06c13a4e7176 | L913-928，L929-943 | D232 L4059 |
| 191 / 2 | kernel-ata-multiple-count-191 | bca848e9ff22 | L1920-1936，L1937-1951 | D232 L4060 |
| 192 / 2 | kernel-ata-taskfile-address-192 | 5d728b2a17cd | L3353-3399，L3400-3434 | D232 L4061 |
| 193 / 1 | kernel-ata-flush-capability-193 | 6d5a42f56122 | L266 | D232 L4062 |
| 194 / 1 | kernel-ata-protocol-classification-194 | 1c334a46913b | L315 | D232 L4063 |
| 195 / 1 | kernel-ata-diagnostic-capabilities-195 | 5609a30d6b6b | L233 | D232 L4064 |
| 196 / 1 | kernel-ata-sata-feature-validity-196 | c1f4a50dcee0 | L175 | D232 L4065 |
| 197 / 1 | kernel-ata-sct-capabilities-197 | cc6afad68774 | L252 | D232 L4066 |
| 198 / 1 | kernel-ata-status-returns-198 | b726e21576be | L418 | D232 L4067 |
| 199 / 1 | kernel-ata-cache-settings-199 | e0e958f2f59d | L170 | D232 L4068 |
| 200 / 1 | kernel-byte-case-mapping-200 | 1e3cea1b4afd | L166 | D232 L4069 |
| 201 / 1 | kernel-count-page-orders-201 | 98129d5da5ed | L174 | D232 L4070 |
| 202 / 1 | kernel-cpu-identity-fields-202 | 477102a8ac40 | L148 | D232 L4071 |
| 203 / 1 | kernel-cpu-cache-geometry-203 | a057d8d960e4 | L152 | D232 L4072 |
| 204 / 1 | kernel-cpu-capability-words-204 | 37f4f7283f87 | L158 | D232 L4073 |
| 205 / 1 | kernel-dentry-type-state-205 | 8a36a195b4bd | L167 | D232 L4074 |
| 206 / 1 | kernel-fs-type-registry-206 | f0a53e9be8cc | L683 | D232 L4075 |
| 207 / 1 | kernel-superblock-statfs-207 | b95a7b943914 | L1209-1328 | D232 L4076 |
| 208 / 1 | kernel-tmpfs-inode-creation-208 | 00c3e397cfe8 | L5841 | D232 L4077 |
| 209 / 1 | kernel-dcache-directory-cursor-209 | c1aa06f3db5c | L1210 | D232 L4078 |
| 210 / 1 | kernel-mount-tree-pathwalk-210 | 70ec23a6e021 | L187 | D232 L4079 |
| 211 / 1 | kernel-devtmpfs-mount-context-211 | 65bdd0f9361d | L201 | D232 L4080 |
| 212 / 1 | kernel-block-device-inode-lookup-212 | 3c125777367a | L505 | D232 L4081 |
| 213 / 1 | kernel-cdev-range-map-213 | ec37b2660cd3 | L1976 | D232 L4082 |
| 214 / 1 | kernel-hlist-membership-214 | ab5082b86f47 | L3200 | D232 L4083 |
| 215 / 1 | kernel-block-capacity-views-215 | db74f81d30f9 | L4917 | D232 L4084 |
| 216 / 1 | kernel-list-range-dequeue-216 | d4b4805b5cd6 | L3735 | D232 L4085 |
| 217 / 1 | kernel-pci-header-fields-217 | aac6ed240413 | L117 | D232 L4086 |
| 218 / 1 | kernel-fat-mode-attrs-218 | de0a3519c60a | L461 | D232 L4087 |
| 219 / 1 | kernel-uid-gid-projections-219 | 10f03c00a907 | L469 | D232 L4088 |
| 220 / 1 | kernel-nice-priority-scales-220 | b66fb134d84a | L118 | D232 L4089 |
| 221 / 1 | kernel-folio-extent-geometry-221 | 9810123f7254 | L302 | D232 L4090 |
| 222 / 1 | kernel-pci-function-coordinates-222 | bff88e261b48 | L367 | D232 L4091 |
| 223 / 1 | kernel-pending-signal-selection-223 | f87b6085b1a0 | L395 | D232 L4092 |
| 224 / 1 | kernel-fat-first-cluster-fields-224 | 1031eea0aeac | L416 | D232 L4093 |
| 225 / 1 | kernel-signal-mask-word-edits-225 | edd14796a535 | L40 | D232 L4094 |
| 226 / 1 | kernel-workqueue-idle-threshold-226 | 24f58445072b | L43 | D232 L4095 |
| 227 / 1 | kernel-e820-map-labels-227 | 4e2486c25b41 | L41 | D232 L4096 |
| 228 / 1 | kernel-clocksource-conversion-span-228 | 653a77340578 | L43 | D232 L4097 |
| 229 / 1 | kernel-ktime-order-predicates-229 | bbab61ed8fc5 | L44 | D232 L4098 |
| 230 / 1 | kernel-fat-entry-cursor-230 | a17d072bca0f | L43 | D232 L4099 |
| 231 / 1 | kernel-vfs-inode-superblock-flags-231 | 93e971b89b89 | L44 | D232 L4100 |
| 232 / 1 | kernel-pci-root-ops-routing-232 | 96d61c257a5b | L39 | D232 L9–18、4141 |

独审依每门原实证分别保留原作者、日期、实例与配置、真实权限、所欠证据、重开条件、阻断作用、父/子键、列表次序及显式 false、0、空串、空表、空数组、null 或原无此键。首次发表文件的原签见 D232 L4043–4100，下次直接续 D232 自身头 L9–18 和尾 L4141 的七项。前 55 件原关联 448 项、312 原角色、730 布尔或显式零空、106 旁证、2 父节点依 D232 L4037–4041 原范围。D230 L384 记录的两条 D229 旧签、D231 L42 与 D229/D230 头尾签另查 D232 的 /original_source_signatures 中相应源键。D229 L9–18、397；D230 L9–18、402；D231 L9–18、411；D232 L9–18、4141，各按自身原签。字段原值的指纹用紧凑 JSON，物理行另计。只生成一次共用的版本表、实际使用行表及按 ID 的旧记录索引，避免逐级套入整份上一代索引。

216–231 的作者冻结、审后四数、六列签词与末签，在 I232 L477–492、D232 L4102–4117 的 /historical_ledger/{批号} 分别可重开。217 启动与全文返回的原时序依 AD217 L189，218 起的先读后 G00 依 AD218 L214。保留 232 作者自身冻结 D232 L30、41 和尾签 L4141。独审后 I232 L60–64、L500–709 及末签 L958 另记。D232 的 R231-01 修补三处分别回 L4127 的 A226/A227/A228 根、旧 D230 L400、D231 L408 及固定 A 原图。I232 L330–350 与 L704、709 是独立结清依据。D232 L32/33 的当时开放状态保留。233 的新首笔与独审后变更只按真实发生追加。

历史 A/YAML 与 B/DOT 原件按 D232 的 /source_versions 和 /retained_historical_graphs 的原别名打开。下表覆盖两种表示所有实格与各三样，给原窗摘要及原结果。真实路径和固定源版本亦在 I232 各原图来源行。冻结索引中的旧字符串与 232 独审新差异并列；B 的坐标以原始箭头与实际属性为准。

| 批 | A 原窗 · SHA | B 原窗 · SHA | 三案 | 各图全部 / 三样 |
| --- | --- | --- | --- | --- |
| 223 | A223.L48-126 · d86f97f6a5ad | B223.L57-145 · c9ff5a3e23fa | N03/N06/N08 | 72/32/40/32 · 27/12/15/12 |
| 224 | A224.L50-128 · 56d37c177e4b | B224.L58-146 · 1e1c6911f992 | C03/C05/C08 | 72/36/36/36 · 27/13/14/13 |
| 225 | A225.L45-123 · 54d0b343006f | B225.L44-132 · 829ada72ed37 | S02/S05/S08 | 72/30/42/30 · 27/11/16/11 |
| 226 | A226.L55-152 · 68fc91667d4b | B226.L52-160 · fe2145bdf024 | P02/P04/P05 | 90/54/36/54 · 30/19/11/19 |
| 227 | A227.L61-187 · 062c80164c8b | B227.L52-186 · 1f4970f19188 | V02/V04/V06 | 120/54/66/81 · 45/25/20/44 |
| 228 | A228.L66-152 · f4ddb727ed82 | B228.L52-141 · e6571adaf476 | V02/V03/V06 | 80/61/19/61 · 30/23/7/23 |
| 229 | A229.L71-199 · 32b41c81618f | B229.L65-207 · 4511a9d1409b | V01/V02/V03 | 120/95/25/125 · 36/29/7/39 |
| 230 | A230.L55-233 · 6cbc25edd492 | B230.L39-220 · 5797ef285347 | V01/V03/V05 | 168/74/94/81 · 42/19/23/22 |
| 231 | A231.L58-186 · 89f72fdff0e0 | B231.L59-190 · d75858b36b36 | V04/V06/V10 | 120/75/45/75 · 36/23/13/23 |
| 232 | A232.L53-211 · 2d9617a111a0 | B232.L38-202 · 1ec613787eeb | V04/V07/V08 | 150/60/90/60 · 45/20/25/20 |

223 补丁的 A224.L132-154 · fd360627b49d、B224.L154-172 · cbf73d19b242 单列，保留原 223、224 本题、补丁本身和合成四种计数。以上一批 232 为例，A 的 summary L32、cases L34、原签 L212、边定义 L35+j，案 i 与边 j 的实格 L52+16(i−1)+j。B 的 summary L32、原签 L35、箭头 L38+11(j−1)，第 i 案属性再加 i，i、j 从 1 起。A 路径 /cells/Vii/Ejj；B 从该箭头实际的 case_Vii 取值。232 已签两图各 150 格，三样 V04/V07/V08 各 45 格。本席重开 150 对实际原格，含零格、端点、实参、实际读写和终点。D232 L37–38、FIRST232 L98–2055、T232/E232 L29–30、M232 L35–36 是各自图根与三样消费入口。相关图的每个样本依案、边、原键、物理行归位。D233 引用旧项时保留版、键、物理行、类型与短指纹；历史未变的明细按上述直接坐标打开。

## 新技术缺口的门槛与独立签署

从本批 ATA 普通值模型推及某一设备实际队列使用，须由 Owner 另授针对指定构建的观察范围，并有同一设备时点的 W75、W76、W78、实际消费者的参数与有类型结果，以及该次相关端口的实际标签类别、槽身份与使用它的直接消费者原证。

233 作者先逐门比较已经开放的 82 条权限、待证范围和重开条件。190 看原 W106/117/118/209 与实际 qc 的长度和时序，191 看 W47/W59 与多扇区计数，192 是任务文件地址/HOB，194 是实际 qc 的协议分派，195 看 W86/119/120 的 sense reporting，196 的 W76/W78 是另一组四种能力入口，197 是 W206，232 是 PCI 根表六参及返回。分别沿上表首发件原根核。能沿用的各归原 ID，只有确有独立缺证才据实首登。新首登引用上一段授权门槛时，将完整实质句按**本合同该独立一行**含尾切片，另登记说明段或宽窗和实际消费键。作者须先冻结 A233 与 B233，再从两份已签图各取三样，缺口首次遇见时建立具名首笔，保存首时、实例、配置、权限、所需同次证据、前门比较、两个阻断作用、各自实际图源和重开条件。D 的文件签时与首时各自实录。无新增时记 0。继续阶段 2 时不观察设备或执行项目。

## 各件产出、实读及实际发表验收

作者实派后只在 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-queue-depth-tags-233/` 新增以下六件。A 与 B 分别签定，若有独立新门作当时首登，之后签 D，再依各件实际依赖签 T、E，最后签 M。先取上游签件的真实行键、原字节和签名，避免时间倒挂。每件仅登记实际使用的固定版本与切片，在同一来源表按别名重开。

| 交付件 | 独立可查的内容 |
| --- | --- |
| MANIFEST.md | M 最后签。实读另五件，给各自 Blob、SHA、实际署名键、签时、A/B 的各三样、D 内两份补正的实键与汇总。公布结果目录、六件、分支双证、startup_selfcheck_quote 与全件 P6。 |
| kernel-ata-queue-depth-tags.md | T 给普通维护者列整数掩码、条件真值、软件普通/保留/范围外标签、固定端口对象和字段写回。十案同表，按组给已签 A/B/D 入口。 |
| facts-and-boundaries.yaml | A 含独立逐句正推的十案、十三边和 130 个有类型格，原来源、逐边逐案汇总、三样及具名实签均可单独重开。 |
| kernel-ata-queue-depth-tags-paths.dot | B 含按结果反推的十案、十三条真实箭头及 130 个案属性，保留方向、零因、写前后与终点。从原 DOT 文本逐边解析。 |
| deferred-findings.yaml | D 列 208 条限定原签和 82 个技术门的直接重开索引，保留 59 初发件。分记 R232-01 四组、R232-02 两份冻结件和授权精确单行、D00-232 独立待审及当时新门。 |
| evidence.md | E 给七个强制源码原引的定义体、实引、含尾字节，重开 A/B 各三样与两份补正的签定来源。逐件确认实际引文、符号和计数。 |

1. X17 核同一 lead 提交的 232 裁定、检查点、303 及远端真实 G04，核后决、在途、锁与当前授权，再另派。各席按 §31 先留本人阅读进度，分段亲读并另次确认 28 项规范、同轮三件和角色实件。作者须完整读同一已发表版 303、232 裁定含内嵌独审与检查点，确认末段后由本人取得首次 G00。压缩首操作只读核实进度、最后完整原生返回、最新后决和真实断点，结果单独返回。各席独立记本人首次证据。
2. G00 核四个完整 ref、父提交、树中全部旧非树对象、实际 233 目标为空、旧笔 STOP_WRITING、零业务写者和唯一原绑定。PR16/17 正文、issue 评论、reviews、inline 核到空页，旧评论四字段分别核原值，精确正项一次、负项零次。231 的 TASK_RELEASE、FIVE_BATCH_HOLD 与 232 的已发 TASK_RELEASE 保留历史正项。本轮回读前不预设 lead 新提交、PR 编号变更、正文或新评论号。
3. G01 按本合同查固定源码、旧原件、关联门与引文。G02 独自归纳 A、B，签定后直接查实际图及各三样，随后按原笔条件办理 D、T、E、M。G03 切实际成品核图方向、坐标、零因、各源窗和末签。两图各 130/59/71/59、三样各 39/21/18/21 是设计侧的检查值。作者独立复算发生不一致即定位实际格与代码，报告差量。独审在作者发表、亲自 G04 并停笔之后重解源码、两图和补正，分别签技术、文档和两项退回及汇总。
4. P9 项 1/2/3/4/5/7/8/9/11/13 分项查公开短版、定义体原引、实有路径和行号、P6、分支/启动原引、真实符号、有界措辞和七个强制槽。P6 在 M 给 verified_claims、quotes_reconfirmed、downgraded_to_inferred 三个实数，逐件列计数，m+k=n。P9 的 6/10/12 在本批为无外部技术主张、无代码差分、常规文件交付，按实际原因记适用性。输入上限是上述五个主要源码文件、两组分支对照、协议三实引、列明的近邻合同与各固定历史 ID 原件，输出上限是六件、十案、两图、七个强制源码槽和分列的两项补正。缺原凭据据实待证，保持 P7。P8 既有冻结件原样存留。项目程序、脚本、预处理、编译、链接、Graphviz、VM、真实 I/O、安全测试及密码分析均在本阶段执行范围以外。项目运行与完整本地 P9 记 NOT_RUN。
5. X17 唯一发表人，依 63 号用 expected-head、force=false。执行发表只增这六件。在 G04 逐项核父、旧树、活动与固定 Contents、API Blob、PR16/17 分页、旧评论原值、唯一新回执及标记。作者本人另次 G04 后具名停笔，独审另派，X17 最后采纳。暂态错误先查该逻辑操作的已成效果，再按 10/20/40 秒及 Retry-After 办，记录前后 head、实际等待/工作、attempt 与读回。未知并行变化回到原笔查证。

各件头列 task_id、track_id、followup_id、record_type、evidence_class、status、produced_by、model_per_owner、本人规范身份与真实 UUID、可见型号/档位、UNATTESTED、date、date_timezone、base_snapshot、inputs_read、open_questions、source_versions、source_ranges。每件实际消费的键给原版本、物理起讫、含尾计量/摘要、类型值、原签。M 的 read_channel 记实际获取渠道，本轮为固定 Git 对象及原生回读。B 头用可解析 DOT 行注释。P1 每件和公开摘要均核私径与连续四十位 hex 命中零。

### 分支与启动原引

本席用完整 refs/remotes/origin/time、refs/remotes/origin/master 及历史检出的 HEAD 分别定位 T、M、H，再从固定对象开原行。两组 T/H 与 M/H 各自四向计数顺序为现行在现版、旧行在旧版、旧行在现版、现行在旧版，每组各 1/1/0/0。在直接 master 已吸收此版本时，必须保留该 ref 和历史 HEAD 两套身份。下表列 JSON 字符串以呈现前导 TAB、原字符与 LF。作者和独审各自重新对照，G00 依自己的发生时点落笔。

| 组 | 固定原行 | 逐字值 | 含尾计量 · SHA | 本席完成比较的上海时刻 |
| --- | --- | --- | --- | --- |
| FLAGS | `a039d9803ade` · [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) | <code>"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"</code> | 42/1/0/1 · cbbe2a0a6613 | 2026-12-26T10:37:10.976722+08:00 |
| FLAGS | `265f8a5a04cd` · [mykernel/scripts/options_flags.cmake L41](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) | <code>"\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\\n"</code> | 42/1/0/1 · cbbe2a0a6613 | 2026-12-26T10:37:10.976722+08:00 |
| FLAGS | `e8e60cd19540` · [mykernel/scripts/options_flags.cmake L40](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) | <code>"\t-m64 -mcmodel=large -fPIE \\\n"</code> | 29/1/0/1 · c507a180ec1d | 2026-12-26T10:37:10.976722+08:00 |
| PANIC | `a039d9803ade` · [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) | <code>"\tthis_cpu = smp_processor_id();\n"</code> | 32/1/0/1 · fbc05cdd7f27 | 2026-12-26T10:37:10.983445+08:00 |
| PANIC | `265f8a5a04cd` · [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) | <code>"\tthis_cpu = smp_processor_id();\n"</code> | 32/1/0/1 · fbc05cdd7f27 | 2026-12-26T10:37:10.983445+08:00 |
| PANIC | `e8e60cd19540` · [mykernel/debug/panic.c L79](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) | <code>"\tthis_cpu = raw_smp_processor_id();\n"</code> | 36/1/0/1 · 274d8814828a | 2026-12-26T10:37:10.983445+08:00 |

M 启动逐字引直接 master 公约 L6，附协议 v2 L22 与重试原句 L74 的对应行并登记版本。后继所用版本按实际 G00 复核。

> 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。

[CONV L6，196/1/0/0 · 35a326e1d050](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/agent-workspace/conventions.md#L6)

> ## P2 · 引文锚定（每条 [VERIFIED] 的最低要求）

[PROTO L22，61/1/0/0 · face5cd8d85d](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22)

> “GitHub暂态异常不因一次失败直接停工；先核远端是否已写成，再按63号间隔重试，通常首次加三次。保持expected-head/force=false；未知并行写入不覆盖。记录实际重试和回读结果，不能把工具缺失推断成没有仓库权限。”

[RETRY L74，289/1/0/0 · 5b7332ae86e9](https://github.com/08822407d/MyOS2/blob/eedaccd8a4c3/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L74)

## 设计席本人阅读与冻结

本人 28 项共 13 段，在原生返回中逐段亲读，另次确认每一段。末段完整返回序号 94，终段确认序号 99，读账 SHA 8dd6d431adfd。以下是本人的固定源和原生返回位置。项目 16 项为 L，MA 正式版为 1.1-r10.359。归档配套按当时已分发的固定件读取。

| 项 | 已读固定版及逻辑文件 | 实际物理行 | 整件 / 切片 SHA | 原生返回序号 |
| --- | --- | --- | --- | --- |
| 1 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | L1–610 | 199d80aca4e3 / 199d80aca4e3 | 34,39,44 |
| 2 | eedaccd8a4c3 · agent-workspace/README.md | L1–52 | 3eacc59b473a / 3eacc59b473a | 44,49 |
| 3 | eedaccd8a4c3 · agent-workspace/conventions.md | L1–63 | 78cf52c177ed / 78cf52c177ed | 49 |
| 4 | eedaccd8a4c3 · agent-workspace/tasks/00-gpt-task-protocol-v2.md | L1–117 | 3a38f239f4a8 / 3a38f239f4a8 | 49 |
| 5 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | L1–108 | 87611ad53e68 / 87611ad53e68 | 49 |
| 6 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md | L1–41 | 9fbdaf9a174b / 9fbdaf9a174b | 49,54 |
| 7 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | L1–45 | 3c4665950f27 / 3c4665950f27 | 54 |
| 8 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | L1–79 | a60f26834a71 / a60f26834a71 | 54 |
| 9 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | L1–68 | 4170527390d2 / 4170527390d2 | 54 |
| 10 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md | L1–58 | e2f8e1ad062d / e2f8e1ad062d | 54 |
| 11 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md | L1–65 | 256e51a561a5 / 256e51a561a5 | 54 |
| 12 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md | L1–68 | 94610f2cbccc / 94610f2cbccc | 54,59 |
| 13 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md | L1–140 | b48ecd092860 / b48ecd092860 | 59 |
| 14 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md | L1–59 | 078c013e797e / 078c013e797e | 59 |
| 15 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md | L1–67 | 15df133f06ce / 15df133f06ce | 59,64 |
| 16 | eedaccd8a4c3 · agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md | L1–122 | 5663f6a293fe / 5663f6a293fe | 64 |
| 17 | 016ab9422da4 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md | L1–17 | 747381e11a89 / 747381e11a89 | 64 |
| 18 | 590e4eb16508 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md | L1–35 | d93ef66c34dc / d93ef66c34dc | 64,69 |
| 19 | 590e4eb16508 · reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md | L1–33 | 2895ff5b585b / 2895ff5b585b | 69 |
| 20 | b234c6c91a2e · current/behavior-guidance-entry.md | L1–49 | b6f90a7ded46 / b6f90a7ded46 | 69 |
| 21 | b234c6c91a2e · agent-guidance/model-registry.md | L1–94 | d028276fd654 / d028276fd654 | 69,74 |
| 22 | 273f02080353 · README.md | L1–44 | 6470d9888f7e / 6470d9888f7e | 74 |
| 23 | 273f02080353 · commands/receive-mnemosyne-handoff.md | L1–86 | 27c9c8ae49f3 / 27c9c8ae49f3 | 74 |
| 24 | 273f02080353 · current/human-approved-spec.md | L186–205 | 6565dda20b88 / 2bdde7d5727a | 74 |
| 25 | 273f02080353 · notes/registries/project-research-display-name-registry-v0.1.md | L445–595 | 44623fc0b5cd / cac638b16b60 | 74,79 |
| 26 | 590e4eb16508 · 07-review-kit.tar.gz!README.md | L1–19 | 2022395d8ee4 / 2022395d8ee4 | 79 |
| 27 | 590e4eb16508 · 07-review-kit.tar.gz!archive/agent-guidance/norm-candidates/README.md | L1–94 | 8a04c2610fe0 / 8a04c2610fe0 | 79 |
| 28 | 590e4eb16508 · 07-review-kit.tar.gz!FULL-RULES.md | L1–572 | c875594cc212 / c875594cc212 | 79,84,89,94 |

| 全文件 | 实际切片 | 切片 SHA | 本席完整返回序号、UTC |
| --- | --- | --- | --- |
| C302 | L1–214 | 715df91d1569 | 135 · 2026-12-26T02:31:01.223Z |
| C302 | L215–434 | 44c3bfb4f0e7 | 140 · 2026-12-26T02:31:03.160Z |
| C302 | L435–579 | c528dfb62df0 | 145 · 2026-12-26T02:31:06.227Z |
| AD231 | L1–259 | f3f27359f118 | 150 · 2026-12-26T02:31:08.119Z |
| AD231 | L260–444 | 053310094282 | 155 · 2026-12-26T02:31:09.911Z |
| AD231 | L445–658 | c697958c2c99 | 160 · 2026-12-26T02:31:11.596Z |
| AD231 | L659–884 | 385b0ff0468d | 165 · 2026-12-26T02:31:13.372Z |
| K231 | L1–181 | 66e564a861ef | 188 · 2026-12-26T02:32:35.917Z |
| I232 | L1–206 | fc846d64aff4 | 193 · 2026-12-26T02:32:38.519Z |
| I232 | L207–378 | 28a411084c8a | 198 · 2026-12-26T02:32:40.028Z |
| I232 | L379–510 | 06584bf6f7f8 | 203 · 2026-12-26T02:32:42.054Z |
| I232 | L511–711 | 443d26549d2d | 208 · 2026-12-26T02:32:43.754Z |
| I232 | L712–855 | f9660d6758d8 | 213 · 2026-12-26T02:32:45.770Z |
| I232 | L856–958 | ac87e98ae2ca | 218 · 2026-12-26T02:32:47.508Z |

本人对 232 实发六件取固定 E 原字节，对照实派、停笔、审稿回单与主线采纳。作者冻结资料与 I232 的后审签词按各自时点引用，设计责任截至本合同及本席自检。后继进入作者工作须另有 X17 的实派和本人首次 G00。

本席签署前 P13 取本人原生 token_count 序号 455，UTC 2026-12-26T02:41:20.809Z，事件行去尾 SHA 2f998d27be51。累计输入 8439811（含缓存 8025363），输出 34969（含推理 4525），合计 8474780。该次输入/缓存/输出/其中推理/合计为 213656/209070/2980/159/216636，截至该事件单次输入峰值 236435，所报窗口 258400。

合同设计签署　MYOS2-LEAD-002-CODEX-DESIGN-233　01a2b02e-b245-7f93-bd66-e38dfd6aa48f　gpt-6.2-astra / max　UNATTESTED　2026-12-26T10:41:59.070238+08:00（上海）。
