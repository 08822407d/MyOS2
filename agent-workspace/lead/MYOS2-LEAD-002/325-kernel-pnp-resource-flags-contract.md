---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PNP-RESOURCE-FLAGS-255
batch: 255
contract_number: 325
phase: 2
record_type: pnp_resource_flags_contract
evidence_class: 固定仓库原字节、普通值、具名独审与发表回执
status: final
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-255
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-255
designer_task_id: 01a2c01b-070f-7b90-b294-e3e9bc981cb6
designer_turn_id: 01a2c01b-0aa6-7401-b535-93ace89f2b00
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-29T12:54:37.204711+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: bb1d67b47a45
previous_release_short12: e0837647b02d
adopted_review_sha256_short12: 2c16d4aae240
owner_order_turn: 01a2bf23-8e6e-7c83-bd01-0322ee910370
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
sole_publisher: MYOS2-A-X18
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X18
design_P6: 0/0/0
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/324-kernel-pcix-read-split-limits-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pci-bridge-bus-numbers253-reviewed-pcix-read-split-limits254.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/kernel-pcix-read-split-limits.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/kernel-pcix-read-split-limits-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
- mykernel/include/linux/kernel/ioport.h
- mykernel/lib/printf/vsprintf.c
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-SPEED-WIDTH-235-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-DEVICE-NUMBER-FIELDS-181-review.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-GPT-ENTRY-EXTENTS-251-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/facts-and-boundaries.yaml
- 254具名独审 2c16d4aae240，含采纳的回执 e1bf8227ac54
- 254作者交回、本人G04与停笔 02157d3de673/116d9dd87b25/899ee684cdc0
- 工作令及本席28项实读账 fcf1c85df1cb
- D254 中以固定首版路径复开的技术根、文档首诊及历史图原窗，逐组取用见正文。
open_questions:
- R253-01 的集合原序及同类内外层语义引用。
- R254-01 的151条首诊及实际后判。
- R254-02 的 A248 末格及64组全量与样。
- D00-253、D00-254按原序独立判闭。
- 104项技术待证及 PnP 描述符真实来源与采用。
---

# 第255批 PnP 资源描述符的标志解释

在固定的 resource.flags 字段中，低八位由总线约定解释。第 255 批用普通给值回答三个问题。怎样从整个类型字段认出 IRQ、DMA、内存或 I/O 描述符？相同的低字节会产生哪些不同的触发标志、传输宽度、速率码或寻址标志？哪些通用位及系统 RAM 修饰仍可独立说明？成品供核对内核资源记录使用。所有输入都是合同给值。

## 发表依据与入口

Owner 在 X18 原轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 授权推进十批，工作令第30、31条、MA 1.1-r10.359 及阶段2适用。254作者 EXEC-114 的首次 G00 在本席所核的2026年12月29日上海12:02:58。执行分支 refs/heads/claude/dazzling-cori-q0dnyt 于 bb1d67b47a45 仅新增六件，唯一父 fdcd684858e9，旧树2848个非树项均保留，新树2854。X18 于12:21:05核执行 G04，同一作者另轮12:22:32实际 G04、12:23:03.412574停笔，PR17 唯一回执8174064220。

本席从 refs/heads/agent/MYOS2-LEAD-002 的 e0837647b02d 开 C324、AD253（含 I253 全文）、K253，并另实读 X18 采纳的 I254。三件和独审各有本席完整原生返回。须保留实际作者、独审、设计与发表人的各自原件和时点。

| 来源 | Blob / SHA短12或读账短签 | 完整行段与本席原生序 |
| --- | --- | --- |
| 28项／13段 | fcf1c85df1cb | 全部逐段确认，末段返回89、第28项末行572 |
| C324 | 04bce91d0e16 / 4d61c59bb5d3 | 1–380@127 |
| AD253 | ba8eed7dcf0a / 0ac91783472b | 1–309@134，310–369@139，370–420@144，421–476@149，477–530@154，531–594@186 |
| K253 | 387469761f78 / 8c0571458e6a | 1–210@186 |
| I254 | 85f86a4534ff / 2c16d4aae240 | 1–232@191，233–309@196，310–385@201，386–455@206，456–493@206 |

本席核对六件原稿、冻结收件、实际检出、提交原字以及执行回读的活动 Contents、固定 Contents、API Blob。超过内联限制的两件以相应捕获的完整字节核回。合6568172字节。下表五数依次为字节、LF、CR、TAB及含尾 SHA-256 短12。

| 件 | 固定文件 / Blob | 含尾五数 | 本设计实际用处 |
| --- | --- | --- | --- |
| M | MANIFEST.md / 3a1d851b2326 | 183334/2416/0/0/a23194b9c9ba | L2238–2248、2290–2303，六件冻结及旧块直接用途 |
| T | kernel-pcix-read-split-limits.md / 1435eb720837 | 194954/2991/0/0/ef6ebac0b165 | L2597–2635、2636–2856，模型边界、十八案及双图格 |
| A | facts-and-boundaries.yaml / c27b5e21bb43 | 316413/2804/0/0/d18be833abaf | cells 的216格、四案原样及各边原定义 |
| B | kernel-pcix-read-split-limits-paths.dot / 0884b986269f | 388310/2787/0/0/13ee5f4d0ec6 | 各有向边 case 属性的216格，独立解码原串 |
| D | deferred-findings.yaml / 04b3cd391ee6 | 2421170/28090/0/0/16c2c8bcc8c2 | 三项退回原键、技术首根、151文档及64组历史图 |
| E | evidence.md / 3d3553992a45 | 3063991/6293/0/192/eb317d32dc66 | 正式41槽及普通14窗、L5642起双图反查、6247–6265的实际补证 |

I254 由 MYOS2-LEAD-002-CODEX-REVIEW-254 于12:40:34.403119签署，原生任务 01a2c009-d2bb-7452-aa65-ddc174e5cb61、本轮 01a2c009-dbe9-7543-9e3f-59e84d429839。X18 于12:41:55.245416采纳。限定技术 PASS_BOUNDED_SOURCE_MODEL、正式 RETURN_DOCUMENTATION，两签分列。作者与独审 P6 均41/41/0，另14个普通窗；本席从两侧格实核每图216/135/81/135、每图原样48/25/23/25。R252-01、R252-02 和 D00-252 已闭。本期入账为150项文档已闭、3项文档开放、104项技术待证，合257；D00集合另计。

本合同随254裁定及检查点同轮由 MYOS2-A-X18 串行发表。三件实际回读后，本窗4/5，本代14/20。255是正常待派批次。作者、独审均待 X18 实派，首次 G00 未取，首项未启动，结果目录未建，业务写者为空，设计席仅交合同。255完成、裁定和326号合同同轮发表回读后才计5/5、15/20，暂停在256作者派发前。封账并核最新后决与在途后，依同一十批令另组办理256至260。260裁定及261合同发表回读后停在261派工前，等待 Owner 新令。仍有任务时于260、280批交接，300批或提前全部完成即止。

每席独立实读28项现行材料、固定发表的325合同及同轮254裁定（含 I254 具名全文）和检查点，逐段确认并保留本人原生返回。作者完成末段和三件后本人首次 G00。遇压缩，首操作只读核本席进度、最后完整返回、断点和最新后决，单独返回后再续。仅现有订阅，X18 可见 gpt-6.3-astra / ultra，作者 gpt-6.2-sol / max，独审及后继设计各 gpt-6.2-astra / max，后台认证均 UNATTESTED。实际署名和原生任务、轮次按该席真实绑定。

## 固定来源与本批增量

| 别名 / 固定仓库路径 | time Blob | direct master Blob | 历史 master Blob |
| --- | --- | --- | --- |
| H / mykernel/include/linux/kernel/ioport.h | 4a2ac2f58b56 | 4a2ac2f58b56 | 4a2ac2f58b56 |
| V / mykernel/lib/printf/vsprintf.c | 7a3786ed49c0 | 7a3786ed49c0 | 7a3786ed49c0 |
| CF / mykernel/scripts/options_flags.cmake | 6019436417ad | 6019436417ad | 69f129d529fe |
| PN / mykernel/debug/panic.c | 2e9d5b195559 | 2e9d5b195559 | a66882bf491d |

完整 ref 依次为 refs/remotes/origin/time @ a039d9803ade、refs/remotes/origin/master @ 265f8a5a04cd、refs/heads/master @ e8e60cd19540。按提交对象及树中路径重取。

H 的 Q21–Q53 是四个 PnP 分组的33个完整宏名。在 e0837647b02d 的主线目录下逐份查260份编号合同正文，这33个整词零命中。三棵固定 mykernel 树分别各33次，均落 H 本身，每个完整名各一处。只对列明的查询范围作此结论。H.L12 界定非汇编范围，L23–30 的结构有 unsigned long flags 和单独的 desc。L78、87、103、116标明四套 PnP 约定；L121–127另列 PCI ROM/PCI 约定。本题对给定来源的资源描述符作限定解释。

H.L225–232的两个帮助函数与 V.L1020–1039、2315–2317的显示分支均在行注释中。它们提供阅读语境。模型从 H 的有效字段与掩码定义求值；寄存器读写、资源申请、IRQ投递、DMA传输、打印结果及系统采用另需原证。

| 完整 ref | CF 活动选项原行及五数 | PN 探针原行及五数 |
| --- | --- | --- |
| refs/remotes/origin/time | L41 -m64 -mcmodel=kernel -fno-pie -fno-pic \ · 42/1/0/1/cbbe2a0a6613 | L79 this_cpu = smp_processor_id(); · 32/1/0/1/fbc05cdd7f27 |
| refs/remotes/origin/master | L41 -m64 -mcmodel=kernel -fno-pie -fno-pic \ · 42/1/0/1/cbbe2a0a6613 | L79 this_cpu = smp_processor_id(); · 32/1/0/1/fbc05cdd7f27 |
| refs/heads/master | L40 -m64 -mcmodel=large -fPIE \ · 29/1/0/1/c507a180ec1d | L79 this_cpu = raw_smp_processor_id(); · 36/1/0/1/274d8814828a |

## 给值、单位与有向边

GIVEN 为8位字节、32位 int 与 unsigned int、64位 unsigned long。在给定域内将 F 当作 unsigned long 资源标志字，所有常量和左移均取固定源表达式及该模型下的类型，位掩码与 F 运算时按通常算术转换。0x80000000 的十六进制无后缀常量在此模型取 unsigned int，提升到 unsigned long 后位31仍为1。各枚举名是模型标签，单个位返回布尔值，类型码和未解释残位使用原始整数。显式记录表达式、模型值类型与单位，尤其宽度标签8、16、32是能力名，8+16是一个离散能力名。

每案有 V0、V1 两个记录，各自有 F 和来源 P。表中列所选记录；选V0时另一份 V1 固定为 PNP / 0x5a5a0117，选V1时另一份 V0 固定为 PCI / 0xa5a5085a。? 表示该次输入未给。另一份记录只作选择对照。F 或 P 缺项时以实际访空位置和未访步骤作证。P=PNP 与 P=PCI 均为普通给值。BUS、REG、OTHER 均无本合同的 PnP 低字节解释。

下表规定12条有向主边。每项定义固定主端点，其他操作数有各自的有向端点和先后序。A 用按位掩码、移位与常量对照。B 从自己所选原字用二进制位的除法和余数、独立枚举表求解。每图的18份输入、12条边和216个结果须能单独解析。B 的键和实际输入不得借用 A 图。

| 边与主端点 | 有序依赖、给定算法与终点值 |
| --- | --- |
| E01 case → view | 读取 selected。返回 V0 或 V1，单位为视图身份。 |
| E02 view → word | 先取 E01，后读本视图 F。缺则停于本图的原始 F 键。记录 resource.flags 的存储类型依据 Q01。 |
| E03 word → type | E02 后取 F & 0x1f00。按完整码0100/0200/0300/0400/0800/1000依次命名 IO/MEM/REG/IRQ/DMA/BUS，其余保留原码并命名 OTHER。返回 [原码,名]。0300 的名字为 REG。 |
| E04 word → octet | E02 后取 F & 0xff，返回0到255的整数。此步还没有赋予总线语义。 |
| E05 type → layout | 先取 E03。IO/MEM/IRQ/DMA 才访问所选记录 P；PNP 返回该类名，已给的其他来源返回 OTHER_ORIGIN，P 缺则访空。REG/BUS/OTHER 直接返回 NO_PNP_LAYOUT 并跳过 P。 |
| E06 layout → irq | E05 命中 IRQ 才取 E04，依 b0…b6 返回 [高边沿,低边沿,高电平,低电平,共享,可选,可唤醒] 七个原标志。多个 true 各自保存。 |
| E07 layout → dma | E05 命中 DMA 才取 E04，依次求 b1:0 宽码及名[8,8+16,16,UNNAMED_3]、b7:6 速码及名[COMPATIBLE,A,B,F]、b2主控、b3字节、b4字。返回[宽码,宽名,速码,速名,主控,字节,字]。码3有值，宽名表示此头未列对应常量。 |
| E08 layout → memory | E05 命中 MEM 才取 E04，b4:3 的0/1/2/3分别为8/16/8+16/32。返回[宽码,宽名,可写b0,可缓存b1,范围长度b2,可映射副本b5,扩展ROM b6,nonposted b7]。 |
| E09 layout → io | E05 命中 IO 才取 E04，返回[16位地址b0,固定b1,稀疏b2]。 |
| E10 layout → residual | 先 E05，再按已选 PnP 类别取 E04。IRQ/DMA/MEM/IO 已列低位掩码依次为7f/df/ff/07。仅在低八位内求未列残位。零也是有类型的结果。 |
| E11 word → generic | 从 E02 的整个 F 依次返回 [PREFETCH,READONLY,CACHEABLE,DISABLED,UNSET,BUSY]，即 b13、14、15、28、29、31。低字节内的相似名只在自己的来源分组解释。 |
| E12 type → ram | 先 E03。非 MEM 返回 NOT_MEM 并跳过扩展位；MEM 再取 E02 并查 b24，未置为 MEM_NO_SYSRAM，已置时返回 [SYSTEM_RAM,b25的DRIVER_MANAGED,b26的MERGEABLE]。声明 Q20 的组合值与 Q03 精确类型判定分别记。 |

对于 E06–E10，缺失 E05 即传播该依赖的首因。E05 有值但不适用相应分组时，本格为 null，登记布局守卫与跳过 E04。受访缺项、守卫不符、未访和静态类型解释各自有原位。每个非空结果正好一个模型 RESULT 事件，null 的事件数为0。类名、false、0及 UNNAMED_3 都是有值。这些事件描述给值求值。

每案规定输入和单图校准如下。结果中的1/0代表 true/false，∅代表 null。分组列只列 E06–E09 中有值的一格，字段按前表原序。通用列恒按 E11 的六个字段排序。

| 案/视图 | P / F十六进制 | E05 | 分组结果 | 残位十六进制 | 通用六位 | RAM | 有值格 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C01/V0 | PNP / 00000400 | IRQ | 0/0/0/0/0/0/0 | 00 | 0/0/0/0/0/0 | NOT_MEM | 9 |
| C02/V1 | PNP / 800004a5 | IRQ | 1/0/1/0/0/1/0 | 80 | 0/0/0/0/0/1 | NOT_MEM | 9 |
| C03/V0 | PNP / 00000800 | DMA | 0/8/0/COMPATIBLE/0/0/0 | 00 | 0/0/0/0/0/0 | NOT_MEM | 9 |
| C04/V1 | PNP / 100008cd | DMA | 1/8+16/3/F/1/1/0 | 00 | 0/0/0/1/0/0 | NOT_MEM | 9 |
| C05/V0 | PNP / 0000089e | DMA | 2/16/2/B/1/1/1 | 00 | 0/0/0/0/0/0 | NOT_MEM | 9 |
| C06/V1 | PNP / 20000863 | DMA | 3/UNNAMED_3/1/A/0/0/0 | 20 | 0/0/0/0/1/0 | NOT_MEM | 9 |
| C07/V0 | PNP / 01000200 | MEM | 0/8/0/0/0/0/0/0 | 00 | 0/0/0/0/0/0 | SYSTEM_RAM/0/0 | 9 |
| C08/V1 | PNP / 8700c2ff | MEM | 3/32/1/1/1/1/1/1 | 00 | 0/1/1/0/0/1 | SYSTEM_RAM/1/1 | 9 |
| C09/V0 | PNP / 00002210 | MEM | 2/8+16/0/0/0/0/0/0 | 00 | 1/0/0/0/0/0 | MEM_NO_SYSRAM | 9 |
| C10/V1 | PNP / 00000208 | MEM | 1/16/0/0/0/0/0/0 | 00 | 0/0/0/0/0/0 | MEM_NO_SYSRAM | 9 |
| C11/V0 | PNP / 000001a5 | IO | 1/0/1 | a0 | 0/0/0/0/0/0 | NOT_MEM | 9 |
| C12/V1 | ? / 000003a5 | NO_PNP_LAYOUT | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 7 |
| C13/V0 | ? / 000010a5 | NO_PNP_LAYOUT | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 7 |
| C14/V1 | PNP / 000005a5 | NO_PNP_LAYOUT | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 7 |
| C15/V0 | PCI / 000002a5 | OTHER_ORIGIN | ∅ | ∅ | 0/0/0/0/0/0 | MEM_NO_SYSRAM | 7 |
| C16/V1 | ? / 000004a5 | ∅ | ∅ | ∅ | 0/0/0/0/0/0 | NOT_MEM | 6 |
| C17/V0 | PNP / ? | ∅ | ∅ | ∅ | ∅ | ∅ | 1 |
| C18/V1 | PNP / 000008a5 | DMA | 1/8+16/2/B/1/0/0 | 20 | 0/0/0/0/0/0 | NOT_MEM | 9 |

固定样 C06、C08、C12、C17。每侧216格，143有值、73空、143结果事件。样本每侧48/26/22/26。两图全数432/286/146/286，样96/52/44/52。C02、C11、C18的低字节同为a5，分别解释为 IRQ、I/O、DMA。C15 的内存码来自 PCI，保留通用位和精确类型，低位四组不取。C06 的 DMA 宽码3与残位20分别有值。C08 两套可缓存/只读/可写原标志按各自位保存。C12/C13 两案 P 缺但 E05 已产生布局值；C16 的 P 实访为空，C17 则首先缺 F。作者和审者分别从原数据重算每一格、原步骤及四案样，校表只作核验。

## 源窗与两路实物

| 槽 | 定义符号或普通用途 | 原位置 | 半开字节 | 含尾五数 |
| --- | --- | --- | --- | --- |
| Q01 | resource.flags | H.L27 | [613,637) | 24/1/0/4/b345ace5280b |
| Q02 | IORESOURCE_BITS | H.L38 | [877,942) | 65/1/0/8/4046ea2852e7 |
| Q03 | IORESOURCE_TYPE_BITS | H.L40 | [943,1007) | 64/1/0/6/ce35fc361827 |
| Q04 | IORESOURCE_IO | H.L41 | [1007,1070) | 63/1/0/8/e0ac6250c9d0 |
| Q05 | IORESOURCE_MEM | H.L42 | [1070,1110) | 40/1/0/7/9a8d964546f3 |
| Q06 | IORESOURCE_REG | H.L43 | [1110,1173) | 63/1/0/8/3a09b3665954 |
| Q07 | IORESOURCE_IRQ | H.L44 | [1173,1213) | 40/1/0/7/7581fd36522c |
| Q08 | IORESOURCE_DMA | H.L45 | [1213,1253) | 40/1/0/7/29f8ca13ca70 |
| Q09 | IORESOURCE_BUS | H.L46 | [1253,1293) | 40/1/0/7/aa0f21868f92 |
| Q10 | IORESOURCE_PREFETCH | H.L48 | [1294,1360) | 66/1/0/7/fc7b12c3a353 |
| Q11 | IORESOURCE_READONLY | H.L49 | [1360,1404) | 44/1/0/6/021b0a092745 |
| Q12 | IORESOURCE_CACHEABLE | H.L50 | [1404,1448) | 44/1/0/5/0e295d82f1a3 |
| Q13 | IORESOURCE_EXT_TYPE_BITS | H.L61 | [1877,1954) | 77/1/0/5/399c588853cf |
| Q14 | IORESOURCE_SYSRAM | H.L62 | [1954,2024) | 70/1/0/7/3c35669ff4f8 |
| Q15 | IORESOURCE_SYSRAM_DRIVER_MANAGED | H.L65 | [2065,2154) | 89/1/0/3/8fec59ef81c6 |
| Q16 | IORESOURCE_SYSRAM_MERGEABLE | H.L66 | [2154,2234) | 80/1/0/5/d9d9f1b7f1aa |
| Q17 | IORESOURCE_DISABLED | H.L70 | [2321,2365) | 44/1/0/6/3a8bf3b049c2 |
| Q18 | IORESOURCE_UNSET | H.L71 | [2365,2436) | 71/1/0/7/3b767d8b1ad0 |
| Q19 | IORESOURCE_BUSY | H.L73 | [2477,2561) | 84/1/0/8/ff39be9fc9ae |
| Q20 | IORESOURCE_SYSTEM_RAM | H.L76 | [2597,2664) | 67/1/0/3/8c17c4f9ff22 |
| Q21 | IORESOURCE_IRQ_HIGHEDGE | H.L79 | [2712,2753) | 41/1/0/3/651f784c701c |
| Q22 | IORESOURCE_IRQ_LOWEDGE | H.L80 | [2753,2793) | 40/1/0/3/58501eb7322c |
| Q23 | IORESOURCE_IRQ_HIGHLEVEL | H.L81 | [2793,2834) | 41/1/0/2/da7d7e5a42a2 |
| Q24 | IORESOURCE_IRQ_LOWLEVEL | H.L82 | [2834,2875) | 41/1/0/3/7895260d0f35 |
| Q25 | IORESOURCE_IRQ_SHAREABLE | H.L83 | [2875,2916) | 41/1/0/2/570cc362b6c2 |
| Q26 | IORESOURCE_IRQ_OPTIONAL | H.L84 | [2916,2957) | 41/1/0/3/6c010ddd7f2a |
| Q27 | IORESOURCE_IRQ_WAKECAPABLE | H.L85 | [2957,3000) | 43/1/0/2/3bb401cb6154 |
| Q28 | IORESOURCE_DMA_TYPE_MASK | H.L88 | [3048,3089) | 41/1/0/2/0d870a1e5cf6 |
| Q29 | IORESOURCE_DMA_8BIT | H.L89 | [3089,3127) | 38/1/0/4/563c8ef3d8fe |
| Q30 | IORESOURCE_DMA_8AND16BIT | H.L90 | [3127,3168) | 41/1/0/2/7bee85f21e4c |
| Q31 | IORESOURCE_DMA_16BIT | H.L91 | [3168,3206) | 38/1/0/3/34ea3c6e04d2 |
| Q32 | IORESOURCE_DMA_MASTER | H.L93 | [3207,3246) | 39/1/0/3/41e0ef560a11 |
| Q33 | IORESOURCE_DMA_BYTE | H.L94 | [3246,3284) | 38/1/0/4/9d25089093d3 |
| Q34 | IORESOURCE_DMA_WORD | H.L95 | [3284,3322) | 38/1/0/4/a87f9338f1db |
| Q35 | IORESOURCE_DMA_SPEED_MASK | H.L97 | [3323,3365) | 42/1/0/2/97eb5fd9d76a |
| Q36 | IORESOURCE_DMA_COMPATIBLE | H.L98 | [3365,3407) | 42/1/0/2/7ef37126d9cf |
| Q37 | IORESOURCE_DMA_TYPEA | H.L99 | [3407,3445) | 38/1/0/3/70f8d197c2e5 |
| Q38 | IORESOURCE_DMA_TYPEB | H.L100 | [3445,3483) | 38/1/0/3/e4f756e3ec75 |
| Q39 | IORESOURCE_DMA_TYPEF | H.L101 | [3483,3521) | 38/1/0/3/26cfecc1dedd |
| Q40 | IORESOURCE_MEM_WRITEABLE | H.L104 | [3576,3648) | 72/1/0/3/7de38f2b2e9f |
| Q41 | IORESOURCE_MEM_CACHEABLE | H.L105 | [3648,3721) | 73/1/0/3/828925aff989 |
| Q42 | IORESOURCE_MEM_RANGELENGTH | H.L106 | [3721,3798) | 77/1/0/3/96826e7f284b |
| Q43 | IORESOURCE_MEM_TYPE_MASK | H.L107 | [3798,3839) | 41/1/0/2/b608b019eb03 |
| Q44 | IORESOURCE_MEM_8BIT | H.L108 | [3839,3877) | 38/1/0/4/eb7aebdc28b6 |
| Q45 | IORESOURCE_MEM_16BIT | H.L109 | [3877,3915) | 38/1/0/3/0bb1119201fe |
| Q46 | IORESOURCE_MEM_8AND16BIT | H.L110 | [3915,3956) | 41/1/0/2/00fc971adf6b |
| Q47 | IORESOURCE_MEM_32BIT | H.L111 | [3956,3994) | 38/1/0/3/f9c294ee80e8 |
| Q48 | IORESOURCE_MEM_SHADOWABLE | H.L112 | [3994,4069) | 75/1/0/3/53ee1720506a |
| Q49 | IORESOURCE_MEM_EXPANSIONROM | H.L113 | [4069,4113) | 44/1/0/2/3caa7824f7fa |
| Q50 | IORESOURCE_MEM_NONPOSTED | H.L114 | [4113,4154) | 41/1/0/2/75cf079b2eb4 |
| Q51 | IORESOURCE_IO_16BIT_ADDR | H.L117 | [4202,4243) | 41/1/0/2/9bc0a77e662f |
| Q52 | IORESOURCE_IO_FIXED | H.L118 | [4243,4281) | 38/1/0/4/1e67bfce8247 |
| Q53 | IORESOURCE_IO_SPARSE | H.L119 | [4281,4319) | 38/1/0/3/a37691187e43 |
| O01 | 非汇编条件与声明 | H.L12–18 | [224,444) | 220/7/0/13/1ba3f77b7b95 |
| O02 | 作者对标志和展示的注释 | H.L32–37 | [719,877) | 158/6/0/6/0a476154ce45 |
| O03 | PnP IRQ 标题 | H.L78 | [2665,2712) | 47/1/0/1/8385598b9ce3 |
| O04 | PnP DMA 标题 | H.L87 | [3001,3048) | 47/1/0/1/b94a58df6efc |
| O05 | PnP 内存标题 | H.L103 | [3522,3576) | 54/1/0/1/665e61720e21 |
| O06 | PnP I/O 标题 | H.L116 | [4155,4202) | 47/1/0/1/4a319c9554eb |
| O07 | PCI ROM/普通 PCI 使用例 | H.L121–127 | [4320,4736) | 416/7/0/18/6a2fbf9399d1 |
| O08 | 注释中的类型帮助函数 | H.L225–232 | [8606,8880) | 274/8/0/10/1e7d1ea06ff2 |
| O09 | 注释中的资源显示分支 | V.L1020–1039 | [26638,27367) | 729/20/0/33/f815ad1b859e |
| O10 | 注释中的 R/r 格式入口 | V.L2315–2317 | [61909,61992) | 83/3/0/4/e2976bfbcec9 |

53个候选仅在 E 的正式引证段引用，每个候选须回到该版、所列符号的定义内部。Q01位于 struct resource 的 H.L23–30 内，其余各自是单条宏定义。逐槽从固定字节抽1–5原行，保留空白及行尾，记录实际字节窗、原文、解释、实用格与回数；缺实证时按规则降级，并从最终六件重数。O 窗只列普通来源。语境、同名枚举、注释、词表命中各保留其原身份。设计席P6为0/0/0。

逐件核来源用途。Q01给 E02 及 E03/E04/E11/E12 对 word 的静态类型依据；Q02定 E04 低八位、E10残位范围；Q03–Q09定 E03 精确类型与分支，E05/E12消耗来自 E03 的结果；Q10–12、Q17–19用于 E11，Q13–16、Q20用于 E12。Q21–27/Q28–39/Q40–50/Q51–53分别是 E06/E07/E08/E09 的掩码、取码及命名依据，E10按所选组重建已列集合。静态候选表与每案真正被选的常量、已给值、布局标题及未到的替代名称分别登记。例如 DMA 宽码3由类型掩码与三名表的有限范围说明；不产生第四个源宏。O01/02为类型适用与作者说明，O03–06定四种命名空间，O07对照其它来源，O08–10是注释语境。

源槽到格的消费关系允许用共享的静态映射加逐格适用例外表示。必须能从任一槽与案边算出属于 A 或 B 的事实、原格和实际反例。每图给出已经取到、取到空、守卫跳过、未选视图、静态类型背景和普通语境的分母；从各件反查 declared/used 及每个原窗的实际用途。不得把「某类常量有定义」、「本格访问原字」、「此案选择某个离散值」合并为一种读事件。

两图数据各自有定义、输入和逐格稳定原键。格保留 case、edge、所选视图、方向、主端点、辅助依赖的本图键和端点、受访顺序/类型/单位/值、首空或首个不满足的守卫、未访项、输出类型和结果事件。格内事件可由本图已冻结的定义和格值还原，须保留重建规则与可复开坐标。DOT 交文本，分别核其属性行、原载荷半开字节窗及反转义后的值；YAML 核实际标量类型、行窗与键。E 从两个冻结实物独立解析，逐格按逻辑 case/edge 配对，核两端、次序、实际取数、空因、事件和全部汇总。比较依据分别指本图当前位置。

## 三个文档成员及两组判闭

继承 I254.L153–176、465–468、476–485 的原诊、次序、成员签和组签，每个成员均须实补、独立取证和具名单签。作者在六件内交修订证据，保持待独审。以真实仓库路径和固定版本复取下列原件，不改历史冻结稿。

**R253-01　集合原序的语义定位。** 首诊 AD253.L238–247（I253.L151–160），首签 c3fe5efc52ba。四组已纠正的外层/内稿依期为235 c147150955a2/a0c5c2dec01d、238 ed77eb4c1c32/9c528ffcb16c、240 9e9a6d1b4485/11b91111cbf7、248 fdf994784d69/be16d6747d0c；统计窗内→外分别为469–681→552–764、551–769→635–853、553–775→637–859、294–534→378–618。各自保留真实仓库 Blob、内稿 Blob、唯一嵌入范围及含尾摘要。本席从 D254 输入序13（数组下标12）的260个用途定位到第259项，及 D254.L10236–10249、28039 的 first_diagnosis[1].source。标注为「I253.D00-253 原序」的 AD253.L248 是单个 LF，外窗[23620,23621)，1/1/0/0/01ba4719c80b。实句是 AD253.L247 / I253.L160，外窗[23236,23620)、内窗[18699,19083)，384/1/0/0/241186430c62。当时成员 R253-01=false。I254续开成员签7a22753ceef8。

255的 D 输入表和该成员实际消费键须同时回到实句，E 由定稿原键反查。逐个复核38期发表来源、21条内外统计窗及260笔用途，区分诊断、判闭条件、成员原序、成员/组署时、首版与最新处置。新增 AD254/I254（发表后按真实提交绑定）同样核嵌入偏移与每个具名用途。外层路径配树中 Blob、内稿身份配独立原字，每个明示语义均能由自己的窗读出，含尾原字相符、同类错位清零时，独审方可签闭。未满足的具体键与需补证据单列。

**R254-01　首诊状态与后判。** I254.L164、467。首签65c32673e911，上海12:37:29.627138。D254.L27889–28039 共151笔；first_status 有145笔「维持已闭」、3笔「本期单签闭合」，其余2笔「本期文档首退」、1笔「首退 OPEN」，逐笔回核全部151。R181-01 初版09e2f34ac907.L192（2644d8b50cdb）明载 OPEN。R251-01、R251-02 在23427e714412.L319、335（9a98ea3aeb46、a8d137294d25）首判 OPEN，后次分别签闭。实际首诊与后期处置各保原字及原署时。首版按日签就保留日期。只有集体正式退回或文字诊断时，分列当时明载的逐项文字、集合语句和有出处的归类；缺单项首签时保留缺项。

每个 ID 交首次固定发表件、仓库路径、Blob、语句/原键/窗口/签者/任务与时刻，另交最近真正裁定的语句、版本和署名，再给当前处置与本件消费坐标。D254 的旧错值作为纠正对照保存；历史原签闭不倒开。另增 R254-01/02 自己的两个真实首次窗口，总文档153。全部151旧字段及两新项从原件可复判、全表首诊与后判各自有证、E 已从 D 定稿反查时才可具名单签闭合。

**R254-02　历史图 A248 的末格。** I254.L166、468。首签fc7c69be7f75，上海12:37:31.989924。D254 输入序223（下标222）L26898–26923 与 L28083 的 A/original_248 只列 A248.L416–699 和 L701。固定执行773ea4f31cef，A248 Blob a9a9365af4a4。前窗实得251/150/101/150。C18.E14 在 L700 [474389,476225)，1836/1/0/0/be8c756c819d，output=null、结果事件0。L701是汇总。本席从实格重算含该行后252/150/102/150；C02/C04/C07/C10 为56/43/13/43。连续 L416–700 的原字窗[6872,476225) 为469353/285/0/0/8df72abbb9c1。

须把补窗写入实际输入和历史图直接消费两处，单列 C18.E14 和它的空因。按各期各图实际布局在声明的实格窗里重解64组，以 case/edge 或该期等价原键核完整集合、最后物理格、总数和原规定样。定义、末括号、汇总各自分账；有声明外实格、重复或缺格须逐组说明。此前64组全数10230/6366/3864/6510，样2622/1738/884/1814。本次另加254两图与其真实样，66组全数10662/6636/4026/6780，原样2718/1788/930/1864。只有修订输入及消费窗真正含末格，64组的全量及规定样均从各自引用的实格可重算、当前两图另列，独审方可签闭。事件数依每个原格式的实际事件定义，保持历史可多于有值格的口径。

**D00-253 与 D00-254。** 253作者冻结 []，I253 首签 R253-01=false / c3fe5efc52ba，组签738e3bb5b847；I254续签 false / 7a22753ceef8，组签 c0e527ebd871。254作者冻结 []，I254首次签序依次 R254-01=false / 65c32673e911、R254-02=false / fc7c69be7f75，组签9c5fe4385905。255独审对三个成员各自先取该项真实补证、当次两图样和本人计量，实签之后才办各组。每组各次重开自己成员签的实际原件字节、规范值和摘要，依原序列本次真假，另取四案样、P13和时间。253组以该一员签闭为闭；254组以两员均签闭为闭。各组独立出据，保留未满足的成员。255作者本期新发现或独审首退以各自真实时点另登，集合与技术门分开计数。

D00-252 已闭。252作者冻结 []，I252 初判两成员 false，各签3a12a56f5ea8、dad8a388982d，组签08f981e2ff32。I253续开61906dcc144e、358d37190638，组签d4d606ae977e。I254依原序签 true/cabdfd3b4e81、true/4a93d2f3ff3b，组签 faed8859d115。252的两组旧窗及用途去重、40处旧真假与两侧各案 E02 类型依据按 I254.L149、151及原 D/E/M 维持已闭；任何直接消费仍列本件出典。

## 原始历史与真实采用的边界

从216到254共39期分别回取作者冻结值和具名审后值。254入审148/3/104/255，出审150/3/104/257。217首 G00 早于规范末段确认，218起先完成实读、再取首 G00。224给223的两组旧图更正及两张原图各自保留。245三成员、246/247各一、248空组、249一、250/251各两的集合按原序原判延续。247作者29/29/0、独审29/28/1、正式子集28/28/0。248–254的 P6 依次36/36/0、22/22/0、16/16/0、9/9/0、31/31/0、19/19/0、41/41/0，普通定位依次1、2、2、11、14、10、14。245–254每期独立全比分别128、504、448、504、432、432、432、432、432、432。236–253的90次分件样8430格，加254五次各96格，共95次8910格。各期的全量、分件签前样、当次作者和独审的实际签分列。

此前80份首次技术执行版本有103根，冻结直接字段1457个、还原首笔字段1455个、原序判据367个。新增 U254-01 在 bb1d67b47a45 的 D254.L27430，[620025,622701)，2676/1/0/0/f2f9bc3bb4de，首笔343b186ec674，作者时刻12:11:13.261406。此根28个冻结直接字段、27个首笔字段、4个有序判据。入255合81个首次执行版本、104根、1485个冻结直接字段、1482个首笔字段、371个原序判据；U252、U253、U254各一个冻结后附首笔摘要。实际首版路径、父树缺位、根键、标量范围及类型须复开。文档153和技术104合257，D00另计。

为每个技术根建立一条直接比较记录。以限定 ID、首次仓库版本/路径、根键/行窗、原签人与时刻、类型化字段及原序判据回源。逐门写旧门独缺的实物、与本题同对象同次时可共用什么、本题仍缺什么；两方向分别判是否满足，保留旧门阻断与本次处置。共同需要“有构建”不足以把两个取证目标合并。例如 U217/U253/U254 的 PCI 功能、头字、能力及采用须各自归属；相同 IRQ 数字或低字节不能把 PCI 与 PnP 原记录绑为同一来源。U227 的固件内存范围若确属同一构建与区间，可比较关联身份；它缺自己的内存类型与消费者，本题另需描述符来源、完整 flags 及实际采用。U218/U252 的 FAT 属性及卷字段无从提供 PnP 描述符。先逐根实比再给本期类别数，254的83不同、20条件共用、0等价仅是前次 PCI-X 口径。

本题只给常规解释。实际使用须 Owner 另授指定活动构建和非敏感只读材料，取得可归属的资源实例、记录时点、flags 类型及原字、来源是 PnP 的直接证据、实际解释者与采用的字段和结果。真实中断投递、DMA工作模式、内存映射与配置均不据这些普通值判定。若全图和104旧根比较以后仍是独立新缺口，发现者另取样与自己的 P13、再取上海时刻首签 MyOS2:255:U255-01；已能归入旧门时沿原门如实留证。本设计未登记新门。

## 六件、复算与签署

后继正式结果目录 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/ 。作者与审者只处理阶段2固定文本、原字节和普通值。作者交六件，均含各自实际输入与元数据。

| 文件 | 验收时从本件直接回开的材料 |
| --- | --- |
| MANIFEST.md | M 末签。逐一回开先冻五件的实际字节、摘要、原签人/时刻、元数据、用途及合计，核本件本次真实比较。 |
| kernel-pnp-resource-flags.md | T 将18案的选择、原值、布局、四类结果、通用位、首空及对照值落在两个冻结实物的对应坐标。明确 REG 与内存/IO 的独立编码，DMA 未命名、残位及系统RAM的适用范围。 |
| facts-and-boundaries.yaml | A 按位掩码独立制作有向事实图。逐案给两份原字和来源、定义/输入键、守卫、类型/单位、实际值与事件。 |
| kernel-pnp-resource-flags-paths.dot | B 独立用商余/枚举求值。每一箭头及辅助依赖有本图键，转义前后可复核。 |
| deferred-findings.yaml | D 逐门实比104根，把153文档首诊、最近实判与处置分别回源。交三个成员的实际修订、两个旧开放组及已闭组的历史。每项用紧凑的本件消费键链接源窗。 |
| evidence.md | E 实际读取冻结 A/B 全部定义和432格、定稿 D 的三个修订键、可用的 T 和当期签前样，头部列冻结版本/摘要和取数范围。53个候选与10个普通定位、真实使用/未选/类型背景及每件计数分别核回。 |

每件 inputs_read 单列自己消费的固定版本、公开仓库路径或具名原件身份、原字段键、行/半开字节段、含尾五数及本件实际使用处。源物件导航、具体语句、标量、内嵌稿和统计窗口各有准确层级。同一文件或窗口可在本件内只登记一次，用短引用给出多处用途。历史记录保留可解的原值类型、原签与首次/最近两处语义行。字段值过大可记原始半开范围与规范值摘要，提供解码和定位规则。按定义＋格值还原阶段样时，每次取样仍须实际打开冻结的 A 与 B，保留当次定位、值/首因与结果摘要。勿把前代的整份索引、原字段全副本或各阶段载荷递归嵌入新件。汇总表均从定稿的最细明细重新计算并相互核对。

A/B 各在独立取数、返回确认与本人 P13 后分别冻结。COMPARE 重新打开两套冻结字节全比432格及104门；如需 FIRST，另次取四案96格。D、T、E、M 每次签前另自冻结实物新读四案96格，并重开本件用到的真实版本。无 FIRST 时作者432+384=816格，确有 FIRST 时432+480=912格。E 只列其签前已冻结者，M 最后检五件，独审自查六件。独审重新独立推导、逐格与定稿对照；每个 R、每个 D00、技术、正式、报告与交回都分开依其证据取得实际原生返回和当时的 P13 再实签。每组重开成员原件。记录每签自己的近次和累计六数、峰值及其累计、上下文限制、原生时间/序号/物理行和短签；新签取真实上海时刻。

P1 查公开原字、结构解码、摘要、公开字段和文件名。P2/P6 依最终六件真实原文、定义范围与引用重数。P3/P4 查三版本及两探针。P5、P7、P8标明源码、给值与真实采用的权限边界，P10记求值次序、存储/表达式类型和单位。P11为本人亲读及复开，P12阶段2，P13为本人原生计量。P9的1/2/3/4/5/7/8/9/11/13限静态文书，6按外引回执，10核原树及新增，12依交付类别；完整本地 P9、项目程序脚本、编译预处理链接、Graphviz、VM、实机、真实 I/O、安全测试及密码分析均 NOT_RUN。

X18 发布前核最新后决、四头、在途、旧树、单父及只新增。发表后逐件核原稿、检出、固定 Git、活动与固定 Contents 及 API Blob，大件以完整原字节校核。PR16/17三类讨论均至空页，正文 UTF-16、评论四字段与精确唯一回执分列。作者本人发表后另轮实际 G04 再停笔。异常按63号规则先核操作是否已生效。

254 执行后 PR17 基账 932/3599（唯一正项/零命中负项）。本次9项正标记为254独审、限定技术、正式退回、两项文档首退、R252两成员与其组签闭，以及255的 TASK_RELEASE。另列98项零命中要求，旧负转正6项，按集合并去重后预计941/3686，以实际 G04 为准。按旧正项逐一排重，255不提前发作者、正式交付或暂停标记。

设计署名 MYOS2-LEAD-002-CODEX-DESIGN-255，原生任务 01a2c01b-070f-7b90-b294-e3e9bc981cb6，本轮 01a2c01b-0aa6-7401-b535-93ace89f2b00，可见 gpt-6.2-astra / max，仅现有订阅，后台认证 UNATTESTED。本人 P6 为0/0/0。签前取数原生序482。本人 P13 六数依次为输入、缓存输入、缓存写入、输出、推理输出、总数。最近 483/484/2026-12-29T04:54:29.372Z/3c113577af35，近次 230387/229848/0/4711/49/235098，累计 8816429/8375606/0/40347/7476/8856776，上下文限 258400。峰值 155/156/2026-12-29T04:43:50.962Z/5f2792f7562d，近次 246566/233523/0/87/0/246653，累计 3102024/2875787/0/4710/710/3106734，上下文限 258400。

上海 2026-12-29T12:54:37.204711+08:00，MYOS2-LEAD-002-CODEX-DESIGN-255。
