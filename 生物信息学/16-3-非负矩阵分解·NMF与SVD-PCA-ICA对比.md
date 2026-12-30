# 16-3 非负矩阵分解（NMF）、PCA/ICA/NMF 对比与 SVD 作业全解

> 系列：[[16-1-奇异值分解·定义、定理与计算]] · [[16-2-Frobenius范数、最优近似与外积展开]] · [[06-1-机器学习概念·PCA·聚类与降维]] · [[15-2026课程作业参考答案全解（全8次）]]

SVD 和 PCA 允许分解因子出现负数——正负抵消虽然数学上最优，却常常破坏数据的物理与生物学可解释性（例如「基因表达量为负」「像素亮度为负」）。**非负矩阵分解**（NMF）强加了非负约束，让数据被表达成若干「非负局部部件」的叠加。

---

## 51.1 NMF 的基本思想与数学形式

- 经典文献：Lee, D. D. & Seung, H. S. *Learning the parts of objects by non-negative matrix factorization*. **Nature**, 401, 788–791 (1999).
- 适用数据：元素全为非负的数据矩阵（基因表达量、图像像素、文本词频 TF-IDF、突变特征频数等）。

给定非负矩阵 $V \in \mathbb{R}_{\ge 0}^{m \times n}$（$m$ 个特征、$n$ 个样本），寻找两个低秩非负矩阵 $W \in \mathbb{R}_{\ge 0}^{m \times r}$ 与 $H \in \mathbb{R}_{\ge 0}^{r \times n}$，使得

$$
V_{m\times n} \approx W_{m\times r} \times H_{r\times n}
$$

其中秩 $r \ll \min(m, n)$，通常满足压缩条件 $(n + m)\, r < n m$。

| 矩阵 | 尺寸 | 别名与含义 |
|---|---|---|
| $V$ | $m \times n$ | 原始数据矩阵（$\mathbb{R}^m$ 空间中的 $n$ 个样本按列排列） |
| $W$ | $m \times r$ | **基矩阵**（字典 / 模式 / 主题 / 宏基因 metagene）：$r$ 个 $m$ 维基向量按列排列 |
| $H$ | $r \times n$ | **系数矩阵**（回归因子 / 活化系数 / 权重）：每一列是对应样本在 $W$ 的 $r$ 个基下的非负线性组合系数 |

### 几何理解

把 $V$ 的每一列看作 $\mathbb{R}^m$ 中的一个点，$W$ 的 $r$ 列是 $r$ 个非负基向量（张成一个**非负锥**）。NMF 要求每个数据点都能近似表示为这 $r$ 个基向量的**非负加权和**（只做加法、不做减法，即 *parts-based representation*）。

> **反例警示（课件第 59 页）** 课件右上图用含负值的 $V = \begin{bmatrix} 1 & 0 & -1 & 0 \\ 0 & 1 & 0 & -1 \end{bmatrix}$ 做演示，说明若矩阵本身含负数，则不属于非负矩阵分解的适用对象（该页图中的矩阵 $W$ 还另有一个正负号印刷错误，见文末订正）。

---

## 51.2 优化目标与乘法更新算法

### 常用代价函数（欧氏距离 / Frobenius 范数平方）

$$
\min_{W \ge 0,\ H \ge 0} \|V - WH\|_F^2 = \sum_{i,j} \left(V_{ij} - (WH)_{ij}\right)^2
$$

（注意：该优化问题对 $(W, H)$ 整体**非凸**，但固定其中一个时对另一个是凸的，因此一般收敛到**局部最优解**，结果依赖随机初始化。）

### 乘法更新规则（Lee & Seung, 2001，欧氏距离版）

$$
H_{ij}^{k+1} = H_{ij}^{k}\, \frac{\left((W^k)^T V\right)_{ij}}{\left((W^k)^T W^k H^k\right)_{ij}}, \qquad
W_{ij}^{k+1} = W_{ij}^{k}\, \frac{\left(V (H^k)^T\right)_{ij}}{\left(W^k H^k (H^k)^T\right)_{ij}}
$$

**算法流程**：
1. 输入非负矩阵 $V$、目标秩 $r$、最大迭代次数与误差阈值。
2. 随机初始化非负矩阵 $W, H$（元素均为正数，避免卡在 $0$）。
3. 按上述公式交替更新 $H$ 与 $W$（乘法形式天然保持非负性）。
4. 达到最大迭代次数或重构误差小于阈值时停止，输出 $W, H$。

> **补充（KL 散度版）** 课件第 60 页右上角所附的 *Nature* 1999 原文 Figure 2，给出的是另一套代价函数——**广义 KL 散度**（Poisson 似然，等价于忽略常数的 $\sum_{i\mu} [V_{i\mu}\ln\frac{V_{i\mu}}{(WH)_{i\mu}} - V_{i\mu} + (WH)_{i\mu}]$）对应的更新公式：
> $$W_{ia} \leftarrow W_{ia}\sum_\mu \frac{V_{i\mu}}{(WH)_{i\mu}} H_{a\mu},\quad W_{ia} \leftarrow \frac{W_{ia}}{\sum_j W_{ja}},\qquad H_{a\mu} \leftarrow H_{a\mu}\sum_i W_{ia}\frac{V_{i\mu}}{(WH)_{i\mu}}$$
> 两者都保证目标函数单调不增且元素非负，但**左侧大字公式是 Frobenius 范数版，右上截图是 KL 散度版**，切勿混写。

### Python 实现（`scikit-learn`）

```python
import numpy as np
from sklearn.decomposition import NMF

X = np.array([[1, 1], [2, 1], [3, 1.2], [4, 1], [5, 0.8], [6, 1]])
model = NMF(n_components=2, init='random', random_state=0)
W = model.fit_transform(X)   # 基/样本载荷矩阵
H = model.components_        # 系数/特征成分矩阵
print("W =\n", W)
print("H =\n", H)
print("重构误差 ||X - WH||_F =", model.reconstruction_err_)
```

> **维度提醒** `sklearn` 的 `NMF` 约定输入矩阵 $X$ 为 `n_samples × n_features`，故 `W = fit_transform(X)` 是样本×成分、`H = components_` 是成分×特征；与课件 $V$ 为 `特征 × 样本` 互为转置，使用时看清行列语义。

---

## 51.3 PCA、ICA、NMF 与 SVD 的对比

三者（以及 SVD）都是矩阵分解 $V \approx WH$ 的不同约束变体：

| 方法 | 核心假设 / 约束 | 几何 / 统计目标 | 因子可否为负 | 典型生物信息 / 信号应用 |
|---|---|---|---|---|
| **SVD** | $U, V$ 正交 | Frobenius / 谱范数最优低秩近似 | 可以 | 数据压缩、去噪、推荐系统、蛋白结构叠合（Kabsch） |
| **PCA** | 中心化后特征间相关性强；主成分正交 | **去相关 + 最大化投影方差**（方差即信息） | 可以 | 表达谱降维、质控与批次效应排查、可视化（常直接由 SVD 实现） |
| **ICA** | 信号源**统计独立且非高斯分布** | 把混合信号分解为统计独立的源信号 | 可以 | 生物信号分析（如 EEG/脑电去伪迹）、多组学独立通路提取 |
| **NMF** | 原始数据与分解因子**均非负** | 只允许「相加」的局部部件表达（强可解释性） | **不可为负** | 肿瘤亚型分型（Brunet et al., *PNAS* 2004）、体细胞突变特征（COSMIC Mutational Signatures）、单细胞主题/基因程序发现 |

---

## 51.4 课件作业全解（第 63 页）

### 第 1 题：求矩阵的 SVD 并写出外积展开形式

已知

$$
A = \begin{bmatrix}
2 & 4 \\
1 & 3 \\
0 & 0 \\
0 & 0
\end{bmatrix} \in \mathbb{R}^{4\times 2}
$$

#### （1）求 $A^T A$ 的特征值与特征向量

$$
A^T A = \begin{bmatrix} 2 & 1 & 0 & 0 \\ 4 & 3 & 0 & 0 \end{bmatrix}
\begin{bmatrix} 2 & 4 \\ 1 & 3 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}
= \begin{bmatrix} 5 & 11 \\ 11 & 25 \end{bmatrix}
$$

特征方程：

$$
|A^T A - \lambda I| = (5 - \lambda)(25 - \lambda) - 121 = \lambda^2 - 30\lambda + 4 = 0
$$

解得两个正特征值（故 $\mathrm{rank}(A) = 2$，满列秩）：

$$
\lambda_1 = 15 + \sqrt{221} \approx 29.866069, \qquad \lambda_2 = 15 - \sqrt{221} \approx 0.133931
$$

奇异值（可进一步化简为嵌套根式拆解形式）：

$$
\sigma_1 = \sqrt{15 + \sqrt{221}} = \frac{\sqrt{17} + \sqrt{13}}{\sqrt{2}} \approx 5.464986
$$
$$
\sigma_2 = \sqrt{15 - \sqrt{221}} = \frac{\sqrt{17} - \sqrt{13}}{\sqrt{2}} \approx 0.365966
$$

快速验算：
- $\sigma_1^2 + \sigma_2^2 = 30 = 2^2 + 4^2 + 1^2 + 3^2 = \|A\|_F^2$ ✓
- $\sigma_1 \sigma_2 = \dfrac{17 - 13}{2} = 2 = \left|\det\begin{bmatrix} 2 & 4 \\ 1 & 3 \end{bmatrix}\right|$ ✓

由 $(5 - \lambda)x_1 + 11 x_2 = 0 \implies \dfrac{x_2}{x_1} = \dfrac{\lambda - 5}{11}$ 单位化得右奇异向量：

$$
v_1 = \frac{1}{\sqrt{121 + (10+\sqrt{221})^2}} \begin{bmatrix} 11 \\ 10 + \sqrt{221} \end{bmatrix} \approx \begin{bmatrix} 0.404554 \\ 0.914514 \end{bmatrix}
$$
$$
v_2 = \frac{1}{\sqrt{121 + (10-\sqrt{221})^2}} \begin{bmatrix} 11 \\ 10 - \sqrt{221} \end{bmatrix} \approx \begin{bmatrix} 0.914514 \\ -0.404554 \end{bmatrix}
$$

#### （2）正交矩阵 $V$ 与矩形对角矩阵 $\Sigma$

$$
V \approx \begin{bmatrix} 0.404554 & 0.914514 \\ 0.914514 & -0.404554 \end{bmatrix},\qquad
\Sigma = \begin{bmatrix}
\frac{\sqrt{17}+\sqrt{13}}{\sqrt{2}} & 0 \\
0 & \frac{\sqrt{17}-\sqrt{13}}{\sqrt{2}} \\
0 & 0 \\
0 & 0
\end{bmatrix}
\approx \begin{bmatrix} 5.464986 & 0 \\ 0 & 0.365966 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}
$$

#### （3）正交矩阵 $U$

由 $u_j = \dfrac{1}{\sigma_j} A v_j\ (j = 1, 2)$ 计算：

$$
u_1 = \frac{1}{\sigma_1} A v_1 \approx \begin{bmatrix} 0.817416 \\ 0.576048 \\ 0 \\ 0 \end{bmatrix}, \qquad
u_2 = \frac{1}{\sigma_2} A v_2 \approx \begin{bmatrix} 0.576048 \\ -0.817416 \\ 0 \\ 0 \end{bmatrix}
$$

解 $A^T x = 0$ 得 $2x_1 + x_2 = 0,\ 4x_1 + 3x_2 = 0 \implies x_1 = x_2 = 0$，$x_3, x_4$ 自由。故左零空间 $N(A^T)$ 的标准正交基可直接取：

$$
u_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \\ 0 \end{bmatrix}, \qquad
u_4 = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 1 \end{bmatrix}
$$

（有趣的小发现：该矩阵上 $2\times 2$ 块的 $AA^T = \begin{bmatrix} 20 & 14 \\ 14 & 10 \end{bmatrix}$，恰好是 [[16-1-奇异值分解·定义、定理与计算]] 例 3 中 $AA^T = \begin{bmatrix} 10 & 7 \\ 7 & 5 \end{bmatrix}$ 的 $2$ 倍，因此前两个左奇异向量的方向完全一致！）

#### （4）完全奇异值分解

$$
A = U \Sigma V^T \approx
\begin{bmatrix}
0.817416 & 0.576048 & 0 & 0 \\
0.576048 & -0.817416 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{bmatrix}
\begin{bmatrix}
5.464986 & 0 \\
0 & 0.365966 \\
0 & 0 \\
0 & 0
\end{bmatrix}
\begin{bmatrix}
0.404554 & 0.914514 \\
0.914514 & -0.404554
\end{bmatrix}
$$

（数值校验：$\|A - U\Sigma V^T\|_F \approx 2.04 \times 10^{-15}$，$\|U^TU - I_4\|_F \approx 4.17\times 10^{-15}$，$\|V^TV - I_2\|_F \approx 2.94\times 10^{-16}$。）

#### （5）外积展开形式

$$
A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T
$$

代入数值：

$$
A \approx
5.464986 \begin{bmatrix} 0.817416 \\ 0.576048 \\ 0 \\ 0 \end{bmatrix} \begin{bmatrix} 0.404554 & 0.914514 \end{bmatrix}
+ 0.365966 \begin{bmatrix} 0.576048 \\ -0.817416 \\ 0 \\ 0 \end{bmatrix} \begin{bmatrix} 0.914514 & -0.404554 \end{bmatrix}
$$

$$
\approx
\underbrace{\begin{bmatrix} 1.807207 & 4.085286 \\ 1.273574 & 2.878979 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}}_{A_1 = \sigma_1 u_1 v_1^T}
+
\underbrace{\begin{bmatrix} 0.192793 & -0.085286 \\ -0.273574 & 0.121021 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}}_{A_2 = \sigma_2 u_2 v_2^T}
= \begin{bmatrix} 2 & 4 \\ 1 & 3 \\ 0 & 0 \\ 0 & 0 \end{bmatrix}
$$

其中 $A_1$ 即 $A$ 的最优秩 1 近似，误差 $\|A - A_1\|_F = \sigma_2 \approx 0.365966$，保留能量比例为 $\dfrac{\sigma_1^2}{\sigma_1^2+\sigma_2^2} \approx 99.55\%$。

### 第 2 题提示：矩阵分解（非 PCA）在生物信息学中的经典案例

题目要求检索使用 SVD / NMF 等矩阵分解（不要用 PCA）处理生信问题的案例并说明求解过程与代码。可直接参考以下两类经典方向：

1. **NMF 用于肿瘤分子分型**（Brunet et al., *PNAS* 2004, *Metagenes and molecular pattern discovery using matrix factorization*）：把非负基因表达矩阵 $V_{m\times n}$ 分解为宏基因矩阵 $W_{m\times r}$ 与样本权重矩阵 $H_{r\times n}$，按 $H$ 的最大列系数聚类，并用一致性矩阵（cophenetic correlation）确定最佳亚型数 $r$。
2. **NMF 用于癌症体细胞突变特征提取**（Alexandrov et al., *Cell Reports* 2013 / *Nature* 2013，COSMIC Signatures）：构建 $96 \times n$ 的三核苷酸上下文突变计数非负矩阵 $V$，分解为 $96 \times r$ 的突变特征谱 $W$ 与 $r \times n$ 的特征暴露量 $H$（常用 `sklearn.decomposition.NMF` 或 R 包 `NMF` / `MutationalPatterns` 实现）。
3. **SVD 用于三维蛋白质结构叠合（Kabsch 算法）**：给定两组去质心坐标 $P, Q \in \mathbb{R}^{N\times 3}$，对协方差矩阵 $H = P^T Q$ 做 SVD 得 $H = U\Sigma V^T$，最优旋转矩阵为 $R = V \mathrm{diag}(1, 1, \det(VU^T)) U^T$（呼应 [[07-6-sequence-profile与profile比对]]）。

---

## 订正

1. **课件第 58 页两处错字**：①「主要处理**哪些**仅包含非负元素」应为「**那些**」；②「$V$ 包含 $m$ 和样本 $n$ 个特征」语序颠倒，结合第 59 页与公式 $V_{mn}\approx W_{mr}H_{rn}$，应为「**$m$ 个特征和 $n$ 个样本**」。
2. **课件第 59 页两处问题**：①「不恰当的**比例**」应为「不恰当的**例子**」；② 右上角矩阵 $W_{2\times 2}$ 写成了 $\begin{bmatrix} \frac{\sqrt{2}}{2} & -\frac{\sqrt{2}}{2} \\ -\frac{\sqrt{2}}{2} & \frac{\sqrt{2}}{2} \end{bmatrix}$，其行列式为 $0$（奇异矩阵），实际乘积 $WH = \begin{bmatrix} 1 & 0 & -1 & 0 \\ -1 & 0 & 1 & 0 \end{bmatrix} \ne V$；对比同页坐标图上的基向量 $i = (\frac{\sqrt{2}}{2}, \frac{\sqrt{2}}{2})$ 可知，**左下角漏去了正号（应为 $+\frac{\sqrt{2}}{2}$）**。
3. **课件第 60 页混放了两套更新规则**：左侧是欧氏距离 / Frobenius 范数损失（Lee & Seung 2001）的更新公式，右上角截图（*Nature* 1999 Figure 2）是 KL 散度损失的更新公式。二者目标函数不同，不能混用。
4. **课件第 62 页**「`IcA`」大小写拼写错误，应为「`ICA`」。

---

系列：[[16-1-奇异值分解·定义、定理与计算]] · [[16-2-Frobenius范数、最优近似与外积展开]] · [[06-1-机器学习概念·PCA·聚类与降维]]
