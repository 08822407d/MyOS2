---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-PCIE-SRIOV-VF-GEOMETRY-250
batch: 250
record_type: pcie_sriov_vf_geometry_analysis
evidence_class: 固定源码、普通给值及具名原件
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-28'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_short12: f21383539878
exec_parent_short12: bd9bffee224a
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/320-kernel-pcie-sriov-vf-geometry-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-28-pcie-resizable-bar-sizes249-reviewed-pcie-sriov-vf-geometry250.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/include/linux/device/pci.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/tasks/00-gpt-task-protocol-v2.md
- agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md
- facts-and-boundaries.yaml
- kernel-pcie-sriov-vf-geometry-paths.dot
- deferred-findings.yaml
status: final
phase: 2
open_questions:
- R249-01 补正及 D00-249 的一员集合各待独立复核和具名裁定。
- 实际 PF/VF 归属、配置字段采用、启用、枚举及页映射仍须有另授权原证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-110
author_task_id: 01a2ba21-d988-7300-a515-9cca04aa7079
turn_id: 01a2ba21-e1d0-7582-bf0f-d994efa536c0
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
signed_at: '2026-12-28T09:23:44.814529+08:00'
P13:
  native:
    ordinal: 764
    physical: 765
    utc: '2026-12-28T01:23:40.246Z'
    sha256_short12: c99b9f33b81e
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 166577
  - 166420
  - 0
  - 88
  - 0
  - 166665
  total:
  - 21440206
  - 20820610
  - 0
  - 75655
  - 11998
  - 21515861
  peak_input: 444762
  peak_native:
    ordinal: 408
    physical: 409
    utc: '2026-12-28T01:09:57.643Z'
    sha256_short12: 87a76ea09002
  context_window: 475000
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
preprocessing: NOT_RUN
compilation: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
VM: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
real_use_C320:
- path: agent-workspace/lead/MYOS2-LEAD-002/320-kernel-pcie-sriov-vf-geometry-contract.md
  version: f21383539878
  blob: 8ad4ead72e32
  five:
  - 45439
  - 369
  - 0
  - 89
  - eb392cc5c594
  last:
    lines:
    - 369
    - 369
    five:
    - 389
    - 1
    - 0
    - 0
    - b5587c6b4126
  window:
    lines:
    - 92
    - 113
    five:
    - 4041
    - 22
    - 0
    - 0
    - 65c9b833c06d
- path: agent-workspace/lead/MYOS2-LEAD-002/320-kernel-pcie-sriov-vf-geometry-contract.md
  version: f21383539878
  blob: 8ad4ead72e32
  five:
  - 45439
  - 369
  - 0
  - 89
  - eb392cc5c594
  last:
    lines:
    - 369
    - 369
    five:
    - 389
    - 1
    - 0
    - 0
    - b5587c6b4126
  window:
    lines:
    - 117
    - 140
    five:
    - 2459
    - 24
    - 0
    - 0
    - b60f216b9160
dotted_routes:
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E01
  - definition
  line: 467
  five:
  - 364
  - 1
  - 0
  - 0
  - 12fcd4138189
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E02
  - definition
  line: 487
  five:
  - 438
  - 1
  - 0
  - 0
  - 14eebcb67305
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E03
  - definition
  line: 507
  five:
  - 501
  - 1
  - 0
  - 0
  - 6c391c3783b2
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E04
  - definition
  line: 527
  five:
  - 493
  - 1
  - 0
  - 0
  - bf3e6b4b4c3c
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E05
  - definition
  line: 547
  five:
  - 427
  - 1
  - 0
  - 0
  - f9c2e00d0994
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E06
  - definition
  line: 567
  five:
  - 414
  - 1
  - 0
  - 0
  - 623f0eedc68c
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E07
  - definition
  line: 587
  five:
  - 462
  - 1
  - 0
  - 0
  - ba88385627c3
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E08
  - definition
  line: 607
  five:
  - 650
  - 1
  - 0
  - 0
  - 3a1b167039be
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E09
  - definition
  line: 627
  five:
  - 732
  - 1
  - 0
  - 0
  - a9b265e07c80
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E10
  - definition
  line: 647
  five:
  - 447
  - 1
  - 0
  - 0
  - 0d903fd120fc
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E11
  - definition
  line: 667
  five:
  - 440
  - 1
  - 0
  - 0
  - c5094f825eb0
- file: kernel-pcie-sriov-vf-geometry-paths.dot
  key:
  - E12
  - definition
  line: 687
  five:
  - 691
  - 1
  - 0
  - 0
  - bab4b91df078
frozen_D:
  file: deferred-findings.yaml
  record:
    blob: a4894c368943
    five:
    - 4863308
    - 2609
    - 0
    - 0
    - ed62a2b04864
    last:
      lines:
      - 2609
      - 2609
      five:
      - 145
      - 1
      - 0
      - 0
      - 68da07de9fbe
  key: /R249_reconstructions
  origin:
    ordinal: 756
    physical: 757
    utc: '2026-12-28T01:23:36.151Z'
    sha256_short12: '624005782470'
T_sample:
  short12: f8219376b847
  return:
    ordinal: 763
    physical: 764
    utc: '2026-12-28T01:23:40.245Z'
    sha256_short12: 01e043e94324
  counts:
  - 96
  - 70
  - 26
  - 70
  at: '2026-12-28T09:23:40.230187+08:00'
---

# PCIe SR-IOV 的 VF 数量、候选路由号与页尺寸

同一 PF 的配置观察是本题的作用域。完整字宽、存在性和原值依次核，保留已取得的坐标及原值和首次不足位置。H 的扩展头取值和 0x0010 扩展 ID 证明见 Q01–Q04。传统能力号同值的文字定位另见 R.L225。

数量边取得 I、T、N 后同时报 I≤T 和 N≤T。序号边同时报 j<T 与 j<N。路由边按 j<T、j<N 检查后才取本 PF 的 O、S、p，按 C320.L107 计算 t=p+O+j×S，上界以内用除余取得 bus/devfn。描述边另查 VFE、路由、DID 和同一 PF 的段号。支持页和系统页各自从掩码列出位位置，页选择按 C320.L111 解释空、多位、支持和不支持，单位置按 4096×2^k 算出字节。

四数依次表示格、有值、缺席、结果事件。两图各 216/161/55/161，合计 432/322/110/322。四案每图 48/35/13/35，合计 96/70/26/70。

## 十八案

控制为 VFE/MSE/ARI。数量为 I/T/N 及两个关系。

| 案/PF | 控制 E03 | 数量 E04 | 序号 E07 | 路由 E08 | DID E06 | 描述 E09 | U E10 | Y E11 | 选择 E12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01/P0 | [true,true,true] | [4,8,4,true,true] | [1,true,true] | [3,10] | 4660 | [0,3,10,4660] | [0,2,4] | [2] | ["SUPPORTED",2,16384] |
| C02/P0 | [false,false,false] | [0,0,0,true,true] | [0,false,false] | j<T | 4660 | VFE | [] | [] | ["EMPTY",null,null] |
| C03/P0 | [true,false,false] | [1,16,8,true,true] | [7,true,true] | [3,11] | 4660 | [0,3,11,4660] | [0] | [3] | ["UNSUPPORTED",3,32768] |
| C04/P1 | [true,true,true] | [4,8,4,true,true] | [0,true,true] | [3,8] | 4660 | [7,3,8,4660] | [0,31] | [31] | ["SUPPORTED",31,8796093022208] |
| C05/P0 | [false,true,true] | [4,8,4,true,true] | [1,true,true] | [3,10] | 4660 | VFE | [0,2] | [0,2] | ["MULTI",null,null] |
| C06/P0 | [true,true,true] | [4,8,4,true,true] | [4,true,false] | j<N | 4660 | E08 | [0,2,4] | [2] | ["SUPPORTED",2,16384] |
| C07/P0 | [true,true,true] | [9,8,9,false,false] | [8,false,true] | j<T | 4660 | E08 | [0,2,4] | [2] | ["SUPPORTED",2,16384] |
| C08/P0 | E02 | E02 | E04 | E07 | E02 | E03 | E02 | E02 | E10 |
| C09/P0 | E02 | E02 | E04 | E07 | E02 | E03 | E02 | E02 | E10 |
| C10/P0 | [true,true,true] | T.width | E04 | E07 | D.width | E08 | U.width | Y.width | E10 |
| C11/P0 | [true,true,true] | [4,8,4,true,true] | [1,true,true] | [3,10] | 4660 | [0,3,10,4660] | [0,2,4] | Y.width | E11 |
| C12/P0 | [true,true,true] | [4,8,4,true,true] | [1,true,true] | E05 | 4660 | E08 | [0,2,4] | [2] | ["SUPPORTED",2,16384] |
| C13/P0 | [true,true,true] | [4,8,4,true,true] | [1,true,true] | E05 | 4660 | E08 | [0,2,4] | [2] | ["SUPPORTED",2,16384] |
| C14/P0 | L.present | [4,8,4,true,true] | [1,true,true] | [3,10] | 4660 | E03 | [0,2,4] | [2] | ["SUPPORTED",2,16384] |
| C15/P0 | [true,true,true] | [4,8,4,true,true] | [1,true,true] | [3,10] | D.present | E06 | [0,2,4] | [2] | ["SUPPORTED",2,16384] |
| C16/P0 | [true,true,true] | [4,8,4,true,true] | [0,true,true] | t<=65535 | 4660 | E08 | [0,2,4] | [0] | ["SUPPORTED",0,4096] |
| C17/P0 | [true,true,true] | [4,8,4,true,true] | [0,true,true] | [255,255] | 0 | [0,255,255,0] | [0] | [0] | ["SUPPORTED",0,4096] |
| C18/P1 | [true,true,true] | [4,8,4,true,true] | [1,true,true] | [3,10] | 4660 | [7,3,10,4660] | U.present | [2] | E10 |

- C01　默认 P0，j=1，p=0x02f8，t=0x030a，位2为 16384 字节。
- C02　三个数量为0，E07 输出两个 false，E08 在 j<T 止。E03 三个清位仍有值，E09 在 VFE 止，E10/E11 给空集合。
- C03　j=7，t=0x030b。系统单位置3有换算字节，支持集合只有0。
- C04　同偏移取 P1，段7。p=0x02f8，j=0，t=0x0308。位31换算 8796093022208 字节。题给 P0 页字属于另一个对象。
- C05　MSE/ARI 置位，VFE 为清。E08 本身可求。两个系统位置给 MULTI。
- C06　j<T 通过、j<N 失败，E08 未到 E05；E05 的 O/S 仍各自可求。
- C07　I=9、T=8、N=9，E04 两数量关系均为 false。E07 得 [8,false,true]；E08 在第一守卫止。
- C08　E01 完整解出 ID=21，E02 实访 21 与 16 的比较，E02 零结果事件。
- C09　H 的地址宽度可走，存在性缺见证，E02 停在依赖步骤，ID 比较未访。
- C10　lim=0x18f。I 的 [0x18c,0x18e) 可取，T 的 [0x18e,0x190) 只可取一字节，首缺 0x18f。N 未访。D、U、Y 另各核宽度。
- C11　lim=0x1a0。U 的 [0x19c,0x1a0) 完整，Y 的 [0x1a0,0x1a4) 无可取宽度。E12 到 E11 依赖止。
- C12　O 宽度检查后缺见证，S 未访。E08 到 E05 依赖访问，O/S 的组合值缺席。
- C13　E05 实取 O=16，继在 S 存在性止。E08 的 E05 依赖缺值，t 未访。
- C14　L 缺见证。E09 停在 E03，路由、DID、页仍看各自原边。
- C15　D 缺见证。E09 先取得 E08，再因 E06 缺值停，segment 未访。
- C16　0xfffc+4=65536，保留越界整数，路由格无输出，页选择仍可求。
- C17　0xfffc+3=65535，路由给 [255,255]。DID=0 是整数，E09 合成同 PF 的候选描述。
- C18　P1 的 U 缺见证，E11 仍输出 [2]。E12 在 E10 停。P0 同偏移原字属于 P0。

## 源定义的实用位置

- Q01　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L704／efa5b88867b2。E01 的 decode_header 取 H 的低 16 位作为扩展 ID。
- Q02　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L705／8cda69b75d62。E01 的 decode_header 取 (H >> 16) & 15，保留版本。
- Q03　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L706／68b5e0b14bcd。E01 的 decode_header 取 (H >> 20) & 0xffc，给 next 数字。
- Q04　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L723／932d064c26ef。E02 对取得的扩展 ID 作 0x0010 比较。C08 实访失败，C09 未达比较。
- Q05　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L944／6af679f53c74。E03 用控制偏移定位 L，按宽度、存在性、取字的次序走。C14 到存在性。
- Q06　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L945／d554c83dd9e1。E03 用 VFE 位求布尔值，E09 从 E03 取得布尔值再判守卫，false 也已访问。
- Q07　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L948／95635bd17cab。E03 用 MSE 位求布尔值，保留给值位状态。
- Q08　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L949／a21ee28c06fe。E03 用 ARI 位求布尔值，保留给值位状态。
- Q09　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L952／121674dde0e9。E04 定位并取得 I，实际到达时比较 I≤T。C10 的 I 已取得。
- Q10　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L953／9438c3992ec7。E04 定位 T 并比较 I≤T、N≤T。E07 从 E04 取 T 判断 j<T。
- Q11　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L954／d42ad54566f2。E04 定位 N 并比较 N≤T。E07 从 E04 取 N 判断 j<N。
- Q12　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L956／ecfb073c9c9e。E05 先访问 O。E08 两守卫通过后取 E05.output 的 O 投影参加 t。
- Q13　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L957／8ebfbc3c2b39。E05 后访问 S。E08 两守卫通过后取 E05.output 的 S 投影参加 t。
- Q14　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L958／233872b04d65。E06 获得 D 原字，E09 需要同 PF 的 E06.output。C17 的 0 是有值。
- Q15　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L959／4d94ed42c8a4。E10 取得 U 并列置位。E12 先取 E10.output，单个系统位时核成员。
- Q16　mykernel/include/uapi/asm-generic/pci_regs.h@a039d9803ade L960／7e9e8dd4fbc4。E11 取得 Y 并列置位。E12 有 E10 才取 E11.output，随后判集合长度。
- O01　mykernel/include/linux/device/pci.h@a039d9803ade L249–251／28ed1edfc934。P249–251 的注释用于解释 bus/devfn 高低字节。实际 p、t 和输出字节由 C320.L92、L107 与对应给值。
- O02　mykernel/include/linux/device/pci.h@a039d9803ade L2455–2456／81ea30b2cd7b。P2455–2456 的注释提供两个查询名称。十八案的边内查用为空。

## 两侧逐案的原格

每条记录按边顺序给 A 的格行、B 的格行和载荷短签。A 的键为 cells／案／边，B 的键为对应有向边和 case_案号。A/B 原格各自保存完整轨迹和来源。

- C01　`[["E01",482,468,"1013c513a32b"],["E02",483,488,"064854aefa70"],["E03",484,508,"e185d85e45c6"],["E04",485,528,"ba7f1d8d9e23"],["E05",486,548,"8648d42127d3"],["E06",487,568,"1f827061766b"],["E07",488,588,"3ddb82a5c3c0"],["E08",489,608,"6e61e5118dcb"],["E09",490,628,"926684f3beb9"],["E10",491,648,"943f1355fb30"],["E11",492,668,"da8685ce2598"],["E12",493,688,"15f196e3695a"]]`
- C02　`[["E01",495,469,"e5587daa0c54"],["E02",496,489,"9203a56a615f"],["E03",497,509,"b40c67b456bf"],["E04",498,529,"9ca43c90036c"],["E05",499,549,"29e3abfe70f5"],["E06",500,569,"3ee8a93d12c6"],["E07",501,589,"126946b846a0"],["E08",502,609,"14d17f5a8401"],["E09",503,629,"73c8fc966197"],["E10",504,649,"20781662e46c"],["E11",505,669,"bd7bc5623032"],["E12",506,689,"951765921e30"]]`
- C03　`[["E01",508,470,"52a5ecaa235a"],["E02",509,490,"7de837ce512b"],["E03",510,510,"4968334d5e41"],["E04",511,530,"00881c71eb23"],["E05",512,550,"5f0dbb13952f"],["E06",513,570,"24d96e18cc5f"],["E07",514,590,"9a3540a4cdae"],["E08",515,610,"c8643c10c4dc"],["E09",516,630,"53c0a46b3d92"],["E10",517,650,"f4a06d45e8e3"],["E11",518,670,"91865b364e19"],["E12",519,690,"39528bde41aa"]]`
- C04　`[["E01",521,471,"4dcfd221f8f1"],["E02",522,491,"3df92c42754a"],["E03",523,511,"6bccc0e46607"],["E04",524,531,"429f87c00c35"],["E05",525,551,"44a8f4228bab"],["E06",526,571,"71bb58e3fe2a"],["E07",527,591,"a87c3ba4a8fe"],["E08",528,611,"5217c48e2dbd"],["E09",529,631,"dd945f93c731"],["E10",530,651,"2ebf7504d60e"],["E11",531,671,"c27b249a1d3c"],["E12",532,691,"401c7d9ea33c"]]`
- C05　`[["E01",534,472,"efbef23f0b44"],["E02",535,492,"31cbab3ca1eb"],["E03",536,512,"565b6345ba5d"],["E04",537,532,"6d93b6c50db3"],["E05",538,552,"ef25bad1279a"],["E06",539,572,"abe619b40d1d"],["E07",540,592,"b40bd22f324c"],["E08",541,612,"ec0aad3f7807"],["E09",542,632,"37daa612ad57"],["E10",543,652,"ba34f1da8428"],["E11",544,672,"488a2fa1588f"],["E12",545,692,"80783ff3f524"]]`
- C06　`[["E01",547,473,"cedb4a0867d2"],["E02",548,493,"56a815a6ebf5"],["E03",549,513,"e74e8bb55ffd"],["E04",550,533,"5b79b5b8a4f4"],["E05",551,553,"2ff0f6b965f4"],["E06",552,573,"fb65997583b1"],["E07",553,593,"1b151fa74a6a"],["E08",554,613,"c6a5de2fd92c"],["E09",555,633,"06912c0f4ea3"],["E10",556,653,"6fec9cf142f2"],["E11",557,673,"46d81eef1e28"],["E12",558,693,"b6229f40c2c3"]]`
- C07　`[["E01",560,474,"58e44dfddd1e"],["E02",561,494,"6907a3caa350"],["E03",562,514,"ac939ceb5628"],["E04",563,534,"ae3ebc4f64c3"],["E05",564,554,"30434e6605c0"],["E06",565,574,"2c9b6b0afdfc"],["E07",566,594,"8f4cbe298395"],["E08",567,614,"14106d15b110"],["E09",568,634,"c00404ee899b"],["E10",569,654,"131aa0ae0974"],["E11",570,674,"7bf0bce0880a"],["E12",571,694,"24a6ec5df265"]]`
- C08　`[["E01",573,475,"ae46c1adaa29"],["E02",574,495,"38b61267cd6c"],["E03",575,515,"99db4363f601"],["E04",576,535,"398062b5f4b3"],["E05",577,555,"7620b378d4b2"],["E06",578,575,"a2e0a727f14d"],["E07",579,595,"7fbd37005dd8"],["E08",580,615,"8aaef69935a9"],["E09",581,635,"187dcbbfc65a"],["E10",582,655,"468ffff44f64"],["E11",583,675,"7c5c6b6f9aab"],["E12",584,695,"ad0816e7b573"]]`
- C09　`[["E01",586,476,"b846fdd788b2"],["E02",587,496,"95f0bb0f05f9"],["E03",588,516,"43e9ad51390e"],["E04",589,536,"652112342ea1"],["E05",590,556,"bf3d493b292e"],["E06",591,576,"ee7e3b3f79f0"],["E07",592,596,"87cab2ba5f10"],["E08",593,616,"2acda00db6a6"],["E09",594,636,"98ead00b2a6f"],["E10",595,656,"0b921e359063"],["E11",596,676,"9a40aebc8ad6"],["E12",597,696,"399dfe62c3a3"]]`
- C10　`[["E01",599,477,"3db8149da5a1"],["E02",600,497,"9e5410599e4e"],["E03",601,517,"b02b92766a8b"],["E04",602,537,"86f49391d7e8"],["E05",603,557,"191a466ef854"],["E06",604,577,"d9b2ddec8c76"],["E07",605,597,"24dbb4491e8c"],["E08",606,617,"0be54c224153"],["E09",607,637,"2d40e6efac06"],["E10",608,657,"f20179e42004"],["E11",609,677,"85334d8d0b2f"],["E12",610,697,"533c88da7a0d"]]`
- C11　`[["E01",612,478,"fed145a85f4b"],["E02",613,498,"34f6f38e5ee6"],["E03",614,518,"5224ef96c2f2"],["E04",615,538,"6a95f875b1d3"],["E05",616,558,"1d19033543b8"],["E06",617,578,"2a61277ae961"],["E07",618,598,"0697797e55bb"],["E08",619,618,"2e2d5d15bd09"],["E09",620,638,"1dc21980d1e4"],["E10",621,658,"564080b1d120"],["E11",622,678,"723da78861f3"],["E12",623,698,"d55d16d39f93"]]`
- C12　`[["E01",625,479,"8dfa549b2bd8"],["E02",626,499,"a24b8e64f250"],["E03",627,519,"545dcb3608f1"],["E04",628,539,"62dea7582b08"],["E05",629,559,"8e48661c8110"],["E06",630,579,"6127ed0ebcd9"],["E07",631,599,"c755600bae2f"],["E08",632,619,"5f2b44436913"],["E09",633,639,"f5a91e6c45f4"],["E10",634,659,"7e8f5694cd37"],["E11",635,679,"1f07f5b9ae0d"],["E12",636,699,"1bcb1526f412"]]`
- C13　`[["E01",638,480,"73d52dce84bb"],["E02",639,500,"bb041611220c"],["E03",640,520,"e136db2b5240"],["E04",641,540,"561605484a66"],["E05",642,560,"20b2d6a76d6f"],["E06",643,580,"3af265b7bf41"],["E07",644,600,"05f65f847ffa"],["E08",645,620,"487e58baec79"],["E09",646,640,"73a288e45731"],["E10",647,660,"b9c1237cb6e2"],["E11",648,680,"adf14aa716c4"],["E12",649,700,"e22c63bf5de5"]]`
- C14　`[["E01",651,481,"b8d3fd408106"],["E02",652,501,"7416aea2950d"],["E03",653,521,"0e6392f8b311"],["E04",654,541,"4a3a3999d13c"],["E05",655,561,"8fa1c128076c"],["E06",656,581,"dfc3dec1f37a"],["E07",657,601,"bafac973a19d"],["E08",658,621,"bc10e3f91164"],["E09",659,641,"9c6f3ac4b66e"],["E10",660,661,"22796a22f9e4"],["E11",661,681,"785107c751ec"],["E12",662,701,"b88cf60f8596"]]`
- C15　`[["E01",664,482,"d04005131dd6"],["E02",665,502,"055a6f6c0ece"],["E03",666,522,"a2cbfa2f096e"],["E04",667,542,"dad318b74319"],["E05",668,562,"3410e8196b68"],["E06",669,582,"a68052c3da69"],["E07",670,602,"b369d96f9fdc"],["E08",671,622,"39672fcf1704"],["E09",672,642,"02e14a0f6637"],["E10",673,662,"a0ae938173ae"],["E11",674,682,"005c1777ec6c"],["E12",675,702,"ab3c25641ab6"]]`
- C16　`[["E01",677,483,"253d8a195943"],["E02",678,503,"dcc8f3c0a4b3"],["E03",679,523,"76f0e1c36a86"],["E04",680,543,"a2eadad9eff8"],["E05",681,563,"3d8f57205bf3"],["E06",682,583,"79acf6900917"],["E07",683,603,"e768b8dab223"],["E08",684,623,"d7eb6f80a5ba"],["E09",685,643,"d0427eae1d8b"],["E10",686,663,"805579f51cc4"],["E11",687,683,"774cfa0a3307"],["E12",688,703,"9fbe056a71bb"]]`
- C17　`[["E01",690,484,"0bbabb02e20b"],["E02",691,504,"6bade893830e"],["E03",692,524,"071ef2553f64"],["E04",693,544,"dcb3b9fc65ea"],["E05",694,564,"6d9dfbf87bb4"],["E06",695,584,"14a7fbb914b0"],["E07",696,604,"ac79a88c8dd3"],["E08",697,624,"e5c6e082771d"],["E09",698,644,"27a7eaff4d4b"],["E10",699,664,"7a751306aba1"],["E11",700,684,"beed8af9b6f5"],["E12",701,704,"f84f42c494a4"]]`
- C18　`[["E01",703,485,"c7a2b5914617"],["E02",704,505,"15ec4135d356"],["E03",705,525,"61482449973f"],["E04",706,545,"a30122695a4a"],["E05",707,565,"8982dea7220e"],["E06",708,585,"367b3c3257fe"],["E07",709,605,"f2e8b5772ec1"],["E08",710,625,"3a11e24fc34c"],["E09",711,645,"79ad1add4fbd"],["E10",712,665,"390137cf34b6"],["E11",713,685,"0d9a6c21f920"],["E12",714,705,"8a66f24ee847"]]`

## 上轮按访问实证补正

D 冻结的逐格建议打开原比较、偏移定位或索引判据。二十处在旧索引为未用的同时，原格有具名实访记录。另外十六处记录本边在较后前提停下前已经取得上游输入，单独交独审。当前 R249-01 等独审逐处判定，D00-249 的一员原签仍为 false。U250-01 等另授同一 PF 与配置观察及实际采用的原证。

- A-Q04-E02　访问 17，旧实记 16，已取得 16，未访 1，有结果 16。
- B-Q04-E02　访问 17，旧实记 16，已取得 16，未访 1，有结果 16。
- A-Q05-E03　访问 16，旧实记 14，已取得 15，未访 2，有结果 14。
- B-Q05-E03　访问 16，旧实记 14，已取得 15，未访 2，有结果 14。
- A-Q07-E04　访问 16，旧实记 13，已取得 14，未访 2，有结果 13。
- B-Q07-E04　访问 16，旧实记 13，已取得 14，未访 2，有结果 13。
- A-Q08-E11　访问 12，旧实记 9，已取得 9，未访 6，有结果 9。
- B-Q08-E11　访问 12，旧实记 9，已取得 9，未访 6，有结果 9。
- A-Q13-E10　访问 18，旧实记 17，已取得 18，未访 0，有结果 17。
- B-Q13-E10　访问 18，旧实记 17，已取得 18，未访 0，有结果 17。

## 本件独立取数

本次原生读回逐格列值、直接停因、结果事件数、完整载荷短签及实际格行和定义行。案边格保全有序步骤、输入坐标、取到的值、未访步骤和首源。

| 侧、案、边 | 格行 | 定义行 | 输出 | 直接停因 | 事件数 | 载荷短签 |
| --- | ---: | ---: | --- | --- | ---: | --- |
| A-C02-E01 | 495 | 468 | `[16,1,672]` | 已得 | 1 | e5587daa0c54 |
| A-C02-E02 | 496 | 469 | `["P0",384]` | 已得 | 1 | 9203a56a615f |
| A-C02-E03 | 497 | 470 | `[false,false,false]` | 已得 | 1 | b40c67b456bf |
| A-C02-E04 | 498 | 471 | `[0,0,0,true,true]` | 已得 | 1 | 9ca43c90036c |
| A-C02-E05 | 499 | 472 | `[16,2]` | 已得 | 1 | 29e3abfe70f5 |
| A-C02-E06 | 500 | 473 | `4660` | 已得 | 1 | 3ee8a93d12c6 |
| A-C02-E07 | 501 | 474 | `[0,false,false]` | 已得 | 1 | 126946b846a0 |
| A-C02-E08 | 502 | 475 | `null` | INDEX_OUTSIDE_TOTAL | 0 | 14d17f5a8401 |
| A-C02-E09 | 503 | 476 | `null` | VFE_CLEAR | 0 | 73c8fc966197 |
| A-C02-E10 | 504 | 477 | `[]` | 已得 | 1 | 20781662e46c |
| A-C02-E11 | 505 | 478 | `[]` | 已得 | 1 | bd7bc5623032 |
| A-C02-E12 | 506 | 479 | `["EMPTY",null,null]` | 已得 | 1 | 951765921e30 |
| A-C04-E01 | 521 | 468 | `[16,1,672]` | 已得 | 1 | 4dcfd221f8f1 |
| A-C04-E02 | 522 | 469 | `["P1",384]` | 已得 | 1 | 3df92c42754a |
| A-C04-E03 | 523 | 470 | `[true,true,true]` | 已得 | 1 | 6bccc0e46607 |
| A-C04-E04 | 524 | 471 | `[4,8,4,true,true]` | 已得 | 1 | 429f87c00c35 |
| A-C04-E05 | 525 | 472 | `[16,2]` | 已得 | 1 | 44a8f4228bab |
| A-C04-E06 | 526 | 473 | `4660` | 已得 | 1 | 71bb58e3fe2a |
| A-C04-E07 | 527 | 474 | `[0,true,true]` | 已得 | 1 | a87c3ba4a8fe |
| A-C04-E08 | 528 | 475 | `[3,8]` | 已得 | 1 | 5217c48e2dbd |
| A-C04-E09 | 529 | 476 | `[7,3,8,4660]` | 已得 | 1 | dd945f93c731 |
| A-C04-E10 | 530 | 477 | `[0,31]` | 已得 | 1 | 2ebf7504d60e |
| A-C04-E11 | 531 | 478 | `[31]` | 已得 | 1 | c27b249a1d3c |
| A-C04-E12 | 532 | 479 | `["SUPPORTED",31,8796093022208]` | 已得 | 1 | 401c7d9ea33c |
| A-C10-E01 | 599 | 468 | `[16,1,672]` | 已得 | 1 | 3db8149da5a1 |
| A-C10-E02 | 600 | 469 | `["P0",384]` | 已得 | 1 | 9e5410599e4e |
| A-C10-E03 | 601 | 470 | `[true,true,true]` | 已得 | 1 | b02b92766a8b |
| A-C10-E04 | 602 | 471 | `null` | TRUNCATED_SCALAR | 0 | 86f49391d7e8 |
| A-C10-E05 | 603 | 472 | `null` | TRUNCATED_SCALAR | 0 | 191a466ef854 |
| A-C10-E06 | 604 | 473 | `null` | TRUNCATED_SCALAR | 0 | d9b2ddec8c76 |
| A-C10-E07 | 605 | 474 | `null` | UPSTREAM_ABSENT | 0 | 24dbb4491e8c |
| A-C10-E08 | 606 | 475 | `null` | UPSTREAM_ABSENT | 0 | 0be54c224153 |
| A-C10-E09 | 607 | 476 | `null` | UPSTREAM_ABSENT | 0 | 2d40e6efac06 |
| A-C10-E10 | 608 | 477 | `null` | TRUNCATED_SCALAR | 0 | f20179e42004 |
| A-C10-E11 | 609 | 478 | `null` | TRUNCATED_SCALAR | 0 | 85334d8d0b2f |
| A-C10-E12 | 610 | 479 | `null` | UPSTREAM_ABSENT | 0 | 533c88da7a0d |
| A-C18-E01 | 703 | 468 | `[16,1,672]` | 已得 | 1 | c7a2b5914617 |
| A-C18-E02 | 704 | 469 | `["P1",384]` | 已得 | 1 | 15ec4135d356 |
| A-C18-E03 | 705 | 470 | `[true,true,true]` | 已得 | 1 | 61482449973f |
| A-C18-E04 | 706 | 471 | `[4,8,4,true,true]` | 已得 | 1 | a30122695a4a |
| A-C18-E05 | 707 | 472 | `[16,2]` | 已得 | 1 | 8982dea7220e |
| A-C18-E06 | 708 | 473 | `4660` | 已得 | 1 | 367b3c3257fe |
| A-C18-E07 | 709 | 474 | `[1,true,true]` | 已得 | 1 | f2e8b5772ec1 |
| A-C18-E08 | 710 | 475 | `[3,10]` | 已得 | 1 | 3a11e24fc34c |
| A-C18-E09 | 711 | 476 | `[7,3,10,4660]` | 已得 | 1 | 79ad1add4fbd |
| A-C18-E10 | 712 | 477 | `null` | SCALAR_WITNESS_MISSING | 0 | 390137cf34b6 |
| A-C18-E11 | 713 | 478 | `[2]` | 已得 | 1 | 0d9a6c21f920 |
| A-C18-E12 | 714 | 479 | `null` | UPSTREAM_ABSENT | 0 | 8a66f24ee847 |
| B-C02-E01 | 469 | 467 | `[16,1,672]` | 已得 | 1 | e5587daa0c54 |
| B-C02-E02 | 489 | 487 | `["P0",384]` | 已得 | 1 | 9203a56a615f |
| B-C02-E03 | 509 | 507 | `[false,false,false]` | 已得 | 1 | b40c67b456bf |
| B-C02-E04 | 529 | 527 | `[0,0,0,true,true]` | 已得 | 1 | 9ca43c90036c |
| B-C02-E05 | 549 | 547 | `[16,2]` | 已得 | 1 | 29e3abfe70f5 |
| B-C02-E06 | 569 | 567 | `4660` | 已得 | 1 | 3ee8a93d12c6 |
| B-C02-E07 | 589 | 587 | `[0,false,false]` | 已得 | 1 | 126946b846a0 |
| B-C02-E08 | 609 | 607 | `null` | INDEX_OUTSIDE_TOTAL | 0 | 14d17f5a8401 |
| B-C02-E09 | 629 | 627 | `null` | VFE_CLEAR | 0 | 73c8fc966197 |
| B-C02-E10 | 649 | 647 | `[]` | 已得 | 1 | 20781662e46c |
| B-C02-E11 | 669 | 667 | `[]` | 已得 | 1 | bd7bc5623032 |
| B-C02-E12 | 689 | 687 | `["EMPTY",null,null]` | 已得 | 1 | 951765921e30 |
| B-C04-E01 | 471 | 467 | `[16,1,672]` | 已得 | 1 | 4dcfd221f8f1 |
| B-C04-E02 | 491 | 487 | `["P1",384]` | 已得 | 1 | 3df92c42754a |
| B-C04-E03 | 511 | 507 | `[true,true,true]` | 已得 | 1 | 6bccc0e46607 |
| B-C04-E04 | 531 | 527 | `[4,8,4,true,true]` | 已得 | 1 | 429f87c00c35 |
| B-C04-E05 | 551 | 547 | `[16,2]` | 已得 | 1 | 44a8f4228bab |
| B-C04-E06 | 571 | 567 | `4660` | 已得 | 1 | 71bb58e3fe2a |
| B-C04-E07 | 591 | 587 | `[0,true,true]` | 已得 | 1 | a87c3ba4a8fe |
| B-C04-E08 | 611 | 607 | `[3,8]` | 已得 | 1 | 5217c48e2dbd |
| B-C04-E09 | 631 | 627 | `[7,3,8,4660]` | 已得 | 1 | dd945f93c731 |
| B-C04-E10 | 651 | 647 | `[0,31]` | 已得 | 1 | 2ebf7504d60e |
| B-C04-E11 | 671 | 667 | `[31]` | 已得 | 1 | c27b249a1d3c |
| B-C04-E12 | 691 | 687 | `["SUPPORTED",31,8796093022208]` | 已得 | 1 | 401c7d9ea33c |
| B-C10-E01 | 477 | 467 | `[16,1,672]` | 已得 | 1 | 3db8149da5a1 |
| B-C10-E02 | 497 | 487 | `["P0",384]` | 已得 | 1 | 9e5410599e4e |
| B-C10-E03 | 517 | 507 | `[true,true,true]` | 已得 | 1 | b02b92766a8b |
| B-C10-E04 | 537 | 527 | `null` | TRUNCATED_SCALAR | 0 | 86f49391d7e8 |
| B-C10-E05 | 557 | 547 | `null` | TRUNCATED_SCALAR | 0 | 191a466ef854 |
| B-C10-E06 | 577 | 567 | `null` | TRUNCATED_SCALAR | 0 | d9b2ddec8c76 |
| B-C10-E07 | 597 | 587 | `null` | UPSTREAM_ABSENT | 0 | 24dbb4491e8c |
| B-C10-E08 | 617 | 607 | `null` | UPSTREAM_ABSENT | 0 | 0be54c224153 |
| B-C10-E09 | 637 | 627 | `null` | UPSTREAM_ABSENT | 0 | 2d40e6efac06 |
| B-C10-E10 | 657 | 647 | `null` | TRUNCATED_SCALAR | 0 | f20179e42004 |
| B-C10-E11 | 677 | 667 | `null` | TRUNCATED_SCALAR | 0 | 85334d8d0b2f |
| B-C10-E12 | 697 | 687 | `null` | UPSTREAM_ABSENT | 0 | 533c88da7a0d |
| B-C18-E01 | 485 | 467 | `[16,1,672]` | 已得 | 1 | c7a2b5914617 |
| B-C18-E02 | 505 | 487 | `["P1",384]` | 已得 | 1 | 15ec4135d356 |
| B-C18-E03 | 525 | 507 | `[true,true,true]` | 已得 | 1 | 61482449973f |
| B-C18-E04 | 545 | 527 | `[4,8,4,true,true]` | 已得 | 1 | a30122695a4a |
| B-C18-E05 | 565 | 547 | `[16,2]` | 已得 | 1 | 8982dea7220e |
| B-C18-E06 | 585 | 567 | `4660` | 已得 | 1 | 367b3c3257fe |
| B-C18-E07 | 605 | 587 | `[1,true,true]` | 已得 | 1 | f2e8b5772ec1 |
| B-C18-E08 | 625 | 607 | `[3,10]` | 已得 | 1 | 3a11e24fc34c |
| B-C18-E09 | 645 | 627 | `[7,3,10,4660]` | 已得 | 1 | 79ad1add4fbd |
| B-C18-E10 | 665 | 647 | `null` | SCALAR_WITNESS_MISSING | 0 | 390137cf34b6 |
| B-C18-E11 | 685 | 667 | `[2]` | 已得 | 1 | 0d9a6c21f920 |
| B-C18-E12 | 705 | 687 | `null` | UPSTREAM_ABSENT | 0 | 8a66f24ee847 |

原生回读与两图各自末行。

```json
{"record":{"short12":"f8219376b847","return":{"ordinal":763,"physical":764,"utc":"2026-12-28T01:23:40.245Z","sha256_short12":"01e043e94324"},"counts":[96,70,26,70],"at":"2026-12-28T09:23:40.230187+08:00"},"ends":{"A":{"lines":[715,715],"five":[640,1,0,0,"9d9bf7704cf8"]},"B":{"lines":[708,708],"five":[2,1,0,0,"412ca345ccf7"]}}}
```

T250 终签 2026-12-28T09:23:44.814529+08:00　MYOS2-LEAD-002-CODEX-EXEC-110。
