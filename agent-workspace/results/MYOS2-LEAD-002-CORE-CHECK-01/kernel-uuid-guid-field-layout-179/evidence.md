---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: bounded_source_model_evidence
evidence_class: 固定定义内六个原窗、普通原字节、独立算术和双图实际回读
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-12'
date_timezone: Asia/Shanghai
phase: 2
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
inputs_read:
- mykernel/include/linux/kernel/uuid.h
- mykernel/include/uapi/linux/uuid.h
- mykernel/include/linux/block/efi.h
- mykernel/block/efi.h
- mykernel/include/linux/fs/GPT.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-rotation178-reviewed-uuid179-five-batch-hold.md
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/conventions.md
- agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
status: final
open_questions:
- MyOS2:179:U179-01　实际活动头、GNU 形参与属性支持、工具链、ABI 和目标对象布局待证。
- MyOS2:179:U179-02　题外实参、真实调用、磁盘、固件与启动行为待证。
- 完整本地 P9 与实际项目运行为 NOT_RUN。
followup_id: CORE-KERNEL-UUID-GUID-FIELD-LAYOUT-179
role: 后台执行作者
conversation_display_name: MYOS2-A-X14-author179 标识符字段布局分析
author_task_id: 01a2685f-f88e-7f10-aaee-c57338b7867a
authored_by: MYOS2-LEAD-002-CODEX-EXEC-39
client_model: gpt-6.2-sol
client_reasoning_effort: max
actual_backend_model: UNATTESTED
actual_reasoning_effort: UNATTESTED
backend_attestation: UNATTESTED
published_by: MYOS2-A-X14
publication_status: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
read_channel: 固定 Git 提交和 Blob 原字节、作者本人发起的只读 GitHub API G00、已归档的回读原件及本机固定规范。
input_identities:
  K:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/kernel/uuid.h
    blob_short12: 6aec9e97cfe5
    physical_lines:
    - - 11
      - 11
    - - 15
      - 34
  U:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/linux/uuid.h
    blob_short12: d309523e70d6
    physical_lines:
    - - 13
      - 36
  F:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/block/efi.h
    blob_short12: 9b04d6e4aa27
    physical_lines:
    - - 25
      - 25
    - - 61
      - 73
  P:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/block/efi.h
    blob_short12: 1b37e8e462de
    physical_lines:
    - - 20
      - 20
    - - 34
      - 36
    - - 43
      - 45
  G:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/linux/fs/GPT.h
    blob_short12: c06f8c9ab51a
    physical_lines:
    - - 16
      - 17
  T:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/include/uapi/asm-generic/int-ll64.h
    blob_short12: 14802a5ae5f4
    physical_lines:
    - - 19
      - 27
  contract249:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/249-kernel-uuid-guid-field-layout-contract.md
    blob_short12: 10e014e37363
    physical_lines:
    - - 1
      - 265
  review178:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BIT-ROTATION-SIGN-EXTENSION-178-review.md
    blob_short12: 8653f1ffce60
    physical_lines:
    - - 1
      - 379
  checkpoint178:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-02-rotation178-reviewed-uuid179-five-batch-hold.md
    blob_short12: e082343da7dc
    physical_lines:
    - - 1
      - 115
  time_options_flags:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/scripts/options_flags.cmake
    blob_short12: 6019436417ad
    physical_lines:
    - - 41
      - 41
  historical_master_options_flags:
    branch: master（历史固定提交）
    commit_short12: e8e60cd19540
    path: mykernel/scripts/options_flags.cmake
    blob_short12: 69f129d529fe
    physical_lines:
    - - 40
      - 40
  current_master_options_flags:
    branch: master
    commit_short12: 265f8a5a04cd
    path: mykernel/scripts/options_flags.cmake
    blob_short12: 6019436417ad
    physical_lines:
    - - 41
      - 41
  time_panic:
    branch: time
    commit_short12: a039d9803ade
    path: mykernel/debug/panic.c
    blob_short12: 2e9d5b195559
    physical_lines:
    - - 79
      - 79
  historical_master_panic:
    branch: master（历史固定提交）
    commit_short12: e8e60cd19540
    path: mykernel/debug/panic.c
    blob_short12: a66882bf491d
    physical_lines:
    - - 79
      - 79
  current_master_panic:
    branch: master
    commit_short12: 265f8a5a04cd
    path: mykernel/debug/panic.c
    blob_short12: 2e9d5b195559
    physical_lines:
    - - 79
      - 79
  startup_historical_master:
    branch: master（历史固定提交）
    commit_short12: e8e60cd19540
    path: agent-workspace/conventions.md
    blob_short12: ca21465d1319
    physical_lines:
    - - 6
      - 6
  startup_current_master:
    branch: master
    commit_short12: 265f8a5a04cd
    path: agent-workspace/conventions.md
    blob_short12: ca21465d1319
    physical_lines:
    - - 6
      - 6
  contract170:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/240-kernel-byteorder-24-48-contract.md
    blob_short12: 806c73640d6f
    physical_lines:
    - - 35
      - 52
  contract171:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/241-kernel-swab-scalar-permutations-contract.md
    blob_short12: b7fcb61c5c4a
    physical_lines:
    - - 35
      - 53
  contract178:
    branch: agent/MYOS2-LEAD-002
    commit_short12: 35b0e04ffff8
    path: agent-workspace/lead/MYOS2-LEAD-002/248-kernel-bit-rotation-sign-extension-contract.md
    blob_short12: afef52b50ef5
    physical_lines:
    - - 1
      - 244
  fat38_evidence:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 44222d7c168a
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/evidence.md
    blob_short12: ec6c84983d32
    physical_lines:
    - - 35
      - 47
  fat38_report:
    branch: claude/dazzling-cori-q0dnyt
    commit_short12: 44222d7c168a
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-fat-superblock-binding-38/fat-superblock-binding.md
    blob_short12: 1776683c110b
    physical_lines:
    - - 33
      - 33
evidence_index:
  formal:
    E01:
      object: K
      symbol: UUID_INIT
      definition_lines:
      - 21
      - 28
      definition_sha256_short12: a6b679d5d3b5
      quote_lines:
      - 22
      - 26
      quote_sha256_short12: 54346060248e
      byte_count: 239
      LF_count: 5
      TAB_count: 41
      claim: a 依 24、16、8、0 位移取字节，b/c 依 8、0 位移取字节，各取低八位，尾八参数依原序入数组。
    E02:
      object: U
      symbol: GUID_INIT
      definition_lines:
      - 19
      - 26
      definition_sha256_short12: 9ffa2ea6dd10
      quote_lines:
      - 21
      - 25
      quote_sha256_short12: 3f6f6ba7df6a
      byte_count: 229
      LF_count: 5
      TAB_count: 43
      claim: a 依 0、8、16、24 位移取字节，b/c 依 0、8 位移取字节，各取低八位，尾八参数依原序入数组。
    E03:
      object: U
      symbol: UUID_LE
      definition_lines:
      - 30
      - 31
      definition_sha256_short12: 3ef1eb81c50c
      quote_lines:
      - 30
      - 31
      quote_sha256_short12: 3ef1eb81c50c
      byte_count: 116
      LF_count: 2
      TAB_count: 7
      claim: 全部具名实参按原顺序转交 GUID_INIT。全零元组另在 O04。
    E04:
      object: F
      symbol: EFI_GUID
      definition_lines:
      - 67
      - 73
      definition_sha256_short12: 47aa2f62812b
      quote_lines:
      - 68
      - 72
      quote_sha256_short12: b1fe50932aef
      byte_count: 175
      LF_count: 5
      TAB_count: 35
      claim: 自身的 a、b、c 取低字节在先，c 的高字节后接 d。具名可变形参签名另在 O05。
    E05:
      object: P
      symbol: PARTITION_SYSTEM_GUID
      definition_lines:
      - 34
      - 36
      definition_sha256_short12: ff06af4f84e4
      quote_lines:
      - 35
      - 36
      quote_sha256_short12: 6c4d8638d5d6
      byte_count: 101
      LF_count: 2
      TAB_count: 13
      claim: 该命名宏把这一个固定 11 项元组传给 EFI_GUID。
    E06:
      object: P
      symbol: PARTITION_BASIC_DATA_GUID
      definition_lines:
      - 43
      - 45
      definition_sha256_short12: 98f956cc62cc
      quote_lines:
      - 44
      - 45
      quote_sha256_short12: 26ab4757ee5a
      byte_count: 100
      LF_count: 2
      TAB_count: 13
      claim: 该命名宏把另一固定 11 项元组传给 EFI_GUID。
  ordinary:
    O01:
      object: K
      physical_lines:
      - - 11
        - 11
      - - 15
        - 19
      claim: 包含拼写与 uuid_t.b[UUID_SIZE]，UUID_SIZE 为 16。
    O02:
      object: K
      physical_lines:
      - - 30
        - 34
      claim: 注释给出 8-4-4-4-12 展示形状，UUID_STRING_LEN 为 36，末尾 NUL 不计。
    O03:
      object: U
      physical_lines:
      - - 13
        - 17
      claim: 类型头拼写和 guid_t 的 __u8 b[16]。
    O04:
      object: U
      physical_lines:
      - - 28
        - 36
      claim: 兼容说明、uuid_le 别名与 NULL_UUID_LE 的全零元组。
    O05:
      object: F
      physical_lines:
      - - 25
        - 25
      - - 65
        - 67
      claim: K 的包含拼写、efi_guid_t 类型别名及对齐表达式、EFI_GUID 的 GNU 具名可变形参。
    O06:
      object: P
      physical_lines:
      - - 20
        - 20
      claim: F 的包含拼写。
    O07:
      object: G
      physical_lines:
      - - 16
        - 17
      claim: 分开的 EFIBOOT_PART_GUID_LOW 与 EFIBOOT_PART_GUID_HIGH 原字面定义。
    O08:
      object: T
      physical_lines:
      - - 19
        - 27
      claim: 候选 __u8、__u16、__u32 各自拼写。
---

# 原窗、普通定位与复算

六个正式窗从固定 time 的四个 Blob 取出。每段含原始 LF，尾空格和 TAB 保持原字节。断言限于各窗直接覆盖的表达式。

## E01　UUID_INIT

定义 L21–28，SHA-256 短12 `a6b679d5d3b5`。引文 L22–26，SHA-256 短12 `54346060248e`，239 字节、5 LF、41 TAB。

[VERIFIED mykernel/include/linux/kernel/uuid.h::UUID_INIT]
```c
				(uuid_t) {{ ((a) >> 24) & 0xff, ((a) >> 16) & 0xff,	\
					((a) >> 8) & 0xff, (a) & 0xff, 					\
					((b) >> 8) & 0xff, (b) & 0xff,					\
					((c) >> 8) & 0xff, (c) & 0xff,					\
					(d0), (d1), (d2), (d3), (d4), (d5), (d6), (d7)	\
```

a 依 24、16、8、0 位移取字节，b/c 依 8、0 位移取字节，各取低八位，尾八参数依原序入数组。

## E02　GUID_INIT

定义 L19–26，SHA-256 短12 `9ffa2ea6dd10`。引文 L21–25，SHA-256 短12 `3f6f6ba7df6a`，229 字节、5 LF、43 TAB。

[VERIFIED mykernel/include/uapi/linux/uuid.h::GUID_INIT]
```c
					(a) & 0xff, ((a) >> 8) & 0xff,					\
					((a) >> 16) & 0xff, ((a) >> 24) & 0xff, 		\
					(b) & 0xff, ((b) >> 8) & 0xff,					\
					(c) & 0xff, ((c) >> 8) & 0xff,					\
					(d0), (d1), (d2), (d3), (d4), (d5), (d6), (d7)	\
```

a 依 0、8、16、24 位移取字节，b/c 依 0、8 位移取字节，各取低八位，尾八参数依原序入数组。

## E03　UUID_LE

定义 L30–31，SHA-256 短12 `3ef1eb81c50c`。引文 L30–31，SHA-256 短12 `3ef1eb81c50c`，116 字节、2 LF、7 TAB。

[VERIFIED mykernel/include/uapi/linux/uuid.h::UUID_LE]
```c
	#define UUID_LE(a, b, c, d0, d1, d2, d3, d4, d5, d6, d7)		\
				GUID_INIT(a, b, c, d0, d1, d2, d3, d4, d5, d6, d7)
```

全部具名实参按原顺序转交 GUID_INIT。全零元组另在 O04。

## E04　EFI_GUID

定义 L67–73，SHA-256 短12 `47aa2f62812b`。引文 L68–72，SHA-256 短12 `b1fe50932aef`，175 字节、5 LF、35 TAB。

[VERIFIED mykernel/include/linux/block/efi.h::EFI_GUID]
```c
				(a) & 0xff, ((a) >> 8) & 0xff,		\
							((a) >> 16) & 0xff,		\
							((a) >> 24) & 0xff,		\
				(b) & 0xff, ((b) >> 8) & 0xff,		\
				(c) & 0xff, ((c) >> 8) & 0xff, d	\
```

自身的 a、b、c 取低字节在先，c 的高字节后接 d。具名可变形参签名另在 O05。

## E05　PARTITION_SYSTEM_GUID

定义 L34–36，SHA-256 短12 `ff06af4f84e4`。引文 L35–36，SHA-256 短12 `6c4d8638d5d6`，101 字节、2 LF、13 TAB。

[VERIFIED mykernel/block/efi.h::PARTITION_SYSTEM_GUID]
```c
				EFI_GUID( 0xC12A7328, 0xF81F, 0x11d2,				\
					0xBA, 0x4B, 0x00, 0xA0, 0xC9, 0x3E, 0xC9, 0x3B) 
```

该命名宏把这一个固定 11 项元组传给 EFI_GUID。

## E06　PARTITION_BASIC_DATA_GUID

定义 L43–45，SHA-256 短12 `98f956cc62cc`。引文 L44–45，SHA-256 短12 `26ab4757ee5a`，100 字节、2 LF、13 TAB。

[VERIFIED mykernel/block/efi.h::PARTITION_BASIC_DATA_GUID]
```c
				EFI_GUID( 0xEBD0A0A2, 0xB9E5, 0x4433,				\
					0x87, 0xC0, 0x68, 0xB6, 0xB7, 0x26, 0x99, 0xC7)
```

该命名宏把另一固定 11 项元组传给 EFI_GUID。

E05 的最后一行右括号后留一个空格再换行。按 E01–E06 拼接，引文 960 字节／21 LF／152 TAB，SHA-256 短12 `e4e12b68c092`。完整定义拼接 1289 字节／31 LF／218 TAB，SHA-256 短12 `54544e3e0417`。

## 普通定位

### O01　`mykernel/include/linux/kernel/uuid.h`

包含拼写与 uuid_t.b[UUID_SIZE]，UUID_SIZE 为 16。

固定 `time@a039d9803ade`，Blob `6aec9e97cfe5`。

L11–11，原串 SHA-256 短12 `d46efb78eec3`。

```c
	#include <uapi/linux/uuid.h>
```

L15–19，原串 SHA-256 短12 `5d50c5935484`。

```c
	#define UUID_SIZE 16

	typedef struct {
		__u8	b[UUID_SIZE];
	} uuid_t;
```

### O02　`mykernel/include/linux/kernel/uuid.h`

注释给出 8-4-4-4-12 展示形状，UUID_STRING_LEN 为 36，末尾 NUL 不计。

固定 `time@a039d9803ade`，Blob `6aec9e97cfe5`。

L30–34，原串 SHA-256 短12 `999a0c079b6f`。

```c
	/*
	 * The length of a UUID string ("aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee")
	 * not including trailing NUL.
	 */
	#define	UUID_STRING_LEN		36
```

### O03　`mykernel/include/uapi/linux/uuid.h`

类型头拼写和 guid_t 的 __u8 b[16]。

固定 `time@a039d9803ade`，Blob `d309523e70d6`。

L13–17，原串 SHA-256 短12 `13cd5f80800a`。

```c
	#include <linux/kernel/types.h>

	typedef struct {
		__u8	b[16];
	} guid_t;
```

### O04　`mykernel/include/uapi/linux/uuid.h`

兼容说明、uuid_le 别名与 NULL_UUID_LE 的全零元组。

固定 `time@a039d9803ade`，Blob `d309523e70d6`。

L28–36，原串 SHA-256 短12 `00a4fbdfb94c`。

```c
	/* backwards compatibility, don't use in new code */
	typedef guid_t uuid_le;
	#define UUID_LE(a, b, c, d0, d1, d2, d3, d4, d5, d6, d7)		\
				GUID_INIT(a, b, c, d0, d1, d2, d3, d4, d5, d6, d7)
	#define NULL_UUID_LE UUID_LE(			\
				0x00000000, 0x0000, 0x0000,	\
				0x00, 0x00, 0x00, 0x00,		\
				0x00, 0x00, 0x00, 0x00		\
			)
```

### O05　`mykernel/include/linux/block/efi.h`

K 的包含拼写、efi_guid_t 类型别名及对齐表达式、EFI_GUID 的 GNU 具名可变形参。

固定 `time@a039d9803ade`，Blob `9b04d6e4aa27`。

L25–25，原串 SHA-256 短12 `fbdf4b01ec76`。

```c
	#include <linux/kernel/uuid.h>
```

L65–67，原串 SHA-256 短12 `eb78142655ce`。

```c
	typedef guid_t	efi_guid_t __aligned(__alignof__(u32));

	#define EFI_GUID(a, b, c, d...) (efi_guid_t){{	\
```

### O06　`mykernel/block/efi.h`

F 的包含拼写。

固定 `time@a039d9803ade`，Blob `1b37e8e462de`。

L20–20，原串 SHA-256 短12 `67a8d76104e6`。

```c
	#include <linux/block/efi.h>
```

### O07　`mykernel/include/linux/fs/GPT.h`

分开的 EFIBOOT_PART_GUID_LOW 与 EFIBOOT_PART_GUID_HIGH 原字面定义。

固定 `time@a039d9803ade`，Blob `c06f8c9ab51a`。

L16–17，原串 SHA-256 短12 `682069a07402`。

```c
#define EFIBOOT_PART_GUID_LOW	0x11D2F81FC12A7328
#define EFIBOOT_PART_GUID_HIGH	0x3BC93EC9A0004BBA
```

### O08　`mykernel/include/uapi/asm-generic/int-ll64.h`

候选 __u8、__u16、__u32 各自拼写。

固定 `time@a039d9803ade`，Blob `14802a5ae5f4`。

L19–27，原串 SHA-256 短12 `891c0e4c8691`。

```c

		typedef signed char		__s8;
		typedef unsigned char	__u8;

		typedef signed short	__s16;
		typedef unsigned short	__u16;

		typedef signed int		__s32;
		typedef unsigned int	__u32;
```

## 第二路重建和反解

A01/A02 从题给展示的 8、4、4 个字符切成 4、2、2 对。B01/B02 重取对应 A 的原字段对，B03 从 U L32–36 重取零元组，C01/C02 从 P 的两个具名元组各自重新取其字面字符。UUID 顺接前三段的字符对，GUID/EFI 将每段内的字符对反向再顺接，三条路线均以原顺序接尾八对。

| 例 | 入口 | 题给或源元组展示 | 源移位／掩码数组 | 定宽字符对重建 | 差异下标 | 反解展示 |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | UUID_INIT | `00112233-4455-6677-8899-aabbccddeeff` | `00 11 22 33 44 55 66 77 88 99 aa bb cc dd ee ff` | `00 11 22 33 44 55 66 77 88 99 aa bb cc dd ee ff` | [] | `00112233-4455-6677-8899-aabbccddeeff` |
| A02 | UUID_INIT | `81000081-1200-3434-00ff-102030405060` | `81 00 00 81 12 00 34 34 00 ff 10 20 30 40 50 60` | `81 00 00 81 12 00 34 34 00 ff 10 20 30 40 50 60` | [] | `81000081-1200-3434-00ff-102030405060` |
| B01 | GUID_INIT | `00112233-4455-6677-8899-aabbccddeeff` | `33 22 11 00 55 44 77 66 88 99 aa bb cc dd ee ff` | `33 22 11 00 55 44 77 66 88 99 aa bb cc dd ee ff` | [] | `00112233-4455-6677-8899-aabbccddeeff` |
| B02 | UUID_LE → GUID_INIT | `81000081-1200-3434-00ff-102030405060` | `81 00 00 81 00 12 34 34 00 ff 10 20 30 40 50 60` | `81 00 00 81 00 12 34 34 00 ff 10 20 30 40 50 60` | [] | `81000081-1200-3434-00ff-102030405060` |
| B03 | NULL_UUID_LE → UUID_LE → GUID_INIT | `00000000-0000-0000-0000-000000000000` | `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | [] | `00000000-0000-0000-0000-000000000000` |
| C01 | PARTITION_SYSTEM_GUID → EFI_GUID | `c12a7328-f81f-11d2-ba4b-00a0c93ec93b` | `28 73 2a c1 1f f8 d2 11 ba 4b 00 a0 c9 3e c9 3b` | `28 73 2a c1 1f f8 d2 11 ba 4b 00 a0 c9 3e c9 3b` | [] | `c12a7328-f81f-11d2-ba4b-00a0c93ec93b` |
| C02 | PARTITION_BASIC_DATA_GUID → EFI_GUID | `ebd0a0a2-b9e5-4433-87c0-68b6b72699c7` | `a2 a0 d0 eb e5 b9 33 44 87 c0 68 b6 b7 26 99 c7` | `a2 a0 d0 eb e5 b9 33 44 87 c0 68 b6 b7 26 99 c7` | [] | `ebd0a0a2-b9e5-4433-87c0-68b6b72699c7` |

两路数组逐下标差量为七组各 16 个零。比较 A01/B01 得不同下标 {0,1,2,3,4,5,6,7}；比较 A02/B02 得 {4,5}。两对末段逐值相等。对 B01/B02 复用同一 π 各恢复原 A 数组。零例在 π 下保持全零。

C 从数组位置求两个权重和，从原字段重算低段 `a + 2^32×b + 2^48×c` 和高段 `Σ(d[i]×256^i)`。两种结果逐半部相同，分别按低位优先抽回 8 个值后串接，各与原数组相比差量 0。

| 例 | 半段 | 位置加权 | 字段公式 | G 的固定字面量 | 与 G 比较 | 加权减公式 |
| --- | --- | --- | --- | --- | --- | --- |
| C01 | 低 | `11d2f81fc12a7328` | `11d2f81fc12a7328` | `0x11D2F81FC12A7328` | 相等 | 0 |
| C01 | 高 | `3bc93ec9a0004bba` | `3bc93ec9a0004bba` | `0x3BC93EC9A0004BBA` | 相等 | 0 |
| C02 | 低 | `4433b9e5ebd0a0a2` | `4433b9e5ebd0a0a2` | `0x11D2F81FC12A7328` | 不等 | 0 |
| C02 | 高 | `c79926b7b668c087` | `c79926b7b668c087` | `0x3BC93EC9A0004BBA` | 不等 | 0 |

## 两件图的独立文本回读

直接解析 `facts-and-boundaries.yaml` 的 `graph.nodes/edges` 和 `kernel-uuid-guid-field-layout-paths.dot` 的有引号端点与属性。事实件与 DOT 各取 25 节点、33 边。两端节点和边各自的仅有集合均为 []，重复集合均为 []。边按 ID 的起点、终点、种类、条件、值式与证据锚共六个字段逐项相同，字段变化为 {}。节点标签与种类逐项相同。图与数表分别核对。DOT 通过文本核对，Graphviz 为 `NOT_RUN`。

```yaml
nodes:
  facts_count: 25
  dot_count: 25
  facts_only: []
  dot_only: []
  facts_duplicates: []
  dot_duplicates: []
  field_changes: {}
  field_matches:
    label: 25
    kind: 25
edges:
  facts_count: 33
  dot_count: 33
  facts_only: []
  dot_only: []
  facts_duplicates: []
  dot_duplicates: []
  field_changes: {}
  field_matches:
    from: 33
    to: 33
    kind: 33
    condition: 33
    value: 33
    evidence: 33
```

### `B03.null_to_uuid_le`

`facts-and-boundaries.yaml` L1576–1583。`kernel-uuid-guid-field-layout-paths.dot` L248。

```yaml
facts:
  id: B03.null_to_uuid_le
  from: U.NULL_UUID_LE
  to: U.UUID_LE
  kind: macro_argument_forwarding
  condition: B03
  value: (0x00000000,0x0000,0x0000,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00)
  evidence:
  - O04
dot:
  id: B03.null_to_uuid_le
  from: U.NULL_UUID_LE
  to: U.UUID_LE
  kind: macro_argument_forwarding
  condition: B03
  value: (0x00000000,0x0000,0x0000,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00)
  evidence:
  - O04
```

### `B.uuid_le_to_guid_init`

`facts-and-boundaries.yaml` L1584–1591。`kernel-uuid-guid-field-layout-paths.dot` L249。

```yaml
facts:
  id: B.uuid_le_to_guid_init
  from: U.UUID_LE
  to: U.GUID_INIT
  kind: macro_argument_forwarding
  condition: B02 或 B03
  value: (a,b,c,d0,d1,d2,d3,d4,d5,d6,d7)
  evidence:
  - E03
dot:
  id: B.uuid_le_to_guid_init
  from: U.UUID_LE
  to: U.GUID_INIT
  kind: macro_argument_forwarding
  condition: B02 或 B03
  value: (a,b,c,d0,d1,d2,d3,d4,d5,d6,d7)
  evidence:
  - E03
```

### `C01.low.comparison`

`facts-and-boundaries.yaml` L1742–1750。`kernel-uuid-guid-field-layout-paths.dot` L267。

```yaml
facts:
  id: C01.low.comparison
  from: C01.low.decode
  to: C01.low.compare
  kind: math_value_comparison
  condition: C01
  value: (0x11d2f81fc12a7328 == 0x11D2F81FC12A7328) = true
  evidence:
  - E04
  - O07
dot:
  id: C01.low.comparison
  from: C01.low.decode
  to: C01.low.compare
  kind: math_value_comparison
  condition: C01
  value: (0x11d2f81fc12a7328 == 0x11D2F81FC12A7328) = true
  evidence:
  - E04
  - O07
```

### `C02.high.comparison`

`facts-and-boundaries.yaml` L1817–1825。`kernel-uuid-guid-field-layout-paths.dot` L276。

```yaml
facts:
  id: C02.high.comparison
  from: C02.high.decode
  to: C02.high.compare
  kind: math_value_comparison
  condition: C02
  value: (0xc79926b7b668c087 == 0x3BC93EC9A0004BBA) = false
  evidence:
  - E04
  - O07
dot:
  id: C02.high.comparison
  from: C02.high.decode
  to: C02.high.compare
  kind: math_value_comparison
  condition: C02
  value: (0xc79926b7b668c087 == 0x3BC93EC9A0004BBA) = false
  evidence:
  - E04
  - O07
```

## 成品回取

P6 从六件成品重新找正式标签，再对每个符号单独回取固定对象，沿宏续行确定完整定义边界，复核标签后的代码围栏、物理行、字节、TAB、末尾 LF 和摘要。六件按清单顺序的标签数为 0、0、0、0、0、6。六条标签与六段定义逐一相合。本批 `verified_claims=6`、`quotes_reconfirmed=6`、`downgraded_to_inferred=0`。

P9 第 7 项的合同历史原行核对与实时 ref、提交身份分列于清单。合并后两个文件分别同 Blob，实时文本排他条件失效。完整本地 P9、编译和项目运行均为 `NOT_RUN`。

署名　MYOS2-LEAD-002-CODEX-EXEC-39　·　2026-12-12　上海时间
