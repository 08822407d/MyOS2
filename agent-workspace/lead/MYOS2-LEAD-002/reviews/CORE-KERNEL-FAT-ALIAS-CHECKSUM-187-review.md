---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: adopted_independent_review
produced_by: MYOS2-A-X14
evidence_class: 固定发表回读、独审原件与设计交接
status: final
publication_assignment: MYOS2-A-X14（流程核验、采纳和发表）
model_per_owner: gpt-6.3-astra / ultra
backend_attestation: UNATTESTED
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
source_pin_short12: a039d9803ade
phase: 2
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md
open_questions:
- R187-01，七案及合计的事实件行段待在对应表处补正。
- MyOS2:187:U187-01，活动翻译、整数环境、编译与链接产物待证。
- MyOS2:187:U187-02，实际传入别名、内存槽字段与盘面待证。
- 30 条历史技术待证按原身份和重开条件接续。
followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
role_instances:
  coordinator:
    task_id: 01a22f30-ddbe-7641-aeca-413102bb53f7
    canonical: MYOS2-A-X14
    client_model: gpt-6.3-astra
    client_effort: ultra
    backend_attestation: UNATTESTED
  author:
    task_id: 01a269ce-f2df-7c91-9468-50acad4075a6
    canonical: MYOS2-LEAD-002-CODEX-EXEC-47
    client_model: gpt-6.2-sol
    client_effort: max
    backend_attestation: UNATTESTED
  review:
    task_id: 01a269e0-a7dd-7bf1-a386-f262c0cb1e1b
    canonical: MYOS2-LEAD-002-CODEX-REVIEW-187
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
  design:
    task_id: 01a269eb-d4b3-7641-8930-1eaeefcd83f4
    canonical: MYOS2-LEAD-002-CODEX-DESIGN-188
    client_model: gpt-6.2-astra
    client_effort: max
    backend_attestation: UNATTESTED
author: MYOS2-LEAD-002-CODEX-EXEC-47
independent_review_by: MYOS2-LEAD-002-CODEX-REVIEW-187
successor_design_by: MYOS2-LEAD-002-CODEX-DESIGN-188
published_by: MYOS2-A-X14
reviewed_exec_short12: c7ec472fb901
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_acceptance: RETURN_DOCUMENTATION
author_P6: 8/8/0
independent_recheck_P6: 8/8/0
independent_report_sha256_short12: add4ad286260
designed_contract_sha256_short12: 414671a75c22
D00:
- R187-01
closed_items:
- R186-01
- R186-02
actual_exec_G04: PASS
lead_G04_at_publication: PENDING_POST_PUBLICATION
full_local_P9: NOT_RUN
---

# 第187批独立技术裁定与主线采纳

187 七组 FAT 短别名的两路逐字节结果一致，长槽校验字段写 6 次，短名复制 5 次。R186-01、R186-02 均已判闭。P6 为 8/8/0。有界技术裁定 PASS_BOUNDED_SOURCE_MODEL，正式裁定 RETURN_DOCUMENTATION。R187-01 是七案表和汇总表旁缺少事实件原行，两个表的数值已核回。完整本地 P9 与项目运行为 NOT_RUN。

X14 核对了第187批合同、执行提交 `c7ec472fb901` 的六件冻结成果、作者本人 G04 停笔回执和 MYOS2-LEAD-002-CODEX-REVIEW-187 具名原件，采纳其技术裁定 `PASS_BOUNDED_SOURCE_MODEL` 与正式裁定 `RETURN_DOCUMENTATION`。本批结束时文档未结项为R187-01，本批判闭项为R186-01、R186-02。完整本地 P9 和实际运行待证。

MYOS2-LEAD-002-CODEX-EXEC-47 已完成本人 G04 并 STOP_WRITING。[唯一作者回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7650223504)

技术裁定原文由 MYOS2-LEAD-002-CODEX-REVIEW-187 提交。MYOS2-A-X14 核验版本、署名及范围后采纳。MYOS2-LEAD-002-CODEX-DESIGN-188 提交[后继合同](../258-kernel-ata-identify-capacity-contract.md)。

以下为独审原件，SHA-256 短12 为 `add4ad286260`。

---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-FAT-ALIAS-CHECKSUM-187
record_type: independent_static_technical_review
evidence_class: 固定原字节、Git 引用及提交、两路整数演算、前后两代消费记录和内存对照
authored_by: MYOS2-LEAD-002-CODEX-REVIEW-187
reviewer_task_id: 01a269e0-a7dd-7bf1-a386-f262c0cb1e1b
produced_by: gpt-6.2-astra
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
phase: 2
status: final
contract_designer_task_id: 01a269c0-5ba6-7f91-b808-5fffc6a8201c
reviewed_author_task_id: 01a269ce-f2df-7c91-9468-50acad4075a6
reviewed_author_stop: true
source_pin_short12: a039d9803ade
direct_master_short12: 265f8a5a04cd
historical_master_short12: e8e60cd19540
lead_short12: 0887d2907f15
reviewed_exec_short12: c7ec472fb901
reviewed_exec_parent_short12: a920ec4d1014
read_channel: mixed
read_channel_detail: 本席从 Git 取固定原字节，重取四个完整引用及其提交、两个 PR 正文与全页讨论、正式六件及同轮 lead 三件的固定 Contents。复核发表归档的活动和固定 Contents、API Blob 及作者停笔。
inputs_read:
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/86-user-fat-directory-mutation-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-bitmap186-reviewed-fat-alias187.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ELF-INFO-FIELDS-180-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ERRNO-NAME-LOOKUP-185-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-INTEGER-ROUNDING-177-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PACKED-BCD-174-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-CLASS-DISPATCH-182-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-RTC-CALENDAR-FIELDS-175-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-TTY-POSITIONED-OUTPUT-184-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-WIDE-PRODUCT-SCALING-176-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-errno-name-lookup-185/kernel-errno-name-lookup.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-directory-mutation-57/fat-directory-mutation.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- mykernel/debug/panic.c
- mykernel/fs/fat/namei_vfat.c
- mykernel/include/linux/fs/fat.h
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/include/uapi/linux/msdos_fs.h
- mykernel/scripts/options_flags.cmake
guidance_readback:
  project_documents: 16
  through_work_order_line: 610
  MA: 1.1-r10.359 共用规范 01–14、16 全文 L1–572 与接收配套
  Mne: 本席接收、交接、命名局部
  personal_read_ledger_entries: 28
independent_selfcheck_sha256_short12: 652ef2c61d64
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
reviewed_author_P6: 8/8/0
independent_recheck_P6: 8/8/0
technical_acceptance: PASS_BOUNDED_SOURCE_MODEL
formal_decision: RETURN_DOCUMENTATION
D00:
- R187-01
closed_items:
- R186-01
- R186-02
open_questions:
- R187-01，七案及合计的事实件行段待在对应表处补正。
- MyOS2:187:U187-01，活动翻译、整数环境、编译与链接产物待证。
- MyOS2:187:U187-02，实际传入别名、内存槽字段与盘面待证。
- 30 条历史技术待证按原身份和重开条件接续。
full_local_P9: NOT_RUN
actual_project_runtime: NOT_RUN
graphviz: NOT_RUN
---

## 第 187 批独立裁定

**七案有界技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`，正式文档裁定为 `RETURN_DOCUMENTATION`。** 我判闭 `R186-01` 和 `R186-02`。第 187 批文档未结项只有 `R187-01`。两个维护表的数值和文件头的版本均正确，待补的是相应表旁的事实件原行。[合同 257 的表旁要求](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L302) · [七案表](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L310) · [汇总表](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L328)

独审对象为 `exec@c7ec472fb901`。作者 MYOS2-LEAD-002-CODEX-EXEC-47 于上海时间 18:50:20 完成本人 G04 并停笔，证明摘要为 `27f3d8e2af85`。当时两条 186 文档项均为 OPEN。本席与该批设计、写作及修订分属不同实例。[187 的独立验收边界](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L322) · [作者正式交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7650223504)

### R187-01　两张维护表的事实件原行

合同 L302 要求在主件相应表旁登记原行。主件 L308 给出 `facts-and-boundaries.yaml` 和 `cases, totals, comparisons` 三个键，行段统一指向文件头。逐行检查从 L308 到 L333 的七案表、表前后说明和汇总表，事实件的逐案原行与汇总原行在两处均未列出。文件头 L216–232 有正确的 Blob `9b85d338e083`、SHA-256 短 12 `0f882f9f65e0` 和行段。历史导航表 L336、340–342 则已在表处给出三条 186 原行，覆盖 3/3。[主件取数说明](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L308) · [头部事实件登记](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L216) · [有原行的历史导航](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L336)

判闭条件为在获准的后继补正处，把第 187 批主件七案 L316–322、合计 L332 两个取数位置，就近连到同一已发表事实件的 L195–715、L717–728。按七案键取回对应七段，合计取回十二个字段，分别与主件七行和一行及有界独算一致即可。下表给出七段的实际划分。[事实件逐案](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L195) · [事实件总计](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L717) · [证据件已列出的分案原行](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md#L343)

### 七组别名的独立演算

我从合同 L258–264 取 11 字节输入和长度，从固定 `fat_checksum` 定义重建 A 路。首字节直接赋值，余下十步核对入口、左右移、整数和、窄化及低八位加法进位。B 路从八个零位开始，每轮重排位号并从低到高逐位相加。两路分别读取 77 个输入位置，核对 77 个末态及逐位置进位。A 路左移项上界为 32,640，右移项为 127，整式为 33,022。B 路低八位和上界为 510。[七个原输入](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L258) · [校验定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/fs/fat.h#L235) · [逐步状态的字段顺序](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L145)

| 案 | 事实件原行 | 索引 0 至 10 的八位状态（十六进制） | 发生最高进位的索引 | 长槽终态 (物理槽, id, 校验) | 短槽 |
| --- | --- | --- | --- | --- | --- |
| C01 | L195–237 | `00 00 00 00 00 00 00 00 00 00 00` | 无 | 不适用 | 不适用 |
| C02 | L238–280 | `FE 7E BF 5E 30 96 CC 66 53 D7 2C` | 1, 3, 10 | 不适用 | 不适用 |
| C03 | L281–365 | `41 E2 91 E8 94 6A 55 CA 85 E2 91` | 无 | (0,41,91) | 1 |
| C04 | L366–450 | `42 62 51 C8 84 62 51 C8 84 62 51` | 无 | (0,41,51) | 1 |
| C05 | L451–535 | `41 CE A9 F4 9A 6D D6 8B E5 12 29` | 9 | (0,41,29) | 1 |
| C06 | L536–620 | `4B EA C7 31 DD 3A 9B FE D3 41 F4` | 3, 5, 9 | (0,41,F4) | 1 |
| C07 | L621–715 | `4B EA C7 31 DD 3A 9B FE D3 41 F4` | 3, 5, 9 | (0,42,F4) (1,01,F4) | 2 |

C03 与 C04 的字节和都为 419，索引 0 即分成 41 与 42，最终为 91 与 51。C02 在索引 7 读到零后仍产生 66。C06 与 C07 共享全部十一态，长名长度分别为 13 和 14。按构槽循环递减的序号和按 13 位置独立分组的倒序布局各算一遍，C07 两槽的原序号为 2、1，分组起点为 13、0，终态序号为十六进制 42、01。所有适用案的短槽均逐字节复原其原别名。[主表的两组对照](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L324) · [槽序、偏移和首槽标记](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L164) · [短别名写入](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/fs/fat/namei_vfat.c#L180)

独算合计为 7 案、7 次校验，其中 5 次来自构槽。输入读数 77、初始化 7、递推 70，两路最高进位各 10。长槽校验字段写 6 次，短名复制 5 次共 55 字节，五个构槽结果共 11 槽。两条单独校验案例的槽列均为“不适用”。全部十二项与事实件、主件及证据件的成品合计相同。[事实件合计](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L717) · [主件合计](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L332) · [证据合计](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md#L353)

### 两条 186 补正的判闭

**R186-01 CLOSED。** 单独截取新证据 L299–330，只用节内两条版本行取得旧提交 `a920ec4d1014` 的旧证据与旧主表。分别核出 Blob／SHA-256 短 12 为 `6c56535d70d2/cbbc6866b5a5`、`1b9eac4cf2ee/be7bb96aa731`，原身份均在 L4。旧证据 L817–824 与旧主表 L669–676 的八行案号、读写、三种位数和四个末字为 8/8。L828 对 L682 的十个合计依次为 8、3、5、10、13、13、641、832、191、1，匹配 1/1。L832–834 对 L709–711 的三态连同四字及九个成员位匹配 3/3，另从每组四字复算集合大小 5、251、250。节内记录与两端原物逐值差异 0。[两份旧版本和读数](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md#L305) · [186 原消费表](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/evidence.md#L817) · [186 原主表](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md#L669) · [原判闭条件](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md#L312)

**R186-02 CLOSED。** 先在旧主表 L651–660 独立提取三行，再核旧索引 `M186` 的四个区间 L661–677、678–683、684–702、703–712。覆盖 0/3。新索引补正 L651–660 后覆盖 3/3。我分别打开每条关系两个固定 185 原件，核 `3e453ef865ee` 的文件、原身份和锚点，按 256 原文复核消费角色及用途。缺项、错指、用途差异均为 0。[旧登记四段](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/MANIFEST.md#L438) · [旧主表三行](https://github.com/08822407d/MyOS2/blob/a920ec4d1014/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-bitmap-complement-186/kernel-bitmap-complement.md#L655) · [三条补正及成对固定链接](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md#L693) · [256 原消费关系](https://github.com/08822407d/MyOS2/blob/8a9405be31cf/agent-workspace/lead/MYOS2-LEAD-002/256-kernel-bitmap-complement-contract.md#L261)

| 关系 | 186 原行 | 185 消费端 → 被消费端 | 256 原行 | 恢复用途 |
| --- | --- | --- | --- | --- |
| R185-01.1 | 655 | 证据 L704 → 主件 L508 | 261 | 七例末色及写入、两表长度、十三次查名和分类 |
| R185-01.2 | 656 | 延期 L656 → 主件 L508 | 262 | 七例末色、T07 三笔和两个位置的写入顺序 |
| R185-01.3 | 657 | 延期 L659 → 证据 L704 | 263 | 七例复核摘录、两图版本和边字段 |

### 187 证据件、索引与双图

从新证据的“187 成品取数”单节 L331–570 读取版本表，重算主件、事实件及 DOT 的路径、双摘要、长度和身份行。按本节给出的原行复核七案 7/7、合计 1/1，以及两种载体各 25/25 条图边。内存对照只删正文主件版本行，头部保留，版本核验由 3/3 降为 2/3，正确识别缺主件。另从实际主件反查唯一七行 L316–322、合计 L332、导航 L340–342，再配对索引的三个专用区间及三个关系。真实覆盖分别为 7/7、1/1、3/3。只将索引正文的导航区间末行从 342 缩到 341，主件双摘要及逐条声明均保留，覆盖降到 2/3，准确指出第三行。[三条局部版本](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md#L337) · [索引用途及区间](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md#L673) · [主件导航三行](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum.md#L340)

分别解析 YAML 的节点 L749–772、边 L774–1534 及 DOT 的节点 L177–184、边 L185–209。各有 8 节点、25 边，24 个节点顶层字段和 225 个边顶层字段逐 ID 相同，嵌套值及证据键顺序一致。两侧重复 ID、悬空端点、未解证据键与字段差异均为 0。十条窄化边各载七案，五对长短槽边均回到独算值。四段证据 JSON 单独和实际载体相核为 4/4。[图的物理区间及字段核算](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md#L355) · [YAML 节点及边](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/facts-and-boundaries.yaml#L747) · [DOT 节点及边](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/kernel-fat-alias-checksum-paths.dot#L176)

| 证据边 | YAML / DOT 原行 | 端点和种类 | 取到的值 |
| --- | --- | --- | --- |
| checksum.narrow.01 | 793–840 / 187 | fs.fat.alias_update → fs.fat.alias_retained，source_model | 第 1 次窄化。C02 从 254 经 32894 得 126，低八位最高进位 1。键序 E02、T、U、I257。 |
| c07.long | 1484–1507 / 208 | fs.fat.alias_dispatch → fs.fat.alias_long_slots，source_model | C07 的校验为 F4，槽 0、1 的序号 2、1 标位后为 42、01。键序 I257、E05、E06、E07。 |

### 来源、原字节与待证项

我从每件正文、表、图、签署索引及自检所用的数据反查版本登记，再逐项重取文件。下表按文件与版本计数，同一路径的历史 master、time、实时 master 分开。81 份登记逐一核路径、版本、双摘要、长度、原身份与实存行。另查正文固定链接的来源及锚点覆盖。R187-01 单列为表旁位置缺失。[逐件和原位要求](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L300) · [索引五件的冻结版本](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md#L658)

| 187 成品 | 字节 | Git Blob / SHA-256 短 12 | 实用/登记/缺项/版本身份字段差异 |
| --- | --- | --- | --- |
| MANIFEST.md | 27,385 | `0869a8e9617b / fe1709860831` | 26/26/0/0 |
| kernel-fat-alias-checksum.md | 17,955 | `fabccb98618e / 89134dc7deba` | 16/16/0/0 |
| facts-and-boundaries.yaml | 36,774 | `9b85d338e083 / 0f882f9f65e0` | 6/6/0/0 |
| kernel-fat-alias-checksum-paths.dot | 18,659 | `cfd28cf2a2b0 / a4f5272db77a` | 6/6/0/0 |
| deferred-findings.yaml | 43,125 | `9e1ff679245e / ccc0bdf06a36` | 15/15/0/0 |
| evidence.md | 21,226 | `556269272049 / 9761ef1c8fd2` | 12/12/0/0 |

八个正式引文逐字核过固定源码的物理行、前导 TAB、换行、定义体和对应断言。六件的标签分布为 0、0、0、0、0、8，作者与独审 P6 均为 8/8/0。全部六件与作者公开摘要的 P1 命中数为零。原工作区约定的开工原句在对应版本存在。[八窗原文](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/evidence.md#L571) · [固定窗口合同](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L276)

| 窗 | 源码定义 | 物理行 | 字节/TAB/LF | 原窗 SHA-256 短 12 |
| --- | --- | --- | --- | --- |
| E01 | fat_checksum | L236 | 29/2/1 | `70cf51ef1a58` |
| E02 | fat_checksum | L237–240 | 256/12/4 | `c75a0193ef11` |
| E03 | fat_checksum | L241–242 | 77/5/2 | `b44cc15ec7b8` |
| E04 | MSDOS_NAME | L55 | 54/8/1 | `ae9c85f35349` |
| E05 | vfat_build_slots | L159–161 | 66/2/3 | `5200f67e9cb4` |
| E06 | vfat_build_slots | L164–168 | 140/9/5 | `e5433e27072c` |
| E07 | vfat_build_slots | L175–176 | 50/2/2 | `b84117b4c428` |
| E08 | vfat_build_slots | L180–181 | 59/2/2 | `e098f13f5a06` |

延期件的 14 条历史签闭各自核到原签署，含 186 独审所签 R185-01。30 条继承技术待证的原身份、前提、已知与未知、影响、静态与运行边界及重开条件均可从逐项原行恢复。187 新列 U187-01 的活动翻译与整数环境、U187-02 的实际别名和槽内存及盘面字节，技术待证共 32 条。本批另判闭两条旧文档项。57 的固定历史范围另作标识符检索，lead 的 794 份 Markdown 命中 0，exec 的 572 份 Markdown 命中 57 主件 L39 及证据 L143。[签署及待证原行](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L305) · [187 新待证](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/deferred-findings.yaml#L907) · [57 的检索范围](https://github.com/08822407d/MyOS2/blob/c7ec472fb901/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-alias-checksum-187/MANIFEST.md#L703) · [186 已签闭记录](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BITMAP-COMPLEMENT-186-review.md#L251)

上海时间 18:53:18–18:53:27，本席 GET 四个完整引用及提交，lead、exec、time、direct master 依次为 `0887d2907f15`、`c7ec472fb901`、`a039d9803ade`、`265f8a5a04cd`。exec 单父 `a920ec4d1014` 的 2,446 个旧路径、模式及对象均保全，新增目录六件共 165,124 字节。九个固定 Contents、执行六件的活动与固定 Contents 及 Git Blob、作者冻结字节均核到对应 Git 原物。两 PR 正文和三类讨论读到空页，#16 为 Open/Ready，顶评、评审、行评为 24/1/0。#17 为 Open/Draft，分别为 376/30/0。两 PR 的缓存 base 提交为 `de3bb1df906a`，187 发令与作者正式交付顶评各唯一。[执行提交](https://github.com/08822407d/MyOS2/commit/c7ec472fb901) · [PR 16](https://github.com/08822407d/MyOS2/pull/16) · [PR 17](https://github.com/08822407d/MyOS2/pull/17)

历史配对为 time 和 `e8e60cd19540`。flags L41/L40、panic L79 在各自一侧命中 1 次、对侧 0 次。实时 master 的两个 Blob 分别与 time 相同，两条原句在两头均出现 1 次。实时身份按完整引用、提交及父序核验，树的 149 项工作区来自第一父，1,107 项其余文件来自第二父。完整本地 P9、预处理、编译链接、项目运行、Graphviz、VM、实机和真实 I/O 均为 `NOT_RUN`。[历史与实时分支判据](https://github.com/08822407d/MyOS2/blob/0887d2907f15/agent-workspace/lead/MYOS2-LEAD-002/257-kernel-fat-alias-checksum-contract.md#L315)

独审署名 `MYOS2-LEAD-002-CODEX-REVIEW-187`，实际实例 `01a269e0-a7dd-7bf1-a386-f262c0cb1e1b`，派单可见 `gpt-6.2-astra / max`，后台独立认证 `UNATTESTED`。
