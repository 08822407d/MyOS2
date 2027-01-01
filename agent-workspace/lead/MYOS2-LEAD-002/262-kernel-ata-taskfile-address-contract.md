---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-TASKFILE-ADDRESS-192
record_type: bounded_source_model_successor_contract
evidence_class: 已采纳的 191 具名裁定、固定 Git 原字节、已核对的 GitHub GET 与普通字段模型
authored_by: MYOS2-LEAD-002-CODEX-DESIGN-192
designer_task_id: 01a26f3c-2ed9-79c0-9638-60cf9c5fa448
produced_by: gpt-6.2-astra
client_model: gpt-6.2-astra
client_reasoning_effort: max
model_per_owner: gpt-6.2-astra / max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X15
coordinator_task_id: 01a26a95-55c4-74d2-9dcc-b5e70c61629d
coordinator_model_per_owner: gpt-6.3-astra / ultra
date: '2026-12-13'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
exec_parent_short12: bca848e9ff22
lead_design_base_short12: fd514e880535
direct_master_short12: 265f8a5a04cd
historical_master_short12: e8e60cd19540
status: final
current_stage: 191 REVIEW_ADOPTED / LEAD_PUBLICATION_G04_PENDING
execution_status: PENDING_X15_RELEASE_READBACK_AND_DISPATCH
future_author_assignment: UNASSIGNED
future_author_G00: NOT_TAKEN
future_independent_reviewer: UNASSIGNED
authorized_window:
- 191
- 192
- 193
- 194
- 195
completed_at_design_freeze: 0/5
after_191_and_262_G04: 1/5
stop_before_author: 196
historical_design_counts:
  C12: 9
  C13: 1
  X14: 22
  X15_at_handoff: 0
adopted_191_technical: PASS_BOUNDED_SOURCE_MODEL
adopted_191_formal: RETURN_DOCUMENTATION
adopted_reviewer_task_id: 01a26f2c-6447-7380-8146-0994b018ce37
adopted_review_sha256_short12: bf5ccb9b97eb
adopted_review_original:
  relative_to_contract: reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
  bytes: 30728
  identity_lines:
  - 7
  - 10
  decision_lines:
  - 88
  - 96
  correction_lines:
    R191-01:
    - 175
    - 177
    R191-02:
    - 179
    - 181
  G00_requirement: 从 262 同轮实际提交重新定位原件、身份、原判闭条件、X15 采纳及检查点。
D00:
- R191-01
- R191-02
closed_in_191:
- R190-01
- R190-02
- R190-03
inherited_document_closures: 23
inherited_technical_items: 40
result_directory: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/
six:
- MANIFEST.md
- kernel-ata-taskfile-address.md
- facts-and-boundaries.yaml
- kernel-ata-taskfile-address-paths.dot
- deferred-findings.yaml
- evidence.md
lead_publication_paths:
  review: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md
  checkpoint: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-13-ata-multiple-count191-reviewed-ata-taskfile-address192.md
  contract: agent-workspace/lead/MYOS2-LEAD-002/262-kernel-ata-taskfile-address-contract.md
read_channel: mixed
read_channel_detail: 本人从固定 Git 取源码、治理材料、同轮三件、191 六件，用 GitHub GET 核四个 ref／提交及九件固定 Contents。两 PR 当次正文和三类讨论全部分页与执行发表回读逐项核同。短 SHA 来源为本次固定对象和 API。
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md
- agent-workspace/README.md
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md
- agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md
- mykernel/drivers/ata/libata-core.c
- mykernel/drivers/ata/libata-sff.c
- mykernel/include/linux/drivers/libata.h
- mykernel/drivers/ata/libata.h
- mykernel/include/linux/block/blk_types.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
personal_guidance:
  project_rules: 16
  entries: 28
  last_work_order_line: 610
  MA: MyOS2 采用 1.1-r10.359 的 01–14、16 全文与接收配套
  Mne: 局部接收、命名、交接
  selected_content_ledger_sha256_short12: 49f87d189b90
input_versions:
  I261: agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md | fd514e880535 | Git Blob 45ea815d69e5 | SHA-256 c36e5d9bd5ba | 44228 字节 | 身份 L2、L4、L5、L7、L8、L9、L14 | 取数 261 的逐件来源、图与独审要求 L279–292、原证据、索引与独审条款 L283–292、上批的设备配置字段与输入范围 L239–247、逐件来源与冻结次序 L279–288、此前的六件与独审核法 L279–292、261 既有署名、七批暂停和旧执行基线 L294–302
  R190: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md | fd514e880535 | Git Blob 5c9b2e4223ce | SHA-256 a7b09902a249 | 28564 字节 | 身份 L2、L4、L5、L8、L28 | 取数 190 采纳与所嵌原件起点 L75–94
  K190: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md | fd514e880535 | Git Blob d428ac464ce3 | SHA-256 1696cf70dfa9 | 7974 字节 | 身份 L2、L4、L5、L8、L30 | 取数 190 回读、191 七批停点与原发令 L78–99
  M191: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md | bca848e9ff22 | Git Blob ee2aeae9997a | SHA-256 f7e723a2bb76 | 44112 字节 | 身份 L2、L4、L6、L8、L9、L10 | 取数 191 作者 P6 与阶段状态 L646–650、旧来源登记 L184、旧正文入口 L743、两图原索引中的正确数值 L674–675、191 启动时记录的历史金丝雀、角色与新窗 L749–755
  B191: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md | bca848e9ff22 | Git Blob a1a17d838cdf | SHA-256 a93688109728 | 28092 字节 | 身份 L2、L4、L6、L8、L9、L10 | 取数 191 八案、合计及连续配置 L360–393
  Y191: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml | bca848e9ff22 | Git Blob fb89d8504415 | SHA-256 0675824dbef9 | 112623 字节 | 身份 L1、L3、L5、L7、L8、L9 | 取数 事实证据键 L898–913、C_ID 原锚 L740、事实节点 L1169–1183、事实边 L1185–1201、事实原边 L1195–1196、旧 core 四项登记 L198–201、旧结构、重置两项登记 L261–262、旧长度宏登记 L277
  T191: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot | bca848e9ff22 | Git Blob 642952c8540a | SHA-256 67db02498c69 | 11384 字节 | 身份 L3、L5、L7、L9、L10、L11 | 取数 DOT 节点 L125–139、DOT 边 L140–156、DOT 原边 L150–151
  D191: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml | bca848e9ff22 | Git Blob d4d815625f1d | SHA-256 e15fc8599a69 | 111371 字节 | 身份 L1、L3、L5、L7、L8、L9 | 取数 191 作者交付时的 D00 及历史计数 L272–276、作者原 D00 及三个待审历史记录 L272–350、17 笔历史文档签闭 L351–816、3 笔承接签闭 L817–1075、38 笔历史技术待证 L1076–1918、两项 191 新待证及原状态计数 L1919–1953
  E191: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md | bca848e9ff22 | Git Blob 88d4f8e0cbdd | SHA-256 dbd1a0a2f1f5 | 27417 字节 | 身份 L2、L4、L6、L8、L9、L10 | 取数 旧合并区间实际给出的范围与边 L449–463、事实图版本与字节数 L265–269、DOT 版本与字节数 L279–283、两图的逐栏入口 L451–454、两条示例的八字段和逐键出处 L458–461、旧证据的范围表及八字段示例 L449–461、191 四实参、两个缺省宏和原命令行交叉核单 L407–425、四行交叉核单及有条件长度说明 L411–418、旧 C01 与 C03 的有序用途 L422–425
  C: mykernel/drivers/ata/libata-core.c | a039d9803ade | Git Blob 7a887ba536b6 | SHA-256 024bf7b1c0ed | 14040 字节 | 身份 L83、L97、L110、L126 | 取数 L87–89 三个高位字节各自的宽化、位移与累加 L87–89、L90–92 三个低位字节的位权 L90–92、L101–104 设备低半字节和三个低位字节的位权 L101–104、两种地址解码定义 L83–107、形参、指针来源、选命令和进入重置 L110–117、重置返回后的赋值和发命令调用点 L119–124、调用方局部对象、配置与四实参 L126–143、调用单行及有序四实参 L143、四个有序形参 L110、四个有序实参 L143、48 位与 28 位地址返回表达式 L83–107、两种解码的定义 L83–107、48 位解码及返回值 L83–95、28 位解码及返回值 L97–107、48 位的六个字节贡献 L87–94、28 位的半字节和低 24 位贡献 L101–106
  S: mykernel/drivers/ata/libata-sff.c | a039d9803ade | Git Blob 0b4c4c8e3b9a | SHA-256 d8082b7064f9 | 14870 字节 | 身份 L21、L208、L256 | 取数 L263–266 低三字节和设备字段的四个赋值位置 L263–266、L268–269 先查 LBA48 标志，再查控制地址 L268–269、L273–275 内层分支的三个高位字段赋值 L273–275、四个常规字段及高位赋值条件 L263–275、字段更新定义及两层条件 L256–281、操作表的读函数指针初始化 L36–40、加载函数内的高位字段用途 L220–226、SFF 注释与定义身份 L243–256、常规字段和高位守卫 L263–269、高位赋值所取的三个字段 L273–275、高位取值与分支范围 L268–277
  H: mykernel/include/linux/drivers/libata.h | a039d9803ade | Git Blob 5dc4e0c52afc | SHA-256 6f97920a0ea2 | 72567 字节 | 身份 L75、L504、L529、L587、L1772 | 取数 L512–514 三个具名高位字段的声明类型 L512–514、L518–522 三个低位字段与设备字段的声明类型 L518–522、命令结构和所用字段的声明 L587–613、重置体中的赋值及任务文件初始化 L1772–1788、任务文件结构、字段、类型和别名 L504–529、LBA48 与相邻标志的位号 L74–79、SFF 任务文件函数声明 L1897–1899、字段名、顺序与宽度 L510–524
  I: mykernel/drivers/ata/libata.h | a039d9803ade | Git Blob aeaee12e1274 | SHA-256 38a7e3ab0e98 | 11087 字节 | 身份 L45、L46 | 取数 两个解码函数的原型 L45–46
  K: mykernel/include/linux/block/blk_types.h | a039d9803ade | Git Blob a376f0aed591 | SHA-256 7b9303e8ab77 | 17648 字节 | 身份 L33、L36 | 取数 两个有条件的缺省长度宏 L32–37
  F: mykernel/scripts/options_flags.cmake | a039d9803ade | Git Blob 6019436417ad | SHA-256 67d64e8ae02f | 2658 字节 | 身份 L39、L58 | 取数 构建类型的候选赋值 L16–23、候选 C 选项 L39–51、配置宏所在赋值段 L58–70、time flags L41
  P: mykernel/debug/panic.c | a039d9803ade | Git Blob 2e9d5b195559 | SHA-256 08104a5fa836 | 6472 字节 | 身份 L36 | 取数 time panic L79
  FH: mykernel/scripts/options_flags.cmake | e8e60cd19540 | Git Blob 69f129d529fe | SHA-256 fb42dce04a4a | 2546 字节 | 身份 L38 | 取数 历史 master flags L40
  PH: mykernel/debug/panic.c | e8e60cd19540 | Git Blob a66882bf491d | SHA-256 45f2862ffa29 | 6476 字节 | 身份 L36 | 取数 历史 master panic L79
  FD: mykernel/scripts/options_flags.cmake | 265f8a5a04cd | Git Blob 6019436417ad | SHA-256 67d64e8ae02f | 2658 字节 | 身份 L39、L58 | 取数 direct master flags L41
  PD: mykernel/debug/panic.c | 265f8a5a04cd | Git Blob 2e9d5b195559 | SHA-256 08104a5fa836 | 6472 字节 | 身份 L36 | 取数 direct master panic L79
  G31: agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md | fd514e880535 | Git Blob ddc6117ded77 | SHA-256 199d80aca4e3 | 90690 字节 | 身份 L2 | 取数 普通定位与正式引文分类 L541–549、五批停点和后台分工 L597–610、各席独立接收、实例及回避 L600–610、停笔、独审及同轮发表 L600–610
  PROTO: agent-workspace/tasks/00-gpt-task-protocol-v2.md | fd514e880535 | Git Blob ebb0e304cf48 | SHA-256 3a38f239f4a8 | 10239 字节 | 身份 L4 | 取数 P2 定义体与逐字窗口 L22–32、P6 复核及计数 L55–65、公开标识与引文 L15–32
  G18: agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md | fd514e880535 | Git Blob 4d22d565ab9e | SHA-256 87611ad53e68 | 9294 字节 | 身份 L2 | 取数 逐项接续与重开 L47–62
  G28: agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md | fd514e880535 | Git Blob 9a8b0d039cef | SHA-256 3c4665950f27 | 3392 字节 | 身份 L2 | 取数 同轮发表与后继入口 L27–45
  G63: agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md | fd514e880535 | Git Blob 2dd70d822b3b | SHA-256 a60f26834a71 | 6281 字节 | 身份 L2 | 取数 异常后先核远端效果与回读 L30–69
  G79: agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md | fd514e880535 | Git Blob 3b92828411e5 | SHA-256 4170527390d2 | 6476 字节 | 身份 L2 | 取数 按技术增量合包与独立重验 L41–61
  CONV: agent-workspace/conventions.md | fd514e880535 | Git Blob ca21465d1319 | SHA-256 78cf52c177ed | 6041 字节 | 身份 L1、L6 | 取数 来源出处与输入身份 L50–59、启动自检原句 L6
branch_canary_quotes:
  time:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
  historical:
    flags: "\t-m64 -mcmodel=large -fPIE \\"
    panic: "\tthis_cpu = raw_smp_processor_id();"
  direct:
    flags: "\t-m64 -mcmodel=kernel -fno-pie -fno-pic \\"
    panic: "\tthis_cpu = smp_processor_id();"
startup_selfcheck_quote: 2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。
self_check:
  verified_claims: 0
  quotes_reconfirmed: 0
  downgraded_to_inferred: 0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
graphviz: NOT_RUN
open_questions:
- R191-01 与 R191-02 各待下一独审按固定原件独立签闭。
- 40 笔技术待证沿原 ID 接续。
- 匹配构建、实际任务文件取数条件及消费者时点待证。
---

# 262 号合同　从 ATA 任务文件还原扇区地址

192 要回答两个连在一起的问题。给定任务文件原有的高三字节和一次条件性的字段更新，哪些高位字节留到解码时？同一组字段分别送入 28 位与 48 位函数，各表示哪个扇区地址？本合同给出八组普通值，规定两种独立算法，并要求把 191 的两项出处退回分别交给下一名独审判闭。[四个常规字段及高位赋值条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L263-L275) · [两种地址解码定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L83-L107)

191 的技术裁定为 `PASS_BOUNDED_SOURCE_MODEL`，正式裁定为 `RETURN_DOCUMENTATION`。191 作者 `MYOS2-LEAD-002-CODEX-EXEC-51` 已在执行提交 `bca848e9ff22` 完成本人 G04 并停笔。独审签闭 R190-01、R190-02、R190-03，新增 R191-01、R191-02。作者及独审的 P6 均为 8/8/0。X15 核实并采纳了独审原件。262 设计交回时，X15 为 0/5。191 裁定、262 和检查点同轮发表并完成 G04 后计为 1/5。192 在该回读后由 X15 单独派作者。[191 作者 P6 与阶段状态](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L646-L650) · [191 八案、合计及连续配置](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count.md#L360-L393) · [191 作者唯一交付回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7671380004) · [191 具名裁定及 X15 采纳](reviews/CORE-KERNEL-ATA-MULTIPLE-COUNT-191-review.md)

## 191 的两项补正

两项均从 `exec@bca848e9ff22` 已发表的六件原字节起算。用 `lead@fd514e880535` 的正式 261、190 采纳及检查点复核原规格、上轮身份与原暂停。191 独审原件 30,728 字节，SHA-256 短 12 为 `bf5ccb9b97eb`。原件 L7–10 给出签署人、实例与可见配置，L88–96 给出裁定及开闭清单，L175–177、179–181 分别记录两项退回与判闭条件。192 作者首次 G00 从 262 的**实际发表提交**重新取得同轮三件，以原件字节及摘要定位嵌入起行，分别记录原行、发表物理行、X15 采纳段和检查点入口。作者的 191 延期件保留当时状态。[261 的逐件来源、图与独审要求](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L279-L292) · [190 采纳与所嵌原件起点](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-SECTOR-GEOMETRY-190-review.md#L75-L94) · [190 回读、191 七批停点与原发令](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-12-ata-sector-geometry190-reviewed-ata-multiple-count191-seven-batch-hold.md#L78-L99) · [191 作者交付时的 D00 及历史计数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L272-L276)

### R191-01　让索引的两个入口各自找到双图版本

旧索引 L184 的来源登记与 L743 的正文入口均把版本、范围、示例边合并指向旧证据 L449–463。只取这 15 行，能看到范围与示例边，两个图的四个摘要和两个字节数各命中 0/4、0/2。旧索引 L674–675 的数字另有正确来源。192 的新索引分别在**本件来源登记**与**正文**给出下面四行的直接固定入口。两处均列清对象及所取数据，复核只沿被标明的区间取数。[旧来源登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L184) · [旧正文入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L743) · [旧合并区间实际给出的范围与边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L463) · [两图原索引中的正确数值](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L674-L675)

| 取数项 | 必须直接复得的固定内容 | 原件 |
| --- | --- | --- |
| 191 事实图版本 | 112,623 字节，Git Blob `fb89d8504415`，SHA-256 `0675824dbef9`，均为短 12 | [事实图版本与字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L265-L269) |
| 191 DOT 版本 | 11,384 字节，Git Blob `642952c8540a`，SHA-256 `67db02498c69`，均为短 12 | [DOT 版本与字节数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L279-L283) |
| 实际取数范围 | 事实证据键、节点、边，DOT 节点和边，保持各自文件和区间。若完整加载时解析 C_ID 别名，另定位原锚。 | [两图的逐栏入口](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L451-L454) · [事实证据键](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L898-L913) · [C_ID 原锚](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L740) · [事实节点](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1169-L1183) · [事实边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1185-L1201) · [DOT 节点](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L125-L139) · [DOT 边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L140-L156) |
| 两条样例边 | `count.retain` 取 M01–M06，证据键按 FIXTURE、E01、E02、E03、E04 排列。`count.write` 取 M07、M08，证据键按 E03、FIELD 排列。 | [两条示例的八字段和逐键出处](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L458-L461) · [事实原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L1195-L1196) · [DOT 原边](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/kernel-ata-multiple-count-paths.dot#L150-L151) |

**独立判闭条件。** 独审从补正索引的来源登记独立起步一次，再从正文独立起步一次。每次均回到 191 发表的两个 Blob，重新算 Git Blob、SHA-256、字节数，核 4/4 个摘要和 2/2 个大小。各自按登记范围解析键、15 个节点、17 条边，并在两张图的两条样例边逐项重取 `id,source,target,kind,condition,value_expr,case_ids,evidence_keys`。每条边的有序案集和有序证据键与证据表及固定源窗对齐。两次均满足才可签闭 R191-01。任一取数失败，保留 OPEN 并记录入口、预期数据与实际字节。[旧证据的范围表及八字段示例](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L449-L461) · [原证据、索引与独审条款](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L283-L292)

### R191-02　为七个源码区间分别登记其用途

191 事实件的七行 `uses.data` 使用同一句用途。192 在事实件逐行列出旧物理行、旧用途、固定源码版本、实际取用的数据与区间，再指回四实参交叉核单。下表的“贡献”限定为该段文字所支持的部分。[旧 core 四项登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L198-L201) · [旧结构、重置两项登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L261-L262) · [旧长度宏登记](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/facts-and-boundaries.yaml#L277) · [191 四实参、两个缺省宏和原命令行交叉核单](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L407-L425)

| 旧事实行 | 固定源码 | 该段的实际贡献 |
| --- | --- | --- |
| 198 | [形参、指针来源、选命令和进入重置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110-L117) | 四个形参，dev 到 ap 与内部 qc 的选择，保存 ap、dev，进入重置。 |
| 199 | [重置返回后的赋值和发命令调用点](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L119-L124) | 按序把 *tf、buf、len 写入 qc 的 tf、buf、nbytes，再调用发命令函数。 |
| 200 | [调用方局部对象、配置与四实参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L126-L143) | 调用方建立局部 tf，设置命令、协议与标志，随后在 L143 给出四个实参。 |
| 201 | [调用单行及有序四实参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) | 单行的目标及实参 dev、&tf、(void *)id、SECTOR_SIZE。 |
| 261 | [命令结构和所用字段的声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L587-L613) | 核 buf、ap、dev、tf、sect_size、nbytes 等声明，将登记所称字段定位到其各自物理行。 |
| 262 | [重置体中的赋值及任务文件初始化](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1772-L1788) | 定位计数字段清零、sect_size 设定、ata_tf_init 调用及 result_tf 的两个赋值。 |
| 277 | [两个有条件的缺省长度宏](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/block/blk_types.h#L32-L37) | 分别定位 SECTOR_SHIFT 与 SECTOR_SIZE 的定义守卫和替换式，两个缺省同时生效时长度为 512 B。 |

**独立判闭条件。** 独审逐一裁取表中七个旧登记、七个固定源码区间，在补正事实件逐行对回用途和精确物理行。依 L143 与 L110 重建四对实参与形参、记录每对使用的数据和方向，并由重置体、结构声明、长度宏、返回赋值分别支撑相应列。核前两行的选命令、重置和三次写入的先后。若同义登记合并，保留从七个旧行到新项及核单的可逆对应。七项均能从登记区间直接复得才可签闭 R191-02。该项单独出具判定，R190-02 的具名签闭为既有历史。[四个有序形参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L110) · [四个有序实参](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L143) · [四行交叉核单及有条件长度说明](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L411-L418) · [旧 C01 与 C03 的有序用途](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/evidence.md#L422-L425)

## 任务文件的两种扇区地址

以同一个任务文件对象的普通字段为题给输入。仅在题设已经到达 `ata_sff_tf_read` 相应赋值处且常规字段读数已返回时，投影低三字节、device 和三个 HOB 地址字节。高位字段在两个条件满足时选题给高位读数，其他路径保留入段旧高位。另将投影出的普通字段分别代入两个解码定义。这是本题组合的两步计算。另查类型、函数原型、函数体、操作表初始化各自能支持的结论。两个解码函数的返回值单位为本题的逻辑扇区地址。设备容量、扇区字节数和已观测的读盘结果需要各自证据。[任务文件结构、字段、类型和别名](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L504-L529) · [LBA48 与相邻标志的位号](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L74-L79) · [字段更新定义及两层条件](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L256-L281) · [48 位与 28 位地址返回表达式](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L83-L107) · [两个解码函数的原型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata.h#L45-L46) · [操作表的读函数指针初始化](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L36-L40) · [SFF 任务文件函数声明](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L1897-L1899)

五个检索词依次为 `ata_tf_to_lba`、`ata_tf_to_lba48`、`hob_lbal`、`hob_lbah`、`ata_sff_tf_read`。本席枚举 `lead@fd514e880535` 主线目录的 Markdown/YAML/DOT 809/3/0 件和 `exec@bca848e9ff22` 执行工单目录的 587/383/183 件。五个完整词在两集合均为零行。固定 `time@a039d9803ade` 的 `mykernel/` 下 205 份 .c、632 份 .h 分别为 2、2、4、4、4 行。用 ASCII 字母、数字、下划线界定标识符，按每词每物理行计一次。192 复核这些固定集合、版本、检索口径及所在行，并区分定义、声明、字段消费、表中函数指针和注释。上述计数只描述所读文件集合。对照 191 的多扇区计数确定本批增量。[上批的设备配置字段与输入范围](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L239-L247) · [两种解码的定义](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L83-L107) · [加载函数内的高位字段用途](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L220-L226) · [SFF 注释与定义身份](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L243-L256) · [构建类型的候选赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L16-L23) · [候选 C 选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L51) · [配置宏所在赋值段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L58-L70)

### 八组独立普通值

`flags` 和 `device` 为两个十六进制数字。三个三字节字符串均按高、中、低字段排列。`old_H` 为入段旧高位，`sample_H` 为仅在高位赋值路径上使用的题给读数，`low` 和 `device` 为常规字段题给读数。`ctl_present` 为控制地址是否存在的布尔值。机器件中十六进制输入和固定宽度十六进制输出一律用带引号字符串，拼写、大写和前导零逐字核回本表。布尔量使用 YAML true/false。各案独立。[常规字段和高位守卫](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L263-L269) · [高位赋值所取的三个字段](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L273-L275) · [字段名、顺序与宽度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L510-L524)

| 案 | flags | ctl_present | old_H | sample_H | low | device |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | 00 | true | 000000 | A1B2C3 | 000000 | A0 |
| A02 | 02 | true | 000005 | 112233 | 123456 | E5 |
| A03 | 01 | false | 123405 | 000005 | 123456 | E5 |
| A04 | 01 | true | 123405 | 000005 | 123456 | E5 |
| A05 | 05 | true | 000000 | 800000 | 000001 | F0 |
| A06 | 00 | false | 00000F | 000000 | FFFFFF | FF |
| A07 | 01 | true | FFFFFF | FFFFFF | FFFFFF | 0F |
| A08 | 03 | true | 000010 | 000010 | ABCDEF | F0 |

第一路依固定源码顺序写出标志测试、控制地址测试（真／假／未求值）、高位赋值与各移位或运算，说明三个高位移位前的 u64 转换。第二路独立读取同一行原字符串，以 flags 十进制值除 2 所得余数及布尔列选择高三字节来源，用顺序乘 256 加下一字节或数字串拼接得到地址。用 device 除 16 的余数取得设备低半字节。两路均输出 `ctl_test`、`hob_written`、`high_after`（6 位）、`high_changed`、`lba28`（7 位）、`lba48`（12 位）、`addresses_equal`。地址用大写十六进制字符串，数值相等按整数比较，同时保留十进制 LBA 便于抽核。各路各自从八行重数 `cases, ctl_tests, hob_writes, hob_retains, equal_value_hob_writes, equal_addresses, lba48_over_28bit`，其中最后一项按 48 位值大于 0x0FFFFFFF 计。核查地址低 24 位及 28 位设备半字节、48 位高三个字节的来源。[48 位解码及返回值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L83-L95) · [28 位解码及返回值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L97-L107) · [高位取值与分支范围](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L277)

另做两项小对照。由作者解释 A03 和 A04 中唯一改变的题给条件、两次解码各自是否改变及其原因。另沿用 A02，只将 device 由 E5 换成 25，逐项判断两个地址及高位写入状态。这一行只作对照，单列在八行及其汇总之外。A07 的“发生高位赋值”与“高位值发生变化”从各自条件判定。列出两个地址数值相等的一般条件，以高三字节和设备低半字节的关系证明，并用八案检验。[48 位的六个字节贡献](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L87-L94) · [28 位的半字节和低 24 位贡献](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L101-L106)

### 引文、图与六件

下列八窗各来自具名定义体内部。作者逐窗从固定 Git 原字节提取 1–5 个连续物理行，保留 TAB、LF、空行、括号和原拼写。每一窗只在证据件列一个正式 P2 锚点，并就该窗实际支持的数据写一句断言。独审重新打开原定义核每窗与原断言。声明原型、枚举、操作表和 CMake 作为普通定位来源。合同 P6 为 0/0/0。若作者八窗全数逐字核实，按合同清单六件顺序，正式锚点数为 0/0/0/0/0/8，作者报告 8/8/0。[P2 定义体与逐字窗口](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L22-L32) · [P6 复核及计数](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) · [普通定位与正式引文分类](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L541-L549)

| 窗 | 具名定义 | 固定区间 | 字节/TAB/LF | SHA-256 短 12 | 实际用途 |
| --- | --- | --- | --- | --- | --- |
| E01 | `ata_tf_to_lba48` | [L87–89 三个高位字节各自的宽化、位移与累加](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L87-L89) | 144/3/3 | `805d0079afea` | 三个高位字节各自的宽化、位移与累加 |
| E02 | `ata_tf_to_lba48` | [L90–92 三个低位字节的位权](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L90-L92) | 104/3/3 | `50097608a13c` | 三个低位字节的位权 |
| E03 | `ata_tf_to_lba` | [L101–104 设备低半字节和三个低位字节的位权](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-core.c#L101-L104) | 143/4/4 | `8aef3db4acde` | 设备低半字节和三个低位字节的位权 |
| E04 | `ata_sff_tf_read` | [L263–266 低三字节和设备字段的四个赋值位置](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L263-L266) | 148/8/4 | `9c7883ed1c72` | 低三字节和设备字段的四个赋值位置 |
| E05 | `ata_sff_tf_read` | [L268–269 先查 LBA48 标志，再查控制地址](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L268-L269) | 70/3/2 | `386b79592bad` | 先查 LBA48 标志，再查控制地址 |
| E06 | `ata_sff_tf_read` | [L273–275 内层分支的三个高位字段赋值](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/libata-sff.c#L273-L275) | 126/12/3 | `7550ca183b87` | 内层分支的三个高位字段赋值 |
| E07 | `ata_taskfile` | [L512–514 三个具名高位字段的声明类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L512-L514) | 48/12/3 | `4e919a37ab88` | 三个具名高位字段的声明类型 |
| E08 | `ata_taskfile` | [L518–522 三个低位字段与设备字段的声明类型](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/drivers/libata.h#L518-L522) | 51/16/5 | `413dde007a3d` | 三个低位字段与设备字段的声明类型 |

结果目录为 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-taskfile-address-192/`。六个新文件如下。每件独立登记身份、角色、可见档位、后台认证、日期、来源类别、状态、待证及实际输入。每一项实用来源可在本件内用键复用对象的路径、固定提交、Git Blob、SHA-256 短 12、字节数、原身份物理行。每一处消费给出本处所取的数据名、范围及可直接到达的链接或本件来源键。每个用途都必须能从自己的区间复得。旧批 ID 和本批 ID 各自带批次，引用带别名或 YAML 锚时另列绑定原行，给版本、范围、数值和示例分别命名。[逐件来源与冻结次序](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L279-L288) · [公开标识与引文](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L15-L32) · [来源出处与输入身份](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/conventions.md#L50-L59)

| 成品 | 交付与读回 |
| --- | --- |
| `facts-and-boundaries.yaml` | 七项用途的固定交叉核单。题给原值、两路八行、两套具名计数、最终合计、两项对照及两个解码数值相等的条件。证据键与新图。节点三字段 `id,label,kind`。边八字段 `id,source,target,kind,condition,value_expr,case_ids,evidence_keys`。模型组合边、源码赋值边、声明或操作表入口边区分身份。 |
| `kernel-ata-taskfile-address-paths.dot` | 同一新图的普通文本。给“标志不满足保留”“控制地址缺失保留”“三高字节写入”不同边 ID。两种地址计算各有结果端点。逐边保留有序案集、证据键与两端 ID。纯声明／类型说明的案集为空。 |
| `kernel-ata-taskfile-address.md` | 列出 191 两项补正的位置。八案输入与最终数值、两路及最终七项合计。两项对照、相等条件、来源检索范围与使用边界。链接指向相应成品的实际键或表行。 |
| `deferred-findings.yaml` | 两项 191 文档补正均 OPEN／已补待独审，另按原完整 ID 接续 23 笔已签闭与 40 笔技术待证，登记下述两项 192 技术待证、前提、证据及重开条件。 |
| `evidence.md` | 在两张新图冻结后量测，在本件头部给出各图实际 Git Blob、SHA-256 短 12、字节数和键、节点、边的实际物理范围。列八个 P2 窗、R191-01 已发表两图的版本及两条样例边全字段、R191-02 七项及四实参取数。新图从“控制地址缺失保留”与“三高字节写入”各取一边，在 YAML、DOT 双边原行复读全部八字段、案集和每个证据键的定义。 |
| `MANIFEST.md` | 最后冻结，列另五件的实测版本。来源登记和正文分别直接指向 R191-01 的旧图版本、范围与旧边。对本批新图的版本、取数区间及样例也分别直达。索引列两路及最终七项合计和六件入口。保留 `branch_canary_quotes, startup_selfcheck_quote, read_channel, self_check`。 |

成品复读使用磁盘上最终字节。作者从两种独立读取器（记录名称、版本和模式）的整份 YAML 输入核原字符串、长度、类型和每格原拼写，并从每一路八条明细重数各路合计。逐项比对事实件的两路及最终键、主表和索引各自的两路／最终行。两件若有相等值的锚或复用项，逐一核真实键位置及解析值。图分别用 YAML 解析与 DOT 文本字段解析，核唯一节点／边、字段、端点和有序列表。从分支及输入另外反推各条边的有序案集。最后逐项验证来源登记与正文链接：仅取所登区间，能复得数据名所指的实际值。图版本以原字节实算，索引中的版本、字段与样例边分别指向能给出该数据的物理行。先冻事实与 DOT，再据其字节写证据，最后量测其余五件完成索引。各件避免反向依赖后来成品的摘要。[此前的六件与独审核法](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L279-L292) · [按技术增量合包与独立重验](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md#L41-L61)

## 历史待证、发表和后继作者入口

192 承接的文档 ID 为 `CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-01`、`CORE-KERNEL-ATA-MULTIPLE-COUNT-191::R191-02`。191 作者原 D00 记录 R190 三项待审，随后独审分别签闭。独审原件 L150–163、165–167、169–171 是三笔签闭的具名依据，以实际发表行另行定位。历史已签闭 20 笔取自 191 延期件 17+3 笔，两集合与另签的 R190 三项合成 23 个唯一全 ID。40 笔技术待证按原 38+2 的完整 ID、状态、前提、影响、出处、重开条件传递。`MyOS2:192:U192-01` 等待与固定源匹配的构建配置、头及装入对象，定位实际可用的解码和字段定义。`MyOS2:192:U192-02` 等待同一设备同一命令的任务文件输入、取得高位的条件、入段旧值和真实消费者／时点，才能把一次地址解码对应到设备行为。若本批只增加这两项，技术明细合计 42 个唯一 ID。新作者给两项 R191 各填已做的补正及入口，将签闭留给独审。[作者原 D00 及三个待审历史记录](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L272-L350) · [17 笔历史文档签闭](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L351-L816) · [3 笔承接签闭](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L817-L1075) · [38 笔历史技术待证](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L1076-L1918) · [两项 191 新待证及原状态计数](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/deferred-findings.yaml#L1919-L1953) · [逐项接续与重开](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md#L47-L62)

设计席本人在上海时间 19:51:41 至 19:51:56 用 GitHub GET 重取四个完整 ref 和相应提交对象，固定 Contents 中 261、190 主审、190 检查点与 191 执行六件逐字匹配本地固定 Git。lead、exec、time、direct master 短 12 依次为 `fd514e880535`、`bca848e9ff22`、`a039d9803ade`、`265f8a5a04cd`。PR16 为 Open/Ready，PR17 为 Open/Draft。两 PR 顶评／评审／行评各自读至首空页，计数分别为 28/1/0、384/30/0。PR17 的 191 唯一作者标记命中 1 条。旧 191 七批暂停标记是历史正项。当前五批进度由 Owner 对 191–195 的恢复令和 X15 的实际回读决定。C12、C13、X14 历史首次设计发表数依次为 9、1、22。[191 启动时记录的历史金丝雀、角色与新窗](https://github.com/08822407d/MyOS2/blob/bca848e9ff22/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-multiple-count-191/MANIFEST.md#L749-L755) · [261 既有署名、七批暂停和旧执行基线](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/261-kernel-ata-multiple-count-contract.md#L294-L302) · [191 作者固定回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7671380004)

1. X15 同轮发表 191 的署名独审和采纳、262 合同、检查点，在原 PR17 发令，在原 PR16 导航。lead G04 后记 X15 本窗 1/5，再另派 192 作者。此合同交回时，192 的作者、首次 G00、独审分别为 `UNASSIGNED`、`NOT_TAKEN`、`UNASSIGNED`。预计下一唯一作者编号的交付标记只作发令时零命中检查，须待实际派单绑定实例。195 裁定与 266（196 合同）回读后为 5/5，停在 196 作者派单前。[同轮发表与后继入口](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md#L27-L45) · [五批停点和后台分工](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L597-L610)
2. 各席本人接收工作令至第 31 条 L610、现行 16 项项目规范、MyOS2 已采用的 MA 1.1-r10.359 共用 01–14、16 全文及接收配套、Mne 局部接收与命名和本席实际材料。MA 自身 r11.373 的采用范围属于 MA。作者按第 31 条为 Sol／max，独审与后继设计分别派不同的 Astra／max 实例，记录真实后台任务 ID 与客户端选择、后台认证 `UNATTESTED`，192 独审回避本合同设计者。[各席独立接收、实例及回避](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610)
3. 192 作者本人首次 G00 读取 262 实际发表提交的同轮三件、191 固定执行六件、原始签署与采纳。复核四个完整 ref 及各自提交对象、执行父 `bca848e9ff22` 的 2,476 个非树条目、结果目录为空和单写锁。核 PR16、17 标题正文、两 PR 顶评／评审／行评至各自首空页，核 192 发令唯一及实际绑定作者正式交付标记为零。金丝雀逐字比较固定 time 与历史 source-master `e8e60cd19540` 两处原句（各本侧 1、对侧 0）。实时 direct master 两处分别与 time 同 Blob，实时身份以完整 ref 与提交对象识别。记录这两种对照的原句、地址、方法和时间，P9.7 的实时排他条件据实登记。[time flags](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L41) · [历史 master flags](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/scripts/options_flags.cmake#L40) · [direct master flags](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/scripts/options_flags.cmake#L41) · [time panic](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/debug/panic.c#L79) · [历史 master panic](https://github.com/08822407d/MyOS2/blob/e8e60cd19540/mykernel/debug/panic.c#L79) · [direct master panic](https://github.com/08822407d/MyOS2/blob/265f8a5a04cd/mykernel/debug/panic.c#L79) · [启动自检原句](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/conventions.md#L6)
4. 作者私有 G01–G03 冻结六件、报 P1/P6/逐件来源。X15 核预期父、旧树逐项保留、六件净增和 `force=false` 后在原执行分支发表。遇暂态先查远端真实效果和唯一评论，再依 63 号的间隔恢复。作者本人 G04 核实际提交、活动与固定 Contents、API Blob、旧树、两 PR 全分页及本人唯一交付，随后交回 `READY_FOR_MAINLINE_REVIEW / STOP_WRITING`。独审重算普通值、图、来源与两项历史判闭，分别记录技术判定、正式判定、D00 与下一批收口条件。X15 是唯一协调和发表人。[异常后先核远端效果与回读](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md#L30-L69) · [停笔、独审及同轮发表](https://github.com/08822407d/MyOS2/blob/fd514e880535/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L600-L610)

阶段 2 仅固定文本、原字节及普通值。完整本地 P9、项目程序和脚本、预处理、编译、链接、Graphviz、VM、真实 I/O、安全测试及项目运行状态均为 `NOT_RUN`。独立设计署名 `MYOS2-LEAD-002-CODEX-DESIGN-192`，实例 `01a26f3c-2ed9-79c0-9638-60cf9c5fa448`，可见配置 `gpt-6.2-astra / max`。X15 协调实例 `01a26a95-55c4-74d2-9dcc-b5e70c61629d`，可见配置 `gpt-6.3-astra / ultra`。后台认证 `UNATTESTED`。
