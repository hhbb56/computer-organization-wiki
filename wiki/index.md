# 计算机组成原理知识库 · 全局导航地图（Index）

> **课程主线**：《计算机组成原理》（唐朔飞体系 · 课堂课件为主，持续融合教学视频与其他 PPT）  
> **规则手册**：[AGENTS.md](../AGENTS.md) | **操作日志**：[log.md](log.md)

---

## 1. 全书章节进度与跨体系映射

| 主线章节（唐朔飞） | 章节主干页 | 对应王道 408 | 现有原始资料 | 入库状态 |
| --- | --- | --- | --- | --- |
| **第 1 章** 计算机系统概论 | [第 1 章：计算机系统概论](chapters/ch01-计算机系统概论.md) | 第 1 章 概述 | 课件 1 份（31 页）+ 测验 1 份（6 页） | 🟢 **现有资料已全部入库** |
| **第 2 章** 计算机的发展及应用 | 并入 `ch01` / 按需 | 第 1 章（部分） | — | ⚪ 暂无资料 |
| **第 3 章** 系统总线 | 待生成 (`ch03`) | 第 6 章 总线 | — | ⚪ 暂无资料 |
| **第 4 章** 存储器 | [第 4 章：存储器](chapters/ch04-存储器.md) | 第 3 章 存储系统 | 课件 5 份（40 页）+ 期中全卷（2 页） | 🟢 **现有资料已全部入库**（缺海明码/交叉/辅存） |
| **第 5 章** 输入输出系统 | 待生成 (`ch05`) | 第 7 章 I/O 系统 | — | ⚪ 暂无资料 |
| **第 6 章** 计算机的运算方法 | [第 6 章：计算机的运算方法](chapters/ch06-计算机的运算方法.md) | 第 2 章 数据表示与运算 | 课件 6 份（77 页） | 🟢 **现有资料已全部入库**（缺浮点乘除/6.5 ALU） |
| **第 7 章** 指令系统 | [第 7 章：指令系统](chapters/ch07-指令系统.md) | 第 4 章 指令系统 | 课件 4 份（37 页） | 🟢 **现有资料已全部入库** |
| **第 8 章** CPU 的结构和功能 | 待生成 (`ch08`) | 第 5 章 CPU（前半） | — | ⚪ 暂无资料 |
| **第 9-10 章** 控制单元的功能与设计 | 待生成 (`ch09-10`) | 第 5 章 CPU（后半） | — | ⚪ 暂无资料 |

---

## 2. 原始资料台账（`raw/` Inventory — 18 / 18 份已全部入库 ✅）

### 2.1 课堂课件（`raw/lecture_slides/`，16 份 · 185 页）

| 章节 | 文件路径 | 页数 | 特点备注 | 状态 | 对应摘要页 |
| --- | --- | --- | --- | --- | --- |
| 第 1 章 | `raw/lecture_slides/ch01_计算机系统概论/第一章.pdf` | 31 页 | 1.1~1.3 全章概论 | ✅ 已入库 | [src-ch01-slide01](sources/src-ch01-slide01-计算机系统概论.md) |
| 第 4 章 | `raw/lecture_slides/ch04_存储器/第四章.pdf` | 11 页 | 4.1 概述 + 4.2.1/4.2.2 基础 | ✅ 已入库 | [src-ch04-slide01](sources/src-ch04-slide01-概述与主存基础.md) |
| 第 4 章 | `raw/lecture_slides/ch04_存储器/第四章2.pdf` | 9 页 | **含个人批注 2 处（已核验融入）** | ✅ 已入库 | [src-ch04-slide02](sources/src-ch04-slide02-译码方式与RAM基础.md) |
| 第 4 章 | `raw/lecture_slides/ch04_存储器/第四章5.pdf` | 9 页 | 逻辑上紧接课件 2（1103/4116/刷新/对比） | ✅ 已入库 | [src-ch04-slide05](sources/src-ch04-slide05-DRAM芯片时序与刷新.md) |
| 第 4 章 | `raw/lecture_slides/ch04_存储器/第四章3.pdf` | 5 页 | ROM/Flash + 位扩展与 CPU 连接引入 | ✅ 已入库 | [src-ch04-slide03](sources/src-ch04-slide03-ROM与主存扩展引入.md) |
| 第 4 章 | `raw/lecture_slides/ch04_存储器/第四章4.pdf` | 6 页 | 4.3 Cache 局部性/编址/命中率/效率 | ✅ 已入库 | [src-ch04-slide04](sources/src-ch04-slide04-Cache原理与命中率.md) |
| 第 6 章 | `raw/lecture_slides/ch06_计算机的运算方法/第六章.pdf` | 16 页 | 6.1 无符号数、原/补/反/移码全节 | ✅ 已入库 | [src-ch06-slide01](sources/src-ch06-slide01-无符号数与机器码制.md) |
| 第 6 章 | `raw/lecture_slides/ch06_计算机的运算方法/第六章(2).pdf` | 11 页 | 6.2 定点 + 6.3 移位（2018统考）与补码加减 | ✅ 已入库 | [src-ch06-slide02](sources/src-ch06-slide02-定点表示移位与补码加减.md) |
| 第 6 章 | `raw/lecture_slides/ch06_计算机的运算方法/第六章(3).pdf` | 12 页 | 补码溢出（2025统考）+ 原码一位乘 | ✅ 已入库 | [src-ch06-slide03](sources/src-ch06-slide03-溢出判断与原码一位乘.md) |
| 第 6 章 | `raw/lecture_slides/ch06_计算机的运算方法/第六章(4).pdf` | 13 页 | 山大考研题 + 原码两位乘 + Booth 乘 | ✅ 已入库 | [src-ch06-slide04](sources/src-ch06-slide04-原码两位乘与补码Booth乘.md) |
| 第 6 章 | `raw/lecture_slides/ch06_计算机的运算方法/第六章5.pdf` | 10 页 | Booth 练习 + 原码恢复/加减交替除 | ✅ 已入库 | [src-ch06-slide05](sources/src-ch06-slide05-原码恢复与加减交替除.md) |
| 第 6 章 | `raw/lecture_slides/ch06_计算机的运算方法/第六章6.pdf` | 15 页 | 6.2 浮点/IEEE 754 + 6.4 浮点加减（含4处勘误） | ✅ 已入库 | [src-ch06-slide06](sources/src-ch06-slide06-浮点表示IEEE754与浮点加减.md) |
| 第 7 章 | `raw/lecture_slides/ch07_指令系统/第七章.pdf` | 14 页 | 7.1 机器指令/扩展操作码（2022统考）+ 7.2 操作数与操作类型 | ✅ 已入库 | [src-ch07-slide01](sources/src-ch07-slide01-机器指令与操作数操作类型.md) |
| 第 7 章 | `raw/lecture_slides/ch07_指令系统/第七章2.pdf` | 12 页 | 7.3 指令寻址与 10 种数据寻址（例 7.2） | ✅ 已入库 | [src-ch07-slide02](sources/src-ch07-slide02-寻址方式.md) |
| 第 7 章 | `raw/lecture_slides/ch07_指令系统/第七章3.pdf` | 9 页 | 堆栈寻址（例 7.3）+ 7.4 指令格式设计（例 7.4~7.7） | ✅ 已入库 | [src-ch07-slide03](sources/src-ch07-slide03-堆栈寻址与指令格式举例.md) |
| 第 7 章 | `raw/lecture_slides/ch07_指令系统/第七章4.pdf` | 2 页 | 7.5 RISC 技术与 RISC/CISC 对比 | ✅ 已入库 | [src-ch07-slide04](sources/src-ch07-slide04-RISC技术.md) |

### 2.2 试卷与测试题（`raw/past_papers/`，2 份 · 8 页）

| 章节 / 范围 | 文件路径 | 页数 | 特点备注 | 状态 | 对应摘要页 |
| --- | --- | --- | --- | --- | --- |
| 第 1 章 | `raw/past_papers/第一章测试题.pdf` | 6 页 | 12 道客观题全解（实得 17/17 满分 ✅） | ✅ 已入库 | [src-exam-ch01](sources/src-exam-ch01-第一章测试题.md) |
| 第 4 章（全卷） | `raw/past_papers/期中考试.pdf` | 2 页 | 4 道 10 分主观大题全解析已沉淀 | ✅ 已入库 | [src-exam-2026-midterm](sources/src-exam-2026-期中考试.md) |

### 2.3 教学视频、讲稿与教材
- 视频外链登记表：`raw/videos/video_links.md`（本地私有目录，待补充）
- 教材与参考书：`raw/textbooks/`（本地私有目录，待补充）

---

## 3. 知识库词条总览（按知识维度，共 62 篇成品词条）

### 3.1 章节主干（`wiki/chapters/`，4 篇）
- [第 1 章：计算机系统概论](chapters/ch01-计算机系统概论.md)
- [第 4 章：存储器](chapters/ch04-存储器.md)
- [第 6 章：计算机的运算方法](chapters/ch06-计算机的运算方法.md)
- [第 7 章：指令系统](chapters/ch07-指令系统.md)

### 3.2 核心概念百科（`wiki/concepts/`，15 篇）
- `[ch01]` [计算机系统层次结构与软硬件](concepts/计算机系统层次结构与软硬件.md)
- `[ch01]` [冯·诺依曼体系与计算机工作过程](concepts/冯诺依曼体系与计算机工作过程.md)
- `[ch01]` [计算机主要技术指标与性能评估](concepts/计算机主要技术指标与性能评估.md)
- `[ch04]` [存储器分类、层次结构与主存基础](concepts/存储器分类与层次结构.md)
- `[ch04]` [半导体存储芯片基本结构与译码方式（线选法 vs 重合法）](concepts/半导体芯片译码方式-线选法与重合法.md)
- `[ch04]` [只读存储器（ROM）与闪速存储器（Flash）](concepts/只读存储器-rom与flash.md)
- `[ch04]` [高速缓冲存储器（Cache）工作原理与地址映射](concepts/cache-工作原理与地址映射.md)
- `[ch06]` [机器数编码：原码、反码、补码与移码](concepts/机器数编码-原码反码补码移码.md)
- `[ch06]` [定点表示、浮点表示与 IEEE 754 标准](concepts/定点表示与浮点表示-ieee754.md)
- `[ch06]` [算术移位与逻辑移位](concepts/算术移位与逻辑移位.md)
- `[ch07]` [指令格式、地址码结构与指令字长](concepts/指令格式与地址码结构.md)
- `[ch07]` [扩展操作码技术](concepts/扩展操作码技术.md)
- `[ch07]` [操作数类型、数据存放与操作类型](concepts/操作数类型数据存放与操作类型.md)
- `[ch07]` [指令寻址与数据寻址方式](concepts/指令寻址与数据寻址方式.md)
- `[ch07]` [RISC 技术与核心设计思想](concepts/risc技术与特点.md)

### 3.3 硬件部件与典型芯片（`wiki/components/`，4 篇）
- `[ch01]` [主机核心部件与基础寄存器（MAR/MDR/PC/IR/ACC/MQ/X）](components/主机核心部件与基础寄存器.md)
- `[ch04]` [SRAM 基本电路与 Intel 2114 芯片](components/sram与intel-2114芯片.md)
- `[ch04]` [DRAM 基本单元与典型芯片（Intel 1103 / 4116）](components/dram与intel-1103-4116芯片.md)
- `[ch04]` [74138 译码器（3-8 线片选译码核心芯片）](components/74138-译码器.md)

### 3.4 运算方法与硬件流程（`wiki/algorithms/`，6 篇）
- `[ch04]` [DRAM 刷新机制与读写时序](algorithms/dram-刷新机制与时序.md)
- `[ch06]` [补码加减运算与溢出判断](algorithms/补码加减运算与溢出判断.md)
- `[ch06]` [定点原码一位乘与原码两位乘](algorithms/定点原码一位乘与两位乘.md)
- `[ch06]` [补码一位乘（校正法与 Booth 算法）](algorithms/补码一位乘-booth算法.md)
- `[ch06]` [定点原码除法（恢复余数法与加减交替法）](algorithms/定点原码除法-恢复余数与加减交替法.md)
- `[ch06]` [浮点数加减运算与规格化](algorithms/浮点数加减四步运算与规格化.md)

### 3.5 高频对比分析（`wiki/comparisons/`，9 篇）
- `[ch01]` [计算机体系结构 vs 计算机组成](comparisons/计算机体系结构-vs-计算机组成.md)
- `[ch01]` [系统软件 vs 应用软件](comparisons/系统软件-vs-应用软件.md)
- `[ch04]` [SRAM vs DRAM 全面对比分析](comparisons/sram-vs-dram.md)
- `[ch04]` [DRAM 三种刷新方式对比（集中 vs 分散 vs 异步）](comparisons/dram-三种刷新方式对比.md)
- `[ch04]` [大端模式（Big-Endian）vs 小端模式（Little-Endian）](comparisons/大端模式-vs-小端模式.md)
- `[ch06]` [原码 vs 反码 vs 补码 vs 移码 全面对比](comparisons/原码-反码-补码-移码对比.md)
- `[ch06]` [定点表示 vs 浮点表示 对比分析](comparisons/定点表示-vs-浮点表示.md)
- `[ch07]` [RISC vs CISC 全面对比分析](comparisons/risc-vs-cisc.md)
- `[ch07]` [常见数据寻址方式全面对比（含基址 vs 变址专题）](comparisons/常见数据寻址方式对比.md)

### 3.6 单篇资料摘要（`wiki/sources/`，18 篇）
- `[ch01]` [第1章课件摘要](sources/src-ch01-slide01-计算机系统概论.md) | [第1章测试题全解](sources/src-exam-ch01-第一章测试题.md)
- `[ch04]` [课件1](sources/src-ch04-slide01-概述与主存基础.md) | [课件2(含批注)](sources/src-ch04-slide02-译码方式与RAM基础.md) | [课件5(DRAM)](sources/src-ch04-slide05-DRAM芯片时序与刷新.md) | [课件3(ROM)](sources/src-ch04-slide03-ROM与主存扩展引入.md) | [课件4(Cache)](sources/src-ch04-slide04-Cache原理与命中率.md) | [期中考试全解](sources/src-exam-2026-期中考试.md)
- `[ch06]` [课件1(编码)](sources/src-ch06-slide01-无符号数与机器码制.md) | [课件2(移位/加减)](sources/src-ch06-slide02-定点表示移位与补码加减.md) | [课件3(溢出/原码乘)](sources/src-ch06-slide03-溢出判断与原码一位乘.md) | [课件4(两位乘/Booth)](sources/src-ch06-slide04-原码两位乘与补码Booth乘.md) | [课件5(原码除)](sources/src-ch06-slide05-原码恢复与加减交替除.md) | [课件6(浮点/IEEE754)](sources/src-ch06-slide06-浮点表示IEEE754与浮点加减.md)
- `[ch07]` [课件1(指令/操作数)](sources/src-ch07-slide01-机器指令与操作数操作类型.md) | [课件2(寻址)](sources/src-ch07-slide02-寻址方式.md) | [课件3(堆栈/格式设计)](sources/src-ch07-slide03-堆栈寻址与指令格式举例.md) | [课件4(RISC)](sources/src-ch07-slide04-RISC技术.md)

---

## 4. 专属备考区（`wiki/exam_prep/`）

- [全书公式与单位速查表](exam_prep/formulas.md)（第 1、4、6、7 章已全部补全）
- [错题本](exam_prep/mistake_book.md)（注：第 1 章测试题 17/17 满分无错题；待录入期中批改结果或后续刷题错题）
- [高频考点与押题预测](exam_prep/predictions.md)（第 1、4、6、7 章热度已全部评估）
- **典型大题模板库（`wiki/exam_prep/problem_patterns/`，6 篇）**：
  - `[ch04]` [主存字位扩展、74138 译码连线与片选故障排查](exam_prep/problem_patterns/主存字位扩展与74138片选译码.md)
  - `[ch04]` [Cache 地址格式拆分与性能计算](exam_prep/problem_patterns/cache-地址格式与性能计算.md)
  - `[ch06]` [补码溢出判断与定点乘除法手算](exam_prep/problem_patterns/补码溢出与定点乘除手算模板.md)
  - `[ch06]` [浮点编码转换、规格化与加减运算](exam_prep/problem_patterns/浮点规格化与加减运算大题模板.md)
  - `[ch07]` [扩展操作码计算与指令格式综合设计](exam_prep/problem_patterns/扩展操作码与指令格式设计.md)
  - `[ch07]` [寻址方式有效地址 EA、相对转移与堆栈追踪计算](exam_prep/problem_patterns/寻址方式有效地址与相对堆栈计算.md)
- **章节自测题库**：`wiki/exam_prep/quizzes/` *(按需生成后登记)*

## 5. 导出成品区（`outputs/`）

- 思维导图：`outputs/mindmaps/`
- 考前速记卡片：`outputs/cheatsheets/`
- 复习讲义/PPT：`outputs/slides/`
- Anki 闪卡：`outputs/anki/`
