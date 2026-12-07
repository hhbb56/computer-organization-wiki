# AI 操作日志（Operation Log）

> 按时间倒序记录知识库的每一次建库、入库、修订、出题与健康检查操作。

---

## [2026-12-06] 新增第 1 章全章精讲视频（`cff908a3`，13:48）多模态转录与增量入库

- **操作类型**：`ingest` / `merge`
- **消化原始视频**：`raw/videos/cff908a36bedf53a15b271a81d507485.mp4`（13:48）→ 生成带 `[MM:SS]` 时间戳讲稿 `raw/transcripts/video_cff908a3.md`（至此本库全部 5 个已覆盖章节 `ch01/04/06/07/08` 均已配齐配套全章精讲视频）。
- **新建词条（1 篇，全站正文词条增至 84 篇）**：`wiki/sources/src-video-ch01-计算机系统概论全章精讲.md`。
- **增量合并已有第 1 章词条（4 篇，零重复）**：
  - `wiki/chapters/ch01-计算机系统概论.md`：更新跨章链接至已建成的第 6、7、8 章并登记视频来源；
  - `wiki/concepts/计算机系统层次结构与软硬件.md`：补充“裸机”、软件二分口诀与五级层次（课堂 PPT vs 视频传统分法）口径差异说明；
  - `wiki/concepts/冯诺依曼体系与计算机工作过程.md`：补充“第 6 条以运算器为中心是局限非优点”、现实 PC 七大零件归类（主板/电源不归五类）、后厨类比与“本章按取指-分析-执行三步作答”口径提示；
  - `wiki/concepts/计算机主要技术指标与性能评估.md`：补充“速度不能只看主频”实战算例（A 机 `3.0 GHz/CPI=3` `100 ns` vs B 机 `2.0 GHz/CPI=1.5` `75 ns`）与 6 维性能权衡。
- **同步更新**：`raw/videos/video_links.md`、`wiki/index.md`、`wiki/log.md`、`README.md`。

---

## [2026-12-06] 完成 4 份全章教学视频多模态转录与增量入库（补齐第 4/6 章空缺 + 新增第 8 章 CPU）

- **操作类型**：`ingest` / `merge` / `lint`
- **消化原始视频（共 4 份 MP4，总时长 59:07，均生成带 `[MM:SS]` 时间戳讲稿至 `raw/transcripts/`）**：
  - `d9ca6eea...mp4`（15:00）→ `raw/transcripts/video_d9ca6eea.md`（**第 4 章 存储器全章精讲**，13 道例题）
  - `43ce63e8...mp4`（15:01）→ `raw/transcripts/video_43ce63e8.md`（**第 6 章 运算方法全章精讲**，11 道例题，含 3 处校勘）
  - `6efb3464...mp4`（14:06）→ `raw/transcripts/video_6efb3464.md`（**第 7 章 指令系统全章速通**，6 道算例 + 8 失分点）
  - `72b4da8f...mp4`（15:00）→ `raw/transcripts/video_72b4da8f.md`（**全新第 8 章 CPU 的结构和功能全章精讲**，9 道例题）
- **新建词条（18 篇，全站正文词条增至 83 篇）**：
  - `sources/`（4 篇）：`src-video-ch04` / `ch06` / `ch07` / `ch08` 视频溯源摘要
  - `ch04` 补缺（5 篇）：`双端口与多体低位交叉存储器.md`、`海明校验码编码与单错纠正.md`、`cache-写策略与替换算法对比.md`、`虚拟存储器与tlb快表.md`、`辅助存储器-磁盘ssd与raid.md`
  - `ch06` 补缺（1 篇）：`alu与先行进位加法器-cla.md`
  - `ch08` 全新整章（8 篇）：`ch08-CPU的结构和功能.md`、3 篇核心概念、2 篇高频对比（超标量/超流水线/VLIW、同步异常 vs 异步中断）、2 篇压轴大题模板（流水线性能与 RAW 时空图、多重中断屏蔽字与指令访存次数）
- **增量合并已有词条（10 篇，零重复页面）**：更新 `ch04`、`ch06`、`ch07` 章节主干、Cache 概念、操作数与操作类型（补独立/映射 I/O）、原码除法（补补码除判据）、浮点加减（补误差账本）、以及 4 篇已有大题模板（补 EPROM `F0000H`、`12345678H` 4 路拆位、8352 零地址、`SP=0FF4H` 等新母题）。
- **同步更新**：`raw/videos/video_links.md`、`wiki/exam_prep/formulas.md`、`wiki/exam_prep/predictions.md`、`wiki/index.md`、`wiki/log.md`、`README.md`。

---

## [2026-12-05] 完成剩余全部 3 章（第 1、6、7 章共 12 份 PDF / 151 页）批量入库与全站体检

- **操作类型**：`ingest` / `lint`
- **消化原始资料（剩余全部 12 份 PDF，151 页逐页视觉读取，至此 `raw/` 现有 18 份资料 100% 入库完毕）**：
  - 第 1 章：`第一章.pdf`（31 页）+ `第一章测试题.pdf`（6 页，确认用户实得 17/17 满分）
  - 第 6 章：`第六章.pdf`（16 页）、`第六章(2).pdf`（11 页）、`第六章(3).pdf`（12 页）、`第六章(4).pdf`（13 页）、`第六章5.pdf`（10 页）、`第六章6.pdf`（15 页）——共计 77 页，厘清真实授课顺序并勘误课件 9 处印刷笔误
  - 第 7 章：`第七章.pdf`（14 页）、`第七章2.pdf`（12 页）、`第七章3.pdf`（9 页）、`第七章4.pdf`（2 页）——共计 37 页，补全例 7.7 第 (3) 问缺失解答
- **本批新增词条（共 42 篇，全站累计 62 篇成品词条）**：
  - **第 1 章（9 篇）**：2 篇摘要、`ch01-计算机系统概论.md`、3 篇概念、1 篇部件（`MAR/MDR/PC/IR/ACC/MQ/X`）、2 篇对比（体系结构 vs 组成、系统软件 vs 应用软件）
  - **第 6 章（19 篇）**：6 篇摘要、`ch06-计算机的运算方法.md`、3 篇概念（原补反移码、定点/浮点/IEEE 754、算术/逻辑移位）、5 篇核心算法（补码加减溢出、原码一位/两位乘、Booth 补码乘、原码恢复/加减交替除、浮点加减 5 步规格化）、2 篇对比（四码对比、定点 vs 浮点）、2 篇大题模板（定点乘除与溢出、浮点规格化与加减）
  - **第 7 章（14 篇）**：4 篇摘要、`ch07-指令系统.md`、5 篇概念（指令格式、扩展操作码、操作数与操作类型、寻址方式、RISC 技术）、2 篇对比（RISC vs CISC、数据寻址对比含基址 vs 变址）、2 篇大题模板（扩展操作码与格式设计、有效地址/相对转移/堆栈追踪）
- **同步更新**：全面更新 `wiki/exam_prep/formulas.md`、`wiki/exam_prep/predictions.md`、`wiki/index.md` 与 `wiki/log.md`。

---

## [2026-12-05] 完成第 4 章《存储器》（5 份课件）与期中考试试卷完整入库

- **操作类型**：`ingest`
- **消化原始资料（共 6 份 PDF，42 页，全部视觉逐页读取 + 批注提取）**：
  - `raw/lecture_slides/ch04_存储器/第四章.pdf`（11 页）、`第四章2.pdf`（9 页，核验融入 2 处个人文字批注）、`第四章5.pdf`（9 页，识别其逻辑顺位在课件 2 与课件 3 之间）、`第四章3.pdf`（5 页）、`第四章4.pdf`（6 页）
  - `raw/past_papers/期中考试.pdf`（2 页，全部 4 道 10 分主观大题均为第 4 章内容）
- **新增词条（共 20 篇）**：
  - `sources/`（6 篇）：5 份第 4 章课件摘要 + 期中考试全解摘要
  - `chapters/`（1 篇）：`ch04-存储器.md`（串联整章知识地图并显式标出缺口：海明码、多体交叉、Cache 写策略与替换算法、辅存）
  - `concepts/`（4 篇）：存储器分类与层次结构、半导体芯片译码方式（线选法与重合法）、只读存储器 ROM 与 Flash、Cache 工作原理与地址映射（含同时访问 vs 串行访问口径差异说明）
  - `components/`（3 篇）：SRAM 与 Intel 2114 芯片、DRAM 与 Intel 1103/4116 芯片、74138 译码器
  - `algorithms/`（1 篇）：DRAM 刷新机制与读写时序
  - `comparisons/`（3 篇）：SRAM vs DRAM、DRAM 三种刷新方式对比、大端模式 vs 小端模式
  - `exam_prep/problem_patterns/`（2 篇）：主存字位扩展与 74138 片选译码（含期中 Q1/Q2 与 `A000H` 故障分析）、Cache 地址格式与性能计算（含期中 Q3/Q4 与课堂例 4.7）
- **同步更新**：`wiki/exam_prep/formulas.md`、`wiki/exam_prep/predictions.md`、`wiki/index.md`、`wiki/log.md`。

---

## [2026-12-05] 初始化计算机组成原理知识库架构并归档现有 18 份原始 PDF

- **操作类型**：`init` / `archive`
- **架构改造要点（从数据库模板适配至计组体系）**：
  1. 以**唐朔飞《计算机组成原理》**为主线章节，并在 `AGENTS.md` 与 `wiki/index.md` 建立与王道 408 / 常见外部视频的跨体系章节映射表。
  2. 将原 `wiki/entities/` 改造为 `wiki/components/`（硬件部件、典型芯片、寄存器与指令集体系）。
  3. 新增 `wiki/chapters/`（按章节串联全机数据通路与学习主干）与 `wiki/algorithms/`（运算方法与硬件时序流程）。
  4. 强化 `wiki/exam_prep/`，内置 `formulas.md`、`problem_patterns/`（计算与硬件设计大题模板）、`mistake_book.md`、`predictions.md` 与 `quizzes/`。
  5. 扩展 `raw/` 增加 `raw/videos/`（含 `video_links.md`）以配合 `raw/transcripts/` 承接后续教学视频；在 `raw/lecture_slides/` 下按章节建立子目录。
  6. 针对本库实测发现的“雨课堂图片型 PDF + 个人批注”特点，在 `AGENTS.md` 固化了 `pymupdf` 批注提取 + 视觉页面读取双通道 SOP。
- **新建核心文件**：
  - `AGENTS.md`、`CLAUDE.md`
  - `wiki/index.md`、`wiki/log.md`
  - `wiki/_templates/`（7 套标准词条模板）
  - `wiki/exam_prep/formulas.md`、`wiki/exam_prep/mistake_book.md`、`wiki/exam_prep/predictions.md`
  - `raw/videos/video_links.md`
- **原始文件无损归档清单（18 份 PDF，原文件名保持不变）**：
  - `第一章.pdf` → `raw/lecture_slides/ch01_计算机系统概论/第一章.pdf`
  - `第四章.pdf`、`第四章2.pdf`、`第四章3.pdf`、`第四章4.pdf`、`第四章5.pdf` → `raw/lecture_slides/ch04_存储器/`
  - `第六章.pdf`、`第六章(2).pdf`、`第六章(3).pdf`、`第六章(4).pdf`、`第六章5.pdf`、`第六章6.pdf` → `raw/lecture_slides/ch06_计算机的运算方法/`
  - `第七章.pdf`、`第七章2.pdf`、`第七章3.pdf`、`第七章4.pdf` → `raw/lecture_slides/ch07_指令系统/`
  - `第一章测试题.pdf`、`期中考试.pdf` → `raw/past_papers/`
- **下一步建议**：按章或优先从 `期中考试.pdf` / `第 4 章 存储器` 开始首次入库，或投入新 PPT/教学视频至 `raw/inbox/`。
