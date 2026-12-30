# 31 多维布朗运动的马氏性与 Blumenthal 0-1 律

> 系列（第 1 章 测度与概率）：[[01-测度与概率空间]] · [[02-测度的扩张]] · [[03-欧氏空间上的测度与可测函数]] · [[04-概率分布]] · [[05-期望与矩（直观）]] · [[06-可测函数的积分]] · [[07-积分的性质与收敛定理]] · [[08-期望（测度论）]] · [[09-乘积测度与Fubini定理]] · [[10-随机向量与联合分布]] · [[11-独立性]]
>
> 系列（第 2 章 大数律）：[[12-条件概率与初等条件期望]] · [[13-条件期望的公理化]] · [[14-随机过程与有限维分布]] · [[15-弱大数定律]] · [[16-弱大数律的应用]] · [[17-Borel-Cantelli与强大数定律]] · [[18-强大数律的应用]] · [[19-随机级数收敛]] · [[20-Kolmogorov0-1律]]
>
> 系列（第 3 章 中心极限定理与布朗运动，对应 Durrett Chapter 3）：[[22-De-Moivre-Laplace定理与局部中心极限定理]] · [[23-弱收敛、Skorokhod表示与等价刻画]] · [[24-特征函数、多维高斯向量与中心极限定理]] · [[25-连续时间随机过程、布朗运动定义与存在性]] · [[26-布朗运动的对称性、轨道性质与Markov性]] · [[27-第3章总览与勘误速查]]
>
> 系列（第 4 章 马氏链（上），对应 Ross 4.1–4.2 & Durrett 5.1–5.2 / 7.2）：[[28-马氏链的定义、转移矩阵与Chapman-Kolmogorov方程]] · [[29-停时、强马尔可夫性与反射原理]] · [[30-一般状态空间马氏链、转移算子半群与马氏过程]] · [[31-多维布朗运动的马氏性与Blumenthal-0-1律]] · [[32-第4章（马氏链I）总览与勘误速查]]

作为 [[30-一般状态空间马氏链、转移算子半群与马氏过程]] 中“连续时间时齐马氏过程”的最重要典例，本节重新以马氏过程的视角审视**一维与 $d$ 维布朗运动**（参考 Durrett 7.1–7.2 / 8.1–8.3），严格证明其平移不变性、$d$ 维马氏性与热核转移密度，并介绍选读核心定理——**Blumenthal 0-1 律**（揭示布朗运动在 $t = 0^+$ 瞬间的惊人行为）。

---

## 31.1 布朗运动回顾与平移不变性（$\pi$-系证明）

> 对应讲义 p.29–32（基础性质与轨道粗糙性另见 [[25-连续时间随机过程、布朗运动定义与存在性]] 与 [[26-布朗运动的对称性、轨道性质与Markov性]]）。

### 定义回顾与物理背景（p.29–30）

实值随机过程 $(B_t, t \ge 0)$ 称为**一维布朗运动（Brownian Motion）**，若满足：
- **(a) 独立增量性**：对任意 $0 \le t_0 < t_1 < \cdots < t_n$，$B_{t_0},\ B_{t_1}-B_{t_0},\ \dots,\ B_{t_n}-B_{t_{n-1}}$ 相互独立；
- **(b) 平稳增量性**：对任意 $s \ge 0, t > 0$ 与 $A \in \mathcal{B}(\mathbb{R})$，
  $$
  P(B_{t+s} - B_s \in A) = \int_A \frac{1}{\sqrt{2\pi t}} \exp\!\left(-\frac{x^2}{2t}\right) dx;
  $$
- **(c) 轨道连续性**：以概率 $1$，映射 $t \mapsto B_t$ 连续。

若额外满足 $B_0 = 0$，则称为**标准布朗运动**。

> **物理直观**：1827 年植物学家罗伯特·布朗（Robert Brown）在显微镜下观察水中花粉微粒的无规则运动。微粒在任一时间间隔内的位移是数百万水分子随机碰撞的叠加：由中心极限定理，位移应服从正态分布 (b)；互不重叠时间间隔内的碰撞近似无关，故增量独立 (a)；物理微粒不会瞬间瞬移，故轨道连续 (c)。

### 定理 1（平移不变性，p.31–32）

**定理 1**　设 $(B_t, t \ge 0)$ 为一维布朗运动，则：
1. 过程 $(B_t - B_0,\, t \ge 0)$ 与 $B_0$ 独立，且为标准布朗运动；
2. 更一般地，固定任意 $s > 0$，过程 $(B_{t+s} - B_s,\, t \ge 0)$ 与历史 $(B_u,\, 0 \le u \le s)$ 独立，且为标准布朗运动。

**证明（利用 $\pi$-系独立性定理 Durrett Th 2.1.7）**
1. 显然 $(B_t - B_0, t \ge 0)$ 初值为 $0$ 且满足 (a)、(b)、(c)，故为标准布朗运动。
2. 证 $(B_t - B_0, t \ge 0) \perp B_0$：由独立增量性，对任意 $0 = t_0 \le t_1 \le \cdots \le t_n$，增量向量
   $$
   (B_{t_1} - B_{t_0},\ B_{t_2} - B_{t_1},\ \dots,\ B_{t_n} - B_{t_{n-1}}) \perp B_0.
   $$
   由于 $(B_{t_1}-B_0, \dots, B_{t_n}-B_0)$ 是上述增量的可测线性函数，故对任意 $0 \le t_1 \le \cdots \le t_n$ 与 Borel 集 $A_1, \dots, A_n \in \mathcal{B}(\mathbb{R})$，事件 $\{B_{t_1}-B_0 \in A_1, \dots, B_{t_n}-B_0 \in A_n\}$ 与 $\mathcal{A}_1 := \sigma(B_0)$ 独立。
   构造柱集族
   $$
   \mathcal{A}_2 := \big\{\{B_{t_1}-B_0 \in A_1, \dots, B_{t_n}-B_0 \in A_n\} : n \ge 1,\ 0 \le t_1 \le \cdots \le t_n,\ A_i \in \mathcal{B}(\mathbb{R})\big\}.
   $$
   易见 $\mathcal{A}_1$ 与 $\mathcal{A}_2$ 都是 **$\pi$-系**（对有限交封闭）且相互独立，由 **Durrett Theorem 2.1.7**（独立 $\pi$-系生成的 $\sigma$-代数仍独立，见 [[11-独立性]]），即得 $\sigma(\mathcal{A}_1) = \sigma(B_0)$ 与 $\sigma(\mathcal{A}_2) = \sigma(B_t - B_0 : t \ge 0)$ 独立！
3. 固定 $s > 0$ 的情形完全同理：取 $\mathcal{A}_1$ 为由 $(B_{u_1}, \dots, B_{u_m})$（$0 \le u_1 \le \cdots \le u_m \le s$）生成的柱集 $\pi$-系，$\mathcal{A}_2$ 为由 $(B_{t_1+s}-B_s, \dots, B_{t_n+s}-B_s)$ 生成的柱集 $\pi$-系，套用 Theorem 2.1.7 即证。$\square$

- **定理 2（Scaling 不变性，p.32）**：若 $\{B_t, t \ge 0\}$ 为标准 BM，则对任意 $c > 0$，$\{c B_{t/c^2}, t \ge 0\}$ 仍为标准 BM（详证见 [[26-布朗运动的对称性、轨道性质与Markov性]] 26.1）。

---

## 31.2 $d$ 维布朗运动及其时齐马氏性

> 对应讲义 p.32–34。

**定义（$d$ 维布朗运动）**　称 $B_t = \big(B_t^1, B_t^2, \dots, B_t^d\big)$ 为 **$d$ 维布朗运动**，若其各坐标分量 $B_t^1, B_t^2, \dots, B_t^d$ 是相互独立的一维布朗运动。

定义其**原始自然 $\sigma$-代数流**：

$$
\mathcal{F}_s^0 := \sigma(B_r : 0 \le r \le s) \quad (\text{what happened before time } s).
$$

![[fig-31-1-二维布朗运动与Blumenthal零一律.png]]

> **图解**：左图是二维标准布朗运动 $B_t = (B_t^{(1)}, B_t^{(2)})$ 的数值模拟（呼应讲义 p.30），颜色渐变表示时间推进；右图放大了一维布朗运动在 $t = 0^+$ 极短时间内的剧烈振荡，直观展示了 31.3 节的 Blumenthal 0-1 律与 $\tau = \inf\{t\ge 0: B_t > 0\} = 0$ a.s.。

### 定理（$d$ 维布朗运动是时齐马氏过程，p.33–34）

**定理**　$d$ 维布朗运动 $(B_t)_{t \ge 0}$ 是关于 $(\mathcal{F}_s^0)_{s \ge 0}$ 的**时齐马氏过程**，其转移概率核为

$$
P_t(x, A) := P_x(B_t \in A) = \int_A \frac{1}{(2\pi t)^{d/2}} \exp\!\left(-\frac{|y - x|^2}{2t}\right) dy, \qquad t > 0,\ x \in \mathbb{R}^d,\ A \in \mathcal{B}(\mathbb{R}^d).
$$

函数 $p_t(x, y) := (2\pi t)^{-d/2} \exp\!\big(-|y-x|^2/(2t)\big)$ 称为 $d$ 维布朗运动的**转移（概率）密度**（亦即 $d$ 维**热核 / heat kernel**）。

**证明**　任取 $x \in \mathbb{R}^d$、$A \in \mathcal{B}(\mathbb{R}^d)$ 及 $s \ge 0, t > 0$。将 $B_{t+s}$ 拆为“独立增量 + 当前状态”：

$$
B_{t+s} = (B_{t+s} - B_s) + B_s.
$$

考察条件期望 $E_x\big[\mathbf{1}_A(B_{t+s}) \mid \mathcal{F}_s^0\big]$：
1. 由每个分量的独立增量性，$B_{t+s}^i - B_s^i \perp (B_u^i)_{u \le s}$；又因不同分量 $(B_t^1), \dots, (B_t^d)$ 相互独立，故 $B_{t+s}^i - B_s^i \perp (B_u^j)_{u \le s}$（$i \ne j$）。合并得整个增量向量
   $$
   B_{t+s} - B_s \perp \mathcal{F}_s^0, \qquad \text{且 } B_{t+s} - B_s \sim N(0,\, t I_d).
   $$
2. 同时 $B_s \in \mathcal{F}_s^0$（关于 $\mathcal{F}_s^0$ 可测）。由条件期望的“可测部分冻结代入、独立部分取无条件期望”引理（见 [[13-条件期望的公理化]]）：

$$
\begin{aligned}
P_x(B_{t+s} \in A \mid \mathcal{F}_s^0)
&= E_x\big[\mathbf{1}_A(B_{t+s} - B_s + B_s) \mid \mathcal{F}_s^0\big] \\
&= E_x\big[\mathbf{1}_A(B_{t+s} - B_s + \tilde{x}) \mid \mathcal{F}_s^0\big]\Big|_{\tilde{x} = B_s} \\
&= E_x\big[\mathbf{1}_A(B_{t+s} - B_s + \tilde{x})\big]\Big|_{\tilde{x} = B_s} \\
&= \int_{\mathbb{R}^d} \mathbf{1}_A(z + \tilde{x}) \frac{1}{(2\pi t)^{d/2}} e^{-\frac{|z|^2}{2t}}\, dz \Bigg|_{\tilde{x} = B_s} \\
&\stackrel{y = z + \tilde{x}}{=} \int_A \frac{1}{(2\pi t)^{d/2}} e^{-\frac{|y - \tilde{x}|^2}{2t}}\, dy \Bigg|_{\tilde{x} = B_s} \\
&= P_t(B_s, A).
\end{aligned}
$$

由于右端仅依赖 $B_s$，由塔性质立得 $P_x(B_{t+s} \in A \mid \mathcal{F}_s^0) = P_x(B_{t+s} \in A \mid B_s) = P_t(B_s, A)$。$\square$

> **有限维分布与高斯过程刻画（p.34）**：由马氏性迭代，对任意 $0 < t_1 < t_2 < \cdots < t_n$，
> $$
> P_x(B_{t_1} \in A_1, B_{t_2} \in A_2, \dots, B_{t_n} \in A_n) = \int_{A_1} P_{t_1}(x, dx_1) \int_{A_2} P_{t_2 - t_1}(x_1, dx_2) \cdots \int_{A_n} P_{t_n - t_{n-1}}(x_{n-1}, dx_n).
> $$
> 特别地，一维标准布朗运动 $(B_t, t \ge 0)$ 是零均值 **Gaussian 过程**，协方差函数为 $\operatorname{Cov}(B_t, B_s) = t \wedge s$（与 [[25-连续时间随机过程、布朗运动定义与存在性]] 25.2 完全一致）。

---

## 31.3 选读：右连续 $\sigma$-代数流与 Blumenthal 0-1 律

> 对应讲义 p.35–38（标为“选读内容”，对应 Durrett Theorem 7.2.1–7.2.4）。

### 右连续化 $\sigma$-代数流 $\mathcal{F}_s^+$（p.35）

对原始自然 $\sigma$-代数流 $\mathcal{F}_s^0 = \sigma(B_r : r \le s)$，定义其**右连续化版本**：

$$
\mathcal{F}_s^+ := \bigcap_{t > s} \mathcal{F}_t^0.
$$

**性质 1（右连续性）**：$(\mathcal{F}_s^+)_{s \ge 0}$ 本身是右连续的，即对任意 $s \ge 0$，

$$
\bigcap_{t > s} \mathcal{F}_t^+ = \bigcap_{t > s} \left(\bigcap_{u > t} \mathcal{F}_u^0\right) = \bigcap_{u > s} \mathcal{F}_u^0 = \mathcal{F}_s^+.
$$

**直观含义（“极短时间内对未来信息的窥视”）**：

$$
A \in \mathcal{F}_s^+ \iff \forall \varepsilon > 0,\ A \in \mathcal{F}_{s+\varepsilon}^0.
$$

- **经典例子**：设函数 $f(u) > 0$（$\forall u > 0$），则右导数型随机变量
  $$
  \limsup_{t \downarrow s} \frac{B_t - B_s}{f(t - s)}
  $$
  属于 $\mathcal{F}_s^+$（因为极限只依赖任意小右邻域 $[s, s+\varepsilon]$），但**不属于** $\mathcal{F}_s^0$！

> **惊人预告**：虽然集合论上 $\mathcal{F}_s^+ \supsetneq \mathcal{F}_s^0$，但 **Blumenthal 0-1 律**告诉我们：对布朗运动而言，**在相差零测集的意义下，$\mathcal{F}_s^+ = \mathcal{F}_s^0$**！也就是说，窥视布朗运动“无限短的未来”，其实什么新信息也偷不到（任何只依赖 $t = 0^+$ 瞬间行为的事件，概率只能是 $0$ 或 $1$）！

---

### 定理 7.2.1（对 $\mathcal{F}_s^+$ 的马氏性，p.36–37）

**定理 7.2.1**　对 $d$ 维布朗运动 $(B_t)_{t \ge 0}$ 及任意 $t > 0$、$s \ge 0$、$A \in \mathcal{B}(\mathbb{R}^d)$，

$$
P_x(B_{t+s} \in A \mid \mathcal{F}_s^+) = P_t(B_s, A) \quad \text{a.s.}
$$

**证明**　由于 $P_t(B_s, A)$ 关于 $\mathcal{F}_s^0 \subseteq \mathcal{F}_s^+$ 可测，由条件期望定义，只需证对任意 $G \in \mathcal{F}_s^+$，

$$
E_x\big[\mathbf{1}_A(B_{t+s}) \mathbf{1}_G\big] = E_x\big[P_t(B_s, A) \mathbf{1}_G\big].
$$

取充分小的 $\varepsilon \in (0, t)$。因为 $G \in \mathcal{F}_s^+ \subseteq \mathcal{F}_{s+\varepsilon}^0$，对时刻 $s + \varepsilon$ 与时间间隔 $t - \varepsilon > 0$ 套用 31.2 节对 $\mathcal{F}_{s+\varepsilon}^0$ 的马氏性：

$$
P_x(B_{t+s} \in A \mid \mathcal{F}_{s+\varepsilon}^0) = P_{t-\varepsilon}(B_{s+\varepsilon}, A)
\implies
E_x\big[\mathbf{1}_A(B_{t+s}) \mathbf{1}_G\big] = E_x\big[P_{t-\varepsilon}(B_{s+\varepsilon}, A) \mathbf{1}_G\big].
$$

令 $\varepsilon \downarrow 0$：
1. 由布朗运动轨道连续性，$B_{s+\varepsilon} \to B_s$ a.s.；
2. 函数 $(r, y) \mapsto P_r(y, A) = \int_A (2\pi r)^{-d/2} e^{-|z-y|^2/(2r)} dz$ 关于 $(r, y) \in (0, +\infty) \times \mathbb{R}^d$ **连续**（因为高斯密度在 $(0,\infty)\times\mathbb{R}^d$ 上关于 $z$ 受可积函数控制，由控制收敛定理即得连续性）；
3. 从而 $P_{t-\varepsilon}(B_{s+\varepsilon}, A) \mathbf{1}_G \to P_t(B_s, A) \mathbf{1}_G$ a.s.，且恒有界（$\le 1$）。

再次应用**控制收敛定理**（[[07-积分的性质与收敛定理]]），即得

$$
E_x\big[\mathbf{1}_A(B_{t+s}) \mathbf{1}_G\big] = \lim_{\varepsilon \downarrow 0} E_x\big[P_{t-\varepsilon}(B_{s+\varepsilon}, A) \mathbf{1}_G\big] = E_x\big[P_t(B_s, A) \mathbf{1}_G\big]. \qquad \square
$$

---

### 定理 7.2.2（$\mathcal{F}_s^+$ 与 $\mathcal{F}_s^0$ 在条件期望下等价，p.37）

记 $\mathcal{F}_\infty^0 := \sigma\!\left(\bigcup_{s \ge 0} \mathcal{F}_s^0\right)$（注：讲义 p.37 简写为 $\bigcup_s \mathcal{F}_s^0$，严格应为由该并集生成的 $\sigma$-代数）。

**定理 7.2.2**　对任意有界 $\mathcal{F}_\infty^0$-可测随机变量 $Z$，任意 $s \ge 0$ 及 $x \in \mathbb{R}^d$，

$$
E_x\big[Z \mid \mathcal{F}_s^+\big] = E_x\big[Z \mid \mathcal{F}_s^0\big] \quad \text{a.s.}
$$

**证明思路**
1. 先对有限维乘积形式 $Z = \prod_{m=1}^n f_m(B_{t_m})$ 证明，其中 $f_m$ 为有界可测函数，且 $0 \le t_1 \le \cdots \le t_k \le s < t_{k+1} \le \cdots \le t_n$。
   反复应用定理 7.2.1（对未来部分 $\prod_{m=k+1}^n f_m(B_{t_m})$ 逐层取条件期望，从 $t_n$ 剥离到 $s$），并把 $\mathcal{F}_s^0$-可测的过去部分 $\prod_{m=1}^k f_m(B_{t_m})$ 提出：
   $$
   \begin{aligned}
   E_x\left[\prod_{m=1}^n f_m(B_{t_m}) \,\middle|\, \mathcal{F}_s^+\right]
   &\stackrel{\text{Th 7.2.1}}{=} \left(\prod_{m=1}^k f_m(B_{t_m})\right) E_{B_s}\left[\prod_{m=k+1}^n f_m(B_{t_m - s})\right] \\
   &\stackrel{\text{马氏性}}{=} E_x\left[\prod_{m=1}^n f_m(B_{t_m}) \,\middle|\, \mathcal{F}_s^0\right].
   \end{aligned}
   $$
2. 对一般有界 $\mathcal{F}_\infty^0$-可测随机变量 $Z$，由**单调类定理（Monotone Class Theorem）**（上述乘积形式生成的线性空间包含所有柱集示性函数，且对有界单调极限封闭），结论推广到一切有界 $\mathcal{F}_\infty^0$-可测 $Z$。$\square$

> **推论**：对任意 $A \in \mathcal{F}_s^+$（当然有 $A \in \mathcal{F}_\infty^0$），$\mathbf{1}_A = E_x[\mathbf{1}_A \mid \mathcal{F}_s^+] = E_x[\mathbf{1}_A \mid \mathcal{F}_s^0]$ a.s.，这说明存在 $B \in \mathcal{F}_s^0$ 使得 $P_x(A \triangle B) = 0$，即 **$\mathcal{F}_s^+$ 与 $\mathcal{F}_s^0$ 在相差零测集的意义下完全相同！**

---

### 定理 7.2.3（Blumenthal's 0-1 律）与定理 7.2.4（p.38）

**定理 7.2.3（Blumenthal's 0-1 law）**　若 $A \in \mathcal{F}_0^+$，则对任意 $x \in \mathbb{R}^d$，

$$
P_x(A) \in \{0, 1\}.
$$

**证明**　在测度 $P_x$ 下，$P_x(B_0 = x) = 1$，故 $\mathcal{F}_0^0 = \sigma(B_0)$ 是 $P_x$-平凡的（只包含概率为 $0$ 或 $1$ 的事件）。对任意 $A \in \mathcal{F}_0^+$，在定理 7.2.2 中令 $s = 0$、$Z = \mathbf{1}_A$：

$$
\mathbf{1}_A = E_x\big[\mathbf{1}_A \mid \mathcal{F}_0^+\big] \stackrel{\text{Th 7.2.2}}{=} E_x\big[\mathbf{1}_A \mid \mathcal{F}_0^0\big] = P_x(A) \quad \text{a.s.}
$$

因为左边只取值 $0$ 或 $1$，右边是常数 $P_x(A)$，故必有 $P_x(A) \in \{0, 1\}$！$\square$

> **与 Kolmogorov 0-1 律的对称美**：
> - [[20-Kolmogorov0-1律]] 管的是**无穷远处的尾 $\sigma$-代数** $\mathcal{T} = \bigcap_n \sigma(X_n, X_{n+1}, \dots)$（$t \to +\infty$）；
> - **Blumenthal 0-1 律** 管的是**原点右侧的芽 $\sigma$-代数（germ $\sigma$-field）** $\mathcal{F}_0^+ = \bigcap_{t > 0} \mathcal{F}_t^0$（$t \downarrow 0$）！

### 应用：定理 7.2.4（一维布朗运动离开原点后立刻穿越正半轴）

**定理 7.2.4**　设 $(B_t)_{t \ge 0}$ 为一维布朗运动，定义 $\tau := \inf\{t \ge 0 : B_t > 0\}$，则

$$
P_0(\tau = 0) = 1.
$$

**证明（补全讲义 p.38 末尾定理证明）**
1. **验证 $\{\tau = 0\} \in \mathcal{F}_0^+$**：
   $$
   \{\tau = 0\} = \bigcap_{n=1}^\infty \left\{\tau < \frac{1}{n}\right\} = \bigcap_{n=1}^\infty \bigcup_{q \in \mathbb{Q} \cap (0, 1/n)} \{B_q > 0\} \in \bigcap_{n=1}^\infty \mathcal{F}_{1/n}^0 = \mathcal{F}_0^+.
   $$
   （这里用到了轨道连续性：$\exists t \in (0, 1/n)$ 使 $B_t > 0 \iff \exists$ 有理数 $q \in (0, 1/n)$ 使 $B_q > 0$。）
2. **由 Blumenthal 0-1 律**：$P_0(\tau = 0) \in \{0, 1\}$。
3. **排掉 $0$**：对任意 $t > 0$，事件 $\{B_t > 0\} \subseteq \{\tau \le t\}$，故
   $$
   P_0(\tau \le t) \ge P_0(B_t > 0) = \frac{1}{2}.
   $$
   令 $t \downarrow 0$，由概率测度下连续性得
   $$
   P_0(\tau = 0) = \lim_{t \downarrow 0} P_0(\tau \le t) \ge \frac{1}{2}.
   $$
   结合 $P_0(\tau = 0) \in \{0, 1\}$，必有 $P_0(\tau = 0) = 1$！$\square$

> **对称推论**：由对称性（$-B_t$ 仍是标准 BM），$\tau_- := \inf\{t \ge 0 : B_t < 0\}$ 也满足 $P_0(\tau_- = 0) = 1$。再结合轨道连续性（介值定理），**标准布朗运动在任意短的时间区间 $(0, \varepsilon)$ 内，几乎必然会无限次穿越原点 $0$！**
