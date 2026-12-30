# 16-2 Frobenius 范数、最优低秩近似与外积展开

> 系列：[[16-1-奇异值分解·定义、定理与计算]] · [[16-3-非负矩阵分解·NMF与SVD-PCA-ICA对比]] · [[06-1-机器学习概念·PCA·聚类与降维]]

上一篇回答了「SVD 是什么、怎么算」。这一篇回答**「为什么截断 SVD 就是最好的压缩」**——引入 Frobenius 范数，陈述 Eckart–Young–Mirsky 最优低秩近似定理，并把矩阵写成秩 1 外积之和。

---

## 50.1 Frobenius 范数

**弗罗贝尼乌斯范数**（Frobenius norm）是向量 $L_2$ 范数向矩阵的直接推广，对应机器学习中的**平方误差损失**。

对 $A = [a_{ij}]_{m\times n} \in \mathbb{R}^{m\times n}$，定义

$$
\|A\|_F = \left(\sum_{i=1}^{m}\sum_{j=1}^{n} a_{ij}^2\right)^{\frac{1}{2}} = \sqrt{\mathrm{tr}(A^T A)} = \sqrt{\mathrm{tr}(A A^T)}
$$

### 正交不变性与奇异值表达

> **引理（课件引理 15.1）** 设 $A \in \mathbb{R}^{m\times n}$，$A = U\Sigma V^T$，$p = \min(m, n)$，则
> $$\|A\|_F = \left(\sigma_1^2 + \sigma_2^2 + \cdots + \sigma_p^2\right)^{\frac{1}{2}} = \left(\sum_{i=1}^{r} \sigma_i^2\right)^{\frac{1}{2}}$$

**证明**：

1. **左乘正交矩阵保范数**：若 $Q$ 为 $m$ 阶正交矩阵，按列分块 $A = [a_1,\ldots,a_n]$，则
   $$\|QA\|_F^2 = \|[Qa_1,\ldots,Qa_n]\|_F^2 = \sum_{j=1}^{n} \|Qa_j\|_2^2 = \sum_{j=1}^{n} \|a_j\|_2^2 = \|A\|_F^2$$
2. **右乘正交矩阵保范数**：若 $P$ 为 $n$ 阶正交矩阵，同理按行分块（或对转置用上式）得 $\|A P^T\|_F = \|A\|_F$。
3. 将 $A = U\Sigma V^T$ 代入：
   $$\|A\|_F = \|U\Sigma V^T\|_F = \|\Sigma\|_F = \left(\sigma_1^2 + \cdots + \sigma_p^2\right)^{\frac{1}{2}} \quad \blacksquare$$

> **要点** 这个引理把「矩阵全部元素的平方和」和「奇异值的平方和」划上了等号。因此**每个奇异值 $\sigma_i^2$ 直接度量了第 $i$ 个分量所占的「能量 / 信息量」**，截断 SVD 的保留能量比例就是
> $$\frac{\sum_{i=1}^{k} \sigma_i^2}{\sum_{i=1}^{r} \sigma_i^2}$$
> 这与 PCA 里的「累计解释方差比」完全对应（对中心化数据矩阵 $X$，PCA 特征值满足 $\lambda_i = \frac{\sigma_i^2}{n-1}$）。

---

## 50.2 矩阵的最优低秩近似（Eckart–Young–Mirsky 定理）

设 $A \in \mathbb{R}^{m\times n}$，$\mathrm{rank}(A) = r$，$0 < k < r$，记 $\mathcal{M} = \{S \in \mathbb{R}^{m\times n} \mid \mathrm{rank}(S) \le k\}$ 为所有秩不超过 $k$ 的同型矩阵集合。

### 定理 2 与定理 3（课件第 48–49 页）

1. **存在性（定理 2）**：存在一个秩为 $k$ 的矩阵 $X \in \mathcal{M}$，使得
   $$\|A - X\|_F = \min_{S \in \mathcal{M}} \|A - S\|_F$$
   即 $X$ 是 $A$ 在 Frobenius 范数意义下的**最优秩 $k$ 近似**。
2. **误差值与显式解（定理 3）**：任意达成该最小值的 $X \in \mathcal{M}$ 都满足
   $$\|A - X\|_F = \left(\sigma_{k+1}^2 + \cdots + \sigma_r^2\right)^{\frac{1}{2}}$$
   特别地，取截断 SVD 矩阵
   $$A_k = U \Sigma' V^T = U_k \Sigma_k V_k^T,\qquad \Sigma' = \begin{bmatrix} \Sigma_k & 0 \\ 0 & 0 \end{bmatrix}_{m\times n}$$
   则有
   $$\|A - A_k\|_F = \|U(\Sigma - \Sigma')V^T\|_F = \|\Sigma - \Sigma'\|_F = \left(\sigma_{k+1}^2 + \cdots + \sigma_r^2\right)^{\frac{1}{2}} = \min_{S \in \mathcal{M}} \|A - S\|_F$$

> **补充** 在二范数（谱范数 $\|A\|_2 = \sigma_1$）意义下，截断 SVD $A_k$ 同样是最优秩 $k$ 近似，此时最小误差为 $\|A - A_k\|_2 = \sigma_{k+1}$。

### 三种分解在压缩意义上的对比

| 分解 | 误差 $\|A - \hat{A}\|_F$ | 压缩性质 |
|---|---|---|
| 紧 SVD（$k = r$） | $0$ | **无损压缩** |
| 截断 SVD（$k < r$） | $\sqrt{\sigma_{k+1}^2 + \cdots + \sigma_r^2}$ | **有损压缩**（同秩下误差最小） |

实际高维矩阵（图像、表达谱、推荐评分矩阵）的奇异值通常**衰减很快**，因此很小的 $k$ 就能保留绝大部分能量，同时有效滤除尾部小奇异值对应的噪声。

---

## 50.3 矩阵的外积展开式

将 $A = U\Sigma V^T$ 中 $U\Sigma$ 按**列**分块、$V^T$ 按**行**分块：

$$
U\Sigma = \begin{bmatrix} \sigma_1 u_1 & \sigma_2 u_2 & \cdots & \sigma_r u_r \end{bmatrix},\qquad
V^T = \begin{bmatrix} v_1^T \\ v_2^T \\ \vdots \\ v_r^T \end{bmatrix}
$$

相乘即得 $A$ 的**外积展开式**（outer product expansion / spectral-like decomposition）：

$$
A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots + \sigma_r u_r v_r^T = \sum_{k=1}^{r} \sigma_k u_k v_k^T
$$

其中每一项 $u_k v_k^T$ 是一个 $m\times n$ 的**秩 1 矩阵**：

$$
u_k v_k^T =
\begin{bmatrix} u_{1k} \\ u_{2k} \\ \vdots \\ u_{mk} \end{bmatrix}
\begin{bmatrix} v_{1k} & v_{2k} & \cdots & v_{nk} \end{bmatrix}
= \begin{bmatrix}
u_{1k} v_{1k} & u_{1k} v_{2k} & \cdots & u_{1k} v_{nk} \\
u_{2k} v_{1k} & u_{2k} v_{2k} & \cdots & u_{2k} v_{nk} \\
\vdots & \vdots & \ddots & \vdots \\
u_{mk} v_{1k} & u_{mk} v_{2k} & \cdots & u_{mk} v_{nk}
\end{bmatrix}
$$

### 截断 SVD = 只保留前 $k$ 个秩 1 项

$$
A_k = \sum_{i=1}^{k} \sigma_i u_i v_i^T = \sigma_1 u_1 v_1^T + \cdots + \sigma_k u_k v_k^T
$$

- $\mathrm{rank}(A_k) = k$（$0 < k \le r$）。
- 正是前文 $A_k = U_k \Sigma_k V_k^T$ 的展开写法。
- 每加一项 $\sigma_i u_i v_i^T$，近似误差的平方就精确减少 $\sigma_i^2$：
  $$\|A - A_k\|_F^2 = \sum_{i=k+1}^{r} \sigma_i^2$$

### 算例（求 $5\times 4$ 矩阵的秩 2 最优近似，课件第 55–56 页）

沿用 [[16-1-奇异值分解·定义、定理与计算]] 例 1 的矩阵 $A$（$\mathrm{rank}(A) = 3$），取前两个奇异值与奇异向量：

- $\sigma_1 = 4,\quad u_1 = [0, 1, 0, 0, 0]^T,\quad v_1 = [0, 0, 0, 1]^T$
- $\sigma_2 = 3,\quad u_2 = [0, 0, 1, 0, 0]^T,\quad v_2 = [0, 1, 0, 0]^T$

于是秩 2 最优近似为：

$$
A_2 = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T =
\begin{bmatrix}
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 4 \\
0 & 3 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0
\end{bmatrix}
$$

此时误差 $\|A - A_2\|_F = \sigma_3 = \sqrt{5}$，相对保留能量为 $\dfrac{4^2 + 3^2}{4^2 + 3^2 + 5} = \dfrac{25}{30} \approx 83.3\%$。

---

## 订正

1. **课件第 45 页与第 49 页**把求和上界写成 $\sigma_n$（隐含 $m \ge n$）。一般情形下应写作 $p = \min(m, n)$，或直接写到秩 $r$（因 $i > r$ 时 $\sigma_i = 0$）。
2. **课件第 48 页**「弗罗贝尼乌斯范数意义下额最优近似」为错别字，应为「意义下的最优近似」。
3. **课件第 53 页外积矩阵下标混用**：原文左边写 $u_i v_j^T$，矩阵内又写 $u_{1i} v_{1j}, \ldots, u_{1i} v_{nj}$。在 SVD 的外积展开中，**左、右奇异向量的索引必须相同**，应写作 $u_k v_k^T$，第 $(s, t)$ 元为 $u_{sk} v_{tk}$。
4. **课件第 54 页**「若 $A$ 的秩为 $n$」隐含了满列秩（$m \ge n$ 且 $r = n$）；一般应写「若 $A$ 的秩为 $r$」。
5. **课件第 55–56 页**标为「例 4」，与第 36 页的 $3\times 2$ 矩阵例题重号（本笔记省略冲突编号）。

---

系列：[[16-1-奇异值分解·定义、定理与计算]] · [[16-3-非负矩阵分解·NMF与SVD-PCA-ICA对比]] · [[06-1-机器学习概念·PCA·聚类与降维]]
