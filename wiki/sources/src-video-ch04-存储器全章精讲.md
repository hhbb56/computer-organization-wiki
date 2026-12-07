---
id: src-video-ch04
title: "视频摘要：第4章 · 存储器全章精讲（含13道例题与全章补缺）"
type: source
source_kind: video
chapter: ch04
raw_path: "raw/videos/d9ca6eeac3bd37aab19155a3df8eda62.mp4"
transcript_path: "raw/transcripts/video_d9ca6eea.md"
pages_or_duration: "15:00"
status: digested
updated: 2026-12-06
---

# 视频摘要：第 4 章 · 存储器全章精讲

- **原始视频**：`raw/videos/d9ca6eeac3bd37aab19155a3df8eda62.mp4`（时长 `15:00`）
- **带时间戳讲稿**：`raw/transcripts/video_d9ca6eea.md`
- **对应主线章节**：[第 4 章：存储器](../chapters/ch04-存储器.md)
- **来源口径**：配套课堂课件的全章动画复习串讲（直接对接唐朔飞第 4 章体系与王道 408 第 3 章）

## 1. 全片主线与重点补缺贡献
- **复习路线**：`认层次 → 数地址 → 画时序 → 算访问`
- **核心补缺价值**：完整补齐此前课堂 PDF 缺失的 4 大板块——**多体低位交叉与双端口存储器（`[06:09]`）、海明校验码（`[06:57]`）、Cache 写策略与 FIFO/LRU 替换算法（`[08:28]`–`[11:44]`）、页式/段式虚存与 TLB 快表（`[11:45]`–`[13:25]`）、磁盘/FM/MFM/SSD/RAID（`[13:26]`–`[14:56]`）**。

## 2. 关键时间戳大纲与例题索引
- `[00:35]` 存储层次与 4 类访问方式（随机/直接/顺序/相联）+ Flash 非易失辨析
- `[01:46]` 例 1：$64\text{K}\times 8$ 位不复用 SRAM 信号脚 $= 16+8+1+1 = \mathbf{26}$ 根；`[02:12]` 例 2：$64\text{位}/100\text{ns} = \mathbf{80\text{ MB/s}}$
- `[02:23]`–`[04:41]` Intel 2114、DRAM 128 行刷新（例 3：集中 `64 μs / 3.2%`，均匀 `15.625 μs/行`）、ROM 与 NAND Flash
- `[04:57]` 例 4：$1\text{K}\times 4 \to 4\text{K}\times 8$（8 片）；`[05:30]` 例 5：20 位地址 `F0000H–FFFFFH` 接 8 片 $8\text{KiB}\times 8$ EPROM（$A_{12}\sim A_0$ 片内，$A_{15}\sim A_{13}$ 译码，$A_{19}\sim A_{16}=1111$ 使能）
- `[06:41]` 例 6：4 体低位交叉（$T=1\mu\text{s},\ \tau=0.25\mu\text{s}$）连续读 4 字 $= \mathbf{1.75\ \mu\text{s}}$（注：视频将 Bank 直译为“银行”，词条已规范为“存储体”）
- `[07:12]` 例 7：7 位海明偶校验，综合症 `C4C2C1 = 101₂ = 5` 定位翻转第 5 位
- `[07:55]` 例 8：Cache 命中 1900 / 缺 100（95%），40 ns / 200 ns 两种口径对比（**48 ns vs 50 ns**）
- `[09:44]` 例 9：直接映射 4096 块 / 64 行 / 4 字每块（6|6|2），块 129 → 第 1 行、标记 2
- `[10:11]` 例 10：32 位字节地址 `12345678H` 的 4 路组相联拆分（18|10|4）→ 标记 `48D1H`、组号 `359 (167H)`、偏移 `8`
- `[11:14]` 例 11：3 行全相联 `1,2,3,4,2,5` 中 FIFO（汰 `2`）vs LRU（汰 `3`）分叉
- `[12:01]` 例 12：1 KiB 页式虚存 `2A5FH`（页 `AH`→框 `54H`）→ 物理地址 `1525FH`；`[12:46]` TLB 与三层未命中辨析
- `[13:41]` 例 13：`6000 rpm`、32 扇区×1 KiB/道、寻道 5 ms 读整道 $= 5+5+10 = \mathbf{20\text{ ms}}$；FM/MFM 自同步、SSD 与 RAID 0/1/5

## 3. 已同步写入 / 增量更新的知识库词条
- 新建：[双端口与多体低位交叉存储器](../concepts/双端口与多体低位交叉存储器.md)、[海明校验码编码与单错纠正](../algorithms/海明校验码编码与单错纠正.md)、[Cache 写策略与替换算法对比](../comparisons/cache-写策略与替换算法对比.md)、[虚拟存储器与 TLB 快表](../concepts/虚拟存储器与tlb快表.md)、[辅助存储器：磁盘、SSD 与 RAID](../concepts/辅助存储器-磁盘ssd与raid.md)
- 增量更新：[第 4 章：存储器](../chapters/ch04-存储器.md)、[Cache 工作原理与地址映射](../concepts/cache-工作原理与地址映射.md)、[主存字位扩展与 74138 片选译码](../exam_prep/problem_patterns/主存字位扩展与74138片选译码.md)、[Cache 地址格式与性能计算](../exam_prep/problem_patterns/cache-地址格式与性能计算.md)、[公式速查表](../exam_prep/formulas.md)
