# Shannon–Fano–Elias 编码与信道容量模型

> 系列：[[01-熵、相对熵与互信息]] · [[02-数据处理不等式、Fano与信源编码定理]] · [[03-变长码、Kraft不等式与第一编码定理]] · [[05-典型信道、对称信道与反馈容量]] · [[06-联合典型集与信道编码定理]]
> 本篇按课堂手写稿（3 页）整理，编号自编。记法与前几篇一致：字母表用花体 $\mathscr X,\mathscr Y$，信息集用 $\mathcal M$，概率分布按上下文写作 $P$ 或 $p$，默认对数底为 $2$。

本篇承接 [[03-变长码、Kraft不等式与第一编码定理]] 完成**信源编码收尾**（Code Tree、Shannon–Fano 编码与 Shannon–Fano–Elias / 算术编码），随后正式转入**信道编码开篇**（离散信道模型、DMC、$(M,n)$ 编码与性能指标、可达码率及 Shannon 第二编码定理的陈述）。

---

## 1 Code Tree 与 Shannon–Fano–Elias 编码

原稿开头在 `1° Code Tree` 下先列了 `a. Shannon-Fano 编码方法`（仅留标题，未展开），再详细给出 `b. Shannon-Fano-Elias 编码方法`（课堂亦提及它常被称为**算术编码**的雏形）。

### 1.1 补充：Shannon–Fano 编码（`1° a.`）

Shannon–Fano 编码是一种**自顶向下**构造二进制前缀码树（Code Tree）的贪心方法：将符号按概率降序排列，把序列分成总概率尽量接近的两组，分别赋码位 `0` 与 `1`，再对每组递归二分直到只剩单个符号。与自底向上合并的 Huffman 编码（[[03-变长码、Kraft不等式与第一编码定理]] §5）相比，它实现更朴素、无需排序后的反复合并，但一般**不能保证期望码长最小**。

### 1.2 Shannon–Fano–Elias（SFE）编码与区间构造

**核心思想**：把前缀码的构造转化为实轴 $[0,1)$ 上**两两不交的半开二进区间**（与 [[03-变长码、Kraft不等式与第一编码定理]] §2 Kraft 不等式充分性的区间剖分同源，但这里直接用概率分布切分 $[0,1)$，**无需对符号或码长排序**）。

考虑随机变量 $X$，取值为有序有限字母表 $\mathscr X=\{x_1,x_2,\dots,x_s\}$（$x_1<\cdots<x_s$），分布 $X\sim P=\{p_1,\dots,p_s\}$，其中 $p(x_i)=p_i=\Pr(X=x_i)>0$。

**定义 1.1（累积分布与中点函数）** 定义 $X$（或 $P$）的累积分布函数（CDF）及其跳转中点函数为

$$
F(x):=\sum_{\substack{a\in\mathscr X\\ a\le x}} p(a),
\qquad
\bar F(x):=\sum_{\substack{a\in\mathscr X\\ a<x}} p(a)+\frac{1}{2}p(x)=F(x)-\frac{1}{2}p(x).
\tag{1}
$$

在实轴上，每个符号 $x$ 独占一个长度等于 $p(x)$ 的概率台阶 $[F(x)-p(x),\,F(x))$，而 $\bar F(x)$ 恰好位于该台阶的**正中点**（到左右两端点的距离均为 $p(x)/2$）。

**构造步骤**：将 $\bar F(x)\in(0,1)$ 写成无限二进制小数 $\bar F(x)=0.z_1 z_2 z_3\cdots$。记 $\lfloor\bar F(x)\rfloor_l:=0.z_1 z_2\cdots z_l$ 为保留小数点后前 $l$ 位的截断值（满足 $\lfloor\bar F(x)\rfloor_l\le\bar F(x)$）。取码长为

$$
l(x):=\left\lceil\log_2\frac{1}{p(x)}\right\rceil+1,
\tag{2}
$$

并令 $x$ 的码字为前 $l(x)$ 位二进制串 $C_{\mathrm{SFE}}(x):=z_1 z_2\cdots z_{l(x)}$，其对应的二进半开区间为

$$
I(x):=\left[0.z_1 z_2\cdots z_{l(x)},\ 0.z_1 z_2\cdots z_{l(x)}+\frac{1}{2^{l(x)}}\right).
\tag{3}
$$

**命题 1.2（前缀性与码长界）** 由 (1)–(3) 定义的码 $C_{\mathrm{SFE}}$ 是**前缀码**，且其期望码长满足

$$
H(X)\le L(C_{\mathrm{SFE}})<H(X)+2 .
\tag{4}
$$

**证明.** 先证前缀性。截断误差满足 $0\le\bar F(x)-\lfloor\bar F(x)\rfloor_{l(x)}<2^{-l(x)}$。另一方面，由码长公式 (2) 有 $l(x)\ge\log_2\frac{1}{p(x)}+1$，即 $2^{-l(x)}\le\frac{p(x)}{2}$。检查区间 $I(x)$ 的两个端点：

- 左端点：$\lfloor\bar F(x)\rfloor_{l(x)} > \bar F(x)-2^{-l(x)} \ge \bar F(x)-\dfrac{p(x)}{2} = F(x)-p(x)$；
- 右端点：$\lfloor\bar F(x)\rfloor_{l(x)}+2^{-l(x)} \le \bar F(x)+\dfrac{p(x)}{2} = F(x)$。

因此 $I(x)\subsetneq [F(x)-p(x),\,F(x))$（左端点严格大于 $F(x)-p(x)$，右端点不超过 $F(x)$）。由于不同符号对应的概率台阶 $[F(x)-p(x),\,F(x))$ 两两不交，故所有二进区间 $I(x)$ 也**两两不交**。而在二进制小数区间对应下，串 $w$ 是 $v$ 的前缀等价于 $I(v)\subseteq I(w)$，从而任何码字都不可能是另一码字的前缀，$C_{\mathrm{SFE}}$ 必为前缀码。

再证码长界 (4)。下界由唯一可译码的第一编码定理（[[03-变长码、Kraft不等式与第一编码定理]] 定理 3.1）直接给出：$L(C_{\mathrm{SFE}})\ge H(X)$。上界利用 $\lceil t\rceil < t+1$：

$$
l(x)=\left\lceil\log_2\frac{1}{p(x)}\right\rceil+1 < \log_2\frac{1}{p(x)}+2,
$$

两边乘 $p(x)$ 对 $x\in\mathscr X$ 求和，即得 $L(C_{\mathrm{SFE}})<H(X)+2$。$\square$

> **算例验算** 设 $\mathscr X=\{x_1,x_2,x_3\}$，$P=(0.5,0.25,0.25)$（$H(X)=1.5\text{ bit}$）：
> - $x_1$：$F=0.5$，$\bar F=0.25=0.01_2$，$l=\lceil\log_2 2\rceil+1=2$ $\implies$ 码字 `01`，区间 $[0.25,0.50)\subset[0,0.5)$；
> - $x_2$：$F=0.75$，$\bar F=0.625=0.101_2$，$l=\lceil\log_2 4\rceil+1=3$ $\implies$ 码字 `101`，区间 $[0.625,0.75)\subset[0.5,0.75)$；
> - $x_3$：$F=1.0$，$\bar F=0.875=0.111_2$，$l=\lceil\log_2 4\rceil+1=3$ $\implies$ 码字 `111`，区间 $[0.875,1.0)\subset[0.75,1.0)$。
> 码表 $\{01,101,111\}$ 确为前缀码，期望码长 $L=0.5\times 2+0.25\times 3+0.25\times 3=2.5=H(X)+1<H(X)+2$ ✓。

> **要点（为什么多花 $1$ 比特还用它？——“继续细分即可”与算术编码）**
> 单符号时 SFE 的上界是 $H+2$，比 Shannon 码（$H+1$）和 Huffman 码都差。但 SFE 有一个不可替代的优点：**无需构造全局码树，只要逐符号在当前区间内“继续细分即可”**！对长序列 $x^n=(x_1,\dots,x_n)$ 递归细分 $n$ 次，仅在序列末尾执行一次 $\lceil\log_2(1/p(x^n))\rceil+1$ 截断，总码长满足 $H(X^n)\le L_n < H(X^n)+2$。当 $X_i$ 独立同分布时，平均每符号码率
>
> $$
> H(X)\le \frac{L_n}{n} < H(X)+\frac{2}{n},
> $$
>
> 多出来的 $2$ 比特被整块分摊成 $2/n\to 0$，且时间复杂度只与 $n$ 成线性（无需枚举 $|\mathscr X|^n$ 个联合概率）。这就是现代数据压缩中最核心的**算术编码（Arithmetic Coding）**。

---

## 2 离散信道模型与无记忆信道（DMC）

从这一节起，视角从“无噪声压缩（信源编码）”切换到“**有噪声传输（信道编码）**”。通信系统的基本链路为：

$$
M\in\mathcal M \xrightarrow{\ \text{编码器 }\varphi\ } X^n=\varphi(M)\in\mathscr X^n \xrightarrow{\ \text{信道 }\mathrm{CH}\ } Y^n\in\mathscr Y^n \xrightarrow{\ \text{译码器 }\psi\ } \hat M=\psi(Y^n)\in\mathcal M .
$$

**定义 2.1（离散信道）** 一个**离散信道**（discrete channel）定义为三元组

$$
\mathrm{CH}=(\mathscr X,\ \mathbb P,\ \mathscr Y),
$$

其中：

- $\mathscr X$ 为有限**输入字母表**；
- $\mathscr Y$ 为有限**输出字母表**；
- $\mathbb P=\big[P(y\mid x)\big]_{x\in\mathscr X,\,y\in\mathscr Y}$ 为**转移概率矩阵**，满足两条随机矩阵公理：

$$
1^\circ\ P(y\mid x)\ge 0\quad(\forall x\in\mathscr X,\,y\in\mathscr Y),\qquad
2^\circ\ \sum_{y\in\mathscr Y} P(y\mid x)=1\quad(\forall x\in\mathscr X).
$$

**定义 2.2（信道的 $n$ 次扩展）** 离散信道 $(\mathscr X,\mathbb P,\mathscr Y)$ 的 **$n$ 次扩展**定义为新三元组 $(\mathscr X^n,\mathbb P^{(n)},\mathscr Y^n)$，其中 $\mathbb P^{(n)}=\big(P(y^n\mid x^n)\big)_{x^n\in\mathscr X^n,\,y^n\in\mathscr Y^n}$ 同样满足

$$
1^\circ\ P(y^n\mid x^n)\ge 0\quad(\forall x^n,y^n),\qquad
2^\circ\ \sum_{y^n\in\mathscr Y^n} P(y^n\mid x^n)=1\quad(\forall x^n).
$$

一般而言，由条件概率链式法则，联合转移概率可以拆解为

$$
P(y^n\mid x^n)=P(y_n\mid y_1^{n-1},x^n)P(y_{n-1}\mid y_1^{n-2},x^n)\cdots P(y_1\mid x^n).
\tag{5}
$$

若进一步假设信道具有**因果性**（当前输出 $y_i$ 不依赖未来输入 $x_{i+1}^n$），则可写成

$$
P(y^n\mid x^n)=P(y_n\mid y_1^{n-1},x_1^n)P(y_{n-1}\mid y_1^{n-2},x_1^{n-1})\cdots P(y_2\mid y_1,x_1^2)P(y_1\mid x_1).
\tag{6}
$$

可见一般的信道**可能有记忆**（输出受过去输入或过去输出影响，如带符号间干扰或状态衰减的信道）。

**定义 2.3（离散无记忆信道，DMC）** 如果对一切 $n\ge 1$ 及一切 $x^n\in\mathscr X^n,\,y^n\in\mathscr Y^n$，均有

$$
P(y^n\mid x^n)=\prod_{i=1}^n P(y_i\mid x_i),
\tag{7}
$$

则称 $\mathrm{CH}$ 为**离散无记忆信道**（Discrete Memoryless Channel，简称 DMC）。

> **要点** (7) 的含义是每次使用信道的噪声彼此独立且转移规律完全相同——这是信源编码里“独立同分布信源 $p(x^n)=\prod p(x_i)$”在信道侧的对偶。

![[fig-04-1-SFE区间剖分与信道编码模型.png]]

---

## 3 $(M,n)$ 信道编码与性能指标

**定义 3.1（$(M,n)$ 信道编码）** 令 $\mathcal M=\{1,2,\dots,M\}$ 为待传输的信息集合。针对离散无记忆信道 $\mathrm{CH}=(\mathscr X,\mathbb P,\mathscr Y)$ 的一个 **$(M,n)$ 信道编码** $C=(\varphi,\psi)$ 由以下两个映射组成：

1. **编码函数** $\varphi$（或 $\varphi^{(n)}$）：$\mathcal M\to\mathscr X^n$。对每个 $m\in\mathcal M$，$\varphi(m)$ 称为对应的**码字**（codeword），全体码字的集合 $\{\varphi(m):m\in\mathcal M\}$ 称为**码表**（codebook）。
2. **译码函数** $\psi$（或 $\psi^{(n)}$）：$\mathscr Y^n\to\mathcal M$，将接收序列映回信息集合。

> **补充（带擦除/中断的译码变体）** 原稿在译码函数旁注了一句“或又允许错误、中断的信道译码…”。在允许**拒识/擦除**（erasure）的模型中，译码器值域放宽为 $\psi:\mathscr Y^n\to\mathcal M\cup\{e\}$，其中 $e$ 表示“信道噪声过大、声明译码失败/请求重传”。标准信道容量定义仍采用确定性全译码 $\psi:\mathscr Y^n\to\mathcal M$，两者在渐近意义下给出相同的信道容量。

**定义 3.2（错误概率与码率）** 考虑 DMC 上的 $(M,n)$ 信道编码 $C=(\varphi,\psi)$。令 $m\in\mathcal M$ 为实际发出的信息，$\hat m=\psi(Y^n)$ 为译码器给出的估计。定义：

1. **条件错误概率**：发送信息 $m$ 时译错的概率，
   $$
   P_{e,m}\triangleq\Pr(\hat m\ne m\mid M=m)=\sum_{y^n:\,\psi(y^n)\ne m} P\big(y^n\mid\varphi(m)\big).
   $$
2. **平均错误概率**（对应信息 $M$ 在 $\mathcal M$ 上均匀分布时的全局错误率）：
   $$
   \bar P_e = \frac{1}{M}\sum_{m\in\mathcal M} P_{e,m}.
   $$
3. **最坏（最大）错误概率**：
   $$
   P_{e,\max}\triangleq\max_{m\in\mathcal M} P_{e,m}.
   $$
4. **编码率（码率）**：
   $$
   R(C):=\frac{\log_2 M}{n}\qquad(\text{单位：bit / 次信道使用}).
   $$

显然恒有 $0\le \bar P_e\le P_{e,\max}\le 1$。

---

## 4 可达码率、信道容量与第二编码定理

**定义 4.1（可达码率与操作信道容量）** 称一个实数 $r$ 是**可达的**（achievable），如果对任意 $\varepsilon>0$，存在一个 $(M,n)$ 信道编码 $C$ 满足

$$
1^\circ\ R(C)\ge r-\varepsilon,\qquad
2^\circ\ P_{e,\max}\le \varepsilon .
\tag{8}
$$

DMC $\mathrm{CH}$ 的**信道容量**（channel capacity）定义为全体可达码率的上确界：

$$
C:=\sup\{r:\ r\text{ 可达}\}.
\tag{9}
$$

**定理 4.2（Shannon 信道编码定理 / 第二编码定理）** 对于任意离散无记忆信道 $\mathrm{CH}=(\mathscr X,\mathbb P,\mathscr Y)$，其信道容量为

$$
C=\max_{P_X} I(X;Y),
\tag{10}
$$

其中最大值取遍 $\mathscr X$ 上的全体输入概率分布 $P_X$，$(X,Y)$ 的联合分布由 $P_{XY}(x,y)=P_X(x)P(y\mid x)$ 决定。

> **要点（理解定理 4.2 的三个关键）**
> 1. **为什么是 $\max$ 而不是 $\sup$？** 给定转移矩阵 $\mathbb P$ 后，互信息 $I(X;Y)$ 是输入分布 $P_X$ 在紧单纯形 $\Delta(\mathscr X)=\{P_X\ge 0:\sum_x P_X(x)=1\}$ 上的连续（且凹）函数，因此必在某个最优输入分布 $P_X^*$ 上取到最大值。
> 2. **最坏错误率 vs 平均错误率**：定义 4.1 用最坏错误概率 $P_{e,\max}\le\varepsilon$，比 $\bar P_e\le\varepsilon$ 更强，但两者给出的容量 $C$ **完全相等**（工程上称为“抛半技巧”：若一个 $(M,n)$ 码满足 $\bar P_e\le\varepsilon/2$，按 $P_{e,m}$ 排序删去最差的一半码字，剩下 $M/2$ 个码字必然都满足 $P_{e,m}\le\varepsilon$，而码率仅损失 $\frac{1}{n}\to 0$）。
> 3. **与信源编码定理的对称性**：
>    - **信源编码（[[02-数据处理不等式、Fano与信源编码定理]]、[[03-变长码、Kraft不等式与第一编码定理]]）**：码率越**小**越好，要求存在速率 $\le r+\varepsilon$ 的码使失真/错误 $\to 0$，极限是 $\inf\{r\}=H(X)$；
>    - **信道编码（本篇）**：码率越**大**越好，要求存在速率 $\ge r-\varepsilon$ 的码使错误 $\to 0$，极限是 $\sup\{r\}=\max_{P_X} I(X;Y)$。

---

## 订正与写法说明

下面「原稿」指这 3 页课堂手写稿。整体框架清晰，有几处漏写与记号混用需要补齐：

1. **第 1 页 SFE 编码漏写了关键的码长公式 $l(x)=\lceil\log_2\frac{1}{p(x)}\rceil+1$**。原稿只写了 $\lfloor\bar F(x)\rfloor_l\le\bar F(x)$、取区间 $[0.z_1\cdots z_l,\,0.z_1\cdots z_l+2^{-l})$ 以及最终上界 $H(X)\le L(C_{\mathrm{SFE}})\le H(X)+2$，但没有写明 $l$ 如何取、为何能保证区间互不相交。唯一使得 $2^{-l}\le p(x)/2$ 且能落入 $[F(x)-p(x),F(x))$ 的最小整数选择正是 $l(x)=\lceil\log_2\frac{1}{p(x)}\rceil+1$（§1.2 已完整补出）。
2. **第 1 页 SFE 编码有两处小笔误**。一是“$p_i=\Pr(X=x_0)$”应为 $p_i=\Pr(X=x_i)$；二是码长上界“$L(C_{\mathrm{SFE}})\le H(X)+2$”右端实际总是严格不等号 $<H(X)+2$（因为 $\lceil\log_2(1/p(x))\rceil<\log_2(1/p(x))+1$ 对一切 $x$ 成立）。
3. **第 1 页标题 `1° a. Shannon-Fano 编码方法` 仅留了标题**。本文 §1.1 补了一段机制与定位说明（自顶向下二分建树，一般次于 Huffman），以免脉络断档。
4. **第 2 页有记忆信道的链式法则两行悄悄切换了因果性假设，且下标不统一**。第一行条件写全长输入 $x^n$（一般信道），第二行却写成了 $P(y_n\mid y_1^{n-1},x^n)P(y_{n-1}\mid y_1^{n-2},x^{n-1})\cdots P(y_2\mid y_1,x_1^2)P(y_1\mid x_1)$（混用了 $x^{n-1}$ 与 $x_1^2$，且暗含“因果信道——输出不依赖未来输入”）。§2 (5)–(6) 将一般链式分解与因果信道拆成两式并统一写成 $x_1^i$。
5. **第 2 页“令 $m$ 为发出信息，[空缺] 为 $m$ 的估计”漏写了符号 $\hat m$**，下文条件错误概率里才出现 $\hat m$；§3 定义 3.2 已补全“$\hat m=\psi(Y^n)$ 为译码器给出的估计”。另译码函数旁的涂改/看不清注记（“或又允许错误、中断的信道译码…”）已在 §3 补充说明中解释为带擦除/拒识输出 $e$ 的译码变体。
6. **第 3 页可达定义与信道容量定理**。原稿用 $\lg M/n$ 表示以 $2$ 为底的对数（与前两篇记作 $\log_2$ 或 $\log$ 统一即可）；定理 4.2 只给出了陈述，正定理（随机编码 + 联合典型性）与逆定理（Fano + 数据处理不等式）见 [[06-联合典型集与信道编码定理]]。

---

系列：[[01-熵、相对熵与互信息]] · [[02-数据处理不等式、Fano与信源编码定理]] · [[03-变长码、Kraft不等式与第一编码定理]] · [[05-典型信道、对称信道与反馈容量]] · [[06-联合典型集与信道编码定理]]
