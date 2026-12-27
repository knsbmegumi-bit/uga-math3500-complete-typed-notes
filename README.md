# UGA MATH 3500 Complete Typed Lecture Notes

**佐治亚大学 MATH 3500（多元微积分与线性代数）完整 LaTeX 排版课堂笔记**

[English Overview](#english-overview) · [中文简介](#中文简介)

---

## English Overview

This repository provides a complete, 1:1 LaTeX-typeset edition of the full-semester lecture notes—along with the complete `.tex` source code and the original handwritten scan—for **UGA MATH 3500: Multivariable Calculus and Linear Algebra (Fall 2014)**, taught by **Prof. Theodore Shifrin** at the University of Georgia.

The notes are typeset from the handwritten lecture notes taken by **Bryce Crawford (Yale 2020)** based on Dr. Shifrin's [original YouTube lecture series](https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd) and his textbook *Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds*. This edition includes full PDF bookmarks, original handwritten page badges, and vector diagrams redrawn in TikZ. The original handwritten notes (covering both MATH 3500 and MATH 3510, 112 days) are also included here for reference and comparison.

### Repository Files

| File | Description | Size |
| :--- | :--- | :--- |
| [`Math3500CompleteTypedNotes.pdf`](Math3500CompleteTypedNotes.pdf) | Complete typeset lecture notes (Cover, Table of Contents, and Days 1–56; 232 pages with PDF bookmarks) | ~8.63 MB |
| [`math3500_complete_typed_notes.tex`](math3500_complete_typed_notes.tex) | Full LaTeX source code (including all TikZ figures and custom macros) | ~640 KB |
| [`vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf`](vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf) | Original handwritten lecture notes by Bryce Crawford (scanned PDF; 484 pages, 112 Days covering MATH 3500 & 3510; pp. 1–232 correspond to MATH 3500 Days 1–56) | ~13.5 MB |

### Course Coverage (Days 1–56)

- **Days 1–11 — Vectors & Introductory Linear Algebra**: Vectors, geometric proofs, dot product & projection, Cauchy–Schwarz & triangle inequality, subspaces, linear maps, transpose & inverse, determinants & cross product
- **Days 12–20 — Multivariable Functions, Topology & Continuity**: Parametric curves, graphs & level surfaces, vector fields, open/closed sets and sequences in $\mathbb{R}^n$, limits, and continuity
- **Days 21–29 — Multivariable Differentiation**: Partial & directional derivatives, differentiability, chain rule, gradient, Kepler's laws, arclength, and higher-order partial derivatives
- **Days 30–38 — Linear Systems & Fundamental Structure**: Row operations & echelon form, rank & consistency, nonsingularity & invertibility, elementary matrices, linear independence, basis, dimension, and the four fundamental subspaces
- **Days 39–52 — Implicit Function Theorem, Compactness & Optimization**: Intro to the Implicit Function Theorem & manifolds, compactness, norm of a linear map, proof of the Maximum Value Theorem, critical points & extrema (compact and non-compact cases), quadratic forms, proof of the Second Derivative Test, and Lagrange multipliers
- **Days 53–56 — Least Squares, Orthogonality & Fourier Series**: Inconsistent systems & normal equations, projections, Gram–Schmidt & Lagrange interpolation, and introduction to Fourier series

### Original Course

- **YouTube lecture series (Prof. Theodore Shifrin)**: https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd
- **Textbook**: *Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds* (Theodore Shifrin)

### Building from Source

To compile the PDF yourself from `math3500_complete_typed_notes.tex`, run `pdflatex` twice (to resolve bookmarks and references) using a standard TeX Live installation:

```bash
pdflatex math3500_complete_typed_notes.tex
pdflatex math3500_complete_typed_notes.tex
```

Required packages: `geometry`, `amsmath`, `amssymb`, `mathtools`, `lmodern`, `microtype`, `xcolor`, `booktabs`, `tabularx`, `tikz`, `fancyhdr`, `hyperref`.

### Credits & Notice

- **Lecturer & Textbook Author**: Dr. Theodore Shifrin (University of Georgia)
- **Original Handwritten Notes**: Bryce Crawford (Yale 2020)
- Shared strictly for educational and non-commercial study purposes. All rights remain with the original authors; no commercial redistribution.

---

## 中文简介

本仓库收录了佐治亚大学（University of Georgia, UGA）**Theodore Shifrin 教授**主讲的 **MATH 3500（Multivariable Calculus and Linear Algebra，2014 年秋季学期）** 全学期完整 LaTeX 排版课堂笔记及对应源码，同时附上 **Bryce Crawford 的原始手写笔记扫描版**，便于对照查阅。

本套电子笔记基于 **Bryce Crawford（Yale 2020）** 根据 Shifrin 教授 [YouTube 原课程视频](https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd) 整理的原始手写笔记进行 **1:1 精确 LaTeX 重排**，保留了原笔记的页码标记、几何示意图（以 TikZ 重绘）以及完整的 PDF 章节书签，便于阅读、检索与二次编译。配套教材为 Shifrin 教授所著《*Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds*》。

### 仓库文件

| 文件名 | 内容说明 | 大小 |
| :--- | :--- | :--- |
| [`Math3500CompleteTypedNotes.pdf`](Math3500CompleteTypedNotes.pdf) | 全学期完整排版笔记（封面、总目录及 Day 1–56，共 232 页，含 PDF 书签） | ~8.63 MB |
| [`math3500_complete_typed_notes.tex`](math3500_complete_typed_notes.tex) | 完整 LaTeX 源码（含全部 TikZ 绘图与自定义排版宏） | ~640 KB |
| [`vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf`](vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf) | Bryce Crawford 手写原版笔记扫描 PDF（484 页，共 112 讲，覆盖 MATH 3500 与 MATH 3510；其中第 1–232 页对应 MATH 3500 的 Day 1–56） | ~13.5 MB |

### 课程内容概览（Days 1–56）

- **Days 1–11｜向量几何与线性代数基础**：向量、几何证明、点积与投影、Cauchy–Schwarz 与三角不等式、子空间、线性映射、转置与逆矩阵、行列式与叉积
- **Days 12–20｜多元函数、拓扑与极限连续**：非线性函数与参数曲线、图像与等值面、向量场、$\mathbb{R}^n$ 中的球与开集、序列与闭集、多元极限与连续性
- **Days 21–29｜多元微分学**：偏导数、方向导数、可微性、链式法则、梯度、开普勒定律、弧长与高阶偏导数
- **Days 30–38｜线性方程组与线性代数核心结构**：初等行变换与阶梯形、秩与相容性、非奇异性与可逆性、初等矩阵、线性无关与基、维数、四个基本子空间
- **Days 39–52｜隐函数定理、紧致性与多元极值**：隐函数定理与流形初探、紧致性与最大值定理及其证明、线性映射的范数、临界点与极值问题（含非紧情形）、二次型与配方法、二阶导数判别法及其证明、拉格朗日乘数法
- **Days 53–56｜最小二乘、正交化与傅里叶级数**：不相容线性系统与正规方程、投影与极值、Gram–Schmidt 正交化与拉格朗日插值、傅里叶级数导论

### 原课程与配套教材

- **YouTube 原课程播放列表（Theodore Shifrin 教授）**：https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd
- **配套教材**：*Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds*（Theodore Shifrin）

### 本地编译说明

如需自行修改并重新编译 `.tex` 源码，建议使用完整版 TeX Live，并运行 `pdflatex` 两次以生成完整书签与交叉引用：

```bash
pdflatex math3500_complete_typed_notes.tex
pdflatex math3500_complete_typed_notes.tex
```

主要依赖宏包：`geometry`、`amsmath`、`amssymb`、`mathtools`、`lmodern`、`microtype`、`xcolor`、`booktabs`、`tabularx`、`tikz`、`fancyhdr`、`hyperref`。

### 致谢与使用说明

- **课程主讲与教材作者**：Dr. Theodore Shifrin（University of Georgia）
- **原始手写笔记作者**：Bryce Crawford（Yale 2020）
- 本仓库资料仅供个人学习与非商业学术交流使用，版权归原作者所有；请勿用于商业分发。
