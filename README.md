# UGA MATH 3500 & 3510 Complete Typed Lecture Notes

**佐治亚大学 MATH 3500 & 3510（多元微积分与线性代数系列）完整 LaTeX 排版课堂笔记**

[English Overview](#english-overview) · [中文简介](#中文简介)

---

## English Overview

This repository provides complete, 1:1 LaTeX-typeset editions of the full-semester lecture notes—along with the complete `.tex` source code and the original handwritten scan—for **UGA MATH 3500: Multivariable Calculus and Linear Algebra (Fall 2014)** and **MATH 3510: Multivariable Mathematics II**, taught by **Prof. Theodore Shifrin** at the University of Georgia.

The notes are typeset from the handwritten lecture notes taken by **Bryce Crawford (Yale 2020)** based on Dr. Shifrin's [original YouTube lecture series](https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd) and his textbook *Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds*. Both editions include full PDF bookmarks, original handwritten page badges, and vector diagrams redrawn in TikZ. Together they cover all 484 pages (112 days) of the handwritten notes; the original handwritten scan is also included here for reference and comparison.

### Repository Files

| File | Description | Size |
| :--- | :--- | :--- |
| [`Math3500CompleteTypedNotes.pdf`](Math3500CompleteTypedNotes.pdf) | MATH 3500 typeset notes (Cover, Table of Contents, Days 1–56; 232 pages, orig. pp. 1–232, with PDF bookmarks) | ~8.63 MB |
| [`math3500_complete_typed_notes.tex`](math3500_complete_typed_notes.tex) | MATH 3500 LaTeX source (all TikZ figures and custom macros) | ~640 KB |
| [`Math3510CompleteTypedNotes.pdf`](Math3510CompleteTypedNotes.pdf) | MATH 3510 typeset notes (Cover, Table of Contents, Days 1–54; 252 pages, orig. pp. 233–484, with PDF bookmarks) | ~1.26 MB |
| [`math3510_complete_typed_notes.tex`](math3510_complete_typed_notes.tex) | MATH 3510 LaTeX source (all TikZ figures and custom macros) | ~575 KB |
| [`vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf`](vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf) | Original handwritten lecture notes by Bryce Crawford (scanned PDF; 484 pages, 112 Days; pp. 1–232 = MATH 3500, pp. 233–484 = MATH 3510) | ~13.5 MB |

**Typed totals**: 484 pages / ~9.89 MB (PDF) and ~1.19 MB (`.tex` source).

### MATH 3500 Coverage (Days 1–56)

- **Days 1–11 — Vectors & Introductory Linear Algebra**: Vectors, geometric proofs, dot product & projection, Cauchy–Schwarz & triangle inequality, subspaces, linear maps, transpose & inverse, determinants & cross product
- **Days 12–20 — Multivariable Functions, Topology & Continuity**: Parametric curves, graphs & level surfaces, vector fields, open/closed sets and sequences in $\mathbb{R}^n$, limits, and continuity
- **Days 21–29 — Multivariable Differentiation**: Partial & directional derivatives, differentiability, chain rule, gradient, Kepler's laws, arclength, and higher-order partial derivatives
- **Days 30–38 — Linear Systems & Fundamental Structure**: Row operations & echelon form, rank & consistency, nonsingularity & invertibility, elementary matrices, linear independence, basis, dimension, and the four fundamental subspaces
- **Days 39–52 — Implicit Function Theorem, Compactness & Optimization**: Intro to the Implicit Function Theorem & manifolds, compactness, norm of a linear map, proof of the Maximum Value Theorem, critical points & extrema (compact and non-compact cases), quadratic forms, proof of the Second Derivative Test, and Lagrange multipliers
- **Days 53–56 — Least Squares, Orthogonality & Fourier Series**: Inconsistent systems & normal equations, projections, Gram–Schmidt & Lagrange interpolation, and introduction to Fourier series

### MATH 3510 Coverage (Days 1–54)

- **Days 1–11 — Multiple Integrals**: Intro to integration, multiple & iterated integrals, Fubini's Theorem and its proof, polar coordinates, cylindrical and spherical coordinates, physical applications
- **Days 12–16 — Determinants & Change of Variables**: Determinants in $n$-dimensions, Cramer's Rule and a formula for $A^{-1}$, change of variables in multiple integrals and its proof
- **Days 17–23 — Contraction Mapping, Inverse/Implicit Function Theorems & Manifolds**: Contraction Mapping Principle, Newton's method, proofs of the Inverse and Implicit Function Theorems, examples of manifolds
- **Days 24–29 — Differential Forms**: Multilinear setup, differential forms, exterior derivative, pullback, change of variables theorem, line integrals
- **Days 30–45 — Vector Analysis & Topology**: Work, potential functions, Green's Theorem, surface integrals, Stokes' Theorem (applications, proof, connections), 4-dimensions, Gauss' Law, applications to topology
- **Days 46–54 — Eigenvalues & Spectral Theory**: Change of basis, eigenvalues and eigenvectors, applications to differential equations, Spectral Theorem, and the final lecture

### Original Course

- **YouTube lecture series (Prof. Theodore Shifrin)**: https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd
- **Textbook**: *Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds* (Theodore Shifrin)

### Building from Source

To compile either PDF yourself, run `pdflatex` twice (to resolve bookmarks and references) using a standard TeX Live installation:

```bash
pdflatex math3500_complete_typed_notes.tex
pdflatex math3500_complete_typed_notes.tex

pdflatex math3510_complete_typed_notes.tex
pdflatex math3510_complete_typed_notes.tex
```

Required packages: `geometry`, `amsmath`, `amssymb`, `mathtools`, `lmodern`, `microtype`, `xcolor`, `booktabs`, `tabularx`, `tikz`, `fancyhdr`, `hyperref`.

### Credits & Notice

- **Lecturer & Textbook Author**: Dr. Theodore Shifrin (University of Georgia)
- **Original Handwritten Notes**: Bryce Crawford (Yale 2020)
- Shared strictly for educational and non-commercial study purposes. All rights remain with the original authors; no commercial redistribution.

---

## 中文简介

本仓库收录了佐治亚大学（University of Georgia, UGA）**Theodore Shifrin 教授**主讲的 **MATH 3500（Multivariable Calculus and Linear Algebra，2014 年秋季学期）** 与 **MATH 3510（Multivariable Mathematics II）** 两门课程的完整 LaTeX 排版课堂笔记及对应源码，同时附上 **Bryce Crawford 的原始手写笔记扫描版**，便于对照查阅。

本套电子笔记基于 **Bryce Crawford（Yale 2020）** 根据 Shifrin 教授 [YouTube 原课程视频](https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd) 整理的原始手写笔记进行 **1:1 精确 LaTeX 重排**，保留了原笔记的页码标记、几何示意图（以 TikZ 重绘）以及完整的 PDF 章节书签，便于阅读、检索与二次编译。两门课程合计覆盖手写笔记全部 484 页（112 讲）；配套教材为 Shifrin 教授所著《*Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds*》。

### 仓库文件

| 文件名 | 内容说明 | 大小 |
| :--- | :--- | :--- |
| [`Math3500CompleteTypedNotes.pdf`](Math3500CompleteTypedNotes.pdf) | MATH 3500 完整排版笔记（封面、总目录及 Day 1–56；232 页，对应手写原版第 1–232 页，含 PDF 书签） | ~8.63 MB |
| [`math3500_complete_typed_notes.tex`](math3500_complete_typed_notes.tex) | MATH 3500 完整 LaTeX 源码（含全部 TikZ 绘图与自定义排版宏） | ~640 KB |
| [`Math3510CompleteTypedNotes.pdf`](Math3510CompleteTypedNotes.pdf) | MATH 3510 完整排版笔记（封面、总目录及 Day 1–54；252 页，对应手写原版第 233–484 页，含 PDF 书签） | ~1.26 MB |
| [`math3510_complete_typed_notes.tex`](math3510_complete_typed_notes.tex) | MATH 3510 完整 LaTeX 源码（含全部 TikZ 绘图与自定义排版宏） | ~575 KB |
| [`vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf`](vdoc.pub_lecture-notes-for-multivariable-mathematics-math-3500-3510.pdf) | Bryce Crawford 手写原版笔记扫描 PDF（484 页，共 112 讲；第 1–232 页为 MATH 3500，第 233–484 页为 MATH 3510） | ~13.5 MB |

**排版版合计**：484 页 / 约 9.89 MB（PDF），源码约 1.19 MB（`.tex`）。

### MATH 3500 课程内容概览（Days 1–56）

- **Days 1–11｜向量几何与线性代数基础**：向量、几何证明、点积与投影、Cauchy–Schwarz 与三角不等式、子空间、线性映射、转置与逆矩阵、行列式与叉积
- **Days 12–20｜多元函数、拓扑与极限连续**：非线性函数与参数曲线、图像与等值面、向量场、$\mathbb{R}^n$ 中的球与开集、序列与闭集、多元极限与连续性
- **Days 21–29｜多元微分学**：偏导数、方向导数、可微性、链式法则、梯度、开普勒定律、弧长与高阶偏导数
- **Days 30–38｜线性方程组与线性代数核心结构**：初等行变换与阶梯形、秩与相容性、非奇异性与可逆性、初等矩阵、线性无关与基、维数、四个基本子空间
- **Days 39–52｜隐函数定理、紧致性与多元极值**：隐函数定理与流形初探、紧致性与最大值定理及其证明、线性映射的范数、临界点与极值问题（含非紧情形）、二次型与配方法、二阶导数判别法及其证明、拉格朗日乘数法
- **Days 53–56｜最小二乘、正交化与傅里叶级数**：不相容线性系统与正规方程、投影与极值、Gram–Schmidt 正交化与拉格朗日插值、傅里叶级数导论

### MATH 3510 课程内容概览（Days 1–54）

- **Days 1–11｜多重积分**：积分引论、重积分与累次积分、Fubini 定理及其证明、极坐标、柱坐标与球坐标、物理应用
- **Days 12–16｜行列式与换元积分**：$n$ 阶行列式、Cramer 法则与 $A^{-1}$ 公式、重积分换元法及其证明
- **Days 17–23｜压缩映射、反函数/隐函数定理与流形**：压缩映射原理、Newton 法、反函数定理与隐函数定理及其证明、流形实例
- **Days 24–29｜微分形式**：多重线性代数框架、微分形式、外微分、拉回、换元定理、线积分
- **Days 30–45｜向量分析与拓扑**：功、势函数、Green 定理、曲面积分、Stokes 定理（应用、证明与联络）、四维情形、Gauss 定律、拓扑应用
- **Days 46–54｜特征值与谱理论**：基变换、特征值与特征向量、微分方程应用、谱定理与课程最后一讲

### 原课程与配套教材

- **YouTube 原课程播放列表（Theodore Shifrin 教授）**：https://www.youtube.com/watch?v=8hX0QePiWlw&list=PL5I-Eyk8l9FHdJUd9UujGcvumjCFPHbrd
- **配套教材**：*Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds*（Theodore Shifrin）

### 本地编译说明

如需自行修改并重新编译 `.tex` 源码，建议使用完整版 TeX Live，并分别运行 `pdflatex` 两次以生成完整书签与交叉引用：

```bash
pdflatex math3500_complete_typed_notes.tex
pdflatex math3500_complete_typed_notes.tex

pdflatex math3510_complete_typed_notes.tex
pdflatex math3510_complete_typed_notes.tex
```

主要依赖宏包：`geometry`、`amsmath`、`amssymb`、`mathtools`、`lmodern`、`microtype`、`xcolor`、`booktabs`、`tabularx`、`tikz`、`fancyhdr`、`hyperref`。

### 致谢与使用说明

- **课程主讲与教材作者**：Dr. Theodore Shifrin（University of Georgia）
- **原始手写笔记作者**：Bryce Crawford（Yale 2020）
- 本仓库资料仅供个人学习与非商业学术交流使用，版权归原作者所有；请勿用于商业分发。
