---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250
batch: 250
contract_number: 320
record_type: pcie_sriov_vf_geometry_contract
evidence_class: 固定源码、实发字节、具名原证及普通整数
phase: 2
status: final
produced_by: gpt-6.2-astra
designed_by: MYOS2-LEAD-002-CODEX-DESIGN-250
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-250
designer_task_id: 01a2b8ac-44cf-7893-a1fd-08befde42c9c
designer_turn_id: 01a2ba09-cc9c-7c01-ac67-eaa3bb1dc208
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
date: '2026-12-28T08:44:52.097163+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: bd9bffee224a
previous_release_short12: 22ba66977526
adopted_review_sha256_short12: d107cb277c82
owner_order_turn: 01a2b5da-6da0-7641-858a-1e63906db850
owner_continuation_turn: 01a2ba09-1141-7460-97c5-10ec59e03fc6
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
- agent-workspace/lead/MYOS2-LEAD-002/319-kernel-pcie-resizable-bar-sizes-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-28-pcie-virtual-channel-resources248-reviewed-pcie-resizable-bar-sizes249.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/kernel-pcie-resizable-bar-sizes.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/kernel-pcie-resizable-bar-sizes-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- 28项现规与配套，I249原审及独审自检、提交、两份G04、作者停笔、独审交回与X18采纳、249首笔与五次样本
open_questions:
- R249-01 的五种来源操作须按两图的实访、正反案及传播逐处复核。
- D00-249 单员 false，待前项独签后另据成员记录签集合。
- U249-01 等99个原门维持技术待证。本期实际采用与新门须由实比及另授原证决定。
---

# 320　PCIe SR-IOV 的 VF 数量、候选路由号与页尺寸

给定同一物理功能（PF）的可见配置字，维护者需要分清三个问题。寄存器给出的 VF 数量是否容纳所选序号，给定偏移和步距把该序号投到哪个候选路由号，系统页掩码是否选中了一个受支持的位。本合同把三项放在同一个 PF 上核算。数量、地址、页尺寸各有自己的输入，任何一项缺席都要保留其余可求的结果。

固定 lead 22ba66977526 的 255 份编号合同标题中未见本主题。对既有合同检索 NUM_VF、VF_STRIDE、SUP_PGSIZE、SYS_PGSIZE 的四个完整 PCI_SRIOV 宏名，命中为零。222 的功能坐标、234 的能力头、249 的 REBAR 尺寸可分别作对照。本文的加法模型和位到字节约定仅用于给值题，固定头文件直接证明的是命名字段、偏移、掩码及注释。

## 249 的正式入口

C319、上轮同轮裁定 AD248 及检查点 K248 均取自 22ba66977526。I248 的 554 行在 AD248.L85–638 唯一逐字嵌入，7f8660e241d2。I249 是 REVIEW-249 本人签署的 527 行原审 d107cb277c82，具名任务 01a2b891-fce8-7260-ad8e-5d2e3aaf710e，轮 01a2b892-0ad2-7fe2-9db6-731104387aab。独审原交回 ca9a733d3513 的 adoption_text 为空串，X18 采纳原件 28c2b3e9ede4 实签 2026-12-28T02:03:29.488757+08:00。技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。R247-01 及 D00-247 已分别签闭。R249-01 首开，D00-249 为一员 false。

执行 bd9bffee224a 单父 773ea4f31cef。2818 个原非树对象的路径、模式、类型及对象均在，新增下表六件，共 7682651 字节。每件已读作者原件、归一六件、发表检出、固定提交，并核 X18 和 EXEC-109 各自保存的固定 Contents、活动 Contents 及 API Blob 原字。大件 D 的两种 Contents 各取自己的原始响应。作者首次 G00 上海 00:59:53，X18 执行回读 01:28:54，作者本人回读 01:30:53，停笔 01:34:17。实发评论 8126203678，原请求、响应、直达、作者直达正文相同。

| 件 | Blob | 字节/LF/CR/TAB/SHA短12 | 末签 | 本件直接消费 |
| --- | --- | --- | --- | --- |
| M | a0c96d4d2698 | 165065/8032/0/0/a71888ba8c53 | 86e96d59308b | L1078–1097／0d97193260e7，自检、分件正式数、历史分母和普通窗 |
| T | dc132caefa07 | 118056/6041/0/0/840e2cd9f429 | 2d94a32c3eb1 | L5953–5962／38c0214d8ffc，五个涉退槽的源码与用途 |
| A | d4a0faf71714 | 282372/1400/0/0/34642ebe16b4 | 7c2afd201cf2 | L1152–1164／800526405a9a，图A十二条边的有向定义 |
| B | 67d181cb39eb | 327774/1384/0/0/115d9f2d30f1 | 412ca345ccf7 | L1174–1174／cff973b7dc87，图B第二条真实箭头及其属性定义 |
| D | 80041aa1c29f | 6054844/131147/0/0/ac61c24b327d | 985d6305b9ae | L368–377／67edd6d7dafd，历史分母、作者空集合与当时处置 |
| E | 7b62c227b4a1 | 734540/33474/0/110/d33b402fc0b7 | e1b19b70696a | L26059–26061／ea35f073b772，A侧第一组误判和未访问对照 |

249 图 A 的 216 个案边键与 B 的十二条实际箭头和 216 个案属性逐一解码，方向及有型载荷相合。每图 216/158/58/158，C02、C04、C10、C18 每图 48/38/10/38。每边有值依序 17、16、14、13、13、12、16、12、11、17、9、8。P6 为22/22/0，六件分配0/0/0/0/0/22，2个普通窗另计。247 作者29/29/0，247独审历史29/28/1，核准正式子集28/28/0，248为36/36/0加1个普通窗。各自分母均须保留。

## 本期十二条边

固定 time a039d9803ade，直接 master 265f8a5a04cd，历史 master e8e60cd19540。源 R 为 mykernel/include/uapi/asm-generic/pci_regs.h，三版 Blob 均为 c94ea649681d。源 P 为 mykernel/include/linux/device/pci.h，三版均为 ea7f708f9879。H 是 PF 扩展配置的 32 位原头。b=0x180。本题为可区分的 P0、P1 给 segment=0、7。PF 的 bus/devfn 合作题值 p=(bus×256)+devfn，均以非负整数计算。另一 PF 的相同偏移属于另一对象。

每个标量根都带 PF 身份、相对配置起点的绝对偏移、要求宽度和独立存在性。仅当整个半开区间 [b+off,b+off+w) 落入 [0,lim) 再读该 PF 的该标量。先取寻址与宽度，再取存在性与字节。缺字或不足宽都保留已访问的地址、可取宽度、首个未供位置及直接原因。第二路只拆同一标量的小端字节，不以邻项拼缺字。

标量名按 H、L、I、T、N、O、S、D、U、Y 排列。相对偏移依次为 0、0x08、0x0c、0x0e、0x10、0x14、0x16、0x1a、0x1c、0x20，宽度依次为 4、2、2、2、2、2、2、2、4、4 字节。D 是 VF Device ID 原字。U、Y 是支持页和系统页掩码。题内页码 k 换算为 4096×2^k 字节。地址和页换算分别属题设；R 的字段名、配置偏移直接落在各自原宏。

| 边 | 有向主边 | 有序前提 | 成功载荷与限定 |
| --- | --- | --- | --- |
| E01 | H→头 | H 的全宽、存在、取字 | [ID,version,next] = [H & 0xffff,(H >> 16) & 15,(H >> 20) & 0xffc]，有型整数；next 只报告。 |
| E02 | 头→入口 | E01 有值，然后读取 ID 并与 R723 的 0x10 比较 | 相合得 [F,b]。失败仍消费比较值。传统能力号 0x10 和此扩展头的证据身份各自登记。 |
| E03 | 入口→控制 | E02，L 全宽、存在、取字 | [bool(L&1),bool(L&8),bool(L&16)]，原位依次 VFE、MSE、ARI。三个清位也是完整的有值结果。 |
| E04 | 入口→数量 | E02，然后依次 I、T、N 各自寻址、全宽、存在、取字 | [I,T,N,I<=T,N<=T]。两项比较是给值检查；I、T、N 三个原数分别保留。 |
| E05 | 入口→步距 | E02，先 O 再 S，各按自己的标量规则 | [O,S]。O 为 First VF Offset，S 为 Following VF Stride。 |
| E06 | 入口→设备号 | E02，D 的标量规则 | u16 原字，零值有效。 |
| E07 | 数量→序号域 | E04，然后取得给值非负 j | [j,j<T,j<N]。两个布尔都求值；均为 false 仍有输出。 |
| E08 | 序号域→路由 | E07，依次检 j<T、j<N，然后 E05，再取本 PF 的 p，计算 t=p+O+j×S，检 t<=65535 | [t div 256,t mod 256] 两个普通字节。失败时保留首个失败步骤，超过上限时保留完整 t。 |
| E09 | 控制→候选描述 | E03，VFE 为真，然后 E08，再 E06，最后用同一 F 的段号 | [segment,bus,devfn,DID]。VFE 清位时本边停在该位，E08、E06 本身仍可分别有值。本边仅为题设拼合的候选描述。 |
| E10 | 入口→支持页 | E02，U 的标量规则 | 按升序列出 U 中置位位置 0…31，原掩码零输出 []。 |
| E11 | 入口→系统页 | E02，Y 的标量规则 | 按升序列出 Y 中置位位置 0…31，原掩码零输出 []。 |
| E12 | 支持页→页选择 | 先 E10 再 E11，查系统集合长度 | 系统集合空得 [EMPTY,null,null]，多位得 [MULTI,null,null]。单个 k 根据其是否在支持集合内，得 [SUPPORTED 或 UNSUPPORTED,k,4096×2^k]。三列均有定义。 |

主箭头之外的每个依赖均显式入格。E08 的 E05、E09 的 E08/E06、E12 的 E11 均列输入端点、次序和自己的原键。某条边前提失败，不会取消表中其他边的独立求值。每格保留所需、实访、所得、未访的有序步骤，各步原键、来源类别、坐标、观察值及类型，直接停止、首个源头、输出类型与值和有序事件。成功恰一个结果事件，失败为 output=null、events=[]。空列表、含 null 的有序列表、false、0 都能作为实值消费。图中守卫读取和输出事件分别登记。

## 十八个给值与检查数

所有行从同一默认值各自起算。F=P0，表内 pf 即 p=0x02f8，j=1，lim=0x1c0。H=0x2a010010，L=0x19，I=4，T=8，N=4，O=0x10，S=2，D=0x1234，U=0x15，Y=4。未列标量属于本行 PF；∅ 表示本 PF 的标量没有见证。C04、C18 另给 P0 在相同配置偏移处 U=4、Y=4 作为干扰见证，本行只消费 P1。

| 案 | 相对默认的全部改动 | 有值/缺席 | E08 候选 bus/devfn | E12 页选择 |
| --- | --- | --- | --- | --- |
| C01 | 默认 | 12/0 | [3,10] | ["SUPPORTED",2,16384] |
| C02 | I=0, T=0, N=0, j=0, L=0x0, U=0x0, Y=0x0 | 10/2 | ∅ | ["EMPTY",null,null] |
| C03 | pf=0x2d0, I=1, T=16, N=8, j=7, O=0x3, S=0x8, L=0x1, U=0x1, Y=0x8 | 12/0 | [3,11] | ["UNSUPPORTED",3,32768] |
| C04 | F=P1, j=0, U=0x80000001, Y=0x80000000 | 12/0 | [3,8] | ["SUPPORTED",31,8796093022208] |
| C05 | U=0x5, Y=0x5, L=0x18 | 11/1 | [3,10] | ["MULTI",null,null] |
| C06 | j=4 | 10/2 | ∅ | ["SUPPORTED",2,16384] |
| C07 | I=9, T=8, N=9, j=8 | 10/2 | ∅ | ["SUPPORTED",2,16384] |
| C08 | H=0x2a010015 | 1/11 | ∅ | ∅ |
| C09 | H=∅ | 0/12 | ∅ | ∅ |
| C10 | lim=0x18f | 3/9 | ∅ | ∅ |
| C11 | lim=0x1a0 | 10/2 | [3,10] | ∅ |
| C12 | O=∅ | 9/3 | ∅ | ["SUPPORTED",2,16384] |
| C13 | S=∅ | 9/3 | ∅ | ["SUPPORTED",2,16384] |
| C14 | L=∅ | 10/2 | [3,10] | ["SUPPORTED",2,16384] |
| C15 | D=∅ | 10/2 | [3,10] | ["SUPPORTED",2,16384] |
| C16 | pf=0xfffc, O=0x4, j=0, Y=0x1 | 10/2 | ∅ | ["SUPPORTED",0,4096] |
| C17 | pf=0xfffc, O=0x3, S=0x0, j=0, D=0x0, U=0x1, Y=0x1 | 12/0 | [255,255] | ["SUPPORTED",0,4096] |
| C18 | F=P1, U=∅ | 10/2 | [3,10] | ∅ |

两条计算路径独立。A 从整字掩码、位移、加法与乘法形成有型事实图。B 从小端八位组重建原字，按低字节进位和 j 次步进求坐标，逐字节枚举页位，以连续倍增核页尺度。仅共享题值和规格，分别生成载荷，再从成品重取。每边有值序列 17、16、15、15、13、14、15、9、6、14、14、13。18×12 每图 216/161/55/161，两图 432/322/110/322。指定 C02、C04、C10、C18 每图 48/35/13/35，两图 96/70/26/70。四数依次为格、有值、缺席、结果事件。C10 在 T 的宽度上停，C11 的 U 恰好读足而 Y 不足，C13 已取 O 后 S 缺见证。C16 得 t=65536，C17 得末坐标及零 DID。C04 的位31为 8796093022208 字节。C18 的 E11 有值，E12 在 E10 处止。逐格用实际输入、已访问来源和停因核算上述检查数。

## 源定义、普通定位与本件用途

下表16个正式候选均为 R 的命名宏定义。末列区分当格直接读宏与经已取得的上游值消费；用边并非每案都到达。索引必须从当案真实步骤反查。E 中的正式标签及对应逐字围栏按实际逐条复数；其余件只登记其实际用处。设计席自身没有正式引文声明，设计 P6 为 0/0/0。

| 槽 | 符号 | R行 | 字节/LF/CR/TAB/SHA短12 | 使用边 |
| --- | --- | ---: | --- | --- |
| Q01 | PCI_EXT_CAP_ID | 704 | 55/1/0/3/efa5b88867b2 | E01 |
| Q02 | PCI_EXT_CAP_VER | 705 | 57/1/0/3/8cda69b75d62 | E01 |
| Q03 | PCI_EXT_CAP_NEXT | 706 | 59/1/0/2/68b5e0b14bcd | E01 |
| Q04 | PCI_EXT_CAP_ID_SRIOV | 723 | 72/1/0/3/932d064c26ef | E02 |
| Q05 | PCI_SRIOV_CTRL | 944 | 51/1/0/4/6af679f53c74 | E03 |
| Q06 | PCI_SRIOV_CTRL_VFE | 945 | 52/1/0/3/d554c83dd9e1 | E03/E09 |
| Q07 | PCI_SRIOV_CTRL_MSE | 948 | 65/1/0/3/95635bd17cab | E03 |
| Q08 | PCI_SRIOV_CTRL_ARI | 949 | 64/1/0/3/a21ee28c06fe | E03 |
| Q09 | PCI_SRIOV_INITIAL_VF | 952 | 53/1/0/3/121674dde0e9 | E04 |
| Q10 | PCI_SRIOV_TOTAL_VF | 953 | 49/1/0/3/9438c3992ec7 | E04/E07 |
| Q11 | PCI_SRIOV_NUM_VF | 954 | 51/1/0/3/d42ad54566f2 | E04/E07 |
| Q12 | PCI_SRIOV_VF_OFFSET | 956 | 56/1/0/3/ecfb073c9c9e | E05/E08 |
| Q13 | PCI_SRIOV_VF_STRIDE | 957 | 60/1/0/3/8ebfbc3c2b39 | E05/E08 |
| Q14 | PCI_SRIOV_VF_DID | 958 | 50/1/0/3/233872b04d65 | E06/E09 |
| Q15 | PCI_SRIOV_SUP_PGSIZE | 959 | 62/1/0/3/4d94ed42c8a4 | E10/E12 |
| Q16 | PCI_SRIOV_SYS_PGSIZE | 960 | 58/1/0/3/7e9e8dd4fbc4 | E11/E12 |

O01 是 P.L249–251 的注释定位 183/3/0/4/28ed1edfc934，用于 bus/devfn 表示的文字对照。O02 是 P.L2455–2456 的注释声明 106/2/0/2/81ea30b2cd7b，用于区分两个查询名称与实际调用证据。O01 的文字帮助解释高低字节，O02 不直接为任一算格提供原值。本题的路由公式和页尺度要指向本合同实质句。在固定 mykernel 跟踪树对 16 个正式名和两窗内 4 个名字逐词查三版，各得2份文件23行，16条宏定义、7条注释。使用方若扩大搜索须实报新范围。

头部三个取值定义，R.L704–706，含尾 171/3/0/8/6df8a6c75e8d。

~~~text
	#define PCI_EXT_CAP_ID(header)		(header & 0x0000ffff)
	#define PCI_EXT_CAP_VER(header)		((header >> 16) & 0xf)
	#define PCI_EXT_CAP_NEXT(header)	((header >> 20) & 0xffc)
~~~

扩展 ID，R.L723–723，含尾 72/1/0/3/932d064c26ef。

~~~text
	#define PCI_EXT_CAP_ID_SRIOV	0x10	/* Single Root I/O Virtualization */
~~~

控制字至系统页字段，R.L944–960，含尾 986/17/0/52/afdb8e2f4bef。

~~~text
	#define PCI_SRIOV_CTRL		0x08	/* SR-IOV Control */
	#define  PCI_SRIOV_CTRL_VFE	0x0001	/* VF Enable */
	#define  PCI_SRIOV_CTRL_VFM	0x0002	/* VF Migration Enable */
	#define  PCI_SRIOV_CTRL_INTR	0x0004	/* VF Migration Interrupt Enable */
	#define  PCI_SRIOV_CTRL_MSE	0x0008	/* VF Memory Space Enable */
	#define  PCI_SRIOV_CTRL_ARI	0x0010	/* ARI Capable Hierarchy */
	#define PCI_SRIOV_STATUS	0x0a	/* SR-IOV Status */
	#define  PCI_SRIOV_STATUS_VFM	0x0001	/* VF Migration Status */
	#define PCI_SRIOV_INITIAL_VF	0x0c	/* Initial VFs */
	#define PCI_SRIOV_TOTAL_VF	0x0e	/* Total VFs */
	#define PCI_SRIOV_NUM_VF	0x10	/* Number of VFs */
	#define PCI_SRIOV_FUNC_LINK	0x12	/* Function Dependency Link */
	#define PCI_SRIOV_VF_OFFSET	0x14	/* First VF Offset */
	#define PCI_SRIOV_VF_STRIDE	0x16	/* Following VF Stride */
	#define PCI_SRIOV_VF_DID	0x1a	/* VF Device ID */
	#define PCI_SRIOV_SUP_PGSIZE	0x1c	/* Supported Page Sizes */
	#define PCI_SRIOV_SYS_PGSIZE	0x20	/* System Page Size */
~~~

功能号文字对照，P.L249–251，含尾 183/3/0/4/28ed1edfc934。

~~~text
	// #define PCI_DEVID(bus, devfn)	((((u16)(bus)) << 8) | (devfn))
	// /* return bus from PCI devid = ((u16)bus_number) << 8) | devfn */
	// #define PCI_BUS_NUM(x) (((x) >> 8) & 0xff)
~~~

两个查询名称，P.L2455–2456，含尾 106/2/0/2/81ea30b2cd7b。

~~~text
	// int pci_iov_virtfn_bus(pci_dev_s *dev, int id);
	// int pci_iov_virtfn_devfn(pci_dev_s *dev, int id);
~~~

每个槽在 E 留版本、Blob、定义边界、原行、含尾五数、原文围栏及 T 的实用行。两图分别给定义键/行及所有案的实际使用和未访行，指向有型格；直接寻址与宽度守卫、取到值、比较和产出五种用途分别说明。上游投影到下游时给中介键，不能把下游访问计作重新取寄存器。无关或未达时保存真实空映射或原因。Q05 在 L 的宽度检查阶段即已用于定位，Q06 在 E09 判断 VFE 时即使清位也使用已得 E03 值，Q09…Q11 依次定位 I/T/N，一旦早停不虚列后项。两次投影的真类型不得用标签代替。

## R249-01 的二十处原证

具名首诊 56f88fdd0e1f 指向 C319.L97、101–112、147、231、238–239、I249.L147–174、506、519。原图的值及事件通过限定技术核验。E249 的 source_quote_index 内，五个命名操作已访问的案数与 consumed 实记数各侧依次为 17/16、16/14、16/13、12/9、18/17。原题 R 的 Q04=L728、Q05=L1003、Q07=L1005、Q08=L1006、Q13=L78。五个定位均取自本期所用源 R，实际原宏和两侧 E 的第一对原始误列见下。

~~~text
	#define PCI_EXT_CAP_ID_REBAR	0x15	/* Resizable BAR */
	#define PCI_REBAR_CAP		4	/* capability register */
	#define PCI_REBAR_CTRL		8	/* control register */
	#define  PCI_REBAR_CTRL_BAR_IDX		0x00000007  /* BAR index */
	#define PCI_HEADER_TYPE				0x0e	/* 8 bits */
~~~

E249.L26059–26061 原窗 65/3/0/0/ea35f073b772；B 侧相同三行在 L26284–26286，原签 ea35f073b772。下列是 A 侧实际字节。

~~~text
          unused:
            C12: id=REBAR
            C13: E01
~~~

A249.L1311 与 B249.L1186 的 C12/E02 各保留本侧编码，两个原格首次直接窗口如下。E01 已得 [2,1,672]，下一检查的 observed=2 与 Q04 的 0x15 不合。C13/E02 在上游 E01 处止，A.L1324／15063020b61c，B.L1187／87476f83f812。C13 未访问 Q04，C12 已访问而没有结果事件。

~~~text
    E02: {"case":"C12","edge":"E02","function":"F0","direction":["header","base"],"output_type":"offset","quote_slots":["Q04"],"projection":"id == 0x15；保留 b 和 F","case_origin":["C319",120,135],"edge_origin":["C319",102],"visited":[{"check":"E01","passed":true,"observed_type":"list","observed":[2,1,672],"source":{"case":"C12","edge":"E01","function":"F0"}},{"check":"id=REBAR","passed":false,"observed_type":"int","observed":2,"source":{"case":"C12","function":"F0","contract":"C319","source":"E01","slot":"Q04"}}],"obtained":[{"check":"E01","type":"list","value":[2,1,672],"source":{"case":"C12","edge":"E01","function":"F0"}}],"first_stop":{"check":"id=REBAR","cause":"CAPABILITY_ID_DIFFERENT","earliest_origin":{"edge":"E02","check":"id=REBAR","cause":"CAPABILITY_ID_DIFFERENT","function":"F0"}},"unvisited":[],"selected_register_definition":null,"output":null,"events":[]}
~~~

~~~text
    case_C12="{\"case\":\"C12\",\"edge\":\"E02\",\"function\":\"F0\",\"direction\":[\"header\",\"base\"],\"output_type\":\"offset\",\"quote_slots\":[\"Q04\"],\"projection\":\"id == 0x15；保留 b 和 F\",\"case_origin\":[\"C319\",120,135],\"edge_origin\":[\"C319\",102],\"visited\":[{\"check\":\"E01\",\"passed\":true,\"observed_type\":\"list\",\"observed\":[2,1,672],\"source\":{\"case\":\"C12\",\"edge\":\"E01\",\"function\":\"F0\"}},{\"check\":\"id=REBAR\",\"passed\":false,\"observed_type\":\"int\",\"observed\":2,\"source\":{\"case\":\"C12\",\"function\":\"F0\",\"contract\":\"C319\",\"source\":\"E01\",\"slot\":\"Q04\"}}],\"obtained\":[{\"check\":\"E01\",\"type\":\"list\",\"value\":[2,1,672],\"source\":{\"case\":\"C12\",\"edge\":\"E01\",\"function\":\"F0\"}}],\"first_stop\":{\"check\":\"id=REBAR\",\"cause\":\"CAPABILITY_ID_DIFFERENT\",\"earliest_origin\":{\"edge\":\"E02\",\"check\":\"id=REBAR\",\"cause\":\"CAPABILITY_ID_DIFFERENT\",\"function\":\"F0\"}},\"unvisited\":[],\"selected_register_definition\":null,\"output\":null,\"events\":[]}",
~~~

| 槽/案/边 | A原格行/签 | E 的A误列行/签 | B原格行/签 | E 的B误列行/签 | 实访步骤→本格首停 |
| --- | --- | --- | --- | --- | --- |
| Q04/C12/E02 | 1311/779dd9e7510d | 26060/7deb9bc3f52a | 1186/ab79af9e7299 | 26285/7deb9bc3f52a | id=REBAR→id=REBAR · CAPABILITY_ID_DIFFERENT |
| Q05/C11/E03 | 1299/4241b86eaf0e | 26537/afe38d23ce50 | 1204/4627fc4ed389 | 26738/afe38d23ce50 | C.width→C.width · TRUNCATED_SCALAR |
| Q05/C15/E03 | 1351/ea2415efa4f8 | 26540/8bb7ed47d346 | 1208/fd1c58adb5fc | 26741/8bb7ed47d346 | C.width→C.present · SCALAR_WITNESS_MISSING |
| Q07/C10/E04 | 1287/d8a280f92559 | 27868/95cce9b5f9b1 | 1222/537a9fe63774 | 28057/95cce9b5f9b1 | T.width→T.width · TRUNCATED_SCALAR |
| Q07/C11/E04 | 1300/c4f5379a9277 | 27869/1db9ceeeb0ea | 1223/16c7c1161fbb | 28058/1db9ceeeb0ea | T.width→T.width · TRUNCATED_SCALAR |
| Q07/C16/E04 | 1365/0264b8a7a7bd | 27872/47cb620d16f0 | 1228/beb1d71a74b9 | 28061/47cb620d16f0 | T.width→T.present · SCALAR_WITNESS_MISSING |
| Q08/C07/E11 | 1255/0600bc708d62 | 28309/faf5c7107901 | 1352/b7fcff4c3fa2 | 28512/faf5c7107901 | idx<slots→idx<slots · INDEX_OUTSIDE_LAYOUT |
| Q08/C08/E11 | 1268/07bd2d45206f | 28310/a593fb61e36d | 1353/2341a5dd31d0 | 28513/a593fb61e36d | idx<slots→idx<slots · INDEX_OUTSIDE_LAYOUT |
| Q08/C09/E11 | 1281/86d337380cdb | 28311/a61d8b9abdc5 | 1354/ba83cdcd9fda | 28514/a61d8b9abdc5 | idx<slots→idx<slots · INDEX_OUTSIDE_LAYOUT |
| Q13/C17/E10 | 1384/d8a386291e7f | 30702/b8d5f355b7a3 | 1343/e93bbc1b958f | 30939/b8d5f355b7a3 | Y.width→Y.present · SCALAR_WITNESS_MISSING |

其中 Q05/C15、Q07/C16、Q13/C17 均已用偏移查过全宽，继在 present 处缺见证。Q08 的三个原格都实际取得 idx 和头型槽数并比较，缺席发生在所选槽坐标产出之前。两侧分别核每一个实测 observed 的类型、取得数组、是否通过及其后未访项。不可由 quote_slots、整条边是否有值或通用定义表推断某个来源已经使用。

**D250 与 E250 分别独取。** 在各自签署阶段重新取固定 bd9bffee224a 的两份原图、E249 的 A_B_uses 原表和真实 R 源行，而后各自读 249 独审首诊、集合原签及 X18 采纳。每件的原生返回保存直接窗口，注明各自身份、取数实刻、相应段末签、具名原件及当次用途。A 取 cells 下案键和边键，B 取实际边及 case_案号 的有型属性。E 依次取 source_quote_index、槽、A_B_uses、对应侧、边、consumed/unused 和原案键；将前表十组分别回开源定义、原格、E 误列行及上一级键的实际行和含尾字节。对每个命名操作重算已访问、已取得、未达和产出四组，可重叠的标签不能当作互斥计数。每侧每边列全18案，逐槽核22个正式及2个普通窗，包括其他槽也按同一访问规则实比，追加任何新发现和处置。保存无误格与 C13 的对照行。D 形成逐处补正候选，E 在自己的原取之后再回开最终 D 的逐处消费，分别写两件自己的原键和实际最终行。

采纳的直接原窗为 28c2b3e9ede4 的 L14–27／1382/14/0/0/2de4ce4938c4。两件各自取 recheck_p6、open_items 及索引0、closed_items 及索引0、public_summary、adoption_text、open_questions 及索引0–2；真实字符串、数组原序、原标点和尾行须保全。另取 L73–80 的四数、原件时间及 X18 签人、签时，逐项给本件使用。原 REVIEW-249 交回 ca9a733d3513 在 L22 为未填采纳，冻结归一及具名采纳两件是同一组最终字节，来源和时间各登记。下面是含尾 L14–27 的直接原字。

~~~text
  "recheck_p6": "22/22/0",
  "open_items": [
    "R249-01"
  ],
  "closed_items": [
    "R247-01"
  ],
  "public_summary": "249 限定技术 PASS_BOUNDED_SOURCE_MODEL，正式 RETURN_DOCUMENTATION。两图432格及四案96格逐格相符，P6 为22/22/0，普通窗2。247原报29/29/0、独审历史29/28/1、正式子集28/28/0，248为36/36/0加一普通窗。D/E各自补齐具名采纳原窗与消费，R247-01、D00-247分别签闭。首退 R249-01，E的两侧使用索引把五槽十个案边组合已经访问的比较、寻址或索引检查列为未用，共二十处。C12/E02 已用 Q04 比较 2 和 0x15。D00-249 单员 false。U249-01 待另授同一构建、功能、配置原字与请求的实际采用。独审后143/1/99/243。",
  "adoption_text": "MYOS2-A-X18 核同执行提交 bd9bffee224a、六件范围、作者停笔与独审身份，采纳限定技术通过及文档退回裁定。R247-01 与 D00-247 已分别闭合。R249-01 与 D00-249 留待 320 号合同分别补证验收，两图访问过的检查与实际产出按原始次序分开核。",
  "open_questions": [
    "R249-01 待按来源的实际访问与停点更正 E 两侧使用索引及传播。",
    "D00-249 仅含 R249-01，当前 false。",
    "U249-01 需要另授同一构建、功能和配置视图的原字、真实请求与采用。完整本地 P9 和项目运行未做。"
  ],
~~~

各件把原证登记到实际消费处。T249 的 source_index 与正文 L5953、5954、5956、5957、5962 说明宏和所用边。A249 边定义 L1153–1164、各案实际格与 B249 的原箭头分别核。M249 的 quote_reconfirmation 自 L6984 给标签/围栏的重取，L1078–1097 分列正式数和历史普通窗；E 的案级 consumed/unused 另为一表。D249 的 current_source_registers 自 L378 给本件实际用处，D00 的 L376／eb478eec286a 是作者当时的空数组。将题述、定义窗、格访问、事件、按案索引、摘要分别归给实际所有者。对于没有转述误表的材料，明列所述事实、已查原键/范围和实际中介，保留正确的 P6。

沿实物流核 249 作者自检 23529bb860d3（原键 P6、P2_slots、P6_count_by_file、graph_measured），作者交回 0551f23e7f9b、归一收件 7f56477a4f71、自有公开摘要 1ddff882ef02、PR17 实发评论 8126203678 的请求/响应/直达/作者回读、停笔 fa509b4904ba 的 P6 及 historical_P6_*、D00_at_author_stop 和中介。独审自检 d12f31be99a5 的 R249_01_evidence.metrics、origins（20行映射）、independent_signatures、D00、独审原件、具名交回/采纳、实际发表后的 AD249/K249 均对回。单行长对象用解析后的原键加实际字节区间。记录具名实物是否直接陈述消费结果、是否只报计数或经哪个中介；不得给正确分母改历史签。新六件、自检、摘要、交回、评论、作者另轮回读及停笔，对实际复述的每一个口径都能反查原格、修正表和当期裁定状态。

I249.L519–520 的两笔具名原窗，含尾 423/2/0/0/a133e4708ee4。

~~~text
| R249-01 OPEN／56f88fdd0e1f | 2026-12-28 01:57:29.945274 | 701/702/2026-12-27T17:57:18.940Z/aafc971d6ce7 | 143330/141196/0/2091/966/145421 | 11495753/11118426/0/41312/6810/11537065 | 246749／258400 |
| D00-249 OPEN {"R249-01":false}／7a412dd36645 | 2026-12-28 01:57:36.079777 | 708/709/2026-12-27T17:57:29.998Z/40af6ab3e9e9 | 145764/143327/0/371/110/146135 | 11641517/11261753/0/41683/6920/11683200 | 246749／258400 |
~~~

**成员与集合分别判。** I249.L519 的 R249-01 OPEN，原签 56f88fdd0e1f（上海 01:57:29.945274），独审自检 independent_signatures 中 R249-01 具名 record/proof；I249.L520 的 D00-249 OPEN，原签 7a412dd36645（01:57:36.079777），独审自检同键 D00-249 的 proof.author_frozen=[]、first_member_signature、members 中 R249-01=false。两件分别取得这两份不同原笔、成员顺序、值种类及具名时间。独审只有在上述二十处、其余槽核查、两件独取、各消费与实际传播均贯通时，另取本人的计量，逐处判 R249-01 CLOSED；否则据具体缺口单签 OPEN。其后重新打开本次成员单签，取自己的下一笔 P13，另签 D00-249 一员布尔及判决，成员已证闭合才取 true。作者在 250 只能提补正，历史冻件按原样保存。D00 作为集合单签，不计四数。

## 243 笔历史账与逐门条件

I249.L264–506／220158/243/0/0/31941a5e7312 是243个限定 ID 的六列表，末行全报签 46d7c09b0754。250 各席在249正式发表提交中验证 I249 逐字唯一嵌入，实量 AD249 内外物理行偏移。前241笔逐行追 I248.L294–534（AD248 加84行）与 D249.L130236–130476；前240、238、236、232笔再追 I247.L255–494、I246.L288–525、I245.L280–515、I244.L221–452，发表件相应偏移 87、89、89、85。新末二行分别为 U249-01、R249-01。每笔保留限定 ID、当期处置、前判、具名原签及沿革、首次原窗及本次消费、本期实证及判据。原文和有序数据只存一份，其他位置给实物版本、原键、行窗、有尾五数和本件确切用途。

248 作者与独审后均为142/1/98/241。249作者冻结142/1/99/242，249独审后143/1/99/243。文档共144个，其中138个首次公开诊断来自63份首审（95/37份、43/26份），另6个为245–247的五笔和249新首诊。新件按249作者、249独审、250作者、250独审分列实际闭文档/开文档/技术待证/合计。若仅增一项技术待证，250作者冻数才为143/1/100/244，若无新增则沿143/1/99/243。本批独审签闭、新增和集合在其真实发生后计。保留245三项群的空数组、三false、false/true/false、三true，246的空、false、true，247的空、false至true与248的具名空数组。I249 对 D00-245、246、247、248 各为21459e30f4a0、2538df940323、a8b2df33a1cb、d6e15f8db464。R247-01 的独立成员闭签为57a2a9549ea0。

本人按首次新增版本实际重开旧75份技术原件的整件、末行、98个原门、347项有序实质判据和1344个直接字段（875串、92映射、233布尔、107数组、37整数），逐原窗核值类和含尾签。249首次原件使本期起点为76份、99门、351项判据、1365个直接字段（889串、96映射、235布尔、108数组、37整数）。U249-01 是 MyOS2:249:U249-01，首次具名 c8362c5e55e5，D249.L5481–5487 是原笔定位；L5488–5650／ecc9db97111c 为 first_technical_gate.original 全21字段，与具名首笔有型值相等。14串、4映射、2布尔、1数组。其 scope / authorization_needed / evidence_needed / reopen_when 为四个实质字段，evidence_needed 有5个有序成员。L5534–5544／e268a1a1d834 是四判据与两阻断的直接窗，L5651 起的另份样本、L8951 起比较单分别登记。该门要求同次 H/C/T、Y/Z、请求和实际采用，原阻断 false/true。

249首笔中授权、待证及两阻断的直接原窗如下。其它实际使用点给可复开的原键和各自用途。

~~~text
    scope: 指定构建、同一 PCIe 功能和配置视图下 REBAR 第一对 C/T 的大小支持与当前码、同一实例真实请求、本功能传统所选 BAR 槽及采用。
    authorization_needed: Owner 另授指定构建、可区分功能和观察范围的原证。当前仅固定文本和给定普通值。
    evidence_needed:
    - 同一实际构建、活跃调用者、可区分功能身份和有序观察视图。
    - 该功能 0x0015 扩展的 b、完整 H；同一窗口 C 和 T 的各自坐标、宽度、存在性与原值。
    - 同功能传统 Y 的 0x0e 原字、所选 idx 和 Z 的精确原位与完整字；若主张 BAR 低/高搭档，另有可归属的角色及搭档证据。
    - 同实例请求来源与原字节数、实际采用的换算/校验、当前及请求码、位判断、函数实参与真实返值及去向。
    - 若主张调整或分配结果，另取同一对象获取前后顺序、实际结果及对应消费者；映射另须其本身的归属证据。
    reopen_when: 取得以上授权和同一构建、功能、配置视图、实际读取与请求链原证后，按实际具证范围由独立席重开。
    blocks_bounded_source_model: false
    blocks_real_execution_inference: true
~~~

250 作者、独审须从76份首次新增的 D 实物与同轮原签重开99门，逐门比较本题真实取证条件。每门给原件、初发/父、源键、含尾五数与末签、签人、签时、原判、直接字段、类型、授权、依序的判据与两阻断。按有序数组、含斜线的字面键和实际映射层级解码。保留较早71份原头/史/尾三组字段各自原口径（历史450、头160、尾121）、D245 的15个署名字段及 D246–249 的各自原头末行。D245.L586–606、D246.L47、D247.L6519、D248.L1767–2534、D249.L5488–5650 的根、原首笔、独立样本和两阻断分别验。逐门写可以复用哪笔同次原证、还缺哪种绑定或原字、谁实际返回和采用，逐门给等价/部分可合用/独立及理由，汇总从明细重算。249 对先前98门的 81 独立、17部分、0等价是 REBAR 题的历史结论。

在本题中，U182-02、217、222、232 的功能坐标、配置回调及归属，U234 的完整同功能扩展头，可作为有条件的共同原证。U236、237、243、249 的 BAR 槽、桥窗、消息表和 REBAR 支持/请求各有消费者；U248 的 VC 资源数和所选 VC 项与这里的 VF 数量及路由索引分属不同扩展能力。U201 的页阶、U221 的页跨度记录各自软件对象。其单位是否能够共用须凭同构建及同一实际采集。U247 保持同卷目录入口与六时间字的原界。其余每门同样回原键实比。若要证明运行采用，须 Owner 另授指定构建和可识别的同一 PF、配置观察视图、所有参与标量的原始宽度/值和读序、实际 j、该 PF 与候选 VF 的真实关联、标识与页选择实参、返回及消费者。关于启用、枚举或映射结果的断言各自需要当次状态和前后证据。条件性比较完成后，作者根据实证决定是否另立 MyOS2:250:U250-01；设计席不占号。

历史56组原图含224对223的另两组更正，按实物恢复，有多事件格。此前54组全8070/4796/3274/4940、样2142/1386/756/1462，加249两图432/316/116/316及96/76/20/76，即全8502/5112/3390/5256、样2238/1462/776/1538。核236–249 的 FIRST/D/T/E/M 共70次6510格（249另加480格），全图比较245至249依次为128、504、448、504、432格。249六份 COMPARE/FIRST/D/T/E/M 原件短签依次 7c404601dfcd、db17dd34c252、c0ca7cbf2677、c720b0d66c76、f0590ae753f2、49c9a245c106，本席已按最终 A/B 格与定义原窗重开每份记录。历史216–249共34期分开原作者冻时及独审后账；217原时序、218后纠正各以真正原生窗登记。

从首次发表或具名原件复核 R245-01 七个计量位置和258820微秒差，R245-02 四对十二原窗的中介，R245-03 的138诊断，R246-01 的25个原出处，R247-01 的29槽、33个传播点、D/E 各自414带尾窗和53条行中字节范围，首取 b58641438f1b、f09bb1de1a7f 及旧采纳 f8554986af3c 的 L8、L19–23。保留173署名方式、181/195/201 的实质句与导航、198原局限，以及245规约第17–28项的3直接/9配对。以 C319.L219–227、I249.L176–257 为直接约束入口，R231五格，R232的27/27/16/30及授权，R233的1518与28窗，R234五组，R236原根首签，R237两项，R239的88门299判据及19槽，R241四键六签及78+12组，R242的18/17/1及51处，R243的39定义/别名及20槽，R244两次104格均追各自原审和证据。249 既有历史索引362件18314窗，D/E 各另有41件250窗，去重375件18354窗。可合并同一确定性核对和共享已核原字的存储；分席、分件、分时的独立取数另留各自原生实证。

## 交付六件和署名次序

目标为 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-sriov-vf-geometry-250/ 。六件各带实际作者身份、真实任务及轮、可见型号、档位、UNATTESTED、阶段、日期、固定来源和实际消费的行窗。每件保留 inputs_read、精确源键、仓库路径及版本、自己的消费行与用途；私有来源公开用批号、具名、原键、短签定位。物理行、定义、使用、导航和实取分别落证。

| 件名 | 交付核验 |
| --- | --- |
| facts-and-boundaries.yaml | A 的18套独立输入、12条定义、216个完整有型格及按边/案统计，记录寻址、各个实际步骤、坐标与事件。 |
| kernel-pcie-sriov-vf-geometry-paths.dot | B 用另一算路输出真正的12条有向 DOT 箭头，分别带18案属性、原键、类型与停点。按文本读取器解码方向和载荷。 |
| deferred-findings.yaml | D 的99门实比、243笔六列原账及本期变动，独取R249-01、D00-249原证与两图样本，另列技术门授权、取样与两阻断。 |
| kernel-pcie-sriov-vf-geometry.md | T 按案解释数量、PF身份、有条件路由、DID 与页选择，给本件追到 A/B 两侧物理格、源和历史补正的实际用处。 |
| evidence.md | E 的16个正式候选及2个普通定位各回源体和 T；从两图逐案登记真正访问、产出和未访；独立取得历史两侧20处及本件样本，再核已冻 D 的逐键消费。 |
| MANIFEST.md | M 最后复开前五件最终字节、五数、末签、实际行、具名计量和本件样本，复数 P6、两图与取样、六件出处和各真用处。自身最终签由外部自检回读。 |

A/B 分别制作、取数实签并冻结，首笔新门号不能出现在先签的图。另由两份最终格重取全部432格，核定义、原行、两图有型载荷与其中四案96格后，取 P13 实签99门比较。需要另立新门时，发现者另开同四案的 A、B 各48格完整原字后，才取自己的当时 P13 首签。D、T、E、M 依此顺序分别再读同四案，任何一份均不能借用前件样本作自己的取样。D/E 在各自签时独取前述原件，先实取再实签，E 再从最终 D 对照。FIRST/D/T/E/M 五份俱有时为480格，加实比432共912格；没有新门则无 FIRST，四份384格、合计816格。逐份原生返回直接呈现案、边、格行、定义行、输出、停因、事件数和载荷短签及准确尾行。完整有型载荷、实际字节、原键和来源另存可逆证据。各消费点清楚列已展示、能回原格定位以及省略的字段与步骤。

G00 在实派后由250作者本人取。先独立亲读16项工程规范、MA 1.1-r10.359 全文及配套、Mne 指定局部共28项，分段保留完整原生返回、另次逐段确认至末段。另读当次固定正式三件（本合同、249同轮裁定含独审全文、检查点）。恢复或压缩后首操作只读核自己的进度、最后完整返回、断点及最新后决，单独返回后再续。核 Owner 原轮及后决、实派及唯一在途、发表锁、前任作者实停、249三件 G04、2824份执行树原对象、本轮实在标记、目标尚未创建。X18 协调及唯一串行发表，gpt-6.3-astra / ultra。实派作者 gpt-6.2-sol / max，各期独审和后继设计各 gpt-6.2-astra / max，现有订阅，后台实际 UNATTESTED。

G01 分别核完整 refs/remotes/origin/time、refs/remotes/origin/master、refs/remotes/origin/agent/MYOS2-LEAD-002、refs/remotes/origin/claude/dazzling-cori-q0dnyt 及所指提交。以首次 G00 实见的更新 lead 为准。time 与历史 master 的 options_flags.cmake 分别取 L41/cbbe2a0a6613 和 L40/c507a180ec1d，time.L58 为赋值上下文；panic.c 均取 L79，fbc05cdd7f27 与274d8814828a。两组 Blob 为6019436417ad/69f129d529fe、2e9d5b195559/a66882bf491d，直接 master 两件与 time 同 Blob。两句含尾交叉各1/1/0/0。启动三句按 conventions.L6/35a326e1d050、protocol-v2.L22/face5cd8d85d、63号.L74/5b7332ae86e9 逐处取原字、版本及行窗，协议显示映射须能逆回原貌。

G02/G03 逐件反查 P1–P13。P1 对原字、解析字符串、反斜线解码、引文、摘要与所有发表片段各自实测；禁止私人路径、目录前缀、凭据、连续40位及以上十六进制。P2 依据真实定义体与围栏、P3 引文按固定版本、P4 双探针及启动三句，P5 限已给原证，P6 按每件实际标签分母，P7 另授权与技术门，P8 具名首次原账。P9 本轮按1/2/3/4/5/7/8/9/11/13，6/10/12随外部断言、源码变更和交付类别据实。P10 逐键逐型，P11 逐件实读，P12 阶段2。P13 每次先取本人原生序、物理行、UTC、有尾签，最近与累计的输入/缓存输入/缓存写入/输出/推理输出/合计，峰值输入和对应原生窗、当前可见上下文限，再采上海真实签时。各件单签与交回均需实证。M 所用 read_channel、branch_canary_quotes、startup_selfcheck_quote、symbols_referenced 和 self_check 三项 P6 从原物核。完整本地 P9、项目及脚本、预处理、编译、链接、Graphviz、VM、实机、真实 I/O、安全测试及密码分析均为 NOT_RUN。

G04 只由 X18 按 expected-head、单父快进、force=false 发表约定增量；执行仓只添六件，主线只添三件，原树逐项核路径、模式、类型及对象。由原作者、X18 各自实核冻结原稿、发表检出、固定 Git、固定/活动 Contents、API Blob，大件两类 Contents 各取实字节并登记。PR16/17 正文 UTF-16 长度与签、issue 评论/reviews/行评全分页至空，指定直达评论的 ID、正文、建立/更新时刻，正标唯一、负标零命中。临时失败先确认是否已生效，再按63号及 Retry-After 或10/20/40秒重试。原作者另轮 G04 后具名停笔；独审从固定提交重新核全部并分别签技术/正式、成员和集合。

249执行回读889正、3187负，发令预计新增6个唯一正项，其中5个原零命中转正。以249任务为限定增加 INDEPENDENT_REVIEW、PASS_BOUNDED_SOURCE_MODEL、RETURN_DOCUMENTATION、R247_01_CLOSED、D00_247_CLOSED，以250限定增加 TASK_RELEASE。249的 R249_01_CLOSED、D00_249_CLOSED、两种暂停及 PASS_PENDING_LOCAL 维持零命中。250未实派，原有正项均不重发、不列负。249 三件实发回读后本组4/5、本代9/20、X18=9，随后250照常另派。250裁定与251合同同轮实际发表回读后才计5/5、10/20、X18=10；251 的发令正项才列 FIVE_BATCH_HOLD，停在251派工前等 Owner 新令。仍有任务时260、280的各席收尾及发表回读后交接，300或此前全部完成即止。

## 设计席实读与具名

本席 28项13段均已收到完整原生返回，另次确认含末段。本人读账 de1b8c637aca，13段原生序 31、36、41、46、51、83、88、93、98、103、108、113、118。下表各段都已从本人原生完整返回按字节反核，序/行从0/1起，物理窗签含原尾。

| 具名原件 | 五数 | 末行签 | 各段实际返回（原生序/行/签） |
| --- | --- | --- | --- |
| C319 | 38081/269/0/0/ae98463a6106 | 7be32d19fe2e | 146/147/bba78c381de2 |
| AD248（含I248） | 191105/638/0/0/d2d1ce23ba6d | 625b6bac8547 | 153/154/d5afc28e34ef、158/159/08dafea44e42、163/164/c60f03335688、168/169/8c720486d91a、173/174/a71b242d8dce |
| K248 | 14108/195/0/0/c49cac66f3f6 | c877d2d256cc | 196/197/b0e8452028a8 |
| I249 | 250212/527/0/0/d107cb277c82 | 46d7c09b0754 | 201/202/4c717a00e0f8、208/209/31c0121c7130、213/214/73ecfe97235c、218/219/4dd2ccab31c6、223/224/d9e2ec3a1be4、228/229/815027be76f8、233/234/258fec72886e |

设计原生任务 01a2b8ac-44cf-7893-a1fd-08befde42c9c，首轮 01a2b8ac-491c-7bb0-8b00-db21e7dc274b，本次续办轮 01a2ba09-cc9c-7c01-ac67-eaa3bb1dc208。以 Owner 原处 01a2ba09-1141-7460-97c5-10ec59e03fc6 的“额度刷新了，你继续”续原席。已实核 319 合同、248 发表三件中的裁定和检查点、249 独审及采纳、六件实发与历史根、本人十八案两路校准。设计阶段无250实派、首项或新门。

P13 计量原生 493/494/f19704b9e0aa，UTC 2026-12-28T00:44:31.203Z，最近六数 64344/62491/0/755/573/65099，累计六数 9086631/8556173/0/41326/6416/9127957。峰值输入 249639，原生 174/175/ca7adab5a8a9，可见上下文限 258400。设计实签 2026-12-28T08:44:52.097163+08:00（上海），MYOS2-LEAD-002-CODEX-DESIGN-250，gpt-6.2-astra / max，实际后台 UNATTESTED。
