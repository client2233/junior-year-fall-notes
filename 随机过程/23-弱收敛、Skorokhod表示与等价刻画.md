# 23 弱收敛、Skorokhod 表示与等价刻画

> 系列（第 1 章 测度与概率）：[[01-测度与概率空间]] · [[02-测度的扩张]] · [[03-欧氏空间上的测度与可测函数]] · [[04-概率分布]] · [[05-期望与矩（直观）]] · [[06-可测函数的积分]] · [[07-积分的性质与收敛定理]] · [[08-期望（测度论）]] · [[09-乘积测度与Fubini定理]] · [[10-随机向量与联合分布]] · [[11-独立性]]
>
> 系列（第 2 章 大数律）：[[12-条件概率与初等条件期望]] · [[13-条件期望的公理化]] · [[14-随机过程与有限维分布]] · [[15-弱大数定律]] · [[16-弱大数律的应用]] · [[17-Borel-Cantelli与强大数定律]] · [[18-强大数律的应用]] · [[19-随机级数收敛]] · [[20-Kolmogorov0-1律]]
>
> 系列（第 3 章 中心极限定理与布朗运动，对应 Durrett Chapter 3）：[[22-De-Moivre-Laplace定理与局部中心极限定理]] · [[23-弱收敛、Skorokhod表示与等价刻画]] · [[24-特征函数、多维高斯向量与中心极限定理]] · [[25-连续时间随机过程、布朗运动定义与存在性]] · [[26-布朗运动的对称性、轨道性质与Markov性]] · [[27-第3章总览与勘误速查]]

弱收敛（依分布收敛）是四种常见收敛里**最弱**、但也是中心极限定理与布朗运动构造中**最常用**的一种：它根本不要求随机变量序列 $\{X_n\}$ 和极限 $X_\infty$ 定义在同一个概率空间上，只关心它们各自的概率分布是否靠拢。

本节把弱收敛的工具箱一次性配齐：
1. 定义与典型例子（23.1）；
2. **Skorokhod 表示定理**——把弱收敛“拉回”同一个概率空间变成 a.s. 收敛的神器（23.2）；
3. **有界连续函数刻画**——把弱收敛推广到 $\mathbb{R}^d$ 乃至任意拓扑空间（23.3）；
4. **Scheffé 引理**——密度逐点收敛直接升级为全变差收敛（23.4）；
5. **连续映射定理**与 **Portmanteau 定理**（23.5–23.6）；
6. 高维随机向量的弱收敛与各类收敛关系全景图（23.7）。

---

## 23.1 弱收敛的定义与例子

**定义**　设 $\{X_n\}_{n\ge 1}$ 与 $X_\infty$ 为实值随机变量，分布函数分别为 $F_n(x) = P(X_n \le x)$ 与 $F(x) = P(X_\infty \le x)$。若对一切满足 $P(X_\infty = x) = 0$（等价于 $F$ 在 $x$ 处连续，即 $F(x) = F(x-)$）的 $x \in \mathbb{R}$，都有

$$
F_n(x) = P(X_n \le x) \longrightarrow P(X_\infty \le x) = F(x) \qquad (n \to \infty),
$$

则称序列 $\{X_n\}$ **弱收敛（依分布收敛）**于 $X_\infty$，记作

$$
X_n \Longrightarrow X_\infty \qquad \text{或} \qquad X_n \xrightarrow{\ w\ } X_\infty \qquad \text{或} \qquad X_n \xrightarrow{\ d\ } X_\infty.
$$

分布函数族的收敛也记作 $F_n \Rightarrow F$（或对应概率测度 $\mu_n \Rightarrow \mu_\infty$）。

> **为什么一定要排除 $F$ 的间断点？**
> 考虑确定性序列 $X_n \equiv \frac{1}{n}$ 与 $X_\infty \equiv 0$。直觉上显然应该弱收敛，但分布函数为
> $$
> F_n(x) = \mathbf{1}_{[1/n,\infty)}(x), \qquad F(x) = \mathbf{1}_{[0,\infty)}(x).
> $$
> 在唯一间断点 $x=0$ 处，$F_n(0) = 0$ 恒不收敛于 $F(0) = 1$！而对一切 $x \ne 0$ 都有 $F_n(x) \to F(x)$。跳过极限分布的跳跃点，正是为了允许概率质量在极限处“轻轻贴上边界”。

**例 1（简单随机游走）**　由 [[22-De-Moivre-Laplace定理与局部中心极限定理]]，对简单对称随机游走 $(S_n)$，有

$$
\frac{S_n}{\sqrt{n}} \xrightarrow{\ w\ } Y, \qquad Y \sim N(0,1).
$$

**例 2（几何分布弱收敛于指数分布）**　单次独立试验成功概率为 $p \in (0,1)$，记 $X_p$ 为首次成功所需的试验次数，即 $X_p \sim \mathrm{Geo}(p)$：$P(X_p = n) = (1-p)^{n-1}p$（$n=1,2,\dots$）。则当 $p \downarrow 0$ 时，

$$
p X_p \xrightarrow{\ w\ } Y, \qquad Y \sim \mathrm{Exp}(1).
$$

**证明**　对任意 $x < 0$，$P(p X_p \le x) = 0 = P(Y \le x)$。对任意 $x \ge 0$，计算尾概率：

$$
P(p X_p > x)
= \sum_{n > x/p} P(X_p = n)
= \sum_{n = \lfloor x/p \rfloor + 1}^{\infty} (1-p)^{n-1} p
= (1-p)^{\lfloor x/p \rfloor}.
$$

利用 $p \downarrow 0$ 时 $\lfloor x/p \rfloor \ln(1-p) = \lfloor x/p \rfloor (-p + O(p^2)) \to -x$，得

$$
P(p X_p > x) \longrightarrow e^{-x}, \qquad \text{即} \qquad P(p X_p \le x) \longrightarrow 1 - e^{-x} = P(Y \le x).
$$

（对照 [[21-习题与作业汇总解析]] 1.2 中 $x_n \sim \mathrm{Geo}(p/n) \implies x_n/n \xrightarrow{d} \mathrm{Exp}(p)$，完全同构。）$\square$

---

## 23.2 Skorokhod 表示定理

很多时候，弱收敛难在“变量不在同一个概率空间上”，不能直接对样本 $\omega$ 取极限，也不能套用控制收敛定理。Skorokhod 表示定理直接把问题搬到统一的单位区间 $\Omega = (0,1)$ 上！

**定理 3.2.8（Skorokhod 表示定理）**　若 $F_n \Rightarrow F_\infty$，则存在定义在同一概率空间上的随机变量 $Y_n$（$1 \le n \le \infty$），使得每个 $Y_n$ 的分布函数恰为 $F_n$，且

$$
Y_n \longrightarrow Y_\infty \quad \text{a.s.}
$$

![[fig-23-1-Skorokhod广义逆与折线夹逼.png]]

> **图解**：左图展示分布函数 $F(y)$ 与其广义逆 $F^{-1}(u)$ 的几何对应——$F$ 的**跳跃**变成 $F^{-1}$ 的**平台**（连续），而 $F$ 的**平台**变成 $F^{-1}$ 的**跳跃**（间断点，至多可数）；右图为下文定理 3.2.9 逆向证明中用到的折线夹逼函数 $g_{x,\varepsilon}(y)$。

### 完整证明（含讲义 p.7 小笔误勘误）

取 $\Omega = (0,1)$ 配备 Borel $\sigma$-代数和 Lebesgue 测度，令 $U(\omega) = \omega$，则 $U \sim U(0,1)$。对任意分布函数 $F$，定义其**广义逆函数（分位数函数）**：

$$
F^{-1}(u) := \inf\{y \in \mathbb{R} : F(y) \ge u\}, \qquad u \in (0,1).
$$

先严格证明它的三条基本性质：

1. **核心等价关系**：对任意 $u \in (0,1)$ 与 $y \in \mathbb{R}$，
   $$
   F(y) \ge u \iff y \ge F^{-1}(u).
   $$
   - （$\Rightarrow$）若 $F(y) \ge u$，则 $y$ 在集合 $A_u = \{z : F(z)\ge u\}$ 内，自然 $y \ge \inf A_u = F^{-1}(u)$。
   - （$\Leftarrow$）若 $y \ge F^{-1}(u)$，按 $\inf$ 定义存在序列 $z_k \in A_u$ 满足 $z_k \downarrow F^{-1}(u)$。由 $F$ **右连续**，$F(F^{-1}(u)) = \lim_{k\to\infty} F(z_k) \ge u$；再由 $F$ 单调不减，$F(y) \ge F(F^{-1}(u)) \ge u$。

2. **单调与左连续**：$F^{-1}$ 显然单调不减。若 $u_k \uparrow u$，则 $F^{-1}(u_k) \le F^{-1}(u)$ 且极限 $L := \lim_k F^{-1}(u_k) \le F^{-1}(u)$。另一方面由性质 1 有 $F(L) \ge F(F^{-1}(u_k)) \ge u_k$ 对所有 $k$ 成立，令 $k\to\infty$ 得 $F(L) \ge u$，再用性质 1 得 $L \ge F^{-1}(u)$。故 $L = F^{-1}(u)$，即 $F^{-1}$ 左连续。

3. **构造同分布变量**：令 $Y_n = F_n^{-1}(U)$（$1 \le n \le \infty$）。由性质 1，
   $$
   P(Y_n \le x) = P\big(F_n^{-1}(U) \le x\big) = P\big(U \le F_n(x)\big) = F_n(x).
   $$
   同理 $Y_\infty := F_\infty^{-1}(U)$ 的分布函数恰为 $F_\infty$。

4. **几乎必然收敛**：记 $C(F_\infty^{-1})$ 为 **$F_\infty^{-1}$ 的连续点集**。因为 $F_\infty^{-1}$ 是 $(0,1)$ 上的单调函数，其间断点集至多可数，故 Lebesgue 测度为零，即 $P\big(U \in C(F_\infty^{-1})\big) = 1$。

   > **勘误提醒（讲义 p.7）**：讲义手写证明中写成了 $U \in C(F)$（把 $F^{-1}$ 误写成了 $F$）。**正确条件是 $u \in C(F_\infty^{-1})$**！事实上，如果 $F_\infty$ 有一个高度为 $u_0$ 的水平平台 $[a, b]$（$a<b$），那么 $u_0$ 处 $F_\infty^{-1}$ 发生跳跃（$F_\infty^{-1}(u_0)=a < b=F_\infty^{-1}(u_0+)$），此时即使 $F_n \Rightarrow F_\infty$，$F_n^{-1}(u_0)$ 也未必收敛到 $F_\infty^{-1}(u_0)$；而 $F_\infty$ 的连续点集是实轴 $\mathbb{R}$ 的子集，本身不能直接拿来写 $U \in C(F)$（$U$ 取值在 $(0,1)$ 中）。

   下面验证：若 $u \in (0,1)$ 是 $F_\infty^{-1}$ 的连续点，则 $F_n^{-1}(u) \to F_\infty^{-1}(u)$。
   - **下极限**：任取 $\varepsilon > 0$。由于 $F_\infty$ 的连续点在 $\mathbb{R}$ 中稠密（间断点至多可数），可在 $(F_\infty^{-1}(u)-\varepsilon, F_\infty^{-1}(u))$ 内取一个 $F_\infty$ 的连续点 $y_1$。因 $y_1 < F_\infty^{-1}(u)$，由性质 1 知 $F_\infty(y_1) < u$。再由 $F_n(y_1) \to F_\infty(y_1) < u$，充分大的 $n$ 必有 $F_n(y_1) < u$，从而 $F_n^{-1}(u) > y_1 > F_\infty^{-1}(u) - \varepsilon$。故 $\liminf_n F_n^{-1}(u) \ge F_\infty^{-1}(u) - \varepsilon$。
   - **上极限**：任取 $\varepsilon > 0$。因 $F_\infty^{-1}$ 在 $u$ 处连续，存在 $\delta > 0$ 使 $F_\infty^{-1}(u+\delta) < F_\infty^{-1}(u) + \varepsilon$。在 $(F_\infty^{-1}(u+\delta), F_\infty^{-1}(u)+\varepsilon)$ 内取一个 $F_\infty$ 的连续点 $y_2$（若 $F_\infty^{-1}(u+\delta)$ 接近左端，可取大于 $F_\infty^{-1}(u+\delta)$ 且小于 $F_\infty^{-1}(u)+\varepsilon$ 的连续点）。由性质 1 知 $F_\infty(y_2) \ge u+\delta > u$。再由 $F_n(y_2) \to F_\infty(y_2) > u$，充分大的 $n$ 必有 $F_n(y_2) \ge u$，从而 $F_n^{-1}(u) \le y_2 < F_\infty^{-1}(u) + \varepsilon$。故 $\limsup_n F_n^{-1}(u) \le F_\infty^{-1}(u) + \varepsilon$。

   （实际上上述上极限甚至只需用 $u' = u+\delta$；对任意 $u$，只需利用连续性 $F_\infty^{-1}(u+) = F_\infty^{-1}(u)$！）由 $\varepsilon>0$ 任意，得 $\lim_{n\to\infty} F_n^{-1}(u) = F_\infty^{-1}(u)$。

   最终，记 $A = \{\lim_{n\to\infty} F_n^{-1}(U) = F_\infty^{-1}(U)\}$，则

   $$
   P(A) \ge P\big(A \cap \{U \in C(F_\infty^{-1})\}\big) = P\big(U \in C(F_\infty^{-1})\big) = 1. \qquad \square
   $$

---

## 23.3 弱收敛的有界连续函数刻画

**定理 3.2.9**　$X_n \Rightarrow X_\infty$ 当且仅当对**每一个有界连续函数** $g: \mathbb{R} \to \mathbb{R}$，都有

$$
E[g(X_n)] \longrightarrow E[g(X_\infty)].
$$

> **战略意义（讲义 p.8 高亮）**：用分布函数 $F_n(x) \to F(x)$ 定义弱收敛依赖实轴的“全序 $\le$”，搬不到高维空间 $\mathbb{R}^d$、函数空间 $C[0,1]$ 或一般拓扑空间上。而 **$E[g(X_n)] \to E[g(X_\infty)]$（$\forall g\in C_b$）在任何拓扑空间上都有意义**，因此成为弱收敛的普适定义！

**证明**

**（$\Rightarrow$）** 设 $X_n \Rightarrow X_\infty$。由 Skorokhod 表示定理（定理 3.2.8），存在 $Y_n \stackrel{d}{=} X_n$（$1\le n\le\infty$）满足 $Y_n \to Y_\infty$ a.s.。因 $g$ 连续，故 $g(Y_n) \to g(Y_\infty)$ a.s.；因 $g$ 有界（设 $|g|\le M$），由控制收敛定理（[[07-积分的性质与收敛定理]]）：

$$
E[g(X_n)] = E[g(Y_n)] \longrightarrow E[g(Y_\infty)] = E[g(X_\infty)].
$$

**（$\Leftarrow$）** 设对所有 $g \in C_b(\mathbb{R})$ 有 $E[g(X_n)] \to E[g(X_\infty)]$。任取 $x \in \mathbb{R}$ 为 $F_\infty$ 的连续点，任取 $\varepsilon > 0$。构造如图 23-1 右侧所示的**有界连续折线函数** $g_{x,\varepsilon}$：

$$
g_{x,\varepsilon}(y) :=
\begin{cases}
1, & y \le x, \\
1 - \dfrac{y - x}{\varepsilon}, & x < y < x + \varepsilon, \\
0, & y \ge x + \varepsilon.
\end{cases}
$$

显然 $g_{x,\varepsilon} \in C_b(\mathbb{R})$，且逐点满足夹逼不等式：

$$
\mathbf{1}_{(-\infty,\,x]}(y) \le g_{x,\varepsilon}(y) \le \mathbf{1}_{(-\infty,\,x+\varepsilon]}(y).
$$

- **上界**：
  $$
  \limsup_{n\to\infty} P(X_n \le x)
  \le \limsup_{n\to\infty} E[g_{x,\varepsilon}(X_n)]
  = E[g_{x,\varepsilon}(X_\infty)]
  \le P(X_\infty \le x + \varepsilon).
  $$
  令 $\varepsilon \downarrow 0$，由 $F_\infty$ 右连续得 $\limsup_{n\to\infty} F_n(x) \le F_\infty(x)$。

- **下界**：把 $g_{x,\varepsilon}$ 向左平移 $\varepsilon$ 得到 $g_{x-\varepsilon,\varepsilon}$，满足 $\mathbf{1}_{(-\infty,x-\varepsilon]} \le g_{x-\varepsilon,\varepsilon} \le \mathbf{1}_{(-\infty,x]}$。于是
  $$
  \liminf_{n\to\infty} P(X_n \le x)
  \ge \liminf_{n\to\infty} E[g_{x-\varepsilon,\varepsilon}(X_n)]
  = E[g_{x-\varepsilon,\varepsilon}(X_\infty)]
  \ge P(X_\infty \le x - \varepsilon).
  $$
  令 $\varepsilon \downarrow 0$，得 $\liminf_{n\to\infty} F_n(x) \ge F_\infty(x-)$。

因为 $x$ 是 $F_\infty$ 的连续点，$F_\infty(x-) = F_\infty(x)$，上下界夹逼即得 $\lim_{n\to\infty} F_n(x) = F_\infty(x)$。$\square$

---

## 23.4 Scheffé 引理

当随机变量都带有概率密度函数时，**密度逐点收敛**是一个极其好验证的条件，而且它能推出远强于弱收敛的**全变差收敛（Total Variation convergence）**！

**引理（Scheffé 引理）**　设随机变量序列 $\{X_n\}_{1\le n\le\infty}$ 分别具有概率密度函数 $f_n$（$1\le n\le\infty$）。若对几乎所有 $x \in \mathbb{R}$ 都有 $f_n(x) \to f_\infty(x)$，则

$$
\int_{\mathbb{R}} |f_n(x) - f_\infty(x)|\,dx \longrightarrow 0,
$$

特别地，对所有 Borel 集 $B \in \mathcal{B}$ 一致成立

$$
\sup_{B\in\mathcal{B}} |P(X_n \in B) - P(X_\infty \in B)| \longrightarrow 0,
$$

从而 $X_n \xrightarrow{\ w\ } X_\infty$。

**证明**　由于密度积分为 $1$，有 $\int (f_\infty - f_n)\,dx = 1 - 1 = 0$。把被积函数拆成正负部 $(f_\infty - f_n)^+ - (f_\infty - f_n)^-$，得

$$
\int_{\mathbb{R}} (f_\infty(x) - f_n(x))^+\,dx = \int_{\mathbb{R}} (f_\infty(x) - f_n(x))^-\,dx.
$$

于是

$$
\int_{\mathbb{R}} |f_n(x) - f_\infty(x)|\,dx
= \int_{\mathbb{R}} (f_\infty - f_n)^+\,dx + \int_{\mathbb{R}} (f_\infty - f_n)^-\,dx
= 2 \int_{\mathbb{R}} (f_\infty(x) - f_n(x))^+\,dx.
$$

注意到非负函数 $h_n(x) := (f_\infty(x) - f_n(x))^+$ 满足：
- 逐点（a.e.）收敛：$h_n(x) \to 0$；
- 被可积函数控制：$0 \le h_n(x) \le f_\infty(x)$（因为 $f_n(x) \ge 0$），而 $\int f_\infty(x)\,dx = 1 < \infty$。

由控制收敛定理（DCT）立刻得 $\int (f_\infty - f_n)^+\,dx \to 0$，从而 $\int |f_n - f_\infty|\,dx \to 0$。最后对任意 $B \in \mathcal{B}$：

$$
\left|\int_B f_n(x)\,dx - \int_B f_\infty(x)\,dx\right| \le \int_B |f_n(x) - f_\infty(x)|\,dx \le \int_{\mathbb{R}} |f_n(x) - f_\infty(x)|\,dx \longrightarrow 0. \qquad \square
$$

> **补充：为什么“控制”只靠 $f_\infty$ 就够了？**
> 直接对 $|f_n - f_\infty|$ 用 DCT 是不行的（$f_n$ 的峰值可能越来越高，找不到统一的支配函数）。Scheffé 的巧思是利用 $\int f_n = \int f_\infty$ 把“可能冲天”的 $(f_n - f_\infty)^+$ 面积等量替换成“永远被 $f_\infty$ 压住”的 $(f_\infty - f_n)^+$ 面积（见图 23-2 右）！另外，精确的全变差距离为
> $$
> d_{\mathrm{TV}}(\mu_n, \mu_\infty) := \sup_{B\in\mathcal{B}} |\mu_n(B) - \mu_\infty(B)| = \frac{1}{2}\int_{\mathbb{R}} |f_n - f_\infty|\,dx = \int_{\mathbb{R}} (f_\infty - f_n)^+\,dx.
> $$
> 顺带提醒：**逆命题不成立**！例如 $f_n(x) = 1 + \sin(2\pi n x)$（$x\in[0,1]$）弱收敛于 $U[0,1]$（$f_\infty \equiv 1$），但 $f_n$ 几乎处处不收敛，全变差距离也恒不为 $0$。

---

## 23.5 连续映射定理（Continuous Mapping Theorem）

**定理 3.2.10（连续映射定理）**　设 $g: \mathbb{R} \to \mathbb{R}$ 为 Borel 可测函数，记其不连续点集为

$$
D_g := \{x \in \mathbb{R} : g \text{ 在 } x \text{ 处不连续}\}.
$$

若 $X_n \Rightarrow X_\infty$ 且 $P(X_\infty \in D_g) = 0$，则

$$
g(X_n) \Longrightarrow g(X_\infty).
$$

若此外 $g$ 还有界，则 $E[g(X_n)] \to E[g(X_\infty)]$。

**证明**　先说明 $P(X_\infty \in D_g)$ 是有意义的（即讲义 p.10 Remark：**$D_g$ 是 Borel 可测集**）。对每个 $x \in \mathbb{R}$ 定义 $g$ 在 $x$ 处的**振幅（oscillation）**：

$$
\omega_g(x) := \inf_{\delta > 0} \sup_{y,z \in (x-\delta, x+\delta)} |g(y) - g(z)|.
$$

显然 $g$ 在 $x$ 处不连续 $\iff \omega_g(x) > 0$。于是

$$
D_g = \bigcup_{k=1}^{\infty} A_k, \qquad A_k := \Big\{x \in \mathbb{R} : \omega_g(x) \ge \frac{1}{k}\Big\}.
$$

验证每个 $A_k$ 是**闭集**：若 $x \notin A_k$，即 $\omega_g(x) < 1/k$，则存在 $\delta > 0$ 使 $g$ 在开区间 $(x-\delta, x+\delta)$ 上的振幅小于 $1/k$；该开区间内每个点 $x'$ 取更小邻域都仍含于 $(x-\delta, x+\delta)$，故 $\omega_g(x') < 1/k$，即 $(x-\delta, x+\delta) \subseteq A_k^c$。因此 $A_k^c$ 开，$A_k$ 闭。故 $D_g$ 是可数个闭集之并（即 **$F_\sigma$ 集**），从而一定是 Borel 可测集！

（同样论证对一般度量空间之间的映射 $g: (S, d_S) \to (T, d_T)$ 照样成立。）

再证结论：由 Skorokhod 表示定理取 $Y_n \stackrel{d}{=} X_n$（$1\le n\le\infty$）使 $Y_n \to Y_\infty$ a.s.。在事件 $\{Y_n \to Y_\infty\} \cap \{Y_\infty \notin D_g\}$（概率为 $1$）上，$g$ 在 $Y_\infty(\omega)$ 处连续，故 $g(Y_n(\omega)) \to g(Y_\infty(\omega))$。即 $g(Y_n) \to g(Y_\infty)$ a.s.。对任意有界连续函数 $h$，由 DCT 得

$$
E[h(g(X_n))] = E[h(g(Y_n))] \longrightarrow E[h(g(Y_\infty))] = E[h(g(X_\infty))],
$$

由定理 3.2.9 即知 $g(X_n) \Rightarrow g(X_\infty)$。若 $g$ 本身有界，再直接对 $g(Y_n) \to g(Y_\infty)$ 用 DCT 得 $E[g(X_n)] \to E[g(X_\infty)]$。$\square$

---

## 23.6 Portmanteau 定理

**定理 3.2.11（Portmanteau 定理）**　在 $\mathbb{R}$（乃至一般度量空间 $S$）上，以下四个命题等价：

- **(i)** $X_n \Longrightarrow X_\infty$；
- **(ii)** 对所有**开集** $G$，$\liminf_{n\to\infty} P(X_n \in G) \ge P(X_\infty \in G)$；
- **(iii)** 对所有**闭集** $K$，$\limsup_{n\to\infty} P(X_n \in K) \le P(X_\infty \in K)$；
- **(iv)** 对所有满足 $P(X_\infty \in \partial A) = 0$ 的 Borel 集 $A$（其中边界 $\partial A = \overline{A} \setminus A^\circ$），$\lim_{n\to\infty} P(X_n \in A) = P(X_\infty \in A)$。

![[fig-23-2-Portmanteau边界记忆与Scheffe示意图.png]]

> **秒记口诀（讲义 p.11 Remark）**：永远拿确定性序列 $X_n = x_n \to 0$ 试一下！
> - **开集** $G=(0,1)$：取 $x_n = 1/n \in G$，$0\notin G$，极限可以“从开集内部溜到边界外”，所以 $1 = \liminf P(X_n\in G) \ge P(X_\infty\in G) = 0$（**开集用 $\liminf$ 与 $\ge$**）。
> - **闭集** $K=[0,1]$：取 $x_n = -1/n \notin K$，$0\in K$，极限可以“从闭集外部撞到边界上”，所以 $0 = \limsup P(X_n\in K) \le P(X_\infty\in K) = 1$（**闭集用 $\limsup$ 与 $\le$**）。

### 完整证明（补充讲义略去的证明）

证明循环：$(i) \implies (iii) \iff (ii) \implies (iv) \implies (i)$。

- **$(ii) \iff (iii)$**：对开集 $G$ 取补集 $K = G^c$（闭集），用 $P(X_n \in G) = 1 - P(X_n \in K)$ 及 $\liminf(1-a_n) = 1 - \limsup a_n$ 即得等价。

- **$(i) \implies (iii)$**：设 $K$ 是闭集。对任意 $m \ge 1$，定义有界连续函数
  $$
  g_m(x) := \big(1 - m\,d(x, K)\big)^+,
  $$
  其中 $d(x, K) = \inf_{y\in K} |x-y|$ 是连续函数。因为 $K$ 是闭集，$x \in K \iff d(x, K) = 0$，故
  - $g_m \in C_b$ 且 $0 \le g_m \le 1$；
  - $\mathbf{1}_K(x) \le g_m(x)$ 对所有 $x$ 成立；
  - 当 $m\to\infty$ 时，$g_m(x) \downarrow \mathbf{1}_K(x)$（对所有 $x$ 逐点递减）。

  因此由定理 3.2.9：
  $$
  \limsup_{n\to\infty} P(X_n \in K)
  \le \limsup_{n\to\infty} E[g_m(X_n)]
  = E[g_m(X_\infty)].
  $$
  再令 $m\to\infty$，由 DCT（$0\le g_m\le 1$）得 $E[g_m(X_\infty)] \to P(X_\infty \in K)$，故 $(iii)$ 成立。

- **$(ii)+(iii) \implies (iv)$**：对任意 Borel 集 $A$，有 $A^\circ \subseteq A \subseteq \overline{A}$（$A^\circ$ 开、$\overline{A}$ 闭）。故
  $$
  \begin{aligned}
  P(X_\infty \in A^\circ)
  &\le \liminf_{n\to\infty} P(X_n \in A^\circ)
  \le \liminf_{n\to\infty} P(X_n \in A) \\
  &\le \limsup_{n\to\infty} P(X_n \in A)
  \le \limsup_{n\to\infty} P(X_n \in \overline{A})
  \le P(X_\infty \in \overline{A}).
  \end{aligned}
  $$
  若 $P(X_\infty \in \partial A) = P(X_\infty \in \overline{A} \setminus A^\circ) = 0$，则首尾两项相等且都等于 $P(X_\infty \in A)$，夹逼即得 $\lim_{n\to\infty} P(X_n \in A) = P(X_\infty \in A)$。

- **$(iv) \implies (i)$**：在 $\mathbb{R}$ 上，对任意 $F_\infty$ 的连续点 $x$，取 $A = (-\infty, x]$，其边界为 $\partial A = \{x\}$，满足 $P(X_\infty \in \partial A) = P(X_\infty = x) = 0$。由 $(iv)$ 直接得 $P(X_n \le x) \to P(X_\infty \le x)$。$\square$

---

## 23.7 随机向量的弱收敛与收敛关系全景

> 对应讲义 p.8 注 ② 与 p.18。

对 $d$ 维随机向量序列 $X^{(n)} = (X_1^{(n)}, \dots, X_d^{(n)}) \in \mathbb{R}^d$ 与 $X^{(\infty)} \in \mathbb{R}^d$：

**定义**　若对 $\mathbb{R}^d$ 上任意有界连续函数 $G \in C_b(\mathbb{R}^d)$，都有

$$
E\big[G(X^{(n)})\big] \longrightarrow E\big[G(X^{(\infty)})\big] \qquad (n \to \infty),
$$

则称 $X^{(n)}$ **弱收敛**于 $X^{(\infty)}$，记作 $X^{(n)} \xrightarrow{\ w\ } X^{(\infty)}$（或 $X^{(n)} \Rightarrow X^{(\infty)}$）。

> **补充**：在 $\mathbb{R}^d$ 上，这同样等价于“在联合分布函数 $F(x_1,\dots,x_d)$ 的所有连续点处有 $F_n(x_1,\dots,x_d) \to F(x_1,\dots,x_d)$”，也等价于 Portmanteau 定理 (ii)–(iv)。

**命题（依概率收敛蕴含弱收敛）**　在 $\mathbb{R}^d$（及一般度量空间）上，若 $X_n \xrightarrow{\ P\ } X$，则 $X_n \xrightarrow{\ w\ } X$。

**证明（利用子列判据，极简且无需分布函数）**　任取 $G \in C_b(\mathbb{R}^d)$（设 $|G| \le M$），要证数列 $a_n := E[G(X_n)]$ 收敛于 $a := E[G(X)]$。只需证：**$a_n$ 的任意子列 $\{a_{n_k}\}$ 都存在再子列 $\{a_{n_{k_j}}\}$ 收敛于 $a$**。

事实上，因 $X_{n_k} \xrightarrow{P} X$，由依概率收敛的子列性质（见 [[07-积分的性质与收敛定理]]），存在再子列 $X_{n_{k_j}} \xrightarrow{\text{a.s.}} X$。由 $G$ 连续且有界，DCT 立即给出 $E[G(X_{n_{k_j}})] \to E[G(X)]$。证毕。$\square$

*(注：另一种直接证法是固定 $\varepsilon>0$，取紧集 $K$ 使 $P(X\notin K)<\varepsilon$，$G$ 在 $K$ 的闭 $\delta$-邻域上一致连续，再按 $\{|X_n-X|\le\delta\}$ 与 $\{|X_n-X|>\delta\}$ 分拆估计。)*

### 各类收敛关系全景图

```mermaid
flowchart LR
    AS["几乎必然收敛 (a.s.)"] --> P["依概率收敛 (P)"]
    LP["L^p 收敛 (p >= 1)"] --> P
    TV["全变差收敛 (TV)"] --> W["弱收敛 / 依分布收敛 (w / d)"]
    P --> W
    W -. "极限为常数 c 时" .-> P
    W -. "一致可积 UI 时" .-> CONV["E[X_n] -> E[X]"]
    W -. "Skorokhod 换空间" .-> AS
```

> **易错提醒**：
> 1. 弱收敛与 $a.s.$、$L^p$、$P$ 最大的区别在于它只涉及**边际分布**，甚至不要求各 $X_n$ 在同一空间上；
> 2. 弱收敛**不能**自动推出均值收敛（反例：$X_n = n\cdot \mathbf{1}_{A_n}$，$P(A_n)=1/n$，则 $X_n \Rightarrow 0$ 但 $E[X_n] = 1 \not\to 0$）；
> 3. **联合弱收敛 $\implies$ 各分量弱收敛**（连续映射定理），但反之一般不成立（因为边际分布决定不了联合相关性）。
> 4. **Slutsky 定理（极好用补充）**：若 $X_n \Rightarrow X$ 且 $Y_n \xrightarrow{P} c$（常数 $c$），则 $(X_n, Y_n) \Rightarrow (X, c)$，进而 $X_n + Y_n \Rightarrow X + c$、$X_n Y_n \Rightarrow c X$（$c\ne 0$ 时 $X_n/Y_n \Rightarrow X/c$）。
