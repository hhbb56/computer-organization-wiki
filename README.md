# Computer Organization Wiki（计算机组成原理个人知识库）

> 一个基于 **LLM-Wiki（原材料库 → AI 维护百科 → 考前导出）** 范式构建的《计算机组成原理》结构化知识库与备考系统。  
> 主线采用 **唐朔飞《计算机组成原理》** 章节体系，并内置 **王道 408** 跨章节映射与口径差异对照。

---

## 核心特性

- **专为计组定制的知识结构**：在传统 Wiki 基础上新增 `chapters/`（章节数据通路主干）、`components/`（典型芯片与硬件部件，如 Intel 2114 / 1103 / 4116 / 74138）、`algorithms/`（定点乘除、Booth 算法、DRAM 刷新、浮点加减等手算与硬件时序流程）与 `exam_prep/problem_patterns/`（期末高频大题模板库）。
- **跨教材 / 教学视频兼容**：通过 [AGENTS.md](AGENTS.md) 内置跨体系章节映射表与口径差异标注机制，方便持续融合课堂课件、408 复习视频与其他教材笔记。
- **强关联与可溯源**：全站 **84 篇** 正文词条、数百条相对路径双向链接，支持在 GitHub、Obsidian、VS Code 中直接跳转浏览；每条定义、公式与例题均配有课件/视频来源摘要页索引。
- **隐私与版权隔离**：本地 `raw/` 目录用于存放只读原始课件、试卷与视频，已通过 `.gitignore` 完整排除在公开仓库之外。

---

## 快速导航

- **全局总目录与进度台账**：[wiki/index.md](wiki/index.md)
- **AI 维护工作手册**：[AGENTS.md](AGENTS.md)
- **全书核心公式与单位速查表**：[wiki/exam_prep/formulas.md](wiki/exam_prep/formulas.md)
- **高频考点与复习预测**：[wiki/exam_prep/predictions.md](wiki/exam_prep/predictions.md)
- **操作日志**：[wiki/log.md](wiki/log.md)

### 当前章节覆盖进度

| 主线章节（唐朔飞） | 对应王道 408 | 状态 | 入口 |
| --- | --- | :---: | --- |
| **第 1 章** 计算机系统概论 | 第 1 章 概述 | 🟢 已完成 | [ch01-计算机系统概论.md](wiki/chapters/ch01-计算机系统概论.md) |
| **第 3 章** 系统总线 | 第 6 章 总线 | ⚪ 待补充 | — |
| **第 4 章** 存储器 | 第 3 章 存储系统 | 🟢 全章完整覆盖 | [ch04-存储器.md](wiki/chapters/ch04-存储器.md) |
| **第 5 章** 输入输出系统 | 第 7 章 I/O 系统 | ⚪ 待补充 | — |
| **第 6 章** 计算机的运算方法 | 第 2 章 数据表示与运算 | 🟢 主干完整（含 ALU/CLA） | [ch06-计算机的运算方法.md](wiki/chapters/ch06-计算机的运算方法.md) |
| **第 7 章** 指令系统 | 第 4 章 指令系统 | 🟢 已完成 | [ch07-指令系统.md](wiki/chapters/ch07-指令系统.md) |
| **第 8 章** CPU 的结构和功能 | 第 5 章 CPU（前半） | 🟢 全章已完成 | [ch08-CPU的结构和功能.md](wiki/chapters/ch08-CPU的结构和功能.md) |
| **第 9-10 章** 控制单元 | 第 5 章 CPU（后半） | ⚪ 待补充 | — |

### 8 篇高频压轴大题模板

1. [主存字位扩展、74138 译码连线与片选故障排查](wiki/exam_prep/problem_patterns/主存字位扩展与74138片选译码.md)
2. [Cache 地址格式拆分与性能计算](wiki/exam_prep/problem_patterns/cache-地址格式与性能计算.md)
3. [补码溢出判断与定点乘除法手算](wiki/exam_prep/problem_patterns/补码溢出与定点乘除手算模板.md)
4. [浮点编码转换、规格化与加减运算](wiki/exam_prep/problem_patterns/浮点规格化与加减运算大题模板.md)
5. [扩展操作码计算与指令格式综合设计](wiki/exam_prep/problem_patterns/扩展操作码与指令格式设计.md)
6. [寻址方式有效地址 EA、相对转移与堆栈追踪计算](wiki/exam_prep/problem_patterns/寻址方式有效地址与相对堆栈计算.md)
7. [流水线性能计算与冒险时空图分析](wiki/exam_prep/problem_patterns/流水线性能与冒险时空图计算.md)
8. [多重中断屏蔽字设计与指令访存次数计数](wiki/exam_prep/problem_patterns/多重中断屏蔽字与指令访存次数.md)

---

## 仓库目录结构

```text
computer-organization-wiki/
├── README.md                  # 仓库说明与快速入口
├── AGENTS.md                  # AI 维护工作手册（唯一规则真源）
├── raw/                       # 本地原材料只读区（.gitignore 已排除原文件）
├── wiki/                      # AI 持续维护的结构化知识成品区
│   ├── index.md               # 全局导航地图与进度台账
│   ├── log.md                 # 操作日志
│   ├── _templates/            # 7 套标准词条模板
│   ├── sources/               # 单篇资料摘要页（可溯源）
│   ├── chapters/              # 按章串联的知识主干与数据通路图
│   ├── concepts/              # 核心概念与原理百科
│   ├── components/            # 硬件部件、典型芯片与寄存器
│   ├── algorithms/            # 运算算法与硬件时序流程
│   ├── comparisons/           # 高频对比辨析（简答/选择速背）
│   └── exam_prep/             # 公式速查、错题本、押题、大题模板、自测题
└── outputs/                   # 考前冲刺导出区（思维导图、速记卡、Anki 等）
```

---

## 本地配合 AI 持续维护

1. 将新的课程 PPT、教学视频字幕/讲稿或真题放入本地 `raw/inbox/`（不会被 Git 上传）；
2. 使用任意支持 `AGENTS.md` / `CLAUDE.md` 的 AI 编程或学习助手打开仓库，直接发送“将 `raw/inbox/` 新资料入库”；
3. AI 会按 [AGENTS.md](AGENTS.md) 中的标准流程完成归档、增量合并词条、双向链接维护与全站断链体检。
