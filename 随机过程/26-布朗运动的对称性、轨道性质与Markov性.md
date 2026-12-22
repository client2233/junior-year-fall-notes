# 26 布朗运动的对称性、轨道性质与 Markov 性

> 系列（第 1 章 测度与概率）：[[01-测度与概率空间]] · [[02-测度的扩张]] · [[03-欧氏空间上的测度与可测函数]] · [[04-概率分布]] · [[05-期望与矩（直观）]] · [[06-可测函数的积分]] · [[07-积分的性质与收敛定理]] · [[08-期望（测度论）]] · [[09-乘积测度与Fubini定理]] · [[10-随机向量与联合分布]] · [[11-独立性]]
>
> 系列（第 2 章 大数律）：[[12-条件概率与初等条件期望]] · [[13-条件期望的公理化]] · [[14-随机过程与有限维分布]] · [[15-弱大数定律]] · [[16-弱大数律的应用]] · [[17-Borel-Cantelli与强大数定律]] · [[18-强大数律的应用]] · [[19-随机级数收敛]] · [[20-Kolmogorov0-1律]]
>
> 系列（第 3 章 中心极限定理与布朗运动，对应 Durrett Chapter 3）：[[22-De-Moivre-Laplace定理与局部中心极限定理]] · [[23-弱收敛、Skorokhod表示与等价刻画]] · [[24-特征函数、多维高斯向量与中心极限定理]] · [[25-连续时间随机过程、布朗运动定义与存在性]] · [[26-布朗运动的对称性、轨道性质与Markov性]] · [[27-第3章总览与勘误速查]]

布朗运动是数学史上最迷人的随机对象之一：它的每一条典型轨道都**处处连续、却处处不可微**；它在每个区间上**总长度为无穷（无限变差），却有确定有限的“平方长度”（二次变差 $= t$）**；它还像分形一样具有严格的**自相似缩放对称性**与**时间反演对称性**。

本节对应讲义 p.42–48，完整整理并补全全部证明：
1. 缩放不变性、时间反演与强大数定律（26.1）；
2. 局部 $\alpha$-Hölder 连续性（$\alpha < 1/2$）（26.2）；
3. 二次变差 $= t$ 与无限全变差（26.3）；
4. 处处非局部 $\alpha$-Hölder（$\alpha > 1/2$）与处处不可微（含 Paley–Wiener–Zygmund 完整证明）（26.4）；
5. 布朗运动的 Markov 性（完整解答讲义 p.48 的两道核心计算题）（26.5）。

---

## 26.1 布朗运动的简单变换与对称性

> 对应讲义 p.42。

![[fig-26-1-布朗运动自相似缩放与时间反演.png]]

> **图解**：(左) 从**同一条**布朗运动样本轨道采样出 $B_t$、$2B_{t/4}$、$4B_{t/16}$——空间放大 $c$ 倍必须配时间放大 $c^2$ 倍，才能保持锯齿粗糙度统计不变（抛物型扩散自相似性）；(右) 时间反演推论 $B_t/t \to 0$ a.s.，其标准差以 $t^{-1/2}$ 衰减。

### 命题 1（缩放不变性 / 自相似性，Scaling）

设 $\{B_t, t\ge 0\}$ 为标准布朗运动。则对任意 $c > 0$，过程

$$
B_t^{(c)} := c\,B_{t/c^2}, \qquad t \ge 0
$$

仍为标准布朗运动。

**证明**　逐条验证标准布朗运动定义（或直接验证零均值高斯过程 + 协方差）：
- **(i)** $B_0^{(c)} = c B_0 = 0$ a.s.；
- **(ii) 独立增量**：由 $\{B_t\}$ 的独立增量性，对 $0 \le t_1 < \cdots < t_n$，因为 $0 \le t_1/c^2 < \cdots < t_n/c^2$，增量 $c(B_{t_k/c^2} - B_{t_{k-1}/c^2})$ 仍相互独立；
- **(iii) 平稳正态增量**：对 $t\ge 0, h>0$，$B_{t+h}^{(c)} - B_t^{(c)} = c\big(B_{(t+h)/c^2} - B_{t/c^2}\big) \sim N\big(0,\, c^2 \cdot \frac{h}{c^2}\big) = N(0, h)$；
- **(iv) 轨道连续**：连续函数缩放后仍连续（a.s.）。$\square$

### 命题 2（时间反演不变性，Time Inversion）

设 $\{B_t, t\ge 0\}$ 为标准布朗运动。定义

$$
X_t :=
\begin{cases}
0, & t = 0, \\
t\,B_{1/t}, & t > 0.
\end{cases}
$$

则 $\{X_t, t\ge 0\}$ 仍为标准布朗运动！

**证明（完整补全讲义关键点）**

**第 1 步：验证有限维分布（Gaussian 过程 + 协方差）**
显然 $X$ 是零均值 Gaussian 过程（任意有限个时刻 $(X_{t_1},\dots,X_{t_d})$ 是 $B$ 在有限个时刻处的线性组合）。对任意 $0 < s \le t$，有 $1/t \le 1/s$，故

$$
\operatorname{Cov}(X_s, X_t) = st\,\operatorname{Cov}(B_{1/s}, B_{1/t}) = st \cdot \left(\frac{1}{s} \wedge \frac{1}{t}\right) = st \cdot \frac{1}{t} = s = s \wedge t.
$$

当 $s = 0$ 时 $\operatorname{Cov}(X_0, X_t) = 0 = 0 \wedge t$。因此 $X$ 与标准布朗运动 $B$ 具有**完全相同的有限维分布**（自动满足 (i)(ii)(iii)）！

**第 2 步：验证轨道几乎必然连续（难点只在 $t = 0$！）**
- 在开区间 $(0, \infty)$ 上：由于 $t \mapsto 1/t$ 与 $u \mapsto B_u$（a.s.）都连续，故 $t \mapsto X_t = t B_{1/t}$ 在 $(0, \infty)$ 上 a.s. 连续。
- 在端点 $t = 0$ 处：只看有理数集 $\mathbb{Q}_+ = \mathbb{Q} \cap [0,\infty)$。因为 $\{X_t\}$ 与 $\{B_t\}$ 同 FDD，它们在**可数**指标集 $\mathbb{Q}_+$ 上的联合分布完全相同！而“$\lim_{t\downarrow 0,\, t\in\mathbb{Q}_+} x(t) = 0$”是一个只依赖可数个时刻的可测事件，且对连续布朗运动 $B$ 成立（$P(\lim_{t\downarrow 0,\, t\in\mathbb{Q}_+} B_t = 0) = 1$），因此

  $$
  P\Big(\lim_{t\downarrow 0,\, t\in\mathbb{Q}_+} X_t = 0\Big) = P\Big(\lim_{t\downarrow 0,\, t\in\mathbb{Q}_+} B_t = 0\Big) = 1.
  $$

  再结合 $X_t$ 在 $(0, \infty)$ 上 a.s. 连续，有理数极限与实数极限必重合：对任意 $\varepsilon > 0$，存在 $\delta > 0$ 使一切 $q \in (0, \delta) \cap \mathbb{Q}$ 满足 $|X_q| \le \varepsilon$；对任意实数 $t \in (0, \delta)$，取有理数列 $q_k \to t$（$q_k \in (0,\delta)\cap\mathbb{Q}$），由 $X$ 在 $t$ 处连续得 $|X_t| = \lim_k |X_{q_k}| \le \varepsilon$。因此

  $$
  \lim_{t\downarrow 0} X_t = 0 = X_0 \quad \text{a.s.}
  $$

至此四条公理全部验证完毕！$\square$

### 推论（布朗运动的强大数定律，LLN）

$$
\lim_{t\to\infty} \frac{B_t}{t} = 0 \qquad \text{a.s.}
$$

**证明**　令 $u = 1/t \downarrow 0$，则 $\frac{B_t}{t} = u B_{1/u} = X_u \xrightarrow{\text{a.s.}} X_0 = 0$！只需一行！$\square$

> **补充：另外三条常用对称变换（练习极爱考）**
> 1. **正负对称性**：$\{-B_t, t\ge 0\}$ 是标准 BM；
> 2. **时间平移（增量过程）**：固定 $s \ge 0$，$\{B_{t+s} - B_s, t\ge 0\}$ 是标准 BM（且与 $\mathcal{F}_s = \sigma(B_u : u\le s)$ 独立！）；
> 3. **有限区间时间反转**：固定 $T > 0$，$\{B_T - B_{T-t},\, 0 \le t \le T\}$ 是 $[0,T]$ 上的标准 BM。

---

## 26.2 轨道正则性 I：局部 $\alpha$-Hölder 连续（$\alpha < 1/2$）

> 对应讲义 p.43。

**定义 1.19（局部 $\alpha$-Hölder 连续）**　称函数 $f : [0,\infty) \to \mathbb{R}$ 在 $x \ge 0$ 处**局部 $\alpha$-Hölder 连续**（locally $\alpha$-Hölder continuous），若存在 $\varepsilon > 0$ 和 $c > 0$，使得

$$
|f(x) - f(y)| \le c\,|x - y|^\alpha, \qquad \forall y \ge 0 \text{ 满足 } |y - x| < \varepsilon.
$$

其中 $\alpha > 0$ 称为 **Hölder 指数**，$c > 0$ 称为 **Hölder 常数**。

**加强版 Kolmogorov 连续性定理（Banach 空间值，Mörters & Peres）**　设 $(X_t, t\ge 0)$ 为取值于 Banach 空间的随机过程，若存在 $\gamma, C, \varepsilon > 0$ 使得

$$
E\big[|X_t - X_s|^\gamma\big] \le C\,|t - s|^{1+\varepsilon},
$$

则 $\tilde{X}$ 存在修正 $X$（**勘误**：讲义 p.43 把 $X$ 与 $\tilde{X}$ 的记号写反了一处，结论应是修正 $X$ 的轨道具有正则性），使得 a.s. 对任意 $\alpha \in [0, \varepsilon/\gamma)$，$X$ 的轨道是**局部 $\alpha$-Hölder 连续的**。

**定理（布朗运动的 Hölder 正则性）**　几乎必然地，标准布朗运动轨道 $t \mapsto B_t$ 对**每一个** $\alpha < \frac{1}{2}$ 都是局部 $\alpha$-Hölder 连续的。

**证明**　对任意整数 $p \ge 2$，因 $B_t - B_s \stackrel{d}{=} \sqrt{|t-s|}\,Z$（$Z\sim N(0,1)$），计算 $2p$ 阶矩：

$$
E\big[|B_t - B_s|^{2p}\big] = |t - s|^p\,E[Z^{2p}] = (2p-1)!!\,|t - s|^p = C_p\,|t - s|^{1 + (p-1)}.
$$

在加强版 Kolmogorov 定理中取 $\gamma = 2p$、$\varepsilon = p - 1 > 0$，故对任意

$$
\alpha < \frac{\varepsilon}{\gamma} = \frac{p - 1}{2p} = \frac{1}{2} - \frac{1}{2p},
$$

连续修正（即 $B$ 本身，因为连续修正唯一到不可区分！）的轨道 a.s. 局部 $\alpha$-Hölder 连续。记对应概率为 $1$ 的事件为 $\Omega_p$，取可数交 $\Omega_* := \bigcap_{p=2}^\infty \Omega_p$，仍有 $P(\Omega_*) = 1$！对任意 $\alpha < 1/2$，总能找到足够大的整数 $p$ 使 $\alpha < \frac{1}{2} - \frac{1}{2p}$，故在 $\Omega_*$ 上 $t \mapsto B_t(\omega)$ 同时对**所有** $\alpha < 1/2$ 都是局部 $\alpha$-Hölder 连续的！$\square$

---

## 26.3 轨道正则性 II：二次变差 $= t$ 与无限全变差

> 对应讲义 p.44–45。

设 $f$ 是定义在 $[0,\infty)$ 上的实值函数。对任意 $t > 0$ 及区间 $[0,t]$ 上的一个分割 $\Delta = \{0 = t_0 < t_1 < \cdots < t_n = t\}$，记网格尺寸为 $|\Delta| := \max_{1\le i\le n} (t_i - t_{i-1})$，定义 $f$ 关于分割 $\Delta$ 的变差和：

$$
S_t^\Delta := \sum_{i=1}^n |f(t_i) - f(t_{i-1})|.
$$

**定义（有限变差 / 全变差）**　若对任意 $t \ge 0$，**全变差（total variation）**

$$
S_t := \sup_{\Delta} S_t^\Delta < +\infty,
$$

则称 $f$ 为**有限变差函数**（否则称为无限变差函数）。

> 几何意义：平面曲线 $(t, f(t))$ 的弧长有限 $\iff$ $f$ 是有限变差函数。所有 $C^1$ 光滑函数、单调函数都具有有限变差。

![[fig-26-2-布朗运动二次变差与Holder临界指数.png]]

> **图解**：(左) 二进剖分 $|\Delta^{(n)}| = 2^{-n}$ 下，布朗运动的**二次变差** $\sum (\Delta B_i)^2$ 紧紧贴向 $t=1$，而**一次变差** $\sum |\Delta B_i|$ 随 $\sqrt{2^n}$ 指数爆炸（其期望为 $\sqrt{2/\pi}\cdot 2^{n/2}$）；(中) 局部差商 $|B_h - B_0|/h^\alpha$ 在 $\alpha=0.35$ 趋于 $0$、$\alpha=0.5$ 临界振荡、$\alpha=0.65$ 发散；(右) 转移热核密度 $p_t(0.5, y)$ 随时间扩散展宽。

### 定理（布朗运动的二次变差为 $t$）

固定 $t > 0$。对 $[0,t]$ 的分割 $\Delta = \{0 = t_0 < t_1 < \cdots < t_n = t\}$，定义**二次变差和**

$$
Q_t^\Delta := \sum_{i=1}^n (B_{t_i} - B_{t_{i-1}})^2.
$$

1. **（$L^2$ 收敛）** 当网格尺寸 $|\Delta| \to 0$ 时，
   $$
   \lim_{|\Delta|\to 0} E\Big[\big(Q_t^\Delta - t\big)^2\Big] = 0.
   $$
2. **（几乎必然收敛）** 若一列分割 $\{\Delta^{(n)}\}$ 满足 $\sum_{n=1}^\infty |\Delta^{(n)}| < \infty$（例如二进剖分 $t_i = i t / 2^n$），则
   $$
   \lim_{n\to\infty} Q_t^{\Delta^{(n)}} = t \qquad \text{a.s.}
   $$

**证明**

**第 1 步（$L^2$ 收敛）**：注意到 $t = \sum_{i=1}^n (t_i - t_{i-1})$，改写

$$
Q_t^\Delta - t = \sum_{i=1}^n \Big[(B_{t_i} - B_{t_{i-1}})^2 - (t_i - t_{i-1})\Big] =: \sum_{i=1}^n Y_i.
$$

每个 $Y_i$ 独立且**零均值**（因为 $E[(B_{t_i}-B_{t_{i-1}})^2] = t_i - t_{i-1}$），故交叉项期望 $E[Y_i Y_j] = 0$（$i\ne j$）！于是

$$
E\Big[(Q_t^\Delta - t)^2\Big] = \sum_{i=1}^n E[Y_i^2].
$$

计算单项方差：记 $h_i = t_i - t_{i-1}$，因 $B_{t_i} - B_{t_{i-1}} \sim N(0, h_i)$ 且四阶矩为 $3 h_i^2$，

$$
E[Y_i^2] = \operatorname{Var}\big((B_{t_i}-B_{t_{i-1}})^2\big)
= E\big[(B_{t_i}-B_{t_{i-1}})^4\big] - \Big(E\big[(B_{t_i}-B_{t_{i-1}})^2\big]\Big)^2
= 3 h_i^2 - h_i^2 = 2 h_i^2.
$$

> **勘误提醒（讲义 p.45 红圈）**：讲义红圈处写成了 $\sum_{i=1}^n (t_i - t_{i-1})^2$，**漏掉了前面的系数 $2$**（讲义紧接着在红箭头下方算出的就是正确的 $2(t_i-t_{i-1})^2$！）。

代入求和得：

$$
E\Big[(Q_t^\Delta - t)^2\Big]
= 2 \sum_{i=1}^n (t_i - t_{i-1})^2
\le 2\,|\Delta| \sum_{i=1}^n (t_i - t_{i-1})
= 2t\,|\Delta| \longrightarrow 0 \qquad (|\Delta|\to 0).
$$

**第 2 步（a.s. 收敛）**：若 $\sum_n |\Delta^{(n)}| < \infty$，对任意 $\varepsilon > 0$，由 Chebyshev 不等式：

$$
\sum_{n=1}^\infty P\big(|Q_t^{\Delta^{(n)}} - t| > \varepsilon\big)
\le \sum_{n=1}^\infty \frac{2t\,|\Delta^{(n)}|}{\varepsilon^2} < \infty.
$$

由第一 Borel–Cantelli 引理，对任意 $\varepsilon > 0$ 有 $P(|Q_t^{\Delta^{(n)}} - t| > \varepsilon\ \text{i.o.}) = 0$，再对 $\varepsilon = 1/k$ 取可数交即得 $\lim_{n\to\infty} Q_t^{\Delta^{(n)}} = t$ a.s.。$\square$

*(注：即便是一般满足 $|\Delta^{(n)}|\to 0$ 的分割序列，也必有 $L^2$ 收敛，从而存在某子列 a.s. 收敛于 $t$！)*

### 定理（布朗运动轨道 a.s. 无限变差）

几乎必然地，对任意 $t > 0$，布朗运动路径在 $[0, t]$ 上的全变差为 $+\infty$（即 **无限变差**）。

**证明（补全讲义略去的收尾一步）**　固定 $t > 0$，取二进剖分 $\Delta^{(n)}$ 使 $Q_t^{\Delta^{(n)}} \to t$ a.s.。观察基本不等式：

$$
Q_t^{\Delta^{(n)}} = \sum_{i} (B_{t_i} - B_{t_{i-1}})^2
\le \Big(\max_i |B_{t_i} - B_{t_{i-1}}|\Big) \cdot \sum_i |B_{t_i} - B_{t_{i-1}}|
\le \Big(\max_i |B_{t_i} - B_{t_{i-1}}|\Big) \cdot S_t.
$$

由于样本路径 $s \mapsto B_s(\omega)$ 在紧区间 $[0,t]$ 上**连续**，故必然**一致连续**，因此当 $|\Delta^{(n)}| \to 0$ 时，

$$
\max_i |B_{t_i}(\omega) - B_{t_{i-1}}(\omega)| \longrightarrow 0.
$$

如果某条路径满足 $S_t(\omega) < +\infty$，上式右边将趋于 $0$，与左边趋于 $t > 0$ 矛盾！故对每个 $t > 0$ 有 $P(S_t = +\infty) = 1$；再对可数个 $t = 1/k$（$k=1,2,\dots$）取交并利用 $t \mapsto S_t$ 单调不减，即得 a.s. 对**所有** $t > 0$ 都有 $S_t = +\infty$！$\square$

> **深远影响**：正因为布朗运动路径几乎必然无限变差，我们**无法**用经典数学分析的 Riemann–Stieltjes / Lebesgue–Stieltjes 积分来定义 $\int_0^t H_s\,dB_s$；相反，正因为它有确定的有限二次变差 $\langle B\rangle_t = t$，才催生了整个现代**随机微积分（Itô 积分）**，并给出了标志性的 Itô 公式修正项 $\frac{1}{2}f''(B_t)\,dt$（来自 $(dB_t)^2 = dt$）！

---

## 26.4 轨道正则性 III：处处非局部 $\alpha$-Hölder（$\alpha > 1/2$）与处处不可微

> 对应讲义 p.46–47。

### 定理 1（处处非局部 $\alpha$-Hölder，$\alpha > 1/2$）

几乎必然地，对任意 $\alpha > 1/2$，布朗运动路径 $t \mapsto B_t$ **在 $[0,\infty)$ 上没有任何一点**是局部 $\alpha$-Hölder 连续的。

**完整证明（补充，与下面的处处不可微同法！）**

对可数个 $\alpha_m = \frac{1}{2} + \frac{1}{m}$ 与时间区间 $[0, N]$ 取交即可，因此固定 $\alpha > \frac{1}{2}$ 与区间 $[0, 1]$。

选一个正整数 $k$，使得

$$
k\left(\alpha - \frac{1}{2}\right) > 1.
$$

对任意自然数 $M \ge 1$，记 $A_M$ 为“存在 $s \in [0, 1]$ 及 $\delta > 0$，使对所有 $t \in [0, 1+k]$ 且 $|t-s|\le \delta$ 有 $|B_t - B_s| \le M|t-s|^\alpha$”的事件。只需证 $P(A_M) = 0$（再对 $M\in\mathbb{N}$ 取并）。

若 $s$ 满足上述条件，则对足够大的 $n$（使 $(k+1)/n \le \delta$），存在格点 $j \in \{0, 1, \dots, n-1\}$ 使 $s \in [j/n, (j+1)/n]$，于是对连续 $k$ 个子区间 $[(j+r)/n, (j+r+1)/n]$（$r = 1, \dots, k$），两端点距 $s$ 均不超过 $(k+1)/n$，由三角不等式：

$$
\left|B_{\frac{j+r+1}{n}} - B_{\frac{j+r}{n}}\right|
\le \left|B_{\frac{j+r+1}{n}} - B_s\right| + \left|B_{\frac{j+r}{n}} - B_s\right|
\le 2M\left(\frac{k+1}{n}\right)^\alpha =: C\,n^{-\alpha}.
$$

记该事件为 $E_{n,j}$。利用独立正态增量性（每个增量 $\sim N(0, 1/n)$，故 $P(|B_{(j+r+1)/n}-B_{(j+r)/n}| \le C n^{-\alpha}) = P(|Z| \le C n^{1/2-\alpha}) \le \sqrt{\frac{2}{\pi}}\,C n^{1/2-\alpha}$）：

$$
P(E_{n,j}) = \Big[P\big(|Z| \le C\,n^{\frac{1}{2}-\alpha}\big)\Big]^k
\le \left(\sqrt{\frac{2}{\pi}}\,C\right)^k n^{-k(\alpha - \frac{1}{2})}.
$$

由联合界，$A_M \subseteq \liminf_{n\to\infty} \bigcup_{j=0}^{n-1} E_{n,j}$，而

$$
P\left(\bigcup_{j=0}^{n-1} E_{n,j}\right)
\le \sum_{j=0}^{n-1} P(E_{n,j})
\le n \cdot \left(\sqrt{\frac{2}{\pi}}\,C\right)^k n^{-k(\alpha - \frac{1}{2})}
= \mathrm{const}\cdot n^{1 - k(\alpha - \frac{1}{2})} \longrightarrow 0 \qquad (n \to \infty)
$$

（因为 $k(\alpha - 1/2) > 1$！）。由事件版 Fatou 引理（[[17-Borel-Cantelli与强大数定律]]）：

$$
P(A_M) \le \liminf_{n\to\infty} P\left(\bigcup_{j=0}^{n-1} E_{n,j}\right) = 0. \qquad \square
$$

> **立刻得到一个惊人推论**：因为任何可微函数在可微点必然是局部 $1$-Hölder（Lipschitz）连续的，取 $\alpha = 1 > 1/2$ 立刻推出：**布朗运动路径几乎必然处处不可微！**

### 选读补充：$\alpha = 1/2$ 临界指数怎么办？

在临界点 $\alpha = 1/2$ 处，布朗运动路径**既不是**局部 $1/2$-Hölder 连续（否则违背重对数律 LIL），又只比 $1/2$ 差一个极其微小的对数因子——**Lévy 连续模定理**给出了精确刻画：

$$
\limsup_{h\downarrow 0}\,\sup_{0\le t\le 1-h} \frac{|B_{t+h} - B_t|}{\sqrt{2h\ln(1/h)}} = 1 \qquad \text{a.s.}
$$

### 右上 / 右下 Dini 导数与 Paley–Wiener–Zygmund 定理

对任意实函数 $f$，定义（右）**上、下 Dini 导数**：

$$
D^* f(t) := \limsup_{h\downarrow 0} \frac{f(t+h) - f(t)}{h}, \qquad
D_* f(t) := \liminf_{h\downarrow 0} \frac{f(t+h) - f(t)}{h}.
$$

**命题（固定时刻 $t>0$ 的极度振荡，讲义 p.47）**　固定任意 $t \ge 0$。则几乎必然地，布朗运动在 $t$ 处不可微，且更强地有

$$
D^* B_t = +\infty \qquad \text{且} \qquad D_* B_t = -\infty \qquad \text{a.s.}
$$

**证明（利用时间反演 + 第 2 章练习！）**

先复习讲义 p.47 回顾的**第 2 章练习**：设 $\{Y_n\}_{n\ge 1}$ 独立同分布，$E[Y_1]=0$，$\operatorname{Var}(Y_1) = \sigma^2 \in (0,\infty)$，令 $S_n = \sum_{j=1}^n Y_j$，证明

$$
P\left(\liminf_{n\to\infty} \frac{S_n}{\sqrt{n}} = -\infty,\ \limsup_{n\to\infty} \frac{S_n}{\sqrt{n}} = +\infty\right) = 1.
$$

*证明*：对任意 $M > 0$，事件 $A_M := \{\limsup_{n\to\infty} S_n/\sqrt{n} > M\}$ 是**尾事件**（因为 $c_n = \sqrt{n} \to \infty$，见 [[20-Kolmogorov0-1律]] 20.3 例 2！）。由事件版逆 Fatou 引理与中心极限定理（定理 3.4.1）：

$$
P(A_M) \ge P\left(\limsup_{n\to\infty} \left\{\frac{S_n}{\sqrt{n}} > M\right\}\right)
\ge \limsup_{n\to\infty} P\left(\frac{S_n}{\sqrt{n}} > M\right)
= P(\sigma Z > M) > 0.
$$

由 **Kolmogorov 0-1 律**，既然 $P(A_M) > 0$，必有 $P(A_M) = 1$！对 $M = 1, 2, \dots$ 取可数交即得 $\limsup_n S_n/\sqrt{n} = +\infty$ a.s.；对 $-Y_n$ 同法得 $\liminf_n S_n/\sqrt{n} = -\infty$ a.s.。$\square$

现在证固定 $t$ 处的命题：定义 $\hat{B}_h := B_{t+h} - B_t$（$h \ge 0$），它是标准布朗运动！对整数 $n \ge 1$，把 $\hat{B}_n = \sum_{j=1}^n (\hat{B}_j - \hat{B}_{j-1})$ 看成 i.i.d. $N(0,1)$ 之和，立刻有 $\limsup_{n\to\infty} \hat{B}_n / \sqrt{n} = +\infty$ a.s.，从而更强地：

$$
\limsup_{u\to+\infty} \frac{\hat{B}_u}{u^{1/2}} = +\infty \qquad \text{（且更直接地，作时间反演 } u = 1/h \to +\infty\text{）}.
$$

定义 $X_u := u\,\hat{B}_{1/u}$（$u > 0$，$X_0 = 0$）。由命题 2，**$X$ 仍是标准布朗运动**！于是

$$
D^* B_t = \limsup_{h\downarrow 0} \frac{\hat{B}_h}{h}
= \limsup_{u\to+\infty} u\,\hat{B}_{1/u}
= \limsup_{u\to+\infty} X_u.
$$

由于 $X_n = \sum_{j=1}^n (X_j - X_{j-1})$ 是 i.i.d. $N(0,1)$ 之和，由上面的第 2 章练习（$\limsup_n X_n/\sqrt{n} = +\infty$ 当然推出 $\limsup_n X_n = +\infty$！）：

$$
D^* B_t = \limsup_{u\to\infty} X_u \ge \limsup_{n\to\infty} X_n = +\infty \quad \text{a.s.}
$$

同理 $D_* B_t = \liminf_{u\to\infty} X_u \le \liminf_{n\to\infty} X_n = -\infty$ a.s.！$\square$

*(注：因为**几乎必然**的零测集可能依赖 $t$，上面这个固定 $t$ 的证明不能直接对不可数个 $t$ 取交！要证明“同时对**所有** $t$ 成立”，必须用上面定理 1 或下面的 Dvoretzky–Erdős–Kakutani 证明！)*

### 定理 1.30（Paley, Wiener & Zygmund, 1933）

几乎必然地，标准布朗运动 $B$ **处处不可微**。更进一步，几乎必然地，对**一切** $t \ge 0$，

$$
\text{要么 } D^* B(t) = +\infty, \quad \text{要么 } D_* B(t) = -\infty, \quad \text{要么两者同时成立。}
$$

**简明完整证明（Dvoretzky–Erdős–Kakutani，补全讲义 p.46 省略部分）**

要证明上述加强版结论，等价于证明：对任意整数 $M \ge 1$ 与 $N \ge 1$，事件

$$
E_{M,N} := \big\{\exists t \in [0, N] \text{ 使得 } |D^* B(t)| < M \text{ 且 } |D_* B(t)| < M\big\}
$$

满足 $P(E_{M,N}) = 0$。

如果某点 $t \in [0, N]$ 满足 $|D^* B(t)| < M$ 且 $|D_* B(t)| < M$，即 $\limsup_{h\downarrow 0} \frac{|B(t+h)-B(t)|}{h} < M$，则存在 $n_0$ 使对所有 $0 < h \le 4/n_0$ 都有 $|B(t+h) - B(t)| \le M h$。对任意 $n \ge n_0$，找 $k \in \{1, \dots, nN\}$ 使 $t \in [(k-1)/n, k/n]$，则连续三个相邻增量 $B_{(k+j)/n} - B_{(k+j-1)/n}$（$j = 1, 2, 3$）的端点到 $t$ 的距离分别不超过 $(j+1)/n \le 4/n$，故由三角不等式（例如 $j=1$ 时 $|B_{(k+1)/n}-B_{k/n}| \le M\frac{2}{n} + M\frac{1}{n} = \frac{3M}{n}$，最大 $j=3$ 时为 $M\frac{4}{n} + M\frac{3}{n} = \frac{7M}{n}$）：

$$
\left|B_{\frac{k+j}{n}} - B_{\frac{k+j-1}{n}}\right| \le \frac{7M}{n}, \qquad j = 1, 2, 3.
$$

记该事件为 $F_{n,k}$。由于三个增量相互独立且均服从 $N(0, 1/n)$（密度峰值 $\sqrt{n/(2\pi)}$）：

$$
P(F_{n,k}) = \left[P\left(|Z| \le \frac{7M}{\sqrt{n}}\right)\right]^3
\le \left(\sqrt{\frac{2}{\pi}}\,\frac{7M}{\sqrt{n}}\right)^3
= C_M\,n^{-3/2}.
$$

因此对所有 $n \ge n_0$，由联合界：

$$
P\left(\bigcup_{k=1}^{nN} F_{n,k}\right) \le \sum_{k=1}^{nN} P(F_{n,k}) \le nN \cdot C_M n^{-3/2} = N C_M\,n^{-1/2} \longrightarrow 0.
$$

故 $P\big(\liminf_{n\to\infty} \bigcup_{k=1}^{nN} F_{n,k}\big) = 0$，即 $P(E_{M,N}) = 0$！对所有 $M, N \in \mathbb{N}$ 取可数并，得证。$\square$

*(注：严格核对逻辑可知，上述 Dvoretzky–Erdős–Kakutani 论证证明了 a.s. 不存在任何 $t$ 使得 $D^* B(t)$ 与 $D_* B(t)$ **同时有限**，这已经足以推出布朗运动轨道**处处不可微**；至于进一步排除“$D^* B(t) = -\infty$”或“$D_* B(t) = +\infty$”的更强表述，等价于排除“单侧增长点（points of increase）”，这正是 Dvoretzky–Erdős–Kakutani (1961) 的另一个经典结论：布朗运动 a.s. 不存在任何增长点。)*

---

## 26.5 布朗运动的 Markov 性（完整解答讲义 p.48）

> 对应讲义 p.48。讲义列出了两个核心计算问题，这里给出完整解答与拓展！

设 $(B_t^{(x)}, t\ge 0)$ 为**初值为 $x$ 的布朗运动**，即 $B_t^{(x)} := x + B_t$（其中 $B$ 为标准布朗运动）。定义自然 **$\sigma$-代数流（filtration）**：

$$
\mathcal{F}_t := \sigma\big(B_s : 0 \le s \le t\big) = \sigma\big(B_s^{(x)} : 0 \le s \le t\big),
$$

代表布朗运动在时刻 $t$ 及之前的全部历史信息。显然 $t_1 \le t_2 \implies \mathcal{F}_{t_1} \subseteq \mathcal{F}_{t_2}$。

### 计算 ①：$B_t^{(x)}$ 的密度函数与 $E[f(B_t^{(x)}) \mid B_0^{(x)} = x]$

对任意 $t > 0$，由于 $B_t^{(x)} = x + B_t \sim N(x, t)$，其概率密度函数（称为**高斯热核 / 转移密度，heat kernel**）为

$$
p_t(x, y) := \frac{1}{\sqrt{2\pi t}}\,\exp\!\left(-\frac{(y - x)^2}{2t}\right), \qquad y \in \mathbb{R}.
$$

（随时间 $t$ 的扩散展宽图像见图 26-2 右图。）

对任意有界连续函数 $f \in C_b(\mathbb{R})$（实际上对任意有界 Borel 可测函数 $f$ 都成立！），定义**热半群 / Markov 转移算子** $P_t$：

$$
E\big[f(B_t^{(x)}) \mid B_0^{(x)} = x\big]
= E\big[f(x + B_t)\big]
= \int_{\mathbb{R}} f(y)\,p_t(x, y)\,dy
= \int_{\mathbb{R}} f(x + \sqrt{t}\,z)\,\frac{1}{\sqrt{2\pi}} e^{-z^2/2}\,dz
=: (P_t f)(x).
$$

> **与数理方程的惊人联系**：记 $u(t, x) := (P_t f)(x)$，则直接求导可验证 $u$ 满足一维**热传导方程**：
> $$
> \frac{\partial u}{\partial t} = \frac{1}{2}\frac{\partial^2 u}{\partial x^2}, \qquad u(0+, x) = f(x) !
> $$
> （核对：$\partial_t p_t = \big(-\frac{1}{2t} + \frac{(y-x)^2}{2t^2}\big) p_t = \frac{1}{2}\partial_{xx} p_t$，与布朗运动方差为 $t$ 而不是 $2t$ 完美对应！）

### 计算 ②：$E[f(B_{t+s}^{(x)}) \mid \mathcal{F}_s]$ 与 $E[f(B_{t+s}^{(x)}) \mid B_s^{(x)}]$

对任意 $s \ge 0, t > 0$ 与 $f \in C_b(\mathbb{R})$（或任意有界 Borel 函数），把未来状态拆成“当前位置 + 未来增量”：

$$
B_{t+s}^{(x)} = B_s^{(x)} + \underbrace{\big(B_{t+s}^{(x)} - B_s^{(x)}\big)}_{=\,B_{t+s} - B_s\ \sim\ N(0,\,t)}.
$$

观察两项的测度论性质：
- $B_s^{(x)}$ 是 **$\mathcal{F}_s$-可测**的；
- 未来增量 $Y := B_{t+s} - B_s$ 与**整个历史 $\mathcal{F}_s$ 相互独立**！（验证：对任意有限个时刻 $0\le s_1<\cdots<s_k\le s$，由独立增量性，$Y$ 与 $(B_{s_1}, B_{s_2}-B_{s_1},\dots,B_{s_k}-B_{s_{k-1}})$ 独立，从而与生成 $\mathcal{F}_s$ 的 $\pi$-系独立，由 $\pi$-$\lambda$ 定理得 $Y \perp \mathcal{F}_s$！）

现在直接祭出**冻结引理（Freezing Lemma，见 [[21-习题与作业汇总解析]] 2.1）**：记 $\varphi(z, y) = f(z + y)$，则

$$
g(z) := E[\varphi(z, Y)] = E[f(z + B_{t+s} - B_s)] = \int_{\mathbb{R}} f(w)\,p_t(z, w)\,dw = (P_t f)(z).
$$

因为 $B_s^{(x)} \in \mathcal{F}_s$ 且 $Y \perp \mathcal{F}_s$，由冻结引理立刻得出：

$$
E\big[f(B_{t+s}^{(x)}) \mid \mathcal{F}_s\big]
= E\big[f\big(B_s^{(x)} + Y\big) \mid \mathcal{F}_s\big]
= g\big(B_s^{(x)}\big)
= (P_t f)\big(B_s^{(x)}\big)
= \int_{\mathbb{R}} f(w)\,p_t\big(B_s^{(x)}, w\big)\,dw \qquad \text{a.s.}
$$

再两边同时关于更小的 $\sigma$-代数 $\sigma(B_s^{(x)}) \subseteq \mathcal{F}_s$ 取条件期望，用条件期望的**塔性质**（[[13-条件期望的公理化]]）：

$$
E\big[f(B_{t+s}^{(x)}) \mid B_s^{(x)}\big]
= E\Big[E\big[f(B_{t+s}^{(x)}) \mid \mathcal{F}_s\big] \,\Big|\, B_s^{(x)}\Big]
= E\Big[(P_t f)(B_s^{(x)}) \,\Big|\, B_s^{(x)}\Big]
= (P_t f)\big(B_s^{(x)}\big) \qquad \text{a.s.}
$$

**合起来就是布朗运动的简单 Markov 性（Simple Markov Property）**：

$$
E\big[f(B_{t+s}^{(x)}) \mid \mathcal{F}_s\big]
= E\big[f(B_{t+s}^{(x)}) \mid B_s^{(x)}\big]
= (P_t f)\big(B_s^{(x)}\big) \qquad \text{a.s.}
$$

> **直观解读**：要预测布朗运动在未来时刻 $t+s$ 的行为，知道过去 $[0, s]$ 的全部历史 $\mathcal{F}_s$，和仅仅知道它当前时刻 $s$ 的位置 $B_s^{(x)}$，给出的条件分布完全一样——**过去与未来在给定现在后条件独立**（“无记忆性”）。

### 补充：路径空间 Markov 性与反射原理预告

更一般地，对任意固定时刻 $s \ge 0$，定义平移后的增量过程

$$
\tilde{B}_t := B_{s+t} - B_s, \qquad t \ge 0.
$$

则 $\{\tilde{B}_t, t\ge 0\}$ 是一条**全新的标准布朗运动**，并且**与过去的历史 $\mathcal{F}_s$ 完全独立**！若进一步把确定时刻 $s$ 换成**停时（stopping time）** $\tau$（例如首次击中水平 $a$ 的时刻 $\tau_a = \inf\{t\ge 0 : B_t = a\}$），就得到更强大的**强 Markov 性**，它是推导布朗运动反射原理、首中时分布与布朗桥性质的核心工具（离散随机游走版反射原理与布朗桥图示见 [[21-习题与作业汇总解析]] 中的 `fig-21-1-布朗桥与反射原理.png`）。
