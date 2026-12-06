---
id: src-exam-2026-midterm
title: "资料摘要：2026 期中考试试卷（第4章存储器 4道主观大题全解）"
type: source
source_kind: past_paper
chapter: ch04
raw_path: "raw/past_papers/期中考试.pdf"
pages_or_duration: "2页 (4道主观大题，共40分)"
status: digested
updated: 2026-12-05
---

# 资料摘要：期中考试试卷（`期中考试.pdf`）

- **原始文件**：`raw/past_papers/期中考试.pdf`
- **覆盖章节**：**100% 集中于 [第 4 章：存储器](../chapters/ch04-存储器.md)**（主存扩展、74138 译码连线、组相联 Cache 地址格式、Cache 命中率与性能计算）
- **试卷结构**：第一大题共 4 道主观大题，每题 10 分，满分 40 分。

---

## 逐题题干与标准解析

### 第 1 题（10分）：主存地址/数据线与芯片数量计算
- **题干**：一个容量为 `32K×16 位` 的存储器，其地址线和数据线的总和是多少？当选用下列不同规格的存储芯片时，各需要多少片？`1K×4 位`、`2K×8 位`、`4K×4 位`、`8K×1 位`、`4K×8 位`、`8K×8 位`。
- **标准解**：
  1. **地址线 + 数据线总和**：$32\text{K} = 2^{15} \implies 15$ 根地址线；字长 16 位 $\implies 16$ 根数据线；总和 $= 15 + 16 = \mathbf{31}$ 根。
  2. **各规格所需片数**（总容量 $32\text{K} \times 16$ 位）：
     - `1K×4 位`：$(32\text{K}/1\text{K}) \times (16/4) = 32 \times 4 = \mathbf{128}$ 片
     - `2K×8 位`：$(32\text{K}/2\text{K}) \times (16/8) = 16 \times 2 = \mathbf{32}$ 片
     - `4K×4 位`：$(32\text{K}/4\text{K}) \times (16/4) = 8 \times 4 = \mathbf{32}$ 片
     - `8K×1 位`：$(32\text{K}/8\text{K}) \times (16/1) = 4 \times 16 = \mathbf{64}$ 片
     - `4K×8 位`：$(32\text{K}/4\text{K}) \times (16/8) = 8 \times 2 = \mathbf{16}$ 片
     - `8K×8 位`：$(32\text{K}/8\text{K}) \times (16/8) = 4 \times 2 = \mathbf{8}$ 片
- **沉淀模板**：[主存字位扩展与 74138 片选译码](../exam_prep/problem_patterns/主存字位扩展与74138片选译码.md)

---

### 第 2 题（10分）：74138 译码器连线、地址范围与故障排查
- **题干**：设 CPU 共有 16 根地址线，8 根数据线，并用 $\overline{\text{MREQ}}$（低电平有效）作访存控制信号，$R/\overline{W}$ 作读/写命令信号（高电平为读，低电平为写）。现有 8 片 `8K×8` 位的 RAM 与 CPU 相连。(1) 用 74138 译码器画出 CPU 与存储器芯片相连。(2) 写出每片 RAM 的地址范围。(3) 如果运行时发现不论往哪片 RAM 写入数据，以 `A000H` 为起始地址的存储器芯片都有预期相同的数据，分析故障原因。
- **标准解要点**：
  1. **连线**：$A_{12} \sim A_0$ 并联接 8 片 RAM 片内地址；$D_7 \sim D_0$ 并联；$R/\overline{W}$ 并联接各片 $\overline{\text{WE}}$；高 3 位 $A_{15}, A_{14}, A_{13}$ 分别接 74138 的 $C, B, A$；使能端 $G_1=+5\text{V}$，$\overline{G_{2A}}=\overline{\text{MREQ}}$，$\overline{G_{2B}}=\text{GND}$；输出 $\overline{Y_0} \sim \overline{Y_7}$ 分别接 8 片 RAM 的 $\overline{\text{CS}}$。
  2. **地址范围**：每片 $8\text{K} = 2000\text{H}$，依次为 `0000H~1FFFH`、`2000H~3FFFH`、`4000H~5FFFH`、`6000H~7FFFH`、`8000H~9FFFH`、**`A000H~BFFFH`（第 5 片，对应 $\overline{Y_5}$）**、`C000H~DFFFH`、`E000H~FFFFH`。
  3. **故障分析**：以 `A000H` 为起始地址的是第 5 片（$\overline{Y_5}$）。由于所有芯片的数据线、片内地址线与写控制线并联，任何写操作都会写入该片，说明**第 5 片 RAM 的片选端 $\overline{\text{CS}}$ 始终处于低电平有效状态**（例如：$\overline{\text{CS}}$ 对地短路/恒接低电平，或 74138 的 $\overline{Y_5}$ 输出损坏恒为低电平，或 $\overline{\text{CS}}$ 误接至 $\overline{\text{MREQ}}$）。
- **详细框图与模板**：[主存字位扩展与 74138 片选译码](../exam_prep/problem_patterns/主存字位扩展与74138片选译码.md) | [74138 译码器](../components/74138-译码器.md)

---

### 第 3 题（10分）：组相联 Cache 地址位数与主存地址格式
- **题干**：一个组相联映射的 Cache 由 64 块组成，每组内包含 4 块。主存包含 4096 块，每块由 128 字组成，访存地址为字地址。试问主存和 Cache 的地址各为几位？画出主存的地址格式。
- **标准解**：
  - 块内地址（字地址）：$128 = 2^7 \implies \mathbf{7}$ 位
  - 主存块数：$4096 = 2^{12} \implies$ 主存块号 12 位 $\implies$ **主存地址 $= 12 + 7 = \mathbf{19}$ 位**
  - Cache 块数：$64 = 2^6 \implies$ Cache 块号 6 位 $\implies$ **Cache 地址 $= 6 + 7 = \mathbf{13}$ 位**
  - Cache 组数：$64 / 4 = 16 = 2^4 \implies$ **组地址占 $\mathbf{4}$ 位**
  - 主存字块标记（Tag）：$19 - 4 - 7 = \mathbf{8}$ 位（等价于 $12 - 4 = 8$ 位）
  - **主存地址格式（19 位）**：`[ 主存字块标记 8位 | 组地址 4位 | 块内地址 7位 ]`
- **沉淀模板**：[Cache 地址格式与性能计算](../exam_prep/problem_patterns/cache-地址格式与性能计算.md)

---

### 第 4 题（10分）：Cache 命中率、平均访问时间、效率与性能提升
- **题干**：假设 CPU 执行某段程序时共访问 Cache 命中 5600 次，访问主存 400 次，已知 Cache 的存取周期是 25ns，主存的存取周期是 125ns，求 Cache 的命中率以及 Cache-主存系统的平均访问时间和效率，试问该系统的性能提高了多少？
- **标准解（按课堂 PPT 同时访问口径）**：
  1. 命中率：$h = \frac{5600}{5600 + 400} = \frac{14}{15} \approx \mathbf{93.33\%}$
  2. 平均访问时间：$t_a = h t_c + (1-h) t_m = \frac{14}{15} \times 25 + \frac{1}{15} \times 125 = \frac{95}{3} \approx \mathbf{31.67\text{ns}}$
  3. 访问效率：$e = \frac{t_c}{t_a} \times 100\% = \frac{25}{95/3} \times 100\% = \frac{15}{19} \approx \mathbf{78.95\%}$
  4. 性能提高：相对无 Cache 直接访存（$125\text{ns}$），访问速度提高到原来的 $\frac{t_m}{t_a} = \frac{125}{95/3} = \frac{75}{19} \approx \mathbf{3.95}$ 倍（即净提高了 $\frac{t_m - t_a}{t_a} \approx \mathbf{2.95}$ 倍 / **294.7%**）。
- **沉淀模板**：[Cache 地址格式与性能计算](../exam_prep/problem_patterns/cache-地址格式与性能计算.md)
