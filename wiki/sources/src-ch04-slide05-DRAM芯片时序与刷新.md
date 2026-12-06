---
id: src-ch04-slide05
title: "资料摘要：第4章课件5 — DRAM典型芯片(1103/4116)、时序、刷新与SRAM对比"
type: source
source_kind: lecture_slides
chapter: ch04
raw_path: "raw/lecture_slides/ch04_存储器/第四章5.pdf"
pages_or_duration: "9页 (17张PPT)"
status: digested
updated: 2026-12-05
---

# 资料摘要：第 4 章课件 5（`第四章5.pdf`）

- **原始文件**：`raw/lecture_slides/ch04_存储器/第四章5.pdf`
- **对应主线章节**：[第 4 章：存储器](../chapters/ch04-存储器.md)
- **来源口径**：课堂课件（沿用唐朔飞经典深蓝底板电路图）
- **逻辑顺序说明**：虽然文件名编号为 `5`，但内容紧接 [第四章2.pdf](src-ch04-slide02-译码方式与RAM基础.md) 的 DRAM 单元电路，在 [第四章3.pdf](src-ch04-slide03-ROM与主存扩展引入.md)（ROM）之前！

## 1. 内容大纲
- `P1-P4`：**三管动态 RAM 芯片 Intel 1103**（`32×32` 矩阵 = `1K×1` 位）：
  - 行译码器输入 $A_9 \sim A_5$（5 位译出 32 行，每行配读选择线和写选择线），列译码器输入 $A_4 \sim A_0$（5 位译出 32 列），每列配读数据线、写数据线和刷新放大器。
  - 动画分解演示读操作（地址 `00000_00000` 选中 0 行 0 列）与写操作（地址 `11111_00001` 选中 31 行 1 列）。
- `P5-P6`：**单管动态 RAM 芯片 4116（`16K×1` 位）**：
  - 外特性：采用**行、列地址分时复用**技术，仅需 **7 根地址引脚** $A'_6 \sim A'_0$（14 位地址分两次送入，配合行选通 $\overline{\text{RAS}}$ 与列选通 $\overline{\text{CAS}}$ 锁存至行/列地址缓存器），显著减少封装引脚数！
  - 内部结构：左右两个 `64×128` 阵列（共 128 根行线 × 128 根列选择），中间夹 128 个读出/再生放大器；读操作具有破坏性，经读放大器自动重写再生。
- `P6-P7`：**DRAM 读写时序**：
  - 读时序：行地址 $\overline{\text{RAS}}$ 有效 → $\overline{\text{WE}}$ 为高（读） → 列地址 $\overline{\text{CAS}}$ 有效 → $D_{\text{OUT}}$ 有效。
  - 写时序：行地址 $\overline{\text{RAS}}$ 有效 → $\overline{\text{WE}}$ 为低（写）且 $D_{\text{IN}}$ 有效 → 列地址 $\overline{\text{CAS}}$ 有效。
- `P7-P8`：**DRAM 三种刷新方式**（均以 `128×128` 矩阵、最大刷新间隔 `2 ms`、基本存取周期 `0.5 μs` 为例）：
  - ① 集中刷新：前 3872 周期读写/维持，后 128 周期集中刷新；死区 = $0.5\mu\text{s} \times 128 = 64\mu\text{s}$，死时间率 = $128/4000 = 3.2\%$。
  - ② 分散刷新：将存取周期拉长为 $t_C = t_M + t_R = 0.5\mu\text{s} + 0.5\mu\text{s} = 1\mu\text{s}$，每存取一次顺带刷一行，无死区但过度刷新（每 $128\mu\text{s}$ 就全刷一遍）、降低系统速度。
  - ③ 异步刷新（分散与集中结合）：每隔 $2000\mu\text{s}/128 \approx 15.6\mu\text{s}$ 刷新一行，单次死区仅 $0.5\mu\text{s}$；若安排在 CPU 指令译码阶段刷新，则可彻底消除死区！
- `P9`：**DRAM 与 SRAM 的 7 维度对比表**（存储原理、集成度、芯片引脚、功耗、价格、速度、刷新；DRAM 作主存，SRAM 作缓存）。

## 2. 已同步写入的知识库词条
- 硬件部件：[DRAM 与 Intel 1103 / 4116 芯片](../components/dram与intel-1103-4116芯片.md)
- 算法与流程：[DRAM 刷新机制与时序](../algorithms/dram-刷新机制与时序.md)
- 对比：[SRAM vs DRAM](../comparisons/sram-vs-dram.md)、[DRAM 三种刷新方式对比](../comparisons/dram-三种刷新方式对比.md)
- 公式：[核心公式速查表](../exam_prep/formulas.md)
