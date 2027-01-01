---
task_id: MYOS2-LEAD-002-CORE-CHECK-01
track_id: MYOS2-LEAD-002
record_type: pcie_link_target_speed_contract
evidence_class: 固定源文、普通寄存器给值、冻结六件、具名独审和接收证据
produced_by: gpt-6.2-astra
signed_by: MYOS2-LEAD-002-CODEX-DESIGN-258
designer_task_id: 01a2c0d9-d29d-7f81-8b75-9b23850f47e1
designer_turn_id: 01a2c0d9-e644-7a53-8e9f-833db77f42e4
model_per_owner: gpt-6.2-astra / max
client_model: gpt-6.2-astra
client_reasoning_effort: max
backend_attestation: UNATTESTED
date: '2026-12-29'
signed_at: '2026-12-29T16:31:39.592212+08:00'
date_timezone: Asia/Shanghai
base_snapshot: refs/remotes/origin/time @ a039d9803ade
source_pin_short12: a039d9803ade
exec_parent_short12: 6d8e66c01b2e
previous_release_short12: b33d4ac74bd1
adopted_review_sha256_short12: c764ecd7f875
followup_id: CORE-KERNEL-PCIE-LINK-TARGET-SPEED-258
phase: 2
batch: 258
contract_number: 328
owner_order_turn: 01a2bf23-8e6e-7c83-bd01-0322ee910370
coordinator_task_id: 01a2b338-7bf8-76d3-a879-b443818f3c16
subscription: existing_only
status: final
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
- agent-workspace/lead/MYOS2-LEAD-002/327-kernel-task-rlimit-views-contract.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PTM-CLOCK-ROLES-256-review.md
- agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-29-pcie-ptm-clock-roles256-reviewed-task-rlimit-views257.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/kernel-task-rlimit-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-task-rlimit-views-257/evidence.md
- mykernel/include/uapi/asm-generic/pci_regs.h
- mykernel/drivers/pci/access.c
- mykernel/drivers/pci/probe.c
- mykernel/include/linux/kernel/asm-generic/int-ll64.h
- mykernel/include/uapi/asm-generic/int-ll64.h
- mykernel/scripts/options_flags.cmake
- mykernel/debug/panic.c
- agent-workspace/lead/MYOS2-LEAD-002/305-kernel-pcie-link-speed-width-contract.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/kernel-pci-bar-slot-layout-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bar-slot-layout-236/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BAR-SLOT-LAYOUT-236-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/kernel-pci-bridge-address-windows-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-address-windows-237/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-ADDRESS-WINDOWS-237-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/kernel-pci-pme-state-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-pme-state-fields-238/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-PME-STATE-FIELDS-238-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/kernel-pcie-payload-read-request-sizes-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-payload-read-request-sizes-239/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-PAYLOAD-READ-REQUEST-SIZES-239-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/kernel-pcie-slot-indicators-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-slot-indicators-240/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-SLOT-INDICATORS-240-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/kernel-pcie-power-budget-records-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-power-budget-records-241/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-POWER-BUDGET-RECORDS-241-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/kernel-fat32-fsinfo-views-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat32-fsinfo-views-242/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT32-FSINFO-VIEWS-242-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/kernel-pci-msi-msix-layouts-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-msi-msix-layouts-243/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-MSI-MSIX-LAYOUTS-243-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/kernel-pcie-reporting-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-reporting-fields-244/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-REPORTING-FIELDS-244-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/kernel-pcie-link-power-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-power-fields-245/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LINK-POWER-FIELDS-245-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/kernel-pcie-ltr-l12-thresholds-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ltr-l12-thresholds-246/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-LTR-L12-THRESHOLDS-246-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/kernel-fat-directory-time-fields-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-directory-time-fields-247/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-DIRECTORY-TIME-FIELDS-247-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/kernel-pcie-virtual-channel-resources.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/kernel-pcie-virtual-channel-resources-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-virtual-channel-resources-248/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-VIRTUAL-CHANNEL-RESOURCES-248-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/kernel-pcie-resizable-bar-sizes.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/kernel-pcie-resizable-bar-sizes-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-resizable-bar-sizes-249/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCIE-RESIZABLE-BAR-SIZES-249-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/kernel-fat-bpb-geometry.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/kernel-fat-bpb-geometry-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-fat-bpb-geometry-252/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-FAT-BPB-GEOMETRY-252-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/kernel-pci-bridge-bus-numbers.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/facts-and-boundaries.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/kernel-pci-bridge-bus-numbers-paths.dot
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/deferred-findings.yaml
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pci-bridge-bus-numbers-253/evidence.md
- agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-PCI-BRIDGE-BUS-NUMBERS-253-review.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcix-read-split-limits-254/evidence.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pnp-resource-flags-255/MANIFEST.md
- agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-ptm-clock-roles-256/MANIFEST.md
- I257 独立原件 c764ecd7f875、采纳及主线接收凭据
- 本人 28 项逐段实读及工作令 30、31 条
open_questions:
- R254-01 首诊、实际个人署时及原签。
- R255-02 已有返回的定位与早期仍缺原返的实证界限。
- R256-01 独立交回与报告署名的各自证据。
- R257-01 原型在实际调用格的用途。
- R257-02 原签编码和字段顺序。
- D00-254 至 D00-257 按原成员分别核后再复判。
- 同一端口的实际取数、选体及采用需另有原证。
---

# 第 258 批 PCIe 链路目标速率、支持集合和状态读数

一个端口可以报告当前 16 GT/s、目标 32 GT/s，同时在给出的支持向量中没有置 32 GT/s 位。本批把同一固定视图里的四个寄存器放在一起，分别说明控制字选择了什么、能力字列举了什么、状态字报告了什么。报告中的 Flit 位和发送裕量原码各有自己的出处。读数指向同一功能，才能比较。

## 派发边界

MYOS2-A-X18 唯一协调及串行发表。Owner 在 X18 的原生轮 01a2bf23-8e6e-7c83-bd01-0322ee910370 授权 251–260 十批。255 已封账，256 三件已回读。须等 257 裁定、328 合同和检查点实际发表并通过 G04，才计本组 2/5、本代 17/20，再另派 258 作者。258 处于 READY_FOR_DISPATCH，作者、独审 UNASSIGNED，首 G00 为 NOT_TAKEN，首项 NOT_STARTED，结果目录 NOT_CREATED，业务写者 []。260 裁定、261 合同和检查点回读后止于 261 作者派发前，等 Owner 新令。有后续工作时，260、280 批收尾后交接，300 或提前完成全部分析时结束。X17／X16／X15／X14／C13／C12 此前分别计 20／20／10／22／1／9。

按现行 MA 1.1-r10.359 与工作令第 30、31 条，四席独立，X18 为 gpt-6.3-astra / ultra，作者 gpt-6.2-sol / max，独审、设计各 gpt-6.2-astra / max，均为现有订阅，可见配置与后台 UNATTESTED 分列。实派者亲读 28 项并逐段确认至末项，再从实际发表提交完整读本合同、同轮 257 裁定与其具名内稿、同轮检查点，保留可逐字复开的原生返回。恢复或压缩后第一操作只读核本人进度、最后完整返回、断点及最新后决，单独返回后再续。保留 217 先 G00 的历史次序，自 218 起，实派作者完成实读确认后亲取首次 G00。设计、独审各签本席原件，X18 核流程并采纳。

## 第 257 批的固定交接

本席实读 28 项、13 段，末项 L572。读账 6ba8d89cf678。下表的 @ 后为本席实际原生返回序号；每窗已用含尾原字节与本席该条完整返回逐字核对。三份已发表原件在 refs/heads/agent/MYOS2-LEAD-002 @ b33d4ac74bd1。其 AD256.L90–568 是唯一逐字嵌入的 I256，160544 B、479 LF、Blob 60a3ad84b118、字节短签 b1ac2d428f6d。

| 原件 | Blob | 字节／LF／CR／TAB／SHA 短12 | 本人完整返回 |
| --- | --- | --- | --- |
| C327 | 50a37d12ca4e | 49553/420/0/0/e59f25d1798f | L1–320@132，L321–420@137 |
| AD256（含 I256） | f3b1949a99cd | 164864/568/0/0/7a2693d8139d | L1–283@142，L284–348@147，L349–406@152，L407–461@157，L462–513@162，L514–568@203 |
| K256 | afcba225d145 | 14834/219/0/0/5f5947aa67d2 | L1–219@203 |
| I257（已采纳） | d4a63b706f5a | 194810/564/0/0/c764ecd7f875 | L1–273@210，L274–339@215，L340–387@220，L388–435@225，L436–478@230，L479–512@235，L513–564@240 |

I257 共 564 行，具名原件与 X18 采纳摘要相符。原作者 EXEC-117 的执行提交 6d8e66c01b2e 以 4adde1f6674e 为单父，保全 2866 个旧非树项。下列六件原物来自该执行提交，已将候选字节、检出、固定对象、固定与活动 Contents 及 API Blob 逐件核同。大件 Contents 的完整字节另对原始载荷。报告中每笔测量须定位到本件的实际消费行。

| 件／名 | 固定 Blob | 原物五数 | 本席实用 |
| --- | --- | --- | --- |
| M · MANIFEST.md | 47b54192fcbe | 67452/3918/0/0/a9fb92a9ed4b | 八阶段取数与五件终读、签名和用量 |
| T · kernel-task-rlimit-views.md | 75de2242a0d4 | 32083/1382/0/0/72d9f70c6455 | 16 槽与 24 案的初值、单字段查询及 E12 调用分支 |
| A · facts-and-boundaries.yaml | 9e7373d949a6 | 390127/1804/0/0/ddbee6a90aec | 原 YAML 全 288 格、E12 已达／未达与 O15 |
| B · kernel-task-rlimit-views-paths.dot | 70e0e05dfe1b | 478368/2093/0/0/7bef521c321a | DOT 全 288 条边的实箭头、转义原载荷和本侧 O15 |
| D · deferred-findings.yaml | e97715296c4f | 3080901/3223/0/0/dadc8a74e4c8 | 五 R 修正、未定位原返、技术首根和开放组 |
| E · evidence.md | 98dd4b45bba1 | 663067/8536/0/417/f9ded97ddd7f | 独立两侧逐格对照、逐槽原窗、使用汇总与 43＋19 引文 |

执行后 lead、exec、time、直接 master 为 b33d4ac74bd1、6d8e66c01b2e、a039d9803ade、265f8a5a04cd，共 2160、2872、1107、1256 个非树项。PR16 为 94 评论／1 review／0 行评，PR17 为 516／30／0，正文 UTF-16 长度 65532／65507。X18 核过两 PR 三类讨论至空页与旧评论四字段。作者另轮 01a2c0c3-8176-7aa2-b930-29706c8b24f3 于上海 15:48:53 取得 G04，原生 896/897、07:48:54.013Z、7cc2157ca622，15:49:06.481337 停写。当前 I257 的独立签署人为 MYOS2-LEAD-002-CODEX-REVIEW-257，任务 01a2c0c6-7da1-7432-b8f5-491e7573d8d2，轮 01a2c0c6-9880-7512-b1ee-26380e9941d5，正式交回 16:09:40.025390，交回规范签 d608ce5c3524，原交回单 139f7c242fdc。[作者执行回执](https://github.com/08822407d/MyOS2/pull/17#issuecomment-8178419390)

I257 采用 PASS_BOUNDED_SOURCE_MODEL 和 RETURN_DOCUMENTATION。每侧 24 案、12 边，288/267/21/267，四案每侧 48/40/8/40。P6 为 43/43/0，另 19 处普通定位。原作者依次冻结 A、B，COMPARE 实取 576 格，FIRST、D、T、E、M 各再取 96 格，合计 1056。15:31:11.005543 的技术首登与 16:04:16.335410、16:04:21.517654 两个文档首退各按其人、其时登记。257 作者冻结 153 已闭／3 开放／107 技术共 263，独审后 153／5／107 共 265，本批输入为 158 个文档 ID、107 个技术 ID。集合签单列。

## 源文件与实际新增范围

三棵源树依次为 refs/remotes/origin/time @ a039d9803ade、refs/remotes/origin/master @ 265f8a5a04cd、refs/heads/master @ e8e60cd19540。

| 别名 | 固定仓库路径 | 三版 Blob（同序） | 固定 time 原物五数 |
| --- | --- | --- | --- |
| P | `mykernel/include/uapi/asm-generic/pci_regs.h` | c94ea649681d／c94ea649681d／c94ea649681d | 61841/1136/0/2973/2b63a298f700 |
| A | `mykernel/drivers/pci/access.c` | 155667b09528／155667b09528／155667b09528 | 16936/588/0/735/45685c61f76a |
| H | `mykernel/drivers/pci/probe.c` | e808a2e9aa98／e808a2e9aa98／e808a2e9aa98 | 8664/301/0/389/95278ad0ab1f |
| I | `mykernel/include/linux/kernel/asm-generic/int-ll64.h` | 101d49bbd30f／101d49bbd30f／101d49bbd30f | 906/41/0/79/e169e4f1c4f8 |
| Y | `mykernel/include/uapi/asm-generic/int-ll64.h` | 14802a5ae5f4／14802a5ae5f4／14802a5ae5f4 | 874/38/0/53/99eec9bd74a3 |
| CF | `mykernel/scripts/options_flags.cmake` | 6019436417ad／6019436417ad／69f129d529fe | 2658/84/0/87/67d64e8ae02f |
| PN | `mykernel/debug/panic.c` | 2e9d5b195559／2e9d5b195559／a66882bf491d | 6472/213/0/210/08104a5fa836 |

CF 三版探针 L41/cbbe2a0a6613，L41/cbbe2a0a6613，L40/c507a180ec1d。PN 三版探针 L79/fbc05cdd7f27，L79/fbc05cdd7f27，L79/274d8814828a。CF.L16–23 的 Debug／Release 文字和两版 PN 的行差只证明各自版本。

P 是相关寄存器和具名常量的直接定义。I.L11、13–19 与 Y.L14、20–27 给非汇编整数别名。固定模型采用 8 位字节、u8／u16／u32 有效范围，整数提升按可表示的 32 位 int，u32 与 int 常量混合保留无符号 int。寄存器原字以宿主整数给出。图中明确原寄存器宽度、掩码表达式类型及结果的建模类型。用 bool 的地方记录由非零比较取得。速率标签单位为 GT/s，不作字节吞吐、每秒字节或有效载荷换算。

固定源码三份逐件读全 Blob、大小、LF/CR/TAB 和 SHA 短12；明确 time、直接 master、历史 master 各自完整 ref。两枚探针按各自原行含尾字节重开。H.L26 的 include 只证存在这一处包含。A.L335–356、399–402 的辅助判断与分派均为行注释。P.L642–649 的版本二说明与 A.L353–356 的“版本>1”注释分别记载。C16 版本 3 仅按合同给定的 >1 门取数。P.L675 及 L697 的长度符号与实际给定的窗口末端独立。P.L697 数值 0x32，读取从 +0x32 起的 2 字节在模型中要求长度至少 0x34。不得把注释或长度符号当作活动驱动读取或完整数据。

固定 lead 提交的 263 份编号合同逐一作区分大小写的整词检索。下表为旧合同直接行，以及三棵 mykernel 固定树包含注释在内的文件数／行数。

| 整词 | 旧合同 | time | 直接 master | 历史 master |
| --- | --- | --- | --- | --- |
| PCI_EXP_LNKCTL2 | 0 | 2/2 | 2/2 | 2/2 |
| PCI_EXP_LNKCTL2_TLS | 0 | 1/1 | 1/1 | 1/1 |
| PCI_EXP_LNKCTL2_HASD | 0 | 1/1 | 1/1 | 1/1 |
| PCI_EXP_LNKCTL2_ENTER_COMP | 0 | 1/1 | 1/1 | 1/1 |
| PCI_EXP_LNKCTL2_TX_MARGIN | 0 | 1/1 | 1/1 | 1/1 |
| PCI_EXP_LNKSTA2 | 0 | 2/2 | 2/2 | 2/2 |
| PCI_EXP_LNKSTA2_FLIT | 0 | 1/1 | 1/1 | 1/1 |
| PCI_EXP_LNKCTL2_TLS_64_0GT | 0 | 1/1 | 1/1 | 1/1 |
| PCI_EXP_LNKSTA_CLS | 305.L204 | 1/1 | 1/1 | 1/1 |
| PCI_EXP_LNKCAP2_SLS_16_0GB | 305.L210 | 2/2 | 2/2 | 2/2 |

C305 已分析 +0x0c、+0x12、+0x2c 的能力、协商宽度与速度向量。C315 的 L0s/L1、C316 的 LTR 与 L1.2，以及 C326 的 PTM 虽也涉及 PCIe，原字、目标和实际采用门均不同。本批新增的是 +0x30 的目标码、HASD、ENTER_COMP、TX_MARGIN，+0x32 的独立 Flit 状态，以及该目标码与同端现速、支持向量的两项不同对照。正反检索需给实际搜索域、全文整词、大小写、注释命中及每版具名源行，分清真正新题和已覆盖的两个输入。

## 普通值、寄存器窗口与双图

仅阶段 2，输入为同一标记端口的一组稳定、无副作用的普通给值。每案 b 为能力起点的纸面字节偏移，N 为从 b 起已给区间的独占长度。ID 在 b+0，F 在 b+2，S 在 b+0x12，K 在 b+0x2c，T 在 b+0x30，Z 在 b+0x32。宽度分别 1、2、2、4、2、2 字节。上述读数是合同给值，不访问总线。只有语义门通过、相对偏移加宽度不超过 N、且该槽确有原值才取得。按语义、长度、给值顺序检查。∅ 是某个模型输入缺位。保留零、假、空的具名集合、未列出的数码以及未查的后缀。

| 案 | b | ID | F | S | K | T | Z | N | 每侧有值 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | 0x40 | 0x10 | 0x42 | 0x11 | 0x2 | 0x1 | 0x0 | 0x34 | 12 |
| C02 | 0x80 | 0x10 | 0x2 | 0x22 | 0x6 | 0x12 | 0x400 | 0x34 | 12 |
| C03 | 0x50 | 0x10 | 0x52 | 0x43 | 0x4a | 0xa3 | 0x401 | 0x34 | 12 |
| C04 | 0x70 | 0x10 | 0x62 | 0x83 | 0x152 | 0x124 | 0x0 | 0x34 | 12 |
| C05 | 0x48 | 0x10 | 0x42 | 0x64 | 0x54 | 0x395 | 0x401 | 0x34 | 12 |
| C06 | 0x90 | 0x10 | 0x12 | 0x86 | 0x7e | 0x3b6 | 0x4 | 0x34 | 12 |
| C07 | 0x60 | 0x10 | 0x42 | 0x23 | 0x0 | 0x6 | 0x400 | 0x34 | 12 |
| C08 | 0x80 | 0x10 | 0x42 | 0x0 | ∅ | 0x0 | 0x0 | 0x34 | 11 |
| C09 | 0x64 | 0x10 | 0x72 | 0xf | 0x80000142 | 0x3af | 0xffff | 0x34 | 12 |
| C10 | 0x44 | 0x10 | 0x82 | 0x1 | 0x2 | 0x6 | 0x0 | 0x34 | 12 |
| C11 | 0x50 | 0x10 | 0x41 | 0x23 | 0x7e | 0x6 | 0x400 | 0x34 | 5 |
| C12 | 0x80 | 0x10 | 0x92 | 0x25 | 0x7e | 0x5 | 0x0 | 0x34 | 3 |
| C13 | 0x60 | 0x7 | 0x42 | 0x44 | 0x50 | 0x4 | 0x400 | 0x34 | 1 |
| C14 | 0x54 | 0x10 | ∅ | 0x11 | 0x2 | 0x1 | 0x0 | 0x34 | 1 |
| C15 | 0x70 | 0x10 | 0x42 | ∅ | 0x10 | 0x4 | 0x400 | 0x34 | 9 |
| C16 | 0x80 | 0x10 | 0x43 | 0x32 | ∅ | 0x2 | 0x0 | 0x34 | 10 |
| C17 | 0x68 | 0x10 | 0x42 | 0x65 | 0x60 | ∅ | 0x400 | 0x34 | 7 |
| C18 | 0x48 | 0x10 | 0x42 | 0x15 | 0x20 | 0x25 | ∅ | 0x34 | 11 |
| C19 | 0x7c | 0x10 | 0x42 | 0x2 | 0x40 | 0x6 | 0x400 | 0x30 | 6 |
| C20 | 0x80 | 0x10 | 0x42 | 0x62 | 0x40 | 0x6 | 0x400 | 0x32 | 11 |

每案顺次列 E01 至 E12。此处“边”是可独立求值的合同关系，每个成功格给一次 RESULT 事件。失败格记录首因、有序传播和未访项，事件数为零。真假、原码未列、空向量和代码 0 都可成为已取得的有类型结果。

| 边 | 主端点及直接操作 | 返回边界与旁路输入 |
| --- | --- | --- |
| E01 | b → 身份。核 ID 长度、读 u8、与 P.L225 的 0x10 比较 | 返回带 ID 的 MATCH/OTHER。本组各行 ID 均实给。 |
| E02 | E01 → 头。仅 MATCH 时查 F | 输出原 u16、版本 F&15、角色 (F&0xf0)>>4。LINK 取角色集合 {0,1,4,5,6,7,8}；其余为本模型的非链路角色。 |
| E03 | E02 → 当前状态原字 | 确认 LINK 且版本≥1，再取 S，输出 u16 并留绝对位置与长度；不依赖 E05。 |
| E04 | E03 → 当前速率 | 取 S&15，仅对 1–6 按 P.L567–572 的次序给 2.5、5、8、16、32、64 GT/s。保留原码和独立命名标志。 |
| E05 | E02 → 二版链路门 | 有头时输出 bool。先判 LINK，再判版本>1，非链路是已得 false；后续第二代寄存器需 true。 |
| E06 | E05 → 支持集合 | true 时独立打开 K。逐个掩 P.L677–682 的 2、4、8、16、32、64，输出原 u32、六个有序位、具名集合。保留其余位原值；K=0 的已得空集合可被查询。 |
| E07 | E05 → 目标控制原字 | true 时独立打开 T。输出 u16 与其来源。 |
| E08 | E07 → 目标速率 | 取 T&15，按 P.L686–691 的六个目标码还原 GT/s 标签。0、7–15 留原码及未列标志。 |
| E09 | E07 → 控制字段 | 按 HASD、ENTER_COMP、TX_MARGIN 顺序，登记各自原掩码结果、前两项非零 bool 及最后的 (T&0x0380)>>7 原码 0–7。裕量未给物理刻度。 |
| E10 | E05 → Flit 状态 | true 时独立打开 Z，给 u16 原字、Z&0x0400 和非零 bool。T 的取得不控制此边。 |
| E11 | E08 → 目标在具名集合内的见证 | 先取目标。码不在 1–6 即返回 NO_NAMED_ENCODING，K 未访。其余再取 E06 的该位，给对应掩码、命中 bool 及 GT/s；允许 false。 |
| E12 | E08 → 当前与目标的比较 | 先取 E08，再取 E04。给 current_raw==target_raw；两码都有名才给当前相对目标 LOW/EQUAL/HIGH，否则附有类型的未命名状态。无需 K 或 Z。 |

E01/E02 的地址与常量、E05 的版本门和 LINK 角色均标记来源类别。对有名掩码列“固定源码定义”，对 LINK 集合、窗口长度检查、关系分类和图处理顺序列“合同普通值规则”。角色与版本两字段的读取来源不得混为活动探测。E08 的标签绑定目标常量各自定义，E04 绑定现速各自定义，E11 另绑定其实际消耗的 K 位。E09 应能从任何实际位结果找回其掩码原行，反向可从原行找回正是哪些格实际使用。地址、未访、定义、直接消费及仅作背景需按槽分计，源未被实际消费时不可借本图其他格作本格出典。

A 以“可读的相对位置 → u16/u32 掩码 → 源码具名值”独算；B 从同案给值建立稀疏偏移表，以有界字节拆并或逐位商余和六项常量表重算，独立写真实 DOT 箭头、方向、输入/目标和每格可重解的转义载荷。A、B 不得共用已求出的值表或复制对侧节点键。每格有原生主端点、有序辅助端点、模型前提、各步访问/操作/是否取得、首停根/有序传播、未访后缀、类型、单位、原值/结果/事件及逐项事实源。分清声明在图中和实际被访问。A 的缺项链用 A 自有根，B 用 B 原键。图库只作文本，不能渲染执行。

按“候选／有值／缺席／事件”四数，每侧 240/183/57/183，双图 480/366/114/366。四个指定案 C05/C12/C17/C20 每侧 48/33/15/33，共 96/66/30/66。逐案每侧有值数列在上表，逐边独立复算，不拿总数验代全格。C05 是当前 16、目标 32、K 没有目标位，同时 Z 报 Flit；C08 的零目标在未给 K 时仍给有类型的未列状态；C09 当前与目标均为未列的 15，原码同值与已命名速率相等两项分开。C11 版本 1 保留现速。C12 的存在头与为假的 E05 均可用。C15 缺 S 仍有目标和成员关系，C17 缺 T 仍能读 Flit。C19 的 N=0x30 仅容纳到 K 末字节，C20 的 N=0x32 能取得 T，不能取得 Z。A/B 各签冻后分别重新开两份实物，E 逐对比 240 对并为两侧分别留可逆字段和原载荷半开段。

正式源码引文按 P 的逐一定义槽收录，每个标签只落在其名下的真实定义体。E 中每个正式标签邻接原文逐字围栏，窗含真实行尾、bytes/LF/CR/TAB/SHA 短12。三个版本的类型、包含、长度边界、注释、读序说明单列普通定位。逐件 M/T/A/B/D/E 都要从自己的真实消费处回到该原窗，按设定、实际、背景分别登记；某槽本件只作间接引用时，指向实际消费的冻结件、键、版本和字节段。作者自计、独审另计正式总数／定义内命中／错项，另报普通窗数。

交付 E 的规划为 42 个正式定义和 16 个普通原窗。作者从执行时实际固定源重开这 58 槽，各依原行、原名、各件实际用途登记；作者、独审分别实算 P6。这里的索引给位置，未来正式引文须在 E 落定义内的原文。

| 正式槽 | P 中具名定义 | 原行、字节半开窗、五数 |
| --- | --- | --- |
| Q01 | PCI_CAP_LIST_ID | L209 [9420,9468) 48/1/0/4/9912d3d9e0af |
| Q02 | PCI_CAP_ID_EXP | L225 [10348,10397) 49/1/0/4/95506c036354 |
| Q03 | PCI_EXP_FLAGS | L473 [23092,23149) 57/1/0/4/3b0803b3e564 |
| Q04 | PCI_EXP_FLAGS_VERS | L474 [23149,23210) 61/1/0/3/710b8e200c3d |
| Q05 | PCI_EXP_FLAGS_TYPE | L475 [23210,23269) 59/1/0/3/a60142073d6f |
| Q06 | PCI_EXP_TYPE_ENDPOINT | L476 [23269,23332) 63/1/0/3/7a77ca1d25c7 |
| Q07 | PCI_EXP_TYPE_LEG_END | L477 [23332,23393) 61/1/0/3/c50faf8dd25b |
| Q08 | PCI_EXP_TYPE_ROOT_PORT | L478 [23393,23449) 56/1/0/2/213566dcd5fa |
| Q09 | PCI_EXP_TYPE_UPSTREAM | L479 [23449,23509) 60/1/0/3/a307bf0a2500 |
| Q10 | PCI_EXP_TYPE_DOWNSTREAM | L480 [23509,23571) 62/1/0/2/ee81af21f70c |
| Q11 | PCI_EXP_TYPE_PCI_BRIDGE | L481 [23571,23642) 71/1/0/2/e9a4df3f9761 |
| Q12 | PCI_EXP_TYPE_PCIE_BRIDGE | L482 [23642,23713) 71/1/0/2/4837b275734a |
| Q13 | PCI_EXP_TYPE_RC_END | L483 [23713,23790) 77/1/0/3/1d9d765fb14a |
| Q14 | PCI_EXP_TYPE_RC_EC | L484 [23790,23862) 72/1/0/3/47d815277022 |
| Q15 | PCI_EXP_LNKSTA | L565 [29293,29341) 48/1/0/4/dd2d33f9526d |
| Q16 | PCI_EXP_LNKSTA_CLS | L566 [29341,29402) 61/1/0/3/085ac78efdee |
| Q17 | PCI_EXP_LNKSTA_CLS_2_5GB | L567 [29402,29477) 75/1/0/1/6e371b5f4416 |
| Q18 | PCI_EXP_LNKSTA_CLS_5_0GB | L568 [29477,29552) 75/1/0/1/cc83f119d6e6 |
| Q19 | PCI_EXP_LNKSTA_CLS_8_0GB | L569 [29552,29627) 75/1/0/1/ff4d2213cb60 |
| Q20 | PCI_EXP_LNKSTA_CLS_16_0GB | L570 [29627,29704) 77/1/0/1/124aecb39ba7 |
| Q21 | PCI_EXP_LNKSTA_CLS_32_0GB | L571 [29704,29781) 77/1/0/1/f36172af6558 |
| Q22 | PCI_EXP_LNKSTA_CLS_64_0GB | L572 [29781,29858) 77/1/0/1/0e4c8f68d094 |
| Q23 | PCI_EXP_LNKCAP2 | L676 [36880,36937) 57/1/0/4/ead52d68bac5 |
| Q24 | PCI_EXP_LNKCAP2_SLS_2_5GB | L677 [36937,37014) 77/1/0/2/fbbe4b0de16f |
| Q25 | PCI_EXP_LNKCAP2_SLS_5_0GB | L678 [37014,37089) 75/1/0/2/eeb8c38e2060 |
| Q26 | PCI_EXP_LNKCAP2_SLS_8_0GB | L679 [37089,37164) 75/1/0/2/5fe19e8b4f7f |
| Q27 | PCI_EXP_LNKCAP2_SLS_16_0GB | L680 [37164,37241) 77/1/0/2/29421e33a50d |
| Q28 | PCI_EXP_LNKCAP2_SLS_32_0GB | L681 [37241,37318) 77/1/0/2/193b66c776ce |
| Q29 | PCI_EXP_LNKCAP2_SLS_64_0GB | L682 [37318,37395) 77/1/0/2/0b64e36f850c |
| Q30 | PCI_EXP_LNKCTL2 | L684 [37468,37520) 52/1/0/4/2904d312d8e6 |
| Q31 | PCI_EXP_LNKCTL2_TLS | L685 [37520,37558) 38/1/0/3/563408dad139 |
| Q32 | PCI_EXP_LNKCTL2_TLS_2_5GT | L686 [37558,37631) 73/1/0/2/d6491b82a573 |
| Q33 | PCI_EXP_LNKCTL2_TLS_5_0GT | L687 [37631,37702) 71/1/0/2/0bdad0f4407e |
| Q34 | PCI_EXP_LNKCTL2_TLS_8_0GT | L688 [37702,37773) 71/1/0/2/7fe514ce4905 |
| Q35 | PCI_EXP_LNKCTL2_TLS_16_0GT | L689 [37773,37846) 73/1/0/2/29db5faf8228 |
| Q36 | PCI_EXP_LNKCTL2_TLS_32_0GT | L690 [37846,37919) 73/1/0/2/872ba8366c49 |
| Q37 | PCI_EXP_LNKCTL2_TLS_64_0GT | L691 [37919,37992) 73/1/0/2/fa303a59d487 |
| Q38 | PCI_EXP_LNKCTL2_ENTER_COMP | L692 [37992,38059) 67/1/0/2/5ecfb7413a29 |
| Q39 | PCI_EXP_LNKCTL2_TX_MARGIN | L693 [38059,38124) 65/1/0/2/6e1f44ff6c74 |
| Q40 | PCI_EXP_LNKCTL2_HASD | L694 [38124,38197) 73/1/0/3/5c8ee480ee37 |
| Q41 | PCI_EXP_LNKSTA2 | L695 [38197,38248) 51/1/0/4/96476ce809a4 |
| Q42 | PCI_EXP_LNKSTA2_FLIT | L696 [38248,38310) 62/1/0/3/c59a3965e7b9 |

| 普通槽 | 别名及 time 原窗 | 用途 |
| --- | --- | --- |
| O01 | I · L11 [225,264) 39/1/0/0/2074b91d0f6e | UAPI 类型引入 |
| O02 | I · L13–19 [265,409) 144/7/0/19/32898b06262b | 非汇编的内核别名 |
| O03 | Y · L14 [296,318) 22/1/0/1/740c8ad71275 | 非汇编条件 |
| O04 | Y · L20–27 [442,624) 182/8/0/20/54017a85a9cc | 三种宽度的基础类型 |
| O05 | H · L26 [614,653) 39/1/0/0/4406eaa66c56 | 探测源文件的包含行 |
| O06 | A · L335–338 [9850,9977) 127/4/0/1/6b2e8044d88b | 注释的版本拆位 |
| O07 | A · L340–351 [9978,10374) 396/12/0/14/b64529040c5e | 注释的 LINK 角色集合 |
| O08 | A · L353–356 [10375,10507) 132/4/0/1/9df178d651f8 | 注释的二版判断 |
| O09 | A · L399–402 [11568,11685) 117/4/0/5/aebf9db39eb5 | 注释内三个寄存器的判断分派 |
| O10 | P · L642–649 [34604,34951) 347/8/0/8/d40cf9e3bd5b | 版本二组寄存器说明的完整注释 |
| O11 | P · L675 [36803,36880) 77/1/0/2/a6071775782e | 无链路版本二长度定义 |
| O12 | P · L683 [37395,37468) 73/1/0/2/1a8c2d46b515 | Crosslink 具名背景，非速率位 |
| O13 | P · L697 [38310,38383) 73/1/0/3/4d9633c3495f | 有链路版本二长度定义 |
| O14 | CF · L16–23 [684,926) 242/8/0/5/04510170d75f | 固定 Debug 和 Release 文本 |
| O15 | CF · L41 [1339,1381) 42/1/0/1/cbbe2a0a6613 | 三版编译文字探针；历史版另核 L40 |
| O16 | PN · L79 [2285,2317) 32/1/0/1/fbc05cdd7f27 | 三版各自 L79 的独立探针 |

## 五个开放文档成员与四个集合

下列为 257 具名原判，继续保留。作者仅提交本次可复开的补证与待审意见。每个可能判闭的动作由独审另取实物、取样、计量和上海实刻后自己署名。出现新缺口或证据未齐时保留 OPEN。表、分隔线、集合、报告及交回不得增加成员数。

**R254-01 · 首版单项署名。** I257.L216 续开签 c907b6a61163，原签件 db6a8cfbaaaa。D257.L2627–2782 的 156 笔来自 74 首诊版，口径 84 个诊断明文 OPEN、32 个直接措辞、40 个实质推定；257 独审首退两笔后文档 ID 为 158。此前 155 笔的原 77/36/42、只修指定六笔的 83/30/42 各带原版。R181-01/02、R185-01、R186-01/02、R224-01 返回首版实句。另核 R243-01 的成员 16:32:00.091344／910f24eff91c、集合 L551、报告 L611；核 R249-01 和 R250-01/02 个人表。直接重开 R247-01 初发 2d92b602ff1a/b7c6bb58f22e，L187 的诊断与 L581 成员原行分列。成员原版日 2026-12-27，上海 22:34:41.782164、98f67052af2d，原签人、实例、精度照录。D257.L2769 三个空字段须用原位各自证实。旧 R247-01 的后判仍闭。判闭以 158 行首次状态、时间证据类别、首人、现判、直接物证和用途正反可查为准；只有报告版日的条目保留原精度。

**R255-02 · 各阶段的真实取数返回。** I257.L218 续开签 86692fb62ac1／b3f2040589ca。沿 D252.L1338–1342 与 L1345–1349 分查 251 的返回材料和原图坐标。E254.L5187–5641 引文窗为 16447/455/0/192/68f559392288，41 正式、14 普通。M255.L789–793 五样及 L1223 早开样分开；256 五样的实物短签 ab03b49765d1、aa325ea091eb、f054b82873cc、31089e09039a、b76dad45e286，五笔值签均为 b396d026401a，实际引用依次为 D256.L26588、D256.L24838、T256.L565、E256.L1250、M256.L444；257 本人五阶段原返序号 545、655、669、683、720，其后各有本人署时。236–256 为 105 次／9870 格，加 257 五次共 110 次／10350 格。每次均回开该次原实物、固定 A/B 原载荷、案/边/图自己的键、坐标和值。已签早期件不改写。

D257.L3088–3192 曾对 236–249、252、253 共 80 笔登记未定位。本席只从公开冻结版复查，下面各行按 FIRST、D、T、E、M 顺序。表中的序号是原件明载，独审须重开相应字段，再补其实际报告的 UTC、含行尾签、原材料、真实署时和物理位置。原字段只有三元组时保留三元组；将从原日志直接取得的物理行与推定的排次分开。

| 期 | 当期执行首版 | 五个原返回序号 | 直接物证与实签核对 |
| --- | --- | --- | --- |
| 244 | 2e03e7f85cb8 | 287/464/488/498/508 | D245.L575，逐笔回 D244 首笔/当期 D、T、E、M；AD244.L247–251 |
| 245 | 65de55f7a5ef | 344/561/724/748/770 | D245.L607、611，T245.L37、E245.L29、M245.L39；AD245.L195–200 |
| 246 | ac55374e0122 | 383/797/804/809/814 | M246.L42 的 signed_samples 五个阶段，另核各件自己的取数表 |
| 247 | 2d007caa6834 | 392/422/623/652/724 | M247.L289 的 four_case_checks 五个阶段；AD247.L315–319 |
| 248 | 773ea4f31cef | 360/733/745/757/769 | M248.L1494 起 independent_stages 各阶段/native_return；AD248.L332 起 |
| 249 | bd9bffee224a | 385/435/562/588/620 | M249.L6146 起 stage_samples 各阶段/native；AD249.L315 起 |
| 252 | 89d77ef909b3 | 429/599/618/638/681 | M252.L213–217 原 native，AD252.L228–232 取数与实际签时 |
| 253 | fdcd684858e9 | 724/729/734/739/763 | M253.L615–619 各 action/source_native，L614 是另一次 COMPARE |

对 236–243 的 40 笔，本席已逐期检索同批初发六件及同期首版裁定，并检查 D257 对原材料的定位。可公开重开的图格、阶段实取范围、原成员或文件签照录。在已查原件中仍未核到这些阶段各自独立的签前图取数返回。M242.L171 是 P13 确认；243 的 native_graph_reopen、native_compare、native_first 区分整图回开、比较与首登返回。它们不能一笔顶五笔。244 的 FIRST 在 17:19:14.366647 取完、17:19:14.366661 签署，随后才返回 287；应按合并原笔登记。245 旧返回 313 与真正首签消费的 344 可分别复开。保留每一笔直接出典、检索版本/键、实得字段、未得字段及原因。可再核公开的最早本件、同期 I 和合法公开回引；禁止读旧席私档、拿现时重取冒充过去、从 P13 邻行补造。若有新公开原证，限对应一笔纠正。全部现存漏项经实查补齐，仍未定位者的实质、搜寻范围和边界已逐笔如实呈交，再由独审依据原合同判断所需原返回是否仍缺。凡原标准仍要求实际原返而缺证的成员应继续开放；报告必须区分已定位、组合返回、仅取样实物和原返未定位。

**R256-01 · I255 的实际交回。** I257.L220 续开签 351a0f755c89／914ac2131ac7。先核外件 22362563ee97/f0862c177dce 的 L543–557 与唯一内稿 I255.L453–467（149022 B，Blob ef6973a364b8，字节短签 65fe2987a67f），逐行回 15 个真签。外 L541 表头、L542 分隔 57 B/e00cbab24c4e、L559 计量、L561 报告各有用途；保留 R2/R3 原序。D256.L11622–11635、31428 与 D257.L1326 的错误/修正消费分开。本席重开主线接收的 I255 交回登记，原人 MYOS2-LEAD-002-CODEX-REVIEW-255、任务 01a2c042-0891-7720-acd9-528c9b2dd123、轮 01a2c042-1451-7ee3-90b7-09461c363add，上海 2026-12-29T13:42:44.015845+08:00。RECEIPT 的原取数 732/733/05:42:40.524Z/7bccc290d131，重开样 96/52/44/52；用原 record 的排序紧凑规范值实核 bb715b978315。I257.L220 的实际签件字节摘要 169cf7df1173 与原交回单指纹 1e37fa2b5f6e 分列，主线采纳后的增补件另列指纹。未来作者用同轮发表的 I257 直接原文、可获的主线同笔接收证据与各摘要归属交叉核，按类型给物理窗。仅有上一独审见证时标为见证，不能把报告末签、重排 JSON 或采纳增补件称为那份原签件。判闭须含两个层次的 15 行和独立 RECEIPT 的人、时、规范值、签件字节、原交回与用途，均经具名独立核回。

**R257-01 · 形参来源的直接用途。** I257.L222 首退 a4f387fde553／0bde50788003。O15 为固定 mykernel/fs/vfs/file.c L129 [3000,3054)，54/1/0/0/153258b49d13；Q42 的调用表达式证实传哪三个实参。两图 C01/03/05/09/11/14/15/17/19/22/24 的 E12 均到达 alloc_fd，旧 A、B 实载都使用三项 uint 形参，但均记 O15 直接 0、背景 24。按 A、B 各自原键和原载荷重建 24 个 E12，分别核 11 次 CALL、11 次 int −22、2 个缺项。22 个调用各有 3 个形参位置（共 66），原型实际直接消费是每图 11 格；其余 13 格逐一核背景或未访。C24 A.L1804 与 B.L2092 的两条半开原载荷各自指向 4294967360 的 ulong 比较和 64 的 uint end。再核 A.L1300–1301、B.L1301–1302 的原计数、E.L3256 及 L8477–8485 的直接调用与原型原文。保留旧分类，在本次补证中由逐格实际用途逆推两图、E 与所有消费件的汇总。类型别名、调用点、原型均单列。判闭需每个已达型参可反查 O15，各未达项不得冒记实际消费，既有值与原始错误均可复开。

**R257-02 · 技术首签的原编码。** I257.L224 首退 19e9f8618e72／31fdf2bf5be3。D252 于 89d77ef909b3/e1b528266625，原根 /first_technical_gate 在 L420–444 [51289,59190)，7901/25/0/0/8a931d876be0。冻结根有 24 个有序字段，L421 的 first_receipt_short12 为后附。仅去掉这一键，保持其他 23 键的插入顺序及全部嵌套类型/值，以 UTF-8、不转义中文、紧凑 JSON 分隔符、不排序、单 LF 恢复原字，7770/1/0/0/a7b95020c19f。D257.L2969 的两空格版 16473/927/0/0/3e804ced78c3 及 matches_original=false 属另一表示。原签可复核，两种编码和原错误都应保留。其余五个后附签各从自己原版及可证编码重建，尤其 D257 首签为按原序双空格、单 LF 的 396f0a8fb525，不能一概套 U252 格式。判闭看 107 个根逐项区分冻结和首件、签字段、顺序、规范值与线尾字节，原始不一致均解释，U252 自身的技术未知另按原门。

| 限定项 | 实物及作用 | 原物理行、字节半开段与精确五数 |
| --- | --- | --- |
| R254-01 | AD247 首诊 | L187 [13356,14026) 670/1/0/0/2ff5edd4f2aa |
| R254-01 | AD247 成员原笔 | L581 [237451,237818) 367/1/0/0/fc1417915110 |
| R254-01 | D257 三个空字段 | L2769 [550124,553999) 3875/1/0/0/f77f1f4bc64b |
| R255-02 | D257 第一个旧样字段 | L3088 [2913293,2914624) 1331/1/0/0/a0f359a43bc9 |
| R256-01 | I257 交回三种摘要 | L220 [19737,20519) 782/1/0/0/b5900556a650 |
| R257-01 | E257 原错用途 | L3256 [551923,554670) 2747/1/0/0/5f67edb4f4a9 |
| R257-01 | E257 O15 形参原引 | L8477–8485 [661069,661350) 281/9/0/0/98443f87c4b3 |
| R257-02 | D252 首签后附字段 | L421 [51311,51353) 42/1/0/0/e7a19d45d2ae |
| R257-02 | D257 把另一编码记作不相等 | L2969 [1606414,1622495) 16081/1/0/0/223810ce529b |
| U257-01 | D257 初次登记的冻结根 | L607–768 [39728,43523) 3795/162/0/0/ebe568e6aca1 |
| R257-01 | A257 C24/E12 原载荷 | L1804 [388155,390126) 1971/0/0/0/2d81d71bb5d8 |
| R257-01 | B257 C24/E12 原载荷 | L2092 [476091,478363) 2272/0/0/0/0e3c0ffe48ed |
| R254-01 | AD254 首诊 3fbb4955681e/419a0ae6a55a | L253 [21088,21791) 703/1/0/0/bccfe8424932 |
| R255-02 | AD255 首诊 22362563ee97/f0862c177dce | L238 [21960,22266) 306/1/0/0/662aadec7af3 |
| R256-01 | AD256 首诊 b33d4ac74bd1/f3b1949a99cd | L207 [17456,17983) 527/1/0/0/581aea264296 |

| 集合 | I257 有效成员，按首笔顺序 | I257 集合规范签／字节短签 | 258 独立复判门 |
| --- | --- | --- | --- |
| D00-254 | R254-01 false c907b6a61163；R254-02 true 1dfe4618a1e5／d70542cc111e | c90a3764d0bb／c5e218e6a3a8 | 先重核 R254-01 和 R254-02 原闭实物，再单签两员布尔与集合 |
| D00-255 | R255-01 true abed20e3084d／903a162601f4；R255-02 false 86692fb62ac1 | d574b56f2a48／dc1801f1f56f | 先核原真签，再依每批的图样原证复判后员，重签组 |
| D00-256 | R256-01 false 351a0f755c89 | 8173005ded42／bb6a1e28554e | 成员的 15 签及实际交回先验，再取集合样、判单员组 |
| D00-257 | R257-01 false a4f387fde553；R257-02 false 19e9f8618e72 | a521560bede1／77828c38a177 | 两个不同补证分别取得实名成员签，最后取新样签组 |

四期首次作者冻结的当期文档集合均为 []，逐期记录后来首退、前判和最新成员原签。后来的 CLOSED_PRESERVED 签只能证明复开，沿用原闭签的是 254 第二员、255 第一员。D00-253 已闭 3cbc5e81d8db／747400b62b5f，R253-01 原闭 5eb78f1f5b42。245 三员、246 一员、247 一员、248 空、249 一员、250–252 各两员仍从各期原签复核。组中全员各有有效闭签才可再取样、按原序签 CLOSED；任一缺证续 OPEN。258 作者自己的 D00-258 开始为空，不预置独审结论。

## 技术门与历史证据

每个旧 U 从首次增加其路径的固定执行提交取原件，并证单父中同路径缺位。257 之前为 83 版、106 根、1546 个冻结字段、1541 个首笔字段、379 个有序判据；加 D257 首版 30／29 字段和 4 项有序判据，本期入口为 84 版、107 根、1576／1570 字段、383 判据。U252–U257 各有一笔后附，不把后附摘要算入签前原值。D257.L607–768 的 U257-01 首登是作者 15:31:11.005543、原签 396f0a8fb525；I257 技术维持签 8af32ff20da1／1220b2e5913d。

逐 U 给原限定 ID、首次版/Blob、根原键、原字段顺序、原始字段名/类型/值的直接半开窗、含尾信息与原规范签、实质判据、首人/原时精度、上判和本次判断。原键和值各取本身精确段，不吞下一键。以原证逐门判断“本题材料足以满足旧门哪些判据”和“旧材料足以证明本题哪项”，分别给有/无和具体差额。U235 同端口同次 S/K 与其读者在条件成立时可共用，目标 T 和 Z 需另有原字；U239 的负载尺寸、U240 的物理槽、U245 两端电源、U246 延迟、U256 双端 PTM 仍各要自身配置和消费。U257 的任务、signal、限额单字段及 f_dupfd 原证与本题端口无替代关系。可共享项只列已匹配的身份、视图、字段、时刻，不能继承前期“79 个可共身份”的统计。保留 153 旧闭项最近具名裁定，逐笔 158 文档、107 技术的六列原账（全 ID、首诊/前判/作者冻结、首署人与原时、现处置、原窗/前判/本件原键、判据及实际证物）。151 和 153 以各期具名原判为准。

仅在 Owner 另授指定活动构建、该普通端口与同次非敏感只读原证范围后，才可把目标与现速比较归于真实链路。重开须绑定同一功能、同一读取视图、活动定义、能力起点/ID/F 与端口角色，再按主张逐项取得 S、K、T、Z 的实际偏移、宽度、出现、原字与读取顺序，以及同次读者实际采用的控制码、支持位、现速或 Flit 位。实际速率变化、进入模式、物理裕量或测得吞吐另需该链路的相应时序或观测。此处仅规定证据门。两图各签冻、重开全比并与 107 门逐项比较后，若仍有独立实证缺口，实际发现者另取 FIRST 样、自己的用量与上海时刻，首次签 MyOS2:258:U258-01。若已被旧门充分覆盖，引用其限定 ID。

保留 216–257 的 42 期冻结和审后值、发表的外层裁定及各唯一嵌入内稿。因 I257 尚待同轮发表，后任须在实际提交从外件查唯一子串，实记内外字节差与各自物理行；25 个唯一嵌入是以上一期 24 加本期一件的预计，须以实测核回。223 原 A/B 与 224 补正的两图分计。原 70 组 11526/7254/4272/7398、规定样 2910/1912/998/1988，添 257 后 72 组 12102/7788/4314/7932，规定样 3006/1992/1014/2068。各组直接从原图自身取全格、原案原边、两端与原值/首因、末格/原载荷、事件数，保留旧多事件语义。245–257 独审各期实取 128/504/448/504/432/432/432/432/432/432/432/432/576，245 为规定样。247 原作者 29/29/0、独审 29/28/1、正式子集 28/28/0。248–257 正式 36/22/16/9/31/19/41/53/11/43，普通 1/2/2/11/14/10/14/10/6/19。作者全比、独审全比、指定样本、每次签前取样与历史累计五类数各归其原版。

证据优先保留一次直接全原窗，重复使用通过固定版、Blob、根键或格键、物理行和半开字节指向它。每件在自己的使用点列真正读过的源、实用字段和返回的物理段。跨册的间接见证注明中间版与直接目标，附可复开的内容摘要。无需把上代整份账本、同一原签对象或字段目录嵌套复制进下一代。

## 交付、实签与发表

未来作者只交六件于 agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-pcie-link-target-speed-258/，当前目录尚未建立。每件各具来源、阶段与个人签字头。

| 拟交文件 | 该件的直接消费与验收 |
| --- | --- |
| MANIFEST.md | 最后取得定稿五件，记录每件版本、来源/用途、开工自检原句、实测 P6、每次取样与原返和用量。 |
| kernel-pcie-link-target-speed.md | 按同一端口的普通输入逐案给现速、目标、支持位、状态和实际停止原因。表列自有双图原格、类型和单位。 |
| facts-and-boundaries.yaml | A 按稀疏寄存器与具名掩码独算 240 格，交双向可查的来源和首因。 |
| kernel-pcie-link-target-speed-paths.dot | B 以独立拆位及按码表重算 240 格，真箭头与可逆原载荷各自核回。 |
| deferred-findings.yaml | D 核 158 文档、107 旧门、五个开放 R 与四个开放 D00。保留首版实际字段及可证的每笔原返，逐门比较后才可首登。 |
| evidence.md | E 从冻结 A/B 原文重新提取 240 对，列两侧键、精确字节段、事件、未访、全部正式及普通原窗和分件直接用途。 |

A、B 从各自独立表示取数，各自冻结和实签。COMPARE 再开两份定稿取全 480 格。逐门实比后，若新首登，FIRST 另取 96 格；D、T、E、M 每阶段再实取同四案 96 格。作者合计无 FIRST 为 864 格，有 FIRST 为 960 格。独审另做 480 格全比；每笔文档成员、既闭复核、新技术项、各组、技术、正式、报告、交回均按真实阶段独立取相应实物、从双图另取 96 格、保留完整原生返回，再取本人 P13、上海时刻与实签。重复/废弃预样与实际用样分别留痕。签后展开检查或再签须另有序，不能用同一早开样顶替。M 最后重开已冻五件，实核旧树及完整六件之后另签交回。执行作者与 X18 两路 G04、停写后再另派具名独审。X18 核流程、采纳、单父保旧串行发表三件，回读固定提交、检出、固定和活动 Contents、API Blob、两 PR 三类讨论全部分页至空页，核唯一评论、原评论四字段与正文指纹。

P1 检查全部公开原件、图、摘要、供发表字段和文件名，禁止本机绝对路径及本机相对前缀、凭据、连续 40 个十六进制字符。P2/P6 用定义内原文独算三数，M 需核三条启动原句并逐字登记开工自检。P3/P4 分三版、实际通道和两个探针。P5/P7/P8 明确来源、固定假设、历史保全与实证门，P10 核顺序/类型/单位，P11 每席亲读，P12 阶段 2。P9 的 1/2/3/4/5/7/8/9/11/13 仅静态文书、6 核回执外引、10 核旧树和净增、12 依交付类别。P13 每签列自己最近和累计六数、输入峰当时的最近及累计六数、上下文限，附真实原生序号、物理行、UTC 与含尾短签。完整本地 P9、项目程序或项目脚本、编译/预处理/链接、Graphviz、模拟/VM、实机、真实 I/O、安全测试和密码分析均 NOT_RUN。

257 执行后 960 正、3863 负。拟发 6 个正项：257 独审、限定技术、正式文档退回、R257-01 和 R257-02 首退，以及 258 TASK_RELEASE。本次校验 109 个负项，其中 9 个已在旧负账；3 个旧负转正。去重后预计 966 正、3960 负，实际以 G04 为准。旧 257 TASK_RELEASE、EXEC-117 的 FORMAL_DELIVERY 均保留在原正账。本次标记里无重复正项或误列为负的历史正项。

设计署名 MYOS2-LEAD-002-CODEX-DESIGN-258，任务 01a2c0d9-d29d-7f81-8b75-9b23850f47e1，轮 01a2c0d9-e644-7a53-8e9f-833db77f42e4。上海 2026-12-29T16:31:39.592212+08:00。签前独立取样原件 5a59c44ef74b，实际返回 725/726/2026-12-29T08:31:35.765Z/75f7775d3c03。P13 六数顺序为输入／缓存输入／缓存写入／输出／推理输出／总计。近次原生 726/727/2026-12-29T08:31:35.765Z/dfb69b03b45a，最近 69169/68728/0/157/28/69326，累计 13298696/12790718/0/58972/9716/13357668，上下文限 258400。输入峰原生 163/164/2026-12-29T08:12:23.695Z/8ba2046095e6，其时最近 245603/233864/0/35/0/245638，累计 3339035/3113747/0/3448/1206/3342483，上下文限 258400。
