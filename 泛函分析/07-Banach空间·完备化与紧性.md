# 07 Banach 空间 · 完备化与紧性

> 系列：[[01-预备·Zorn引理与向量空间]] · [[02-度量空间与拓扑空间]] · [[03-拓扑向量空间]] · [[04-赋范空间]] · [[05-Banach空间]] · [[06-可分Banach空间]] · [[08-Hilbert空间·基本性质]] · [[09-Hilbert空间·最佳逼近]] · [[10-Hilbert空间·正交分解]] · [[11-Hilbert空间·正交基]] · [[12-连续线性算子·有界性与算子范数]] · [[13-连续线性算子·连续线性泛函与弱拓扑]] · [[14-连续线性算子·对偶空间的例子]] · [[15-连续线性算子·伴随算子]] · [[16-连续线性算子·投影算子]] · [[17-大定理·Hahn-Banach延拓定理]] · [[18-大定理·半范数与Minkowski泛函]] · [[19-大定理·分离定理]] · [[20-大定理·一致有界原理]] · [[21-大定理·开映射与闭图像定理]]
>
> 本节三件事，各占一段：
>
> 1. **完备性有个级数版** —— 不必逐个数 Cauchy 列，只需检查「绝对收敛 $\Rightarrow$ 收敛」（定理 2.4.4）。
> 2. **不完备的空间可以补全**，且补全唯一（定理 2.4.5）—— 所以「不完备」不是一个缺陷，只是一个未完成的阶段。
> 3. **无限维空间天生不局部紧**（Riesz 引理 + 定理 2.4.8），这是无限维与 $\mathbb R^n$ 分道扬镳的第一处，也是后面一切「弱拓扑」「弱\* 拓扑」出场的根本原因。
>
> 最后附一件工具：**Banach 不动点定理**（定理 2.4.9），它是「存在唯一性」类定理的标准机器。

## 2.4 Banach 空间中的完备性与紧性

### 2.4.1 级数与绝对收敛

**定义 2.4.1（级数的收敛）** 设 $(x_n)_{n\in\mathbb N}$ 是赋范空间 $E$ 中的序列，称 $S_n=\sum_{i=1}^nx_i$ 为级数 $\sum_{i=1}^\infty x_i$ 的**第 $n$ 个部分和**。若 $S_n$ 在 $E$ 中收敛到 $S$，则称级数 $\sum_{i=1}^\infty x_i$ **收敛**于和 $S$，记 $S=\sum_{i=1}^\infty x_i$；若 $(S_n)_{n\in\mathbb N}$ 发散，则称该级数**发散**。

**命题 2.4.2（Cauchy 判据）** 在 Banach 空间 $E$ 中级数 $\sum_{i=1}^\infty x_i$ 收敛，当且仅当对任意 $\varepsilon>0$ 存在自然数 $N$ 使

$$
\Bigl\lVert\sum_{i=n}^{n+p}x_i\Bigr\rVert<\varepsilon,\qquad\forall n>N,\ p\in\mathbb N.
$$

> **补充** 这正是「Cauchy 列在 Banach 空间中收敛」翻译成部分和的语言。注意右端是**任意 $p$（任意长度的一段尾巴）**，不是相邻两项之差 —— 这一点在把判据用于具体级数时最常被记错。

**定义 2.4.3（绝对收敛）** 级数 $\sum_{i=1}^\infty x_i$ 称**绝对收敛**的，若 $\sum_{i=1}^\infty\lVert x_i\rVert$ 在 $\mathbb K$（$=\mathbb R$ 或 $\mathbb C$）中收敛。

**定理 2.4.4（完备性的级数刻画）** 赋范空间 $E$ 完备，当且仅当 $E$ 中每个绝对收敛级数都收敛。

**证明**

**（$\Rightarrow$）** 设 $E$ 完备，$\sum_{i=1}^\infty\lVert x_i\rVert<\infty$。对 $n>N$、$p\in\mathbb N$，

$$
\Bigl\lVert\sum_{i=n}^{n+p}x_i\Bigr\rVert\le\sum_{i=n}^{n+p}\lVert x_i\rVert.
$$

因 $\sum\lVert x_i\rVert$ 在 $\mathbb K$ 中收敛，由命题 2.4.2（用在一维情形）右端可以任意小；于是左边的部分和列是 $E$ 中的 Cauchy 列，由完备性收敛。

**（$\Leftarrow$）** 反设 $E$ 具有性质「每个绝对收敛级数都收敛」，设 $(x_n)_{n\in\mathbb N}$ 是 $E$ 中的 Cauchy 列。因 Cauchy 列有界，存在 $C>0$ 使 $\lVert x_n\rVert\le C$（$n=1,2,\dots$）。

取子列 $(x_{n_k})_{k\ge1}$ 使

$$
\lVert x_{n_k}-x_{n_{k-1}}\rVert<\frac1{2^k},\qquad\forall k\ge2.
$$

（可行：对每个 $k$ 在 Cauchy 列的足够靠后的位置取一项即可。）于是级数

$$
x_{n_1}+(x_{n_2}-x_{n_1})+\dots+(x_{n_k}-x_{n_{k-1}})+\dots
$$

**绝对收敛**，因为 $\sum_{k\ge2}2^{-k}<\infty$。由假设它收敛，即部分和收敛到某 $x\in E$。但第 $m$ 个部分和恰是 $x_{n_m}$，故

$$
x=\lim_{m\to\infty}x_{n_m}.
$$

断言 $x=\lim_{n\to\infty}x_n$。事实上对任意 $\varepsilon>0$，由 Cauchy 性存在 $N_1>0$ 使

$$
\lVert x_{n+p}-x_n\rVert<\frac\varepsilon2,\qquad\forall n>N_1,\ p\in\mathbb N;
$$

又存在 $k_0>0$ 使 $n_{k_0}>N_1$ 且

$$
\lVert x_{n_k}-x\rVert<\frac\varepsilon2,\qquad\forall k\ge k_0.
$$

于是对一切 $n>n_{k_0}$，

$$
\lVert x_n-x\rVert\le\lVert x_n-x_{n_{k_0}}\rVert+\lVert x_{n_{k_0}}-x\rVert<\frac\varepsilon2+\frac\varepsilon2=\varepsilon,
$$

即 $x=\lim_{n\to\infty}x_n$，故 $E$ 完备。$\square$

> **要点** 这条定理把「完备性」这个只能靠 Cauchy 列**逐个**验证的性质，换成了一个可以靠**比值判别法/比较判别法**验证的性质。后面证明 $L^p$、$\ell^p$ 完备（[[05-Banach空间]] 例 2.2.7）用的正是这条捷径的变体。

### 2.4.2 完备化

**定理 2.4.5（完备化的存在唯一性）** 设 $E$ 是赋范空间。则总存在 Banach 空间 $\widetilde E$ 与从 $E$ 到 $\widetilde E$ 的**等距** $T$，使 $T E$ 在 $\widetilde E$ 中稠密 —— 换言之 $\widetilde E$ 是 $E$ 的**完备化**。并且 $E$ 的完备化在**等距同构**意义下唯一。

**证明（概要）**

在 $E$ 的一切 Cauchy 列构成的向量空间 $\mathcal E$ 上定义等价关系

$$
(x_n)_{n\in\mathbb N}\sim(y_n)_{n\in\mathbb N}\iff\lim_{n\to\infty}\lVert x_n-y_n\rVert=0.
$$

在商空间 $\widetilde E:=\mathcal E/\!\sim$ 上定义

$$
\lVert[(x_n)_{n\in\mathbb N}]\rVert:=\lim_{n\to\infty}\lVert x_n\rVert .
$$

（这个极限存在：$\bigl|\lVert x_n\rVert-\lVert x_m\rVert\bigr|\le\lVert x_n-x_m\rVert$，故 $(\lVert x_n\rVert)$ 是 $\mathbb R$ 中的 Cauchy 列；且它与等价类中代表元的选取无关。）可逐条验证 $\widetilde E$ 在此商范数下是 Banach 空间。

另一方面，映射

$$
x\mapsto[(x,x,x,\dots)]
$$

是 $E$ 到 $\widetilde E$ 的线性等距，其像在 $\widetilde E$ 中稠密。$\square$

> **补充（唯一性怎么证）** 设 $\widetilde E_1$、$\widetilde E_2$ 都是 $E$ 的完备化，$T_i:E\to\widetilde E_i$ 为等距、像稠密。在 $T_1E$ 上定义 $S(T_1x):=T_2x$，则 $S$ 是 $T_1E\to\widetilde E_2$ 的等距。$\widetilde E_2$ 完备，故 $S$ 按**一致连续性**（等距当然一致连续）唯一延拓到 $\overline{T_1E}=\widetilde E_1$ 上，得到一个等距满射 $\widetilde E_1\to\widetilde E_2$。对称地可作逆，故二者等距同构。$\square$
>
> 这个「先在有稠密定义域的等距上定义，再用完备性延拓」的论证，是泛函分析里最常用的三板斧之一。

**例 2.4.6**

(a) 给 $C[a,b]$ 配上 $p$-范数 $\lVert\cdot\rVert_p$（$1\le p<\infty$），则 $(C[a,b],\lVert\cdot\rVert_p)$ **不完备**，其完备化是 $L^p[a,b]$。

(b) $c_{00}$ 的完备化是 $c_0$。

(c) $\mathcal P[0,1]$（多项式空间）的完备化是 $C[0,1]$。

> **补充（怎么读这三条）** 三例都是「**同一批元素、换个范数就换个空间**」的范例：
>
> - (a) 是 [[05-Banach空间]] 例 2.2.2 的直接推广：$\lVert\cdot\rVert_p$ 看不见「单点跳变」，补全时会把这些跳变连成的阶梯函数收进来，收完正好是 $L^p[a,b]$；
> - (b) $\lVert\cdot\rVert_\infty$ 下 $c_{00}$ 的极限恰是「尾巴趋于 $0$」的列，这就是 $c_0$（见 [[05-Banach空间]] 例 2.2.12）；
> - (c) 由 Weierstrass 定理，多项式在 $C[0,1]$ 中稠密而本身不完备，故其完备化就是 $C[0,1]$。
>
> 一句话：**完备化 = 把「按这个范数该收而未收的极限点」补进去。**

### 2.4.3 紧性：Riesz 引理

有限维赋范空间中，闭且有界 $\Rightarrow$ 紧（Bolzano–Weierstrass；结合 [[04-赋范空间]] 定理 2.1.19：$n$ 维赋范空间与 $\mathbb K^n$ 线性且度量同构）。**无限维时这是错的**，而要看清这一点，先需要一个工具。

**定理 2.4.7（Riesz 引理）** 设 $Y$ 是赋范空间 $E$ 的**闭**子空间且 $Y\ne E$，$0<\alpha<1$。则存在 $x_\alpha\in E$，$\lVert x_\alpha\rVert=1$，使

$$
\lVert x_\alpha-y\rVert>\alpha,\qquad\forall y\in Y.
$$

**证明** 因 $Y\ne E$，取 $x\in E\setminus Y$。因 $Y$ 闭，可证

$$
d:=\inf\{\lVert x-y\rVert:\ y\in Y\}>0.
$$

（若 $d=0$，则存在 $y_n\in Y$ 使 $y_n\to x$，$Y$ 闭给出 $x\in Y$，矛盾。）

由 $d<d\alpha^{-1}$ 及下确界的定义，存在 $y_0\in Y$ 使

$$
\lVert x-y_0\rVert<d\alpha^{-1}.
$$

令

$$
x_\alpha=\frac{x-y_0}{\lVert x-y_0\rVert}.
$$

则 $\lVert x_\alpha\rVert=1$。对任意 $y\in Y$，注意 $y_0+\lVert x-y_0\rVert\,y\in Y$（$Y$ 是子空间），故 $\lVert x-(y_0+\lVert x-y_0\rVert\,y)\rVert\ge d$，于是

$$
\lVert x_\alpha-y\rVert=\frac{1}{\lVert x-y_0\rVert}\bigl\lVert x-(y_0+\lVert x-y_0\rVert\,y)\bigr\rVert>(\alpha d^{-1})\,d=\alpha.
$$

$\square$

> **要点**
>
> 1. **为什么要 $\alpha<1$ 而不能取 $\alpha=1$。** 引理只断言可以「几乎垂直」地选到单位向量，不能保证恰好 $d(x_\alpha,Y)=1$。反例：取 $E=C[0,1]$、$Y=\{f:f(0)=0\}$（闭子空间），则常函数 $1$ 到 $Y$ 的距离恰为 $1$ 且**在 $0$ 处取到**（$f\equiv0$ 就是最近点）；但把 $\alpha$ 换成 $1$，一般空间里可能根本没有取到 $1$ 的元素。
> 2. **$\alpha$ 的取值无关紧要**，重要的是「$\alpha$ 与维数无关」这一**一致性**。定理 2.4.8 只用 $\alpha=3/4$。
> 3. 引理可改述为：**闭真子空间外总存在「几乎垂直于 $Y$」的单位向量。** 这是无限维几何与有限维几何的第一个分水岭。

**定理 2.4.8** 设 $E$ 是**无限维**赋范空间。则单位球 $U_E=\{x\in E:\lVert x\rVert\le1\}$ 与单位球面 $S_E=\{x\in E:\lVert x\rVert=1\}$ **都不紧**。

**证明** 取 $x_1\in S_E$。因 $E$ 无限维，$\operatorname{span}\{x_1\}\subsetneq E$；由 [[05-Banach空间]] 命题 2.2.10，$\operatorname{span}\{x_1\}$ 闭。由定理 2.4.7（取 $\alpha=3/4$）存在 $x_2\in S_E$ 使

$$
\lVert x_2-\alpha x_1\rVert\ge\frac34,\qquad\forall\alpha\in\mathbb K.
$$

同理 $\operatorname{span}\{x_1,x_2\}$ 是 $E$ 的真闭子空间，故存在 $x_3\in S_E$ 使

$$
\lVert x_3-\alpha x_1-\beta x_2\rVert\ge\frac34,\qquad\forall\alpha,\beta\in\mathbb K.
$$

如此继续，得到 $S_E$ 中的序列 $(x_n)_{n\in\mathbb N}$ 使

$$
\lVert x_n-x_m\rVert\ge\frac34\qquad(n\ne m).
$$

（对 $m<n$，把 $x_m$ 看作 $\operatorname{span}\{x_1,\dots,x_{n-1}\}$ 中的元素。）这个序列的**任何**子列都不是 Cauchy 列，故没有收敛子列。因此 $S_E$ 不紧；又 $S_E\subseteq U_E$ 是闭子集，若 $U_E$ 紧则 $S_E$ 紧，故 $U_E$ 也不紧。$\square$

> **补充（这条定理的份量）**
>
> - 等价说法：**无限维赋范空间不是局部紧的**（每个点的每个邻域都不紧）。
> - 紧性在度量空间里等价于序列紧，所以上面的「造出一列两两距离 $\ge3/4$」就足以否证紧性。
> - 这是「弱拓扑」出场的根本动机之一：范数拓扑下单位球永不紧，换成 **weak / weak\*** 拓扑后才可能紧（Banach–Alaoglu 定理），而紧性正是极值存在、极限点存在的保障。这条线索通往第 8 章。
> - 注意 $3/4$ 只是个方便的数：任意 $\alpha\in(0,1)$ 都行。

### 2.4.4 Banach 不动点定理

**定理 2.4.9（Banach 不动点定理）** 设 $K$ 是 Banach 空间 $E$ 的**非空闭**子集，$\varphi:K\to K$ 是**压缩**映射，即存在常数 $0<\rho<1$ 使

$$
\lVert\varphi(x)-\varphi(y)\rVert\le\rho\lVert x-y\rVert,\qquad\forall x,y\in K. \tag{2.12}
$$

则 $\varphi$ 在 $K$ 中有唯一不动点，即存在唯一的 $z_0\in K$ 使 $\varphi(z_0)=z_0$。

**证明** 任取 $x_0\in K$，令 $x_{n+1}=\varphi(x_n)$（$n=0,1,2,\dots$）。则

$$
\lVert x_{n+1}-x_n\rVert=\lVert\varphi(x_n)-\varphi(x_{n-1})\rVert\le\rho\lVert x_n-x_{n-1}\rVert\le\rho^2\lVert x_{n-1}-x_{n-2}\rVert\le\dots\le\rho^n\lVert x_1-x_0\rVert.
$$

若 $m>n$，则

$$
\lVert x_m-x_n\rVert\le\sum_{i=n}^{m-1}\lVert x_{i+1}-x_i\rVert\le\sum_{i=n}^{m-1}\rho^i\lVert x_1-x_0\rVert\le\frac{\rho^n}{1-\rho}\lVert x_1-x_0\rVert.
$$

故 $(x_n)_{n\in\mathbb N}$ 是 $E$ 中的 Cauchy 列。由 $E$ 完备，$x_n\to z_0$ 对某 $z_0\in E$；由 $K$ 闭，$z_0\in K$。不等式 (2.12) 说明 $\varphi$ 连续，故 $\varphi(x_n)\to\varphi(z_0)$。在 $x_{n+1}=\varphi(x_n)$ 两端取极限，得 $z_0=\varphi(z_0)$。

**唯一性。** 设 $u\in K$ 且 $\varphi(u)=u$，则由

$$
\lVert u-z_0\rVert=\lVert\varphi(u)-\varphi(z_0)\rVert\le\rho\lVert u-z_0\rVert
$$

与 $0<\rho<1$ 得 $u=z_0$。$\square$

> **要点（三个条件都不可省）**
>
> | 条件 | 省掉会怎样 |
> |---|---|
> | $E$ 完备 | 迭代列只是 Cauchy 列，可能不收敛 |
> | $K$ 闭 | 极限点可能掉出 $K$，不动点不存在 |
> | $\rho<1$ | 例如 $K=[1,\infty)$、$\varphi(x)=x+\frac1x$ 满足 $\lvert\varphi(x)-\varphi(y)\rvert<\lvert x-y\rvert$ 却无不动点（练习 11） |
>
> 顺带得到**先验误差估计**：$\lVert x_n-z_0\rVert\le\dfrac{\rho^n}{1-\rho}\lVert x_1-x_0\rVert$ —— 这是数值迭代里判断「迭代到第几步」的标准公式。
>
> 反过来，只要把 $\rho<1$ 弱化成 $\lVert\varphi(x)-\varphi(y)\rVert<\lVert x-y\rVert$，就不再有唯一性；但**再加 $K$ 紧**，结论仍然成立（练习 11）。

> 本节练习题及解答已汇总至 [[22-习题汇总与解析（第1–3章：度量、Banach与Hilbert空间）]]。

## 订正

1. **定理 2.4.9 证明末句的映射写错。** 原文在导出 $z_0=\varphi(z_0)$ 时写「$\varphi(x_n)\to\varphi(x_0)$」；$x_n\to z_0$ 才是已证事实，故应为 $\varphi(x_n)\to\varphi(z_0)$。（若真取 $x_0$，只能得到 $z_0=\varphi(x_0)$，与 $x_0$ 的任意性矛盾。）
2. **定理 2.4.9 的迭代起点与递推式不一致。** 原文写「set $x_{n+1}=\varphi(x_n)$ for $n=1,2,\dots$」，但其后立即用到 $x_0$ 与 $\lVert x_1-x_0\rVert$，故递推应从 $n=0$ 起。本文已改。
3. **定理 2.4.4 证明中那个级数下标从 $1$ 起是笔误。** 原文写 $x_{n_1}+\sum_{k=1}^\infty(x_{n_k}-x_{n_{k-1}})$，但 $x_{n_0}$ 未定义；应为 $\sum_{k=2}^\infty$。本文已改。
4. **定理 2.4.5 的「唯一」未给证明**（原文指向参考书）。本文在 2.4.2 补充里给出标准论证：在稠密子集上定义等距，再用完备性延拓。
5. **练习 5 的记号自相矛盾**：定义的是 $\ell^{\infty,0}$，提问却写 $\ell^\infty_c$；且按字面「只有有限多个不同的取值」定义的集合不是线性子空间。本文在答案里把两种读法都算了：按 $c_{00}$ 理解闭包是 $c_0$，按字面理解闭包是整个 $\ell^\infty$。
6. **练习 10 的等号应为闭包。** 「$V=\bigcup_{n=1}^\infty V_n$」在 $V$ 无限维时**不可能**成立：有限维子空间闭且无处稠密，可数并仍无处稠密，与 $V$ 完备（Baire）矛盾。正确说法是 $V=\overline{\bigcup_nV_n}$，本文已按此证明。
7. **练习 4 缺一个前提。** 若 $E$ 有限维，题面的可数集可以取成 $\{x_n\}\equiv x_0\ne0$，此时 $E$ 当然是 Banach 空间 —— 题面应理解为「该可数集是 $E$ 的 Hamel 基」。

---

## 下一步

第 2 章至此结束。第 3 章起进入**另一半支柱：Hilbert 空间** —— 给赋范空间再装一个内积，于是「长度」之外还有「夹角」，最佳逼近、正交分解、正交基全都随之而来。

---

系列：[[01-预备·Zorn引理与向量空间]] · [[02-度量空间与拓扑空间]] · [[03-拓扑向量空间]] · [[04-赋范空间]] · [[05-Banach空间]] · [[06-可分Banach空间]] · [[08-Hilbert空间·基本性质]] · [[09-Hilbert空间·最佳逼近]] · [[10-Hilbert空间·正交分解]] · [[11-Hilbert空间·正交基]] · [[12-连续线性算子·有界性与算子范数]] · [[13-连续线性算子·连续线性泛函与弱拓扑]] · [[14-连续线性算子·对偶空间的例子]] · [[15-连续线性算子·伴随算子]] · [[16-连续线性算子·投影算子]] · [[17-大定理·Hahn-Banach延拓定理]] · [[18-大定理·半范数与Minkowski泛函]] · [[19-大定理·分离定理]] · [[20-大定理·一致有界原理]] · [[21-大定理·开映射与闭图像定理]]
