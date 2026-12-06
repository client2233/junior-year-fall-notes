# 20 Kolmogorov 0-1 律

> 系列（第 1 章 测度与概率）：[[01-测度与概率空间]] · [[02-测度的扩张]] · [[03-欧氏空间上的测度与可测函数]] · [[04-概率分布]] · [[05-期望与矩（直观）]] · [[06-可测函数的积分]] · [[07-积分的性质与收敛定理]] · [[08-期望（测度论）]] · [[09-乘积测度与Fubini定理]] · [[10-随机向量与联合分布]] · [[11-独立性]]
>
> 系列（第 2 章 大数律）：[[12-条件概率与初等条件期望]] · [[13-条件期望的公理化]] · [[14-随机过程与有限维分布]] · [[15-弱大数定律]] · [[16-弱大数律的应用]] · [[17-Borel-Cantelli与强大数定律]] · [[18-强大数律的应用]] · [[19-随机级数收敛]] · [[20-Kolmogorov0-1律]]

有些事件只依赖"序列的尾巴"，与开头任意多项无关 —— 例如"$S_n$ 收敛吗"、"$|S_n|/a_n$ 有界吗"、"$X_n\in B_n$ 无穷多次吗"。Kolmogorov 的 0-1 律说：**对独立序列，这类事件的概率只能是 $0$ 或 $1$，没有中间值。**

这条定理的价值是**把"算出概率"变成"判断概率是否为零"**。很多结论（重对数律、极限不存在、$\limsup=\infty$）都只需要后者。

## 20.1 序列生成的 $\sigma$-代数

**定义**　对随机变量序列 $(X_n)_{n\ge1}$，

$$
\sigma(X_1,X_2,\dots):=\sigma\Big(\bigcup_{n\ge1}\sigma(X_n)\Big),
$$

即**使所有 $X_n$（$n\ge1$）都可测的最小 $\sigma$-代数**。

它等于乘积 $\sigma$-代数在坐标映射下的原像：

$$
\sigma(X_1,X_2,\dots)=\Big\{\{X\in B\}\ :\ B\in\mathcal B^{\infty}\Big\},
$$

其中 $X=(X_1,X_2,\dots):\Omega\to\mathbb R^{\infty}$（见 [[14-随机过程与有限维分布]]）。两种写法都要认得：前一种便于做"逐个函数"的论证，后一种便于用 $\mathbb R^{\infty}$ 上的结论。

**历史 $\sigma$-代数**　

$$
\mathcal F_n:=\sigma(X_1,X_2,\dots,X_n),
$$

称为**直到时刻 $n$ 的历史**（the history before time $n$）。它递增：

$$
\mathcal F_1\subseteq\mathcal F_2\subseteq\cdots,\qquad
\bigvee_{n=1}^{\infty}\mathcal F_n:=\sigma\Big(\bigcup_n\mathcal F_n\Big)=\sigma(X_1,X_2,\dots).
$$

**未来 $\sigma$-代数**　

$$
\mathcal F_n':=\sigma(X_n,X_{n+1},\dots),
$$

称为**时刻 $n$ 之后的未来**（the future after time $n$）。它递减：$\mathcal F_1'\supseteq\mathcal F_2'\supseteq\cdots$。

（严格说"$n$ 之后"应是 $\sigma(X_{n+1},X_{n+2},\dots)$；把 $X_n$ 也放进去不影响下面的交 —— 两种约定给出同一个尾 $\sigma$-代数。讲义取含 $X_n$ 的版本，本篇照此。）

## 20.2 尾 $\sigma$-代数

**定义**　

$$
\mathcal T:=\bigcap_{n=1}^{\infty}\mathcal F_n'=\bigcap_{n=1}^{\infty}\sigma(X_n,X_{n+1},\dots),
$$

称为**尾 $\sigma$-代数**（tail $\sigma$-algebra），也叫**远端未来**（the remote future）。

**直观刻画**　$A\in\mathcal T$ 当且仅当：对每个 $n$，$A\in\sigma(X_n,X_{n+1},\dots)$。等价地，

$$
A\in\mathcal T\iff \forall\omega\in A,\ \text{任意改变 }(X_n(\omega))\text{ 中有限多个值，其值不影响 }\omega\in A .
$$

为什么"有限多个"：$A\in\mathcal F_{n}'$ 对**每个** $n$ 成立，所以对任意指定的有限指标集，把它们之后的那一段的 $\sigma$-代数都用上，前有限项就被"忘掉"了。取并（有限多个指标集可数多个），得到"任意有限多个"。

**帮助理解的引理**　若随机变量 $\xi\in\sigma(X_1,X_2,\dots)$，则存在 $\mathbb R^{\infty}$ 上 $\mathcal B^{\infty}$-可测的函数 $f(x_1,x_2,\dots)$，使

$$
\xi(\omega)=f\big(X_1(\omega),X_2(\omega),\dots\big),\qquad\omega\in\Omega .
$$

**证明**　与 [[13-条件期望的公理化]] 的 Doob 引理同构：对 $\xi=\mathbf 1_{\{X\in B\}}$ 取 $f=\mathbf 1_B$；对非负 $\xi$ 用标准简单函数逼近，每个逼近是有限个示性函数的线性组合，对应 $f_n$；取 $f=\limsup_n f_n$；一般情形拆正负部。$\square$

## 20.3 尾事件的例子

**例 1（2.5.1）**　若 $B_n\in\mathcal B$，则

$$
\{X_n\in B_n\ \text{i.o.}\}\in\mathcal T .
$$

**证明**　对任意 $m$，

$$
\{X_n\in B_n\ \text{i.o.}\}=\bigcap_{N\ge m}\bigcup_{n\ge N}\{X_n\in B_n\}\in\sigma(X_m,X_{m+1},\dots)=\mathcal F_m',
$$

因为右边只用到下标 $\ge m$ 的 $X_n$。对每个 $m$ 成立，故属于交 $\mathcal T$。$\square$

**例 2（2.5.2）**　设 $S_n=X_1+\cdots+X_n$。则

$$
\{\lim_{n\to\infty}S_n\ \text{存在}\}\in\mathcal T,
$$

$$
\{\limsup_{n\to\infty}S_n>0\}\notin\mathcal T,
$$

$$
\Big\{\limsup_{n\to\infty}\frac{S_n}{c_n}>x\Big\}\in\mathcal T\qquad\text{只要}\ c_n\to\infty .
$$

**逐条说明**

*第一条*：$\{S_n$ 收敛$\}=\bigcap_{k\ge1}\bigcup_{N\ge1}\bigcap_{n,m\ge N}\{|S_n-S_m|<1/k\}$。其中 $|S_n-S_m|=|\sum_{j=\min+1}^{\max}X_j|$，只依赖下标 $\ge N$ 的项。故属于每个 $\mathcal F_N'$，属于 $\mathcal T$。

*第二条*：$\limsup S_n$ 可以被**开头有限项**改变。具体反例：取 $X_1=c$、$X_k=(-1)^{k}$（$k\ge2$）。则 $S_n=c+\sum_{k=2}^n(-1)^k$，$\limsup S_n=c$。仅改 $X_1$ 就能把 $\limsup$ 从 $c<0$ 改成 $>0$（取 $c=1$ 与 $c=-1$）。所以 $\{\limsup S_n>0\}$ 不属于任何 $\mathcal F_n'$，故不属于 $\mathcal T$。

**为什么第二条不能改好。** $S_n/c_n$ 在 $c_n\to\infty$ 时把开头的有限项"稀释掉"：若只改前 $m$ 项，则 $S_n$ 的改变量是常数 $C$，而 $S_n/c_n$ 的改变量 $C/c_n\to0$。所以极限行为只由尾巴决定。这就是第三条成立、第二条不成立的分界线 —— **归一化必须趋于无穷**。

*第三条*：设 $c_n\to\infty$。对固定 $m$，把 $S_n$ 写成 $S_m+(S_n-S_m)$：

$$
\frac{S_n}{c_n}=\frac{S_m}{c_n}+\frac{S_n-S_m}{c_n}\ \longrightarrow\ 0+\frac{S_n-S_m}{c_n}\qquad(n\to\infty),
$$

故 $\limsup_n S_n/c_n=\limsup_n (S_n-S_m)/c_n$，而右边只依赖 $X_{m+1},X_{m+2},\dots$。于是事件属于 $\mathcal F_{m}'$ 对每个 $m$，属于 $\mathcal T$。$\square$

**这三条要能自己举出"是/不是尾事件"的例子。** 判据是：**表达式里是否还残留"常数级的开头贡献"**。$S_n$ 残留，$S_n/c_n$（$c_n\to\infty$）不残留。

## 20.4 0-1 律

**定理（2.5.3，Kolmogorov 0-1 律）**　若 $X_1,X_2,\dots$ **相互独立**，$A\in\mathcal T$，则

$$
P(A)=0\ \text{或}\ 1 .
$$

**证明**

**第 1 步：有限前缀与"远未来"独立。** 对任意 $n\le j$，由独立性（[[11-独立性]]）与 $\sigma$-代数的独立性，

$$
\sigma(X_1,\dots,X_n)\ \perp\ \sigma(X_{n+1},\dots,X_{n+j}).
$$

固定 $n$，让 $j\to\infty$：$\sigma(X_{n+1},\dots,X_{n+j})$ 关于 $j$ 递增，其并为

$$
\bigcup_{j\ge1}\sigma(X_{n+1},\dots,X_{n+j}),
$$

这是一个 $\pi$-系（有限交仍封闭）。由 $\pi$-$\lambda$ 定理（[[11-独立性]] 的定理 2.1.7），独立性从 $\pi$-系传到生成的 $\sigma$-代数：

$$
\sigma(X_1,\dots,X_n)\ \perp\ \sigma(X_{n+1},X_{n+2},\dots)=\mathcal F_{n+1}'.\tag{20.1}
$$

**第 2 步：每个 $\mathcal F_n$ 都与 $\mathcal T$ 独立。** 因 $\mathcal T\subseteq\mathcal F_{n+1}'$，(20.1) 给

$$
\sigma(X_1,\dots,X_n)\ \perp\ \mathcal T .
$$

**第 3 步：把 $n$ 推到无穷。** 固定 $A\in\mathcal T$，令

$$
\mathcal L:=\big\{B\in\mathcal F\ :\ P(A\cap B)=P(A)P(B)\big\}.
$$

**$\mathcal L$ 是 $\lambda$-系**：

- $\Omega\in\mathcal L$：$P(A\cap\Omega)=P(A)=P(A)\cdot1$ ✓
- $B\in\mathcal L\Rightarrow B^{c}\in\mathcal L$：$P(A\cap B^{c})=P(A)-P(A\cap B)=P(A)-P(A)P(B)=P(A)P(B^{c})$ ✓
- $B_i\in\mathcal L$ 两两不交 $\Rightarrow\bigsqcup B_i\in\mathcal L$：由可数可加性两边展开 ✓

**$\bigcup_n\mathcal F_n\subseteq\mathcal L$ 且是 $\pi$-系**：由第 2 步，每个 $\sigma(X_1,\dots,X_n)\subseteq\mathcal L$；并起来仍在 $\mathcal L$ 内。而 $\bigcup_n\mathcal F_n$ 是 $\pi$-系（两个有限前缀的 $\sigma$-代数，取大的那个即可）。

由 $\pi$-$\lambda$ 定理，$\sigma\big(\bigcup_n\mathcal F_n\big)=\sigma(X_1,X_2,\dots)\subseteq\mathcal L$。

**第 4 步：$A$ 自己在 $\mathcal L$ 里。** 因 $A\in\mathcal T\subseteq\sigma(X_1,X_2,\dots)$，故 $A\in\mathcal L$，即

$$
P(A)=P(A\cap A)=P(A)^{2}.
$$

于是 $P(A)\in\{0,1\}$。$\square$

**证明的结构值得单独记一遍**

$$
\underbrace{\sigma(X_1..X_n)\perp\mathcal T}_{\text{独立性 + }\pi\text{-}\lambda}\ \Longrightarrow\ \underbrace{\sigma(X_1,X_2,\dots)\perp\mathcal T}_{\text{再}\ \pi\text{-}\lambda}\ \Longrightarrow\ \underbrace{A\perp A}_{A\in\mathcal T}\ \Longrightarrow\ P(A)=P(A)^{2}.
$$

两次 $\pi$-$\lambda$，一次"事件与自己独立"。**这类"独立性从有限维传到无穷维"的技巧，是 0-1 律、也是 [[11-独立性]] 整章的骨架。**

## 20.5 练习：随机游走的 $\liminf$ 与 $\limsup$

**练习**　$(X_n)$ 独立同分布，$E[X_n]=0$，$\operatorname{Var}(X_n)=\sigma^{2}\in(0,\infty)$。证明

$$
P\Big(\liminf_{n\to\infty}\frac{S_n}{\sqrt n}=-\infty,\ \limsup_{n\to\infty}\frac{S_n}{\sqrt n}=+\infty\Big)=1 .
$$

**证明**

**第 1 步：把事件放进尾 $\sigma$-代数。** 由 20.3 第三条（取 $c_n=\sqrt n\to\infty$），对每个 $M>0$，

$$
\Big\{\liminf_n\frac{S_n}{\sqrt n}\le -M\Big\}=\Big\{\limsup_n\Big(-\frac{S_n}{\sqrt n}\Big)\ge M\Big\}\in\mathcal T .
$$

**第 2 步：0-1 律给概率只能是 $0$ 或 $1$。** 由 20.4，

$$
P\Big(\liminf_n\frac{S_n}{\sqrt n}\le -M\Big)\in\{0,1\} .
$$

**第 3 步：证明它不为 $0$。** 注意到

$$
\Big\{\liminf_n\frac{S_n}{\sqrt n}\le -M\Big\}\supseteq\Big\{\frac{S_n}{\sqrt n}\le -M\ \text{i.o.}\Big\}=\limsup_n\Big\{\frac{S_n}{\sqrt n}\le -M\Big\}.
$$

（若 $S_n/\sqrt n\le -M$ 无穷多次，则 $\liminf\le -M$。）

由 Fatou 引理的事件版（[[17-Borel-Cantelli与强大数定律]] 17.1）：

$$
P\Big(\limsup_n\Big\{\frac{S_n}{\sqrt n}\le -M\Big\}\Big)\ge\limsup_{n\to\infty}P\Big(\frac{S_n}{\sqrt n}\le -M\Big).
$$

由中心极限定理（第 3 章），$S_n/\sqrt n\xrightarrow{d}Y\sim N(0,\sigma^{2})$，故

$$
P\Big(\frac{S_n}{\sqrt n}\le -M\Big)\ \longrightarrow\ P(Y\le -M)=\Phi\Big(-\frac{M}{\sigma}\Big)>0 .
$$

于是

$$
P\Big(\liminf_n\frac{S_n}{\sqrt n}\le -M\Big)\ge\Phi\Big(-\frac{M}{\sigma}\Big)>0 .
$$

由第 2 步只能是 $1$。

**第 4 步：$M$ 任意。** 对每个 $M=j$（可数），

$$
P\Big(\liminf_n\frac{S_n}{\sqrt n}\le -j\Big)=1\ \Longrightarrow\ P\Big(\liminf_n\frac{S_n}{\sqrt n}=-\infty\Big)=1
$$

（取交，可数个概率为 $1$ 的事件之交仍为 $1$）。

**第 5 步：$\limsup$ 同理。** 对 $-X_n$ 重复第 1–4 步（$E[-X_n]=0$，方差相同），得

$$
P\Big(\limsup_n\frac{S_n}{\sqrt n}=+\infty\Big)=1 .
$$

两个概率为 $1$ 的事件之交仍为 $1$，故结论成立。$\square$

**要点（这是本页最重要的地方）**　讲义在这里划掉了一行，写：

> ~~由 Kolmogorov 0-1 律，$P\big(S_n/\sqrt n\le -M\ \text{i.o.}\big)=0$ 或 $1$~~，然后问"$\{S_n/\sqrt n\le -M$ i.o.$\}$ 不是尾事件！为什么？"

这个反问点出了最容易犯的错。$\{S_n/\sqrt n\le -M\ \text{i.o.}\}$ **不是**尾事件：$S_n$ 里含着 $S_m$ 的常数贡献，而 $S_m/\sqrt n$ 虽然随 $n$ 变小，但"$\le-M$ i.o."这个**集合**的成员资格依赖 $S_m$ 的符号与大小 —— 改动开头有限项可以把"无穷多次低于 $-M$"改成"只有有限次"（若 $S_n$ 本来在 $-M$ 附近徘徊）。

**正确的顺序是**：先用 0-1 律处理 $\{\liminf\le -M\}$（**这个**是尾事件），再用 Fatou + CLT 把它从 $0$ 里排除掉。**不能**直接用 0-1 律处理 i.o. 事件。

这个"i.o. 事件不是尾事件、但 $\liminf$ 事件是"的对比，考试里出现过多次。

## 订正

1. **第 51 页「$\sigma(X_1,X_2,\cdots):=\prod_{i=1}^{\infty}\sigma(X_i)$」。** 左边是"生成的 $\sigma$-代数"，右边写成了无穷乘积 —— 而无穷多个 $\sigma$-代数的"乘积"在测度论里指 $\prod$ 空间上的乘积 $\sigma$-代数，两者不是同一个对象（虽然在这里取值相同）。正确写法是 $\sigma\big(\bigcup_i\sigma(X_i)\big)$，或说明"$\prod$ 在此指坐标原像生成的 $\sigma$-代数"。已改为前者。

2. **第 51 页「即使所有 $X_i$，$i=1,2,\cdots$ 可测的最小 $\sigma$-代数」。** 「即使」是笔误，应为「使」。已改正。

3. **第 52 页「任意改变其中有限个 $X_n$，互数值不变」。** 「互」是笔误，应为「其」。已改正。

4. **第 51 页「$\mathcal F_n':=\sigma(X_n,X_{n+1},\cdots)$，the future after time $n$」。** 严格说"时刻 $n$ 之后"应不含 $X_n$，即 $\sigma(X_{n+1},X_{n+2},\dots)$。两种取法给出**同一个** $\mathcal T$（因为交起来 $X_n$ 被后面的项吸收），所以不影响结论，但定义与名称不一致。已注明。

5. **第 54 页「易证 $\mathcal L$ 是一个 $\lambda$ 系（参考 P46 Th 2.1.7 的证明）」。** 三条性质（$\Omega$、补、可数不交并）必须逐条验证，尤其第三条要用 $P$ 的可数可加性；只说"易证"在考试里会失分。已在 20.4 第 3 步补全。

6. **第 55 页被划掉的那行"由 0-1 律 $P(S_n/\sqrt n\le -M$ i.o.$)=0$ 或 $1$"是本页的核心教学点，但只写了"为什么？"没有答案。** 已在 20.5 的"要点"里说明：i.o. 事件不是尾事件（开头有限项可改变它），必须先换成 $\liminf$ 事件才能用 0-1 律。

7. **第 56 页「$P(\liminf S_n/\sqrt n\le -M)\ge P(S_n/\sqrt n\le -M$ i.o.$)$」这一步的方向容易被看反。** 说明：左边的事件是"存在无穷多个 $n$ 使 $S_n/\sqrt n\le -M$ 的**后果**"，故左边的集合更大、概率更大。已在 20.5 第 3 步补上这句解释。

8. **第 53 页「$\sigma(X_1,X_2,\cdots,X_n)\perp\sigma(X_{n+1},\cdots,X_{n+j})$，注意到 $\sigma(X_{n+1},\cdots,X_{n+j})\uparrow$ 关于 $j$，$\Rightarrow\sigma(X_1,\cdots,X_n)\perp\bigcup_j\sigma(X_{n+1},\cdots,X_{n+j})$」。** 独立性对**并**封闭不是自动的：要先用 $\pi$-$\lambda$ 定理把"与每个 $B\in\bigcup_j\sigma(\cdots)$ 独立"提升为"与生成的 $\sigma$-代数独立"。讲义下一步写了"应用 Th 2.1.7"，方向对，但中间那步（并是 $\pi$-系）没写。已补。

9. **第 53 页第三条「$\{\limsup S_n/c_n>x\}\in\mathcal T$ if $c_n\to\infty$」没有给证明，也没说明 $c_n\to\infty$ 不可省。** 反例就在第二条：$c_n\equiv1$ 时事件不是尾事件。已补证明并点明"归一化趋于无穷"是分界线。
