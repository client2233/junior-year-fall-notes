# 22 De Moivre–Laplace 定理与局部中心极限定理

> 系列（第 1 章 测度与概率）：[[01-测度与概率空间]] · [[02-测度的扩张]] · [[03-欧氏空间上的测度与可测函数]] · [[04-概率分布]] · [[05-期望与矩（直观）]] · [[06-可测函数的积分]] · [[07-积分的性质与收敛定理]] · [[08-期望（测度论）]] · [[09-乘积测度与Fubini定理]] · [[10-随机向量与联合分布]] · [[11-独立性]]
>
> 系列（第 2 章 大数律）：[[12-条件概率与初等条件期望]] · [[13-条件期望的公理化]] · [[14-随机过程与有限维分布]] · [[15-弱大数定律]] · [[16-弱大数律的应用]] · [[17-Borel-Cantelli与强大数定律]] · [[18-强大数律的应用]] · [[19-随机级数收敛]] · [[20-Kolmogorov0-1律]]
>
> 系列（第 3 章 中心极限定理与布朗运动，对应 Durrett Chapter 3）：[[22-De-Moivre-Laplace定理与局部中心极限定理]] · [[23-弱收敛、Skorokhod表示与等价刻画]] · [[24-特征函数、多维高斯向量与中心极限定理]] · [[25-连续时间随机过程、布朗运动定义与存在性]] · [[26-布朗运动的对称性、轨道性质与Markov性]] · [[27-第3章总览与勘误速查]]

大数律（第 2 章）告诉我们简单随机游走满足 $S_n / n \to 0$，它锁定了**一阶平均位置**；但在 $n$ 的尺度下，整条游走路径的随机波动被压成了零。要看清“涨落长什么样”，必须用更小的尺子——$\sqrt{n}$——去放大 $S_n$。

这一节从最经典的硬币模型（简单随机游走）出发，直接用 Stirling 公式算出 $S_{2n}/\sqrt{2n}$ 的极限分布是标准正态分布，并引出两个贯通全章的问题：

1. 这是**依分布收敛（弱收敛）**，而非逐点/几乎必然收敛；
2. **正态分布是否是普适极限（universal limit）**？换成任意有限方差的独立同分布变量，极限还是它吗？（答案是肯定的，见 [[24-特征函数、多维高斯向量与中心极限定理]]。）

![[fig-22-1-De-Moivre-Laplace与局部极限.png]]

> **图解**：左图展示 $S_{2n}/\sqrt{2n}$ 的归一化概率质量柱（柱高 = $P(S_{2n}=2k)/\Delta x$，其中相邻可能取值间距 $\Delta x = 2/\sqrt{2n}$）如何随着 $2n$ 增大贴合标准正态密度曲线 $\varphi(x)=\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$；右图是一条长度为 $10^4$ 的简单随机游走轨道，它大致落在 $\pm\sqrt{m}$（约 $68\%$）与 $\pm 2\sqrt{m}$（约 $95\%$）的扩散包络带内。

---

## 22.1 简单随机游走与 $\sqrt{n}$ 涨落尺度

设 $\{X_n\}_{n\ge 1}$ 独立同分布，且

$$
P(X_1 = 1) = P(X_1 = -1) = \frac{1}{2}.
$$

定义**一维简单对称随机游走**（simple symmetric random walk）：

$$
S_0 = 0, \qquad S_m = \sum_{j=1}^m X_j \quad (m \ge 1).
$$

它的均值与方差为

$$
E[S_m] = 0, \qquad \operatorname{Var}(S_m) = m \operatorname{Var}(X_1) = m.
$$

因此 $S_m$ 的标准差是 $\sqrt{m}$，只有除以 $\sqrt{m}$，序列 $S_m/\sqrt{m}$ 的方差才恒为 $1$，不会坍缩到 $0$（除以 $m$），也不会发散到 $\infty$（不除）。

**定理 3.1.3（De Moivre–Laplace 定理）**　对任意 $a < b$，当 $m \to \infty$ 时，

$$
P\Big(a \le \frac{S_m}{\sqrt{m}} \le b\Big) \longrightarrow \int_a^b \frac{1}{\sqrt{2\pi}}\,e^{-x^2/2}\,dx.
$$

> **注**
> 1. 这就是“$S_m / \sqrt{m}$ 弱收敛（依分布收敛）于标准正态分布 $N(0,1)$”的原始表述（下一篇 [[23-弱收敛、Skorokhod表示与等价刻画]] 会给出弱收敛的正式定义）。
> 2. 之所以 $S_m/\sqrt{m}$ **不可能**几乎必然收敛或依概率收敛，是因为 $S_m$ 会在正负两侧以 $\sqrt{m}$ 的振幅永远振荡（详见 [[26-布朗运动的对称性、轨道性质与Markov性]] 中对第 2 章练习 $\limsup S_n/\sqrt{n}=+\infty, \liminf S_n/\sqrt{n}=-\infty$ a.s. 的回顾）。

---

## 22.2 De Moivre–Laplace 定理的完整证明

先考虑偶数步 $m = 2n$。若前 $2n$ 步中有 $n+k$ 步取 $+1$、$n-k$ 步取 $-1$（$k\in\{-n,\dots,n\}$），则总位置为 $(n+k)-(n-k) = 2k$。因此

$$
P(S_{2n} = 2k) = \binom{2n}{n+k}\left(\frac{1}{2}\right)^{2n}, \qquad k = -n, \dots, n,
$$

而在奇数位置上 $P(S_{2n} = 2k+1) = 0$（奇偶周期性）。

### 预备引理

**引理（Stirling 公式）**　当 $n \to \infty$ 时，

$$
n! \sim n^n e^{-n} \sqrt{2\pi n},
$$

即两者之比趋于 $1$。

**引理 3.1.1**　若数列 $\{c_j\}, \{a_j\}$ 满足 $c_j \to 0$、$a_j \to \infty$ 且 $a_j c_j \to \lambda \in \mathbb{R}$（甚至 $\mathbb{C}$），则

$$
(1 + c_j)^{a_j} \longrightarrow e^\lambda.
$$

**证明**　取对数得 $a_j \ln(1 + c_j) = a_j c_j \cdot \frac{\ln(1+c_j)}{c_j}$。由于 $c_j \to 0$ 时 $\frac{\ln(1+c_j)}{c_j} \to 1$，故 $a_j \ln(1+c_j) \to \lambda$，再取指数即得。$\square$

### 第 1 步：用 Stirling 公式化简二项概率

固定闭区间 $[a,b]$。由前面的尺度分析，关心的是 $2k \asymp \sqrt{2n}$ 的区域。对任意 $x \in [a,b]$，令

$$
k = k_n(x) \quad \text{满足} \quad \frac{2k}{\sqrt{2n}} = x + O(n^{-1/2}),
$$

具体可取 $k = \big\lfloor \frac{x}{2}\sqrt{2n} \big\rfloor$。此时当 $n$ 足够大时，对所有 $x\in[a,b]$ 都有 $|k|/n = O(n^{-1/2}) < 1/2$，从而 $n+k \to \infty$、$n-k \to \infty$ **关于 $x\in[a,b]$ 一致成立**。

代入 Stirling 公式：

$$
\begin{aligned}
2^{-2n}\binom{2n}{n+k}
&= \frac{(2n)!\,2^{-2n}}{(n-k)!\,(n+k)!} \\
&\sim \frac{(2n)^{2n} e^{-2n} \sqrt{2\pi\cdot 2n}\cdot 2^{-2n}}{(n-k)^{n-k} e^{-(n-k)} \sqrt{2\pi(n-k)} \cdot (n+k)^{n+k} e^{-(n+k)} \sqrt{2\pi(n+k)}}.
\end{aligned}
$$

逐项消去：
- 指数因子：$e^{-2n}$ 与 $e^{-(n-k)} e^{-(n+k)} = e^{-2n}$ 完全抵消；
- 幂次因子：把分子 $(2n)^{2n}\cdot 2^{-2n} = n^{2n} = n^{n-k}\cdot n^{n+k}$ 分别除进分母，得
  $$
  \left(\frac{n-k}{n}\right)^{-(n-k)} \left(\frac{n+k}{n}\right)^{-(n+k)}
  = \left(1 - \frac{k}{n}\right)^{-n} \left(1 + \frac{k}{n}\right)^{-n} \left(1 - \frac{k}{n}\right)^k \left(1 + \frac{k}{n}\right)^{-k}
  = \left(1 - \frac{k^2}{n^2}\right)^{-n} \left(1 - \frac{k}{n}\right)^k \left(1 + \frac{k}{n}\right)^{-k};
  $$
- 根号因子：
  $$
  \frac{\sqrt{4\pi n}}{\sqrt{2\pi(n-k)}\sqrt{2\pi(n+k)}}
  = \frac{1}{\sqrt{\pi n}} \cdot \frac{1}{\sqrt{1 - k/n}\,\sqrt{1 + k/n}}
  = \frac{1}{\sqrt{\pi n}} \cdot \frac{1}{\sqrt{1 - k^2/n^2}}.
  $$

合起来得到：

$$
2^{-2n}\binom{2n}{n+k}
\sim \frac{1}{\sqrt{\pi n}} \cdot \frac{1}{\sqrt{1 - k^2/n^2}} \cdot \left(1 - \frac{k^2}{n^2}\right)^{-n} \left(1 - \frac{k}{n}\right)^k \left(1 + \frac{k}{n}\right)^{-k}.
$$

### 第 2 步：导出局部极限（local limit）

因为 $k = \lfloor \frac{x}{2}\sqrt{2n}\rfloor$，所以 $\frac{k}{\sqrt{n}} \to \frac{x}{\sqrt{2}}$，$\frac{k^2}{n} \to \frac{x^2}{2}$，$\frac{k}{n} \to 0$。逐项应用引理 3.1.1：

1. $\left(1 - \dfrac{k^2}{n^2}\right)^{-n}$：取 $c_n = -\frac{k^2}{n^2} \to 0$，$a_n = -n$，则 $a_n c_n = \frac{k^2}{n} \to \frac{x^2}{2}$，故极限为 $e^{x^2/2}$；
2. $\left(1 - \dfrac{k}{n}\right)^{k}$：取 $c_n = -\frac{k}{n} \to 0$，$a_n = k$，则 $a_n c_n = -\frac{k^2}{n} \to -\frac{x^2}{2}$，故极限为 $e^{-x^2/2}$；
3. $\left(1 + \dfrac{k}{n}\right)^{-k}$：取 $c_n = \frac{k}{n} \to 0$，$a_n = -k$，则 $a_n c_n = -\frac{k^2}{n} \to -\frac{x^2}{2}$，故极限为 $e^{-x^2/2}$；
4. $(1 - k^2/n^2)^{-1/2} \to 1$。

三个指数相乘：$e^{\frac{1}{2}x^2} \cdot e^{-\frac{1}{2}x^2} \cdot e^{-\frac{1}{2}x^2} = e^{-\frac{1}{2}x^2}$！因此得到著名的**局部极限公式**：

$$
P(S_{2n} = 2k) \sim \frac{1}{\sqrt{\pi n}}\,e^{-x^2/2}
\qquad \text{（其中 } 2k = x\sqrt{2n} + O(1) \text{）}.
$$

> **补充：为什么上面收敛关于 $x \in [a,b]$ 一致？**
> 只要用带余项的 Taylor 展开 $\ln(1+u) = u - \frac{u^2}{2} + O(|u|^3)$（$|u|\le 1/2$）即可严密验证：
> $$
> -(n+k)\ln\!\left(1+\frac{k}{n}\right) - (n-k)\ln\!\left(1-\frac{k}{n}\right)
> = -\frac{k^2}{n} + O\!\left(\frac{|k|^3}{n^2}\right)
> = -\frac{x^2}{2} + O(n^{-1/2}),
> $$
> 其中 $O(n^{-1/2})$ 的隐含常数只依赖 $M = \max(|a|,|b|)$。加上 Stirling 公式的相对误差也是 $O(1/(n\pm k)) = O(1/n)$，因此
> $$
> \sup_{x\in[a,b]} \left|\frac{\sqrt{2n}}{2}\,P\Big(S_{2n} = 2\Big\lfloor \frac{x}{2}\sqrt{2n}\Big\rfloor\Big) - \frac{1}{\sqrt{2\pi}} e^{-x^2/2}\right| \longrightarrow 0.
> $$
> 注意系数核对：$\frac{\sqrt{2n}}{2} \cdot \frac{1}{\sqrt{\pi n}} = \frac{1}{\sqrt{2\pi}}$，分毫不差！

### 第 3 步：Riemann 和化为积分

相邻两个可能取值 $\frac{2(k-1)}{\sqrt{2n}}$ 与 $\frac{2k}{\sqrt{2n}}$ 的间距为 $\Delta x = \frac{2}{\sqrt{2n}}$。于是

$$
P\Big(a < \frac{S_{2n}}{\sqrt{2n}} \le b\Big)
= \sum_{\frac{2k}{\sqrt{2n}} \in (a,b]} P(S_{2n} = 2k)
= \sum_{\frac{2k}{\sqrt{2n}} \in (a,b]} \left[\frac{\sqrt{2n}}{2}\,P(S_{2n} = 2k)\right] \cdot \frac{2}{\sqrt{2n}}.
$$

把每个格点值 $P(S_{2n}=2k)$ 摊平在区间 $\big[\frac{2k}{\sqrt{2n}}, \frac{2(k+1)}{\sqrt{2n}}\big)$ 上（宽度为 $\frac{2}{\sqrt{2n}}$），即得阶梯函数

$$
f_n(x) := \frac{\sqrt{2n}}{2}\,P\Big(S_{2n} = 2\Big\lfloor \frac{x}{2}\sqrt{2n}\Big\rfloor\Big).
$$

在区间 $[a,b]$ 的两端至多差 $1$ 个格点（每个格点概率不超过 $O(n^{-1/2}) \to 0$），故

$$
P\Big(a < \frac{S_{2n}}{\sqrt{2n}} \le b\Big)
= \int_a^b f_n(x)\,dx + o(1).
$$

由第 2 步的一致收敛性，$f_n(x) \rightrightarrows \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$ 在 $[a,b]$ 上成立，故

$$
P\Big(a < \frac{S_{2n}}{\sqrt{2n}} \le b\Big) \longrightarrow \int_a^b \frac{1}{\sqrt{2\pi}}\,e^{-x^2/2}\,dx.
$$

又由于单点概率 $P(S_{2n}/\sqrt{2n} = a) = O(n^{-1/2}) \to 0$，把左开区间 $(a,b]$ 换成闭区间 $[a,b]$ 极限不变。

### 第 4 步（补充）：奇数步 $m = 2n+1$ 的处理

讲义只证了偶数步，补上奇数步才算完整。注意到

$$
\frac{S_{2n+1}}{\sqrt{2n+1}}
= \sqrt{\frac{2n}{2n+1}}\,\frac{S_{2n}}{\sqrt{2n}} + \frac{X_{2n+1}}{\sqrt{2n+1}}.
$$

因为 $|X_{2n+1}| = 1$，所以 $\big|\frac{X_{2n+1}}{\sqrt{2n+1}}\big| = \frac{1}{\sqrt{2n+1}} \to 0$，且 $\sqrt{\frac{2n}{2n+1}} \to 1$。对任意 $\varepsilon > 0$，当 $n$ 足够大时，由放缩即可得

$$
P\Big(a+\varepsilon \le \frac{S_{2n}}{\sqrt{2n}} \le b-\varepsilon\Big)
\le P\Big(a \le \frac{S_{2n+1}}{\sqrt{2n+1}} \le b\Big)
\le P\Big(a-\varepsilon \le \frac{S_{2n}}{\sqrt{2n}} \le b+\varepsilon\Big).
$$

令 $n\to\infty$ 再令 $\varepsilon\downarrow 0$（正态积分关于端点连续），即得奇数步同样收敛到 $\int_a^b \frac{1}{\sqrt{2\pi}}e^{-x^2/2}dx$。$\square$

> **补充：一般 Bernoulli($p$) 情形（经典 De Moivre–Laplace）**
> 若 $Y_i \stackrel{\text{i.i.d.}}{\sim} \mathrm{Bernoulli}(p)$（$0<p<1$），记 $B_n = \sum_{i=1}^n Y_i \sim \mathrm{Bin}(n,p)$，则 $E[B_n]=np$、$\operatorname{Var}(B_n)=np(1-p)$。同理用 Stirling 公式可得
> $$
> P(B_n = k) \sim \frac{1}{\sqrt{2\pi np(1-p)}} \exp\!\left(-\frac{(k-np)^2}{2np(1-p)}\right),
> \qquad
> \frac{B_n - np}{\sqrt{np(1-p)}} \xrightarrow{\ w\ } N(0,1).
> $$
> 对称简单随机游走对应 $p=1/2$，且 $S_m = 2B_m - m$。

---

## 22.3 局部中心极限定理（Local Limit Theorem，选读）

> 对应 Durrett Section 3.5（讲义标记为选读）。

前面的 De Moivre–Laplace 定理不仅给出了“区间概率”的极限（积分形式），还在第 2 步顺手给出了“单点概率”的渐近公式（局部形式）：

$$
P(S_{2n} = 2k) \sim \frac{1}{\sqrt{\pi n}}\,e^{-x^2/2} = \frac{2}{\sqrt{2n}}\cdot \frac{1}{\sqrt{2\pi}}\,e^{-x^2/2}.
$$

把这个单点逼近推广到一般的整值随机游走，就是 **Gnedenko 局部中心极限定理**。

### 补充概念：格点分布与周期（span）

设 $X_1$ 取值于 $\mathbb{Z}$。我们称其分布 $\mu$ 的**最大跨度（span）**为最大的正整数 $h \ge 1$，使得存在 $a \in \mathbb{Z}$ 满足 $P(X_1 \in a + h\mathbb{Z}) = 1$：

- 若 $h = 1$，称 $\mu$ 是**非周期的（aperiodic / span 1）**；例如 $P(X_1 = 0) = P(X_1 = 1) = P(X_1 = -1) = 1/3$。
- 简单对称随机游走 $P(X_1 = \pm 1) = 1/2$ 满足 $X_1 \in 1 + 2\mathbb{Z}$，故其跨度 $h = 2$（周期为 $2$），所以 $S_{2n}$ 只落在偶数点上，公式中才多出一个因子 $h = 2$！

### 定理（Gnedenko 局部中心极限定理）

考虑一维随机游走 $S_n = \sum_{i=1}^n X_i$（$S_0 = 0$），其中 $\{X_i\}$ 独立同分布，满足 $E[X_1] = m$、$\operatorname{Var}(X_1) = \sigma^2 \in (0,\infty)$，且 $X_1$ 的分布 $\mu$ 支集在 $\mathbb{Z}$ 上并**非周期**（跨度 $h=1$）。记正态密度

$$
\gamma_\sigma(x) := \frac{1}{\sqrt{2\pi \sigma^2}}\,e^{-\frac{x^2}{2\sigma^2}},
$$

则有一致局部逼近：

$$
\lim_{n\to\infty}\,\sup_{x\in\mathbb{Z}}\left|\,n^{1/2}\,P(S_n = x) - \gamma_\sigma\!\left(\frac{x - nm}{\sqrt{n}}\right)\right| = 0,
$$

等价写成讲义中的形式：

$$
\sup_{x\in\mathbb{Z}}\,n^{1/2}\left|P(S_n = x) - n^{-1/2}\,\gamma_\sigma\!\left(\frac{x - nm}{\sqrt{n}}\right)\right| \longrightarrow 0.
$$

> **直观解释**
> 1. 均值 $nm$ 形成线性漂移线 $y = nm$，随机游走围绕这条斜线以 $\sigma\sqrt{n}$ 的宽度摆动（如讲义 p.4 蓝色锯齿与紫色直线示意图）。
> 2. 之所以要乘上 $n^{1/2}$ 再取 $\sup$，是因为中心处 $P(S_n = x)$ 本身就是 $O(n^{-1/2})$ 量级；如果不乘 $n^{1/2}$，单点概率直接趋于 $0$ 是平凡的。乘上之后相当于比较**相对主阶误差**。
> 3. **一般跨度 $h$ 的版本**：若 $X_1 \in a + h\mathbb{Z}$ 且 $h$ 最大，则 $S_n \in na + h\mathbb{Z}$，对 $x \in na + h\mathbb{Z}$ 把右边的密度项乘上跨度 $h$：
>    $$
>    \sup_{x\in na + h\mathbb{Z}} \left|\frac{\sqrt{n}}{h}\,P(S_n = x) - \gamma_\sigma\!\left(\frac{x - nm}{\sqrt{n}}\right)\right| \longrightarrow 0.
>    $$
>    代入简单对称随机游走（$m=0, \sigma=1, a=1, h=2, n\to 2n$），恰好精确还原 $P(S_{2n}=2k) \approx \frac{2}{\sqrt{2n}}\cdot \frac{1}{\sqrt{2\pi}} e^{-k^2/n} = \frac{1}{\sqrt{\pi n}} e^{-x^2/2}$！

### 局部极限 vs 普通中心极限定理

| 维度 | 普通 CLT（积分形式） | 局部 CLT（单点形式） |
|---|---|---|
| 结论 | $P(a \le \frac{S_n - nm}{\sigma\sqrt{n}} \le b) \to \int_a^b \varphi(x)dx$ | $P(S_n = x) = \frac{h}{\sqrt{n}}\gamma_\sigma(\frac{x-nm}{\sqrt{n}}) + o(n^{-1/2})$ |
| 所需条件 | 只需 $E[X_1]=m, \operatorname{Var}(X_1)=\sigma^2\in(0,\infty)$ | 还需分布类型条件（格点分布+跨度 $h$，或密度有界等） |
| 强度 | 弱收敛（不能推单点概率） | 更强（配合求和可推普通 CLT） |
| 常用工具 | 特征函数在 $t=0$ 附近的局部展开 | 特征函数在 $[-\pi,\pi]$ 全区间上的反演积分 |

> **关键启示**：普通 CLT 只控制特征函数在 $t=0$ 附近的 Taylor 展开，而局部 CLT 还要排除“多余的周期性尖峰”（这正是“非周期”在特征函数上的等价条件：$|\varphi(t)| < 1$ 对一切 $t \in (0, 2\pi)$ 成立）。
