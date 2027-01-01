---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: kernel_screen_info_fields_contract
evidence_class: 固定源码、具名裁定原件、描述符的双路普通给值
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-262
designer_task_id: 01a2cd58-6064-7e40-9410-6271ccb23e7f
designer_turn_id: 01a2cd58-63b5-7400-ba68-aa272fff4397
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2027-01-01'
date_timezone: Asia/Shanghai
base_snapshot: time
source_pin_short12: a039d9803ade
exec_parent_short12: 4522ca84c753
previous_release_short12: 1847ed96246d
followup_id: CORE-KERNEL-SCREEN-INFO-FIELDS-262
phase: 2
batch: 262
contract_number: 332
status: final
owner_order_turn: 01a2cd1e-1ecf-7280-bfc2-ca857dae1d3e
coordinator_task_id: 01a2c207-c44a-7520-aa66-b4001b613d0c
execution_status: READY_FOR_DISPATCH
author_assignment: UNASSIGNED
independent_review_assignment: UNASSIGNED
first_G00: NOT_TAKEN
first_item: NOT_STARTED
result_directory_state: NOT_CREATED
business_writers: []
future_sole_publisher: MYOS2-A-X19
release_boundary: IN_WINDOW
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md L1–610 199d80aca4e3
- agent-workspace/README.md L1–52 3eacc59b473a
- agent-workspace/conventions.md L1–63 78cf52c177ed
- agent-workspace/tasks/00-gpt-task-protocol-v2.md L1–117 3a38f239f4a8
- agent-workspace/lead/MYOS2-LEAD-002/18-deferred-findings-and-resume.md L1–108 87611ad53e68
- agent-workspace/lead/MYOS2-LEAD-002/24-chatgpt-specialist-conversation-separation.md L1–41 9fbdaf9a174b
- agent-workspace/lead/MYOS2-LEAD-002/28-review-and-next-batch-same-turn.md L1–45 3c4665950f27
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md L1–79 a60f26834a71
- agent-workspace/lead/MYOS2-LEAD-002/79-work-package-sizing-and-pro-review.md L1–68 4170527390d2
- agent-workspace/lead/MYOS2-LEAD-002/110-owner-communication-and-delivery-continuity.md L1–58 e2f8e1ad062d
- agent-workspace/lead/MYOS2-LEAD-002/124-model-routing-and-pro-message-budget.md L1–65 256e51a561a5
- agent-workspace/lead/MYOS2-LEAD-002/193-mainline-context-thresholds-and-model-availability.md L1–68 94610f2cbccc
- agent-workspace/lead/MYOS2-LEAD-002/194-owner-continuity-and-copyable-return.md L1–140 b48ecd092860
- agent-workspace/lead/MYOS2-LEAD-002/198-repository-first-compact-relay.md L1–59 078c013e797e
- agent-workspace/lead/MYOS2-LEAD-002/210-mainline-c11-recovery-and-context-thresholds.md L1–67 15df133f06ce
- agent-workspace/lead/MYOS2-LEAD-002/223-mainline-c12-recovery-and-context-thresholds.md L1–122 5663f6a293fe
- Meta-Agent @ 016ab9422da4 / reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/06-independent-design/49-common-guidance-1.1-r10.359-release.md L1–17 747381e11a89
- Meta-Agent @ 590e4eb16508 / reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/04-pack.md L1–35
  d93ef66c34dc
- Meta-Agent @ 590e4eb16508 / reviews/META-AGENT-FABLE5-REVIEW-AND-DESIGN-001/05-research-questions/84-guidance-formal-review-2026-11-30/05-distribution.md
  L1–33 2895ff5b585b
- Meta-Agent @ b234c6c91a2e / current/behavior-guidance-entry.md L1–49 b6f90a7ded46
- Meta-Agent @ b234c6c91a2e / agent-guidance/model-registry.md L1–94 d028276fd654
- Mnemosyne @ 273f02080353 / README.md L1–44 6470d9888f7e
- Mnemosyne @ 273f02080353 / commands/receive-mnemosyne-handoff.md L1–86 27c9c8ae49f3
- Mnemosyne @ 273f02080353 / current/human-approved-spec.md L186–205 6565dda20b88
- Mnemosyne @ 273f02080353 / notes/registries/project-research-display-name-registry-v0.1.md L445–595 44623fc0b5cd
- review-kit/README.md L1–19 2022395d8ee4
- review-kit/archive/agent-guidance/norm-candidates/README.md L1–94 8a04c2610fe0
- review-kit/FULL-RULES.md L1–572 c875594cc212
- C331、AD260、K260 原件 1847ed96246d，详直接出处表。
- 261 冻结执行 4522ca84c753 六件，作者交回和本人另轮 G04 停笔。
- 261 具名独审 1a1d78683007，采纳/交回留件 7431a27d01c9，八项依原判。
- 260 设计交回 a38f4e5e63e2、260 独审交回采纳留件 fb6fe83ef2f8。
- x86 screen_info 固定 S/P、宽度别名 U、三版探针。
- X19 委托的普通值设计候选 bba4fa22288f。
open_questions:
- 236–243 的 40 笔签前原返未定位。
- 八个文档项按 261 采纳状态逐项开放。
- 描述符的活动构建、填充者、端序、消费者与实际基址映射待有权的同次证物。
---

# 第 262 批 · x86 启动参数的 screen_info 显示描述符

## 题目与交付边界

x86 的启动参数把旧显示字段、屏幕类型、线性帧缓冲描述与能力字放在一个结构内。给定同一描述符的普通值，交付者须指出每个结果由哪一个成员、哪一位和哪一段字节得到。例如低基值后面紧接大小码，高基值另在偏移 3A。旧显示模式字节、屏幕类型与 setup_header 的 vid_mode 要各按自己的成员解释。读者可以据两份独立表示核分支取值或缺失，独立判断一项输出究竟用了哪些字段。

第 96 批 135 号合同 L83–115 的起点是 Multiboot/VBE 的显示信息，问题是映射与返回范围。第 184 批 254 号合同 L226–251 研究 TTY 在已给显存和字体上的定位与绘字。第 227 批的 E820 表在 boot_params 的另一成员。第 262 批核 boot_params.screen_info 本身。范围止于描述符中的静态普通值。活动构建、实际启动者、显示模式选择、地址映射、显存分配、像素绘制与真实消费者均留作独立待证问题。

## 源码证位与模型输入

S = `mykernel/include/uapi/linux/screen_info.h`。P = `mykernel/arch/x86_64/include/uapi/asm/bootparam.h`。U = `mykernel/include/uapi/asm-generic/int-ll64.h`。主源为 refs/remotes/origin/time 的固定版 a039d9803ade。P.L29–33、218 限定在非汇编部分，L32 是注释，L33 显式包含 S。P.L121–123 的 screen_info 与紧随的 apm_bios_info 分别注释 0x000、0x040。S.L11–49、P.L168 给结构声明和 packed 拼写。P.L43–49、161 的 hdr.vid_mode 是另一结构的 16 位成员。S.L7–9、26 的注释只说明文字中的来源和字段组。

本题取相对字节窗 [00,40)，端点从源码注释读取。这个长度按模型使用，未测量编译后的 sizeof。U.L20–27、29–35 给无符号别名的文本定义，本题约定 u8/u16/u32/u64 分别为相应宽度的无符号普通整数。小端位权是给值条件。两张给值表的字段原码、偏移和原字节使用十六进制。案号、边号、源码行和所有计数使用十进制。空缺写 ∅，未列的字节不设默认值。B 独立按偏移、字节和本侧已完成格取数。A 独立按成员和本侧已完成格取数。

| 成员和 S 原行 | 偏移 | A 中的默认值 | B 独立给出的递增偏移字节 |
| --- | --- | --- | --- |
| L12–13 orig_x、orig_y | 00、01 | x=0C，y=07 | 0C 07 |
| L15–18 orig_video_page、orig_video_mode、orig_video_cols、flags | 04、06、07、08 | pg=0001，m=03，c=50，f=00 | 01 00 03 50 00 |
| L22–24 orig_video_lines、orig_video_isVGA、orig_video_points | 0E、0F、10 | n=19，t 按案，pt=0010 | 19、按案单字节、10 00 |
| L27–29 lfb_width、lfb_height、lfb_depth | 12、14、16 | w=0280，h=01E0，d=0020 | 80 02 E0 01 20 00 |
| L30–31 lfb_base、lfb_size | 18、1C | Lo=89ABCDEF，s=01020304 | EF CD AB 89 04 03 02 01 |
| L33 lfb_linelength | 24 | j=0A00 | 00 0A |
| L34–41 red_size、red_pos、green_size、green_pos、blue_size、blue_pos、rsvd_size、rsvd_pos | 26–2D | Q 依次为 (08,10)、(08,08)、(08,00)、(08,18) | 08 10 08 08 08 00 08 18 |
| L46–47 capabilities、ext_lfb_base | 36、3A | K=00000000，Hi=01234567 | 00 00 00 00 67 45 23 01 |
| L48 _reserved[2] | 3E–3F | A5、5A | A5 5A |

pg、pt、w、h、d、j 为 u16，Lo、s、K、Hi 为 u32，其余标量为 u8，_reserved[2] 是两个 u8 元素的数组。偏移 [2C,2E) 是一对通道字段，末尾的 _reserved[2] 单独给值用于核归属。S.L14、19–21、32、42–45 的其余成员保留其结构位置，不填入缺失值。大小码 s 不赋单位。本合同没有将几何、行距、大小或通道写成互推规则。

## 十四个有序取值格

下表每一行是独立求值规则。每格按左列既定次序到访，缺槽立即停。后续的本格输入记未访。已访缺值、自身条件未选、上游无值分别登记。每格只有产出有型值时记一个静态产值事件，元组亦为一个。有值零、false、未知标签的原码都能产值。全局逐格计算并不意味着某消费格已访问全体上游。

| 格 | 有序输入 | 结果类型、规则和证位 |
| --- | --- | --- |
| E01 | t | (u8 原码, 标签)。以完整字节比对 S.L51–69 的 14 个 VIDEO_TYPE 常量，其余给模型标签 OTHER。缺 t 停于 t，不取 m。 |
| E02 | x,y,pg,m,c,n,pt | (u8,u8,u16,u8,u8,u8,u16)，各保留原义。屏幕位置、列行、字点数独立于图形几何和是否显示光标。 |
| E03 | f | (u8,bool)。第二项核 S.L71 所指 bit0。 |
| E04 | K | (u32,bool,bool)。后两项依次为 S.L73 的 bit0 和 S.L74 的 bit1。 |
| E05 | E04,Lo,条件 Hi | E04 的 wide 为假时给 L32(Lo:u32) 并跳过 Hi。为真时低高字齐全给 H64(Hi×2³²+Lo:u64)，缺高字即无值。高字可为零。数值计算在足够宽的无符号域完成。标签 L32/H64 和拼接规则为模型给定。 |
| E06 | w,h,d | (u16,u16,u16) 几何原值。 |
| E07 | j | u16 行距原码。 |
| E08 | s | u32 大小原码。 |
| E09 | red_size,red_pos | (u8,u8)，宽度为零也要按序取位置。 |
| E10 | green_size,green_pos | (u8,u8)。 |
| E11 | blue_size,blue_pos | (u8,u8)。 |
| E12 | rsvd_size,rsvd_pos | (u8,u8)，名称使用保留通道。 |
| E13 | E06,E07 | (w,h,d,j)，四个 u16 并列。 |
| E14 | E09,E10,E11,E12 | 按红、绿、蓝、保留给四对 (u8,u8)。直接缺因和第一个上游传播因分项保存。 |

E05 为每案登记第三个候选 Hi，并按前两步实况决定是否访问。B 对 u16/u32 独立求各字节乘 256 的对应次幂之和，用整除和模 2 取位。B 的 H64 可直接加 [18,1C) 四字节的第 0–3 次位权与 [3A,3E) 四字节的第 4–7 次位权。[1C,20) 的 s 从未参与基值。标签表只以 t 作为 E01 的门，其他格独立使用已给输入。所有窗口都相对本案给值表定位。

## 二十案给值与设计校准

每案在共同底表上设 t 和覆盖。单字节覆盖在 A、B 中是同一普通字节。K1、K2、K3 在 A 分别给 K 的 u32 值 00000001、00000002、00000003。在 B 分别给 [36,3A) 的 01 00 00 00、02 00 00 00、03 00 00 00。零值和全 FF 均按本槽宽度给齐。∅ 表示删除本槽和整段对应字节。其他多字节覆盖给 A 值及 B 所需的完整字节。校准列供作者、独审以各自输入重算，不能当图输入。

| 案 | t / 标签 | 本案覆盖 | E05 校准 | 无值格 / 有值格数 |
| --- | --- | --- | --- | --- |
| C01 | 10 MDA | m=70 | L32(89ABCDEF) | 无 / 14 |
| C02 | 11 CGA | f=01 | L32(89ABCDEF) | 无 / 14 |
| C03 | 20 EGAM | K1，Hi=∅ | L32(89ABCDEF) | 无 / 14 |
| C04 | 21 EGAC | K2 | H64(0123456789ABCDEF) | 无 / 14 |
| C05 | 22 VGAC | K3，Hi=0 | H64(0000000089ABCDEF) | 无 / 14 |
| C06 | 23 VLFB | K2，Lo=0，Hi=80000001 / 01 00 00 80 | H64(8000000100000000) | 无 / 14 |
| C07 | 30 PICA_S3 | j=0A40 / 40 0A | L32(89ABCDEF) | 无 / 14 |
| C08 | 31 MIPS_G364 | j=0A40 / 40 0A。w,h,d=0140,00F0,0010 / 40 01 F0 00 10 00。Q=05 0B 06 05 05 00 00 1F | L32(89ABCDEF) | 无 / 14 |
| C09 | 33 SGI | s=0，Q=08 00 08 08 08 10 08 18 | L32(89ABCDEF) | 无 / 14 |
| C10 | 40 TGAC | w,h,d,j 和 Q 八字节均为 0 | L32(89ABCDEF) | 无 / 14 |
| C11 | 50 SUN | f=80，K=80000000 / 00 00 00 80，Lo=0 | L32(00000000) | 无 / 14 |
| C12 | 51 SUNPCI | K2，Hi=∅ | 缺 Hi | E05 / 13 |
| C13 | 60 PMAC | K3，Lo=∅ | 缺 Lo，未访 Hi | E05 / 13 |
| C14 | 70 EFI | K=∅，f=01 | E04 无值 | E04,E05 / 12 |
| C15 | 7F OTHER | rsvd_size=00，rsvd_pos=∅ | L32(89ABCDEF) | E12,E14 / 12 |
| C16 | ∅ | m=70 | L32(89ABCDEF) | E01 / 13 |
| C17 | 23 VLFB | h=∅，red_pos=∅ | L32(89ABCDEF) | E06,E09,E13,E14 / 10 |
| C18 | 70 EFI | j=∅ | L32(89ABCDEF) | E07,E13 / 12 |
| C19 | 00 OTHER | c=∅，f=∅，s=∅ | L32(89ABCDEF) | E02,E03,E08 / 11 |
| C20 | 23 VLFB | K=80000002 / 02 00 00 80，Lo=Hi=FFFFFFFF，green_pos=∅，blue_size=∅ | H64(FFFFFFFFFFFFFFFF) | E10,E11,E14 / 11 |

C01 中 m=70 仍由 t=10 产生 MDA。P 的 hdr.vid_mode 不在给值域。C03 与 C12 同缺高字，只有 C12 的 E05 会到访高字。C05 数字上与 C01 相等，结果标签不同。C07 与 C01 同几何、异行距，C07 与 C08 同行距、异几何。C08 的保留对是 (00,1F)，C15 缺位置。C17 的 E07 自身有值，但 E13 先遇缺几何。C18 取得几何后才遇缺行距。C20 的 E14 停于 E10，E11 与 E12 在这次汇合均未访，而 E11 自求时缺 blue_size。每处都要给直接物理出处。

每侧 C01–06、C07–11、C12–16、C17–20 的格/有值/空/事件分别为 84/84/0/84、70/70/0/70、70/63/7/63、56/44/12/44。全图每侧 **280/261/19/261**，两侧 **560/522/38/522**。固定 C03/C08/C12/C20 每侧 **56/52/4/52**，两侧 **112/104/8/104**。E01 至 E14 每侧空格分别为 1、1、1、1、3、1、1、1、1、1、1、1、2、3。E05 含 13 个 L32、4 个 H64、3 个无值。Hi 到访 5 次，取得 4 次。把一个原字段或上游格作为一个输入槽，则每案 32 槽，单侧 640 候选、614 到访、595 取得、26 未访，另有 19 次到访缺值。这些计数只校准本设计。

A 用具名字段的 YAML 键，B 用自己独立的偏移字节及实体 DOT 箭头。各格须能从本侧成品唯一解出案号和边号。两端的候选方向、实际到访端、已取源、未访后继、依赖类别、守卫、输出原型及各分量、直接或传播首因、有序原子事件均存在于本侧原件。B 的主箭头定位某首要依赖，所有辅助依赖亦须指向本侧物理键。结构化空因和有型零分别保存。冻结后 E 从两个独立实物再次复取每一对格，登记两套物理坐标、原键、字节签及各自明值和差异。不能用另一侧的原键或一份共用首因填充。每个具体结果须能反向回到合同输入、源码证位和有序分支。

## 技术候选的实际来源

本席先检索既有课题，选定本题及 S/P 两份固定主源。X19 单独委托 OpenAI Responses API 的 gpt-6.2-astra / max 给出技术候选 bba4fa22288f。其 20 案给值、14 格顺序、独立逐偏移 B 输入、C03/C08/C12/C20 及空格、基值分类和访问次数均经本人按固定 S/P 和普通值复核后采用。本人另核 26 处成员与注释偏移、17 个定义、三版源和逐列守卫计数，规定 P2/P6 槽、旧证时点、八项补正及两侧物理验收。采用的是题设和校准数据。独审结论、活动设备配置、实际构建尺寸与运行结果均须各自另证。API 回执示输入 42266、缓存命中 0、缓存写入 42263、输出 24387，其中推理 20236，总计 66653。回执估算 1.398134 美元，实际扣款未提供。设计署名归本席。

## 定义、普通窗与三版探针

五数依次指字节、LF、CR、TAB 和含尾 SHA-256 短 12。Git Blob 与内容签分列。源码短版从固定 Git 对象读取。下表是每个实际触及符号的源身份。

| 版与固定 ref | S Blob | P Blob | U Blob | CF Blob / 探针 | PN Blob / 探针 |
| --- | --- | --- | --- | --- | --- |
| refs/remotes/origin/time @ a039d9803ade | 72169c66bb1b | f820532760e9 | 14802a5ae5f4 | 6019436417ad，L41/cbbe2a0a6613 | 2e9d5b195559，L79/fbc05cdd7f27 |
| refs/remotes/origin/master @ 265f8a5a04cd | 72169c66bb1b | f820532760e9 | 14802a5ae5f4 | 6019436417ad，L41/cbbe2a0a6613 | 2e9d5b195559，L79/fbc05cdd7f27 |
| refs/heads/master @ e8e60cd19540 | 该固定路径无 tree 条目 | 该固定路径无 tree 条目 | 14802a5ae5f4 | 69f129d529fe，L40/c507a180ec1d，L41/194af5c04f16 | a66882bf491d，L79/274d8814828a |

CF 指 `mykernel/scripts/options_flags.cmake`，PN 指 `mykernel/debug/panic.c`。三版分别重开，不因 time 与直查 master 两个探针同字节而把两版合成一份。历史对照的 S/P 指定路径以该提交的 tree 为限。

| 正式槽 | S 内唯一宏与原行 | 含尾半开字节 | 原行五数 |
| --- | --- | --- | --- |
| Q01 | VIDEO_TYPE_MDA，L51 | [1421,1481) | 60/1/0/5/9a21148a48cd |
| Q02 | VIDEO_TYPE_CGA，L52 | [1481,1532) | 51/1/0/7/1f0e879a9d87 |
| Q03 | VIDEO_TYPE_EGAM，L53 | [1532,1596) | 64/1/0/5/8edb66b602d4 |
| Q04 | VIDEO_TYPE_EGAC，L54 | [1596,1652) | 56/1/0/6/6beca70aad73 |
| Q05 | VIDEO_TYPE_VGAC，L55 | [1652,1709) | 57/1/0/6/b5c1e3ab0405 |
| Q06 | VIDEO_TYPE_VLFB，L56 | [1709,1771) | 62/1/0/5/4b3f96f636e3 |
| Q07 | VIDEO_TYPE_PICA_S3，L58 | [1772,1839) | 67/1/0/4/28cd8bd3c5a8 |
| Q08 | VIDEO_TYPE_MIPS_G364，L59 | [1839,1908) | 69/1/0/2/344cc3509cc4 |
| Q09 | VIDEO_TYPE_SGI，L60 | [1908,1974) | 66/1/0/4/e3fad829da14 |
| Q10 | VIDEO_TYPE_TGAC，L62 | [1975,2020) | 45/1/0/4/baeb8f15f601 |
| Q11 | VIDEO_TYPE_SUN，L64 | [2021,2075) | 54/1/0/4/e4db6234e1fc |
| Q12 | VIDEO_TYPE_SUNPCI，L65 | [2075,2141) | 66/1/0/3/3e4bff20a7ac |
| Q13 | VIDEO_TYPE_PMAC，L67 | [2142,2208) | 66/1/0/4/85258d2ecd01 |
| Q14 | VIDEO_TYPE_EFI，L69 | [2209,2263) | 54/1/0/6/f00f2a1195d7 |
| Q15 | VIDEO_FLAGS_NOCURSOR，L71 | [2264,2343) | 79/1/0/4/1c7b09bf258c |
| Q16 | VIDEO_CAPABILITY_SKIP_QUIRKS，L73 | [2344,2390) | 46/1/0/1/281a219e958c |
| Q17 | VIDEO_CAPABILITY_64BIT_BASE，L74 | [2390,2470) | 80/1/0/3/4f298804d92a |

Q01–Q14 分别支撑表列屏幕标签，Q15 支撑 f 的光标位，Q16/Q17 分别支撑 K 的兼容处理位和 64 位基值能力位。每个源定义只支持其常量与位义。给值的成员归属另回 S 的声明及题设。

| 普通证物 | 物理行与半开字节，含尾内容短签 |
| --- | --- |
| S @ 72169c66bb1b | L5–5，[120,152)，32/1/0/0/6e71c49c2765 |
| S @ 72169c66bb1b | L7–9，[153,215)，62/3/0/0/8dec5c02e040 |
| S @ 72169c66bb1b | L11–24，[216,655)，439/14/0/54/82d93e33a10c |
| S @ 72169c66bb1b | L26–33，[656,932)，276/8/0/33/b7491697d698 |
| S @ 72169c66bb1b | L34–41，[932,1168)，236/8/0/40/53fd5a743a00 |
| S @ 72169c66bb1b | L42–49，[1168,1420)，252/8/0/31/4d0423cd4426 |
| P @ f820532760e9 | L29–33，[756,880)，124/5/0/0/82755eb2390d |
| P @ f820532760e9 | L43–49，[1077,1204)，127/7/0/12/95c83064b7c2 |
| P @ f820532760e9 | L120–124，[2774,2956)，182/5/0/13/262590132ec6 |
| P @ f820532760e9 | L161–164，[4470,4716)，246/4/0/6/71682912fd24 |
| P @ f820532760e9 | L168–168，[4831,4858)，27/1/0/0/d25a9043dcbe |
| P @ f820532760e9 | L218–218，[7162,7188)，26/1/0/0/c8aaf026980d |
| U @ 14802a5ae5f4 | L20–21，[442,501)，59/2/0/7/fe9f89030706 |
| U @ 14802a5ae5f4 | L23–24，[502,564)，62/2/0/6/1a37ebc692f1 |
| U @ 14802a5ae5f4 | L26–27，[565,624)，59/2/0/7/c6d2ebfc9541 |
| U @ 14802a5ae5f4 | L29–35，[625,804)，179/7/0/22/f7cae0555698 |

## 261 的裁定与原件

261 的六件固定在执行提交 `4522ca84c753`，单父 `addbf1b71ada`。作者 EXEC-121 已于上海 01:57:07 完成 G04，01:57:27.909113 停笔。独审 REVIEW-261 的具名原稿 I261 为 349517 字节，1279 LF，SHA-256 短位 `1a1d78683007`。X19 采纳技术 PASS_BOUNDED_SOURCE_MODEL、正式 RETURN_DOCUMENTATION。261 图每侧 264/188/76/188，四个指定案每侧 48/34/14/34。独审对 13 个定义内引文复核为 13/13/0，另有 18 个普通窗。

前一批 260 的裁后账为 157 已闭、7 开放、110 技术待证，共 274。261 作者冻结时为 157/7/111/275。独审关闭 R254-01、R258-01、R260-01、R260-02，新增五个文档成员，裁后为 **161/8/111/280**。成员只按全 ID 计数，D00 是成员集合，技术门单列。262 的开始状态取 261 裁后时点，后续由实派作者或独审首次署名的真实变化按发生顺序另记。

I261 是拟随同批正式裁定 AD261 逐字发表的具名原稿。用正式发表提交和路径定位外 Blob，再以 349517 字节、1279 LF 和内容短签定位唯一内稿，独立求内 Blob、字节起点、行差与尾窗。下文 I261 行号均为内稿行号。262 实际接单时方可填写外版号、外行位和时刻。C331、AD260、K260 同在主线 `1847ed96246d`，外 Blob 分别为 `0e7aedd3c43f`、`71cd82e50906`、`b27de936fa95`。AD260 中 I260 自外 L96 起，行差 95，起始字节 4796，内稿 Blob `00e234d71bd9`。独审签名与主线采纳各自保留署名和时点。

## 八项开放文档的补正和逐项判闭

补正附于 262 新件，以不可变的 261 原字节为被核对象。每项记录原诊断/原证、实际受影响的消费件、逐窗更正、未覆盖部分、作者处置及独立判据。作者登记补证待独审。另一名实派独审逐项复取后具名判定，可以逐项关闭。没有新增证物的历史缺口保留到下一次有合格原证时。以下同名 A、B、T、D、E、M 均指具名期次自己的原文件。

| 实际开放项 | 直接证物及要补的内容 | 独立判闭条件 |
| --- | --- | --- |
| CORE-KERNEL-PNP-RESOURCE-FLAGS-255::R255-02 | I261.L237–241、历史阶段表及 D261 的阶段索引。236–243 八期，每期 FIRST、D、T、E、M 各一项。56 件首次公开原物已查，40 个当期个人取样返回未定位。244.FIRST 是组合原返。245 的候选与完成返回、255 后签纠正的旧版、251 同期签样与 D252 后载坐标各按原版列出。 | 按期、阶段列授权可得的新同期原据。每项可从指定两侧原格追到该次确实发生的取样返回、有序位置、原时刻、原签及当时签署事件，且其先后、样数和覆盖范围可独立复验。只回算出相同原格，不补出当期事件。仍有缺项即维持开放并列缺哪一期哪一阶段。 |
| CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258::R258-03 | I261.L249–266，D261.L1131–1136、1298。16 组旧表已收的 33 条签行各保留原版。另取至少九个首版签行，D00-247/249/250/251/252/253/254/256/257 分别在对应的 AD247.L301、AD249.L605、AD250.L642、AD251.L616、AD252.L305、AD253.L570、AD254.L265、AD256.L265、AD257.L645。AD260.L1094 为空行。 | 逐组以首批原版及后来实署版本核成员、状态、完整表头、分隔与各列实值，列出该组起初和以后每次确有改变的签及各自直接原行、签件和差量。对先前遗漏版不能只补九个例子就宣称穷尽。将报告正文和 REPORT 表行按下段分别核实，并给真实交回单的独立来源。 |
| CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260::R260-03 | I261.L279–285、E261.L2918、D261 两个直接根。C330.L316、318 为 A241/A248/B248 历史格证位，L320–328 为报告与签表条件。四个旧版的 15/22/19/23 共 79 项成员、组、技术及正式判行在 `/historical_signature_tables`。报告另读 `/historical_report_signatures`。 | E 的本件输入和实际使用段都能按各自固定路径、键、字节窗还原 79 个原列及独立报告列，保留 C330 旧错窗和更正窗各自用途。逐版分开正文署名、REPORT 表行和交回的实际材料，空行不能承载署名。 |
| CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-01 | I261.L323–340，T261.L782、894。T 消费的 bit5 定义来自 time 的 `mykernel/include/linux/kernel/ioport.h` L125–127，L127 签 636ec524c41c。对“1 字节”宽度取 `mykernel/include/linux/device/pci.h` L2802–2803。将 `mykernel/include/uapi/asm-generic/pci_regs.h` L225–229 的 ID、L230 的别名、L231–233 的 next/flags/size 分列。 | 从更正后的 T 逐条消费入口可仅凭其本件来源表打开所称定义及数值，分别重获 bit5、读取宽度和各宏的实际类别。逐项匹配正确的表述、实际原物和所需符号。 |
| CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-02 | I261.L343–356、D261.L1300。六个保全条目的 259 历史签与截至作者冻结时的 260 最近签按时点列开。AD260.L1071/1072/1074/1075/1076/1078 对应 R254-02/R255-01/R256-01/R257-01/R257-02/R258-02。261 的具名保全签再单列。 | 从每个真实签行的原表头独立重取状态、规范签、签件、样本、计量和原署时刻。例 R254-02 的 259 为 88cc4834c670/7854bb43032d，260 为 4920aacfc486/48d856d674cf。R258-02 的 260 状态 CLOSED_PRESERVED。六项的“最近”各有明确截止点，并能由对应版自身核回。 |
| CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-03 | I261.L359–375、M261.L1764。T 的两张案例表实值在 L809–830、834–855，边值在 L861–872、874，边界在 L894–896。D 冻结数为 L363–366。E 配对由 L2512 起，L2045、2180、2511、2916 是标题。T.L896 所用的 110 旧门目标从 D.L982 的 `old_technical_gates` 起，当前首门 14 个字段的汇签另计。 | 逐条检验 M 的 consumed_rows，E.from_T、T 到 D、E 到图等真实依赖。每个消费在自身件内可解到已声称的字段、类型、行、字节窗与值，跟回被消费件的实际行。仅父键、标题、数字汇总或邻行时保持开放。 |
| CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-04 | I261.L378–392、T261.L797–798、879 和 B261 的 22 案×E10/E11 共 44 个 formula。对原 u32 X，低字为 4×⌊X/4⌋ 或 X−(X mod 4)，bit1 的旗值另取。C07 的 X=0xFFFFFFFE 得商 0x3FFFFFFF、低字 0xFFFFFFFC、旗 true。 | 每案每边在更正材料自身足以重算低字与独立旗。保留 BASE、MaxOffset 的来源、缺席和短路，逐侧验证实际数值、单位、原格实取顺序及分支。已通过的两图明值保留其原判。 |
| CORE-KERNEL-PCI-ENHANCED-ALLOCATION-FIELDS-261::R261-05 | I261.L395–409、E261.L2405 与 L2441。CF 为 `mykernel/scripts/options_flags.cmake`，PN 为 `mykernel/debug/panic.c`。time 与 direct master 的 CF.L41 均为 cbbe2a0a6613，历史 master 的 CF.L40 为 c507a180ec1d，L41 为 194af5c04f16。三版 PN.L79 前两版 fbc05cdd7f27，历史为 274d8814828a。 | 按每次真实使用的完整分支身份、提交、Blob 与原行独立求含尾签，E 的文字、表与索引彼此一致。三版普通探针单列，261 的正式 P6 仍为 13/13/0。 |

**AD260 的署名原行。** 直接在固定外 Blob `71cd82e50906` 读得 L1094 仅 LF，L1095 为具名正文签 `ca88200e3ace`，L1098 为表头，L1100 为 `REPORT SIGNED_ORIGINAL`，行签 `c5e8969486ba`，规范值/签件 `306dcbe31562/c35adf139987`。L1095 与 L1100 均载同一上海签时 20:44:58.998296。I261 的“L1100 为随后交回”是先前用语，实际交回须另取该次独审交回单、独立签时和样本。本席另在 260 正式交回的采纳留件（4717 字节，109 LF，整件 fb6fe83ef2f8）查得 L38–49，actual_handback_sample 的上海时间为 20:45:30.444722，规范签/签件 712ca567c83b/3f03be702685，样本 7aeae1253708，原返 1056/1057、UTC 12:45:28.176、行签 5dc0c4bc8c5e，L107 所记原交回摘要 d53fdb6feb97。该留件是主线带采纳字段的副本。原交回摘要来自其字段，未把采纳件充作原交回字节。在有权范围内重开独立留件时核实际字段、签时及样本，另核可得的原交回字节。查不到的列保持未定位。REPORT 行不可代填。固定原件全文、独审状态及采纳照原字保留。

## 历史索引的实际边界

D 的成员表对 169 个文档全 ID 逐条列初版诊断、出典、人和实际时间精度、上次实判、262 作者处置、独审所需条件。保留原区分 EXPLICIT_OPEN、DIRECT_RETURN_WORDING、DIAGNOSIS_INFERRED，使用原件的实际词项和语气。I261.L591 起有 164 个前序与 5 个本期新增成员。R233-01、R234-01 的首诊署时分别为上海 11:21:53.568、12:12:35.502。签时精度仅有日期的按日期保留。R254-01、R258-01、R260-01、R260-02 为 261 新闭，六项 CLOSED_PRESERVED 对应本次实际签行。固有 D00-245 至 261 的十七组分别从当期冻结和真实署判取各成员布尔与组签。254 本期实闭。255、258、260、261 各有未闭成员。248、259 原集合为空。262 的作者初冻、以后首次独立判定另记，空集合与“全部成员已闭”有别。

历史 216–261 各期依据冻结 D 和同期具名审件分别校核作者冻结/审后两组四数。既已具名核实的公共原件可共用稳定短键，每个键给提交、路径、Blob、原键、行与半开字节窗口、含尾字节/LF/CR/TAB/短签及该件的实际消费用途。直接发表与唯一内嵌各按实物定位，外版不能配内 Blob。相同原物只登记一次，可从不同成员引用同一键。当前缺口的修正明确列前后两条原证。不得递归复制上代的整份相关门、全部历史图载荷或改名再包一层。在前序原值稳定时复用可复开的第一手证位，把新消耗的原字段和每次变化直接落在本期。

历史图截至 260 为 78 组，另收 261 实际 A、B 两组。原 223 及 224 对 223 的补图分别留组。按原图物理表示独立复核四数、有值原类型、空根、方向、已访/已取序与原子事件。至 260 全组四数 13622/8794/4828/8990，指定样 3310/2176/1134/2260。加 261 两图后为 14150/9170/4980/9366，指定样 3406/2244/1162/2328。空根/结构化 void、数值零与未访问各自计。沿用 A241 指定 36 次真实终点和 A248/B248 每侧 56 指定样加末格一案，含五笔已访问空值。保全 R255-01 的 216 对原格，分别核 **输出**143 有值/73 空与**首因**73 非空/143 空的列义。AD255 签行 L543–557 共 15 行，L542 是分隔。U252 原序 23 字段的首签前字节为 7770/1/0/0/a7b95020c19f。

236–261 原作者五阶段为 130 笔，累计阶段 12350 格，按期去重 2470 格，89 笔可定位个人原返、1 笔组合、40 笔未定位。261 新增五笔各 96 格，分别以其本期实际 FIRST、D、T、E、M 的原返回和计量为据。旧席签样、设计抽样、作者全格和独审全格分别记账。I261.L440–589 是前 45 期冻结与裁定比较、78 组原图和历史阶段数的索引，字段读回以各期实际首版为准。247 的 P6 历史作者 29/29/0、独审 29/28/1、正式子集 28/28/0 均保留。

技术门按 111 个原限定 ID 从首次真实冻结根逐头核作用域、首次原签、原序字段、后附字段、授权、证据和重开条件。旧 110 门来自 87 份首源、1658 个有序原字段。261 的首根另从当期冻结 D 直接取，首签前字段与后附字段分开。最近一门 MyOS2:261:U261-01 属于实际 PCI 功能的 EA 视图，I261.L413–417 为独审边界。262 的结构与该 PCI 能力不共享来源或消费者。每一次声称共享都须给具体对象、构建、同次证据与独有缺项。特别区分第 96 批的 Multiboot2/VBE 映射、184 的 TTY 实际缓冲和第 227 批 E820 表、236/249 的 BAR 及 261 的 EA 高低字。普通字段同名或位宽相同不构成同一技术门。若确有不同的新门，须由实派作者在比较原返后以其本人的真实时间和样本首登，并发布其原序签前值、规范签、签件、可复开的输入及门内独有条件。若主张现实机器采用了此描述符，需有权取得的同一构建与启动事件、该份结构的实际填充方和消费者、实际字段字节序及对同份对象的有序读取。要主张显存映射或通道布局，还需同次地址解释、能力位与真实高低字、行距及通道单位、对应消费者和实际采用的独立证物。在本设计范围只给这些重开条件。

## 261 实际证物的复开入口

261 审稿原样在采纳后同轮发表。下表的 261 稿内证位以实签内稿为基准，后续作者取得外件时再核唯一内嵌位置。261 采纳的 17 组取自 I261 的实值与实际签行，闭合布尔按列出的成员顺序。

| 组 | 成员及本次真值 | 组状态 | I261 实值行 / 签行 | 规范签 / 签件 |
| --- | --- | --- | --- | --- |
| D00-245 | R245-01=真，R245-02=真，R245-03=真 | CLOSED_PRESERVED | 421 / 1249 | 29ce54ab01cb / 8cc8f2255cbb |
| D00-246 | R246-01=真 | CLOSED_PRESERVED | 422 / 1250 | b4f37990f8e5 / cfe1788cd28f |
| D00-247 | R247-01=真 | CLOSED_PRESERVED | 423 / 1251 | f07e074dccd3 / b5c9d2b2f383 |
| D00-248 | [] | EMPTY | 424 / 1252 | baac706adf3c / a7a57ad9b977 |
| D00-249 | R249-01=真 | CLOSED_PRESERVED | 425 / 1253 | 7cb3e7c60960 / 519b8158d7da |
| D00-250 | R250-01=真，R250-02=真 | CLOSED_PRESERVED | 426 / 1254 | 9cabd45985fe / e615860a7d72 |
| D00-251 | R251-01=真，R251-02=真 | CLOSED_PRESERVED | 427 / 1255 | 2d3874544575 / 2e79946d1e35 |
| D00-252 | R252-01=真，R252-02=真 | CLOSED_PRESERVED | 428 / 1256 | 387be250bb55 / c86f7f9d5d0f |
| D00-253 | R253-01=真 | CLOSED_PRESERVED | 429 / 1257 | a744157e9d3f / 0732e3527bfc |
| D00-254 | R254-01=真，R254-02=真 | CLOSED | 430 / 1258 | 81bc1bbdc5f8 / 42b60e1ec666 |
| D00-255 | R255-01=真，R255-02=假 | OPEN | 431 / 1259 | 74ba2551698b / fd8e16bf6ebe |
| D00-256 | R256-01=真 | CLOSED_PRESERVED | 432 / 1260 | f9dd5726e745 / fc6308824a2d |
| D00-257 | R257-01=真，R257-02=真 | CLOSED_PRESERVED | 433 / 1261 | c4ab0feb6e3d / e5995fed8a0a |
| D00-258 | R258-01=真，R258-02=真，R258-03=假 | OPEN | 434 / 1262 | 8589695bdf52 / 870364fe2e8a |
| D00-259 | [] | EMPTY | 435 / 1263 | 75944ef04bed / b28d32fb2da9 |
| D00-260 | R260-01=真，R260-02=真，R260-03=假 | OPEN | 436 / 1264 | adf591e66426 / 8979db3480ba |
| D00-261 | R261-01=假，R261-02=假，R261-03=假，R261-04=假，R261-05=假 | OPEN | 437 / 1265 | 78d6a9f1256b / 69a48716f630 |

261 的四项新闭、三项续开、六项保全和五项新开发生在 I261.L1230–1247。技术门签在 L1248，D00 组签在 L1249–1265，技术与正式判分别在 L1266–1267。报告正文和 REPORT 行在 L1271–1279。另签交回的 actual 取样归交回记录，上海 02:23:19.241196，规范签/签件 d71f1e06133c/884a1ed4f729。

| 原物 | 固定仓库路径 | 提交 / Blob | 整件五数 |
| --- | --- | --- | --- |
| C331 | agent-workspace/lead/MYOS2-LEAD-002/331-kernel-pci-enhanced-allocation-fields-contract.md | 1847ed96246d / 0e7aedd3c43f | 105259/474/0/0/7bfb966113aa |
| AD260 | agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-ATA-IDENTIFY-CHS-ROUTING-260-review.md | 1847ed96246d / 71cd82e50906 | 368923/1100/0/0/13a54f20645f |
| K260 | agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-ata-identify-chs-routing260-reviewed-pci-enhanced-allocation-fields261.md | 1847ed96246d / b27de936fa95 | 17631/236/0/0/263aa19771e7 |
| M261 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/MANIFEST.md | 4522ca84c753 / d5f8cdf56acf | 45239/1808/0/0/68f7e69d36d6 |
| T261 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields.md | 4522ca84c753 / 0bd41485159d | 31823/896/0/0/1a3fabce9027 |
| A261 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/facts-and-boundaries.yaml | 4522ca84c753 / 9f061edb1190 | 423014/822/0/0/c147fe7c966f |
| B261 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/kernel-pci-enhanced-allocation-fields-paths.dot | 4522ca84c753 / 47709ba5c8e0 | 597212/971/0/0/4055e2856394 |
| D261 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/deferred-findings.yaml | 4522ca84c753 / 6cf9cb1fdc73 | 4335644/1301/0/0/53221b5be0cb |
| E261 | agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-enhanced-allocation-fields-261/evidence.md | 4522ca84c753 / a8b32ff16571 | 522789/2918/0/309/95280b71ab66 |

I261 内稿 Git 对象值按原字节计算为 62186a9f8f95。X19 状态中的采纳摘要与内稿 SHA-256 相同。三件发表前外 Blob 和外行偏移待定。
261 主线 G04 是 01:55:54，作者另轮 G04 是 01:57:07，六件共 5955721 字节，执行树由 2890 到 2896。作者停笔单与主线采纳的作用分别登记。
135 号合同 agent-workspace/lead/MYOS2-LEAD-002/135-user-framebuffer-mapping-contract.md、254 号合同 agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md 在 1847ed96246d 的 Blob 分别为 a06a3f2a9972、aa836c756007。该版旧合同正文未命中 lfb_linelength、VIDEO_CAPABILITY_64BIT_BASE、orig_video_isVGA 三个精确标识。本席另核两份相邻专题内容以判实际范围。
设计席本人规约实读 28 项、13 组。上述已发表三件全文分 16 段实返。含 261 署稿、交回/采纳及上期设计交回共 30 段原样实返。规约账与实物账分别据本人原生返回落证。
入口的项目正式采用 MA 1.1-r10.359。历史 216–260 外嵌 28 份，261 的本期原稿只有同发外件唯一嵌入并确认后才另加一份。

## 六件的交付和独审核收

成果目录 `agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-screen-info-fields-262/`。将来实派作者的六件如下。下文 M、T、A、B、D、E 分别对应表中顺序。每件有自己的版本、所用源和消费索引。只登记实际展开的主张与证物。公共索引记录固定 ref、提交、仓库相对路径、Blob、符号或物理键、真实行和半开字节窗、含尾五数及用途。保留原 BOM、LF/CR/TAB 的实际情况。仓库浏览导航、定义行、消费行和本机实签分别注明归属。

| 成果 | 验收内容 |
| --- | --- |
| MANIFEST.md | 从最终五件复取字节签、实值原窗、件内有解析目标的消费键、实计与各人实签时刻。核三句开工原文、本人实读和实取 G00。P1–P13 逐条列实际适用性、证位和结论。 |
| kernel-screen-info-fields.md | 分案逐格从双套给值独算 20 案。按案、边和输入槽分别核有型元组、条件高字、首空及事件。给两图、D、固定 S/P/U 的实际消费行与字段，能从本件打开。 |
| facts-and-boundaries.yaml | 完整自足的 A 图，有型成员和本侧真实上游键。每案每边唯一，分别列守卫、权限边界、实访/取得/跳过和产值，按本侧物理位置重开。 |
| kernel-screen-info-fields-paths.dot | 完整自足的 B 文本图。独立逐字节输入与本图箭头、端点、辅助依赖及首因。小端位权、宽度和高字门可以仅据 B 重算。以 DOT 文本核查。 |
| deferred-findings.yaml | 对八项逐一列 261 的原诊与本批可回开补证、261 冻结与采纳的不同状态、未有原证的部分和独审所需条件。保留具名历史判、D00 组及旧门首签出处。若实有新技术门，再列本人与已冻结两图的首登关系。 |
| evidence.md | 17 个正式定义槽及实际普通窗、各件被消费的位置、三版探针与完整反向取源。逐对重开 A、B 全部 280 个案边坐标并列两侧原根、原值、事件序、传播和差异。另列普通值题给与源码确定部分，以及各签署阶段产生的真实事件。 |

协议 P2/P6 的正式槽只在 E 计一次。每个 Q 槽给 `仓库路径::宏名`、支持该定义的 1–5 行逐字有效原文、定点链接、命题、各件后续消费位置。“定义、普通窗与三版探针”一节列出的 17 个单行宏，整行均取其定义。按原字节取 TAB、空格及行尾。若证物全部达到条件，六件 P6 才可实记 17/17/0。任何实际新增标记都须重数正式总数。缺强制锚须据原实况退回。S/P/U 的成员窗、P 的注释和引入、三版探针、开工原句、历史文献与普通值另列，不重复计入宏槽。每件的 actual_use 逐项指向真正消费的原子符号及实值窗口。

作者先完成 28 项规约和本合同、同发 261 裁定（含具名原稿）及检查点，在本人原生返回逐段确认。随后本人实际首次 G00 核四 ref/commit/tree、两 PR 六列讨论分页至空、旧件与六个目标、真实派单和最新 Owner 决定，保留当时刻和证位。自 218 起沿用实际顺序，保留 217 首次事件和退单历史。开工三句回正式仓库的 conventions.md §1 第 2 条、00-gpt-task-protocol-v2.md 的 P2 标题、63-github-write-retry-and-readback.md 的独立回读原句。按本期原版核行和含尾字节。

A、B 各自完成后分别从自己的全部 280 格实际取样并记原返。再从两份定稿独立全取 560 格作 COMPARE。发生影响这些格的改动，则对最终原物再核且保留原事件。FIRST 仅在比较以后有新门时发生，另取 112 格。D、T、E、M 各自签前重取 C03、C08、C12、C20 双侧 112 格及相应物证，原生确认在前，记录 P13 和签署在后。缺 FIRST 即按无新首登记账。各阶段数、每期去重量、个人签前样以及作者/独审全图各自列实数。索引与清单的实际消费附原行和字节窗，不能靠邻行标题复验。

独审在实派并确认作者本人正式 G04 和 STOP_WRITING 后，从最终两图独立全解 560 格。对八项、六项保全、其他本轮新退项、当期实判的技术门、D00、技术与正式裁定、报告正文及交回逐笔以本批四案与相应直接证物另取、另返、另签，结果可按项不同。后继设计席在本批完成采纳并获委派后，对合同和交回分别从 262 的采纳、六件、交回、停笔与双侧四案取样。每笔用本人原生实例及当轮实际 UTC/上海时刻、零起序/物理行/原行签、样本签、规范签与最终签件字节签。P13 采用本人的最近和累计六数（输入、缓存命中、缓存写入、输出、推理输出、总计），附截至签署的最大单次输入原事件、当笔和当时累计六数、可见上下文限。开工、首登、后认、签正文、报告交回、采纳和发表的版号与先后分别记录。

P3/P4 按三版固定对象各回读两支探针，登记实际取得渠道、比较时刻、字节和限制。P5/P7 按原证界定结论。P8 的补证进入新件，既有原稿留其原版。P9 可做文书项的逐项核对，完整本机 P9 与项目运行记 NOT_RUN。P10 核数据、依赖方向、守卫、首空、终端及有型值。P11 对具名阅读、真实派单和首笔 G00 分开登记。P12 阶段 2 只做固定文字和普通值核算。项目程序、项目脚本、编译、预处理、链接、Graphviz、VM、模拟器、实机、真实 I/O、安全测试和密码分析均不在本题内。未观察的活动对象及真实消费由有权者另给适当原证方可重开。

X19 唯一串行发表。先对照第 63 号规范核 PR16/17 原文及分页、固定/活动 Contents 与 Git/API Blob，单父提交和净增文件、评论身份/时刻/新旧差量。作者发表物经本人另轮 G04 后显式停笔。独审、主线采纳、同轮裁定/检查点/后继合同三件发表与独立回读依实际发生入账。压缩后先单独只读恢复本人进度、末笔完整原返、断点与最新后决，再继续。

261 三件发表并实回读后才计本窗 1/5、X19 1/20。265 达 5/5 暂停独立核后决及在途，依 Owner 261–270 同轮令续第二窗。270 实际裁定及 271 合同连同检查点发表回读后暂停，271 等另令。持续至 280 时在该批各席收尾与发表回读后办理换代。第 300 批或提前全部完成即停。本设计不计一次发表。

261 作者 G04 后基线为 992 正项、4244 零命中项。主线计划新增 9 个正项，其中 8 个从原负转正。118 个本次要求零命中，含 110 个新增。条件推算发表后为 1001/4346，以实际 G04 为准。261 原 TASK_RELEASE、FIVE_BATCH_HOLD 与既有作者 FORMAL_DELIVERY 仍在原凭据。此次正项为 261 的独审、限定技术判、正式退文、四项新闭、D00-254 实闭及 262 TASK_RELEASE。

## 设计席署名

MYOS2-LEAD-002-CODEX-DESIGN-262，实例 01a2cd58-6064-7e40-9410-6271ccb23e7f，原生轮 01a2cd58-63b5-7400-ba68-aa272fff4397，gpt-6.2-astra / max，UNATTESTED。2027-01-01T02:42:59.917248+08:00 签署本合同。正文含尾 44289 字节，签 4b531debdf42。另取 261 两图 C02/C07/C15/C18 共 96 格，每侧 48/34/14/34。原生返回 738/739/2026-12-31T18:41:39.305Z/28aef9d4008c，样本 9d42d42be564，规范签 b0f6e25a8287，签件字节 833a4959a306。

本笔 P13 最近事件 739/740/2026-12-31T18:41:39.306Z/08e28e0a3275，最近六数 237895/236218/0/1726/837/239621，累计 14832549/14159177/0/54319/13028/14886868。最大单次输入事件 277/278/2026-12-31T18:27:37.637Z/e3ab4c43d3ef，当笔 242500/241058/0/33/0/242533，当时累计 5384771/5161634/0/10900/2833/5395671。可见上下文限 258400。
