# 17 大定理 · Hahn–Banach 延拓定理

> 系列：[[01-预备·Zorn引理与向量空间]] · [[02-度量空间与拓扑空间]] · [[03-拓扑向量空间]] · [[04-赋范空间]] · [[05-Banach空间]] · [[06-可分Banach空间]] · [[07-Banach空间·完备化与紧性]] · [[08-Hilbert空间·基本性质]] · [[09-Hilbert空间·最佳逼近]] · [[10-Hilbert空间·正交分解]] · [[11-Hilbert空间·正交基]] · [[12-连续线性算子·有界性与算子范数]] · [[13-连续线性算子·连续线性泛函与弱拓扑]] · [[14-连续线性算子·对偶空间的例子]] · [[15-连续线性算子·伴随算子]] · [[16-连续线性算子·投影算子]] · [[18-大定理·半范数与Minkowski泛函]] · [[19-大定理·分离定理]] · [[20-大定理·一致有界原理]] · [[21-大定理·开映射与闭图像定理]]
>
> 前四章里有一件事一直被绕着走：**对偶空间到底有多「大」**。给定 $x_0\ne0$，$E^*$ 里有没有一个元素 $f$ 真的把 $x_0$ 送到 $\lVert x_0\rVert$？给定一个闭子空间 $M$ 和一个外点 $x_0$，有没有泛函在 $M$ 上消失而在 $x_0$ 处不为零？如果没有，那么「弱拓扑」、「对偶配对」这些构造都可能退化成平凡，13 篇末尾留下的两个缺口（$\sigma(E,E^*)$ 是 Hausdorff、$(\ell^\infty)^*\supsetneq\ell^1$）也无法填补。
>
> Hahn–Banach 定理就是回答这些问题的**唯一**工具，而且是**纯代数 + Zorn** 的工具 —— 它不需要 $E$ 完备，也不需要 $E$ 可分，甚至不需要 $E$ 是赋范空间（只要有一个次线性泛函控制住 $f$）。
>
> 本节七件事：
>
> 1. **定理本身**（定理 5.1.1）：$M\subseteq E$ 子空间、$f\in M^*$，则存在 $g\in E^*$ 使 $g|_M=f$、$\lVert g\rVert=\lVert f\rVert$。证明分三步 —— **实化归约**、**单步延拓**、**Zorn**。
> 2. **单步延拓的算术**（5.1.2）：核心是一个「两个上确界可比」的不等式，教材写得太快，我把 $\alpha>0$ 与 $\alpha<0$ 两种情形逐字算了一遍。这一步是全定理唯一有内容的地方。
> 3. **Riesz 表示**（推论 5.1.2）：$C[a,b]^*$ 恰是规范有界变差函数，$\lVert F\rVert=V(f)$。这是 HB 的第一个「非平凡应用」—— 先在 $B[a,b]$（有界函数空间）上延拓，再取特征函数造出 $f$。
> 4. **造分离泛函**（定理 5.1.3）：$x_0\notin M$、$M$ 闭 $\Rightarrow$ 存在 $\lVert f\rVert=1$、$f|_M=0$、$f(x_0)=d(x_0,M)$。
> 5. **范数的对偶公式**（推论 5.1.4）：$\lVert x_0\rVert=\sup_{\lVert f\rVert\le1}\lvert f(x_0)\rvert$，且上确界**可达**。这条公式是「弱有界 $\Rightarrow$ 范数有界」的支点。
> 6. **$\mathcal B(E,F)$ 的完备性是双向的**（定理 5.1.5）：目标空间完备 $\Rightarrow$ 算子空间完备是 4.2 已证的；反过来要用 HB 造「探针」算子。
> 7. **可分性与自反性**（命题 5.1.6、定义 5.1.9）：$E^*$ 可分 $\Rightarrow$ $E$ 可分（**反之假**）；$J:E\to E^{**}$ 是等距嵌入，自反指 $J$ 满。

## 5.1 Hahn–Banach 延拓定理

### 5.1.1 定理的陈述

**定理 5.1.1（Hahn–Banach 延拓定理）** 设 $M$ 是赋范空间 $E$ 的子空间，$f\in M^*$。则 $f$ 可延拓为 $g\in E^*$，且

$$
\lVert g\rVert_{E^*}=\lVert f\rVert_{M^*} .
$$

这里「延拓」指 $g|_M=f$，即 $g(m)=f(m)$ 对一切 $m\in M$。

> **要点（这个定理凭什么叫「大定理」）** 它有三个惊人之处。
>
> 第一，**毫无拓扑假设**。$E$ 不必完备、不必可分、不必自反，$M$ 不必闭。证明里没有一次用到极限，全部是「取上确界 + Zorn」。它是**纯序**的定理：真正用到的只有「$\lVert\cdot\rVert$ 是次线性的」这一条。
>
> 第二，**范数不增**。延拓保持范数不变，不是 $\le$ 而是 $=$。这一点使它成为「用低维信息控制高维」的标准手段：只要在 $M$ 上算出了范数，在 $E$ 上的范数就知道了。
>
> 第三，**不唯一**。这是它和 Riesz 表示定理最大的区别 —— 4.4 的 Riesz 表示是「唯一的」，HB 延拓一般**有无穷多个**（练习 4 给出最干净的样例）。原因很直白：Step 2 里 $r_0$ 只要落在一个**区间** $[\sup,\inf]$ 里就行，区间通常是正的宽度。

### 5.1.2 第一步：复情形归约为实情形

**引理（实化归约）** 设 $f$ 是复向量空间 $M$ 上的复线性泛函，令 $u=\operatorname{Re}f$。则 $u$ 是 $M$ 上的实线性泛函，且

$$
f(x)=u(x)-iu(ix),\qquad \lVert u\rVert_{M,\mathbb R}=\lVert f\rVert_{M,\mathbb C} .
$$

**证明。** **$u$ 实线性。** 显然 $u$ 实齐次、实可加（取 $f$ 的实部）。

**还原公式。** 由 $f$ 复线性，$f(ix)=if(x)$。写 $f(x)=u(x)+iv(x)$，其中 $v=\operatorname{Im}f$ 是实值的。则

$$
f(ix)=u(ix)+iv(ix)=if(x)=iu(x)-v(x),
$$

比较实部得 $u(ix)=-v(x)$，即 $v(x)=-u(ix)$。故

$$
f(x)=u(x)+iv(x)=u(x)-iu(ix) .
$$

**范数相等。** 一方面 $\lvert u(x)\rvert=\lvert\operatorname{Re}f(x)\rvert\le\lvert f(x)\rvert\le\lVert f\rVert\lVert x\rVert$，故 $\lVert u\rVert\le\lVert f\rVert$。

另一方面，取 $\lVert x_n\rVert\le1$ 使 $\lvert f(x_n)\rvert\to\lVert f\rVert$ 且 $f(x_n)\ne0$（$f\ne0$ 时这样的序列存在），令

$$
y_n=\frac{f(x_n)}{\lvert f(x_n)\rvert}\,x_n .
$$

则 $\lVert y_n\rVert=\lVert x_n\rVert\le1$，且

$$
f(y_n)=\frac{f(x_n)}{\lvert f(x_n)\rvert}f(x_n)=\frac{\lvert f(x_n)\rvert^2}{\lvert f(x_n)\rvert}=\lvert f(x_n)\rvert\longrightarrow\lVert f\rVert .
$$

此时 $f(y_n)>0$ 是**正实数**，故 $u(y_n)=\operatorname{Re}f(y_n)=f(y_n)\to\lVert f\rVert$。于是

$$
\lVert f\rVert=\lim\lvert u(y_n)\rvert\le\lVert u\rVert .
$$

两向合并 $\lVert u\rVert=\lVert f\rVert$。$\square$

> **补充（为什么要先「转正」）** 教材这一步的技巧是**用 $f$ 自己的相位把 $x_n$ 转成 $f(y_n)\in[0,\infty)$**。如果不转，$\lvert u(y_n)\rvert$ 可能远小于 $\lvert f(y_n)\rvert$ —— 比如 $f(x)=i\lVert x\rVert$ 时 $u\equiv0$。这正是「复情形要格外小心」的典型：**实情形对、复情形错** 的坑（14/15 篇已记了五类，这是第六类的前置）。
>
> 顺便注意：$y_n$ 的模长取自 $f(x_n)$ 的相位，而 $f(x_n)$ 本身的相位是任意的。所以这个「转正」操作对**任何** $f$ 都有效，不需要 $f$ 是实的。

**归约的逻辑。** 若 $\mathbb K=\mathbb C$，把 $E$ 看成实向量空间 $E_{\mathbb R}$，$M$ 看成 $M_{\mathbb R}$，$u=\operatorname{Re}f$ 是 $M_{\mathbb R}$ 上的实线性泛函，范数不变。若实情形定理已证，则存在实线性 $v:E_{\mathbb R}\to\mathbb R$ 使 $v|_{M_{\mathbb R}}=u$、$\lVert v\rVert=\lVert u\rVert$。令

$$
g(x)=v(x)-iv(ix),\qquad x\in E .
$$

则 $g$ 是**复**线性的（这是关键，要单独验）：

$$
g(ix)=v(ix)-iv(i\cdot ix)=v(ix)+iv(x)=i\bigl(v(x)-iv(ix)\bigr)=ig(x),
$$

且 $g$ 复可加。又 $g|_M=u-iu(i\,\cdot)=f$。最后 $\lvert g(x)\rvert$：对任意 $x$ 取相位 $\omega$ 使 $\lvert g(x)\rvert=\omega g(x)$（$\lvert\omega\rvert=1$），则 $\omega g(x)=g(\omega x)$ 是实数，故

$$
\lvert g(x)\rvert=g(\omega x)=v(\omega x)\le\lVert v\rVert\lVert \omega x\rVert=\lVert v\rVert\lVert x\rVert ,
$$

得 $\lVert g\rVert\le\lVert v\rVert=\lVert u\rVert=\lVert f\rVert$；反向 $\lVert g\rVert\ge\lVert f\rVert$ 因 $g$ 延拓 $f$。故 $\lVert g\rVert=\lVert f\rVert$。

> **要点（$\lvert g(x)\rvert=\sup_{\lvert\omega\rvert=1}\operatorname{Re}(\omega g(x))$）** 上面那个「取相位」的论证是复泛函范数估计的标准套路：**复数的模等于它在所有相位上的实部的最大值**。15 篇里 $T^*$ 的范数、14 篇里相位对齐取等号，用的都是同一句话。记住它，第 5 章后面还要反复用。

以下设 $\mathbb K=\mathbb R$，且（不失一般性，把 $f$ 除以 $\lVert f\rVert$）$\lVert f\rVert=1$。

### 5.1.3 第二步：单步延拓 —— 全定理唯一有内容的地方

**命题（单步延拓）** 设 $M\subsetneq E$ 是实赋范空间的真子空间，$x_0\in E\setminus M$，$f\in M^*$、$\lVert f\rVert=1$。令 $M_0=\operatorname{span}\{M,x_0\}$。则存在 $f_0\in M_0^*$ 使 $f_0|_M=f$、$\lVert f_0\rVert_{M_0}=1$。

**证明。** **参数化。** 每个 $y\in M_0$ 唯一地写成 $y=x+\alpha x_0$（$x\in M$、$\alpha\in\mathbb R$）：若 $x+\alpha x_0=x'+\alpha'x_0$，则 $(\alpha-\alpha')x_0=x'-x\in M$，由 $x_0\notin M$ 得 $\alpha=\alpha'$、$x=x'$。于是延拓由单个实数

$$
r_0:=f_0(x_0)
$$

完全决定：

$$
f_0(x+\alpha x_0)=f(x)+\alpha r_0 .
$$

这是良定义的线性泛函，且 $\lVert f_0\rVert\ge\lVert f\rVert=1$（因 $M_0\supseteq M$）。

**化归为对 $r_0$ 的一个不等式。** 要求 $\lVert f_0\rVert\le1$，即

$$
\lvert f(x)+\alpha r_0\rvert\le\lVert x+\alpha x_0\rVert ,\qquad \forall\, x\in M,\ \alpha\in\mathbb R .\tag{5.1.1}
$$

把绝对值拆开：

$$
-f(x)-\lVert x+\alpha x_0\rVert\ \le\ \alpha r_0\ \le\ -f(x)+\lVert x+\alpha x_0\rVert .\tag{5.1.2}
$$

$\alpha=0$ 时 (5.1.2) 化为 $-\lVert x\rVert\le0\le\lVert x\rVert$，恒成立。故只需 $\alpha\ne0$。

**$\alpha>0$。** 除以 $\alpha>0$：

$$
-\frac{f(x)}{\alpha}-\Bigl\lVert \frac{x}{\alpha}+x_0\Bigr\rVert\ \le\ r_0\ \le\ -\frac{f(x)}{\alpha}+\Bigl\lVert\frac{x}{\alpha}+x_0\Bigr\rVert .
$$

因 $\alpha>0$，映射 $x\mapsto u=x/\alpha$ 是 $M$ 到 $M$ 的双射（$M$ 是子空间），故上式等价于

$$
-f(u)-\lVert u+x_0\rVert\ \le\ r_0\ \le\ -f(u)+\lVert u+x_0\rVert ,\qquad \forall\, u\in M .\tag{5.1.3a}
$$

**$\alpha<0$。** 记 $\beta=-\alpha>0$。除以 $\alpha<0$ 要**变号**：

$$
\frac{-f(x)+\lVert x+\alpha x_0\rVert}{\alpha}\ \le\ r_0\ \le\ \frac{-f(x)-\lVert x+\alpha x_0\rVert}{\alpha} .
$$

用 $\alpha=-\beta$，即 $\lVert x-\beta x_0\rVert=\lVert \beta x_0-x\rVert$：

$$
\frac{f(x)}{\beta}-\frac{\lVert \beta x_0-x\rVert}{\beta}\ \le\ r_0\ \le\ \frac{f(x)}{\beta}+\frac{\lVert \beta x_0-x\rVert}{\beta} .
$$

令 $u=x/\beta\in M$（$\beta>0$，双射），并用 $\lVert \beta x_0-x\rVert=\beta\lVert x_0-u\rVert$：

$$
f(u)-\lVert u-x_0\rVert\ \le\ r_0\ \le\ f(u)+\lVert u-x_0\rVert ,\qquad\forall\,u\in M .
$$

再用 $\lVert u-x_0\rVert=\lVert x_0-u\rVert$ 与 $v=-u$（$M$ 对取负封闭，故 $v$ 也跑遍 $M$，且 $f(v)=-f(u)$）：

$$
-f(v)-\lVert v+x_0\rVert\ \le\ r_0\ \le\ -f(v)+\lVert v+x_0\rVert ,\qquad\forall\, v\in M .\tag{5.1.3b}
$$

与 (5.1.3a) 完全一致。故 (5.1.1) 等价于**单个条件**

$$
-f(x)-\lVert x+x_0\rVert\ \le\ r_0\ \le\ -f(x)+\lVert x+x_0\rVert ,\qquad \forall\, x\in M .\tag{5.1.4}
$$

**$r_0$ 存在。** (5.1.4) 有解当且仅当

$$
\sup_{x\in M}\bigl\{-f(x)-\lVert x+x_0\rVert\bigr\}\ \le\ \inf_{y\in M}\bigl\{-f(y)+\lVert y+x_0\rVert\bigr\} .\tag{5.1.5}
$$

验证 (5.1.5)：对任意 $x,y\in M$，

$$
f(y)-f(x)=f(y-x)\le\lvert f(y-x)\rvert\le\lVert y-x\rVert=\lVert (y+x_0)-(x+x_0)\rVert\le\lVert y+x_0\rVert+\lVert x+x_0\rVert .
$$

移项即 $-f(x)-\lVert x+x_0\rVert\le -f(y)+\lVert y+x_0\rVert$。左边只含 $x$、右边只含 $y$，故对上确界/下确界仍成立：

$$
\sup_{x}\bigl\{-f(x)-\lVert x+x_0\rVert\bigr\}\le\inf_{y}\bigl\{-f(y)+\lVert y+x_0\rVert\bigr\} .
$$

取任一 $r_0$ 落在此区间（可能退化为一点）内，即得 $\lVert f_0\rVert\le1$，故 $\lVert f_0\rVert=1$。$\square$

> **要点（不能取 $r_0=0$）** 最自然的想法是令 $f_0(x_0)=0$，即「在 $x_0$ 上消失」。这**一般不行**：$r_0=0$ 属于 (5.1.4) 的区间，当且仅当 $\lvert f(x)\rvert\le\lVert x+x_0\rVert$ 对一切 $x\in M$，而这是额外的要求。$M$ 为超平面、$x_0$ 与 $M$ 距离很小时恰恰会破。所以 $r_0$ 只能「落在区间里」，一般有正宽度 —— 这就是延拓**不唯一**的根源。

> **补充（区间的宽度）** 设 $d=d(x_0,M)$。容易验证 $\sup_x\{-f(x)-\lVert x+x_0\rVert\}\le-\lVert f\rVert d$ 且 $\inf_y\{-f(y)+\lVert y+x_0\rVert\}\ge\lVert f\rVert d$，因为 $\lVert x+x_0\rVert=\lVert x_0-(-x)\rVert\ge d(x_0,M)=d$（与练习 7 的同一计算）。等号成立（即区间退化为一点、延拓唯一）当且仅当 $M$ 是**余一维**的且 $f$ 的范数在某个方向上被「恰好达到」。练习 3 的 $\mathbb R^2$ 例子正是这种临界情形 —— 那里区间退化为一点，所以延拓唯一。

### 5.1.4 第三步：Zorn

**证明（定理 5.1.1 的收尾）。** 令

$$
\mathcal S=\bigl\{(h,H)\ :\ H\subseteq E\ \text{是子空间},\ M\subseteq H,\ h\in H^*,\ h|_M=f,\ \lVert h\rVert=\lVert f\rVert=1\bigr\} .
$$

$\mathcal S\ne\varnothing$，因 $(f,M)\in\mathcal S$。在 $\mathcal S$ 上定义偏序

$$
(h_1,H_1)\le(h_2,H_2)\iff H_1\subseteq H_2\ \text{且}\ h_2|_{H_1}=h_1 .
$$

**链有上界。** 设 $\mathcal C\subseteq\mathcal S$ 是全序子集（链），令

$$
K=\bigcup_{(h,H)\in\mathcal C}H,\qquad k(x)=h(x)\ \text{若}\ x\in H\ \text{且}\ (h,H)\in\mathcal C .
$$

- **$K$ 是子空间**：取 $x,y\in K$，则存在 $(h_1,H_1),(h_2,H_2)\in\mathcal C$ 使 $x\in H_1$、$y\in H_2$；链性质给 $H_1\subseteq H_2$ 或 $H_2\subseteq H_1$，不妨 $H_1\subseteq H_2$，则 $x,y\in H_2$，故 $x+y\in H_2\subseteq K$；数乘同理。$0\in K$、$M\subseteq K$ 显然。
- **$k$ 良定义**：若 $x\in H_1\cap H_2$，不妨 $(h_1,H_1)\le(h_2,H_2)$，则 $h_2|_{H_1}=h_1$，故 $h_1(x)=h_2(x)$。
- **$k$ 线性**：取 $x,y\in K$，如上同取一个 $H_2\ni x,y$，在 $H_2$ 上用 $h_2$ 的线性。
- **$\lVert k\rVert=1$**：对 $x\in H$（任一 $(h,H)\in\mathcal C$），$\lvert k(x)\rvert=\lvert h(x)\rvert\le\lVert h\rVert\lVert x\rVert=\lVert x\rVert$，故 $\lVert k\rVert\le1$；又 $k$ 延拓每个 $h$，故 $\lVert k\rVert\ge\lVert h\rVert=1$。

于是 $(k,K)\in\mathcal S$ 且是 $\mathcal C$ 的上界。

**极大元即全空间。** 由 Zorn 引理取极大元 $(g,G)$。若 $G\ne E$，取 $x_0\in E\setminus G$，由单步延拓得 $g_0\in(\operatorname{span}\{G,x_0\})^*$ 使 $g_0|_G=g$、$\lVert g_0\rVert=1$。则 $(g_0,\operatorname{span}\{G,x_0\})\in\mathcal S$ 且**严格大于** $(g,G)$，矛盾。故 $G=E$，$g$ 即为所求。$\square$

> **要点（Zorn 用在哪一步，为什么非用不可）** 单步延拓只能把定义域「加一维」。从 $M$ 到 $E$ 可能要加**不可数无穷**多维（例如 $E=C[0,1]$、$M=\{0\}$），所以必须用 Zorn 一次性跨过去。这也解释了为什么 HB 是**非构造性**的：它只说「存在」，给不出公式。$\ell^\infty$ 上那类「Banach 极限」正是因此才显得神秘 —— 你能证明它存在，却写不出它在任何一个具体序列上的值。

### 5.1.5 Riesz 表示定理：$C[a,b]^*$ 是有界变差函数

先回忆 2.1 的定义：$g\in BV[a,b]$（有界变差）称为**规范的**，若 $g(a)=0$ 且 $g$ 右连续（$\lim_{s\to t^+}g(s)=g(t)$，$t\in(a,b)$）。全变差记 $V(g)$。

**推论 5.1.2（Riesz 表示定理）** 每个 $F\in C[a,b]^*$ 由**唯一**的规范 $f\in BV[a,b]$ 表示为

$$
F(x)=\int_a^b x(t)\,df(t),\qquad\forall\,x\in C[a,b],\tag{5.1.6}
$$

其中积分为 Riemann–Stieltjes 积分。并且 $\lVert F\rVert=V(f)$。

**证明。** **一、$\lVert F\rVert\le V(f)$。** 由 RS 积分的定义（对分割取极限），对任意分割 $a=t_0<\cdots<t_n=b$ 与 $\xi_i\in[t_{i-1},t_i]$，

$$
\Bigl\lvert\sum_i x(\xi_i)\bigl(f(t_i)-f(t_{i-1})\bigr)\Bigr\rvert\le\lVert x\rVert_\infty\sum_i\lvert f(t_i)-f(t_{i-1})\rvert\le\lVert x\rVert_\infty V(f),
$$

取极限得 $\lvert F(x)\rvert\le V(f)\lVert x\rVert_\infty$。

**二、唯一性。** 若两个规范 $f_1,f_2$ 给出同一个 $F$，则 $h=f_1-f_2$ 规范且 $\int x\,dh=0$ 对一切连续 $x$。取 $x=\chi$ 的连续逼近（或用右连续性），可得 $h$ 在每个 $[a,s]$ 上的增量 $h(s)-h(a)=0$，故 $h\equiv0$。

**三、造出 $f$。** 关键一步：$C[a,b]$ 是 $B[a,b]$（有界函数空间，上确界范数）的**子空间**，故由 HB 把 $F$ 延拓为 $\tilde F\in B[a,b]^*$，$\lVert\tilde F\rVert=\lVert F\rVert$（仍记作 $F$）。对 $a<s\le b$ 令

$$
f(s)=F\bigl(\chi_{[a,s]}\bigr),\qquad f(a)=0 .
$$

**四、$V(f)\le\lVert F\rVert$。** 取任意分割 $a=t_0<\cdots<t_n=b$，选模 $1$ 的标量 $\xi_i$ 使

$$
\xi_i\bigl(f(t_i)-f(t_{i-1})\bigr)=\bigl\lvert f(t_i)-f(t_{i-1})\bigr\rvert ,
$$

并令

$$
y=\sum_{i=1}^n\xi_i\bigl(\chi_{[a,t_i]}-\chi_{[a,t_{i-1}]}\bigr)\in B[a,b] .\tag{5.1.7}
$$

这些特征函数之差两两支撑不交、值域为 $\{0,1\}$，故 $\lVert y\rVert_\infty=1$。于是

$$
\sum_{i=1}^n\lvert f(t_i)-f(t_{i-1})\rvert=\sum_i\xi_i\bigl(F(\chi_{[a,t_i]})-F(\chi_{[a,t_{i-1}]})\bigr)=F(y)\le\lVert F\rVert\lVert y\rVert=\lVert F\rVert .
$$

对一切分割取上确界：$V(f)\le\lVert F\rVert$。结合第一步，$V(f)=\lVert F\rVert$。

**五、$F$ 确实由 $f$ 积分表示。** 对 $x\in C[a,b]$ 与分割 $p$，令

$$
z_p=\sum_{i=1}^nx(t_{i-1})\bigl(\chi_{[a,t_i]}-\chi_{[a,t_{i-1}]}\bigr) .
$$

则 $F(z_p)=\sum_i x(t_{i-1})\bigl(f(t_i)-f(t_{i-1})\bigr)$。由 $x$ 的一致连续性，$\lVert z_p-x\rVert_\infty\to0$（$x$ 在两个相邻分点之间的振幅趋于 $0$），故 $F(z_p)\to F(x)$。而按 RS 积分的定义，右端正是 $\int_a^b x\,df$ 的 Riemann–Stieltjes 和的极限（左端点取值）。故 $F(x)=\int_a^bx\,df$。$\square$

> **要点（为什么要跳到 $B[a,b]$）** 因为 $C[a,b]$ 里的元素**不够多** —— 想用 $F$ 去「读」一个集合 $[a,s]$，需要 $\chi_{[a,s]}$ 本身在定义域里。$B[a,b]$ 把所有有界函数都装进来了，特征函数自然在其中。代价是 $B[a,b]^*$ 里的泛函未必再由 RS 积分表示，但这不影响：我们只需要 $F$ 在特征函数上的值来定义 $f$。
>
> 这个「先扩空间、再取特征函数」的手法在测度论里就是 **Riesz–Markov 表示定理**的原型：$C[0,1]^*$ 与有限正则 Borel 测度同构。有界变差函数 $f$ 与测度 $df$ 的对应是同一件事。

### 5.1.6 用 HB 造分离泛函

**定理 5.1.3** 设 $M$ 是赋范空间 $E$ 的闭子空间，$x_0\notin M$。则存在 $f\in E^*$ 使

$$
f|_M=0,\qquad f(x_0)=d(x_0,M)>0,\qquad \lVert f\rVert=1 .
$$

**证明。** 记 $d=d(x_0,M)>0$（$M$ 闭 + $x_0\notin M$ 保证 $d>0$），$M_0=\operatorname{span}\{M,x_0\}$，定义

$$
f_0(x+\alpha x_0)=\alpha d,\qquad x\in M,\ \alpha\in\mathbb K .
$$

**线性与延拓性。** 由 5.1.3 的唯一分解，$f_0$ 良定义且线性；$\alpha=1,x=0$ 给 $f_0(x_0)=d$；$\alpha=0$ 给 $f_0|_M=0$。

**$\lVert f_0\rVert\le1$。** 对 $x\in M$、$\alpha\ne0$，因 $-x/\alpha\in M$，

$$
\lVert x+\alpha x_0\rVert=\lvert\alpha\rvert\,\Bigl\lVert \frac{x}{\alpha}+x_0\Bigr\rVert=\lvert\alpha\rvert\,d\Bigl(-\frac{x}{\alpha},x_0\Bigr)\ge\lvert\alpha\rvert\, d=\lvert f_0(x+\alpha x_0)\rvert .
$$

$\alpha=0$ 时两端皆 $0$。故 $\lvert f_0(y)\rvert\le\lVert y\rVert$，$\lVert f_0\rVert\le1$。

**$\lVert f_0\rVert\ge1$。** 取 $x_n\in M$ 使 $\lVert x_n-x_0\rVert\to d$。则 $x_n-x_0\in M_0$ 且

$$
d=\lvert 0-f_0(x_0)\rvert=\lvert f_0(x_n-x_0)\rvert\le\lVert f_0\rVert\lVert x_n-x_0\rVert\to\lVert f_0\rVert d ,
$$

故 $d\le\lVert f_0\rVert d$，即 $\lVert f_0\rVert\ge1$（这里用到 $d>0$）。

**延拓。** 由定理 5.1.1 取 $f\in E^*$ 延拓 $f_0$ 且 $\lVert f\rVert=\lVert f_0\rVert=1$。$\square$

> **要点（这是「$E^*$ 足够大」的定量版本）** 定理 5.1.3 说的是：$E^*$ 不但能把外点与闭子空间**分开**，还能精确地把 $x_0$ 到 $M$ 的距离读出来。它的第一个直接后果是下面这条推论。

**推论 5.1.4** 设 $E$ 是赋范空间，$x_0\ne0$。则存在 $f\in E^*$ 使

$$
f(x_0)=\lVert x_0\rVert,\qquad \lVert f\rVert=1 .
$$

从而

$$
\lVert x_0\rVert=\sup\bigl\{\lvert f(x_0)\rvert\ :\ f\in E^*,\ \lVert f\rVert\le1\bigr\},
$$

且上确界**可达**。

**证明。** 在定理 5.1.3 中取 $M=\{0\}$，则 $d(x_0,\{0\})=\lVert x_0\rVert$，得 $f(x_0)=\lVert x_0\rVert$、$\lVert f\rVert=1$。

对「$\le$」方向（即 $\lvert f(x_0)\rvert\le\lVert x_0\rVert$ 对一切 $\lVert f\rVert\le1$）无需 HB，是范数定义。$\square$

> **要点（「可达」比「等于上确界」强多少）** 一般赋范空间里，范数只在**弱-\* 紧**的单位球上才保证被达到；而这里 $\lVert f\rVert=1$ 的球不是弱-\* 紧的（无限维时），却因为 HB 而总能找到一个**具体的** $f$ 达到。这是 HB 的力量：它不通过紧性，而是直接构造。
>
> 反过来，这个「可达性」正是很多空间**不**自反的原因：若 $J(E)=E^{**}$，则 $E$ 的单位球在 $\sigma(E,E^*)$ 下紧，而很多空间的单位球不弱紧（例如 $c_0$）。

### 5.1.7 $\mathcal B(E,F)$ 的完备性

**定理 5.1.5** 设 $E,F$ 是赋范空间。则 $\mathcal B(E,F)$ 完备 $\iff$ $F$ 完备。

**证明。** **（$\Leftarrow$）** 即 4.2 篇的命题 4.2.3：若 $(T_n)$ 是 $\mathcal B(E,F)$ 中的 Cauchy 列，则对每个 $x$，$\lVert T_nx-T_mx\rVert\le\lVert T_n-T_m\rVert\lVert x\rVert$ 说明 $(T_nx)$ 是 $F$ 中的 Cauchy 列，故收敛到某 $Tx$；$T$ 线性、且 $\lVert Tx\rVert=\lim\lVert T_nx\rVert\le(\sup_n\lVert T_n\rVert)\lVert x\rVert$ 给出有界性，再证 $T_n\to T$ 一致。

**（$\Rightarrow$）** 设 $\mathcal B(E,F)$ 完备。若 $E=\{0\}$ 则 $\mathcal B(E,F)=\{0\}$ 完备而 $F$ 未必完备 —— 故设 $E\ne\{0\}$。取 $x_0\in E$、$\lVert x_0\rVert=1$。由推论 5.1.4 取 $f_0\in E^*$ 使 $\lVert f_0\rVert=f_0(x_0)=1$。

设 $(y_n)$ 是 $F$ 中的 Cauchy 列，定义

$$
T_n(x)=f_0(x)\,y_n\in F,\qquad x\in E .
$$

则 $T_n$ 线性且 $\lVert T_nx\rVert=\lvert f_0(x)\rvert\lVert y_n\rVert\le\lVert y_n\rVert\lVert x\rVert$，故 $T_n\in\mathcal B(E,F)$。又

$$
\lVert T_n-T_m\rVert=\sup_{\lVert x\rVert=1}\lvert f_0(x)\rvert\,\lVert y_n-y_m\rVert=\lVert y_n-y_m\rVert ,
$$

这里等号用了两件事：$\sup_{\lVert x\rVert=1}\lvert f_0(x)\rvert=\lVert f_0\rVert=1$，以及该上确界**被 $x_0$ 取到**（$\lvert f_0(x_0)\rvert=1$），所以 $\sup$ 可以与常数 $\lVert y_n-y_m\rVert$ 交换。故 $(T_n)$ 是 $\mathcal B(E,F)$ 中的 Cauchy 列，收敛到某 $T_0\in\mathcal B(E,F)$。于是

$$
y_n=T_n(x_0)\longrightarrow T_0(x_0)\in F ,
$$

故 $(y_n)$ 收敛，$F$ 完备。$\square$

> **要点（HB 在这里扮演什么角色）** 整个证明只需要一样东西：一个**范数为 1 且在某点取到 1** 的泛函 $f_0$，用来把 $F$ 中的向量「拉」成 $E$ 上的算子。没有 HB，$E^*$ 可能是 $\{0\}$（例如 $E$ 是某些不可分空间在弱拓扑下的情形，或 $E=\{0\}$），整个论证就塌了。这也是为什么教材在「$\Rightarrow$」方向一开头就调用推论 5.1.4。
>
> 注意 $E=\{0\}$ 是**真例外**：$\mathcal B(\{0\},F)=\{0\}$ 永远完备，不论 $F$。所以陈述要读成「$E\ne\{0\}$ 时」。教材没提这个退化情形。

### 5.1.8 $E^*$ 可分蕴含 $E$ 可分

**命题 5.1.6** 设 $E$ 是赋范空间。若 $E^*$ 可分，则 $E$ 可分。

**证明。** 设 $(x_n^*)$ 是**对偶单位球面** $S_{E^*}=\{f:\lVert f\rVert=1\}$ 的可数范数稠密子集。对每个 $n$，由推论 5.1.4 的「可达性」取 $x_n\in E$、$\lVert x_n\rVert=1$，使

$$
\bigl\lvert x_n^*(x_n)\bigr\rvert\ge\tfrac34 .
$$

（可行性：$\lVert x_n^*\rVert=1$ 意味着 $\sup_{\lVert x\rVert=1}\lvert x_n^*(x)\rvert=1$，故可取到 $>1/2$ 的值；写 $3/4$ 只是留余量。）

设 $Z=\overline{\operatorname{span}}\{x_n:n\in\mathbb N\}$ 是 $\{x_n\}$ 的**闭**线性张成。

**断言 $Z=E$。** 反设 $Z\ne E$。由定理 5.1.3 取 $x_0^*\in E^*$ 使 $\lVert x_0^*\rVert=1$、$x_0^*|_Z=0$。特别地 $x_0^*(x_n)=0$ 对一切 $n$。于是对每个 $n$，

$$
\tfrac34\le\bigl\lvert x_n^*(x_n)\bigr\rvert=\bigl\lvert x_n^*(x_n)-x_0^*(x_n)\bigr\rvert\le\lVert x_n^*-x_0^*\rVert\,\lVert x_n\rVert=\lVert x_n^*-x_0^*\rVert .
$$

即 $x_0^*$ 与**所有** $x_n^*$ 的距离 $\ge3/4$，那么以 $x_0^*$ 为心、半径 $3/8$ 的球不含任何 $x_n^*$ —— 这与 $\{x_n^*\}$ 在 $S_{E^*}$ 中稠密矛盾（$x_0^*\in S_{E^*}$）。

故 $Z=E$。最后，$\{x_n\}$ 的有理系数有限线性组合构成 $Z=E$ 的可数稠密子集，故 $E$ 可分。$\square$

> **要点（$3/4$ 这个数从哪来）** 它只需要满足两件事：$>1/2$（保证距离严格大于 $0$，从而能选出分离的球）与 $<1$（保证可行）。真正的逻辑是「存在 $\varepsilon>0$ 使 $\lVert x_n^*-x_0^*\rVert\ge\varepsilon$」，$3/4$ 只是一个方便的显式常数。
>
> **反过来不成立**：$E$ 可分不蕴含 $E^*$ 可分。标准反例是 $E=\ell^1$（可分），$E^*=\ell^\infty$（不可分）。这个「单向性」正是练习 2 的做法 —— 用它来证明 $(\ell^\infty)^*\ne\ell^1$。

### 5.1.9 二次对偶与自反性

**定义 5.1.7** 赋范空间 $E$ 的**二次对偶** $E^{**}$ 定义为 Banach 空间 $E^*$ 的 Banach 对偶，即 $E^{**}=(E^*)^*$。

对 $x\in E$，定义 $\hat x:E^*\to\mathbb K$ 为

$$
\hat x(f)=f(x),\qquad f\in E^* .
$$

$\hat x$ 线性且 $\lvert\hat x(f)\rvert\le\lVert f\rVert\lVert x\rVert$，故 $\hat x\in E^{**}$、$\lVert\hat x\rVert\le\lVert x\rVert$；由推论 5.1.4 存在 $\lVert f\rVert=1$ 使 $f(x)=\lVert x\rVert$，故 $\lVert\hat x\rVert=\lVert x\rVert$。于是

$$
J_E:E\longrightarrow E^{**},\qquad J_E(x)=\hat x
$$

是**等距线性嵌入**，称为**典范嵌入**。

**推论 5.1.8** 每个赋范空间 $E$ 可通过典范嵌入等距地嵌入其二次对偶 $E^{**}$ 中。

**证明。** 上面已证 $\lVert\hat x\rVert=\lVert x\rVert$（$x\ne0$ 时用推论 5.1.4；$x=0$ 时显然）。等距线性映射必是单射。$\square$

> **要点（这里教材多假设了完备性）** 教材原文写「Since $E$ is complete, its image in $E^{**}$ is norm closed」，但**推论 5.1.8 的陈述里没有「$E$ 完备」这个假设**，而且这个结论对不完备的 $E$ 是**假的**：$J_E$ 是等距映射，故 $J_E(E)$ 完备 $\iff$ $E$ 完备。取 $E=c_{00}$，则 $E^*=\ell^1$、$E^{**}=\ell^\infty$，而 $J(c_{00})\subseteq c_0\subsetneq\ell^\infty$，且 $\overline{J(c_{00})}=c_0\ne\ell^\infty$ —— 既不闭也不稠密。
>
> 正确的说法有两条：**(i)** 任意赋范空间 $E$ 等距同构于 $E^{**}$ 的一个子空间（不必闭）；**(ii)** $J_E(E)$ 在 $E^{**}$ 中闭 $\iff$ $E$ 完备。教材的「norm closed」应当只对 Banach 空间陈述。详见订正 4。

**定义 5.1.9** Banach 空间 $E$ 称为**自反的**，若典范嵌入 $J$ 是满射，即 $J(E)=E^{**}$。

**注 5.1.10** 有限维空间、$\ell^p$ 与 $L^p[a,b]$（$1<p<\infty$）、Hilbert 空间都是自反的；$c_0$ 与 $c$ 不是。理由：$c_0$ 与 $c$ 都**可分**，而

$$
c_0^{**}=(c_0^*)^*=(\ell^1)^*=\ell^\infty,\qquad c^{**}=(c^*)^*=(\ell^1)^*=\ell^\infty
$$

都**不可分**。若它们自反，则 $c_0\cong c_0^{**}=\ell^\infty$ 应同构于不可分空间，与可分性矛盾。

> **补充（自反性为什么重要）** 自反 $\iff$ 单位球在弱拓扑 $\sigma(E,E^*)$ 下**弱紧**（Kakutani 定理，本书不讲）。一旦有弱紧性，「有界列有弱收敛子列」就成立，变分问题（求范数最小元、求极值点）才有解。14 篇里 $(\ell^1)^*=\ell^\infty$、$\ell^1$ 不自反，正是「$\ell^1$ 的有界列不必有弱收敛子列」的对偶表述。

### 5.1.10 弱拓扑是 Hausdorff 的

**推论 5.1.11** 任意赋范空间 $E$ 的弱拓扑 $\sigma(E,E^*)$ 是 Hausdorff 的。

**证明。** 设 $x\ne y$。令 $z=x-y\ne0$。由推论 5.1.4 取 $f\in E^*$ 使 $f(z)=\lVert z\rVert>0$、$\lVert f\rVert=1$。则

$$
U_1=\{u:\lvert f(u)-f(x)\rvert<\lVert z\rVert/3\},\qquad U_2=\{u:\lvert f(u)-f(y)\rvert<\lVert z\rVert/3\}
$$

是弱开集（弱拓扑由 $f$ 这类「单点求值」生成），分别含 $x,y$，且不交：若 $u\in U_1\cap U_2$，则

$$
\lVert z\rVert=\lvert f(x)-f(y)\rvert\le\lvert f(x)-f(u)\rvert+\lvert f(u)-f(y)\rvert<\tfrac23\lVert z\rVert ,
$$

矛盾。$\square$

> **要点（补上了 13 篇的缺口）** 13 篇末尾说过「$\sigma(E,E^*)$ 是 Hausdorff 的，但证明要用 HB」。现在补上了。注意这个论证**只用了推论 5.1.4**（一个能把非零向量送到其范数的泛函），不需要分离定理的一般形式 —— 那是 19 篇的内容。同理可证 $\sigma(E^*,E)$（弱-\* 拓扑）也是 Hausdorff 的，只是把 $E$ 与 $E^*$ 的角色对调、用 $\lVert f\rVert=\sup_{\lVert x\rVert\le1}\lvert f(x)\rvert$ 的**定义**即可（那里不需要 HB，因为 $\sup$ 按定义就是范数）。

> 本节练习题及解答已汇总至 [[23-习题汇总与解析（第4–5章：连续线性算子与四大定理）]]。

## 订正

1. **定理 5.1.1 证明 Step 2 有两处笔误。** 教材写「$f_0(y)=f_0(x+\alpha y)=f(x)+\alpha r_0$」，右端的 $\alpha y$ 应为 $\alpha x_0$（$y$ 已经是 $M_0$ 中的点，不能再用它作「$x_0$ 的系数」）；下一行「$-\lVert x+\alpha x_0\,1\rVert\le\cdots$」中的 `1` 是多打的字符。
2. **定理 5.1.1 证明 Step 2 的化归跳步严重。** 教材从 (5.1.1) 出发，先写出一组 $\alpha>0$ / $\alpha<0$ 的分段不等式，然后说「Since $M$ is a subspace, it can be further simplified into (5.3)」—— 但中间用到了「$\alpha>0$ 时 $x\mapsto x/\alpha$ 是 $M$ 的双射」这个事实，教材只用「$M$ is a subspace」一句带过；而 $\alpha<0$ 的情形还要额外除以负数变号、再用 $u\mapsto-u$ 翻一次符号，教材的分段式把这两步混在一行里（顺序也写反了：$\ge r_0\ge$ 而不是 $\le r_0\le$）。正文 5.1.3 把两种情形逐字重算了一遍。
3. **定理 5.1.3 证明里 $\lVert f_0\rVert=1$ 的论证依赖 $d>0$。** 教材从 $d\le\lVert f_0\rVert d$ 直接得 $\lVert f_0\rVert\ge1$，需要 $d>0$ 才能约掉；$d>0$ 来自「$M$ 闭 + $x_0\notin M$」，但教材把它放在陈述里、证明里没点明这一步用了它。正文补了一句。
4. **推论 5.1.8 的陈述与证明不一致（实质错误）。** 陈述说「每个赋范空间 $E$ 可等距嵌入 $E^{**}$ 的**范数闭**子空间」，证明末尾却写「Since $E$ is complete, its image is norm closed」—— 陈述里没有「$E$ 完备」这个假设，而结论对不完备的 $E$ 是假的：$J_E$ 等距，故 $J_E(E)$ 完备 $\iff$ $E$ 完备；取 $E=c_{00}$，$E^{**}=\ell^\infty$，$J(c_{00})\subseteq c_0\subsetneq\ell^\infty$ 且 $\overline{J(c_{00})}=c_0$，既不闭也不稠密。正确说法见正文 5.1.9 的要点框。
5. **命题 5.1.6 的「不稠密」缺一句定量说明。** 教材从 $\lVert x_n^*-x_0^*\rVert\ge3/4$ 直接说「$x_n^*$ 不稠密」，应点明：以 $x_0^*$ 为心、$3/8$ 为半径的球与整个序列 $\{x_n^*\}$ 不交，而 $x_0^*\in S_{E^*}$，故 $\{x_n^*\}$ 不可能在 $S_{E^*}$ 中稠密。另外 $3/4$ 的选取也需要一句「可行性来自 $\lVert x_n^*\rVert=1$ 的定义」。
6. **定理 5.1.5 的「$\Rightarrow$」漏了 $E=\{0\}$ 的退化情形。** 若 $E=\{0\}$，则 $\mathcal B(E,F)=\{0\}$ 永远完备，而 $F$ 可以不完备（例如 $F=c_{00}$）。此时陈述「$\mathcal B(E,F)$ 完备 $\Rightarrow$ $F$ 完备」是**假的**。教材的证明第二步一开始就「Fix any $0\ne x_0\in E$」, 事实上已经默认了 $E\ne\{0\}$，但陈述里没写。正确陈述：$E\ne\{0\}$ 时 $\mathcal B(E,F)$ 完备 $\iff$ $F$ 完备；$E=\{0\}$ 时 $\mathcal B(E,F)$ 恒完备。
7. **定理 5.1.5 的 $\lVert T_n-T_m\rVert=\lVert y_n-y_m\rVert$ 需要解释。** 教材直接写等号。实际上 $\sup_{\lVert x\rVert=1}\lvert f_0(x)\rvert\lVert y_n-y_m\rVert=(\sup_{\lVert x\rVert=1}\lvert f_0(x)\rvert)\lVert y_n-y_m\rVert$，这需要「$\sup$ 与正常数可交换」，并且 $\sup_{\lVert x\rVert=1}\lvert f_0(x)\rvert=1$ —— 后者来自 $f_0(x_0)=1$、$\lVert x_0\rVert=1$ 的**取到性**。若只有 $\lVert f_0\rVert=1$ 而没有取到性，等号要改成 $\le$，$T_n$ 仍是 Cauchy 列，结论不变，但教材的等号就只是 $\le$ 了。
8. **推论 5.1.2 的「$\lVert y\rVert=1$」需要一句理由。** 教材在 (5.6) 之后写「with $\lVert y\rVert=1$. Observe that …」，但 $\lVert y\rVert=1$ 并非显然：$\chi_{[a,t_i]}-\chi_{[a,t_{i-1}]}$ 两两支撑不交、取值为 $0$ 或 $1$，故 $\lvert y(t)\rvert\le1$ 且在某点取到 $1$（若 $n\ge1$ 且分割非平凡）。正文补了这句。
9. **注 5.1.10 的措辞易混。** 原文「Note that $c_0,c$ are separable and their second dual spaces are not separable. All of them are not reflexive.」中「All of them」指代不明（$c_0,c$ 还是「所有列出的空间」？）。按上下文应指 $c_0,c$；而 $\ell^p$、$L^p$、Hilbert 空间都是自反的。正文改写成了明确的句子。

## 下一步

HB 延拓定理只是「把 $M$ 上的泛函搬到 $E$ 上」。下一节（5.2）要做的是把它**从赋范空间搬到拓扑向量空间**：那里没有范数，只有「零邻域的凸性」，控制 $f$ 的不再是 $\lVert\cdot\rVert$ 而是 **Minkowski 泛函**。这条推广的副产品是定理 5.2.7 —— 「$X$ 上有非零连续泛函 $\iff$ $X$ 有真开凸集」，它说明**一个 TVS 上泛函太少，等价于它的凸开集太少**。有了这个，5.3 的分离定理才有可能。

---

系列：[[01-预备·Zorn引理与向量空间]] · [[02-度量空间与拓扑空间]] · [[03-拓扑向量空间]] · [[04-赋范空间]] · [[05-Banach空间]] · [[06-可分Banach空间]] · [[07-Banach空间·完备化与紧性]] · [[08-Hilbert空间·基本性质]] · [[09-Hilbert空间·最佳逼近]] · [[10-Hilbert空间·正交分解]] · [[11-Hilbert空间·正交基]] · [[12-连续线性算子·有界性与算子范数]] · [[13-连续线性算子·连续线性泛函与弱拓扑]] · [[14-连续线性算子·对偶空间的例子]] · [[15-连续线性算子·伴随算子]] · [[16-连续线性算子·投影算子]] · [[18-大定理·半范数与Minkowski泛函]] · [[19-大定理·分离定理]] · [[20-大定理·一致有界原理]] · [[21-大定理·开映射与闭图像定理]]
