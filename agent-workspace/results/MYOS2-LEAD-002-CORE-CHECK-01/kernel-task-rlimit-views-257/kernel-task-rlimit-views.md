---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TASK-RLIMIT-VIEWS-257
batch: 257
phase: 2
record_type: task_rlimit_views_report
evidence_class: 固定原字节与普通给值静态推导
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
date: '2026-12-29'
date_timezone: Asia/Shanghai
base_snapshot: time @ a039d9803ade（短12）
inputs_read:
- mykernel/include/uapi/asm-generic/resource.h
- mykernel/include/uapi/linux/resource.h
- mykernel/include/uapi/linux/fs.h
- mykernel/lock_IPC/signal/signal_types.h
- mykernel/include/linux/compiler/myos_debug_option.h
- mykernel/sched/task/task_types.h
- mykernel/sched/task/task.h
- mykernel/include/linux/kernel/asm-generic/rwonce.h
- mykernel/arch/x86_64/include/asm/current.h
- mykernel/fs/vfs/file.c
- mykernel/include/uapi/asm-generic/errno-base.h
- mykernel/sched/sched_type_declaration.h
- mykernel/include/uapi/asm-generic/posix_types.h
- mykernel/include/linux/kernel/types.h
- mykernel/sched/task/task.c
- mykernel/include/linux/compiler/compiler.h
- mykernel/scripts/options_flags.cmake
- mykernel/init/init_task.c
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
- agent-workspace/lead/MYOS2-LEAD-002/327-kernel-task-rlimit-views-contract.md
status: final
open_questions:
- R254-01、R255-02、R256-01 与三个集合待本批具名独审。
- 活动选体、同次任务和信号对象、实际单槽值及文件号上界的消费待证。
signed_by: MYOS2-LEAD-002-CODEX-EXEC-117
author_task_id: 01a2c0a8-be9e-7bc2-a8b0-bda2ce8bf82c
turn_id: 01a2c0a8-cebf-7b11-b6eb-ef61fba5d98c
signed_at: '2026-12-29T15:36:45.825224+08:00'
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
subscription: existing_only
sample_return:
  ordinal: 669
  physical: 670
  utc: '2026-12-29T07:36:39.661Z'
  sha256_short12: f44f6b141b30
P13:
  native: &id001
    ordinal: 670
    physical: 671
    utc: '2026-12-29T07:36:39.662Z'
    sha256_short12: 29574673b48d
  order:
  - input_tokens
  - cached_input_tokens
  - cache_write_input_tokens
  - output_tokens
  - reasoning_output_tokens
  - total_tokens
  last:
  - 399196
  - 398968
  - 0
  - 170
  - 53
  - 399366
  total:
  - 26973860
  - 26572335
  - 0
  - 61546
  - 9043
  - 27035406
  peak_native: *id001
  peak_last:
  - 399196
  - 398968
  - 0
  - 170
  - 53
  - 399366
  peak_total:
  - 26973860
  - 26572335
  - 0
  - 61546
  - 9043
  - 27035406
  context_window: 475000
full_local_P9: NOT_RUN
project_runtime: NOT_RUN
project_scripts: NOT_RUN
compilation: NOT_RUN
preprocessing: NOT_RUN
linking: NOT_RUN
graphviz: NOT_RUN
simulation: NOT_RUN
hardware: NOT_RUN
physical_io: NOT_RUN
security_testing: NOT_RUN
cryptanalysis: NOT_RUN
source_ranges:
  Q01:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_CPU
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 16
    - 16
    byte_range:
    - 558
    - 604
    five:
    - 46
    - 1
    - 0
    - 5
    - e05ff5067b06
  Q02:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_FSIZE
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 17
    - 17
    byte_range:
    - 604
    - 652
    five:
    - 48
    - 1
    - 0
    - 4
    - 90f085ac69af
  Q03:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_DATA
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 18
    - 18
    byte_range:
    - 652
    - 697
    five:
    - 45
    - 1
    - 0
    - 5
    - 2ec0753113b9
  Q04:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_STACK
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 19
    - 19
    byte_range:
    - 697
    - 743
    five:
    - 46
    - 1
    - 0
    - 4
    - c50dfcd0e72d
  Q05:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_CORE
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 20
    - 20
    byte_range:
    - 743
    - 793
    five:
    - 50
    - 1
    - 0
    - 5
    - 4c6cac30787d
  Q06:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_RSS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 23
    - 23
    byte_range:
    - 814
    - 866
    five:
    - 52
    - 1
    - 0
    - 5
    - 30f171fd686c
  Q07:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_NPROC
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 27
    - 27
    byte_range:
    - 897
    - 953
    five:
    - 56
    - 1
    - 0
    - 5
    - 588e3c821729
  Q08:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_NOFILE
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 31
    - 31
    byte_range:
    - 985
    - 1042
    five:
    - 57
    - 1
    - 0
    - 4
    - 08d5c3b4d3ed
  Q09:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_MEMLOCK
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 35
    - 35
    byte_range:
    - 1075
    - 1143
    five:
    - 68
    - 1
    - 0
    - 4
    - 950961c31813
  Q10:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_AS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 39
    - 39
    byte_range:
    - 1171
    - 1220
    five:
    - 49
    - 1
    - 0
    - 5
    - 2f7f77aa19f1
  Q11:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_LOCKS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 42
    - 42
    byte_range:
    - 1229
    - 1285
    five:
    - 56
    - 1
    - 0
    - 4
    - d9b4d260ba96
  Q12:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_SIGPENDING
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 43
    - 43
    byte_range:
    - 1285
    - 1351
    five:
    - 66
    - 1
    - 0
    - 3
    - be3ab389da7d
  Q13:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_MSGQUEUE
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 44
    - 44
    byte_range:
    - 1351
    - 1417
    five:
    - 66
    - 1
    - 0
    - 4
    - d85ef21a8fb0
  Q14:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_NICE
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 45
    - 46
    byte_range:
    - 1417
    - 1525
    five:
    - 108
    - 2
    - 0
    - 14
    - 8822679d6fbd
  Q15:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_RTPRIO
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 47
    - 47
    byte_range:
    - 1525
    - 1584
    five:
    - 59
    - 1
    - 0
    - 4
    - 086eff8a37e9
  Q16:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIMIT_RTTIME
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 48
    - 48
    byte_range:
    - 1584
    - 1644
    five:
    - 60
    - 1
    - 0
    - 4
    - 9cc95c56ea86
  Q17:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIM_NLIMITS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 49
    - 49
    byte_range:
    - 1644
    - 1670
    five:
    - 26
    - 1
    - 0
    - 3
    - e34c7f547b0d
  Q18:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: RLIM_INFINITY
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 58
    - 58
    byte_range:
    - 1855
    - 1886
    five:
    - 31
    - 1
    - 0
    - 3
    - bdb83b77e421
  Q19:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: MQ_BYTES_MAX
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 63
    - 63
    byte_range:
    - 1987
    - 2017
    five:
    - 30
    - 1
    - 0
    - 3
    - b75389e20daf
  Q20:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: INIT_RLIMITS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 69
    - 72
    byte_range:
    - 2109
    - 2338
    five:
    - 229
    - 4
    - 0
    - 20
    - d02cfe6f834a
  Q21:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: INIT_RLIMITS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 73
    - 76
    byte_range:
    - 2338
    - 2568
    five:
    - 230
    - 4
    - 0
    - 20
    - e4e57c87c4aa
  Q22:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: INIT_RLIMITS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 77
    - 80
    byte_range:
    - 2568
    - 2803
    five:
    - 235
    - 4
    - 0
    - 19
    - 353f1f4468c1
  Q23:
    path: mykernel/include/uapi/asm-generic/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 567901b49c2d
    key: INIT_RLIMITS
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 81
    - 84
    byte_range:
    - 2803
    - 3038
    five:
    - 235
    - 4
    - 0
    - 19
    - f44a70a0b8f0
  Q24:
    path: mykernel/include/uapi/linux/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6a683439847c
    key: _STK_LIM
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 65
    - 65
    byte_range:
    - 2076
    - 2110
    five:
    - 34
    - 1
    - 0
    - 4
    - 08207ec58e67
  Q25:
    path: mykernel/include/uapi/linux/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6a683439847c
    key: MLOCK_LIMIT
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 78
    - 78
    byte_range:
    - 2503
    - 2540
    five:
    - 37
    - 1
    - 0
    - 4
    - 3589cb2bbe7c
  Q26:
    path: mykernel/include/uapi/linux/fs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: d923e007ba7b
    key: INR_OPEN_CUR
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 37
    - 37
    byte_range:
    - 1165
    - 1234
    five:
    - 69
    - 1
    - 0
    - 5
    - 07b2b10613b7
  Q27:
    path: mykernel/include/uapi/linux/fs.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: d923e007ba7b
    key: INR_OPEN_MAX
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 38
    - 38
    byte_range:
    - 1234
    - 1298
    five:
    - 64
    - 1
    - 0
    - 5
    - 7560bc67f9fd
  Q28:
    path: mykernel/include/uapi/linux/resource.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6a683439847c
    key: rlimit
    used_at: 初值表字号、指定行、类型及常量
    lines:
    - 43
    - 44
    byte_range:
    - 1667
    - 1725
    five:
    - 58
    - 2
    - 0
    - 6
    - 2aa5039fc48c
  Q29:
    path: mykernel/lock_IPC/signal/signal_types.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: e715cf681555
    key: signal_struct
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 199
    - 199
    byte_range:
    - 5291
    - 5323
    five:
    - 32
    - 1
    - 0
    - 4
    - 9ccc0fd4f35b
  Q30:
    path: mykernel/include/linux/compiler/myos_debug_option.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: bae21b81b371
    key: PREFIX_STATIC_INLINE
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 8
    - 8
    byte_range:
    - 103
    - 148
    five:
    - 45
    - 1
    - 0
    - 2
    - a91402f23d19
  Q31:
    path: mykernel/include/linux/compiler/myos_debug_option.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: bae21b81b371
    key: PREFIX_STATIC_INLINE
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 13
    - 13
    byte_range:
    - 231
    - 262
    five:
    - 31
    - 1
    - 0
    - 2
    - 8f47d4a1ce94
  Q32:
    path: mykernel/sched/task/task_types.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 87518a05fa49
    key: task_struct
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 352
    - 352
    byte_range:
    - 9220
    - 9241
    five:
    - 21
    - 1
    - 0
    - 4
    - ef0983c53c92
  Q33:
    path: mykernel/sched/task/task.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6f085938ffa2
    key: task_rlimit
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 106
    - 106
    byte_range:
    - 2610
    - 2667
    five:
    - 57
    - 1
    - 0
    - 3
    - 149c780e0a6f
  Q34:
    path: mykernel/sched/task/task.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6f085938ffa2
    key: task_rlimit_max
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 112
    - 112
    byte_range:
    - 2755
    - 2812
    five:
    - 57
    - 1
    - 0
    - 3
    - cba9796271dd
  Q35:
    path: mykernel/sched/task/task.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6f085938ffa2
    key: rlimit
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 118
    - 118
    byte_range:
    - 2871
    - 2910
    five:
    - 39
    - 1
    - 0
    - 3
    - 063ccf654287
  Q36:
    path: mykernel/sched/task/task.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6f085938ffa2
    key: rlimit_max
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 124
    - 124
    byte_range:
    - 2973
    - 3016
    five:
    - 43
    - 1
    - 0
    - 3
    - 468b36289a86
  Q37:
    path: mykernel/include/linux/kernel/asm-generic/rwonce.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 43007188d892
    key: READ_ONCE
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 49
    - 52
    byte_range:
    - 1851
    - 1962
    five:
    - 111
    - 4
    - 0
    - 30
    - 35a4030a7d6e
  Q38:
    path: mykernel/include/linux/kernel/asm-generic/rwonce.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 43007188d892
    key: __READ_ONCE
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 45
    - 46
    byte_range:
    - 1756
    - 1841
    five:
    - 85
    - 2
    - 0
    - 8
    - 1277775e9585
  Q39:
    path: mykernel/arch/x86_64/include/asm/current.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 159c031d46c2
    key: get_current
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 34
    - 34
    byte_range:
    - 712
    - 760
    five:
    - 48
    - 1
    - 0
    - 2
    - 05e069c0dc29
  Q40:
    path: mykernel/arch/x86_64/include/asm/current.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 159c031d46c2
    key: current
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 37
    - 37
    byte_range:
    - 764
    - 795
    five:
    - 31
    - 1
    - 0
    - 1
    - b09dc218672c
  Q41:
    path: mykernel/fs/vfs/file.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 0dd75836ead2
    key: f_dupfd
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 231
    - 231
    byte_range:
    - 5234
    - 5273
    five:
    - 39
    - 1
    - 0
    - 1
    - f620751d3dc1
  Q42:
    path: mykernel/fs/vfs/file.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 0dd75836ead2
    key: f_dupfd
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 233
    - 235
    byte_range:
    - 5283
    - 5360
    five:
    - 77
    - 3
    - 0
    - 4
    - 55b111749b5b
  Q43:
    path: mykernel/include/uapi/asm-generic/errno-base.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 8705e60aee51
    key: EINVAL
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 28
    - 28
    byte_range:
    - 1067
    - 1110
    five:
    - 43
    - 1
    - 0
    - 5
    - e4a274862462
  O04:
    path: mykernel/sched/sched_type_declaration.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 0db68faa0fcf
    key: rlimit_s 的别名
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 12
    - 12
    byte_range:
    - 256
    - 289
    five:
    - 33
    - 1
    - 0
    - 1
    - ad3906895356
  O05:
    path: mykernel/include/uapi/asm-generic/posix_types.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 0246766d9a75
    key: 原始无符号字段类型条件
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 15
    - 18
    byte_range:
    - 425
    - 534
    five:
    - 109
    - 4
    - 0
    - 10
    - 12b2afd9a362
  O06:
    path: mykernel/include/linux/kernel/types.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: ef531baa8317
    key: uint 与 ulong
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 104
    - 105
    byte_range:
    - 2367
    - 2429
    five:
    - 62
    - 2
    - 0
    - 8
    - a96364ce9db6
  O07:
    path: mykernel/sched/task/task.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 3d8b7711a7ab
    key: 定义翻译单元入口
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 1
    - 2
    byte_range:
    - 0
    - 41
    five:
    - 41
    - 1
    - 0
    - 0
    - b14138172bbe
  O08:
    path: mykernel/sched/task/task.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6f085938ffa2
    key: DEBUG 声明选择
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 12
    - 12
    byte_range:
    - 221
    - 235
    five:
    - 14
    - 1
    - 0
    - 1
    - 24c79ab57d31
  O09:
    path: mykernel/sched/task/task.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6f085938ffa2
    key: 四个声明
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 26
    - 33
    byte_range:
    - 498
    - 704
    five:
    - 206
    - 8
    - 0
    - 16
    - ce20a668d0e1
  O10:
    path: mykernel/sched/task/task.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6f085938ffa2
    key: 定义体编入条件
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 55
    - 55
    byte_range:
    - 1226
    - 1268
    five:
    - 42
    - 1
    - 0
    - 1
    - c85323547094
  O11:
    path: mykernel/include/linux/compiler/myos_debug_option.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: bae21b81b371
    key: 前缀在两分支的文字
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 6
    - 14
    byte_range:
    - 87
    - 301
    five:
    - 214
    - 9
    - 0
    - 10
    - ab5b9788be93
  O12:
    path: mykernel/arch/x86_64/include/asm/current.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 159c031d46c2
    key: 当前槽声明
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 19
    - 19
    byte_range:
    - 367
    - 394
    five:
    - 27
    - 1
    - 0
    - 6
    - 65601fbc368d
  O13:
    path: mykernel/include/linux/compiler/compiler.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 776d8cf51de2
    key: 通用单读宏包含
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 246
    - 246
    byte_range:
    - 7775
    - 7807
    five:
    - 32
    - 1
    - 0
    - 0
    - e65428b6b033
  O14:
    path: mykernel/include/linux/kernel/asm-generic/rwonce.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 43007188d892
    key: 宽度静态检查
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 35
    - 38
    byte_range:
    - 1409
    - 1602
    five:
    - 193
    - 4
    - 0
    - 25
    - ba595cc96335
  O15:
    path: mykernel/fs/vfs/file.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 0dd75836ead2
    key: alloc_fd 形参
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 129
    - 129
    byte_range:
    - 3000
    - 3054
    five:
    - 54
    - 1
    - 0
    - 0
    - 153258b49d13
  O16:
    path: mykernel/lock_IPC/signal/signal_types.h
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: e715cf681555
    key: 独立字段读的注释
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 190
    - 198
    byte_range:
    - 4856
    - 5291
    five:
    - 435
    - 9
    - 0
    - 18
    - 1773d1cd106b
  O17:
    path: mykernel/scripts/options_flags.cmake
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 6019436417ad
    key: Debug 与 Release 文本
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 16
    - 23
    byte_range:
    - 684
    - 926
    five:
    - 242
    - 8
    - 0
    - 5
    - 04510170d75f
  O18:
    path: mykernel/init/init_task.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7124adc92a41
    key: init_signals 的初值成员
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 37
    - 37
    byte_range:
    - 1001
    - 1027
    five:
    - 26
    - 1
    - 0
    - 5
    - 714795dba32b
  O19:
    path: mykernel/init/init_task.c
    ref: refs/remotes/origin/time
    version_short12: a039d9803ade
    blob: 7124adc92a41
    key: init_task 的 signal 初值
    used_at: 读取对象、字段、类型与方法或文件号边界
    lines:
    - 123
    - 123
    byte_range:
    - 3731
    - 3760
    five:
    - 29
    - 1
    - 0
    - 5
    - 968a6b10e7e0
origins:
  A:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
    version: 作者冻结字节
    blob: 9e7373d949a6
    file_sha256_short12: ddbee6a90aec
    key: A全部案边
    used_at: 24案从两图实际取得的行位置、有类型值与终点
    lines:
    - 1517
    - 1804
    byte_range:
    - 39245
    - 390127
    five:
    - 350882
    - 288
    - 0
    - 0
    - 80ca45a91faf
  B:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
    version: 作者冻结字节
    blob: 70e0e05dfe1b
    file_sha256_short12: 7bef521c321a
    key: B全部案边
    used_at: 24案从两图实际取得的行位置、有类型值与终点
    lines:
    - 1805
    - 2092
    byte_range:
    - 58532
    - 478366
    five:
    - 419834
    - 288
    - 0
    - 0
    - 6a1414829946
history_source:
  path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
  version: 作者冻结字节
  blob: e97715296c4f
  file_sha256_short12: dadc8a74e4c8
  key: summaries
  used_at: 旧账、未闭补证和本题待证范围
  lines:
  - 2485
  - 2541
  byte_range:
  - 87955
  - 88992
  five:
  - 1037
  - 57
  - 0
  - 0
  - 7f0dcbca958f
task_scope:
  path: agent-workspace/lead/MYOS2-LEAD-002/327-kernel-task-rlimit-views-contract.md
  ref: refs/heads/agent/MYOS2-LEAD-002
  version_short12: b33d4ac74bd1
  blob: 50a37d12ca4e
  key: 给值与每边
  used_at: 给值、类型、读取方式及两图规定
  lines:
  - 246
  - 323
  byte_range:
  - 20961
  - 30638
  five:
  - 9677
  - 78
  - 0
  - 0
  - 683bb7648cf4
sample:
- 96
- 80
- 16
- 80
full_compare:
- 576
- 534
- 42
- 534
---

# 任务资源限额的初值、单字段读取与文件号上界

普通资源限额由 16 对无符号字段组成。初始文件号软、硬上界为 1024 和 4096。当前任务的软上界取它对应的 signal 和 NOFILE 槽。f_dupfd 用 ulong 上界比较，通过后在 alloc_fd 调用边界按 uint 形参传递。在 C24 的限定输入中，这两个值分别为 4294967360 和 64。

## 初值与字段

| 槽 | 资源 | 软 | 硬 | 单位或标度 | 指定初始化原行 |
| --- | --- | ---: | ---: | --- | --- |
| 0 | RLIMIT_CPU | Σ | Σ | 秒 | G.L69 |
| 1 | RLIMIT_FSIZE | Σ | Σ | 文件字节 | G.L70 |
| 2 | RLIMIT_DATA | Σ | Σ | 数据字节 | G.L71 |
| 3 | RLIMIT_STACK | 8388608 | Σ | 栈字节 | G.L72 |
| 4 | RLIMIT_CORE | 0 | Σ | 核心转储字节 | G.L73 |
| 5 | RLIMIT_RSS | Σ | Σ | 驻留内存容量 | G.L74 |
| 6 | RLIMIT_NPROC | 0 | 0 | 进程数 | G.L75 |
| 7 | RLIMIT_NOFILE | 1024 | 4096 | 文件号上界 | G.L76 |
| 8 | RLIMIT_MEMLOCK | 8388608 | 8388608 | 锁定内存字节 | G.L77 |
| 9 | RLIMIT_AS | Σ | Σ | 地址空间容量 | G.L78 |
| 10 | RLIMIT_LOCKS | Σ | Σ | 文件锁数 | G.L79 |
| 11 | RLIMIT_SIGPENDING | 0 | 0 | 待决信号数 | G.L80 |
| 12 | RLIMIT_MSGQUEUE | 819200 | 819200 | 队列字节 | G.L81 |
| 13 | RLIMIT_NICE | 0 | 0 | 原始 nice 限额标度 | G.L82 |
| 14 | RLIMIT_RTPRIO | 0 | 0 | 实时优先级 | G.L83 |
| 15 | RLIMIT_RTTIME | Σ | Σ | 微秒 | G.L84 |

Σ 为此处 LP64 模型的 ~0UL，即 18446744073709551615，用作无限哨兵。资源名称决定数值的含义和单位。I 的指定编号、字段次序、原始常量与初始化都可逐项回源。init_task.signal 指向 init_signals，后者的 rlim 使用 INIT_RLIMITS。视图 V/Z/U/W 来自合同给值，∅ 表示缺给值。实际零、布尔假和相等的软硬值均保留。

## 任务与读取对象

显式任务经 task_rlimit 或 task_rlimit_max 各读取一个成员。rlimit 或 rlimit_max 向对应函数传 current。x86_64 的 get_current 从候选槽取任务。两个不同任务标签可以指向同一 signal。READ_ONCE 的固定文字给出宽度条件检查与单值表达式。软、硬两路各自取值，机器原子性、并发和配对快照待证。DEBUG 声明门、TASK_DEFINATION 定义门和函数前缀按 O07–O11 的实际文字归属。

## 24 案的固定普通值

| 案 | k | t/c signal | t软/硬 | c软/硬 | signal 同异 | NOFILE ulong | f_dupfd 终点 | A 行段 | B 行段 | 每图有值 |
| --- | ---: | --- | --- | --- | --- | ---: | --- | --- | --- | ---: |
| C01 | 0 | I/I | Σ/Σ | Σ/Σ | 同 | 1024 | alloc_fd(0,1024,0) | L1517–1528 | L1805–1816 | 12 |
| C02 | 1 | V/I | 34/68 | Σ/Σ | 不同 | 1024 | -22 | L1529–1540 | L1817–1828 | 12 |
| C03 | 2 | I/V | Σ/Σ | 36/72 | 不同 | 64 | alloc_fd(63,64,2) | L1541–1552 | L1829–1840 | 12 |
| C04 | 3 | V/V | 38/76 | 38/76 | 同 | 64 | -22 | L1553–1564 | L1841–1852 | 12 |
| C05 | 4 | I/I | 0/Σ | 0/Σ | 同 | 1024 | alloc_fd(1023,1024,1) | L1565–1576 | L1853–1864 | 12 |
| C06 | 5 | V/I | 42/84 | Σ/Σ | 不同 | 1024 | -22 | L1577–1588 | L1865–1876 | 12 |
| C07 | 6 | I/V | 0/0 | 44/88 | 不同 | 64 | -22 | L1589–1600 | L1877–1888 | 12 |
| C08 | 7 | V/V | 64/512 | 64/512 | 同 | 64 | -22 | L1601–1612 | L1889–1900 | 12 |
| C09 | 8 | I/I | 8388608/8388608 | 8388608/8388608 | 同 | 1024 | alloc_fd(17,1024,2) | L1613–1624 | L1901–1912 | 12 |
| C10 | 9 | V/I | 50/100 | Σ/Σ | 不同 | 1024 | -22 | L1625–1636 | L1913–1924 | 12 |
| C11 | 10 | I/V | Σ/Σ | 52/104 | 不同 | 64 | alloc_fd(8,64,1) | L1637–1648 | L1925–1936 | 12 |
| C12 | 11 | V/V | 54/108 | 54/108 | 同 | 64 | -22 | L1649–1660 | L1937–1948 | 12 |
| C13 | 12 | I/I | 819200/819200 | 819200/819200 | 同 | 1024 | -22 | L1661–1672 | L1949–1960 | 12 |
| C14 | 13 | V/I | 58/116 | 0/0 | 不同 | 1024 | alloc_fd(0,1024,1) | L1673–1684 | L1961–1972 | 12 |
| C15 | 14 | I/V | 0/0 | 60/120 | 不同 | 64 | alloc_fd(63,64,2) | L1685–1696 | L1973–1984 | 12 |
| C16 | 15 | V/V | 62/124 | 62/124 | 同 | 64 | -22 | L1697–1708 | L1985–1996 | 12 |
| C17 | 7 | Z/I | 0/7 | 1024/4096 | 不同 | 1024 | alloc_fd(0,1024,1) | L1709–1720 | L1997–2008 | 12 |
| C18 | 7 | I/Z | 1024/4096 | 0/7 | 不同 | 0 | -22 | L1721–1732 | L2009–2020 | 12 |
| C19 | 12 | V/U | 56/112 | ∅/819200 | 不同 | 64 | alloc_fd(63,64,0) | L1733–1744 | L2021–2032 | 11 |
| C20 | 7 | U/U | 64/∅ | 64/∅ | 同 | 64 | -22 | L1745–1756 | L2033–2044 | 10 |
| C21 | 3 | ∅/I | ∅/∅ | 8388608/Σ | ∅ | 1024 | ∅ | L1757–1768 | L2045–2056 | 7 |
| C22 | ∅ | I/V | ∅/∅ | ∅/∅ | 不同 | 64 | alloc_fd(5,64,0) | L1769–1780 | L2057–2068 | 5 |
| C23 | 3 | I/∅ | 8388608/Σ | ∅/∅ | ∅ | ∅ | ∅ | L1781–1792 | L2069–2080 | 6 |
| C24 | 7 | I/W | 1024/4096 | 4294967360/4294967808 | 不同 | 4294967360 | alloc_fd(63,64,2) | L1793–1804 | L2081–2092 | 12 |

每图 288/267/21/267，双图 576/534/42/534。规定 C08、C19、C22、C24 双图 96/80/16/80。四数依次为格、有值、空、结果事件。E08 按 k 读取当前软限额，E11 独立访问 7 号槽，C19、C21、C22 均能取到当前 NOFILE。C18 的软值为零，比较后得有符号 int −22。早返之后的 flags 和调用未访问。E12 分别保全比较宽度和实参宽度，调用边界后的行为仍待证。

审后承接 153 文档已闭、3 文档开放、106 技术待证。第 257 批三个补证成员及相应集合待具名独审。U257-01 记录活动构建、同次任务、实际字段和采用证据的缺口。完整本地 P9 与项目运行均为 NOT_RUN。
