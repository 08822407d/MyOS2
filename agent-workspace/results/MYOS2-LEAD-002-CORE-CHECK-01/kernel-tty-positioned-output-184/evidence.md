---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
followup_id: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
record_type: fixed_windows_and_frozen_graph_roundtrip
evidence_class: 十二个定义体原字节、独立复算和冻结图读取
produced_by: gpt-6.2-sol
model_per_owner: gpt-6.2-sol / max
authored_by: MYOS2-LEAD-002-CODEX-EXEC-44
author_task_id: 01a26942-658b-7201-9e9b-aa559a90beac
client_model: gpt-6.2-sol
client_reasoning_effort: max
backend_attestation: UNATTESTED
publication_assignment: MYOS2-A-X14
publication_status_at_freeze: PENDING_POST_PUBLICATION
mainline_acceptance: PENDING
date: '2026-12-12'
date_timezone: Asia/Shanghai
base_snapshot: time（分支名）
source_pin_short12: a039d9803ade
phase: 2
status: final
open_questions: [R183-01 在站为 OPEN / 待独立审查。, 实际活动头、工具链和目标 ABI 待证。, 真实诊断调用、帧缓冲步长和格式、并发及实际显示待证。]
inputs_read:
- agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
- mykernel/drivers/char/myos_tty.c
- mykernel/include/obsolete/printk.h
- mykernel/include/linux/device/tty.h
- mykernel/drivers/char/tty_io.c
- mykernel/include/klib/font.h
- mykernel/klib/font.c
- mykernel/arch/x86_64/myos/keyboard.c
- mykernel/arch/x86_64/include/obsolete/keyboard.h
- mykernel/arch/x86_64/myos/LVT_timer.c
- mykernel/arch/x86_64/kernel/hpet.c
- mykernel/init/main.c
- mykernel/scripts/options_flags.cmake
- agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
input_identities:
  I184:
    path: agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md
    commit_short12: bb6bf400ba90
    blob_short12: aa836c756007
    physical_lines:
    - [4, 4]
    - [214, 224]
    - [232, 271]
    - [275, 286]
    use: 原题、正式窗与双图实际比较条件
    historical_identity:
      followup_id:
        value: CORE-KERNEL-TTY-POSITIONED-OUTPUT-184
        physical_line: 4
  A183:
    path: agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md
    commit_short12: bb6bf400ba90
    blob_short12: 592bce451de7
    physical_lines:
    - [28, 28]
    - [59, 67]
    - [75, 83]
    - [88, 88]
    - [195, 199]
    use: 183 的实际采用和独审原件
    historical_identity:
      adoption_followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 28
      signed_followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 88
  T:
    path: mykernel/drivers/char/myos_tty.c
    commit_short12: a039d9803ade
    blob_short12: 439f0c43b10f
    physical_lines:
    - [6, 16]
    - [66, 84]
    - [86, 110]
    - [112, 172]
    - [174, 240]
    use: 绘字、定点写者、普通路径和 R183-01 的暂存
  P:
    path: mykernel/include/obsolete/printk.h
    commit_short12: a039d9803ade
    blob_short12: 8106e4fcb018
    physical_lines:
    - [34, 41]
    - [47, 62]
    use: 颜色、几何、坐标和缓冲指针类型
  TTY:
    path: mykernel/include/linux/device/tty.h
    commit_short12: a039d9803ade
    blob_short12: 24b023cd1a80
    physical_lines:
    - [529, 534]
    use: 三个相关接口原型
  V:
    path: mykernel/drivers/char/tty_io.c
    commit_short12: a039d9803ade
    blob_short12: 41084fc78b21
    physical_lines:
    - [183, 184]
    - [193, 205]
    use: 全局 Pos 的生产处
  FD:
    path: mykernel/include/klib/font.h
    commit_short12: a039d9803ade
    blob_short12: d85349015a8c
    physical_lines:
    - [16, 22]
    use: 字体声明和维度
  F:
    path: mykernel/klib/font.c
    commit_short12: a039d9803ade
    blob_short12: e3953c261e16
    physical_lines:
    - [3, 7]
    - [41, 45]
    - [60, 64]
    - [77, 84]
    use: 按字节下标定位六个字体初始化行
  K:
    path: mykernel/arch/x86_64/myos/keyboard.c
    commit_short12: a039d9803ade
    blob_short12: a40b5c7e56b3
    physical_lines:
    - [24, 28]
    - [41, 44]
    - [73, 86]
    - [95, 140]
    - [167, 191]
    - [236, 260]
    - [272, 293]
    - [333, 347]
    use: 两处键盘调用、左右 Shift 和固定表项
  KH:
    path: mykernel/arch/x86_64/include/obsolete/keyboard.h
    commit_short12: a039d9803ade
    blob_short12: 4cf407b6b28d
    physical_lines:
    - [23, 30]
    - [48, 49]
    use: 行列尺寸、释放掩码和数组声明
  LVT:
    path: mykernel/arch/x86_64/myos/LVT_timer.c
    commit_short12: a039d9803ade
    blob_short12: ea7efddd45ea
    physical_lines:
    - [16, 19]
    - [31, 41]
    - [43, 53]
    use: 条件、格式、定点参数和源码注册
  HP:
    path: mykernel/arch/x86_64/kernel/hpet.c
    commit_short12: a039d9803ade
    blob_short12: ad0180bcd975
    physical_lines:
    - [523, 537]
    - [539, 554]
    use: 守卫、格式、定点参数和源码注册
  INIT:
    path: mykernel/init/main.c
    commit_short12: a039d9803ade
    blob_short12: 06a900f8d509
    physical_lines:
    - [281, 295]
    use: HPET 调试开关在启动路径中的置真赋值
  FLAGS_T:
    path: mykernel/scripts/options_flags.cmake
    commit_short12: a039d9803ade
    blob_short12: 6019436417ad
    physical_lines:
    - [1, 85]
    use: 固定选项文本和整行见证
  I183:
    path: agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 33b3c5a2c719
    physical_lines:
    - [4, 6]
    - [232, 269]
    - [270, 303]
    - [304, 335]
    use: 253 旧题及图和判闭约定
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  H95C:
    path: agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md
    commit_short12: 3f423bc3a9b7
    blob_short12: 70f344156c84
    physical_lines:
    - [6, 6]
    - [46, 48]
    - [76, 81]
    - [88, 94]
    use: 95 对普通写者的范围，排除定点写者
    historical_identity:
      followup_id:
        value: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95
        physical_line: 6
  H95:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md
    commit_short12: e6afac9fce0a
    blob_short12: 275df6f63533
    physical_lines:
    - [4, 4]
    - [23, 27]
    - [59, 75]
    - [111, 123]
    use: 普通写者、字体、对象和行跨度的既有证据边界
    historical_identity:
      followup_id:
        value: CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95
        physical_line: 4
  H96:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md
    commit_short12: e6afac9fce0a
    blob_short12: 6f5b7651b9e3
    physical_lines:
    - [4, 4]
    - [80, 86]
    use: 行/像素跨度、映射与 95 的旧待证
    historical_identity:
      followup_id:
        value: CORE-USER-FRAMEBUFFER-MAPPING-96
        physical_line: 4
  H101:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md
    commit_short12: e6afac9fce0a
    blob_short12: db62e13ebfac
    physical_lines:
    - [4, 4]
    - [676, 695]
    use: 101 的 LVT 静态调用锚
    historical_identity:
      followup_id:
        value: CORE-USER-IRQ-REGISTRATION-DISPATCH-101
        physical_line: 4
  B183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md
    commit_short12: e6afac9fce0a
    blob_short12: 4d53fa201e7e
    physical_lines:
    - [4, 4]
    - [158, 175]
    - [185, 193]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  Y183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml
    commit_short12: e6afac9fce0a
    blob_short12: 5a1a5e51327b
    physical_lines:
    - [3, 3]
    - [75, 83]
    - [123, 162]
    - [501, 547]
    - [596, 642]
    - [1841, 1942]
    - [2162, 2190]
    - [2280, 2312]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 3
  G183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot
    commit_short12: e6afac9fce0a
    blob_short12: f034459e30d8
    physical_lines:
    - [4, 4]
    - [95, 127]
    - [129, 173]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  E183:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md
    commit_short12: e6afac9fce0a
    blob_short12: a73fcbd2e5a8
    physical_lines:
    - [4, 4]
    - [78, 83]
    - [114, 120]
    - [177, 211]
    - [237, 247]
    - [281, 290]
    - [314, 338]
    use: 183 冻结证据，保留原批含义及实际行段
    historical_identity:
      followup_id:
        value: CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183
        physical_line: 4
  Y184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/facts-and-boundaries.yaml
    version: 本批作者冻结候选原字节，待发表
    blob_short12: 443fe51e9c98
    sha256_short12: da904355027c
    physical_lines:
    - [2079, 2192]
    - [2194, 2566]
    nodes_physical_lines:
    - [2079, 2192]
    edges_physical_lines:
    - [2194, 2566]
    subgraphs:
      r183_01:
        node_lines:
        - [2079, 2102]
        edge_lines:
        - [2194, 2307]
      positioned_tty_184:
        node_lines:
        - [2103, 2192]
        edge_lines:
        - [2308, 2566]
    use: 冻结后独立解析本载体的真实节点、边和补正字段
  G184:
    path: agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-tty-positioned-output-184/kernel-tty-positioned-output-paths.dot
    version: 本批作者冻结候选原字节，待发表
    blob_short12: 5f316ede911c
    sha256_short12: 0aa181a9c7de
    physical_lines:
    - [514, 526]
    - [530, 596]
    nodes_physical_lines:
    - [514, 521]
    - [530, 559]
    edges_physical_lines:
    - [522, 526]
    - [560, 596]
    subgraphs:
      r183_01:
        node_lines:
        - [514, 521]
        edge_lines:
        - [522, 526]
      positioned_tty_184:
        node_lines:
        - [530, 559]
        edge_lines:
        - [560, 596]
    use: 冻结后独立解析本载体的真实节点、边和补正字段
graph_readback:
  facts_yaml:
    nodes: 38
    edges: 42
    node_section: [2079, 2192]
    edge_section: [2194, 2566]
    duplicate_node_ids: 0
    duplicate_edge_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    duplicate_keys_on_edges: 0
    invalid_node_field_sets: 0
    invalid_edge_field_sets: 0
    edges_by_kind:
      control: 14
      data: 3
      model: 12
      source_call: 7
      read: 1
      mathematical: 1
      state: 3
      unknown: 1
  dot:
    nodes: 38
    edges: 42
    node_section: [514, 559]
    edge_section: [522, 596]
    duplicate_node_ids: 0
    duplicate_edge_ids: 0
    dangling_endpoints: 0
    unresolved_evidence_keys: 0
    duplicate_keys_on_edges: 0
    invalid_node_field_sets: 0
    invalid_edge_field_sets: 0
    edges_by_kind:
      control: 14
      data: 3
      model: 12
      source_call: 7
      read: 1
      mathematical: 1
      state: 3
      unknown: 1
  nodes_compare:
    facts_yaml_only: []
    dot_only: []
    fields_compared: 114
    differences: []
  edges_compare:
    facts_yaml_only: []
    dot_only: []
    fields_compared: 298
    differences: []
  samples:
    k.guard_zero:
      facts_yaml:
        fields:
          id: k.guard_zero
          source: kbd.key_guard
          target: kbd.row
          kind: control
          condition: key == 0
          value_expr: make=(x & FLAG_BREAK ? 0:1); row_number_zero_based=x & 0x7f; row_start=row_number_zero_based * MAP_COLS
          evidence_keys: [183.E06, 183.OH, 183.OK, 184.K, 184.KH]
          correction:
            known:
              x: 先前取码所得 unsigned char
              MAP_COLS: 2
            earlier_computation:
              key: 0
            evaluated_now:
              make: 'x & FLAG_BREAK ? 0 : 1'
              row_start: row_number_zero_based * MAP_COLS
              keyrow: '&keycode_map_normal[row_start]'
            equivalent_math:
              row_number_zero_based: x & 0x7f
            pending: [column, flat_index]
            row_start_unit: 表元素
        physical_lines: [2194, 2214]
      dot:
        fields:
          id: k.guard_zero
          kind: control
          condition: key == 0
          value_expr: make=(x & FLAG_BREAK ? 0:1); row_number_zero_based=x & 0x7f; row_start=row_number_zero_based * MAP_COLS
          evidence_keys: [183.E06, 183.OH, 183.OK, 184.K, 184.KH]
          correction:
            known:
              x: 先前取码所得 unsigned char
              MAP_COLS: 2
            earlier_computation:
              key: 0
            evaluated_now:
              make: 'x & FLAG_BREAK ? 0 : 1'
              row_start: row_number_zero_based * MAP_COLS
              keyrow: '&keycode_map_normal[row_start]'
            equivalent_math:
              row_number_zero_based: x & 0x7f
            pending: [column, flat_index]
            row_start_unit: 表元素
          source: kbd.key_guard
          target: kbd.row
        physical_lines: [522, 522]
    k.row_column:
      facts_yaml:
        fields:
          id: k.row_column
          source: kbd.row
          target: kbd.column
          kind: data
          condition: ordinary block entered before modifier switch
          value_expr: column 0 unless shift_l || shift_r -> 1
          evidence_keys: [183.E06, 183.E07]
        physical_lines: [2215, 2221]
      dot:
        fields:
          id: k.row_column
          kind: data
          condition: ordinary block entered before modifier switch
          value_expr: column 0 unless shift_l || shift_r -> 1
          evidence_keys: [183.E06, 183.E07]
          source: kbd.row
          target: kbd.column
        physical_lines: [523, 523]
    k.column_value:
      facts_yaml:
        fields:
          id: k.column_value
          source: kbd.column
          target: kbd.load
          kind: data
          condition: read keyrow[column]
          value_expr: 'column=(shift_l || shift_r) ? 1 : 0; flat_index=row_start+column; key=keyrow[column]'
          evidence_keys: [183.E06, 183.E07, 183.OM, 184.K, 184.KH]
          correction:
            known:
              MAP_COLS: 2
            earlier_computation:
              row_number_zero_based: x & 0x7f
              row_start: row_number_zero_based * MAP_COLS
              column: 按当前修饰键更新前的 Shift 左右态取或，真为 1，假为 0
              make: 'x & FLAG_BREAK ? 0 : 1'
            evaluated_now:
              load: keyrow[column]
            equivalent_math:
              flat_index: row_start + column
            flat_index_unit: 表元素
        physical_lines: [2222, 2241]
      dot:
        fields:
          id: k.column_value
          kind: data
          condition: read keyrow[column]
          value_expr: 'column=(shift_l || shift_r) ? 1 : 0; flat_index=row_start+column; key=keyrow[column]'
          evidence_keys: [183.E06, 183.E07, 183.OM, 184.K, 184.KH]
          correction:
            known:
              MAP_COLS: 2
            earlier_computation:
              row_number_zero_based: x & 0x7f
              row_start: row_number_zero_based * MAP_COLS
              column: 按当前修饰键更新前的 Shift 左右态取或，真为 1，假为 0
              make: 'x & FLAG_BREAK ? 0 : 1'
            evaluated_now:
              load: keyrow[column]
            equivalent_math:
              flat_index: row_start + column
            flat_index_unit: 表元素
          source: kbd.column
          target: kbd.load
        physical_lines: [524, 524]
    k02.next_column:
      facts_yaml:
        fields:
          id: k02.next_column
          source: case.k02.left_release
          target: case.k02.digit
          kind: model
          condition: K02 call 4; input position 4 = 02; shift=(0,1)
          value_expr: row_number_zero_based=2; row_start=4; column=1; flat_index=5; make=1; key=0x21
          evidence_keys: [183.I183, 183.E06, 183.E07, 183.OM, 184.K, 184.KH]
          correction:
            given_input:
              x_hex: '02'
              input_position_1_based: 4
            earlier_computation:
              shift_l: 0
              shift_r: 1
              counter_before: 0
            evaluated_now:
              make: 1
              row_start: 4
              column: 1
              loaded_hex: '21'
            equivalent_math:
              row_number_zero_based: 2
              flat_index: 5
            following_write:
              tmpbuf_index: 0
              tmpbuf_hex: '21'
              counter_after: 1
            units:
              row_number_zero_based: 表行
              row_start: 表元素
              column: 行内表元素
              flat_index: 从原表起点计的表元素
              tmpbuf_index: 字节
        physical_lines: [2242, 2274]
      dot:
        fields:
          id: k02.next_column
          kind: model
          condition: K02 call 4; input position 4 = 02; shift=(0,1)
          value_expr: row_number_zero_based=2; row_start=4; column=1; flat_index=5; make=1; key=0x21
          evidence_keys: [183.I183, 183.E06, 183.E07, 183.OM, 184.K, 184.KH]
          correction:
            given_input:
              x_hex: '02'
              input_position_1_based: 4
            earlier_computation:
              shift_l: 0
              shift_r: 1
              counter_before: 0
            evaluated_now:
              make: 1
              row_start: 4
              column: 1
              loaded_hex: '21'
            equivalent_math:
              row_number_zero_based: 2
              flat_index: 5
            following_write:
              tmpbuf_index: 0
              tmpbuf_hex: '21'
              counter_after: 1
            units:
              row_number_zero_based: 表行
              row_start: 表元素
              column: 行内表元素
              flat_index: 从原表起点计的表元素
              tmpbuf_index: 字节
          source: case.k02.left_release
          target: case.k02.digit
        physical_lines: [525, 525]
    k02.sixth_column:
      facts_yaml:
        fields:
          id: k02.sixth_column
          source: case.k02.right_release
          target: case.k02.sixth_digit
          kind: model
          condition: K02 call 6; input position 6 = 02; shift=(0,0)
          value_expr: row_number_zero_based=2; row_start=4; column=0; flat_index=4; make=1; key=0x31
          evidence_keys: [183.I183, 183.E06, 183.E07, 183.OM, 183.E11, 184.K, 184.KH, 184.Y183, 184.T]
          correction:
            given_input:
              x_hex: '02'
              input_position_1_based: 6
            earlier_computation:
              shift_l: 0
              shift_r: 0
              counter_before: 1
            evaluated_now:
              make: 1
              row_start: 4
              column: 0
              loaded_hex: '31'
            equivalent_math:
              row_number_zero_based: 2
              flat_index: 4
            following_write:
              tmpbuf_index: 1
              tmpbuf_hex: '31'
              counter_after: 2
            units:
              row_number_zero_based: 表行
              row_start: 表元素
              column: 行内表元素
              flat_index: 从原表起点计的表元素
              tmpbuf_index: 字节
        physical_lines: [2275, 2307]
      dot:
        fields:
          id: k02.sixth_column
          kind: model
          condition: K02 call 6; input position 6 = 02; shift=(0,0)
          value_expr: row_number_zero_based=2; row_start=4; column=0; flat_index=4; make=1; key=0x31
          evidence_keys: [183.I183, 183.E06, 183.E07, 183.OM, 183.E11, 184.K, 184.KH, 184.Y183, 184.T]
          correction:
            given_input:
              x_hex: '02'
              input_position_1_based: 6
            earlier_computation:
              shift_l: 0
              shift_r: 0
              counter_before: 1
            evaluated_now:
              make: 1
              row_start: 4
              column: 0
              loaded_hex: '31'
            equivalent_math:
              row_number_zero_based: 2
              flat_index: 4
            following_write:
              tmpbuf_index: 1
              tmpbuf_hex: '31'
              counter_after: 2
            units:
              row_number_zero_based: 表行
              row_start: 表元素
              column: 行内表元素
              flat_index: 从原表起点计的表元素
              tmpbuf_index: 字节
          source: case.k02.right_release
          target: case.k02.sixth_digit
        physical_lines: [526, 526]
    t03.bs_square:
      facts_yaml:
        fields:
          id: t03.bs_square
          source: tty184.bs
          target: case.t03.bs
          kind: model
          condition: T03 iteration 1, before LX=6 LY=2 SX=2 SY=1
          value_expr: LX=5 LY=2 SX=2 SY=1; draw space from SX=2,LY=2 at (2,2), pixel (16,32)
          evidence_keys: [184.I184, 184.E04, 184.E05]
        physical_lines: [2511, 2517]
      dot:
        fields:
          id: t03.bs_square
          kind: model
          condition: T03 iteration 1, before LX=6 LY=2 SX=2 SY=1
          value_expr: LX=5 LY=2 SX=2 SY=1; draw space from SX=2,LY=2 at (2,2), pixel (16,32)
          evidence_keys: [184.I184, 184.E04, 184.E05]
          source: tty184.bs
          target: case.t03.bs
        physical_lines: [589, 589]
    t04.last_column:
      facts_yaml:
        fields:
          id: t04.last_column
          source: tty184.wrap_x
          target: case.t04.wrap
          kind: model
          condition: T04 first A at cell (11,1); LX reaches 12
          value_expr: LX:11->12->0; LY=1; SX=3; SY:2->3; next B uses LX=0,LY=1
          evidence_keys: [184.I184, 184.E08, 184.E09, 184.E10]
        physical_lines: [2518, 2524]
      dot:
        fields:
          id: t04.last_column
          kind: model
          condition: T04 first A at cell (11,1); LX reaches 12
          value_expr: LX:11->12->0; LY=1; SX=3; SY:2->3; next B uses LX=0,LY=1
          evidence_keys: [184.I184, 184.E08, 184.E09, 184.E10]
          source: tty184.wrap_x
          target: case.t04.wrap
        physical_lines: [590, 590]
    t05.follow_spaces:
      facts_yaml:
        fields:
          id: t05.follow_spaces
          source: case.t05.first
          target: case.t05.cont
          kind: model
          condition: T05 iterations 2..6 enter via line with count=length=1
          value_expr: line:5->4->3->2->1->0; count 1->0->1 each time; (11,1) then (0..3,1); SY:0->1 when wrapping LX
          evidence_keys: [184.I184, 184.E01, 184.E02, 184.E07, 184.E09]
        physical_lines: [2532, 2538]
      dot:
        fields:
          id: t05.follow_spaces
          kind: model
          condition: T05 iterations 2..6 enter via line with count=length=1
          value_expr: line:5->4->3->2->1->0; count 1->0->1 each time; (11,1) then (0..3,1); SY:0->1 when wrapping LX
          evidence_keys: [184.I184, 184.E01, 184.E02, 184.E07, 184.E09]
          source: case.t05.first
          target: case.t05.cont
        physical_lines: [592, 592]
    t07.last_owner:
      facts_yaml:
        fields:
          id: t07.last_owner
          source: case.t07.same_cell
          target: case.t07.last
          kind: model
          condition: T07 three sequential calls write both colors
          value_expr: 384 assignments, 128 different indices, last owner event 3; 19 FG and 109 BG there
          evidence_keys: [184.I184, 184.E11, 184.E12, 184.F]
        physical_lines: [2560, 2566]
      dot:
        fields:
          id: t07.last_owner
          kind: model
          condition: T07 three sequential calls write both colors
          value_expr: 384 assignments, 128 different indices, last owner event 3; 19 FG and 109 BG there
          evidence_keys: [184.I184, 184.E11, 184.E12, 184.F]
          source: case.t07.same_cell
          target: case.t07.last
        physical_lines: [596, 596]
comparison_case_counts:
  T01:
    ordered_write_tuples: 0
    final_owner_color_entries: 6144
    iterations: 0
    events: 0
    diff: 0
  T02:
    ordered_write_tuples: 384
    final_owner_color_entries: 6144
    iterations: 3
    events: 3
    diff: 0
  T03:
    ordered_write_tuples: 256
    final_owner_color_entries: 6144
    iterations: 2
    events: 2
    diff: 0
  T04:
    ordered_write_tuples: 256
    final_owner_color_entries: 6144
    iterations: 2
    events: 2
    diff: 0
  T05:
    ordered_write_tuples: 768
    final_owner_color_entries: 6144
    iterations: 6
    events: 6
    diff: 0
  T06:
    ordered_write_tuples: 128
    final_owner_color_entries: 6144
    iterations: 2
    events: 1
    diff: 0
  T07:
    ordered_write_tuples: 384
    final_owner_color_entries: 6144
    iterations: 3
    events: 3
    diff: 0
---

# 固定源码引文、两路复算与实际图取证

## 十二个定义体引文

固定输入 T 的 Blob 为 `439f0c43b10f`。十二窗只计以下正式标签。窗以连续物理行提取，TAB 和末 LF 均保持，判据来自已发表的 254 合同。 [窗表](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md#L256)

### E01

循环以长度比较和续画余量为或条件，进入循环后首先检查 line 是否大于零。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
	for (count = 0; count < length || line; count++)
	{
		////	add \n \b \t
		if (line > 0)
		{
```

固定定义 L174–234，引文 L181–185，字节／TAB／LF 93/9/5，含末 LF 的 SHA-256 短 12 `fe7fb28431ed`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L181)

### E02

line 为正时先执行 count--，然后跳到制表标签。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
		if (line > 0)
		{
			count--;
			goto Label_tab;
```

固定定义 L174–234，引文 L184–187，字节／TAB／LF 51/10/4，含末 LF 的 SHA-256 短 12 `a14f9953d32b`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L184)

### E03

输入与换行匹配时，局部纵坐标递增，局部横坐标清零。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
		if ((unsigned char)*(buf + count) == '\n')
		{
			YPosition++;
			XPosition = 0;
		}
```

固定定义 L174–234，引文 L189–193，字节／TAB／LF 87/12/5，含末 LF 的 SHA-256 短 12 `1fb695b2ce54`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L189)

### E04

退格分支先递减局部 XPosition，再与零作小于比较。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
		else if ((unsigned char)*(buf + count) == '\b')
		{
			XPosition--;
			if (XPosition < 0)
```

固定定义 L174–234，引文 L194–197，字节／TAB／LF 92/10/4，含末 LF 的 SHA-256 短 12 `445d5c1763d0`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L194)

### E05

退格绘空格的横向像素原点使用共享 Pos.XPosition，纵向使用局部 YPosition。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
			kputchar(Pos.FB_addr, Pos.XResolution, Pos.XPosition * Pos.XCharSize,
					YPosition * Pos.YCharSize, FRcolor, BKcolor, ' ');
```

固定定义 L174–234，引文 L204–205，字节／TAB／LF 129/8/2，含末 LF 的 SHA-256 短 12 `0acac3020453`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L204)

### E06

制表分支按局部 XPosition 计算对齐到下一个八列制表位的余量。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
		else if ((unsigned char)*(buf + count) == '\t')
		{
			line = ((XPosition + 8) & ~(8 - 1)) - XPosition;
```

固定定义 L174–234，引文 L207–209，字节／TAB／LF 106/7/3，含末 LF 的 SHA-256 短 12 `033e4c9fc52a`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L207)

### E07

制表标签先减余量，再按两局部坐标画空格，最后推进局部横坐标。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
		Label_tab:
			line--;
			kputchar(Pos.FB_addr, Pos.XResolution, XPosition * Pos.XCharSize,
					YPosition * Pos.YCharSize, FRcolor, BKcolor, ' ');
			XPosition++;
```

固定定义 L174–234，引文 L211–215，字节／TAB／LF 165/16/5，含末 LF 的 SHA-256 短 12 `f4651a73d31a`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L211)

### E08

普通分支用两局部坐标和当前字节绘字，调用后推进局部横坐标。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
			kputchar(Pos.FB_addr, Pos.XResolution, XPosition * Pos.XCharSize,
					YPosition * Pos.YCharSize, FRcolor, BKcolor, (unsigned char)*(buf + count));
			XPosition++;
```

固定定义 L174–234，引文 L219–221，字节／TAB／LF 167/11/3，含末 LF 的 SHA-256 短 12 `ee22bd25d716`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L219)

### E09

横向越界条件成立时共享 Pos.YPosition 自增，局部 XPosition 归零。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
		if (XPosition >= (Pos.XResolution / Pos.XCharSize))
		{
			Pos.YPosition++;
			XPosition = 0;
		}
```

固定定义 L174–234，引文 L224–228，字节／TAB／LF 100/12/5，含末 LF 的 SHA-256 短 12 `4c7c506aba0c`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L224)

### E10

以局部 YPosition 作纵向比较，达到行数时局部 YPosition 归零。

[VERIFIED mykernel/drivers/char/myos_tty.c::myos_tty_write_color_at]
```c
		if (YPosition >= (Pos.YResolution / Pos.YCharSize))
		{
			YPosition = 0;
		}
```

固定定义 L174–234，引文 L229–232，字节／TAB／LF 80/9/4，含末 LF 的 SHA-256 短 12 `7f8abc531619`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L229)

### E11

绘字循环使用 16 个行号，每行重置目标地址和 0x100 掩码种子，内层循环处理八列。

[VERIFIED mykernel/drivers/char/myos_tty.c::kputchar]
```c
	for (i = 0; i < 16; i++)
	{
		addr = fb + Xresol * (y + i) + x;
		testval = 0x100;
		for (j = 0; j < 8; j++)
```

固定定义 L86–110，引文 L95–99，字节／TAB／LF 110/8/5，含末 LF 的 SHA-256 短 12 `82f52097aeb1`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L95)

### E12

逐列先右移掩码，再根据当前字体位选择写入前景色或背景色。

[VERIFIED mykernel/drivers/char/myos_tty.c::kputchar]
```c
			testval = testval >> 1;
			if (*fontp & testval)
				*addr = FRcolor;
			else
				*addr = BKcolor;
```

固定定义 L86–110，引文 L101–105，字节／TAB／LF 102/17/5，含末 LF 的 SHA-256 短 12 `0e8bc7a52b59`。 [固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L101)

## 两路独立复算

两路各自从 `I184` L234、238–244 的申请输入和 T L86–110、174–234 开始。A 按源控制流实求或条件、取数、赋值与调用先后，从 F 的初始化次序独取六个字形，将行起指针和右移掩码逐行展开。B 取同一原题, 按每个输入的字符格事件分组，TAB 以 `8 - X % 8` 生成事件，用格上的列余数、整行跨越和局部行规则取得坐标。B 从 F 的固定物理行重新取 16 行，按每行高位到低位展开颜色，用每格末事件重建所有末值；已触达元素的写入顺序再同 A 比。两路的私有冻结字节摘要为 A `bb6704016478`、B `0eea699cc85a`。先各自冻结、再比较；事实件的 A 路和 B 路记录可分别复原，比较用的共有字段仅在冻结后读取。 [原题与双路要求](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/254-kernel-tty-positioned-output-contract.md#L232) · [字体表实例](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/klib/font.c#L44)

共有字段含每轮长度左项和余量右项是否求值、先判断余量到后续各字符守卫、实际读入下标及条件次数、count 回退和尾增、line 前后、各对象的赋值和四量快照、每次绘字的坐标来源和像素原点、出口及 void。B 的组内序号和源分支重建这些共有字段并逐值相合。七例共 18 轮、44 次源读取求值、17 次绘字。逐一核对 2,176 条有序写事件和 43,008 个最终位置的末写者及颜色，差异 0。 `null` 条件为短路或未到达，源读取次数为抽象 C 求值。

| 例／轮 | 门 count/line | 输入及求值次数 | 绘字和像素原点 | LX/LY/SX/SY 前 → 横纵后 | count 中间值／尾增值，余量 |
| --- | --- | --- | --- | --- | --- |
| T01／出口 | 0/0 | 长度比较及余量均假 | 无 | (5, 1, 2, 0) | void |
| T02／1 | 0/0 | 0 BYTE，4 次（LF,BS,TAB,glyph） | 21 (8, 16) | (1, 1, 9, 2) → (2, 1, 9, 2) | 0/1，0 |
| T02／2 | 1/0 | 1 BYTE，4 次（LF,BS,TAB,glyph） | 31 (16, 16) | (2, 1, 9, 2) → (3, 1, 9, 2) | 1/2，0 |
| T02／3 | 2/0 | 2 BYTE，4 次（LF,BS,TAB,glyph） | 00 (24, 16) | (3, 1, 9, 2) → (4, 1, 9, 2) | 2/3，0 |
| T02／出口 | 3/0 | 长度比较及余量均假 | 无 | (4, 1, 9, 2) | void |
| T03／1 | 0/0 | 0 BS，2 次（LF,BS） | 20 (16, 32) | (6, 2, 2, 1) → (5, 2, 2, 1) | 0/1，0 |
| T03／2 | 1/0 | 1 BYTE，4 次（LF,BS,TAB,glyph） | 41 (40, 32) | (5, 2, 2, 1) → (6, 2, 2, 1) | 1/2，0 |
| T03／出口 | 2/0 | 长度比较及余量均假 | 无 | (6, 2, 2, 1) | void |
| T04／1 | 0/0 | 0 BYTE，4 次（LF,BS,TAB,glyph） | 41 (88, 16) | (11, 1, 3, 2) → (0, 1, 3, 3) | 0/1，0 |
| T04／2 | 1/0 | 1 BYTE，4 次（LF,BS,TAB,glyph） | 42 (0, 16) | (0, 1, 3, 3) → (1, 1, 3, 3) | 1/2，0 |
| T04／出口 | 2/0 | 长度比较及余量均假 | 无 | (1, 1, 3, 3) | void |
| T05／1 | 0/0 | 0 TAB，3 次（LF,BS,TAB） | 20 (80, 16) | (10, 1, 2, 0) → (11, 1, 2, 0) | 0/1，5 |
| T05／2 | 1/5 | 无，续画 | 20 (88, 16) | (11, 1, 2, 0) → (0, 1, 2, 1) | 0/1，4 |
| T05／3 | 1/4 | 无，续画 | 20 (0, 16) | (0, 1, 2, 1) → (1, 1, 2, 1) | 0/1，3 |
| T05／4 | 1/3 | 无，续画 | 20 (8, 16) | (1, 1, 2, 1) → (2, 1, 2, 1) | 0/1，2 |
| T05／5 | 1/2 | 无，续画 | 20 (16, 16) | (2, 1, 2, 1) → (3, 1, 2, 1) | 0/1，1 |
| T05／6 | 1/1 | 无，续画 | 20 (24, 16) | (3, 1, 2, 1) → (4, 1, 2, 1) | 0/1，0 |
| T05／出口 | 1/0 | 长度比较及余量均假 | 无 | (4, 1, 2, 1) | void |
| T06／1 | 0/0 | 0 LF，1 次（LF） | 无 | (4, 3, 8, 1) → (0, 0, 8, 1) | 0/1，0 |
| T06／2 | 1/0 | 1 BYTE，4 次（LF,BS,TAB,glyph） | 41 (0, 0) | (0, 0, 8, 1) → (1, 0, 8, 1) | 1/2，0 |
| T06／出口 | 2/0 | 长度比较及余量均假 | 无 | (1, 0, 8, 1) | void |
| T07／1 | 0/0 | 0 BYTE，4 次（LF,BS,TAB,glyph） | 41 (48, 32) | (6, 2, 6, 1) → (7, 2, 6, 1) | 0/1，0 |
| T07／2 | 1/0 | 1 BS，2 次（LF,BS） | 20 (48, 32) | (7, 2, 6, 1) → (6, 2, 6, 1) | 1/2，0 |
| T07／3 | 2/0 | 2 BYTE，4 次（LF,BS,TAB,glyph） | 31 (48, 32) | (6, 2, 6, 1) → (7, 2, 6, 1) | 2/3，0 |
| T07／出口 | 3/0 | 长度比较及余量均假 | 无 | (7, 2, 6, 1) | void |

每个绘字的像素序按 `event → i=0..15 → j=0..7`。前景条件为所给 16 行掩码里的第 `7-j` 位为 1。纸面索引为 `96 × (pixel_y+i) + pixel_x+j`，元素值见题设；无末写者时保留初值。T02 首个 `!` 在字模内行 1、列 3 为前景，元素 1643。其末字模 `00` 从元素 1560 开始，每行八次均写背景。T07 元素 3219 的三笔依次为前景、背景、背景，3220 为前景、背景、前景。七例逐例总数及最后色值见事实件 `comparison_and_totals`。 [元素写入顺序](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L95) · [感叹号位图](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/klib/font.c#L45)

## R183-01 的旧值、新值和两次源码见证

183 的 X14 采纳在发表版 L75–83，具名独审 L195–199（原件 L111–115，短摘要 `53dda0c32d53`），两处 `followup_id` 分别在 L28、L88。R183-01 到站 OPEN。Y183 和 G183 的 Git 固定原件已与 183 的固定 Contents、Git Blob 归档逐字节核同，Blob 分别为 `5a1a5e51327b`、`f034459e30d8`。E183 原摘要 L328 的 `row=0x02` 对应原图专例。作者提交以下候选及取证，判闭由后继独审署名。 [已发表具名裁定](https://github.com/08822407d/MyOS2/blob/bb6bf400ba90/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183-review.md#L195) · [原 YAML 边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/facts-and-boundaries.yaml#L2162) · [原 DOT 边](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption-paths.dot#L153) · [原证据值](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/evidence.md#L328)

### `k.guard_zero`

冻结 Y183 L2162–2171，G183 L153。两者各自原字段如下。
```json
{"id":"k.guard_zero","source":"kbd.key_guard","target":"kbd.row","kind":"control","condition":"key == 0","value_expr":"make=(x & FLAG_BREAK ? 0:1); row=(x & 0x7f)*2","evidence_keys":["E06","OH","OK"]}
```

184 成品 YAML L2194–2214、DOT L522 分别解出下列字段。`evidence_keys` 保持给定次序，旧键在 `183.` 命名空间。本处以共同字段展示两份实读结果。

```json
{"id":"k.guard_zero","source":"kbd.key_guard","target":"kbd.row","kind":"control","condition":"key == 0","value_expr":"make=(x & FLAG_BREAK ? 0:1); row_number_zero_based=x & 0x7f; row_start=row_number_zero_based * MAP_COLS","evidence_keys":["183.E06","183.OH","183.OK","184.K","184.KH"],"correction":{"known":{"x":"先前取码所得 unsigned char","MAP_COLS":2},"earlier_computation":{"key":0},"evaluated_now":{"make":"x & FLAG_BREAK ? 0 : 1","row_start":"row_number_zero_based * MAP_COLS","keyrow":"&keycode_map_normal[row_start]"},"equivalent_math":{"row_number_zero_based":"x & 0x7f"},"pending":["column","flat_index"],"row_start_unit":"表元素"}}
```

### `k.row_column`

冻结 Y183 L2172–2180，G183 L154。两者各自原字段如下。
```json
{"id":"k.row_column","source":"kbd.row","target":"kbd.column","kind":"data","condition":"ordinary block entered before modifier switch","value_expr":"column 0 unless shift_l || shift_r -> 1","evidence_keys":["E06","E07"]}
```

184 成品 YAML L2215–2221、DOT L523 分别解出下列字段。`evidence_keys` 保持给定次序，旧键在 `183.` 命名空间。本处以共同字段展示两份实读结果。

```json
{"id":"k.row_column","source":"kbd.row","target":"kbd.column","kind":"data","condition":"ordinary block entered before modifier switch","value_expr":"column 0 unless shift_l || shift_r -> 1","evidence_keys":["183.E06","183.E07"]}
```

### `k.column_value`

冻结 Y183 L2181–2190，G183 L155。两者各自原字段如下。
```json
{"id":"k.column_value","source":"kbd.column","target":"kbd.load","kind":"data","condition":"read keyrow[column]","value_expr":"flat index=2*h+column; x masked to h","evidence_keys":["E06","E07","OM"]}
```

184 成品 YAML L2222–2241、DOT L524 分别解出下列字段。`evidence_keys` 保持给定次序，旧键在 `183.` 命名空间。本处以共同字段展示两份实读结果。

```json
{"id":"k.column_value","source":"kbd.column","target":"kbd.load","kind":"data","condition":"read keyrow[column]","value_expr":"column=(shift_l || shift_r) ? 1 : 0; flat_index=row_start+column; key=keyrow[column]","evidence_keys":["183.E06","183.E07","183.OM","184.K","184.KH"],"correction":{"known":{"MAP_COLS":2},"earlier_computation":{"row_number_zero_based":"x & 0x7f","row_start":"row_number_zero_based * MAP_COLS","column":"按当前修饰键更新前的 Shift 左右态取或，真为 1，假为 0","make":"x & FLAG_BREAK ? 0 : 1"},"evaluated_now":{"load":"keyrow[column]"},"equivalent_math":{"flat_index":"row_start + column"},"flat_index_unit":"表元素"}}
```

### `k02.next_column`

冻结 Y183 L2291–2301，G183 L167。两者各自原字段如下。
```json
{"id":"k02.next_column","source":"case.k02.left_release","target":"case.k02.digit","kind":"model","condition":"K02 call 4; input position 4 = 02; shift=(0,1)","value_expr":"row=0x02; column=1; flat_index=5","evidence_keys":["I183","E06","E07","OM"]}
```

184 成品 YAML L2242–2274、DOT L525 分别解出下列字段。`evidence_keys` 保持给定次序，旧键在 `183.` 命名空间。本处以共同字段展示两份实读结果。

```json
{"id":"k02.next_column","source":"case.k02.left_release","target":"case.k02.digit","kind":"model","condition":"K02 call 4; input position 4 = 02; shift=(0,1)","value_expr":"row_number_zero_based=2; row_start=4; column=1; flat_index=5; make=1; key=0x21","evidence_keys":["183.I183","183.E06","183.E07","183.OM","184.K","184.KH"],"correction":{"given_input":{"x_hex":"02","input_position_1_based":4},"earlier_computation":{"shift_l":0,"shift_r":1,"counter_before":0},"evaluated_now":{"make":1,"row_start":4,"column":1,"loaded_hex":"21"},"equivalent_math":{"row_number_zero_based":2,"flat_index":5},"following_write":{"tmpbuf_index":0,"tmpbuf_hex":"21","counter_after":1},"units":{"row_number_zero_based":"表行","row_start":"表元素","column":"行内表元素","flat_index":"从原表起点计的表元素","tmpbuf_index":"字节"}}}
```

### `k02.sixth_column`

183 两图中这个边 ID 均无条目。第六次取数的旧明细实取 Y183 L613–639。


184 成品 YAML L2275–2307、DOT L526 分别解出下列字段。`evidence_keys` 保持给定次序，旧键在 `183.` 命名空间。本处以共同字段展示两份实读结果。

```json
{"id":"k02.sixth_column","source":"case.k02.right_release","target":"case.k02.sixth_digit","kind":"model","condition":"K02 call 6; input position 6 = 02; shift=(0,0)","value_expr":"row_number_zero_based=2; row_start=4; column=0; flat_index=4; make=1; key=0x31","evidence_keys":["183.I183","183.E06","183.E07","183.OM","183.E11","184.K","184.KH","184.Y183","184.T"],"correction":{"given_input":{"x_hex":"02","input_position_1_based":6},"earlier_computation":{"shift_l":0,"shift_r":0,"counter_before":1},"evaluated_now":{"make":1,"row_start":4,"column":0,"loaded_hex":"31"},"equivalent_math":{"row_number_zero_based":2,"flat_index":4},"following_write":{"tmpbuf_index":1,"tmpbuf_hex":"31","counter_after":2},"units":{"row_number_zero_based":"表行","row_start":"表元素","column":"行内表元素","flat_index":"从原表起点计的表元素","tmpbuf_index":"字节"}}}
```

253 题表 L256 从两 Shift 都为零开始，给 `2a 36 aa 02 b6 02 1e`，配额 2。左右键按下后先放左，第一次 `02` 以前为 `(0,1)`；再放右，第二次 `02` 以前为 `(0,0)`。两次的 `x & 0x7f=2`，乘 KH L24 的 2 得行起 4 个表元素。右侧 Shift 在两次选择中均实际求值，退出开关的列选择分别为 1 和 0，K L291 字面 `'1','!'` 在给定 ASCII 下缩合为 `31,21`。K L272–278 中 `make=1` 的普通返回不清零，T L73–78 先以当前 counter 写入再增长。Y183 L519–545、L613–639 两次明细及 B183 L175 独自对上了原暂存。第七个输入位置未消费。 [原给定 K02](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/253-kernel-keyboard-scancode-consumption-contract.md#L256) · [make 与行列](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/myos/keyboard.c#L236) · [两列常量](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/arch/x86_64/include/obsolete/keyboard.h#L23) · [暂存](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/drivers/char/myos_tty.c#L73) · [原 K02 摘要](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md#L175)

| K02 次数及输入位置 | 字节 | 选列前 Shift | make | 行号／行起／列／平坦下标 | 返回十六进制 | 暂存下标和值 |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | 02 | (0, 1) | 1 | 2/4/1/5 | 21 | 0=21 |
| 6 | 02 | (0, 0) | 1 | 2/4/0/4 | 31 | 1=31 |

T02 的 21、31 是 I184 给出的前缀，两次函数调用之间的实际传递没有对应观察。两条专例分别物化输入、先前 Shift、实际取表、等价下标及后续暂存，第四次的守卫仍限于第四次。

## 已冻结双图及逐字段对照

| 载体 | 节点／边 | 节点物理段 | 边物理段 | 短 Blob／SHA-256 |
| --- | --- | --- | --- | --- |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 38/42 | [[2079, 2192]] | [[2194, 2566]] | `443fe51e9c98`／`da904355027c` |
| [kernel-tty-positioned-output-paths.dot](kernel-tty-positioned-output-paths.dot) | 38/42 | [[514, 521], [530, 559]] | [[522, 526], [560, 596]] | `5f316ede911c`／`0aa181a9c7de` |

分别从两份成品原字节解出节点和边，再按 ID 比较。节点比较 114 字段，边比较 298 个顶层字段（包含补正嵌套值及有序定位键），差异均为零。两侧的重复、缺项、多项、悬空节点、未解键、边内重复键及字段集合异常也均为零。YAML 解析真实记录及物理行，DOT 解析文本属性和其中的补正 JSON。Graphviz 为 `NOT_RUN`。

| 样例边 | YAML / DOT | 两份中相同的实取结果 |
| --- | --- | --- |
| `t03.bs_square` | L2511–2517 / L589 | tty184.bs → case.t03.bs，model。 T03 iteration 1, before LX=6 LY=2 SX=2 SY=1。 `LX=5 LY=2 SX=2 SY=1; draw space from SX=2,LY=2 at (2,2), pixel (16,32)`。 |
| `t04.last_column` | L2518–2524 / L590 | tty184.wrap_x → case.t04.wrap，model。 T04 first A at cell (11,1); LX reaches 12。 `LX:11->12->0; LY=1; SX=3; SY:2->3; next B uses LX=0,LY=1`。 |
| `t05.follow_spaces` | L2532–2538 / L592 | case.t05.first → case.t05.cont，model。 T05 iterations 2..6 enter via line with count=length=1。 `line:5->4->3->2->1->0; count 1->0->1 each time; (11,1) then (0..3,1); SY:0->1 when wrapping LX`。 |
| `t07.last_owner` | L2560–2566 / L596 | case.t07.same_cell → case.t07.last，model。 T07 three sequential calls write both colors。 `384 assignments, 128 different indices, last owner event 3; 19 FG and 109 BG there`。 |

## 普通定位和未证条件

| 原位置及任务标识 | 消费正文 | 本件使用处 |
| --- | --- | --- |
| `CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` L6 | L46–48 第 95 批范围定义，明确排除定点写者 | 四处调用及既有覆盖。 [历史原件](https://github.com/08822407d/MyOS2/blob/3f423bc3a9b7/agent-workspace/lead/MYOS2-LEAD-002/133-user-console-registration-output-contract.md#L6) |
| `CORE-USER-CONSOLE-REGISTRATION-OUTPUT-95` L4 | L23–27、59–75、111–123 普通写者与 Pos.lock、字形、先绘后归一化和步长限制 | 光标与几何。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-console-registration-output-95/console-registration-output.md#L4) |
| `CORE-USER-FRAMEBUFFER-MAPPING-96` L4 | L80–86 可见宽度与物理行距、像素格式及映射预算分列 | 光标与几何。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-framebuffer-mapping-96/framebuffer-mapping.md#L4) |
| `CORE-USER-IRQ-REGISTRATION-DISPATCH-101` L4 | L676–695 LVT 条件及整个 30 字节实参 | LVT 调用。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/user-irq-registration-dispatch-101/evidence.md#L4) |
| `CORE-KERNEL-KEYBOARD-SCANCODE-CONSUMPTION-183` L4 | L158–175、185–193 两次 K02 的暂存前缀与复制可见性边界 | T02 题源。 [历史原件](https://github.com/08822407d/MyOS2/blob/e6afac9fce0a/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-keyboard-scancode-consumption-183/kernel-keyboard-scancode-consumption.md#L4) |

类型、声明、全局对象及初始化见 P L47–62、TTY L530–534、V L193–205。四处源调用只按 K L95–140、HP L524–537 和 LVT L31–41 的近端文本报告，启动路径置 HPET 调试开关见 INIT L291–292。现行构建选项文件已读，活动翻译单元、已选配置、运行先后、真实 FB 对象及设备效果仍待证，完整本地 P9 标记为 `NOT_RUN`。 [固定选项](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/scripts/options_flags.cmake#L38) · [启动路径](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/init/main.c#L291)
