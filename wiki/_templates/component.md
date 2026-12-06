---
id: comp-example
title: "硬件部件 / 典型芯片名称"
type: component
chapter: chXX
component_kind: chip          # chip | register | unit | bus | isa
tags: []
sources: []
exam_weight: medium           # low | medium | high | must-know
updated: 2026-12-05
---

# 硬件部件 / 典型芯片名称

## 1. 定位与核心作用
- 位于计算机哪一子系统，承担什么功能？

## 2. 内部结构与关键引脚 / 信号
| 信号 / 引脚 | 方向 | 有效电平 / 位宽 | 功能说明 |
| --- | --- | --- | --- |
| 示例：$\overline{\text{CS}}$ | 输入 | 低电平有效 | 片选信号 |

## 3. 硬件框图与工作过程
```mermaid
flowchart LR
  IN[输入信号] --> CORE[核心电路/阵列] --> OUT[输出信号]
```
- **读/写或执行过程**：分步说明各控制线如何配合。

## 4. 关键参数与典型考法
- 常见容量/引脚数计算、与其他芯片级联/译码连线方式。

## 5. 关联词条
- 所属章节：[第 X 章](../chapters/chXX-xxx.md)
- 相关对比：[xxx](../comparisons/xxx.md)
- 典型大题：[xxx](../exam_prep/problem_patterns/xxx.md)
