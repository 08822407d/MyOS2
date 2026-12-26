---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-ATA-DISK-NAMING-189
record_type: ata_disk_naming_analysis
evidence_class: 固定版本的控制路径和普通字节推演
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-49
author_task_id: 01a26a28-8e2e-7493-beb3-447286623c4c
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
release_lead_short12: 476080339aea
exec_parent_short12: 40460128d004
status: final
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
- mykernel/drivers/ata/myos_libata.c
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/scripts/options_flags.cmake
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml
open_questions:
- 实际初始化源与复制前后内存、翻译产物和可见名称待证。
input_identities:
  I259:
    path: agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md
    commit_short12: 476080339aea
    blob_short12: 692433f67674
    sha256_short12: 7e9898755257
    bytes: 38779
    identity:
    - line: 4
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'designer_task_id: 01a26a1a-e65a-74a2-be4a-25ca39588b55'
    uses:
      cases:
      - 198
      - 213
  D:
    path: mykernel/drivers/ata/myos_libata.c
    commit_short12: a039d9803ade
    blob_short12: a0e718a2336a
    sha256_short12: 6d45c66d746b
    bytes: 11333
    identity:
    - line: 96
      text: "ata_dev_s\tide_devs[MYOS_ATA_MAX_PORTS][ATA_MAX_DEVICES] = {"
    - line: 355
      text: static int myos_ata_format_disk_name(char *prefix,
    - line: 380
      text: int myos_ata_port_probe(ata_dev_s *disk)
    - line: 435
      text: void myos_ata_probe()
    uses:
      table:
      - 96
      - 127
      init_names:
      - - 102
        - 102
      - - 108
        - 108
      - - 117
        - 117
      - - 123
        - 123
      standalone:
      - 355
      - 378
      port:
      - 394
      - 397
      probe:
      - 435
      - 445
  N:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    commit_short12: a039d9803ade
    blob_short12: 8705e60aee51
    sha256_short12: 14ba3fde1b5a
    bytes: 1665
    identity:
    - line: 28
      text: "\t#define\tEINVAL\t\t22\t/* Invalid argument */"
    uses:
      errno:
      - 28
      - 28
  F:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    sha256_short12: 67d64e8ae02f
    bytes: 2658
    identity:
    - line: 39
      text: set(CMAKE_C_FLAGS
    uses:
      compile_option_context:
      - 39
      - 42
  FY:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-ata-disk-naming-189/facts-and-boundaries.yaml
    version: 189 冻结原稿（发表提交由作者回执绑定）
    blob_short12: a5232bb9b3a9
    sha256_short12: f7890cc008a0
    bytes: 27700
    identity:
    - line: 3
      text: 'followup_id: CORE-KERNEL-ATA-DISK-NAMING-189'
    - line: 8
      text: 'authored_by: MYOS2-LEAD-002-CODEX-EXEC-49'
    uses:
      cases:
        N01:
        - 129
        - 229
        N02:
        - 230
        - 322
        N03:
        - 323
        - 426
        N04:
        - 427
        - 534
        N05:
        - 535
        - 649
        N06:
        - 650
        - 738
      all_cases:
      - 128
      - 738
      totals:
      - 739
      - 747
      walks:
      - 748
      - 766
      probe_rows:
        P00:
        - 768
        - 789
        P01:
        - 790
        - 811
        P10:
        - 812
        - 833
        P11:
        - 834
        - 855
search_scope:
- commit_short12: 831878d0be43
  path: agent-workspace/lead/MYOS2-LEAD-002/
  suffixes:
  - .md
  files: 800
  hits: []
- commit_short12: 40460128d004
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/
  suffixes:
  - .md
  files: 578
  hits: []
- commit_short12: a039d9803ade
  path: mykernel/
  suffixes:
  - .c
  - .h
  files: 837
  hits:
  - mykernel/drivers/ata/myos_libata.c:355:static int myos_ata_format_disk_name(char *prefix,
---

# ATA 名称的进位、缓冲写入和探测名称来源

六组固定输入中五组生成名称。N06 的第二轮在前缀边界退出，已写入末尾的 a 与零仍留在数组中。探测代码在条件成立时从四个固定表项取源名，用其长度复制三个字符。

## 计算规则

把数组末字节置零后，从右向左写字母。首轮和后续各轮均先判断当前写指针是否等于前缀长度。可写时指针先减一，以序号除 26 的余数选字母，商减一成为下轮序号。序号变负后，先移动后缀及其终止符，再复制前缀字符。守卫成立时立即返回 −22。[D L355–378](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L355-L378) · [N L28](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/uapi/asm-generic/errno-base.h#L28)

第二路按长度递增、同长度按字典序排列非空后缀。长度 k 的起始序号是此前各长度容量之和，随后按块内零基序号取串。现有可写字母位数为 buflen − 前缀长 − 1。容量不足时只写得下理想后缀的最右几字母，终止符仍在原末字节。容量足够时用生成的前缀、后缀和零覆盖目标区，保留区外已经写入的内容。[I259 L198–211](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L198-L211)

| 案 | 前缀 | index | buflen | 返回 | 成功名／失败已写后缀 | 最终完整数组（十六进制） | 原行 |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |
| N01 | hd | 0 | 6 | 0 | `hda` | `68 64 61 00 61 00` | [I259 L202](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L202) · [FY cases.N01 L129–229](facts-and-boundaries.yaml#L129-L229) |
| N02 | sd | 25 | 4 | 0 | `sdz` | `73 64 7A 00` | [I259 L203](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L203) · [FY cases.N02 L230–322](facts-and-boundaries.yaml#L230-L322) |
| N03 | sd | 26 | 5 | 0 | `sdaa` | `73 64 61 61 00` | [I259 L204](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L204) · [FY cases.N03 L323–426](facts-and-boundaries.yaml#L323-L426) |
| N04 | sd | 701 | 6 | 0 | `sdzz` | `73 64 7A 7A 00 00` | [I259 L205](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L205) · [FY cases.N04 L427–534](facts-and-boundaries.yaml#L427-L534) |
| N05 | sd | 702 | 6 | 0 | `sdaaa` | `73 64 61 61 61 00` | [I259 L206](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L206) · [FY cases.N05 L535–649](facts-and-boundaries.yaml#L535-L649) |
| N06 | sd | 26 | 4 | -22 | `已写 a` | `2E 2E 61 00` | [I259 L207](https://github.com/08822407d/MyOS2/blob/476080339aea/agent-workspace/lead/MYOS2-LEAD-002/259-kernel-ata-disk-naming-contract.md#L207) · [FY cases.N06 L650–738](facts-and-boundaries.yaml#L650-L738) |

后缀从 z 进位到 aa，再从 zz 进位到 aaa。N01 移动后仍保留偏移 4 的 a 和偏移 5 的零。N04 的源 [3,6) 与目的 [2,5) 重叠，尾部偏移 5 仍是零。N03 比 N06 多一个容量字节，恰可容纳第二个 a 和终止符所需空间。[FY 六案轨迹 L128–738](facts-and-boundaries.yaml#L128-L738)

每案的守卫、写入、终止零、移动和前缀复制计数求和。守卫包含失败的那次比较，移动的字节数包含零。

| cases | success | einval | guard_checks | letter_writes | terminator_stores | move_bytes | prefix_bytes | 原行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 6 | 5 | 1 | 11 | 10 | 6 | 14 | 10 | [FY totals L739–747](facts-and-boundaries.yaml#L739-L747) · [FY totals_by_walk L748–766](facts-and-boundaries.yaml#L748-L766) |

## 探测的四个源名

内外两层下标分别用于端口和设备项。每次条件读取同组的 ap 和 ap->port_no。分支成立时把所选表项地址传给端口探测。后者获取嵌入 gd，调用初始化，抵达复制语句时取 strlen(disk->name) 作为长度。下表的源名各三字节，目标复制半开区间为 [0,3)。终止符和目的剩余字节的实际值留待现场证据。[D L435–445](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L435-L445) · [D L394–397](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L394-L397)

| 表项 | 初始化名 | 三个字节（十六进制） | 传给端口探测的对象 | 复制长度 | 原行 |
| --- | --- | --- | --- | ---: | --- |
| ide_devs[0][0] | `hda` | `68 64 61` | `&ide_devs[0][0]` | 3 | [D L102](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L102) · [FY probe_rows.P00 L768–789](facts-and-boundaries.yaml#L768-L789) · [复制长度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L394-L397) |
| ide_devs[0][1] | `hdb` | `68 64 62` | `&ide_devs[0][1]` | 3 | [D L108](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L108) · [FY probe_rows.P01 L790–811](facts-and-boundaries.yaml#L790-L811) · [复制长度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L394-L397) |
| ide_devs[1][0] | `hdc` | `68 64 63` | `&ide_devs[1][0]` | 3 | [D L117](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L117) · [FY probe_rows.P10 L812–833](facts-and-boundaries.yaml#L812-L833) · [复制长度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L394-L397) |
| ide_devs[1][1] | `hdd` | `68 64 64` | `&ide_devs[1][1]` | 3 | [D L123](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L123) · [FY probe_rows.P11 L834–855](facts-and-boundaries.yaml#L834-L855) · [复制长度](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L394-L397) |

## 查找范围与未证点

以完整标识符查找固定 lead 831878d0be43 主线目录的 800 份 Markdown 和固定 exec 40460128d004 本工单的 578 份 Markdown，均未见匹配。固定 time a039d9803ade 的 mykernel/ 837 份 .c 和 .h 只在 D L355 命中定义。该检索范围支持分别消费独立格式化模型和探测静态路径。在选项文本检查之外，实际启用配置、翻译产物、探测抵达情况和设备可见名称待证。[D L355](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/ata/myos_libata.c#L355) · [F L39–42](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L39-L42)
