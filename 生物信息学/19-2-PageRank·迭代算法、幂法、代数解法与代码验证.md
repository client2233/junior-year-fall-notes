# 19-2 PageRank · 迭代算法、幂法、代数解法与代码验证

> 系列：[[19-1-PageRank·随机游走、基本定义与一般定义]] · [[15-2026课程作业参考答案全解（全8次）]]

这一篇整理计算一般 PageRank 的**三种方法**（迭代法、幂法、代数法）、课件例 3 与例 4 的核验结果，以及第 58 页作业的 Python 实现。

---

## 58.1 算法一：直接迭代算法（算法 21.1）

基于一般 PageRank 的不动点方程，直接迭代：

$$
R_{t+1} = d M R_t + \frac{1 - d}{n} \mathbf{1} \qquad (21.15)
$$

**步骤**：
1. 输入转移矩阵 $M$、阻尼因子 $d$、初始分布 $R_0$、精度 $\varepsilon$；令 $t = 0$。
2. 计算 $R_{t+1} = d M R_t + \frac{1-d}{n}\mathbf{1}$。
3. 若 $\|R_{t+1} - R_t\| < \varepsilon$，输出 $R = R_{t+1}$ 并停止；否则令 $t \leftarrow t + 1$ 回到第 2 步。

### 例 3（带自环与阻尼因子 $d = 0.8$，课件第 37–41 页）

在 [[19-1-PageRank·随机游走、基本定义与一般定义]] 例 2 的基础上，给结点 $C$ 增加自环 $C \to C$（成为吸收态 / 蜘蛛陷阱），此时 $M$ 第 3 列为 $[0,0,1,0]^T$，重新成为列随机矩阵：

$$
M = \begin{bmatrix}
0 & 1/2 & 0 & 0 \\
1/3 & 0 & 0 & 1/2 \\
1/3 & 0 & 1 & 1/2 \\
1/3 & 1/2 & 0 & 0
\end{bmatrix}, \quad
dM = \begin{bmatrix}
0 & 2/5 & 0 & 0 \\
4/15 & 0 & 0 & 2/5 \\
4/15 & 0 & 4/5 & 2/5 \\
4/15 & 2/5 & 0 & 0
\end{bmatrix}, \quad
\frac{1-d}{n}\mathbf{1} = \begin{bmatrix} 1/20 \\ 1/20 \\ 1/20 \\ 1/20 \end{bmatrix}
$$

取 $R_0 = [1/4, 1/4, 1/4, 1/4]^T$，迭代序列（已用 Python 逐项核验一致）：

$$
R_0 = \begin{bmatrix} 1/4 \\ 1/4 \\ 1/4 \\ 1/4 \end{bmatrix}
\to R_1 = \begin{bmatrix} 9/60 \\ 13/60 \\ 25/60 \\ 13/60 \end{bmatrix}
\to R_2 = \begin{bmatrix} 41/300 \\ 53/300 \\ 153/300 \\ 53/300 \end{bmatrix}
\to R_3 = \begin{bmatrix} 543/4500 \\ 707/4500 \\ 2543/4500 \\ 707/4500 \end{bmatrix}
\to \cdots \to
R = \begin{bmatrix} 15/148 \\ 19/148 \\ 95/148 \\ 19/148 \end{bmatrix}
\approx \begin{bmatrix} 0.1014 \\ 0.1284 \\ 0.6419 \\ 0.1284 \end{bmatrix}
$$

可以看到：**结点 $C$ 独占了超过一半的权重（$95/148 \approx 64.2\%$）**，但平滑项保证了其余结点仍为正。

---

## 58.2 算法二：幂法（Power Method，算法 21.2）

### 幂法原理

求 $n$ 阶方阵 $A$ 的**主特征值** $\lambda_1$（绝对值最大）及其对应的**主特征向量** $u_1$。假设 $|\lambda_1| > |\lambda_2| \ge \cdots \ge |\lambda_n|$，对应线性无关特征向量 $u_1,\ldots,u_n$。任意初始向量 $x_0 = \sum_{j=1}^n a_j u_j$（$a_1 \ne 0$）经 $k$ 次左乘后：

$$
x_k = A^k x_0 = a_1 \lambda_1^k \left[ u_1 + \sum_{j=2}^{n} \frac{a_j}{a_1} \left(\frac{\lambda_j}{\lambda_1}\right)^k u_j \right]
\xrightarrow{k\to\infty} a_1 \lambda_1^k u_1
$$

- 当 $k$ 充分大时，$x_k$ 的方向收敛于主特征向量 $u_1$；主特征值可由 $\lambda_1 \approx \dfrac{x_{k+1, j}}{x_{k, j}}$ 估计。
- 为防止数值上溢/下溢，每步计算后用**无穷范数** $\|x\|_\infty = \max_i |x_i|$ 做规范化：$x_{t+1} = \dfrac{y_{t+1}}{\|y_{t+1}\|_\infty}$。

### 用于一般 PageRank

利用 $\sum_i R_i = 1$（即 $\mathbf{1} = \mathbf{E} R$，其中 $\mathbf{E}$ 为全 $1$ 的 $n\times n$ 方阵），把 PageRank 写成**Google 矩阵**的特征方程：

$$
R = \left(d M + \frac{1 - d}{n} \mathbf{E}\right) R = A R
$$

由 **Perron–Frobenius 定理**（$M$ 列随机且 $0<d<1$ 时 $A$ 全正且列随机），矩阵 $A$ 的**主特征值严格为 $1$**，唯一归一化主特征向量即为一般 PageRank 向量 $R$！

**步骤（算法 21.2）**：
1. 构造 $A = d M + \frac{1-d}{n}\mathbf{E}$，选初始向量 $x_0$，设精度 $\varepsilon$。
2. 迭代：$y_{t+1} = A x_t$，$x_{t+1} = \dfrac{y_{t+1}}{\|y_{t+1}\|_\infty}$。
3. 若 $\|x_{t+1} - x_t\| < \varepsilon$ 则停止，令 $R = x_{t+1}$。
4. 最后对 $R$ 做 L1 归一化（$R \leftarrow R / \sum_i R_i$），使其成为概率分布。

### 例 4（3 结点图，$d = 0.85$，课件第 51–56 页）

有向边：$A \to \{B, C\}$、$B \to \{C\}$、$C \to \{A\}$。转移矩阵与 Google 矩阵：

$$
M = \begin{bmatrix} 0 & 0 & 1 \\ 1/2 & 0 & 0 \\ 1/2 & 1 & 0 \end{bmatrix}, \qquad
A = 0.85 M + \frac{0.15}{3}\mathbf{E} = \begin{bmatrix}
0.05 & 0.05 & 0.90 \\
0.475 & 0.05 & 0.05 \\
0.475 & 0.90 & 0.05
\end{bmatrix}
$$

取 $x_0 = [1, 1, 1]^T$，前几步与收敛结果（Python 复算核验）：
- $t = 1$：$y_1 = [1,\ 0.575,\ 1.425]^T \implies x_1 = [0.7018,\ 0.4035,\ 1]^T$
- $t = 2$：$y_2 = [0.9553,\ 0.4035,\ 0.7465]^T \implies x_2 = [1,\ 0.4224,\ 0.7815]^T$
- $t \ge 20$：$x_t \to [0.9758,\ 0.5405,\ 1.0000]^T$
- L1 归一化得概率分布：
  $$R = [0.3878,\ 0.2148,\ 0.3974]^T$$

（与课件第 56 页 $[0.3877, 0.2149, 0.3974]^T$ 的 $0.0001$ 差异仅来自课件中间步骤截断舍入；精确代数解为 $[0.387790,\ 0.214811,\ 0.397400]^T$。）

---

## 58.3 算法三：代数算法（直接求解线性方程组）

将 $R = d M R + \frac{1-d}{n}\mathbf{1}$ 移项得：

$$
(I - d M) R = \frac{1 - d}{n} \mathbf{1} \quad (21.23)
\qquad\Longrightarrow\qquad
R = (I - d M)^{-1} \frac{1 - d}{n} \mathbf{1} \quad (21.24)
$$

当 $0 < d < 1$ 且 $M$ 为列随机矩阵（谱半径 $\rho(M)=1$）时，$\rho(dM) = d < 1$，因此 $(I - dM)$ 必定可逆，方程组存在**唯一解**。

### 三种算法对比

| 方法 | 适用规模 | 优点 | 缺点 |
|---|---|---|---|
| **直接迭代法** | 大规模稀疏图 | 实现简单；利用稀疏矩阵乘法，每步 $O(|E|)$ | 需多步迭代 |
| **幂法** | 大规模稀疏图 | 数值稳定（每步归一化防溢出）；实际可拆成 $dMx + \frac{1-d}{n}(\mathbf{1}^T x)\mathbf{1}$ 避免显式构造稠密 $\mathbf{E}$ | 隐式实现略繁 |
| **代数求逆法** | 小规模图 | 一步得到精确解（适合手算与单元测试验证） | 求逆复杂度 $O(n^3)$ 且破坏稀疏性，**不可**用于大规模网络 |

---

## 58.4 课件作业（第 58 页）：Python 实现幂法验证例 4

```python
import numpy as np

def pagerank_power(M, d=0.85, x0=None, eps=1e-8, max_iter=1000):
    """
    算法 21.2：幂法计算有向图的一般 PageRank
    M: n x n 列随机转移矩阵 (m_ij = P(j -> i))
    """
    n = M.shape[0]
    x = np.ones(n) if x0 is None else np.array(x0, dtype=float)
    E = np.ones((n, n))
    A = d * M + (1.0 - d) / n * E

    for t in range(1, max_iter + 1):
        y = A @ x
        x_new = y / np.max(np.abs(y))       # 无穷范数规范化
        if np.linalg.norm(x_new - x) < eps:
            x = x_new
            break
        x = x_new

    R = x / np.sum(x)                       # 规范化为概率分布
    return R, t

# 验证例 4
M4 = np.array([
    [0.0, 0.0, 1.0],
    [0.5, 0.0, 0.0],
    [0.5, 1.0, 0.0],
])
R_power, iters = pagerank_power(M4, d=0.85, eps=1e-8)
R_exact = np.linalg.solve(np.eye(3) - 0.85 * M4, (1 - 0.85) / 3 * np.ones(3))

print(f"收敛迭代步数: {iters}")
print("幂法结果 R  :", np.round(R_power, 6))   # [0.38779  0.214811 0.3974  ]
print("代数精确解  :", np.round(R_exact, 6))   # [0.38779  0.214811 0.3974  ]
print("两者 L2 误差:", np.linalg.norm(R_power - R_exact))
```

> **工程提示** 当图结点数 $n$ 很大时，不要显式构造稠密矩阵 `E = np.ones((n, n))`，而是直接写 `y = d * (M @ x) + (1 - d) / n * np.sum(x)`，把时间与内存复杂度从 $O(n^2)$ 降到 $O(|E| + n)$。

---

## 订正

1. **课件第 44 页小错字**：「任取一个初始。**维向量 $x_o$**」应为「任取一个初始 **$n$ 维向量 $x_0$**」（下标误打成字母 `o`）。
2. **课件第 50 页与第 52 页编号差异**：第 50 页标题写「算法 2」，第 52 页正文写「算法 21.2」（均指同一个幂法，取自李航《统计学习方法》第 2 版）。
3. **课件第 55–56 页例 4 舍入差异**：课件迭代 22 步后取 $[0.9756, 0.5406, 1]^T$ 归一化得 $[0.3877, 0.2149, 0.3974]^T$；高精度复算收敛值为 $[0.9758, 0.5405, 1]^T$，归一化得 $[0.3878, 0.2148, 0.3974]^T$（偏差仅 $10^{-4}$，源自手算中间截断）。
4. **课件第 49–50 页隐含前提**：陈述「$A$ 的主特征值为 $1$」依赖 **$M$ 为列随机矩阵**（无悬挂结点）；若图含全 $0$ 列，须先处理悬挂结点（参考 [[19-1-PageRank·随机游走、基本定义与一般定义]] 文末订正）。

---

系列：[[19-1-PageRank·随机游走、基本定义与一般定义]] · [[15-2026课程作业参考答案全解（全8次）]]
