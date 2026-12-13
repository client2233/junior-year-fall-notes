# 22 习题汇总与解析（第 1–3 章：度量、Banach 与 Hilbert 空间）

> 本文件汇总《泛函分析》第 1–3 章（[[01-预备·Zorn引理与向量空间]] 至 [[11-Hilbert空间·正交基]]）的全部课后练习、核心分析要点与完整解答。
> 第 4–5 章习题见 [[23-习题汇总与解析（第4–5章：连续线性算子与四大定理）]]。

## §1.2 Zorn 引理与向量空间（[[01-预备·Zorn引理与向量空间]]）

1. 设 $M$ 是 $X$ 的子空间，在 $X$ 上定义等价关系 $x\sim y\iff x-y\in M$。商空间 $X/M$ 是等价类 $[x]=\{x+m:m\in M\}$ 之集。验证按 $[x]+[y]=[x+y]$、$\lambda[x]=[\lambda x]$ 它成为 $\mathbb K$ 上的向量空间，且商映射 $Q:x\mapsto[x]$ 线性。
2. 设 $Z$ 是 $X$ 的线性无关子集，证明 $X$ 有包含 $Z$ 的 Hamel 基。
3. 在例 1.2.2 中，若 $\mathbb K=\mathbb R$，证明每个满足 $\int_0^1 f=0$ 的连续实值函数 $f$ 必在 $[0,1]$ 中某点取零值。

### 1.2.4 练习答案

**1.** 先说明运算与代表元无关：若 $x\sim x'$、$y\sim y'$，即 $x-x'\in M$、$y-y'\in M$，则

$$
(x+y)-(x'+y')=(x-x')+(y-y')\in M,\qquad \lambda x-\lambda x'=\lambda(x-x')\in M,
$$

故 $[x+y]$、$[\lambda x]$ 不依赖代表元的选取。再逐条验证向量空间公理，全部由 $X$ 中相应的公理取代表元读出，例如

$$
([x]+[y])+[z]=[x+y+z]=[x]+([y]+[z]).
$$

零元是 $[0]=M$，$[x]$ 的负元是 $[-x]$。商映射 $Q$ 的线性是定义的直接改写：$Q(x+y)=[x+y]=[x]+[y]$、$Q(\lambda x)=\lambda[x]$；且 $Q$ 满射、$\ker Q=M$。$\square$

**2.** 令

$$
\mathcal P=\{Y\subseteq X:\ Z\subseteq Y,\ Y\ \text{线性无关}\},
$$

按包含排序。$\mathcal P\ne\varnothing$（$Z\in\mathcal P$）。任取链 $\{Y_\alpha\}$，其并 $Y=\bigcup_\alpha Y_\alpha$ 仍线性无关：任一有限子集 $\{v_1,\dots,v_n\}\subseteq Y$ 的每个 $v_i$ 各属于某个 $Y_{\alpha_i}$，而链是全序的，故存在 $\alpha$ 使全部 $v_i\in Y_\alpha$，由 $Y_\alpha$ 线性无关得 $\lambda_i=0$。于是 $Y$ 是链的上界，Zorn 引理给出极大元 $Y_0\supseteq Z$。

若 $\operatorname{span}Y_0\ne X$，取 $x\in X\setminus\operatorname{span}Y_0$，则 $Y_0\cup\{x\}$ 线性无关：若有 $\lambda x+\sum\lambda_iy_i=0$ 且 $\lambda\ne0$，则 $x=-\lambda^{-1}\sum\lambda_iy_i\in\operatorname{span}Y_0$，矛盾；故 $\lambda=0$，再得各 $\lambda_i=0$。这与 $Y_0$ 的极大性矛盾。所以 $\operatorname{span}Y_0=X$，$Y_0$ 是含 $Z$ 的 Hamel 基。$\square$

**3.** 反设 $f$ 在 $[0,1]$ 上处处不为零。$f$ 连续、$[0,1]$ 连通，故 $f([0,1])$ 是 $\mathbb R\setminus\{0\}$ 中的连通集，因而不含 $0$ 的区间只有 $(-\infty,0)$ 与 $(0,\infty)$ 两种可能：

$$
f>0\ \text{于}\ [0,1]\quad\text{或}\quad f<0\ \text{于}\ [0,1].
$$

两种情形都使 $\int_0^1f\ne0$（连续严格同号函数的积分严格同号），与 $\int_0^1f=0$ 矛盾。$\square$

> **要点** 这条练习说明：实情形下 $\{f:\int_0^1f=0\}$ 中**没有**严格正（或严格负）的函数。它的用途在 2.1 节：若想在 $C[0,1]$ 上用 $\lVert f\rVert=\lvert\int_0^1f\rvert$ 定义范数，正定性会失败 —— 一切零积分的连续函数都被「看成 $0$」，而它们非零。要救只能取商空间 $C[0,1]/\ker(\int)$。

---

## §1.3 度量空间（[[02-度量空间与拓扑空间]]）

1. 若 $d$ 是 $X$ 上的度量，证明 $\tilde d(x,y)=\dfrac{d(x,y)}{1+d(x,y)}$ 也是 $X$ 上的度量。
2. 设 $(X,d_X),(Y,d_Y)$ 是度量空间，证明 $(X\times Y,\rho_s)$ 是度量空间，其中

   $$
   \rho_s\bigl((x_1,y_1),(x_2,y_2)\bigr)=\begin{cases}\bigl[d_X(x_1,x_2)^s+d_Y(y_1,y_2)^s\bigr]^{1/s},&1\le s<\infty,\\[2pt] \max\{d_X(x_1,x_2),d_Y(y_1,y_2)\},&s=\infty.\end{cases}
   $$

   进一步，若 $X,Y$ 可分，证明 $(X\times Y,\rho_s)$ 可分。

**答案**

**1.** 记 $\varphi(t)=t/(1+t)$，则 $\tilde d=\varphi\circ d$。正定性与对称性直接继承。三角不等式只需两步：

**(i)** $\varphi$ 在 $[0,\infty)$ 上严格增。

**(ii)** $\varphi(a+b)\le\varphi(a)+\varphi(b)$（$a,b\ge0$），因为

$$
\frac{a}{1+a}+\frac{b}{1+b}-\frac{a+b}{1+a+b}=\frac{ab(a+b+2)}{(1+a)(1+b)(1+a+b)}\ge0 .
$$

于是

$$
\tilde d(x,z)=\varphi\bigl(d(x,z)\bigr)\le\varphi\bigl(d(x,y)+d(y,z)\bigr)\le\varphi\bigl(d(x,y)\bigr)+\varphi\bigl(d(y,z)\bigr)=\tilde d(x,y)+\tilde d(y,z).
$$

$\square$

> **要点** $\tilde d$ 与 $d$ 诱导**同一个拓扑**（$\tilde d<\varepsilon\iff d<\varepsilon/(1-\varepsilon)$，两种球互相包含），但 $\tilde d\le1$ 而 $d$ 无界，故二者**不等价**（不存在 $c,C>0$ 使 $c\tilde d\le d\le C\tilde d$）。这正是 1.4.6 练习 2 要的例子。

**2.** **是度量。** 正定性：$\rho_s=0\iff d_X=d_Y=0\iff x_1=x_2,\ y_1=y_2$。对称性显然。$1\le s<\infty$ 时 $\rho_s$ 就是 $\mathbb R^2$ 中向量 $\bigl(d_X(x_1,x_2),d_Y(y_1,y_2)\bigr)$ 的 $\ell^s$ 范数，三角不等式即 Minkowski 不等式（定理 2.1.9 的二维特例）；$s=\infty$ 时是 $\max$，三角不等式逐项比较即得。记 $p_i=(x_i,y_i)$，$s=\infty$ 的情形为

$$
d_X(x_1,x_3)\le d_X(x_1,x_2)+d_X(x_2,x_3)\le\rho_\infty(p_1,p_2)+\rho_\infty(p_2,p_3),
$$

对 $d_Y$ 同样，再取两者最大即得 $\rho_\infty(p_1,p_3)\le\rho_\infty(p_1,p_2)+\rho_\infty(p_2,p_3)$。

**可分。** 设 $D_X,D_Y$ 是可数稠密集，则 $D_X\times D_Y$ 可数。任取 $(x,y)$ 与 $\varepsilon>0$，取 $a\in D_X$ 使 $d_X(x,a)<\varepsilon$、$b\in D_Y$ 使 $d_Y(y,b)<\varepsilon$，则

$$
\rho_s\bigl((x,y),(a,b)\bigr)\le\bigl(\varepsilon^s+\varepsilon^s\bigr)^{1/s}=2^{1/s}\varepsilon\quad(s<\infty),\qquad \rho_\infty\le\varepsilon .
$$

故 $D_X\times D_Y$ 在 $(X\times Y,\rho_s)$ 中稠密，乘积可分。$\square$

---

## §1.4 拓扑空间（[[02-度量空间与拓扑空间]]）

1. 设 $(F_\lambda)_{\lambda\in\Lambda}$ 是紧度量空间 $X$ 的闭子集族，且任意有限个之交非空，证明 $\bigcap_{\lambda\in\Lambda}F_\lambda\ne\varnothing$。
2. 举出一例说明两个不等价的度量可以定义同一拓扑。

**答案**

**1.** 反设 $\bigcap_\lambda F_\lambda=\varnothing$。则 $\{X\setminus F_\lambda\}_{\lambda\in\Lambda}$ 是 $X$ 的开覆盖（每个 $F_\lambda$ 闭）。$X$ 紧，故有有限子覆盖 $X=\bigcup_{i=1}^n(X\setminus F_{\lambda_i})$，取补得 $\bigcap_{i=1}^nF_{\lambda_i}=\varnothing$，与「任意有限交非空」矛盾。$\square$

> **要点** 这就是**有限交性质**：紧 $\iff$ 任意具有有限交性质的闭集族有非空交。注意 $X$ 的紧性不可省 —— $X=(0,1)$（不紧）取 $F_n=(0,1/n]$ 即反例。

**2.** 取 $X=\mathbb R$、$d(x,y)=\lvert x-y\rvert$、$\tilde d(x,y)=\dfrac{\lvert x-y\rvert}{1+\lvert x-y\rvert}$。由 1.3.4 练习 1，$\tilde d$ 是度量，且

$$
\tilde d(x,y)<\varepsilon\iff d(x,y)<\frac{\varepsilon}{1-\varepsilon},
$$

故两种球族互相包含，诱导**同一个拓扑**（同一个收敛概念）。

但两者**不等价**：$\tilde d\le1$，而 $d$ 无界。若存在 $C>0$ 使 $d\le C\tilde d$，取 $x=0$、$y=n$ 得 $n\le C$，对一切 $n$ 不可能。$\square$

> **要点** 「等价度量」是比「同一拓扑」更强的要求。有界化 $\tilde d=d/(1+d)$ 是最便宜的构造：它把无界度量压成有界的，同时不动拓扑。

---

## §1.5 拓扑向量空间（[[03-拓扑向量空间]]）

1. 设 $\dim X\ge2$，$Y\subseteq X$ 是真子空间，$\tau=\{\varnothing,\ Y\setminus\{0\},\ X\}$。证明加法 $+:X\times X\to X$ 不连续，但数乘 $\cdot:\mathbb K\times X\to X$ 连续。
2. 设 $X,Y$ 是 TVS，$\varphi:X\to Y$ 线性，$\pi:X\to X/N$ 是商映射（$N$ 是 $X$ 的闭子空间）。若 $\varphi|_N=0$，证明存在唯一线性映射 $f:X/N\to Y$ 使 $\varphi=f\circ\pi$；并证明 $\varphi$ 连续 $\iff$ $f$ 连续。
3. 设 $A,B\subseteq X$（TVS）。证明：$A$ 开 $\Rightarrow$ $A+B$ 开；$A,B$ 凸 $\Rightarrow$ $A+B$、$A-B$ 凸。
4. 证明 TVS $X$ 中唯一的开子空间是 $X$ 本身。
5. 设 $Y$ 是 TVS $X$ 的子空间，证明闭包 $\overline Y$ 也是 $X$ 的子空间。
6. 设 $X$ 是 TVS，$K$ 紧、$F$ 闭，证明 $K+F$ 是 $X$ 中闭集。
7. 设 $X$ 是 TVS，$A\subseteq X$ 是凸集。证明：
   (i) 若 $x\in\operatorname{int}A$、$y\in A$，则 $\{\lambda x+(1-\lambda)y:\lambda\in(0,1)\}\subseteq\operatorname{int}A$；
   (ii) $\operatorname{int}A$ 与 $\overline A$ 都是凸集；
   (iii) 若 $\operatorname{int}A\ne\varnothing$，则 $\operatorname{int}(\overline A)=\operatorname{int}A$ 且 $\overline{\operatorname{int}A}=\overline A$。
8. 证明任何 TVS $X$ 都是完全正则的：对任意 $x\in X$ 与 $x$ 的开邻域 $U$，存在连续函数 $f:X\to[0,1]$ 使 $f(x)=1$ 且在 $U$ 外 $f=0$。
9. 设 $f,g_1,\dots,g_n$ 是向量空间 $X$ 上的线性泛函，且 $\bigcap_{i=1}^n\ker g_i\subseteq\ker f$。证明 $f=\sum_{i=1}^n\lambda_ig_i$（$\lambda_i\in\mathbb K$）。
10. 证明 TVS 上线性泛函 $f$ 的核 $\ker f$ 或闭或稠密。
11. 证明 TVS $X$ 有紧开集 $\iff$ $\dim X<\infty$。
12. 证明每个 $n$ 维 TVS 都线性同胚于 $\mathbb K^n$。
13. 证明 $\operatorname{conv}B$、$\operatorname{bal}B$、$\operatorname{acx}B$ 分别是含 $B$ 的**最小**凸集、最小平衡集、最小绝对凸集。
14. 证明引理 1.5.16。
15. 设 $f:X\to\mathbb K$ 是 TVS 上非零连续线性泛函，证明 $U=\{x\in X:f(x)<1\}$ 是含 $0$ 的开凸集。并举出一个**不存在非零连续线性泛函**的 TVS。

    **提示的用法**（教材此处提示自相矛盾，值得留意）：教材写

    $$
    \ell^{\frac12}=\Bigl\{(x_n)_{n\in\mathbb N}:\sum_{n=1}^\infty|x_n|^{\frac12}<\infty\Bigr\},\qquad d(x,y)=\Bigl(\sum_{n=1}^\infty|x_n-y_n|^{\frac12}\Bigr)^{\frac12},
    $$

    但正文里又把定义条件印成 $\sum|x_n|^2<\infty$（那就是 $\ell^2$，局部凸、连续泛函极多，不可能作反例）。按 $\ell^{1/2}$ 的字面含义（指数 $p=\frac12<1$）才是对的。标准反例：
    - $\ell^p$（$0<p<1$），度量 $d(x,y)=\sum_{n\ge1}|x_n-y_n|^p$；
    - $L^p[0,1]$（$0<p<1$），度量 $d(f,g)=\int_0^1|f-g|^p$。

    此时单位球不凸，故 $0$ 没有开凸邻域，由课文末尾引用的定理 5.2.7 即知不存在非零连续线性泛函。

### 练习答案

**1.** 题面缺一个隐含条件 $Y\ne\{0\}$：若 $Y=\{0\}$，则 $\tau=\{\varnothing,\varnothing,X\}$ 是平凡拓扑，一切映射都连续，加法当然连续。以下设 $Y\ne\{0\}$。

先看清 $\tau$ 有多粗：$0\notin Y\setminus\{0\}$，故 **$0$ 的唯一开邻域是 $X$**，于是任何网都收敛到 $0$；而 $y\in Y\setminus\{0\}$ 的邻域只有 $Y\setminus\{0\}$ 与 $X$。

**加法不连续。** 取 $x\in Y\setminus\{0\}$、$z\in X\setminus Y$（$Y$ 真子空间保证这样的 $z$ 存在），考虑常网

$$
x_\alpha\equiv x,\qquad y_\alpha\equiv z .
$$

$x_\alpha\to x$ 显然；$y_\alpha\to0$ 也成立，因为 $0$ 只有邻域 $X$。故 $(x_\alpha,y_\alpha)\to(x,0)$，其和应为 $x$。但

$$
x_\alpha+y_\alpha=x+z\notin Y,
$$

和网从不进入 $x$ 的邻域 $Y\setminus\{0\}$，故 $x_\alpha+y_\alpha\not\to x$。加法在 $(x,0)$ 处间断。

**数乘连续。** 设 $(\lambda_\alpha,x_\alpha)\to(\lambda_0,x_0)$。若 $\lambda_0x_0\in Y\setminus\{0\}$，则 $\lambda_0\ne0$ 且 $x_0\in Y\setminus\{0\}$；$x_\alpha\to x_0$ 给出 $x_\alpha\in Y\setminus\{0\}$ 最终成立，$\lambda_\alpha\to\lambda_0\ne0$ 给出 $\lambda_\alpha\ne0$ 最终成立，故 $\lambda_\alpha x_\alpha\in Y\setminus\{0\}$ 最终成立。若 $\lambda_0x_0\notin Y\setminus\{0\}$，其唯一邻域是 $X$，收敛自动。$\square$

**2.** **存在性。** 定义 $f([x])=\varphi(x)$。若 $[x]=[x']$，则 $x-x'\in N$，故 $\varphi(x)-\varphi(x')=\varphi(x-x')=0$，$f$ 良定义；线性由 $\varphi$ 线性与商运算的定义直接读出。**唯一性**：$\pi$ 满射，$f\circ\pi=\varphi$ 在 $E/N$ 上处处确定了 $f$。

**连续性。** 若 $f$ 连续，则 $\varphi=f\circ\pi$ 连续（$\pi$ 连续）。反之设 $\varphi$ 连续，取 $Y$ 中开集 $O$，则

$$
f^{-1}(O)=\pi\bigl(\varphi^{-1}(O)\bigr)
$$

（用了 $\pi$ 满射：$[x]\in f^{-1}(O)\iff\varphi(x)\in O\iff x\in\varphi^{-1}(O)$）。商映射是开映射，故 $f^{-1}(O)$ 开，$f$ 连续。$\square$

**3.** **$A$ 开 $\Rightarrow A+B$ 开。** $A+B=\bigcup_{b\in B}(A+b)$，而平移 $x\mapsto x+b$ 是同胚（命题 1.5.10），把开集映成开集，故每一项开，并开。

**凸性。** 设 $a_i\in A$、$b_i\in B$、$t\in[0,1]$，则

$$
t(a_1+b_1)+(1-t)(a_2+b_2)=\bigl(ta_1+(1-t)a_2\bigr)+\bigl(tb_1+(1-t)b_2\bigr)\in A+B .
$$

对 $A-B$ 只需注意 $A-B=A+(-B)$，而 $-B$ 凸（数乘 $-1$ 是线性同构）。$\square$

**4.** 设 $U$ 是开子空间且 $U\ne\varnothing$。取 $x_0\in U$，则 $U-x_0$ 是 $0$ 的开邻域且仍是子空间（$U$ 平移过 $0$ 后等于 $U$，因为 $x_0\in U$）。$0$ 的邻域**吸收**每个点：对任意 $y\in X$，存在 $t>0$ 使 $ty\in U$（吸收性由「$0$ 的邻域」定义直接给出）。于是 $y=t^{-1}(ty)\in U$（$U$ 对纯量乘法封闭）。故 $U=X$。$\square$

**5.** 设 $Y$ 是子空间。$\overline Y$ 对加法封闭：若 $x,y\in\overline Y$，取网 $x_\alpha\to x$、$y_\beta\to y$（$x_\alpha,y_\beta\in Y$），由加法连续 $x_\alpha+y_\beta\to x+y$，而 $x_\alpha+y_\beta\in Y$，故 $x+y\in\overline Y$。对纯量乘法同理：$x_\alpha\to x\Rightarrow\lambda x_\alpha\to\lambda x\in\overline Y$。又 $0\in Y\subseteq\overline Y$，故 $\overline Y$ 是子空间。$\square$

**6.** 设网 $k_\alpha+f_\alpha\to z$（$k_\alpha\in K$、$f_\alpha\in F$）。$K$ 紧，故有子网 $k_{\alpha'}\to k\in K$。于是

$$
f_{\alpha'}=(k_{\alpha'}+f_{\alpha'})-k_{\alpha'}\longrightarrow z-k,
$$

而 $F$ 闭，故 $z-k\in F$，即 $z=k+(z-k)\in K+F$。这说明 $K+F$ 对网极限封闭，故闭。$\square$

**7.**

**(i)** 设 $x\in\operatorname{int}A$，取 $0$ 的邻域 $V$ 使 $x+V\subseteq A$。对 $\lambda\in(0,1)$、$y\in A$，令 $z=\lambda x+(1-\lambda)y$。则

$$
z+\lambda V=\lambda(x+V)+(1-\lambda)y\subseteq\lambda A+(1-\lambda)A\subseteq A,
$$

而 $\lambda V$ 是 $0$ 的邻域，故 $z\in\operatorname{int}A$。

**(ii)** $\operatorname{int}A$ 凸：设 $x,y\in\operatorname{int}A$、$\lambda\in(0,1)$。由 $y\in\operatorname{int}A\subseteq A$ 与 (i)（把 $x$ 与 $y$ 的角色对调）得 $\lambda x+(1-\lambda)y\in\operatorname{int}A$。$\overline A$ 凸：$A\times A\times[0,1]\ni(x,y,\lambda)\mapsto\lambda x+(1-\lambda)y$ 连续，把 $A\times A\times[0,1]$ 送到 $A$，取闭包得 $\overline A\times\overline A\times[0,1]\to\overline A$。

**(iii)** 设 $a\in\operatorname{int}A$，取平衡开邻域 $U'$ 使 $a+U'\subseteq A$，再取平衡开邻域 $U$ 使 $U+U\subseteq U'$。

*先证一个引理。* 若 $y\in\overline A$、$s\in[0,1)$，则 $q_s:=(1-s)a+sy\in\operatorname{int}A$，且 $q_s+(1-s)U\subseteq A$。
取 $y_n\in A$、$y_n\to y$，令 $q^{(n)}=(1-s)a+sy_n$。由 $A$ 凸，

$$
q^{(n)}+(1-s)U'=(1-s)(a+U')+sy_n\subseteq(1-s)A+sA\subseteq A .
$$

又 $q^{(n)}\to q_s$，取 $n$ 使 $q_s-q^{(n)}\in(1-s)U$，则

$$
q_s+(1-s)U=q^{(n)}+\bigl[(q_s-q^{(n)})+(1-s)U\bigr]\subseteq q^{(n)}+(1-s)(U+U)\subseteq q^{(n)}+(1-s)U'\subseteq A ,
$$

故 $q_s\in\operatorname{int}A$。（**这一步不能省**：每个 $q^{(n)}$ 都有一个半径固定的球含于 $A$，但 $A$ 不闭，光凭 $q^{(n)}\to q_s$ 推不出 $q_s\in A$ —— 必须把「同一个球」搬到 $q_s$ 上。）

*$\operatorname{int}\overline A\subseteq\operatorname{int}A$：* 设 $z\in\operatorname{int}\overline A$，取平衡开邻域 $W_0$ 使 $z+W_0\subseteq\overline A$。对 $w\in W_0$，$y=z+w\in\overline A$，由引理得 $(1-s)a+s(z+w)=q_s+sw\in\operatorname{int}A$，即

$$
q_s+sW_0\subseteq\operatorname{int}A,\qquad q_s=(1-s)a+sz .
$$

取 $s\in(1/2,1)$ 充分接近 $1$ 使 $(1-s)(z-a)\in W_0/4$。则对 $v\in W_0/4$，

$$
z+v=q_s+(1-s)(z-a)+v\in q_s+W_0/2\subseteq q_s+sW_0\subseteq\operatorname{int}A ,
$$

故 $z\in\operatorname{int}A$。

*$\overline{\operatorname{int}A}=\overline A$：* $\subseteq$ 由 $\operatorname{int}A\subseteq A$。反向：设 $z\in\overline A$，取 $b_n\in A\to z$，同上 $z_n=(1-\lambda)a+\lambda b_n\in\operatorname{int}A$，而 $z_n\to(1-\lambda)a+\lambda z$；令 $\lambda\to1$ 即得 $z\in\overline{\operatorname{int}A}$。$\square$

**8.** 分两步：TVS 的拓扑来自一个**平移不变的一致结构**，而一致空间都完全正则。

**第一步（一致化）。** 不妨设 $x=0$，$U$ 是 $0$ 的开邻域。由引理 1.5.17(c) 逐次取对称邻域 $V_n$ 使

$$
V_0\subseteq U,\qquad V_{n+1}+V_{n+1}\subseteq V_n\quad(n\ge0).
$$

令 $D_n=\{(x,y):x-y\in V_n\}$。则 $D_n$ 对称、$D_{n+1}\circ D_{n+1}\subseteq D_n$，且 $D_n[x]=x+V_n$，故 $\{D_n\}$ 是诱导原拓扑的一族一致结构基本元。

**第二步（造函数）。** 对上述 $\{V_n\}$ 令

$$
f(x)=\min\Bigl\{1,\ \inf\Bigl\{\sum_{i=1}^k2^{-n_i}:\ k\ge1,\ n_i\ge0,\ x\in V_{n_1}+\dots+V_{n_k}\Bigr\}\Bigr\}
$$

（$\inf\varnothing=+\infty$）。约定引理：**若 $\sum_i2^{-n_i}\le1$，则 $V_{n_1}+\dots+V_{n_k}\subseteq V_0$**。证法是把下标相同的两项合并（$V_n+V_n\subseteq V_{n-1}$，权重也相加 $2^{-n}+2^{-n}=2^{-(n-1)}$，两边同时不变），直到下标互异；若某个 $n_i=0$ 则和集已含于 $V_0$，否则下标互异且全 $\ge1$，权重和必 $<1$，此时要么 $k=1$（$V_{n_1}\subseteq V_1\subseteq V_0$），要么 $k\ge2$（$\subseteq V_1+V_1\subseteq V_0$）。

由此立刻得到两条：

- $f(0)=0$，且 $x\notin V_0$ 时 $f(x)=1$（由引理，任何表示都给出权重和 $>1$）。特别 $f=1$ 于 $U$ 外。
- **Lipschitz 型估计**：若 $x-y\in V_m$，则 $y\in\sum_iV_{n_i}$ 蕴含 $x\in\sum_iV_{n_i}+V_m$，故 $f(x)\le f(y)+2^{-m}$；交换 $x,y$ 得

$$
\lvert f(x)-f(y)\rvert\le2^{-m}\qquad(x-y\in V_m).
$$

这个估计对**一切** $x,y$ 成立，故 $f$ 一致连续，特别在 $0$ 处连续：给定 $\varepsilon$ 取 $m$ 使 $2^{-m}<\varepsilon$ 即可。

取 $g=1-f$：$g$ 连续、$g(x)=1$、$g=0$ 于 $U$ 外。这就证明了 $X$ 在每点有「分离点与闭集的连续函数」，即完全正则。$\square$

> **要点** 关键在于 $f$ 的估计是**一致**的：$x-y$ 落在 $V_m$ 里就给出 $2^{-m}$ 的界，与 $x$ 的位置无关。这正是「一致结构」的含义 —— 也解释了为什么一般 TVS 不需要局部凸就能完全正则，而要用 Hahn–Banach（需要局部凸）才能分离**凸集**。

**9.** 令 $\Phi:X\to\mathbb K^n$，$\Phi(x)=\bigl(g_1(x),\dots,g_n(x)\bigr)$。则 $\ker\Phi=\bigcap\ker g_i\subseteq\ker f$，故 $f$ 在 $\Phi$ 的纤维上为常数，于是存在线性映射 $h:\operatorname{im}\Phi\to\mathbb K$ 使 $f=h\circ\Phi$。把 $h$ 延拓为 $\mathbb K^n$ 上的线性泛函（有限维，取任一组基补全），得 $h(y)=\sum\lambda_iy_i$，于是

$$
f(x)=h\bigl(\Phi(x)\bigr)=\sum_{i=1}^n\lambda_ig_i(x).
$$

$\square$

> **要点** 这条是「有限个泛函的公共零点决定一切」：$\bigcap\ker g_i$ 的余维数 $\le n$，故 $f$ 落在 $g_1,\dots,g_n$ 的张成里。练习 4.2(1)(2) 的「弱连续泛函必为有限个坐标泛函的组合」用的正是它。

**10.** $\ker f$ 是子空间，故 $\overline{\ker f}$ 也是子空间（练习 5）。若 $\ker f$ 不闭，则 $\ker f\subsetneq\overline{\ker f}$。但 $\ker f$ 的余维数是 $1$（$f\ne0$ 时 $X/\ker f\cong\mathbb K$），大于 $\ker f$ 的子空间只能是 $X$ 本身，故 $\overline{\ker f}=X$。即 $\ker f$ 或闭或稠密。$\square$

> **补充** 若 $f\equiv0$ 则 $\ker f=X$，两种情形都算。这条与命题 1.5.14 合起来给出判据：**$f$ 连续 $\iff$ $\ker f$ 不稠密**。

**11.** 先看题面：若把 $\varnothing$ 也算「紧开集」，则 $(\Leftarrow)$ 对**任何** TVS 都平凡成立，而 $(\Rightarrow)$ 对非 Hausdorff 空间是假的（任一无限维向量空间装上平凡拓扑 $\{\varnothing,X\}$ 仍是 TVS，$X$ 既开又紧，但维数无限）。所以有内容的读法是「$X$ **Hausdorff**、紧开集 $O\ne\varnothing$」。此时 $(\Rightarrow)$ 成立，而 $(\Leftarrow)$ 要改成「有限维 $\Rightarrow$ 有紧**邻域**」：Hausdorff 有限维空间里**不存在非空的紧开集** —— 紧集必闭，非空且闭的开集只能是 $X$ 本身（$X\cong\mathbb K^n$ 连通），而 $\mathbb K^n$ 不紧。

($\Rightarrow$) 设 $O\ne\varnothing$ 紧且开。平移可设 $0\in O$。取平衡开邻域 $V$ 使 $V+V\subseteq O$，令 $W=\overline V$。则 $W\subseteq\overline{V+V}\subseteq\overline O=O$（$O$ 紧、$X$ Hausdorff 故 $O$ 闭），于是 $W$ 是紧集 $O$ 的闭子集，**紧**；又 $W$ 平衡且是 $0$ 的邻域。族 $\{x+W/2\}_{x\in W}$ 覆盖 $W$（取 $x=v$，$0\in W/2$），由 $W$ 紧取有限子覆盖

$$
W\subseteq\bigcup_{i=1}^n(x_i+W/2),\qquad x_i\in W,
$$

令 $M=\operatorname{span}\{x_1,\dots,x_n\}$。它是有限维子空间，因而闭（命题 1.5.19）。任取 $v\in W$，由覆盖 $v=x_{i_1}+u_1$（$u_1\in W/2$）；再对 $2u_1\in W$（$W$ 平衡）用覆盖得 $2u_1=x_{i_2}+u_2'$（$u_2'\in W/2$），即 $u_1=\frac12x_{i_2}+u_2$，$u_2\in W/4$；如此迭代（第 $k$ 步对 $2^{k-1}u_{k-1}\in W$ 用覆盖）：

$$
v=\sum_{j=1}^k2^{-(j-1)}x_{i_j}+2^{-k}w_k,\qquad w_k\in W .
$$

$W$ 紧故有界，$2^{-k}w_k\to0$，于是 $v\in\overline M=M$。故 $W\subseteq M$。又 $W$ 是 $0$ 的邻域，吸收每个点，$X=\bigcup_{t>0}tW\subseteq M$，故 $\dim X\le n$。

($\Leftarrow$，改成紧邻域版本) 设 $\dim X=n<\infty$。由命题 1.5.18，$X\cong\mathbb K^n$，闭单位球 $\overline{B(0,1)}$ 由 Heine–Borel 定理紧，且是 $0$ 的邻域 —— 这就是**紧邻域**（它并不开）。$\square$

> **注意** 迭代能用，靠的是每一步的余项**仍在 $W$ 里**（$W$ 平衡，$W/2\subseteq W$），而不是靠「$O-O\subseteq O$」—— 后者对一般开集不成立，是这条证明最容易写错的地方。另外 $W$ 必须取**闭**包（取开邻域就只是相对紧，凑不出有限子覆盖）。

**12.** 取 $X$ 的一组基 $e_1,\dots,e_n$，令 $T:\mathbb K^n\to X$、$T(\lambda_1,\dots,\lambda_n)=\sum\lambda_ie_i$。它是线性双射，且连续（有限和，向量运算连续）。$T^{-1}$ 连续等价于「$T$ 把开集映成开集」。把 $\mathbb K^n$ 上的欧氏拓扑用 $T$ 搬到 $X$ 上，得到 $X$ 上一个 Hausdorff 向量拓扑；而命题 1.5.18 断言有限维 Hausdorff TVS 上的向量拓扑**唯一**，故它就是 $X$ 原有的拓扑，$T$ 是线性同胚。$\square$

**13.** 只证最小性，其余是定义。设 $C\supseteq B$ 凸。由凸性对有限凸组合封闭（对 $n$ 归纳），引理 1.5.16(a) 的右端含于 $C$，故 $\operatorname{conv}B\subseteq C$；又 $\operatorname{conv}B$ 本身凸且含 $B$，故它是最小者。平衡集与绝对凸集同理：$\operatorname{bal}B$ 对 $\lvert\lambda\rvert\le1$ 的数乘封闭，$\operatorname{acx}B=\operatorname{conv}(\operatorname{bal}B)$ 既凸又平衡（引理 1.5.16 末句）。$\square$

**14.** 逐条验证。(a) 右端记作 $C$：$C$ 对凸组合封闭（把两组系数按权重合并），故凸；$B\subseteq C$（$n=1$）；任何含 $B$ 的凸集含 $C$，故 $C=\operatorname{conv}B$。(b) $\bigcup_{\lvert\lambda\rvert\le1}\lambda B$ 显然平衡且含 $B$；反之任何含 $B$ 的平衡集含每个 $\lambda b$，故相等。(c) $\operatorname{conv}(\operatorname{bal}B)$ 既凸（凸包）又平衡（$\lvert\mu\rvert\le1$ 时 $\mu\sum\alpha_jb_j=\sum(\mu\alpha_j)b_j$，而 $\sum\lvert\mu\alpha_j\rvert\le1$，仍在同一集合内），且被任何含 $B$ 的绝对凸集包含。末句：绝对凸 $\Rightarrow$ 凸（取 $\alpha+\beta=1$、$\alpha,\beta\ge0$）且平衡（取 $\alpha=\lambda$、$\beta=0$）；反之凸 + 平衡 $\Rightarrow$ 对 $\lvert\alpha\rvert+\lvert\beta\rvert\le1$，

$$
\alpha x+\beta y=\lvert\alpha\rvert(\alpha/\lvert\alpha\rvert)x+\lvert\beta\rvert(\beta/\lvert\beta\rvert)y\in\operatorname{conv}\bigl(\operatorname{bal}\{x,y\}\bigr)\subseteq B
$$

（$\alpha$ 或 $\beta$ 为 $0$ 时那一项直接消失）。$\square$

**15.** 取 $f\ne0$ 连续。$U=\{x:f(x)<1\}=f^{-1}\bigl((-\infty,1)\bigr)$ 是开集（$f$ 连续），凸（$f$ 线性，$(-\infty,1)$ 凸），且 $0\in U$（$f(0)=0<1$）。

**反例（不存在非零连续线性泛函的 TVS）**：$\ell^p$（$0<p<1$）配 $d(x,y)=\sum_n\lvert x_n-y_n\rvert^p$。三角不等式成立（$(a+b)^p\le a^p+b^p$，$0<p<1$），故它是 TVS。但它的单位球

$$
\{x:d(x,0)\le1\}=\Bigl\{x:\sum_n\lvert x_n\rvert^p\le1\Bigr\}
$$

**不凸**：取 $x=(1,0,\dots)$、$y=(0,1,0,\dots)$，则 $d(x,0)=d(y,0)=1$，而中点 $\frac{x+y}2$ 满足 $d\bigl(\frac{x+y}2,0\bigr)=2\cdot2^{-p}=2^{1-p}>1$（$p<1$）。于是 $0$ 没有开凸邻域；若存在非零连续线性泛函 $f$，则 $f^{-1}\bigl(\{\lvert\lambda\rvert<1\}\bigr)$ 就是 $0$ 的开凸邻域，矛盾。$\square$

> **要点** 这一条把「局部凸」这个词的必要性讲透了：$0<p<1$ 的 $\ell^p$ 是**拓扑向量空间但不是局部凸空间**，对偶空间只有 $\{0\}$。第 5 章 Hahn–Banach 定理的前提「局部凸」不能删。

---

## §2.1 赋范空间（[[04-赋范空间]]）

1. 若 $E$ 是线性空间，$p:E\to[0,\infty)$ 满足
   (a) $p(x)=0\iff x=0$；(b) $p(\lambda x)=|\lambda|p(x)$。
   证明 $p$ 是范数 $\iff$ $U_E:=\{x\in E:p(x)\le1\}$ 是凸集。
2. 证明：赋范空间 $E$ 的范数 $\lVert\cdot\rVert$ 所定义的范数拓扑是向量拓扑。
3. 证明范数函数关于范数拓扑连续，即

   $$
   x_n\to x\ \text{于}\ E\ \Longrightarrow\ \lVert x_n\rVert\to\lVert x\rVert\ \text{于}\ \mathbb R.
   $$

4. 赋范空间中的收敛列是有界列。
5. 设 $E$ 是赋范空间，$x_0,y_0\in E$ 且 $\lVert x_0+y_0\rVert=\lVert x_0\rVert+\lVert y_0\rVert$。证明对一切 $\lambda,\mu\ge0$，

   $$
   \lVert\lambda x_0+\mu y_0\rVert=\lambda\lVert x_0\rVert+\mu\lVert y_0\rVert.
   $$

6. 设 $T$ 是从赋范空间 $E_1$ **满射**到赋范空间 $E_2$ 的连续单射线性算子。证明 $T^{-1}$ 是线性算子。若 $T^{-1}$ 连续，则称 $T$ 是从 $E_1$ 到 $E_2$ 的**拓扑同构**，$E_1$ 与 $E_2$ **拓扑同构**。此时存在 $\alpha,\beta>0$ 使

   $$
   \alpha\lVert x\rVert\le\lVert Tx\rVert\le\beta\lVert x\rVert.
   $$

7. 设 $\mathcal P$ 是 $[0,1]$ 上多项式构成的向量空间。$\mathcal P$ 是 $C[0,1]$ 的线性子空间，故有 sup 范数 $\lVert\cdot\rVert_\infty$；又是 $L^1[0,1]$ 的线性子空间，故有另一个范数 $\lVert\cdot\rVert_1$。证明 $\lVert\cdot\rVert_\infty$ 与 $\lVert\cdot\rVert_1$ 在 $\mathcal P$ 上**不等价**。
8. 设 $a>0$，在 $C[0,1]$ 上考虑两个范数 $\lVert\cdot\rVert_\infty$ 与

   $$
   \lVert f\rVert_0=a\int_0^1|f(t)|\,dt,\qquad f\in C[0,1].
   $$

   证明 $\lVert f\rVert=\min\{\lVert f\rVert_\infty,\lVert f\rVert_0\}$ 是 $C[0,1]$ 上的范数 $\iff$ $a\le1$。
9. 设 $1<p<\infty$，$G=\{(\xi_n)_{n\in\mathbb N}\in\ell^p:\sum_{n=1}^\infty\xi_n=0\}$。证明 $G\subseteq\ell^p$ 不闭。
10. 全体多项式之集在 $C[-1,1]$ 中是开集吗？
11. 设 $E$ 是赋范空间，求出一切**含有球**的线性子空间 $E_0\subseteq E$。
12. 对任意 $1<p<\infty$，求元素 $a$ 使 $a\in\ell^p$ 但对一切 $1\le q\le p$ 都有 $a\notin\ell^q$。
13. 证明：若 $(E,\lVert\cdot\rVert_E)$ 是赋范空间，$W$ 是向量空间，$T:W\to E$ 是线性双射，则

    $$
    \lVert x\rVert_W:=\lVert Tx\rVert_E,\qquad\forall x\in W
    $$

    定义了 $W$ 上的范数。
14. 设 $U$ 是赋范空间 $E$ 的开子空间，证明 $U=E$。
15. 设 $E$ 是赋范空间，$M$ 是 $E$ 的闭线性子空间。证明

    $$
    \lVert[x]\rVert_{E/M}=\inf_{u\in M}\lVert x+u\rVert
    $$

    定义了商空间 $E/M$ 上的范数。

### 练习答案

**1.** ($\Rightarrow$) 范数满足三角不等式与齐次性，故 $U_E$ 凸：若 $p(x),p(y)\le1$、$t\in[0,1]$，则 $p(tx+(1-t)y)\le t+(1-t)=1$。

($\Leftarrow$) 只需三角不等式。设 $x,y\ne0$，令 $s=p(x)+p(y)>0$。由 $p\bigl(x/p(x)\bigr)=1$ 与 $p\bigl(y/p(y)\bigr)=1$ 知两点都在 $U_E$ 中，由凸性

$$
\frac{x+y}{s}=\frac{p(x)}{s}\cdot\frac{x}{p(x)}+\frac{p(y)}{s}\cdot\frac{y}{p(y)}\in U_E,
$$

即 $p(x+y)\le s=p(x)+p(y)$。$\square$

**2.** **加法**：设 $x_n\to x$、$y_n\to y$，则

$$
\lVert(x_n+y_n)-(x+y)\rVert\le\lVert x_n-x\rVert+\lVert y_n-y\rVert\to0 .
$$

**数乘**：设 $\lambda_n\to\lambda$、$x_n\to x$。$(\lambda_n)$ 有界（练习 4 的实数列版本），记 $M=\sup\lvert\lambda_n\rvert$，则

$$
\lVert\lambda_nx_n-\lambda x\rVert\le\lvert\lambda_n\rvert\lVert x_n-x\rVert+\lvert\lambda_n-\lambda\rvert\lVert x\rVert\le M\lVert x_n-x\rVert+\lvert\lambda_n-\lambda\rvert\lVert x\rVert\to0 .
$$

由命题 1.5.8（序列判据）即得范数拓扑是向量拓扑。$\square$

**3.** 由三角不等式的反向形式

$$
\bigl\lvert\lVert x_n\rVert-\lVert x\rVert\bigr\rvert\le\lVert x_n-x\rVert\to0 .
$$

$\square$

> **要点** 这说明范数 $\lVert\cdot\rVert:E\to\mathbb R$ 是 $1$-Lipschitz 的，于是单位球 $U_E=\lVert\cdot\rVert^{-1}\bigl([0,1]\bigr)$ 与单位球面都是闭集。

**4.** 设 $x_n\to x$。取 $\varepsilon=1$，存在 $N$ 使 $n>N$ 时 $\lVert x_n-x\rVert<1$，故

$$
\lVert x_n\rVert\le\lVert x\rVert+1\quad(n>N),\qquad \lVert x_n\rVert\le\max\{\lVert x_1\rVert,\dots,\lVert x_N\rVert,\lVert x\rVert+1\}.
$$

$\square$

**5.** 设 $\lVert x_0+y_0\rVert=\lVert x_0\rVert+\lVert y_0\rVert$。**先证「凸组合仍取等」**：对 $t\in[0,1]$ 记 $z_t=tx_0+(1-t)y_0$。一方面

$$
\lVert z_t\rVert\le t\lVert x_0\rVert+(1-t)\lVert y_0\rVert
$$

（三角不等式加齐次性）；另一方面由 $x_0+y_0=z_t+\bigl((1-t)x_0+ty_0\bigr)$ 得

$$
\lVert x_0\rVert+\lVert y_0\rVert=\lVert x_0+y_0\rVert\le\lVert z_t\rVert+\bigl\lVert(1-t)x_0+ty_0\bigr\rVert\le\lVert z_t\rVert+(1-t)\lVert x_0\rVert+t\lVert y_0\rVert,
$$

移项即得 $\lVert z_t\rVert\ge t\lVert x_0\rVert+(1-t)\lVert y_0\rVert$。两向不等式合起来：

$$
\lVert tx_0+(1-t)y_0\rVert=t\lVert x_0\rVert+(1-t)\lVert y_0\rVert\qquad(0\le t\le1).
$$

**再推到非负系数。** 取 $\lambda,\mu\ge0$。若 $\lambda+\mu=0$ 则两边为 $0$。若 $\lambda+\mu>0$，令 $t=\lambda/(\lambda+\mu)\in[0,1]$，则

$$
\lVert\lambda x_0+\mu y_0\rVert=(\lambda+\mu)\bigl\lVert tx_0+(1-t)y_0\bigr\rVert=(\lambda+\mu)\bigl(t\lVert x_0\rVert+(1-t)\lVert y_0\rVert\bigr)=\lambda\lVert x_0\rVert+\mu\lVert y_0\rVert .
$$

$\square$

> **要点** 这条说明：三角不等式取等时，$x_0$ 与 $y_0$ 之间的**整条线段**都取等（不只是端点）。它是严格凸性讨论的起点 —— 一般赋范空间（如 $\ell^\infty$）的等号集可以很大，$\ell^2$ 上则是「$x_0,y_0$ 同向」。

**6.** **$T^{-1}$ 线性**：$T^{-1}$ 存在（双射）。对 $y_i=Tx_i$，$T^{-1}(y_1+y_2)=T^{-1}\bigl(T(x_1+x_2)\bigr)=x_1+x_2$，同理 $T^{-1}(\lambda y)=\lambda T^{-1}y$。

**两不等式**：若 $T^{-1}$ 连续，则 $\beta=\lVert T\rVert<\infty$、$\gamma=\lVert T^{-1}\rVert<\infty$，于是

$$
\lVert Tx\rVert\le\beta\lVert x\rVert,\qquad \lVert x\rVert=\lVert T^{-1}Tx\rVert\le\gamma\lVert Tx\rVert\ \Longrightarrow\ \lVert Tx\rVert\ge\frac1\gamma\lVert x\rVert .
$$

取 $\alpha=1/\gamma>0$ 即可；若 $T^{-1}=0$（不可能，因 $T^{-1}$ 是双射）则另论。$\square$

**7.** 取 $p_n(t)=t^n$。则

$$
\lVert p_n\rVert_\infty=1,\qquad \lVert p_n\rVert_1=\int_0^1t^n\,dt=\frac1{n+1}\to0 .
$$

若两范数等价，存在 $C>0$ 使 $\lVert p_n\rVert_\infty\le C\lVert p_n\rVert_1$，即 $1\le C/(n+1)$ 对一切 $n$，$n\to\infty$ 得 $1\le0$，矛盾。$\square$

> **要点** 一般地，$\mathcal P$ 上 $\lVert\cdot\rVert_\infty\not\le C\lVert\cdot\rVert_1$，因为 $\lVert\cdot\rVert_1$ 看不见「集中在一点附近的高尖峰」。反方向 $\lVert\cdot\rVert_1\le\lVert\cdot\rVert_\infty$ 恒成立。

**8.** **$a\le1$ 时是范数。** 因 $\lVert f\rVert_1\le\lVert f\rVert_\infty$（区间长度为 $1$）且 $a\le1$，

$$
a\lVert f\rVert_1\le\lVert f\rVert_1\le\lVert f\rVert_\infty,
$$

故 $\lVert f\rVert=\min\{\lVert f\rVert_\infty,a\lVert f\rVert_1\}=a\lVert f\rVert_1$，是 $\lVert\cdot\rVert_1$ 的正倍数，当然是范数。

**$a>1$ 时三角不等式失败。** 取 $f\equiv1$，则 $\lVert f\rVert_\infty=1$、$\lVert f\rVert_1=1$，故 $\lVert f\rVert=\min\{1,a\}=1$。再取连续 $g\ge0$ 使

$$
\lVert g\rVert_\infty=1,\qquad \lVert g\rVert_1=\varepsilon>0\ \text{任意小}
$$

（高 $1$、底宽 $2\varepsilon$ 的三角帽）。则 $\lVert g\rVert=\min\{1,a\varepsilon\}=a\varepsilon$（取 $a\varepsilon<1$），而 $f+g\ge0$、$\lVert f+g\rVert_\infty=2$、$\lVert f+g\rVert_1=1+\varepsilon$，故

$$
\lVert f+g\rVert=\min\{2,\ a(1+\varepsilon)\}.
$$

若 $a(1+\varepsilon)\le2$，则 $\lVert f+g\rVert=a(1+\varepsilon)>1+a\varepsilon=\lVert f\rVert+\lVert g\rVert$（等价于 $a>1$）；若 $a(1+\varepsilon)>2$，则 $\lVert f+g\rVert=2>1+a\varepsilon$（因 $a\varepsilon<1$）。两种情形都违反三角不等式。$\square$

**9.** 直接构造一列 $G$ 中的点逼近 $G$ 外的点。令

$$
\xi^{(n)}=\bigl(1,\underbrace{-\tfrac1n,\dots,-\tfrac1n}_{n\ \text{个}},0,\dots\bigr),
$$

则 $\sum_k\xi^{(n)}_k=1-n\cdot\frac1n=0$，故 $\xi^{(n)}\in G$；而 $\xi^{(n)}-(1,0,\dots)$ 只有第 $2$ 到 $n+1$ 项非零、各为 $-\frac1n$，故

$$
\bigl\lVert\xi^{(n)}-(1,0,\dots)\bigr\rVert_p^p=n\cdot n^{-p}=n^{1-p}\longrightarrow0\quad(p>1).
$$

即 $G\ni\xi^{(n)}\to(1,0,\dots)$，而 $(1,0,\dots)\notin G$（其和为 $1\ne0$）。故 $G$ 不闭。$\square$

> **注意（不要走「泛函无界」这条捷径）** 很自然的想法是取 $f(\xi)=\sum_n\xi_n$，说它在 $\ell^p$ 上无界、故不连续、故 $\ker f$ 稠密，于是 $G$ 不闭。但 **$f$ 在 $\ell^p$ 上根本没有定义**：$1<p<\infty$ 时存在 $\xi\in\ell^p$ 而 $\sum\xi_n$ 发散，例如 $\xi_n=1/(n^{1/p}\log n)$ 有 $\sum\lvert\xi_n\rvert^p=\sum1/(n\log^pn)<\infty$ 而 $\sum\xi_n=\infty$。「无界」也就无从谈起 —— $G$ 只是「级数恰好收敛且和为 $0$」那片子集，必须直接构造逼近列。

**10. 不是。** 若多项式集 $\mathcal P$ 是开集，它是 $C[-1,1]$ 的非空开子空间，由 2.1.9 练习 14 必有 $\mathcal P=C[-1,1]$，而 $\lvert t\rvert\in C[-1,1]$ 不是多项式（无穷次可微性不同），矛盾。所以 $\mathcal P$ 不仅不开，而且**内部为空**：它在 $C[-1,1]$ 中稠密（Weierstrass），任何球都含有非多项式函数。

**11. 只有 $E$ 本身。** 设 $E_0$ 是线性子空间且含球 $B(x_0,r)$。对 $y\in B(0,r)$，$x_0+y\in B(x_0,r)\subseteq E_0$，且 $x_0\in E_0$（$x_0\in B(x_0,r)$），故 $y=(x_0+y)-x_0\in E_0$，即 $B(0,r)\subseteq E_0$。于是 $E_0$ 是 $0$ 的邻域，吸收每个点；对任意 $x$，取 $t>0$ 使 $tx\in B(0,r)\subseteq E_0$，则 $x=t^{-1}(tx)\in E_0$。$\square$

**12.** 题面应读作「对一切 $1\le q<p$」（$q=p$ 时 $a\in\ell^p$ 与 $a\notin\ell^q$ 自相矛盾）。取

$$
a_n=\frac{1}{n^{1/p}(\log n)^{2/p}}\quad(n\ge2),\qquad a_1=0 .
$$

则

$$
\sum_{n\ge2}\lvert a_n\rvert^p=\sum_{n\ge2}\frac{1}{n(\log n)^2}<\infty,
$$

故 $a\in\ell^p$。而对 $q<p$，指数 $q/p<1$，

$$
\sum_{n\ge2}\lvert a_n\rvert^q=\sum_{n\ge2}\frac{1}{n^{q/p}(\log n)^{2q/p}}=\infty,
$$

因为 $\sum n^{-\alpha}$ 在 $\alpha<1$ 时发散（对数因子不改变发散性）。故 $a\notin\ell^q$。$\square$

> **要点** 这就是「$\ell^p$ 严格递减」的显式证据：$\ell^p\subsetneq\ell^q$（$p<q$），而且递减是**严格**的。对数因子是常用的「卡在两个幂之间」的工具。

**13.** 正定性：$\lVert x\rVert_W=0\iff Tx=0\iff x=0$（$T$ 单射）。齐次性：$\lVert\lambda x\rVert_W=\lVert\lambda Tx\rVert_E=\lvert\lambda\rvert\lVert Tx\rVert_E$。三角不等式：$\lVert x+y\rVert_W=\lVert Tx+Ty\rVert_E\le\lVert Tx\rVert_E+\lVert Ty\rVert_E$。三式都用到 $T$ 线性。$\square$

**14.** 设 $U\subseteq E$ 是开子空间。若 $U\ne\varnothing$，取 $x_0\in U$，则 $0=x_0-x_0\in U$，故 $U$ 是 $0$ 的开邻域。存在 $r>0$ 使 $B(0,r)\subseteq U$，于是 $U$ 吸收每个点：对任意 $x\ne0$，$\frac{r}{2\lVert x\rVert}x\in B(0,r)\subseteq U$，由子空间对纯量乘法封闭得 $x\in U$。故 $U=E$（$U=\varnothing$ 也开，但是空集）。$\square$

**15.** **良定义**：若 $x'=x+u$（$u\in M$），则 $\{x'+w:w\in M\}=\{x+w:w\in M\}$，故下确界与代表元无关。**有限**：取 $u=0\in M$ 得 $\lVert[x]\rVert\le\lVert x\rVert$。

**正定**：若 $\lVert[x]\rVert=0$，取 $u_n\in M$ 使 $\lVert x+u_n\rVert\to0$，则 $x=\lim(-u_n)\in\overline M=M$（$M$ 闭），故 $[x]=[0]$。

**齐次**：$\lVert\lambda[x]\rVert=\inf_{u}\lVert\lambda x+u\rVert=\lvert\lambda\rvert\inf_{w}\lVert x+w\rVert$（令 $u=\lambda w$；$\lambda=0$ 时两边为 $0$）。

**三角**：对任意 $u,v\in M$，

$$
\lVert[x]+[y]\rVert\le\lVert x+y+u+v\rVert\le\lVert x+u\rVert+\lVert y+v\rVert,
$$

先对 $u$ 再对 $v$ 取下确界即得。$\square$

---

## §2.3 可分 Banach 空间与 Schauder 基（[[06-可分Banach空间]]）

1. 设 $e_k$ 是第 $k$ 个坐标为 $1$、其余为 $0$ 的纯量列。证明 $\{e_k:k=1,2,\dots\}$ 是 Banach 空间 $(c_0,\lVert\cdot\rVert_\infty)$ 的 Schauder 基。
2. 设 $e_k$ 同上，$e=(1,1,\dots)$ 为全坐标 $1$ 的列。证明 $\{e_k:k=1,2,\dots\}\cup\{e\}$ 是 Banach 空间 $(c,\lVert\cdot\rVert_\infty)$ 的 Schauder 基。
3. 设 $e_k$ 同上。证明 $1\le p<\infty$ 时 $\{e_k:k=1,2,\dots\}$ 是 Banach 空间 $(\ell^p,\lVert\cdot\rVert_p)$ 的 Schauder 基。
4. Banach 空间 $(\ell^\infty,\lVert\cdot\rVert_\infty)$ 有 Schauder 基吗？
5. Banach 空间 $(C[0,1],\lVert\cdot\rVert_\infty)$ 有 Schauder 基。提示：定义 $\varphi_0(x)=1$、$\varphi_1(x)=x$，并对 $n=2^k+i$（$i=1,2,\dots,2^k$，$k=0,1,2,\dots$；即 $k=0$ 时 $n=2$ 对应 $[0,1]$ 上帽函数，$k=1$ 时 $n=3,4$ 等）令

   $$
   \varphi_n(x)=\varphi_{2^k+i}(x)=\max\Bigl\{1-2^{k+1}\Bigl|x-\frac{2i-1}{2^{k+1}}\Bigr|,\ 0\Bigr\}.
   $$

   注意 $\varphi_{2^k+i}$ 在区间 $\bigl(\frac{i-1}{2^k},\frac{i}{2^k}\bigr)$ 外恒为 $0$。对 $f\in C[0,1]$，令 $a_0(f)=f(0)$、$a_1(f)=f(1)-f(0)$，并令

   $$
   a_n(f)=a_{2^k+i}(f)=f\Bigl(\frac{2i-1}{2^{k+1}}\Bigr)-\frac12\Bigl(f\Bigl(\frac{i-1}{2^k}\Bigr)+f\Bigl(\frac{i}{2^k}\Bigr)\Bigr).
   $$

   再令 $P_nf(x)=\sum_{j=0}^na_j(f)\varphi_j(x)$（$n=0,1,2,\dots$）。求证：
   (i) 画出 $\varphi_n$（$n=0,\dots,8$）的图像；
   (ii) $m\ne n$ 时 $a_m(\varphi_n)=0$，而 $a_n(\varphi_n)=1$；
   (iii) 若 $n>m$ 则 $P_n\varphi_m=\varphi_m$、$P_m\varphi_n=0$；
   (iv) $P_mP_n=P_{\min\{m,n\}}$；
   (v) $P_0f(0)=f(0)$，且当 $x=0,1$ 或 $x=\frac{2i-1}{2^{r+1}}$（$2^r+i\le n$）时 $P_nf(x)=f(x)$；
   (vi) $P_nf$ 是分段线性函数，且在节点 $(0,f(0))$、$(1,f(1))$、$\bigl(\frac{2i-1}{2^{r+1}},f\bigl(\frac{2i-1}{2^{r+1}}\bigr)\bigr)$（$2^r+i\le n$）上与 $f$ 相等；
   (vii) 由 $f$ 在 $[0,1]$ 上的一致连续性证明 $P_nf\to f$ 于 $\lVert\cdot\rVert_\infty$，从而 $f(x)=\sum_{n=0}^\infty a_n(f)\varphi_n(x)$；
   (viii) 反之，若 $\sum_{n=0}^\infty b_n\varphi_n$ 在 $C[0,1]$ 中一致收敛，则 $b_n=a_n(f)$ 对一切 $n$ 成立。

> **补充（练习答案）**
>
> **1、2、3 是同一件事。** 这三问只需说明「唯一性」，收敛性由范数的定义直接得到。
>
> - **1.** 设 $x=(\xi_n)\in c_0$、$\varepsilon>0$，取 $N$ 使 $|\xi_n|<\varepsilon$（$n>N$）。令 $\alpha_n=\xi_n$，则 $x-\sum_{i=1}^n\alpha_ie_i$ 只剩尾巴，其 $\lVert\cdot\rVert_\infty<\varepsilon$。唯一性：若 $x=\sum\alpha_ie_i$ 且 $\alpha_n\ne0$，则第 $n$ 个坐标恒为 $\alpha_n\ne0$，与极限在第 $n$ 个坐标等于 $0$ 矛盾（坐标泛函连续）。
> - **2.** 关键是 $c=c_0\oplus\mathbb Ke$，且 $\lVert\cdot\rVert_\infty$ 下 $\alpha_n=\xi_n-\xi_0$（$\xi_0=\lim\xi_n$）、$e$ 的系数 $=\xi_0$，故表示唯一。收敛性由 $\xi_n\to\xi_0$ 得到。
> - **3.** 完全同 1；尾巴由 $\sum_{k>N}|\xi_k|^p\to0$ 控制。
> - **4.** **没有。** 由定理 2.3.4，有 Schauder 基 $\Rightarrow$ 可分，而 $\ell^\infty$ 不可分（例 2.3.2(f)），故无基。
> - **5.** 这就是 **Schauder 系**：把 $[0,1]$ 按二分点不断加密，$\varphi_{2^k+i}$ 是第 $i$ 个 $k$-级子区间 $\bigl(\frac{i-1}{2^k},\frac{i}{2^k}\bigr)$ 上的**帽函数**（峰高 $1$、峰值点 $\frac{2i-1}{2^{k+1}}$），$a_n(f)$ 度量 $f$ 在该峰值点相对两端点连线的偏差。逐条：
>
>   　**(i)** $\varphi_0\equiv1$、$\varphi_1(x)=x$；$k=0,i=1$ 给出 $\varphi_2$ 为 $[0,1]$ 上的整段三角帽（峰在 $1/2$）；$k=1$ 给出 $\varphi_3,\varphi_4$ 为 $[0,\frac12]$、$[\frac12,1]$ 上的三角帽；$k=2$ 给出 $\varphi_5,\dots,\varphi_8$ 为四个四分之一区间上的三角帽（题面若写 $k=1,2,\dots$ 会漏掉 $n=2$）。
>
>   　**(ii)** 若 $m$ 与 $n$ 同级而 $m\ne n$：$\varphi_n$ 在该级的**所有**节点上取值 $0$（只有自己的峰值点非零），故 $a_m(\varphi_n)=0$。若 $\mathrm{lev}(m)>\mathrm{lev}(n)$：$\varphi_n$ 在更细的节点上仍为 $0$，同样得 $0$。若 $\mathrm{lev}(m)<\mathrm{lev}(n)$：$\varphi_n$ 的支撑区间 $\bigl(\frac{i-1}{2^k},\frac{i}{2^k}\bigr)$（$k=\mathrm{lev}(n)>m$）严格落在 $m$ 所在区间的**某一半内部**，而帽函数在支撑区间的两个端点取 $0$，故 $m$ 的三个节点（两端与中点）处 $\varphi_n$ 全为 $0$，$a_m(\varphi_n)=0-\frac{0+0}{2}=0$。（这里**不能**说「$\varphi_n$ 在 $m$ 区间上线性」—— 它是个帽子，中间有折点；真正用到的是「三点都取零」。）而 $a_n(\varphi_n)=1-\frac{0+0}{2}=1$（以及 $a_0(\varphi_0)=1$、$a_1(\varphi_1)=1-0=1$）。
>
>   　**(iii)** 由 (ii)，$P_n\varphi_m=\sum_{j\le n}a_j(\varphi_m)\varphi_j$ 只在 $j=m\le n$ 时留下 $\varphi_m$；$n>m$ 时故 $P_n\varphi_m=\varphi_m$，$m<n$ 时 $P_m\varphi_n=0$。
>
>   　**(iv)** 两边都作用在 $\varphi_i$ 上：$i\le\min$ 时都给 $\varphi_i$，$i>\min$ 时都由 (iii) 给 $0$；$\{\varphi_i\}$ 线性无关（各帽函数支撑区间互不包含、按层级严格缩小），故两算子相等。
>
>   　**(v)(vi)** 归纳可见 $P_nf$ 在每个 $k$-级子区间上是线性的，且在 $0,1$ 与已纳入的各峰值点上与 $f$ 相等 —— 它就是 $f$ 在「节点集」上的**分段线性插值**。理由：$a_n(f)\varphi_n$ 只在第 $n$ 个帽的支撑上非零，且在该支撑的两个端点取值 $0$、在峰值点取值 $a_n(f)$，正好把 $f$ 在该点的偏差补上。
>
>   　**(vii)** 设 $k$ 级子区间的长度为 $2^{-k}$。在该区间上 $f$ 与它的线性插值之差不超过 $2\omega_f(2^{-k})$（$\omega_f$ 是连续模），故 $\lVert P_nf-f\rVert_\infty\le2\omega_f\bigl(2^{-k(n)}\bigr)\to0$。于是 $f=\sum_na_n(f)\varphi_n$（按 $\lVert\cdot\rVert_\infty$ 收敛）。
>
>   　**(viii)** 若 $\sum b_n\varphi_n$ 一致收敛到 $f$，则每个 $a_m$ 是有限个点取值（在 $m\ge2$ 时是三点取值）的线性组合，因而在 $(C[0,1],\lVert\cdot\rVert_\infty)$ 上连续，可以逐项作用：$b_m=\sum_nb_na_m(\varphi_n)=a_m(f)$。故系数唯一。
>
>   　这条练习说明**可分性（例 2.3.2(c)）可以升级成「存在 Schauder 基」**，比抽象的稠密性结论强得多。

---

## §2.4 完备化、紧性与不动点（[[07-Banach空间·完备化与紧性]]）

1. 设 $E$ 是赋范空间。证明：$E$ 是 Banach 空间 $\iff$ $E$ 中任意一列半径趋于 $0$ 的递降闭球有非空交。
2. 设 $S$ 是 $\ell^2$ 中「只有有限多个非零项」的列构成的线性子空间。证明 $S$ 不闭。
3. 设 $S$ 是非空集，$E$ 是 $\mathbb R$ 上的 Banach 空间。令 $C^b(S,E)$ 为从 $S$ 到 $E$ 的有界连续函数构成的向量空间，配范数 $\lVert f\rVert_b=\sup_{s\in S}\lVert f(s)\rVert$。证明 $C^b(S,E)$ 是 Banach 空间。
4. 设线性空间 $E$ 含一个可数集 $(x_n)_{n\in\mathbb N}$，使每个 $x\in E$ 都可写成 $x_n$ 的有限线性组合。证明：不可能给 $E$ 配上范数使 $(E,\lVert\cdot\rVert)$ 成为 Banach 空间。
5. 令

   $$
   \ell^{\infty,0}=\{(x_n)_{n\in\mathbb N}\in\ell^\infty:\ x_n\ \text{中至多只有有限多个不同的值}\}.
   $$

   问：$\ell^\infty_c$ 在 $\ell^\infty$ 中的闭包是什么？
6. 令

   $$
   S=\Bigl\{(x_n)_{n\in\mathbb N}:\ \Bigl(\sum_{k=1}^nx_k\Bigr)_{n\in\mathbb N}\ \text{收敛}\Bigr\},
   $$

   并对 $x=(x_n)_{n\in\mathbb N}\in S$ 定义 $\lVert x\rVert=\sup_{n\in\mathbb N}\bigl|\sum_{k=1}^nx_k\bigr|$。证明 $(S,\lVert\cdot\rVert)$ 是 Banach 空间。
7. 设 $E$ 是赋范空间，$Y\subseteq E$ 是闭线性子空间。若 $Y$（带 $E$ 的范数）与 $E/Y$（带商范数）都完备，证明 $E$ 完备。
8. 设 $f:C[0,1]\to\mathbb R$，$f(x)=x(1)$。
   (a) 证明若在 $C[0,1]$ 上取通常范数，则 $f$ 连续。
   (b) 证明若在 $C[0,1]$ 上取 $p$-范数 $\lVert x\rVert_p=\bigl(\int_0^1|x(t)|^p\,\mathrm dt\bigr)^{1/p}$（$1<p<\infty$），则 $f$ 不连续。
9. $BV[0,1]$ 是 Banach 空间。
10. 证明 Banach 空间 $V$ 可分 $\iff$

    $$
    V=\bigcup_{n=1}^\infty V_n,
    $$

    其中 $(V_n)_{n\in\mathbb N}$ 是 $V$ 的有限维子空间。
11. 证明：若把定理 2.4.9 的条件弱化为

    $$
    \lVert\varphi(x)-\varphi(y)\rVert<\lVert x-y\rVert,\qquad\forall x,y\in K,
    $$

    则结论不成立；但若 $K$ 紧，在此弱化条件下结论仍成立。
12. 在 $C[0,1]$ 中定义两列 $(f_n)$、$(g_n)$：

    $$
    f_n(t)=\begin{cases}1-nt,&0\le t\le\dfrac1n,\\[4pt] 0,&\dfrac1n<t\le1;\end{cases}
    \qquad
    g_n(t)=\begin{cases}n^2t,&0\le t\le\dfrac1n,\\[4pt] n(2-nt),&\dfrac1n<t\le\dfrac2n,\\[4pt] 0,&\dfrac2n<t\le1.\end{cases}
    $$

    (i) 证明 $f_n\to0$ 于 $L^1$ 范数，但 $(f_n)$ 在 $[0,1]$ 上不逐点收敛到 $0$；
    (ii) 证明 $g_n\to0$ 在 $[0,1]$ 上逐点成立，但 $\lVert g_n\rVert_{L^1}=1$，故 $(g_n)$ 不按 $L^1$ 范数收敛到 $0$。
13. 给出定理 2.4.5 的完整证明。

### 练习答案

**1.** ($\Rightarrow$) 设 $E$ 完备，$\overline B(x_n,r_n)$ 递降且 $r_n\to0$。$m>n$ 时 $x_m\in\overline B(x_n,r_n)$，故 $\lVert x_m-x_n\rVert\le r_n\to0$，$(x_n)$ 是 Cauchy 列。设 $x_n\to x$，则对每个 $n$，$x$ 是 $x_m$（$m>n$）的极限而 $\overline B(x_n,r_n)$ 闭，故 $x\in\overline B(x_n,r_n)$。

($\Leftarrow$) 设 $(x_n)$ Cauchy。取子列使

$$
\lVert x_{n_{k+1}}-x_{n_k}\rVert\le2^{-(k+1)} .
$$

则闭球 $\overline B\bigl(x_{n_k},2^{-(k-1)}\bigr)$ 递降：若 $j>k$，则

$$
\lVert x_{n_j}-x_{n_k}\rVert\le\sum_{i=k}^{j-1}2^{-(i+1)}\le2^{-k}\le2^{-(k-1)} .
$$

由假设交非空，取 $x$ 在其中。则 $\lVert x-x_{n_k}\rVert\le2^{-(k-1)}\to0$，子列收敛，故原列收敛。$\square$

**2.** 取

$$
x=\Bigl(1,\tfrac12,\tfrac13,\dots\Bigr)\in\ell^2,\qquad x^{(n)}=\Bigl(1,\tfrac12,\dots,\tfrac1n,0,0,\dots\Bigr)\in S .
$$

则 $\lVert x^{(n)}-x\rVert_2^2=\sum_{k>n}k^{-2}\to0$，而 $x\notin S$（无限多个非零项）。故 $S$ 不闭。$\square$

**3.** 设 $(f_n)$ 在 $\lVert\cdot\rVert_b$ 下 Cauchy。对每个 $s$，$\lVert f_n(s)-f_m(s)\rVert\le\lVert f_n-f_m\rVert_b\to0$，故 $(f_n(s))$ 是 $E$ 中的 Cauchy 列，$E$ 完备给出 $f(s):=\lim f_n(s)$。取 $N$ 使 $n,m>N$ 时 $\lVert f_n-f_m\rVert_b<1$，则

$$
\sup_s\lVert f(s)\rVert\le\lVert f_N\rVert_b+1<\infty,
$$

故 $f$ 有界；且令 $m\to\infty$ 得 $n>N$ 时 $\lVert f_n-f\rVert_b\le1$，即 $f_n\to f$ 于 $\lVert\cdot\rVert_b$。最后 $f$ 连续：一致极限保持连续性（若每个 $f_n$ 连续，则对 $s_\alpha\to s$，$\lVert f(s_\alpha)-f(s)\rVert\le2\lVert f-f_n\rVert_b+\lVert f_n(s_\alpha)-f_n(s)\rVert$，先取 $n$ 大使第一项小于 $\varepsilon/2$，再由 $f_n$ 连续得第二项最终小于 $\varepsilon/2$）。$\square$

> **说明** 连续性的论证只用到「一致极限保连续」，与 $S$ 的拓扑无关；若 $S$ 上取离散拓扑，所有函数都连续，本题就退化为「有界函数空间完备」。

**4.** 题面需理解为「该可数集是 $E$ 的 Hamel 基」（否则 $E=\mathbb K$、$\{x_n\}\equiv1$ 是反例，而 $\mathbb K$ 当然是 Banach 空间）。此时 $E$ 无限维，且

$$
E=\bigcup_{n=1}^\infty F_n,\qquad F_n=\operatorname{span}\{x_1,\dots,x_n\}.
$$

每个 $F_n$ 是有限维子空间，因而**闭**（命题 1.5.19）；又 $F_n\ne E$（Hamel 基无限），故 $F_n$ 是闭的真子空间，内部为空（若含球则含 $0$ 的邻域，由 2.1.9 练习 11 得 $F_n=E$）。于是 $E$ 是可数个无处稠密集之并。若 $E$ 完备，Baire 纲定理要求其中某个 $F_n$ 有内点，矛盾。故 $E$ 不能是 Banach 空间。$\square$

**5.** 题面有两处记号不一致（定义 $\ell^{\infty,0}$、提问 $\ell^\infty_c$），两种读法答案不同：

**(一) 若 $\ell^\infty_c$ 指 $c_{00}$（有限支撑）**，则 $\overline{c_{00}}=c_0$。$\subseteq$：$c_{00}\subseteq c_0$ 且 $c_0$ 闭。$\supseteq$：$x\in c_0$ 时截断 $x^{(n)}=(\xi_1,\dots,\xi_n,0,\dots)\in c_{00}$ 且 $\lVert x-x^{(n)}\rVert_\infty=\sup_{k>n}\lvert\xi_k\rvert\to0$。

**(二) 若按字面「只有有限多个不同的取值」**，则该集合 $A$ **在 $\ell^\infty$ 中稠密**，故闭包是整个 $\ell^\infty$。证明：任取 $x\in\ell^\infty$ 与 $\varepsilon>0$，因 $\lVert x\rVert_\infty\le M$，把每个坐标四舍五入到网格 $\varepsilon\mathbb Z\cap[-M-\varepsilon,M+\varepsilon]$，得 $r(x)$ 只取**有限多个**值，且 $\lVert x-r(x)\rVert_\infty\le\varepsilon$。$\square$

> **要点** 两种读法的反差正说明记号必须写清：$c_{00}$ 的闭包是「小」的 $c_0$，而「有限多值」的闭包是「大」的 $\ell^\infty$。教材把两者混成了一个符号。

**6.** 令 $\Phi(x)=\bigl(\sum_{k\le n}x_k\bigr)_{n\in\mathbb N}$。**值域**：$\Phi(x)\in c$ 当且仅当部分和收敛，正是 $S$ 的定义，故 $\Phi:S\to c$ 是线性双射（$x_n=s_n-s_{n-1}$ 给出逆）。**等距**：$\lVert\Phi(x)\rVert_\infty=\sup_n\lvert s_n\rvert=\lVert x\rVert$。$c$ 是 Banach 空间，故 $S$ 也是。$\square$

**7.** 设 $(x_n)$ 是 $E$ 中 Cauchy 列。则 $([x_n])$ 是 $E/Y$ 中 Cauchy 列，设 $[x_n]\to[x]$。对每个 $n$ 取 $u_n\in Y$ 使

$$
\lVert x_n-x-u_n\rVert\le\lVert[x_n]-[x]\rVert+\frac1n .
$$

则 $(u_n)$ 在 $Y$ 中 Cauchy：

$$
\lVert u_n-u_m\rVert\le\lVert u_n-(x_n-x)\rVert+\lVert x_n-x_m\rVert+\lVert(x_m-x)-u_m\rVert\longrightarrow0 .
$$

$Y$ 完备，设 $u_n\to u\in Y$。于是

$$
x_n=(x_n-x-u_n)+u_n+x\longrightarrow 0+u+x\in E .
$$

故 $E$ 完备。$\square$

**8.** **(a)** $\lvert f(x)\rvert=\lvert x(1)\rvert\le\lVert x\rVert_\infty$，故 $\lVert f\rVert\le1$（取 $x\equiv1$ 得 $\lVert f\rVert=1$）。

**(b)** 取 $x_n(t)=t^n$，则 $\lVert x_n\rVert_p^p=\int_0^1t^{np}dt=\dfrac{1}{np+1}\to0$，即 $x_n\to0$；但 $f(x_n)=1\not\to0=f(0)$。故 $f$ 不连续。$\square$

> **要点** 同一个线性泛函在两个范数下连续性相反，说明 $C[0,1]$ 上 $\lVert\cdot\rVert_p$ 与 $\lVert\cdot\rVert_\infty$ **不等价**（且 $\lVert\cdot\rVert_p$ 下 $C[0,1]$ 甚至不完备，其完备化是 $L^p[0,1]$）。

**9.** 记

$$
\lVert x\rVert_{BV}=\lvert x(0)\rvert+V(x),\qquad V(x)=\sup\Bigl\{\sum_{i=1}^n\lvert x(t_i)-x(t_{i-1})\rvert:0=t_0<\dots<t_n=1\Bigr\}.
$$

**是范数。** 正定性与齐次性显然；三角不等式由 $V(x+y)\le V(x)+V(y)$（逐项三角不等式后取上确界）。

**完备。** 设 $(x_k)$ 在 $\lVert\cdot\rVert_{BV}$ 下 Cauchy。首先

$$
\lvert x_k(t)-x_j(t)\rvert\le\lvert x_k(0)-x_j(0)\rvert+\lvert(x_k-x_j)(t)-(x_k-x_j)(0)\rvert\le\lVert x_k-x_j\rVert_{BV},
$$

故每个 $t$ 处 $(x_k(t))$ 是 Cauchy 列，设 $x_k(t)\to x(t)$。其次，对任意分点组 $\{t_i\}$，

$$
\sum_i\lvert x(t_i)-x(t_{i-1})\rvert=\lim_k\sum_i\lvert x_k(t_i)-x_k(t_{i-1})\rvert\le\sup_kV(x_k)<\infty,
$$

故 $V(x)\le\sup_kV(x_k)<\infty$，$x\in BV$。最后，对 $\varepsilon>0$ 取 $K$ 使 $k,j>K$ 时 $\lVert x_k-x_j\rVert_{BV}<\varepsilon$，对任意分点组令 $j\to\infty$ 得 $V(x_k-x)\le\varepsilon$，再结合 $t=0$ 处的收敛得 $\lVert x_k-x\rVert_{BV}\le\varepsilon$。故 $x_k\to x$。$\square$

**10.** **题面按字面是错的。** 若 $V=\bigcup_nV_n$（真并），则 $V$ 是可数个闭真子空间之并；每个 $V_n$ 无处稠密，与 Baire 纲定理矛盾（$V$ 完备且无限维时）。正确的说法是把等号换成**闭包**：

$$
V\ \text{可分}\iff V=\overline{\bigcup_{n=1}^\infty V_n}\quad(V_n\ \text{有限维}).
$$

**($\Leftarrow$)** 每个有限维 $V_n$ 可分（取有理系数组合即可数稠密），记 $D_n$ 为其可数稠密集。则 $D=\bigcup_nD_n$ 可数，且对 $x\in V$、$\varepsilon>0$，由 $\bigcup V_n$ 稠密取 $y\in V_n$ 使 $\lVert x-y\rVert<\varepsilon/2$，再取 $d\in D_n$ 使 $\lVert y-d\rVert<\varepsilon/2$，故 $D$ 稠密。

**($\Rightarrow$)** 设 $D=\{d_n\}$ 可数稠密，令 $V_n=\operatorname{span}\{d_1,\dots,d_n\}$。则 $\bigcup_nV_n=\operatorname{span}D$，而 $\overline{\operatorname{span}}D=V$（$D$ 稠密），故 $V=\overline{\bigcup_nV_n}$。$\square$

**11.** **弱化后一般不再有不动点。** 取 $K=[1,\infty)\subseteq\mathbb R$（闭、无界）、$\varphi(x)=x+\dfrac1x$。则 $\varphi(K)\subseteq K$，且由中值定理

$$
\lvert\varphi(x)-\varphi(y)\rvert=\Bigl\lvert1-\frac1{\xi^2}\Bigr\rvert\lvert x-y\rvert<\lvert x-y\rvert\qquad(x\ne y),
$$

但 $\varphi(x)>x$，无不动点。

**$K$ 紧时仍有不动点。** 令 $g(x)=\lVert\varphi(x)-x\rVert$，它连续，$K$ 紧故在 $x_0$ 处取到最小值 $m$。若 $m>0$，则由假设

$$
g\bigl(\varphi(x_0)\bigr)=\lVert\varphi(\varphi(x_0))-\varphi(x_0)\rVert<\lVert\varphi(x_0)-x_0\rVert=g(x_0)=m,
$$

与 $m$ 的最小性矛盾（注意 $\varphi(x_0)\in K$）。故 $m=0$，$x_0$ 是不动点。**唯一性也保留**：若 $u\ne v$ 都是不动点，则 $\lVert u-v\rVert=\lVert\varphi(u)-\varphi(v)\rVert<\lVert u-v\rVert$，矛盾。$\square$

**12.** **(i)** $f_n$ 的图形是底 $\frac1n$、高 $1$ 的三角形，故

$$
\lVert f_n\rVert_{L^1}=\frac12\cdot\frac1n\cdot1=\frac{1}{2n}\longrightarrow0 .
$$

但 $f_n(0)=1$ 对一切 $n$ 成立，故 $(f_n(0))$ 不收敛到 $0$。

**(ii)** 固定 $t\in(0,1]$，当 $n>2/t$ 时 $2/n<t$，此时 $g_n(t)=0$；而 $g_n(0)=0$。故 $g_n(t)\to0$ 对每个 $t\in[0,1]$ 成立。但 $g_n$ 的图形是底 $\frac2n$、高 $n$ 的三角形，

$$
\lVert g_n\rVert_{L^1}=\frac12\cdot\frac2n\cdot n=1\not\longrightarrow0 .
$$

$\square$

> **要点** 两条方向都断：$L^1$ 收敛不推逐点收敛（(i)）；逐点收敛不推 $L^1$ 收敛（(ii)，缺控制函数）。这正是控制收敛定理（Dominated Convergence）里「被可积函数控制」不可省的原因。

**13.** **构造。** 设 $\mathcal C$ 是 $E$ 中全体 Cauchy 列的集合（逐项运算使其成为向量空间），$\mathcal N\subseteq\mathcal C$ 是零列（$x_n\to0$）构成子空间。对 $(x_n)\in\mathcal C$，$(\lVert x_n\rVert)$ 是 $\mathbb R$ 中的 Cauchy 列，故

$$
p\bigl((x_n)\bigr):=\lim_{n\to\infty}\lVert x_n\rVert
$$

存在；$p$ 是 $\mathcal C$ 上的半范数，且 $p^{-1}(0)=\mathcal N$。令

$$
\widetilde E=\mathcal C/\mathcal N,\qquad \bigl\lVert[(x_n)]\bigr\rVert:=p\bigl((x_n)\bigr).
$$

这是范数（半范数商掉核）。

**$T$ 是等距。** $T(x)=[(x,x,x,\dots)]$，则 $\lVert Tx\rVert=\lVert x\rVert$。

**像稠密。** 设 $\xi=[(x_n)]\in\widetilde E$。由 Cauchy 性，取子列使 $\lVert x_m-x_{n_k}\rVert<2^{-k}$（$m>n_k$），则

$$
\lVert\xi-Tx_{n_k}\rVert=\lim_{m}\lVert x_m-x_{n_k}\rVert\le2^{-k}\longrightarrow0 .
$$

**完备。** 设 $(\xi_k)$ 在 $\widetilde E$ 中 Cauchy。取子列使 $\lVert\xi_{k+1}-\xi_k\rVert<2^{-(k+1)}$，再由商范数的定义逐次挑选代表元使

$$
\lVert x^{(k+1)}-x^{(k)}\rVert<2^{-k}
$$

（先取 $x^{(1)}$，已知 $x^{(k)}$ 时取 $x^{(k+1)}\in\xi_{k+1}$ 使 $\lVert x^{(k+1)}-x^{(k)}\rVert<\lVert\xi_{k+1}-\xi_k\rVert+2^{-(k+1)}<2^{-k}$）。则 $(x^{(k)})$ 在 $E$ 中 Cauchy：$k<l$ 时

$$
\lVert x^{(l)}-x^{(k)}\rVert\le\sum_{i=k}^{l-1}2^{-i}\le2^{-(k-1)} .
$$

记 $\xi=[(x^{(k)})]$，则 $\lVert\xi_k-\xi\rVert\le2^{-(k-1)}\to0$，故 $\widetilde E$ 完备。于是 $\widetilde E$ 是 Banach 空间、$T$ 是等距、$T(E)$ 稠密。

**唯一性。** 设 $\widetilde E_1,\widetilde E_2$ 都是完备化，$T_i:E\to\widetilde E_i$。在 $T_1(E)$ 上令 $S(T_1x)=T_2x$，则 $S$ 是等距，等距当然一致连续，而 $\widetilde E_2$ 完备，故 $S$ 唯一延拓为 $\overline{T_1(E)}=\widetilde E_1$ 上的等距；其像含稠密集 $T_2(E)$ 且闭（等距像），故为满射。于是 $\widetilde E_1\cong\widetilde E_2$。$\square$

> **要点** 这个构造把「不完备」理解成「有 Cauchy 列没极限」，于是干脆**把 Cauchy 列本身当作新点**，再把互相靠拢的列（差为零列）粘成一点。有理数 $\mathbb Q$ 到 $\mathbb R$ 的 Cantor 构造是它的特例。

---

## §3.1 Hilbert 空间基本性质（[[08-Hilbert空间·基本性质]]）

(0) 证明由内积定义的 $\lVert x\rVert=\sqrt{\langle x,x\rangle}$ 是范数。
(1) 证明 $(C[0,1],\lVert\cdot\rVert_\infty)$ 不是内积空间。
(2) $L^p[0,1]$（$1\le p<\infty$，$p\ne2$）不是 Hilbert 空间。
(3) 设 $AC_0$ 为一切满足 $x(0)=0$ 且 $x'\in L^2[0,1]$ 的绝对连续函数 $x:[0,1]\to\mathbb K$ 之集。定义

   $$
   \langle x,y\rangle=\int_0^1x'(t)\overline{y'(t)}\,\mathrm dt,\qquad\forall x,y\in AC_0 .
   $$

   证明 $AC_0$ 是 Hilbert 空间。
(4) 设 $a=(a_n)_{n\in\mathbb N}$ 是正数列。定义

   $$
   \ell^2_a=\Bigl\{(x_n)_{n\in\mathbb N}:\ x_n\in\mathbb C,\ \sum_{n=1}^\infty a_n|x_n|^2<\infty\Bigr\},
   $$

   并在 $\ell^2_a$ 上定义内积 $\langle x,y\rangle=\sum_{n=1}^\infty a_nx_n\overline{y_n}$（$x=(x_n),y=(y_n)\in\ell^2_a$）。证明 $\ell^2_a$ 是 Hilbert 空间。
(5) 实 $\ell^2$ 中一切满足 $|x_n|\le\dfrac1n$（$\forall n\in\mathbb N$）的向量 $x=(x_n)_{n\in\mathbb N}$ 之集称为 **Hilbert 立方体**。证明它在 $\ell^2$ 中紧。
(6) 设 $H$ 是内积空间。
   (a) 若 $a,b\in H\setminus\{0\}$，$a'=\dfrac{a}{\lVert a\rVert^2}$、$b'=\dfrac{b}{\lVert b\rVert^2}$，则

   $$
   \lVert a'-b'\rVert=\frac{\lVert a-b\rVert}{\lVert a\rVert\lVert b\rVert}.
   $$

   (b) 证明 **Ptolemy 不等式**：对一切 $a,b,c,d\in H$，

   $$
   \lVert a-c\rVert\lVert b-d\rVert\le\lVert a-b\rVert\lVert c-d\rVert+\lVert b-c\rVert\lVert a-d\rVert.
   $$

(7) 若 $\lVert\cdot\rVert$ 是向量空间 $V$ 上由内积诱导的范数，证明它满足 **Apollonius 不等式**：对一切 $x,y,z\in V$，

   $$
   \lVert z-x\rVert^2+\lVert z-y\rVert^2=\frac12\lVert x-y\rVert^2+2\Bigl\lVert z-\frac12(x+y)\Bigr\rVert^2.
   $$

(8) 若 $H$ 是 Hilbert 空间、$M$ 是 $H$ 的闭子空间，证明商空间 $H/M$ 也是 Hilbert 空间。

### 练习答案

**(0)** 正定性：$\langle x,x\rangle\ge0$，且 $=0\iff x=0$。齐性：$\langle\lambda x,\lambda x\rangle=\lvert\lambda\rvert^2\langle x,x\rangle$。三角不等式：

$$
\lVert x+y\rVert^2=\lVert x\rVert^2+2\operatorname{Re}\langle x,y\rangle+\lVert y\rVert^2\le\lVert x\rVert^2+2\lVert x\rVert\lVert y\rVert+\lVert y\rVert^2=\bigl(\lVert x\rVert+\lVert y\rVert\bigr)^2,
$$

中间一步用 Cauchy–Schwarz。$\square$

**(1)** 取 $x(t)\equiv1$、$y(t)=t$。则 $\lVert x\rVert_\infty=\lVert y\rVert_\infty=1$、$\lVert x+y\rVert_\infty=2$、$\lVert x-y\rVert_\infty=1$，故

$$
\lVert x+y\rVert_\infty^2+\lVert x-y\rVert_\infty^2=4+1=5\ne2(1+1)=2\bigl(\lVert x\rVert_\infty^2+\lVert y\rVert_\infty^2\bigr).
$$

平行四边形律不成立，故 $\lVert\cdot\rVert_\infty$ 不由内积诱导（定理 3.1.10 的逆否）。$\square$

**(2)** 取 $x=\mathbf 1_{[0,1/2]}$、$y=\mathbf 1_{[1/2,1]}$。则 $\lVert x\rVert_p=\lVert y\rVert_p=2^{-1/p}$，而 $x+y=\mathbf 1_{[0,1]}$、$x-y=\pm\mathbf 1_{[0,1]}$，故 $\lVert x\pm y\rVert_p=1$。平行四边形律要求

$$
1+1=2\bigl(2^{-2/p}+2^{-2/p}\bigr)=2^{2-2/p},
$$

即 $2=2^{2-2/p}$，等价于 $p=2$。故 $p\ne2$ 时 $L^p[0,1]$ 不是内积空间，从而不是 Hilbert 空间。$\square$

> **注** 这一题不能只对**一个** $p$ 举反例就完事 —— 要得到一个与 $p$ 无关的判据，必须让等式化为 $p=2$ 这一个条件。

**(3)** 令 $D:AC_0\to L^2[0,1]$、$Dx=x'$。**线性**显然。**满射**：对 $g\in L^2[0,1]$，令 $x(t)=\int_0^tg$，则 $x$ 绝对连续、$x(0)=0$、$x'=g$ a.e.，故 $Dx=g$。**单射**：$x'=0$ a.e. 且 $x$ 绝对连续、$x(0)=0$ $\Rightarrow x\equiv0$。**等距**：

$$
\lVert Dx\rVert_{L^2}^2=\int_0^1\lvert x'\rvert^2=\langle x,x\rangle=\lVert x\rVert^2 .
$$

故 $AC_0$ 与 $L^2[0,1]$ 等距同构，而后者完备，故 $AC_0$ 完备；内积由 $L^2$ 搬过来，故是 Hilbert 空间。$\square$

**(4)** 令 $U:\ell^2_a\to\ell^2$、$U(x)=(\sqrt{a_n}x_n)_{n\ge1}$。$a_n>0$ 保证 $U$ 是线性双射（逆为 $(y_n)\mapsto(y_n/\sqrt{a_n})$），且

$$
\lVert Ux\rVert_{\ell^2}^2=\sum_na_n\lvert x_n\rvert^2=\lVert x\rVert^2,\qquad \langle Ux,Uy\rangle=\sum_na_nx_n\overline{y_n}=\langle x,y\rangle .
$$

故 $U$ 是等距同构，$\ell^2_a$ 完备且内积由 $\ell^2$ 搬来，是 Hilbert 空间。$\square$

**(5)** 记 $C=\{x\in\ell^2:\lvert x_n\rvert\le1/n\}$。

**闭。** 每个坐标泛函 $x\mapsto x_n$ 连续，故 $C=\bigcap_n\{x:\lvert x_n\rvert\le1/n\}$ 是闭集之交。

**全有界。** 给定 $\varepsilon>0$，取 $N$ 使 $\sum_{n>N}n^{-2}<\varepsilon^2/4$。投影 $\pi_N(C)\subseteq\prod_{n\le N}[-1/n,1/n]$ 是 $\mathbb R^N$ 中的有界闭集，故紧，取有限 $\varepsilon/2$-网 $y^{(1)},\dots,y^{(m)}$；把它们补零看成 $\ell^2$ 中的点。对任意 $x\in C$，取 $j$ 使 $\sum_{n\le N}\lvert x_n-y^{(j)}_n\rvert^2<\varepsilon^2/4$，而 $y^{(j)}$ 的尾巴为零，故

$$
\lVert x-y^{(j)}\rVert^2\le\frac{\varepsilon^2}{4}+\sum_{n>N}\lvert x_n\rvert^2\le\frac{\varepsilon^2}{4}+\sum_{n>N}\frac{1}{n^2}<\frac{\varepsilon^2}{2}<\varepsilon^2 .
$$

故 $C$ 全有界。$\ell^2$ 完备、$C$ 闭故完备，完备 + 全有界 $\Rightarrow$ 紧。$\square$

> **要点** 「有界闭不紧」是无穷维的通病（定理 2.4.8），$C$ 之所以紧，是因为它的各个坐标被 $1/n$ 压得**越来越小**，尾巴整体可弃。这就是「紧性靠尾巴衰减，不靠有界」。

**(6)(a)** 直接展开：

$$
\Bigl\lVert\frac{a}{\lVert a\rVert^2}-\frac{b}{\lVert b\rVert^2}\Bigr\rVert^2=\frac{1}{\lVert a\rVert^2}+\frac{1}{\lVert b\rVert^2}-\frac{2\operatorname{Re}\langle a,b\rangle}{\lVert a\rVert^2\lVert b\rVert^2}=\frac{\lVert a\rVert^2+\lVert b\rVert^2-2\operatorname{Re}\langle a,b\rangle}{\lVert a\rVert^2\lVert b\rVert^2}=\frac{\lVert a-b\rVert^2}{\lVert a\rVert^2\lVert b\rVert^2}.
$$

开方即得。$\square$

**(6)(b)** 用 (a) 加「反演」。固定 $a$，把点 $x\ne a$ 映成

$$
x^*=a+\frac{x-a}{\lVert x-a\rVert^2},
$$

则对 $x,y\ne a$，由 (a)（取 $u=x-a$、$v=y-a$）

$$
\lVert x^*-y^*\rVert=\frac{\lVert x-y\rVert}{\lVert x-a\rVert\lVert y-a\rVert}.
$$

对三点 $b^*,c^*,d^*$ 用三角不等式：

$$
\lVert b^*-d^*\rVert\le\lVert b^*-c^*\rVert+\lVert c^*-d^*\rVert ,
$$

代入上式并乘以 $\lVert b-a\rVert\lVert c-a\rVert\lVert d-a\rVert$：

$$
\lVert b-d\rVert\lVert c-a\rVert\le\lVert b-c\rVert\lVert d-a\rVert+\lVert c-d\rVert\lVert b-a\rVert ,
$$

这正是所求（左端即 $\lVert a-c\rVert\lVert b-d\rVert$，右端两项即 $\lVert b-c\rVert\lVert a-d\rVert+\lVert c-d\rVert\lVert a-b\rVert$）。若某个点等于 $a$，上式两边可直接逐项核对，结论同样成立。$\square$

**(7)** 在平行四边形律 $\lVert u+v\rVert^2+\lVert u-v\rVert^2=2\lVert u\rVert^2+2\lVert v\rVert^2$ 中取 $u=z-x$、$v=z-y$：

$$
u+v=2z-x-y=2\Bigl(z-\frac{x+y}{2}\Bigr),\qquad u-v=y-x .
$$

代入即得

$$
\lVert z-x\rVert^2+\lVert z-y\rVert^2=\frac12\lVert x-y\rVert^2+2\Bigl\lVert z-\frac12(x+y)\Bigr\rVert^2 .
$$

$\square$

> **要点** Apollonius 等式就是「中线性」的另一种写法：它等于说「到两定点的距离平方和只依赖于中点与距离」，四边形四条边与两条对角线的关系（平行四边形律）由此而来。

**(8)** **完备。** $M$ 闭，$H/M$ 是 Banach 空间（2.4.5 练习 7 的反向命题；也可直接用商范数验证 Cauchy 列）。具体地，若 $([x_n])$ Cauchy，取 $u_n\in M$ 使 $\lVert x_n+u_n\rVert$ 逼近 $\lVert[x_n]\rVert$，则 $(x_n+u_n)$ Cauchy，收敛到 $x$，于是 $[x_n]\to[x]$。

**平行四边形律。** 由 3.3 练习 6，$H/M$ 与 $M^\perp$ 等距同构，而 $M^\perp$ 是 Hilbert 空间（闭子空间），故 $H/M$ 满足平行四边形律；内积可取

$$
\langle[x],[y]\rangle_{H/M}=\langle P^\perp x,P^\perp y\rangle .
$$

故 $H/M$ 是 Hilbert 空间。$\square$

> **要点** 商空间丢掉的是「$M$ 方向的信息」，$M^\perp$ 恰好是那份信息的正交补 —— 等距同构把「商」翻译成「投影」。

---

## §3.2 最佳逼近（[[09-Hilbert空间·最佳逼近]]）

教材 3.2 共四题：(1)(4) 的解答写在下面，(2)(3) 是定理 3.2.1 三个假设的反例**验证题**，完整计算已在 [[09-Hilbert空间·最佳逼近]] §3.2.5 给出，此处只标出对应位置与一句话结论。

**练习 1** 设 $K_1,K_2$ 是 Hilbert 空间 $H$ 的非空闭凸子集，$K_1\subseteq K_2$。对任意 $x\in H$，设 $y_1,y_2$ 分别是 $x$ 在 $K_1,K_2$ 中的最近点，证明

$$
\lVert y_1-y_2\rVert^2\le2\bigl(d(x,K_1)^2-d(x,K_2)^2\bigr).
$$

**解。** 记 $d_i=d(x,K_i)=\lVert x-y_i\rVert$（$i=1,2$）。由 $K_1\subseteq K_2$ 得 $d_1\ge d_2$，故右端非负。对 $u=x-y_1$、$v=x-y_2$ 用平行四边形律：

$$
\lVert y_1-y_2\rVert^2=2\lVert x-y_1\rVert^2+2\lVert x-y_2\rVert^2-4\Bigl\lVert x-\frac{y_1+y_2}{2}\Bigr\rVert^2.
$$

关键一步：$y_1\in K_1\subseteq K_2$、$y_2\in K_2$，而 $K_2$ 凸，所以 $\dfrac{y_1+y_2}{2}\in K_2$，于是

$$
\Bigl\lVert x-\frac{y_1+y_2}{2}\Bigr\rVert\ge d_2.
$$

代入即得

$$
\lVert y_1-y_2\rVert^2\le2d_1^2+2d_2^2-4d_2^2=2(d_1^2-d_2^2).\qquad\square
$$

**要点** 这条不等式说的是：**$K$ 变小 $d(x,K)$ 变大，而「最优点的移动量」被距离的增量平方根控制**。它是「最佳逼近对约束集的连续依赖」的定量版本。

**练习 2（闭性）** 取 $H=\ell^2$，$B$ 为「只有有限多个非零坐标、且 $\sum_{n\ge1}\xi_n=1$」的序列全体。证明 $B$ 凸、不闭，且 $0$ 在 $B$ 中没有最佳逼近元。**答。** $y_n=(\frac1n,\dots,\frac1n,0,\dots)\in B$ 而 $\lVert y_n\rVert_2=1/\sqrt n\to0$，故 $0\in\overline B\setminus B$，$d(0,B)=0$；但 $\lVert y\rVert_2=0$ 只有 $y=0\notin B$，所以距离取不到。完整论证见 [[09-Hilbert空间·最佳逼近]] §3.2.5「（一）闭性不能省」。

**练习 3（Hilbert 性）** $(a)$ 在 $(C[-1,1],\lVert\cdot\rVert_\infty)$ 中取 $M=\{f:\int_{-1}^0f=\int_0^1f=0\}$、$g$ 满足两个积分分别为 $1$ 与 $-1$。证明 $d(g,M)=1$ 但取不到。$(b)$ 在 $(\mathbb R^2,\lVert\cdot\rVert_\infty)$ 中取 $B=\{\xi_1\ge1\}$，证明原点在 $B$ 中的最佳逼近元不唯一。**答。** $(a)$ 对 $f\in M$ 有 $\lVert g-f\rVert_\infty\ge\lvert\int_{-1}^0(g-f)\rvert=1$，而用斜坡函数 $h_\eta$ 从上方逼近可得 $d(g,M)=1$；若取到，则 $g-f$ 在两半区间上分别恒为 $\pm1$，在 $t=0$ 处矛盾。$(b)$ $d(0,B)=1$，整条线段 $\{\xi_1=1,\lvert\xi_2\rvert\le1\}$ 上每点都达到 $1$。完整论证见 [[09-Hilbert空间·最佳逼近]] §3.2.5「（三）Hilbert 性不能省」。

**练习 4** 证明：非空闭凸子集 $B\subseteq H$ 的投影映射 $P_B$ 线性，当且仅当 $B$ 是 $H$ 的线性子空间。

**解。**

$(\Longleftarrow)$ 设 $B=M$ 是闭线性子空间。由 3.3 的定理 3.3.5，$P_Mx$ 是唯一的 $y\in M$ 使 $(x-y)\perp M$；这条刻画对 $x$ 线性（唯一性由正交分解保证），故 $P_M$ 线性。

$(\Longrightarrow)$ 设 $P_B$ 线性。$P_B$ 是满射（$b\in B$ 时 $P_Bb=b$），故 $B=P_B(H)$ 是线性映射的像，即线性子空间。$\square$

**要点** 这条练习解释了为什么 3.3 要把「$B$ 是闭子空间」单独拿出来做：只有这种 $B$，投影才是一步线性代数（解方程组），而不是一个变分问题。

---

## §3.3 正交分解（[[10-Hilbert空间·正交分解]]）

**练习 1** 对 Hilbert 空间 $H$ 的任意非空子集 $M$，$\operatorname{span}M$ 稠密于 $H$ 当且仅当 $M^\perp=\{0\}$。

**解。** 注意 $M^\perp=(\operatorname{span}M)^\perp$（一边由命题 3.3.4(c)，另一边由内积对第一变量的线性性）。记 $E=\overline{\operatorname{span}}M$。

$(\Longrightarrow)$ 若 $E=H$，则 $M^\perp=E^\perp=H^\perp=\{0\}$。

$(\Longleftarrow)$ 若 $M^\perp=\{0\}$，则由定理 3.3.10，$E=E^{\perp\perp}=(M^\perp)^\perp=\{0\}^\perp=H$。$\square$

**练习 2** 设 $M_1,M_2$ 是 Hilbert 空间 $H$ 的子空间。

**(a)** 证明 $(M_1+M_2)^\perp=M_1^\perp\cap M_2^\perp$。

**解。** 由内积对第一变量的线性性，

$$
y\in(M_1+M_2)^\perp\iff\langle y,x_1+x_2\rangle=0\quad\forall x_i\in M_i
$$

$\iff$（取 $x_2=0$ 得 $y\perp M_1$；取 $x_1=0$ 得 $y\perp M_2$）$\iff y\in M_1^\perp\cap M_2^\perp$。$\square$

**(b)** 若 $M_1,M_2$ 闭，证明 $(M_1\cap M_2)^\perp=M_1^\perp+M_2^\perp$。

**注意 —— 这一条按原题（只假设 $M_1,M_2$ 闭）不成立。** 见下。

**正确的无条件结论** 对任意子空间 $M_1,M_2$：

$$
(M_1\cap M_2)^\perp=\overline{M_1^\perp+M_2^\perp},
$$

即只对**闭包**成立。理由是两头一套：

- $\supseteq$：由 (a) 与命题 3.3.4(c)，$M_1^\perp+M_2^\perp\subseteq(M_1\cap M_2)^\perp$，右端是闭的，故闭包也含在内。
- $\subseteq$：由 (a) 用在 $M_1^\perp,M_2^\perp$ 上得 $(M_1^\perp+M_2^\perp)^\perp=M_1^{\perp\perp}\cap M_2^{\perp\perp}=M_1\cap M_2$（末步用了 $M_i$ 闭）。两边取 $\perp$，得 $(M_1\cap M_2)^\perp=\overline{M_1^\perp+M_2^\perp}$。

所以原题要成立，得再补一个闭性假设 —— 例如 $M_1+M_2$ 闭（这是经典的等价条件：$M_1+M_2$ 闭与 $M_1^\perp+M_2^\perp$ 闭互为充要）；此时等号成立。**反例**取 $H=\ell^2$ 与 $H'=H\oplus H$：

$$
M_1=\Gamma(T)=\{(x,Tx):x\in H\},\qquad M_2=H\oplus\{0\},
$$

其中 $T=\operatorname{diag}(1,\tfrac12,\tfrac13,\dots)$ 是有界自伴算子（$\Gamma(T)$ 是 $T$ 的图像，因 $T$ 有界而是 $H'$ 的闭子空间）。此时 $M_1\cap M_2=\{0\}$（$Tx=0\Rightarrow x=0$），故 $(M_1\cap M_2)^\perp=H'$；而

$$
M_1^\perp=\{(-Ty,y):y\in H\},\qquad M_2^\perp=\{0\}\oplus H,
$$

（$M_1^\perp$ 的算法：$\langle(x,Tx),(a,b)\rangle_{H'}=0$ 对一切 $x$ 成立 $\iff a+T^*b=0\iff a=-Tb$。）于是

$$
M_1^\perp+M_2^\perp=\bigl\{(-Ty,\,y+c):y,c\in H\bigr\}=\{(a,d)\in H\oplus H:\ a\in\operatorname{im}T\}=\operatorname{im}T\oplus H .
$$

第一坐标被限制在 $\operatorname{im}T=\{a:\sum n^2\lvert a_n\rvert^2<\infty\}$ 内 —— 这是 $\ell^2$ 的**稠密真子空间**（$a=(1,1/2,1/3,\dots)$ 就不属于它，因 $na_n\equiv1\notin\ell^2$）。所以 $M_1^\perp+M_2^\perp\subsetneq H'=(M_1\cap M_2)^\perp$，而 $\overline{M_1^\perp+M_2^\perp}=H'$ 与闭包版本一致。

**练习 3** 设 $M$ 是 Hilbert 空间 $H$ 的闭子空间、$x_0\in H$，证明

$$
\min\{\lVert x_0-z\rVert:z\in M\}=\max\{\lvert\langle x_0,y\rangle\rvert:y\in M^\perp,\ \lVert y\rVert=1\}.
$$

**解。** 由正交分解（定理 3.3.7），$x_0=x_1+x_2$，$x_1\in M$、$x_2\in M^\perp$。由定理 3.3.5，$x_1$ 是 $x_0$ 从 $M$ 的最佳逼近元，故左端 $=\lVert x_2\rVert$。

右端：对任意 $y\in M^\perp$、$\lVert y\rVert=1$，

$$
\langle x_0,y\rangle=\langle x_1,y\rangle+\langle x_2,y\rangle=0+\langle x_2,y\rangle,
$$

由 Cauchy–Schwarz $\lvert\langle x_2,y\rangle\rvert\le\lVert x_2\rVert$；取 $y=x_2/\lVert x_2\rVert$（若 $x_2=0$ 则两边都为 $0$）取到等号。故右端 $=\lVert x_2\rVert$，等式成立。$\square$

**练习 4** 对 $L^2[0,1]$，求 $M=\{f:\int_0^1f(t)\,dt=0\}$ 的正交补，并求 $d(f_0,M)$，其中 $f_0(x)=e^x$。

**解。** **（1）** 常数函数 $g\equiv c$ 显然满足 $\int_0^1fg=c\int_0^1f=0$，故 $\operatorname{span}\{\mathbf 1\}\subseteq M^\perp$。反之设 $g\in M^\perp$，令

$$
f=g-\Bigl(\int_0^1g\Bigr)\mathbf 1 ,
$$

（减去的是**常数**，不是标量本身）。则 $\int_0^1f=\int_0^1g-\int_0^1g=0$，故 $f\in M$，由 $g\perp f$：

$$
0=\int_0^1fg=\int_0^1g^2-\Bigl(\int_0^1g\Bigr)^2,
$$

即 $g$ 的方差为 $0$，故 $g$ 几乎处处为常数。于是

$$
M^\perp=\operatorname{span}\{\mathbf 1\}=\{\text{常数函数}\}.
$$

**（2）** 由正交分解 $f_0=P_Mf_0+P_{M^\perp}f_0$，而 $P_{M^\perp}f_0$ 是沿常数的投影，即**均值**：

$$
P_{M^\perp}f_0=\Bigl(\int_0^1e^x\,dx\Bigr)\mathbf 1=(e-1)\mathbf 1 .
$$

最佳逼近元是 $P_Mf_0=f_0-P_{M^\perp}f_0=e^x-(e-1)$，**距离则是法向分量的长度**：

$$
d(f_0,M)=\bigl\lVert f_0-P_Mf_0\bigr\rVert_2=\bigl\lVert P_{M^\perp}f_0\bigr\rVert_2=e-1\approx1.7183 .
$$

这里用到 $[0,1]$ 上 $\lVert\mathbf 1\rVert_2=1$，故常数值 $c$ 的范数就是 $\lvert c\rvert$。

> **要点（最容易错的一步）** 距离是 $\lVert P_{M^\perp}f\rVert$，**不是** $\lVert P_Mf\rVert$。本题里零均值部分 $e^x-(e-1)$ 的范数是 $\lVert e^x-(e-1)\rVert_2=\sqrt{(4e-e^2-3)/2}\approx0.4920$，但那是 $\lVert P_Mf_0\rVert$ —— 「$f_0$ 落在 $M$ 里的那一半有多大」，与「$f_0$ 离 $M$ 有多远」是两回事。
>
> 二者由勾股联系：$\lVert f_0\rVert^2=\lVert P_Mf_0\rVert^2+\lVert P_{M^\perp}f_0\rVert^2=0.2420+2.9525=3.1945=(e^2-1)/2$。
>
> 换成统计语言：$\operatorname{Var}(f_0)=\lVert f_0-\bar f_0\rVert_2^2=\lVert P_Mf_0\rVert^2$，而 $d(f_0,M)^2=\lvert\bar f_0\rvert^2$。**方差不是距离；距离是均值**（在区间长度为 $1$ 的归一化下）。

**交叉验算。** 用练习 3 的对偶公式：$M^\perp$ 中的单位向量只有 $\pm\mathbf 1$，故

$$
d(f_0,M)=\max\bigl\{\lvert\langle f_0,y\rangle\rvert:\ y\in M^\perp,\ \lVert y\rVert=1\bigr\}=\Bigl\lvert\int_0^1e^x\,dx\Bigr\rvert=e-1 ,
$$

与上式吻合。**同一节里两道练习能互相验算时一定要验** —— 这一处正是靠它才发现的：若把 $0.4920$ 当距离，就与练习 3 给出的 $e-1$ 直接冲突。

**练习 5** 证明 $\langle x,y\rangle=0$ 当且仅当下列任一条成立：

(i) 对一切 $\alpha\in K$，$\lVert x+\alpha y\rVert\ge\lVert x\rVert$；

(ii) 对一切 $\alpha\in K$，$\lVert x+\alpha y\rVert=\lVert x-\alpha y\rVert$。

**解。** 先算两个恒等式。由内积对第一变量线性、对第二变量共轭线性，

$$
\lVert x+\alpha y\rVert^2=\lVert x\rVert^2+2\operatorname{Re}\bigl(\overline\alpha\langle x,y\rangle\bigr)+\lvert\alpha\rvert^2\lVert y\rVert^2,
$$

$$
\lVert x+\alpha y\rVert^2-\lVert x-\alpha y\rVert^2=4\operatorname{Re}\bigl(\overline\alpha\langle x,y\rangle\bigr).
$$

$(\Longrightarrow)$ 若 $\langle x,y\rangle=0$，两式右端分别变成 $\lVert x\rVert^2+\lvert\alpha\rvert^2\lVert y\rVert^2\ge\lVert x\rVert^2$ 与 $0$，故 (i)(ii) 都成立。

$(\Longleftarrow)$ **由 (i)**：若 $y\ne0$，取 $\alpha=-\langle x,y\rangle/\lVert y\rVert^2$，则 $\operatorname{Re}(\overline\alpha\langle x,y\rangle)=-\lvert\langle x,y\rangle\rvert^2/\lVert y\rVert^2$，代入第一式得

$$
\lVert x+\alpha y\rVert^2=\lVert x\rVert^2-\frac{\lvert\langle x,y\rangle\rvert^2}{\lVert y\rVert^2}\ge\lVert x\rVert^2,
$$

故 $\lvert\langle x,y\rangle\rvert^2\le0$，即 $\langle x,y\rangle=0$。**由 (ii)**：对一切 $\alpha$ 有 $\operatorname{Re}(\overline\alpha\langle x,y\rangle)=0$，取 $\alpha=\langle x,y\rangle$ 得 $\lvert\langle x,y\rangle\rvert^2=0$。$\square$

**要点** (i) 的几何意思是「$x$ 是 $\mathbb C y$ 到 $x$ 的最佳逼近」—— 就是把练习 3 用在 $M=\operatorname{span}\{y\}$ 上的特例。

**练习 6** 设 $M$ 是 Hilbert 空间 $H$ 的闭子空间，证明 $H/M$ 与 $M^\perp$ 等距同构，同构由 $T([x])=P^\perp x$ 给出，其中 $P^\perp$ 是到 $M^\perp$ 的正交投影。

**解。** **良定义**：若 $[x]=[x']$，即 $x-x'\in M$，则 $P^\perp(x-x')=0$，故 $P^\perp x=P^\perp x'$。**线性**：$P^\perp$ 线性。**满射**：若 $w\in M^\perp$ 则 $P^\perp w=w$。**等距**：由商范数的定义与定理 3.3.5，

$$
\lVert[x]\rVert_{H/M}=\inf_{m\in M}\lVert x-m\rVert=\lVert x-P_Mx\rVert=\lVert P^\perp x\rVert .
$$

故 $T$ 是（线性）等距同构。$\square$

**练习 7**

**(i)** 设 $\langle x,z\rangle=\langle y,z\rangle$ 对某个稠密子集 $D\subseteq H$ 中一切 $z$ 成立，证明 $x=y$。

**解。** 令 $w=x-y$，则 $\langle z,w\rangle=0$ 对 $z\in D$ 成立（取了共轭）。$\{z:\langle z,w\rangle=0\}$ 是闭集（内积连续），含稠密集 $D$，故等于 $H$。取 $z=w$ 得 $\lVert w\rVert^2=0$。$\square$

**(ii)** 设 $f,g\in L^2[a,b]$ 且 $\int_a^bf(t)t^ndt=\int_a^bg(t)t^ndt$ 对一切 $n\in\mathbb N$ 成立，证明 $f=g$。

**解。** 令 $w=f-g$。由线性性 $\int_a^bw(t)p(t)\,dt=0$ 对一切多项式 $p$ 成立。多项式全体在 $L^2[a,b]$ 中稠密（Weierstrass 定理 + $[a,b]$ 有界），故 $\int_a^bw(t)h(t)\,dt=0$ 对一切 $h\in L^2[a,b]$ 成立（用 (i) 或直接由 Cauchy–Schwarz 与稠密性过渡）。取 $h=w$ 得 $\lVert w\rVert_2=0$，即 $f=g$ 几乎处处。$\square$

**要点（两条练习是同一件事）** (i) 是抽象版、(ii) 是具体版：**「在稠密集上与所有元素配对都给出 $0$」$\implies$「这个元素是 $0$」**。这就是为什么 Fourier 系数唯一确定函数、矩 $\{\int x^ntf\}$ 唯一确定测度。

---

## §3.4 正交基（[[11-Hilbert空间·正交基]]）

**练习 1（Gram–Schmidt 过程）** 设 $\{x_n:n\in\mathbb N\}$ 是内积空间中可数线性无关族。证明存在标准正交族 $\{e_n:n\in\mathbb N\}$ 使

$$
\operatorname{span}\{e_1,\dots,e_n\}=\operatorname{span}\{x_1,\dots,x_n\},\qquad\forall n\in\mathbb N .
$$

**解。** 归纳构造。$n=1$：令 $u_1=x_1$，$e_1=u_1/\lVert u_1\rVert$（$x_1\ne0$ 由无关性），则 $\operatorname{span}\{e_1\}=\operatorname{span}\{x_1\}$。

设 $\{e_1,\dots,e_{n-1}\}$ 已造好且 $\operatorname{span}\{e_1,\dots,e_{n-1}\}=\operatorname{span}\{x_1,\dots,x_{n-1}\}$。令

$$
u_n=x_n-\sum_{i=1}^{n-1}\langle x_n,e_i\rangle e_i,\qquad e_n=\frac{u_n}{\lVert u_n\rVert} .
$$

**正交性**：对 $j<n$，

$$
\langle u_n,e_j\rangle=\langle x_n,e_j\rangle-\sum_{i=1}^{n-1}\langle x_n,e_i\rangle\langle e_i,e_j\rangle=\langle x_n,e_j\rangle-\langle x_n,e_j\rangle=0 ,
$$

故 $e_n\perp e_j$ 且 $\lVert e_n\rVert=1$。

**非退化**：若 $u_n=0$，则 $x_n=\sum_{i<n}\langle x_n,e_i\rangle e_i\in\operatorname{span}\{e_1,\dots,e_{n-1}\}=\operatorname{span}\{x_1,\dots,x_{n-1}\}$，与 $\{x_1,\dots,x_n\}$ 线性无关矛盾。故 $\lVert u_n\rVert\ne0$，$e_n$ 有定义。

**张成相同**：由定义 $e_n\in\operatorname{span}\{x_1,\dots,x_n\}$（因为 $u_n$ 是 $x_n$ 与前面 $e_i$ 的线性组合，而前面的 $e_i$ 都在 $\operatorname{span}\{x_1,\dots,x_{n-1}\}$ 中），故 $\operatorname{span}\{e_1,\dots,e_n\}\subseteq\operatorname{span}\{x_1,\dots,x_n\}$。反之 $x_n=u_n+\sum_{i<n}\langle x_n,e_i\rangle e_i=\lVert u_n\rVert e_n+\sum_{i<n}\langle x_n,e_i\rangle e_i\in\operatorname{span}\{e_1,\dots,e_n\}$，故反向包含也成立。两边维数都是 $n$，相等。$\square$

> **补充（为什么这里不需要「前缀闭」的假设）** 关键在于 $n$ 有限时 $\operatorname{span}\{x_1,\dots,x_{n-1}\}$ 是**有限维**子空间，因而闭；所以「$x_n\notin\operatorname{span}$」与「$x_n\notin\overline{\operatorname{span}}$」是一回事，$u_n$ 一定非零。练习 2 把它推到超限归纳时，这个等价就断了。

**练习 2** 设 $F=\{x_\lambda:\lambda\in\Lambda\}$ 是内积空间中（可能不可数的）线性无关族。由良序原理可设 $\Lambda$ 是良序集（附录 §A.3）。用超限归纳证明存在标准正交族 $E=\{e_\lambda:\lambda\in\Lambda\}$ 使

$$
\operatorname{span}\{e_\lambda:\lambda\in\Lambda_0\}=\operatorname{span}\{x_\lambda:\lambda\in\Lambda_0\}
$$

对 $\Lambda$ 的每个**有限**子集 $\Lambda_0$ 成立。

**解（先说结论：这题按字面是错的）。**

**反例。** 取 $H=\ell^2$，标准基记作 $(b_0,b_1,b_2,\dots)$，$\Lambda=\{1,2,\dots\}\cup\{\infty\}$（$\infty$ 为最大元），令

$$
x_n=b_n\quad(n\ge1),\qquad x_\infty=b_0+\sum_{n\ge1}\frac{b_n}{n}.
$$

$x_\infty\in\ell^2$（$\sum n^{-2}<\infty$），且这族线性无关：若 $\sum_{n\in F}c_nx_n+c_\infty x_\infty=0$（$F$ 有限），看 $b_0$ 分量得 $c_\infty=0$，再看各 $b_n$ 分量得 $c_n=0$。

设 $E=\{e_\lambda\}_{\lambda\in\Lambda}$ 满足题设。**单元集 $\Lambda_0=\{\lambda\}$ 也是有限集**，故 $\operatorname{span}\{e_\lambda\}=\operatorname{span}\{x_\lambda\}$，即两者同向：

$$
e_\lambda=\pm\frac{x_\lambda}{\lVert x_\lambda\rVert}.
$$

于是 $e_n=\pm b_n$、$e_\infty=\pm x_\infty/\lVert x_\infty\rVert$。但 $\langle x_\infty,b_1\rangle=1\ne0$，故 $e_\infty\not\perp e_1$，与 $E$ 标准正交矛盾。**所以题设的 $E$ 不存在。**

**诊断。** 题面同时要求两件事：

- $E$ 标准正交：$\langle e_\lambda,e_\mu\rangle=0$（$\lambda\ne\mu$）；
- 单元集上的张成相等：$\operatorname{span}\{e_\lambda\}=\operatorname{span}\{x_\lambda\}$，即 $e_\lambda$ 与 $x_\lambda$ 同向。

两条合起来就是「$x_\lambda$ 两两正交」。所以原族必须是正交族，此时 $e_\lambda=x_\lambda/\lVert x_\lambda\rVert$ 是唯一解，结论平凡。题面的本意应当是**闭包**意义下的张成 —— 下面给出正确版本。

**正确的命题。** 设 $F=\{x_\lambda:\lambda\in\Lambda\}$ 是内积空间中的线性无关族，$\Lambda$ 良序。则存在**子族** $\Lambda'\subseteq\Lambda$ 与标准正交族 $E=\{e_\lambda:\lambda\in\Lambda'\}$ 使

$$
\overline{\operatorname{span}}E=\overline{\operatorname{span}}F .
$$

若再把「线性无关」加强为

$$
x_\lambda\notin\overline{\operatorname{span}}\{x_\mu:\mu<\lambda\}\qquad(\forall\lambda\in\Lambda),
$$

则 $\Lambda'=\Lambda$，且对每个 $\lambda$ 有 $\overline{\operatorname{span}}\{e_\mu:\mu\le\lambda\}=\overline{\operatorname{span}}\{x_\mu:\mu\le\lambda\}$。

**证明。** 超限递归。设 $\{e_\mu:\mu<\lambda\}$ 已造好且

$$
\overline{\operatorname{span}}\{e_\mu:\mu<\lambda\}=\overline{\operatorname{span}}\{x_\mu:\mu<\lambda\},
$$

令

$$
u_\lambda=x_\lambda-\sum_{\mu<\lambda}\langle x_\lambda,e_\mu\rangle e_\mu .
$$

这个和有意义：由 Bessel 不等式 $\sum_{\mu<\lambda}\lvert\langle x_\lambda,e_\mu\rangle\rvert^2\le\lVert x_\lambda\rVert^2<\infty$，非零项至多可数，故按 Cauchy 判据收敛。

*若 $u_\lambda\ne0$*，令 $e_\lambda=u_\lambda/\lVert u_\lambda\rVert$。此时 $e_\lambda\perp e_\mu$（$\mu<\lambda$）、$\lVert e_\lambda\rVert=1$，且

$$
x_\lambda=\lVert u_\lambda\rVert e_\lambda+\sum_{\mu<\lambda}\langle x_\lambda,e_\mu\rangle e_\mu ,
$$

右端两项分别落在 $\operatorname{span}\{e_\lambda\}$ 与 $\overline{\operatorname{span}}\{e_\mu:\mu<\lambda\}$ 中，故 $x_\lambda\in\overline{\operatorname{span}}\{e_\mu:\mu\le\lambda\}$；反向由 $e_\lambda$ 的构造同理（$e_\lambda$ 是 $x_\lambda$ 与旧 $e_\mu$ 的极限组合）。于是以 $\lambda$ 结尾的闭包张成相等，归纳假设传到 $\lambda$。

*若 $u_\lambda=0$*，则 $x_\lambda\in\overline{\operatorname{span}}\{e_\mu:\mu<\lambda\}=\overline{\operatorname{span}}\{x_\mu:\mu<\lambda\}$。此时**丢掉** $x_\lambda$（取 $\lambda\notin\Lambda'$），

$$
\overline{\operatorname{span}}\{x_\mu:\mu\le\lambda\}=\overline{\operatorname{span}}\{x_\mu:\mu<\lambda\},
$$

归纳假设照样传给 $\lambda$。

*极限序数处*：$\overline{\operatorname{span}}\{x_\mu:\mu<\lambda\}=\overline{\bigcup_{\mu<\lambda}\overline{\operatorname{span}}\{x_\nu:\nu\le\mu\}}$，这一步逐项套归纳假设即得。

递归走完给出 $\overline{\operatorname{span}}E=\overline{\operatorname{span}}F$。在加强条件下 $u_\lambda=0$ 会给出 $x_\lambda\in\overline{\operatorname{span}}\{x_\mu:\mu<\lambda\}$，与假设矛盾，故 $\Lambda'=\Lambda$。$\square$

> **说明（$\Lambda'$ 为什么必须允许真包含于 $\Lambda$）** 极限序数处的缺口是实质的：那时前缀是无限集，$\operatorname{span}$ 一般**不闭**，「$x_\lambda$ 线性独立于前缀」只给出 $x_\lambda\notin\operatorname{span}$，给不出 $x_\lambda\notin\overline{\operatorname{span}}$，于是 $u_\lambda$ 可能为 $0$。取 $x_n=b_n$、$x_\infty=\sum_{n\ge1}b_n/n$ 就是这种情形：$u_\infty=0$，$e_\infty$ 根本造不出来。有限序数处没有这个问题（前缀的 $\operatorname{span}$ 是有限维、因而闭），这正是练习 1 与本题的分界。见「订正」第 7 条。

**练习 3** 设 $H$ 是可分 Hilbert 空间，证明 $H$ 中每个标准正交集可数。

**解。** 设 $E=\{e_\lambda:\lambda\in\Lambda\}$ 标准正交，$D$ 是可数稠密集。不同元素满足 $\lVert e_\lambda-e_{\lambda'}\rVert=\sqrt2$，故开球族 $\{B(e_\lambda;1/2)\}_{\lambda\in\Lambda}$ 两两不交（若 $z$ 同属两球，则 $\sqrt2\le\lVert e_\lambda-z\rVert+\lVert z-e_{\lambda'}\rVert<1$，矛盾）。每个球含 $D$ 中一点 $x_{\lambda}$；不交性保证 $\lambda\mapsto x_\lambda$ 是单射。于是 $\#\Lambda\le\#D=\aleph_0$。$\square$

> **要点** 这就是例 3.4.12(c) 的证明，只是把「正交基」放宽成「标准正交集」。注意半径必须 $<1/\sqrt2$ 的一半即 $\sqrt2/2$ 才能保证不交；取 $1/2$ 是安全的。

**练习 4** 设 $\{e_n:n\in\mathbb N\}$ 是 Hilbert 空间 $H$ 中的标准正交集。证明 $e_n\rightharpoonup0$（弱收敛），即对任意 $y\in H$ 有 $\langle e_n,y\rangle\to0$。

**解。** 固定 $y\in H$。由 Bessel 不等式，部分和 $\sum_{n=1}^N\lvert\langle y,e_n\rangle\rvert^2\le\lVert y\rVert^2$ 有界，故收敛级数

$$
\sum_{n=1}^\infty\lvert\langle y,e_n\rangle\rvert^2\le\lVert y\rVert^2<\infty ,
$$

其通项趋于零：$\lvert\langle y,e_n\rangle\rvert\to0$。于是 $\langle e_n,y\rangle=\overline{\langle y,e_n\rangle}\to0$。$\square$

> **要点（弱收敛不等于强收敛）** 对正交基 $\{e_n\}$ 而言 $\lVert e_n\rVert=1$，故 $e_n\not\to0$（强收敛意义下）。弱收敛只要求「在所有方向上投影趋于零」，$e_n$ 把质量「摊到越来越远的方向上」，这正是弱拓扑看不见的。这与 [[05-Banach空间]] 里「弱收敛 $\not\Rightarrow$ 强收敛」是同一现象。

**练习 5** 设 $(e_n)_{n\in\mathbb N}$ 是 $H$ 的正交基。证明：对任意标准正交族 $(f_n)_{n\in\mathbb N}$，若

$$
\sum_{n=1}^\infty\lVert e_n-f_n\rVert^2<\infty ,
$$

则 $(f_n)$ 也是正交基。

**解。** 记 $S=\sum_n\lVert e_n-f_n\rVert^2$。先做两个化简。

**(i)** $\lVert e_n-f_n\rVert^2=2-2\operatorname{Re}\langle e_n,f_n\rangle$，故 $S<\infty$ 等价于 $\sum_n\bigl(1-\operatorname{Re}\langle e_n,f_n\rangle\bigr)<\infty$。

**(ii)** 定义 $Vx=\sum_n\langle x,e_n\rangle f_n$。由 $(e_n)$ 是正交基与 Parseval，右端收敛且

$$
\lVert Vx\rVert^2=\sum_n\lvert\langle x,e_n\rangle\rvert^2=\lVert x\rVert^2 ,
$$

故 $V$ 是等距，$Ve_n=f_n$。令 $K=V-I$，则 $Ke_n=f_n-e_n$，

$$
\lVert K\rVert_{HS}^2:=\sum_n\lVert Ke_n\rVert^2=S .
$$

设 $M=\overline{\operatorname{span}}\{f_n\}$，$P$ 为到 $M^\perp$ 的正交投影。**要证 $M^\perp=\{0\}$。**

**小扰动情形 $S<1$。** 此时 $\lVert K\rVert\le\lVert K\rVert_{HS}=\sqrt S<1$，故 $V=I+K$ 可逆，逆由 Neumann 级数给出

$$
V^{-1}=\sum_{j=0}^\infty(-K)^j,\qquad \lVert V^{-1}\rVert\le\frac{1}{1-\sqrt S} .
$$

于是 $V$ 满射，$\operatorname{ran}V=H$，即 $\overline{\operatorname{span}}\{f_n\}=H$。由定理 3.4.7 的等价刻画，$(f_n)$ 是正交基 —— **小扰动情形至此证毕**。

**补充（$S<\infty$ 的一般情形）** 结论仍然成立，但上面的 Neumann 论证不够（$\sqrt S$ 未必 $<1$）。正确的路子是：$K$ 是 Hilbert–Schmidt 算子因而**紧**，于是 $V=I+K$ 是 Fredholm 算子且指标为 $0$；又 $V$ 等距故 $\ker V=\{0\}$，而 $\operatorname{coker}V=(\operatorname{ran}V)^\perp=M^\perp$，故

$$
\dim M^\perp=\operatorname{ind}V=0 .
$$

定量版本（把指标算成迹）是：$I-VV^*$ 是到 $M^\perp$ 的投影，故

$$
\dim M^\perp=\operatorname{tr}(I-VV^*)=-\operatorname{tr}\bigl(K+K^*+KK^*\bigr)=-\Bigl(2\operatorname{Re}\operatorname{tr}K+\lVert K\rVert_{HS}^2\Bigr),
$$

而 $\operatorname{tr}K=\sum_n\langle Ke_n,e_n\rangle=\sum_n\bigl(\langle f_n,e_n\rangle-1\bigr)=-\frac{S}{2}$，代入得 $\dim M^\perp=-(-S+S)=0$。

这条路线用到紧算子与迹类算子，超出本章范围。**若考试只考本章工具，记住 $S<1$ 的 Neumann 证明即可**；题面若真是 $S<\infty$，则要意识到它比本章工具难。见「订正」第 8 条。

**练习 6** 设 $f_n:\mathbb R\to\mathbb C$ 由

$$
f_n(x)=\pi^{-1/2}\frac{(x-i)^n}{(x+i)^{n+1}}
$$

给出。证明 $\{f_1,f_2,\dots\}$ 在 $L^2(\mathbb R)$ 中标准正交，即

$$
\int_{-\infty}^{\infty}\overline{f_m(t)}f_n(t)\,dt=\begin{cases}1,&m=n,\\0,&m\ne n.\end{cases}
$$

**解。** **可积性**：注意 $\lvert t-i\rvert=\lvert t+i\rvert=\sqrt{t^2+1}$，故

$$
\lvert f_n(t)\rvert^2=\frac{1}{\pi}\cdot\frac{(t^2+1)^n}{(t^2+1)^{n+1}}=\frac{1}{\pi(t^2+1)},
$$

与 $n$ 无关，且 $\int_{\mathbb R}\frac{dt}{\pi(t^2+1)}=1$。所以每个 $f_n\in L^2(\mathbb R)$ 且 $\lVert f_n\rVert=1$。

**正交性**：设 $k=n-m$。因 $\overline{f_m(t)}=\pi^{-1/2}\frac{(t+i)^m}{(t-i)^{m+1}}$，

$$
\overline{f_m(t)}f_n(t)=\frac{1}{\pi}\cdot\frac{(t+i)^m(t-i)^n}{(t-i)^{m+1}(t+i)^{n+1}}=\frac{1}{\pi}\cdot\frac{1}{t^2+1}\Bigl(\frac{t-i}{t+i}\Bigr)^{k} .
$$

作替换 $t=\tan\theta$，$\theta\in(-\pi/2,\pi/2)$，则 $dt=\sec^2\theta\,d\theta$，$\frac{1}{t^2+1}=\cos^2\theta$，且

$$
t+i=\frac{\sin\theta+i\cos\theta}{\cos\theta}=\frac{ie^{-i\theta}}{\cos\theta},\qquad t-i=\frac{-ie^{i\theta}}{\cos\theta},
$$

故 $\dfrac{t-i}{t+i}=-e^{2i\theta}$。代入得

$$
\int_{\mathbb R}\overline{f_m}f_n\,dt=\frac{1}{\pi}\int_{-\pi/2}^{\pi/2}(-1)^ke^{2ik\theta}\,d\theta .
$$

$k=0$ 时右端 $=\frac{1}{\pi}\cdot\pi=1$；$k\ne0$ 时

$$
\int_{-\pi/2}^{\pi/2}e^{2ik\theta}d\theta=\frac{e^{ik\pi}-e^{-ik\pi}}{2ik}=0 .
$$

故族标准正交。$\square$

> **补充（这族函数是什么）** 它们来自 Cayley 变换 $z\mapsto\frac{z-i}{z+i}$（把上半平面映到单位圆盘）的搬运：$f_n$ 是 $z^n$ 在 $L^2(\mathbb R)$ 中的对应物，构成上半平面 **Hardy 空间** $H^2(\mathbb C^+)$ 的标准正交基。注意它在 $L^2(\mathbb R)$ 中**不完整** —— 其闭包是 $H^2(\mathbb C^+)$，正交补是下半平面的 Hardy 空间，不是 $\{0\}$。所以这题只要求「标准正交」，若问「是否正交基」答案是否定的。

**练习 7** 设 $(e_n)_{n\in\mathbb N}$ 是 $H$ 中的标准正交集。证明对任意 $x\in H$ 与 $M>0$，

$$
\operatorname{card}\bigl(\{n:\lvert\langle x,e_n\rangle\rvert>M\}\bigr)\le\frac{\lVert x\rVert^2}{M^2} .
$$

**解。** 设 $F=\{n:\lvert\langle x,e_n\rangle\rvert>M\}$。对任意有限 $F_0\subseteq F$，由 Bessel 不等式

$$
\#F_0\cdot M^2<\sum_{n\in F_0}\lvert\langle x,e_n\rangle\rvert^2\le\lVert x\rVert^2 ,
$$

故 $\#F_0<\lVert x\rVert^2/M^2$ 对一切有限子集成立，取上确界得 $\#F\le\lVert x\rVert^2/M^2$。$\square$

> **要点** 这就是 Bessel 引理里「$\{\lambda:\lvert\langle x,e_\lambda\rangle\rvert>1/k\}$ 有限」的定量版，也说明**系数衰减的速度受范数控制**：$x$ 越「小」，大系数越少。Parseval 是它的极限形式（令 $M\to0$ 并把区间分成可数多层，各层计数相加得 $\sum_n\lvert\langle x,e_n\rangle\rvert^2\le\lVert x\rVert^2$）。

**练习 8** 设 $H$ 是无穷维可分 Hilbert 空间。证明 $H$ 上存在一个与原范数**不等价**的范数。

**解。** 取 $H$ 的一组正交基 $(e_n)$（可数，因可分）。**第一步：造不连续线性泛函。** 取 $H$ 的 Hamel 基 $\mathcal B$（Zorn 引理）。因 $H$ 无穷维，$\mathcal B$ 无限，故可从中取一个**可数无限**子集 $\{v_k\}_{k\ge1}$；记 $\{u_j\}_{j\in J}=\mathcal B\setminus\{v_k\}$（$J$ 任意指标集，可以空）。定义 $f$ 在基元上的值

$$
f(u_j)=0,\qquad f(v_k)=k\lVert v_k\rVert ,\quad k=1,2,\dots
$$

因 $\mathcal B$ 是 Hamel 基，$f$ 唯一地线性延拓为 $H$ 上的线性泛函。$f$ **不连续**：若连续，则存在 $C$ 使 $\lvert f(x)\rvert\le C\lVert x\rVert$ 对一切 $x$；但取 $x=v_k/\lVert v_k\rVert$ 得 $\lvert f(x)\rvert=k$，对 $k$ 无界，矛盾。

**第二步：定义新范数。** 令

$$
\lVert x\rVert'=\lVert x\rVert+\lvert f(x)\rvert .
$$

这是范数：正定性来自 $\lVert x\rVert$，齐次性与三角不等式来自 $f$ 线性；且 $\lVert x\rVert\le\lVert x\rVert'$，故 $\lVert\cdot\rVert'$ 比原范数强。

**第三步：不等价。** 若两范数等价，则存在 $C$ 使 $\lVert x\rVert'\le C\lVert x\rVert$，特别 $\lvert f(x)\rvert\le C\lVert x\rVert$，即 $f$ 连续，与第一步矛盾。故不等价。$\square$

> **补充（顺带得到一个不完备的范数）** 更强的结论：$(H,\lVert\cdot\rVert')$ 必然**不完备**。否则恒等映射 $\mathrm{id}:(H,\lVert\cdot\rVert')\to(H,\lVert\cdot\rVert)$ 是有界线性双射（$\lVert\mathrm{id}\rVert\le1$），由开映射定理（[[05-Banach空间]]）其逆有界，即两范数等价，矛盾。所以「无穷维空间上可以装一个不完备的范数」这件事，本质是**开映射定理的逆否**。

> **补充（一个更具体的构造）** 也可以用无界自伴算子：取 $(e_n)$ 与 $Tx=\sum_n n\langle x,e_n\rangle e_n$，其定义域 $D(T)=\{x:\sum_nn^2\lvert\langle x,e_n\rangle\rvert^2<\infty\}$ 在 $H$ 中稠密但不闭，$\lVert x\rVert_T=\lVert x\rVert+\lVert Tx\rVert$ 是 $D(T)$ 上的范数。但这是**子空间**上的范数，不是全空间上的；要得到全空间上的不等价范数，仍须走第一步的不连续泛函。
