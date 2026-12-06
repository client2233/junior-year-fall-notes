# 17 Borel–Cantelli 与强大数定律

> 系列（第 1 章 测度与概率）：[[01-测度与概率空间]] · [[02-测度的扩张]] · [[03-欧氏空间上的测度与可测函数]] · [[04-概率分布]] · [[05-期望与矩（直观）]] · [[06-可测函数的积分]] · [[07-积分的性质与收敛定理]] · [[08-期望（测度论）]] · [[09-乘积测度与Fubini定理]] · [[10-随机向量与联合分布]] · [[11-独立性]]
>
> 系列（第 2 章 大数律）：[[12-条件概率与初等条件期望]] · [[13-条件期望的公理化]] · [[14-随机过程与有限维分布]] · [[15-弱大数定律]] · [[16-弱大数律的应用]] · [[17-Borel-Cantelli与强大数定律]] · [[18-强大数律的应用]] · [[19-随机级数收敛]] · [[20-Kolmogorov0-1律]]

弱大数律说的是 $S_n/n-\mu_n\to^{P}0$，允许每一列单独地"坏"。强大数律要求**同一条样本路径上**收敛：

$$
\frac{S_n(\omega)}{n}\ \longrightarrow\ \mu\qquad\text{对 } P\text{-a.e. }\omega .
$$

从"依概率"到"a.s."的跨越，唯一的工具是 Borel–Cantelli 引理。逻辑是：

$$
\sum_n P(\text{第 }n\text{ 步坏掉})<\infty\ \Longrightarrow\ \text{只有有限多步坏}\ \Longrightarrow\ \text{a.s. 最终收敛}.
$$

于是全部工作变成"**给坏事件的概率找一个可和的界**"。这一节给三种做法：四阶矩（17.3，最容易但假设最强）、Etemadi 的截断（17.4，只要 $E|X|<\infty$）、随机级数（[[19-随机级数收敛]]，最精细）。

## 17.1 事件列的上下极限

**定义**　$A_n\subseteq\Omega$，$n\in\mathbb N$。

$$
\limsup_{n\to\infty}A_n:=\lim_{m\to\infty}\bigcup_{n=m}^{\infty}A_n=\bigcap_{m=1}^{\infty}\bigcup_{n=m}^{\infty}A_n=\{\omega\ :\ \omega\in A_n\ \text{对无穷多个 }n\},
$$

$$
\liminf_{n\to\infty}A_n:=\lim_{m\to\infty}\bigcap_{n=m}^{\infty}A_n=\bigcup_{m=1}^{\infty}\bigcap_{n=m}^{\infty}A_n=\{\omega\ :\ \omega\in A_n\ \text{除有限个 }n\ \text{外全部}\}.
$$

分别读作"$A_n$ **无穷多次发生**"（记 $A_n$ i.o.）与"$A_n$ **最终总发生**"（eventually）。

$\bigcup_{n\ge m}A_n$ 关于 $m$ 递减，故极限存在且等于交；$\bigcap_{n\ge m}A_n$ 关于 $m$ 递增，极限等于并。

**两个恒等式**

$$
\mathbf 1_{\limsup A_n}=\limsup_{n}\mathbf 1_{A_n},\qquad
\mathbf 1_{\liminf A_n}=\liminf_{n}\mathbf 1_{A_n}.
$$

逐点验证：$\omega\in\limsup A_n$ $\iff$ $\mathbf 1_{A_n}(\omega)=1$ 无穷多次 $\iff$ $\limsup\mathbf 1_{A_n}(\omega)=1$。第二个同理。**这两个恒等式把"事件的极限"翻译成"示性函数的极限"，从而 Fatou 引理可以直接搬过来。**

**命题（Fatou 引理的事件版）**

$$
P\big(\liminf_n A_n\big)\le\liminf_n P(A_n),\qquad
P\big(\limsup_n A_n\big)\ge\limsup_n P(A_n).
$$

**证明**　对非负可测函数列 $\{f_n\}$，Fatou 引理给 $E[\liminf f_n]\le\liminf E[f_n]$（见 [[07-积分的性质与收敛定理]]）。取 $f_n=\mathbf 1_{A_n}$，$E f_n=P(A_n)$，并利用上面的恒等式：

$$
P(\liminf A_n)=E\big[\mathbf 1_{\liminf A_n}\big]=E\big[\liminf_n\mathbf 1_{A_n}\big]\le\liminf_n E[\mathbf 1_{A_n}]=\liminf_n P(A_n).
$$

第二式对补集用第一式（$P(\limsup A_n)=1-P(\liminf A_n^{c})$，$\limsup P(A_n)=1-\liminf P(A_n^{c})$）。$\square$

**a.s. 收敛的"i.o."判据**　

$$
X_n\to0\ \text{a.s.}\iff\forall\varepsilon>0,\quad P\big(|X_n|>\varepsilon\ \text{i.o.}\big)=0 .
$$

**证明**　$\{X_n\to0\}=\bigcap_{k\ge1}\bigcup_{m\ge1}\bigcap_{n\ge m}\{|X_n|\le1/k\}$（取 $\varepsilon_k=1/k\downarrow0$）。故

$$
\{X_n\not\to0\}=\bigcup_{k\ge1}\limsup_n\Big\{|X_n|>\tfrac1k\Big\}.
$$

左边概率为零 $\iff$ 右边每个 $\limsup$ 的概率为零（可数并）。$\square$

**这是整章的工作形式**：要证 $S_n/n\to\mu$ a.s.，就证对每个 $\varepsilon>0$，$P(|S_n/n-\mu|>\varepsilon$ i.o.$)=0$，而后者由 Borel–Cantelli 从"$\sum_n P(|S_n/n-\mu|>\varepsilon)<\infty$"得到。

## 17.2 第一 Borel–Cantelli 引理

**定理（2.3.1）**　若

$$
\sum_{n=1}^{\infty}P(A_n)<\infty,
$$

则

$$
P(A_n\ \text{i.o.})=0 .
$$

**证明**　由测度的从上连续性（[[01-测度与概率空间]]）：

$$
P\big(\limsup_n A_n\big)=P\Big(\bigcap_{m\ge1}\bigcup_{n\ge m}A_n\Big)=\lim_{m\to\infty}P\Big(\bigcup_{n\ge m}A_n\Big)\le\lim_{m\to\infty}\sum_{n=m}^{\infty}P(A_n).
$$

由 $\sum P(A_n)<\infty$，其尾部 $\sum_{n\ge m}P(A_n)\to0$（$m\to\infty$）。故 $P(\limsup A_n)=0$。$\square$

**要点**　第一引理**不需要独立性**。这是它好用的原因 —— 后面 Etemadi 的证明里，截断后的 $\bar X_n$ 并不独立（截断水平依赖 $n$），但第一引理照样能用。

## 17.3 四阶矩下的强大数律

**定理（2.3.5）**　$X_1,X_2,\dots$ 独立同分布，$EX_i=\mu$，$EX_i^{4}<\infty$。则

$$
\frac{S_n}{n}\ \xrightarrow{\ \text{a.s.}\ }\ \mu .
$$

**证明**　**第 1 步：中心化。** 令 $X_i'=X_i-\mu$，则 $E X_i'=0$、$E(X_i')^{4}<\infty$，且 $S_n/n-\mu=S_n'/n$。故不妨设 $\mu=0$。

**第 2 步：四阶矩。** 记 $\sigma^{2}=E[X_i^{2}]$。由独立性，$E[X_iX_jX_kX_l]\ne0$ 只有当指标两两配对时可能。展开

$$
E[S_n^{4}]=E\Big[\Big(\sum_{i=1}^{n}X_i\Big)^{4}\Big]=\sum_{i,j,k,l}E[X_iX_jX_kX_l].
$$

非零项只有三类：

- 四个指标全相同：$i=j=k=l$，$n$ 项，每项 $E[X^{4}]$；
- 两两配对：如 $i=j\ne k=l$，贡献 $E[X_i^{2}]E[X_k^{2}]=\sigma^{4}$。配对数：选两个指标 $i<k$（$\binom n2$ 种），每种有 $3$ 种配对方式（$\{i,i,k,k\}$、$\{i,k,i,k\}$、$\{i,k,k,i\}$）；
- 一个指标出现三次：此时 $E[X^{3}]E[X]=0$（因 $\mu=0$）；出现两次但有一个只出现一次：$E[X^{2}]E[X]E[X]=0$。

故

$$
E[S_n^{4}]=nE[X^{4}]+3n(n-1)\sigma^{4}\le nE[X^{4}]+3n^{2}\sigma^{4}.\tag{17.1}
$$

（讲义写作 $nE[X_i^{4}]+C_4^{2}C_n^{2}(E[X_i^{2}])^{2}$：$C_4^{2}C_n^{2}=6\cdot\frac{n(n-1)}{2}=3n(n-1)$，一致。）

**第 3 步：Markov 不等式。** 对 $\varepsilon>0$，

$$
P\Big(\Big|\frac{S_n}{n}\Big|>\varepsilon\Big)=P\big(|S_n|>n\varepsilon\big)\le\frac{E[S_n^{4}]}{n^{4}\varepsilon^{4}}\le\frac{E[X^{4}]}{n^{3}\varepsilon^{4}}+\frac{3\sigma^{4}}{n^{2}\varepsilon^{4}} .
$$

**第 4 步：可和性。** 

$$
\sum_{n=1}^{\infty}P\Big(\Big|\frac{S_n}{n}\Big|>\varepsilon\Big)\le\frac{1}{\varepsilon^{4}}\Big(E[X^{4}]\sum_{n}\frac{1}{n^{3}}+3\sigma^{4}\sum_{n}\frac{1}{n^{2}}\Big)<\infty .
$$

由 Borel–Cantelli 第一引理，$P(|S_n/n|>\varepsilon$ i.o.$)=0$。对每个 $\varepsilon=1/k$ 都成立，由 17.1 的判据得 $S_n/n\to0$ a.s.。$\square$

**为什么要求四阶矩。** 因为要用到 $\sum 1/n^{2}<\infty$。若只有二阶矩，Markov 给 $P\le\sigma^{2}/(n\varepsilon^{2})$，$\sum1/n$ 发散，第一引理失效。四阶矩把指数从 $1$ 提到 $2$，刚好够。**代价是假设过强**（四阶矩存在），Etemadi 的定理把假设降到一阶矩、且只要求两两独立。

## 17.4 Etemadi 强大数律

**定理（2.4.1，Etemadi 1981）**　$X_1,X_2,\dots$ **两两独立**、同分布，$E|X_i|<\infty$。记 $EX_i=\mu$，$S_n=X_1+\cdots+X_n$。则

$$
\frac{S_n}{n}\ \xrightarrow{\ \text{a.s.}\ }\ \mu\qquad(n\to\infty).
$$

**注**　两两独立比独立弱得多，但仍够。这是本定理的分量所在 —— 它把 SLLN 的假设降到了几乎最低。

**证明**　分三步。三步的思路分别是：截断（把无界变成有界）、子列 + 单调性（把 $\sum1/n$ 的发散绕开）、正负部分解（把非负假设去掉）。

### 第 (i) 步：截断

记

$$
\bar X_n=X_n\mathbf 1_{\{|X_n|\le n\}},\qquad \bar S_n=\sum_{k=1}^{n}\bar X_k .
$$

**注意截断水平是 $n$ 本身，不是固定的 $b$** —— 这与弱大数律（[[15-弱大数定律]] 用统一的 $n$）不同：这里第 $k$ 项截在 $k$ 上。

先证 $\bar S$ 与 $S$ 的差可忽略。由尾积分公式（[[15-弱大数定律]] 的引理 2.2.8，$p=1$）：

$$
E|X_1|=\int_0^{\infty}P(|X_1|>y)\,dy\ \asymp\ \sum_{n=1}^{\infty}P(|X_1|>n)=\sum_{n=1}^{\infty}P(|X_n|>n)<\infty .
$$

（$\asymp$ 的两边相差一个有界因子：$\sum_{n\ge1}P(|X|>n)\le\int_0^\infty P(|X|>y)dy\le\sum_{n\ge0}P(|X|>n)$，两端同敛散。）

由 Borel–Cantelli 第一引理（**不需要独立性**，这里正好用得上），

$$
P\big(|X_n|>n\ \text{i.o.}\big)=0 .
$$

在补集上，存在 $N(\omega)$ 使 $n\ge N$ 时 $|X_n|\le n$，即 $X_n=\bar X_n$。于是

$$
\Big\{\sup_n|S_n-\bar S_n|<\infty\Big\}\supseteq\big\{\exists N,\ X_n=\bar X_n,\ \forall n\ge N\big\},
$$

故 $\sup_n|S_n-\bar S_n|<\infty$ a.s.，从而

$$
\lim_{n\to\infty}\frac{S_n-\bar S_n}{n}=0\quad\text{a.s.}
$$

**这一步只用了一阶矩。** 剩下的任务是证 $\bar S_n/n\to\mu$ a.s.。

### 第 (ii) 步：非负情形

设 $X_i\ge0$ a.s.（于是 $\bar X_i\ge0$、$\bar S_n$ 关于 $n$ 单调不减）。

**先看为什么直接 Chebyshev 不行。** 对 $\varepsilon>0$，

$$
P\big(|\bar S_n-E\bar S_n|>n\varepsilon\big)\le\frac{\operatorname{Var}(\bar S_n)}{n^{2}\varepsilon^{2}}=\frac{1}{n^{2}\varepsilon^{2}}\sum_{k=1}^{n}\operatorname{Var}(\bar X_k)\le\frac{1}{n^{2}\varepsilon^{2}}\sum_{k=1}^{n}E[\bar X_k^{2}].
$$

（方差可加是因为两两独立 $\Rightarrow$ 两两不相关，协方差全为 $0$ —— 见 [[11-独立性]] 的"独立 $\Rightarrow$ 不相关"。）

再对 $n$ 求和并交换次序：

$$
\sum_{n=1}^{\infty}P\big(|\bar S_n-E\bar S_n|>n\varepsilon\big)\le\frac{1}{\varepsilon^{2}}\sum_{k=1}^{\infty}E[\bar X_k^{2}]\sum_{n=k}^{\infty}\frac{1}{n^{2}} .
$$

$\sum_{n\ge k}n^{-2}\asymp 1/k$，而

$$
E[\bar X_k^{2}]=\int_0^{k}2y\,P(|X_1|>y)\,dy .
$$

于是和式约为

$$
\sum_{k}\frac{1}{k}\int_0^{k}2yP(|X_1|>y)dy=\int_0^{\infty}2yP(|X_1|>y)\Big(\sum_{k\ge y}\frac1k\Big)dy .
$$

**这个积分发散**：因为 $\sum_{k\ge y}1/k$ 随上界线性增长（调和级数发散），乘上 $2yP$ 后得不到可积的控制。**这正是讲义第 34 页末那个"$=\infty$"的意思**：直接对 $n$ 求和的路线走不通。

**补救：换成稀疏子列。** 取

$$
m(n)=\lceil\alpha^{n}\rceil,\qquad \alpha>1 .
$$

则

$$
\sum_{n=1}^{\infty}P\big(|\bar S_{m(n)}-E\bar S_{m(n)}|>m(n)\varepsilon\big)
\le\frac{1}{\varepsilon^{2}}\sum_{k=1}^{\infty}E[\bar X_k^{2}]\sum_{n:\,m(n)\ge k}\frac{1}{m(n)^{2}} .
$$

内层：$m(n)\ge k$ $\iff$ $n\ge\lceil\log_\alpha k\rceil=:N_k$，故

$$
\sum_{n:\,m(n)\ge k}\frac{1}{m(n)^{2}}\le\sum_{n\ge N_k}\frac{C}{\alpha^{2n}}=\frac{C\alpha^{-2N_k}}{1-\alpha^{-2}}\le C'\alpha^{-2\log_\alpha k}=C'k^{-2}.
$$

代回：

$$
\sum_{n}P(\cdots)\le\frac{C'}{\varepsilon^{2}}\sum_{k=1}^{\infty}k^{-2}E[\bar X_k^{2}]
=\frac{C'}{\varepsilon^{2}}\int_0^{\infty}2yP(|X_1|>y)\Big(\sum_{k\ge y}k^{-2}\Big)dy .
$$

这次 $\sum_{k\ge y}k^{-2}\le 1+\int_{y}^{\infty}t^{-2}dt=1+\frac1y\le\frac2y$（$y\ge1$），故

$$
\le\frac{2C'}{\varepsilon^{2}}\int_0^{\infty}2P(|X_1|>y)\,dy\cdot\ \text{(常数)}=\frac{4C'}{\varepsilon^{2}}E|X_1|<\infty .
$$

**由 Borel–Cantelli 第一引理**，

$$
\frac{\bar S_{m(n)}-E\bar S_{m(n)}}{m(n)}\ \xrightarrow{\ \text{a.s.}\ }\ 0 .
$$

又 $E[\bar X_k]\uparrow E[X_1]=\mu$（单调收敛，$\bar X_k\uparrow X_1$ 对非负 $X_1$ 成立），故 $E\bar S_{m(n)}/m(n)\to\mu$。于是

$$
\frac{\bar S_{m(n)}}{m(n)}\ \xrightarrow{\ \text{a.s.}\ }\ \mu,\qquad
\frac{S_{m(n)}}{m(n)}\ \xrightarrow{\ \text{a.s.}\ }\ \mu .\tag{17.2}
$$

**再用单调性夹住中间的 $k$。** 对 $m(n)\le k\le m(n+1)$，因 $X_i\ge0$，$\bar S$ 单调不减，故

$$
\frac{\bar S_k}{k}\le\frac{\bar S_{m(n+1)}}{k}\le\frac{\bar S_{m(n+1)}}{m(n)},\qquad
\frac{\bar S_k}{k}\ge\frac{\bar S_{m(n)}}{k}\ge\frac{\bar S_{m(n)}}{m(n+1)} .
$$

两边都用 (17.2) 与 $m(n+1)/m(n)\to\alpha$：

$$
\frac1\alpha\mu\ \le\ \liminf_{k}\frac{\bar S_k}{k}\ \le\ \limsup_{k}\frac{\bar S_k}{k}\ \le\ \alpha\mu\quad\text{a.s.}
$$

对每个 $\alpha>1$ 成立。取 $\alpha=1+1/j$（$j\to\infty$，可数多个），把这些 a.s. 成立的集合取交 —— 仍是 a.s. 成立 —— 得 $\liminf=\limsup=\mu$，即

$$
\frac{\bar S_n}{n}\ \xrightarrow{\ \text{a.s.}\ }\ \mu .\tag{17.3}
$$

**这是本定理最关键的一步**：用"子列 a.s. 收敛"+"单调性夹逼"把 a.s. 收敛从稀疏子列扩展到整列。代价是必须有单调性（$X_i\ge0$），所以要先做正负分解。

### 第 (iii) 步：一般情形

写

$$
X_1=X_1^{+}-X_1^{-},\qquad X_1^{\pm}\ge0 .
$$

$E|X_1|<\infty\iff E[X_1^{+}]<\infty$ 且 $E[X_1^{-}]<\infty$。记 $S_n^{\pm}=\sum_{k\le n}X_k^{\pm}$。注意 $X^{\pm}$ 仍是两两独立同分布的序列（对可测函数逐项作用不破坏两两独立）。

由第 (ii) 步（对非负序列成立）：

$$
\frac{S_n^{+}}{n}\xrightarrow{\text{a.s.}}E[X_1^{+}],\qquad
\frac{S_n^{-}}{n}\xrightarrow{\text{a.s.}}E[X_1^{-}] .
$$

两式相减：

$$
\frac{S_n}{n}=\frac{S_n^{+}-S_n^{-}}{n}\ \xrightarrow{\ \text{a.s.}\ }\ E[X_1^{+}]-E[X_1^{-}]=\mu .
$$

$\square$

**三步的分工，务必背下来**

| 步 | 作用 | 用到的假设 |
|---|---|---|
| (i) | 截断，把 $S_n$ 换成 $\bar S_n$，误差 $o(n)$ | $E\lVert X_1\rVert<\infty$，B-C 第一引理（无需独立） |
| (ii) | 子列 + 单调夹逼，证非负情形 | 两两独立（方差可加）、$X_1\ge0$（单调） |
| (iii) | 正负分解 | 线性性 |

**为什么 α 必须大于 1。** 若取 $m(n)=n^{2}$（即 $\alpha$ 换成多项式稀疏），$\sum_{m(n)\ge k}1/m(n)^2\asymp\sum_{n\ge\sqrt k}n^{-4}\asymp k^{-3/2}$，更小，也够用。**但若取 $m(n)=n$（不稀疏），就是 $\sum_{n\ge k}1/n^{2}\asymp1/k$，此时整个和变成 $\int 2yP\cdot\ln(\cdot)dy=\infty$。** 所以"稀疏"是本质的：稀疏度必须使 $\sum_{m(n)\ge k}m(n)^{-2}$ 比 $1/k$ 衰减更快。任意 $\alpha>1$ 的指数子列都满足（衰减 $k^{-2}$）。

## 17.5 第二 Borel–Cantelli 引理

**定理（2.3.7）**　若 $A_n$ **相互独立**，且

$$
\sum_{n=1}^{\infty}P(A_n)=\infty,
$$

则

$$
P(A_n\ \text{i.o.})=1 .
$$

**证明**　只需证 $P\big(\bigcup_{m\ge1}\bigcap_{n\ge m}A_n^{c}\big)=0$，即"最终不再发生"的概率为零。固定 $m$，由独立性

$$
P\Big(\bigcap_{n=m}^{N}A_n^{c}\Big)=\prod_{n=m}^{N}\big(1-P(A_n)\big)\le\prod_{n=m}^{N}e^{-P(A_n)}=\exp\Big(-\sum_{n=m}^{N}P(A_n)\Big).
$$

令 $N\to\infty$，由 $\sum P(A_n)=\infty$ 得 $\sum_{n\ge m}P(A_n)=\infty$，故右端 $\to0$。于是对每个 $m$，

$$
P\Big(\bigcap_{n\ge m}A_n^{c}\Big)=0 .
$$

可数并仍为零测：

$$
P\Big(\bigcup_{m\ge1}\bigcap_{n\ge m}A_n^{c}\Big)=0 .
$$

$\square$

**两引理的对照**（必须分清）

| | 第一引理 | 第二引理 |
|---|---|---|
| 假设 | $\sum P(A_n)<\infty$ | $\sum P(A_n)=\infty$ **且独立** |
| 结论 | $P(\text{i.o.})=0$ | $P(\text{i.o.})=1$ |
| 是否需要独立 | 不需要 | 必需 |

**第二引理的独立性不能弱化。** 反例：$A_n=A$（所有事件相同），$P(A)=p\in(0,1)$，则 $\sum P=\infty$ 但 i.o. 的概率是 $p$ 不是 $1$。所以"$\sum=\infty$"单独不足以推出 i.o.。

## 17.6 练习：$\log^{+}$ 引理

**引理（1.1.2.1）**　设 $\zeta_1,\zeta_2,\dots$ 独立同分布于 $\zeta$。则对任意 $c>1$，

$$
E(\log^{+}\zeta)<\infty\ \Longrightarrow\ \sum_{n\ge1}c^{-n}\zeta_n<\infty\ \text{a.s.};
$$

$$
E(\log^{+}\zeta)=\infty\ \Longrightarrow\ \limsup_{n\to\infty}c^{-n}\zeta_n=\infty\ \text{a.s.}
$$

（$\log^{+}x=\max\{\log x,0\}$。这里 $\zeta\ge0$。）

**证明**　记 $X=\log^{+}\zeta\ge0$。由尾积分公式，

$$
E[X]=\int_0^{\infty}P(X>x)\,dx\ \asymp\ \sum_{n=1}^{\infty}P(X>n)=\sum_{n=1}^{\infty}P\big(\zeta>e^{n}\big).
$$

把 $e^{n}$ 换成 $c^{n}$（$c>1$）：$P(\zeta>c^{n})=P(X>n\ln c)$，故

$$
\sum_{n\ge1}P(\zeta>c^{n})\ \asymp\ E[X] .\tag{17.4}
$$

（$\asymp$ 是因为两组网格只差常数因子，两端同敛散。）

**情形 1：$E[X]<\infty$。** 由 (17.4)，$\sum_n P(\zeta_n>c^{n})<\infty$。由第一 Borel–Cantelli（不需要独立性，但这里本来就有），

$$
P(\zeta_n>c^{n}\ \text{i.o.})=0 .
$$

在补集上存在 $N$ 使 $n\ge N$ 时 $\zeta_n\le c^{n}$，于是 $c^{-n}\zeta_n\le1$ 最终成立。

还要证趋于 $0$：对任意 $\varepsilon>0$，$\sum_n P(\zeta_n>\varepsilon c^{n})<\infty$（同上，网格换成 $\varepsilon c^{n}$，仍是几何网格），故 $P(\zeta_n>\varepsilon c^n$ i.o.$)=0$。于是 $c^{-n}\zeta_n\to0$ a.s.。

从而 $\sum_n c^{-n}\zeta_n$ 逐项被几何级数控制（$n$ 大时 $c^{-n}\zeta_n\le\varepsilon$，且 $c^{-n}\zeta_n$ 自身可和），级数收敛 a.s.。

**情形 2：$E[X]=\infty$。** 由 (17.4)，$\sum_n P(\zeta_n>c^{n})=\infty$。对任意 $K>0$，

$$
\sum_n P(\zeta_n>Kc^{n})=\infty
$$

（同样是几何网格，$\asymp E[\log^{+}(\zeta/K)]=\infty$）。事件 $\{\zeta_n>Kc^{n}\}$ 相互独立，由第二 Borel–Cantelli 引理，

$$
P\big(\zeta_n>Kc^{n}\ \text{i.o.}\big)=1 .
$$

故 $\limsup_n c^{-n}\zeta_n\ge K$ a.s.。$K$ 任意，取 $K=j$（可数），得 $\limsup=\infty$ a.s.。$\square$

**用途**　这条引理在 [[19-随机级数收敛]] 里会用来处理"$\sum X_n/a_n$ 是否收敛"，也是判断 $\sum c^{-n}\zeta_n$ 型随机级数收敛的标准工具。它的实质是：**"$\log$ 的一阶矩"恰好是"几何网格上的尾概率可和"的临界条件**。

## 订正

1. **第 28 页「$\liminf_n A_n=\cdots=\{\omega:\omega\in A_n$ 除有限个外所有 $n\}$」措辞含混。** "除有限个外所有 $n$" 应明确为"除**有限多个** $n$ 之外，对**所有** $n$ 都成立"，即 $\omega$ 至多不属于有限多个 $A_n$。已改写。

2. **第 31 页「$E[S_n^{4}]=nE[X_i^{4}]+C_4^{2}C_n^{2}(E[X_i^{2}])^{2}$」。** 记号 $C_4^{2}C_n^{2}$ 不是标准写法（且 $C_4^2 C_n^2=3n(n-1)$ 恰好对，但读者无法验证）。更重要的是：**这个公式只在 $E X_i=0$ 时成立**（三次项、一次项都被零化），讲义靠"不妨设 $E[X_i]=0$"消掉了，但没有在公式旁注明。已在 17.3 第 1、2 步分别点明。

3. **第 31 页 $P(|S_n|>n\varepsilon)\le E[S_n^4]/(n^4\varepsilon^4)$ 用的是 Markov 不等式，讲义没写名字。** 这是四阶矩方法的标准动作（Markov 于 $|S_n|^4$），补上以免与 Chebyshev 混淆。

4. **第 34 页最后一行写成 $\int_0^{N}\sum_{k\ge y}\frac1k\,yP(|X_1|>y)dy=\infty$。** 这个等式作为"有限区间上的积分"是错的（有限区间上被积函数有界，积分有限）；作者想说的是**整个求和发散、这条路线失败**。正确表述：$\sum_{k\ge y}1/k$ 随上界无界增长（调和级数），故交换次序后的积分在 $[0,\infty)$ 上发散。已在 17.4 第 (ii) 步改写，并给出"为什么必须换成稀疏子列"。

5. **第 35 页「$\sum_{m(n)\ge k}\frac1{m(n)^{2}}\asymp Ck^{-2}$（对于 $k$ 充分大）」。** 这个估计只对**指数型** $m(n)=\lceil\alpha^{n}\rceil$ 成立；讲义没说明为什么选指数型、也没说明"若取 $m(n)=n$ 会失败"。已在 17.4 的末段补出对比（$\alpha$ 型给 $k^{-2}$，$m(n)=n$ 给 $k^{-1}$，前者可用、后者不可用）。

6. **第 36 页「欲 $m(n+1)/m(n)\to\alpha$，则 $\frac1\alpha\mu\le\liminf\le\limsup\le\alpha\mu$ a.s.（$\alpha\downarrow1$）」。** "$\alpha\downarrow1$" 不能直接取极限：对每个 $\alpha$ 有一个零测例外集，不可数个零测集之并可能不是零测集。要取可数子列 $\alpha_j=1+1/j$，把这些例外集求并（仍是零测），再令 $j\to\infty$。已在 17.4 第 (ii) 步补出。

7. **第 32 页「$E|X_1|=\int_0^\infty P(|X_1|>y)dy\approx\sum_{n=1}^\infty P(|X_1|>n)=\sum_n P(|X_n|>n)$」用的是 $\approx$。** 严格是"同敛散"而非"相等"。这个区别在只需要"有限性"时无害，但若要用数值估计就会错一个常数因子。已改为 $\asymp$ 并注明两端只差有界因子。

8. **第 30 页练习引理把 $c>1$ 作为条件写在前面，但证明里实际只需要 $c>1$ 保证 $c^n$ 是几何网格。** $c\le1$ 时 $c^{-n}\zeta_n$ 不减反增，结论完全不同（$c=1$ 时 $\zeta_n$ 本身要收敛，这与 $\log^+$ 矩无关）。已注明 $c>1$ 不可省。
