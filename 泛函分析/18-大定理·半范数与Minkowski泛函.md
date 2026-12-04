# 18 大定理 · 半范数与 Minkowski 泛函

> 系列：[[01-预备·Zorn引理与向量空间]] · [[02-度量空间与拓扑空间]] · [[03-拓扑向量空间]] · [[04-赋范空间]] · [[05-Banach空间]] · [[06-可分Banach空间]] · [[07-Banach空间·完备化与紧性]] · [[08-Hilbert空间·基本性质]] · [[09-Hilbert空间·最佳逼近]] · [[10-Hilbert空间·正交分解]] · [[11-Hilbert空间·正交基]] · [[12-连续线性算子·有界性与算子范数]] · [[13-连续线性算子·连续线性泛函与弱拓扑]] · [[14-连续线性算子·对偶空间的例子]] · [[15-连续线性算子·伴随算子]] · [[16-连续线性算子·投影算子]] · [[17-大定理·Hahn-Banach延拓定理]] · [[19-大定理·分离定理]] · [[20-大定理·一致有界原理]] · [[21-大定理·开映射与闭图像定理]]
>
> 17 篇的 HB 定理里，「控制 $f$ 的东西」是范数 $\lVert\cdot\rVert$。可拓扑向量空间一般**没有范数**，只有一个拓扑。于是问题变成：
>
> **在一个光秃秃的 TVS 上，能不能造出非零连续线性泛函？**
>
> 答案出人意料地干净 —— **能，当且仅当这个空间里有「足够多」的凸开集**（定理 5.2.7）。这条等价把「分析问题」（有没有连续泛函）翻译成了「几何问题」（有没有真开凸集），而翻译的词典就是 **Minkowski 泛函** $\rho_V$：把一个凸集 $V$ 变成一个「准范数」，使 $V$ 恰好是它的单位球。
>
> 本节的逻辑链很短，但每一步都要小心：
>
> 1. **从 $f$ 造凸开集**（引理 5.2.1）：$f\ne0$ 连续 $\Rightarrow$ $\{\lvert f\rvert<1\}$ 开凸。这是必要性方向。
> 2. **三种集合**（5.2.2）：平衡、绝对凸、吸收。绝对凸 $=$ 凸 $+$ 平衡（练习 10）；吸收是「$\rho_V$ 有定义」的前提。
> 3. **$\rho_V$ 的三条性质**（引理 5.2.3）：$V$ 凸 $\Rightarrow$ $\rho_V$ 次线性；$V$ 绝对凸 $\Rightarrow$ $\rho_V$ 半范数；$V$ 绝对凸零邻域 $\Rightarrow$ $\rho_V$ 连续。
> 4. **两个包含**（引理 5.2.4）：$\{\rho_V<1\}\subseteq V\subseteq\{\rho_V\le1\}$。**两个包含都可能严格**（练习 8）—— 这一点是本节最容易想错的地方。
> 5. **精确描述**（引理 5.2.5）：$V$ 是**开**绝对凸零邻域时 $V=\{\rho_V<1\}$。教材这里**写错了**：它断言 $V=\{\rho_V\le1\}$，但 $V=(-1,1)\subseteq\mathbb R$ 就是反例（见订正 3）。
> 6. **半范数版 HB**（定理 5.2.6）：$\lvert f\rvert\le p$ 于 $M$ $\Rightarrow$ 存在 $g$ 延拓且 $\lvert g\rvert\le p$ 于 $X$。证法是把 $p$ 的零空间商掉，化归到赋范空间，再用 17 篇的定理 5.1.1。
> 7. **存在性定理**（定理 5.2.7）：非零连续泛函 $\iff$ 真开凸集。

## 5.2 拓扑向量空间上的连续线性泛函

### 5.2.1 必要性：连续泛函给出凸开集

**引理 5.2.1** 设 $f$ 是 TVS $X$ 上的非零连续线性泛函。则

$$
U_f:=\{x\in X:\lvert f(x)\rvert<1\}
$$

是 $X$ 中的开凸集，且 $U_f\ne X$。

**证明。** **开。** $f$ 连续、$z\mapsto\lvert z\rvert$ 连续，故 $\lvert f\rvert$ 连续；$U_f=\lvert f\rvert^{-1}\bigl((-\infty,1)\bigr)$ 是开集 $(-\infty,1)$ 的原像。

**凸。** 设 $x,y\in U_f$、$\lambda\in[0,1]$，则

$$
\lvert f(\lambda x+(1-\lambda)y)\rvert=\lvert\lambda f(x)+(1-\lambda)f(y)\rvert\le\lambda\lvert f(x)\rvert+(1-\lambda)\lvert f(y)\rvert<\lambda+(1-\lambda)=1 .
$$

**真。** $f\ne0$ 故存在 $x_1$ 使 $f(x_1)\ne0$；取 $t=2/\lvert f(x_1)\rvert$，则 $\lvert f(tx_1)\rvert=2\notin U_f$，故 $U_f\ne X$。$\square$

> **要点（教材写「Trivial」，三句都要说）** 「开」用连续性定义；「凸」用绝对值三角不等式；「真」用 $f\ne0$。都不难，但漏掉任何一件，定理 5.2.7 就接不上 —— 那里要的是**真**开凸集，$X$ 本身虽是开凸的却没用。

### 5.2.2 三种集合：平衡、绝对凸、吸收

**定义（平衡）** 向量空间 $X$ 的子集 $V$ 称为**平衡的**（balanced），若对任意 $x\in V$ 与标量 $\lambda$（$\lvert\lambda\rvert\le1$）都有 $\lambda x\in V$；等价地 $\lambda V\subseteq V$ 对一切 $\lvert\lambda\rvert\le1$。

**定义（绝对凸）** $V$ 称为**绝对凸的**（absolutely convex），若对任意 $x,y\in V$ 与标量 $\alpha,\beta$ 满足 $\lvert\alpha\rvert+\lvert\beta\rvert\le1$，都有 $\alpha x+\beta y\in V$。

**命题（绝对凸 $=$ 凸 $+$ 平衡）** $V$ 绝对凸 $\iff$ $V$ 既凸又平衡。

**证明。** **（$\Rightarrow$）** 取 $\alpha=\lambda$、$\beta=1-\lambda$（$\lambda\in[0,1]$，此时 $\lvert\lambda\rvert+\lvert1-\lambda\rvert=1$）得凸性；取 $\beta=0$、$\lvert\alpha\rvert\le1$ 得平衡性。

**（$\Leftarrow$）** 设 $V$ 凸且平衡，$x,y\in V$，$s:=\lvert\alpha\rvert+\lvert\beta\rvert\le1$。若 $s=0$ 则 $\alpha=\beta=0$，$\alpha x+\beta y=0=\lambda x\in V$（$\lambda=0$，平衡）。设 $s>0$，写 $\alpha=\lvert\alpha\rvert\omega_1$、$\beta=\lvert\beta\rvert\omega_2$（$\lvert\omega_i\rvert=1$）。由平衡性 $\omega_1x\in V$、$\omega_2y\in V$，而

$$
\frac{\alpha}{s}x+\frac{\beta}{s}y=\frac{\lvert\alpha\rvert}{s}(\omega_1x)+\frac{\lvert\beta\rvert}{s}(\omega_2y)
$$

的系数非负、和为 $1$，由凸性属于 $V$。最后

$$
\alpha x+\beta y=s\Bigl(\frac{\alpha}{s}x+\frac{\beta}{s}y\Bigr)\in V
$$

（平衡性，$s\le1$）。$\square$

> **要点（教材说「It is clear」的地方有个小坑）** 实情形下「绝对凸 $\Leftrightarrow$ 凸 $+$ 平衡」是显然的（$\alpha,\beta$ 可取负号，用对称性抹平）。**复情形必须先提相位** $\alpha=\lvert\alpha\rvert\omega_1$，让系数变成**非负实数**，才能谈凸组合 —— 否则 $\alpha/s$ 是复数，「权重」无从谈起。这是「实情形对、复情形错」的第七处（14/15/17 篇已记六类）。

**定义 5.2.2(a)（吸收与 Minkowski 泛函）** $V\subseteq X$ 称为**吸收的**（absorbing），若对每个 $x\in X$ 存在 $\lambda_0>0$，使得

$$
x\in\lambda V\qquad\text{对一切标量 }\lambda\text{ 满足 }\lvert\lambda\rvert>\lambda_0 .
$$

此时定义 $V$ 的 **Minkowski 泛函**（也叫 **gauge**）：

$$
\rho_V(x)=\inf\{\lambda>0:x\in\lambda V\},\qquad x\in X .
$$

> **要点（这个定义比常见版本强）** 许多教材把「吸收」定义为「对每个 $x$ 存在**某个** $\lambda>0$ 使 $x\in\lambda V$」。教材这里的版本要求「$\lvert\lambda\rvert$ **充分大时一律**成立」，更强。
>
> 对**凸**吸收集两者等价：若 $x\in\lambda_1V$，则对 $\lambda>\lambda_1$，写 $x=\lambda\bigl(\frac{\lambda_1}{\lambda}v\bigr)+(1-\frac{\lambda_1}{\lambda})\cdot 0$（$0\in V$，$V$ 凸），得 $x\in\lambda V$。
>
> 对**非凸**集两者可以不同 —— 练习 4 的集合就是例子：按强定义不吸收，按弱定义吸收。这个差别在本节没有实际影响（本节只用凸集），但读练习 4 时必须要知道。

**定义 5.2.2(b)（次线性与半范数）** 实函数 $\rho:X\to\mathbb R$ 称为

(i) **次线性的**（sublinear），若 $\rho$ **次可加**（$\rho(x+y)\le\rho(x)+\rho(y)$）且**正齐**（$\rho(\lambda x)=\lambda\rho(x)$ 对 $\lambda\ge0$）；

(ii) **半范数**（seminorm），若 $\rho$ 次可加且 $\rho(\lambda x)=\lvert\lambda\rvert\rho(x)$ 对一切标量 $\lambda$。

半范数总取非负值（$\rho(x)+\rho(-x)\ge\rho(0)=0$ 且 $\rho(-x)=\rho(x)$），$\rho$ 是范数当且仅当 $\rho(x)=0\Rightarrow x=0$。

### 5.2.3 Minkowski 泛函的三条性质

**引理 5.2.3** 设 $V$ 是 TVS $X$ 中的吸收集，$\rho_V$ 为其 gauge。

(a) 若 $V$ 凸，则 $\rho_V$ 次线性。
(b) 若 $V$ 绝对凸，则 $\rho_V$ 是半范数。
(c) 若 $V$ 是**绝对凸零邻域**，则 $\rho_V$ 是**连续**半范数。

**证明。** **(a) 正齐。** 因 $0\in V$（练习 2），对任意 $\lambda>0$ 有 $0\in\lambda V$，故 $\rho_V(0)=0$，于是 $\rho_V(0x)=0=0\rho_V(x)$。设 $\lambda>0$：

$$
\rho_V(\lambda x)=\inf\{\alpha>0:\lambda x\in\alpha V\}=\inf\Bigl\{\alpha>0:x\in\frac{\alpha}{\lambda}V\Bigr\}=\lambda\inf\Bigl\{\frac{\alpha}{\lambda}>0:x\in\frac{\alpha}{\lambda}V\Bigr\}=\lambda\rho_V(x).
$$

**(a) 次可加。** 设 $x,y\in X$、$\varepsilon>0$。由下确界的定义存在 $\mu,\nu>0$ 使

$$
x\in\mu V,\qquad y\in\nu V,\qquad \mu<\rho_V(x)+\frac{\varepsilon}{2},\qquad \nu<\rho_V(y)+\frac{\varepsilon}{2} .
$$

由 $V$ 凸，$\frac{\mu}{\mu+\nu}V+\frac{\nu}{\mu+\nu}V\subseteq V$，故

$$
x+y\in\mu V+\nu V=(\mu+\nu)\Bigl(\frac{\mu}{\mu+\nu}V+\frac{\nu}{\mu+\nu}V\Bigr)\subseteq(\mu+\nu)V ,
$$

于是 $\rho_V(x+y)\le\mu+\nu<\rho_V(x)+\rho_V(y)+\varepsilon$。$\varepsilon$ 任意，得次可加。

**(b)** 由 (a) 已得 $\rho_V$ 次线性。还需绝对齐性。先注意 $V$ 平衡蕴含

$$
\alpha V=\lvert\alpha\rvert V\qquad\text{对一切标量 }\alpha .
$$

（$v\in V\Rightarrow\alpha v=\lvert\alpha\rvert\cdot\frac{\alpha}{\lvert\alpha\rvert}v\in\lvert\alpha\rvert V$，因 $\frac{\alpha}{\lvert\alpha\rvert}v\in V$；反向同理。）于是对 $\lambda\ne0$，

$$
\rho_V(\lambda x)=\inf\{\alpha>0:\lambda x\in\alpha V\}=\inf\{\alpha>0:x\in\tfrac{\alpha}{\lambda}V\} .
$$

用 $\frac{\alpha}{\lambda}V=\bigl\lvert\frac{\alpha}{\lambda}\bigr\rvert V$ 并令 $\beta=\alpha/\lvert\lambda\rvert$：

$$
\rho_V(\lambda x)=\inf\{\lvert\lambda\rvert\beta>0:x\in\beta V\}=\lvert\lambda\rvert\rho_V(x) .
$$

**(c)** 设在 $0$ 处连续。对任意 $n\in\mathbb N$，$W_n:=\frac1nV$ 仍是零邻域（$V\mapsto\frac1nV$ 是同胚）。若网 $x_\alpha\to x$，则对每个 $n$ 存在指标使 $\alpha$ 之后 $x_\alpha-x\in W_n$，故

$$
\rho_V(x_\alpha-x)=\inf\{\beta>0:x_\alpha-x\in\beta V\}\le\frac1n .
$$

于是 $\rho_V(x_\alpha-x)\to0$。再由 (b) 的半范数性质（$\lvert\rho_V(u)-\rho_V(v)\rvert\le\rho_V(u-v)$）得 $\rho_V(x_\alpha)\to\rho_V(x)$，故 $\rho_V$ 连续。$\square$

> **要点（(c) 的关键是「$\frac1nV$ 仍是零邻域」）** 若 $V$ 只是吸收而非邻域（练习 7 的 $A$），$\frac1nV$ 就不是邻域，整个论证失效。这也解释了为什么练习 7 里 $\rho_A$ 虽然「有限」却不能用来刻画 $A$。

### 5.2.4 两个包含（引理 5.2.4）

**引理 5.2.4** 设 $X$ 是 $\mathbb K$ 上的向量空间。

(a) 设 $V$ 是 $X$ 中的**吸收**绝对凸集，$\rho_V$ 为其 gauge。则

$$
\{x\in X:\rho_V(x)<1\}\ \subseteq\ V\ \subseteq\ \{x\in X:\rho_V(x)\le1\} .\tag{5.2.1}
$$

(b) 设 $\rho$ 是 $X$ 上的半范数，$V_1=\{x:\rho(x)<1\}$、$V_2=\{x:\rho(x)\le1\}$。则 $V_1,V_2$ 都是绝对凸吸收集，且

$$
\rho=\rho_{V_1}=\rho_{V_2} .
$$

**证明。** **(a) 右包含。** 若 $x\in V$，则 $1$ 属于集合 $\{\lambda>0:x\in\lambda V\}$，故 $\rho_V(x)\le1$。

**(a) 左包含。** 设 $\rho_V(x)<1$。由下确界的定义，对 $\lambda\in(\rho_V(x),1)$ 存在 $\mu\in(\rho_V(x),\lambda]$ 使 $x\in\mu V$；写 $x=\mu v$（$v\in V$）。则

$$
x=\mu v+(1-\mu)\cdot 0 ,
$$

其中 $0\in V$（绝对凸集含 $0$：在定义中取 $\alpha=\beta=0$）。由 $V$ 凸与 $\mu\in[0,1]$，得 $x\in V$。

**(b) 绝对凸。** 设 $x,y\in V_2$、$\lvert\alpha\rvert+\lvert\beta\rvert\le1$。则

$$
\rho(\alpha x+\beta y)\le\lvert\alpha\rvert\rho(x)+\lvert\beta\rvert\rho(y)\le\lvert\alpha\rvert+\lvert\beta\rvert\le1 ,
$$

故 $\alpha x+\beta y\in V_2$。若 $x,y\in V_1$：当 $\lvert\alpha\rvert+\lvert\beta\rvert<1$ 时末项 $<1$；当 $\lvert\alpha\rvert+\lvert\beta\rvert=1$ 时，若 $\alpha\ne0$ 则 $\lvert\alpha\rvert\rho(x)<\lvert\alpha\rvert$，和 $<\lvert\alpha\rvert+\lvert\beta\rvert=1$；若 $\alpha=0$ 则 $\lvert\beta\rvert=1$ 且 $\rho(\beta y)=\rho(y)<1$。两种情形都得 $<1$，故 $V_1$ 绝对凸。

**(b) 吸收。** 给定 $x$，$\rho(x)<\infty$。取 $\lambda>\rho(x)$，则 $\rho(x/\lambda)=\rho(x)/\lambda<1$，即 $x/\lambda\in V_1\subseteq V_2$，故 $x\in\lambda V_1$。更强地：对一切 $\lambda>\rho(x)$ 都成立，故是强吸收。

**(b) $\rho=\rho_{V_1}$。** 把 (a) 用于 $V_1$（吸收绝对凸）：

$$
\{\rho_{V_1}<1\}\subseteq V_1\subseteq\{\rho_{V_1}\le1\} .
$$

而 $\{\rho<1\}=V_1$。于是 $\rho$ 与 $\rho_{V_1}$ 这两个半范数都被 $V_1$ 夹住：$\{\rho<1\}\subseteq V_1\subseteq\{\rho\le1\}$ 与 $\{\rho_{V_1}<1\}\subseteq V_1\subseteq\{\rho_{V_1}\le1\}$。由练习 8 的唯一性得 $\rho=\rho_{V_1}$。同法（用 $V_2$）得 $\rho=\rho_{V_2}$。$\square$

> **要点（两个包含都可以严格）** 这是本节最反直觉的一点。
>
> **左包含严格**：$X=\mathbb R$、$V=(-1,1)\cup\{2\}$。$V$ 吸收（$2$ 那一支不破坏「大 $\lambda$ 覆盖」：$\lambda V$ 含 $(-\lambda,\lambda)$ 与 $2\lambda$，对 $\lvert x\rvert<\lambda$ 都有 $x\in\lambda V$，但 $x=2$ 需 $\lambda>2$ 或用 $2\lambda$ 支取 $\lambda=1$）。$\rho_V(2)=1$ 而 $2\notin\{\rho_V<1\}$，故 $\{\rho_V<1\}\supseteq(-1,1)$ 但 $2$ 不在其中，左包含严格。$V$ 甚至不凸，但 (5.2.1) 的左包含只用到「$V$ 吸收 + 含 $0$ + 凸」，这里 $V$ 不凸，所以严格是意料之中的 —— 更干净的凸例子见下。
>
> **右包含严格**：$X=\mathbb R$、$V=(-1,1)$（凸、平衡、吸收）。$\rho_V(x)=\lvert x\rvert$，故 $\{\rho_V\le1\}=[-1,1]\supsetneq V$。这个是凸的，说明即使凸性成立，右包含也可能严格。
>
> 两个例子说明：**「$V$ 恰是 $\rho_V$ 的单位球」这句话，只在「$V$ 既开又闭」这种非平凡情形才成立** —— 而 $\mathbb R$ 里只有 $\varnothing$ 与 $\mathbb R$。所以对任何非平凡集，两个等号至少有一个不成立。

### 5.2.5 开绝对凸零邻域的精确描述（含订正）

**引理 5.2.5** 设 $V$ 是 TVS $X$ 中的开绝对凸零邻域，$\rho_V$ 为其 gauge（由引理 5.2.3(c) 是连续半范数）。则

$$
V=\{x\in X:\rho_V(x)<1\},\qquad \overline{V}=\{x\in X:\rho_V(x)\le1\} .
$$

**证明。** **第一步：$\{\rho_V<1\}\subseteq V=\operatorname{int}V$。** 由 (5.2.1) 得 $\{\rho_V<1\}\subseteq V$；因 $\rho_V$ 连续，$\{\rho_V<1\}$ 是开集，故 $\{\rho_V<1\}\subseteq\operatorname{int}V$。又 $V$ 开，$\operatorname{int}V=V$。

**第二步：$\operatorname{int}V\subseteq\{\rho_V<1\}$。** 设 $x\in\operatorname{int}V$。则存在零邻域 $W$ 使 $x+W\subseteq V$。若 $x\ne0$，由 $W$ 是零邻域与数乘连续，存在 $\varepsilon>0$ 使 $\varepsilon x\in W$（取 $t\mapsto tx$ 在 $t=0$ 连续）。于是

$$
(1+\varepsilon)x=x+\varepsilon x\in x+W\subseteq V ,
$$

故 $\rho_V((1+\varepsilon)x)\le1$，即 $(1+\varepsilon)\rho_V(x)\le1$，得 $\rho_V(x)\le\frac1{1+\varepsilon}<1$。若 $x=0$，$\rho_V(0)=0<1$。

合并两步得 $V=\{\rho_V<1\}$。

**第三步：$\overline{V}=\{\rho_V\le1\}$。** 因 $\rho_V$ 连续，$\{\rho_V\le1\}$ 是闭集且含 $V$，故 $\overline{V}\subseteq\{\rho_V\le1\}$。反之设 $\rho_V(x)\le1$，取 $\varepsilon_n\downarrow0$，则

$$
\rho_V\Bigl(\frac{x}{1+\varepsilon_n}\Bigr)=\frac{\rho_V(x)}{1+\varepsilon_n}<1 ,
$$

故 $\frac{x}{1+\varepsilon_n}\in V$，而 $\frac{x}{1+\varepsilon_n}\to x$，故 $x\in\overline{V}$。$\square$

> **要点（教材的第二个断言是错的）** 教材写的是 $V=\{\rho_V\le1\}$，证明里说「if $\rho_V(x)=1$ then there is $\epsilon_n\downarrow0$ such that $x\in(1+\epsilon_n)V$. It follows $x/(1+\epsilon_n)\to x\in V$.」—— 最后一步把**极限点**放进了 $V$，这只有 $V$ **闭**时才成立，而 $V$ 的前提是**开**。
>
> 反例平凡到不能再平凡：$X=\mathbb R$、$V=(-1,1)$，$\rho_V(x)=\lvert x\rvert$，$\{\rho_V\le1\}=[-1,1]\ne V$。
>
> 正确结论是 $V=\{\rho_V<1\}$ 与 $\overline{V}=\{\rho_V\le1\}$ 这一对。两条合起来才自洽，见订正 3。

**推论（后面要用的形式）** 若 $V$ 是开绝对凸零邻域，则 $V=\{\rho_V<1\}$ 且 $\overline{V}=\{\rho_V\le1\}$。19 篇（分离定理）与 21 篇（开映射定理）都直接用这条。

### 5.2.6 半范数版 Hahn–Banach

**定理 5.2.6（Hahn–Banach 延拓定理，半范数版）** 设 $X$ 是向量空间，$p$ 是 $X$ 上的半范数。设 $M$ 是 $X$ 的子空间，$f$ 是 $M$ 上的线性泛函且

$$
\lvert f(x)\rvert\le p(x),\qquad\forall\,x\in M .
$$

则存在 $X$ 上的线性泛函 $g$ 使 $g|_M=f$ 且

$$
\lvert g(x)\rvert\le p(x),\qquad\forall\,x\in X .
$$

**证明。** **第一步：商掉 $p$ 的零空间。** 令 $N_0=p^{-1}(\{0\})$。它是子空间：$x,y\in N_0$ 时

$$
0\le p(x+y)\le p(x)+p(y)=0,\qquad p(\lambda x)=\lvert\lambda\rvert p(x)=0 .
$$

令 $N=X/N_0$，在其上定义 $\lVert x+N_0\rVert:=p(x)$。

**良定义且是范数。** 若 $x-x'\in N_0$（即 $x+N_0=x'+N_0$），则

$$
\lvert p(x)-p(x')\rvert\le p(x-x')=0\ \Longrightarrow\ p(x)=p(x') .
$$

正齐与三角不等式来自 $p$ 的对应性质；$\lVert x+N_0\rVert=0\iff p(x)=0\iff x\in N_0\iff x+N_0$ 是零元。

**第二步：$f$ 下降到商空间。** 定义 $\tilde f(x+N_0)=f(x)$（$x\in M$）。良定义：若 $x-x'\in N_0$（$x,x'\in M$），则 $\lvert f(x-x')\rvert\le p(x-x')=0$。$\tilde f$ 在 $M/N_0$ 上线性，且

$$
\lvert\tilde f(x+N_0)\rvert=\lvert f(x)\rvert\le p(x)=\lVert x+N_0\rVert ,
$$

即 $\lVert\tilde f\rVert\le1$。

**第三步：赋范空间的 HB。** $M/N_0$ 是 $N$ 的子空间。由 17 篇定理 5.1.1 存在 $\tilde g\in N^*$ 使 $\tilde g|_{M/N_0}=\tilde f$、$\lVert\tilde g\rVert=\lVert\tilde f\rVert\le1$，即

$$
\lvert\tilde g(x+N_0)\rvert\le\lVert x+N_0\rVert=p(x),\qquad\forall\,x\in X .
$$

**第四步：拉回。** 令 $g(x)=\tilde g(x+N_0)$。则 $g$ 线性，$g|_M=f$，且 $\lvert g(x)\rvert\le p(x)$ 对一切 $x\in X$。$\square$

> **要点（为什么要商）** 17 篇的 HB 只对**范数**成立，而半范数可能退化（$p(x)=0$ 而 $x\ne0$）。商掉 $p^{-1}(0)$ 就把它变成真范数，代价是定义域缩水 —— 缩掉的正好是 $p$ 与 $f$ 都不敏感的方向（$p(x)=0\Rightarrow\lvert f(x)\rvert\le0\Rightarrow f(x)=0$），信息没丢。
>
> 「商掉退化方向」这套手法在泛函分析里无处不在：对偶空间构造、算子的单射化、$L^p$ 的等价类，都是同一招。

### 5.2.7 存在性：非零连续泛函 $\iff$ 真开凸集

**定理 5.2.7** 设 $X$ 是 TVS。则 $X$ 上存在非零连续线性泛函 $\iff$ $X$ 中存在真开凸集（既非 $X$ 也非 $\varnothing$）。

**证明。** **（$\Rightarrow$）** 由引理 5.2.1，$U_f=\{\lvert f\rvert<1\}$ 是真开凸集。

**（$\Leftarrow$）** 设 $U$ 是真开凸集。取 $x_0\in U$，令 $U_0=-x_0+U$。则 $0\in U_0$ 且 $U_0$ 开凸，故是零邻域。由 3 篇的引理 1.5.17，$U_0$ 含一个开**绝对凸**零邻域 $V$。令 $\rho_V$ 为 $V$ 的 gauge —— 由引理 5.2.3(c)，它是连续半范数，且 $V=\{\rho_V<1\}$（引理 5.2.5）。

**取外点。** 若 $V=X$，则 $U_0=X$、$U=X$，与 $U$ 真矛盾。故 $X\setminus V\ne\varnothing$。取 $z_0\in X\setminus V$，则 $\rho_V(z_0)\ge1>0$。

**在一条线上定义 $f$。** 令 $M=\operatorname{span}\{z_0\}$，

$$
f(\lambda z_0)=\lambda\rho_V(z_0),\qquad\lambda\in\mathbb K .
$$

由 $\rho_V$ 的绝对齐性，

$$
\lvert f(\lambda z_0)\rvert=\lvert\lambda\rvert\rho_V(z_0)=\rho_V(\lambda z_0)\le\rho_V(\lambda z_0).
$$

（等式，故不等式成立。）

**延拓。** 由定理 5.2.6，存在 $g\in X^*$ 延拓 $f$ 且 $\lvert g(y)\rvert\le\rho_V(y)$ 对一切 $y$。

**$g$ 非零且连续。** $g(z_0)=\rho_V(z_0)\ge1\ne0$；$\lvert g(y)\rvert\le\rho_V(y)$ 且 $\rho_V$ 连续，故 $g$ 在 $0$ 连续（$g(y)\to0$ 当 $y\to0$），从而处处连续（线性）。$\square$

> **要点（这条定理说的是「泛函少 $\iff$ 凸开集少」）** 若 $X$ 上只有零泛函，则 $X$ 的任何开凸集只能是 $\varnothing$ 或 $X$。这解释了为什么某些 TVS（例如 $L^p[0,1]$ 配 $0<p<1$ 的准范数）上**没有**非零连续泛函：它们的凸开集太少。
>
> 反过来，「凸性」确实是线性泛函存在性的**充要**土壤：有非零泛函就有一个真开凸集（$\{\lvert f\rvert<1\}$），有一个真开凸集就能造出非零泛函。两边严丝合缝。

## 练习

本节 18 道题是全章最多的，且彼此有大量呼应：第 4、5、7 题是三种「反例型」吸收集的画像；第 8、9 题互为正反（8 用 (5.2.1)，9 证 (5.2.1)）；第 12、13 题讨论 gauge 与「零邻域」的互推；第 16、17 题是 19 篇的前置（次线性版 HB $\Rightarrow$ 分离定理）。

---

**练习 1** 证明平衡集的凸包是平衡的；举例说明凸集的平衡包不必凸。

**分析。** 「凸包平衡」几乎是免费的：凸包的元素是平衡集元素的凸组合，乘上 $\lvert\mu\rvert\le1$ 只需把 $\mu$ **逐个**乘到每个元素上（都在平衡集里），系数不变。反过来，「平衡包」是把每个元素乘上所有模 $\le1$ 的标量，这个操作会**造出**新的方向，所以可能破坏凸性。反例选两条坐标轴上的线段最省事。

**解答。** **(i) 凸包平衡。** 设 $V$ 平衡，$x\in\operatorname{conv}V$。则存在 $n$、$v_1,\dots,v_n\in V$、$\lambda_i\ge0$、$\sum\lambda_i=1$ 使 $x=\sum\lambda_iv_i$。对 $\lvert\mu\rvert\le1$，

$$
\mu x=\sum_{i=1}^n\lambda_i(\mu v_i) ,
$$

每个 $\mu v_i\in V$（$V$ 平衡），系数非负且和为 $1$，故 $\mu x\in\operatorname{conv}V$。所以 $\operatorname{conv}V$ 平衡。

**(ii) 反例。** 取 $X=\mathbb R^2$、$A=\{(1,0),(0,1)\}$。两点集是凸的。它的平衡包

$$
\operatorname{bal}A=\bigcup_{\lvert\mu\rvert\le1}\mu A=\bigl\{(\mu,0):\lvert\mu\rvert\le1\bigr\}\cup\bigl\{(0,\mu):\lvert\mu\rvert\le1\bigr\}
$$

是两条坐标轴上的闭线段之并。$x=(1,0)$、$y=(0,1)$ 都在其中，但中点

$$
\tfrac12x+\tfrac12y=\bigl(\tfrac12,\tfrac12\bigr)\notin\operatorname{bal}A
$$

（两坐标都非零）。故 $\operatorname{bal}A$ 不凸。$\square$

> **要点** 「凸包」保平衡、「平衡包」不保凸 —— 两个操作**不对称**。原因：凸包是「加」操作（加权平均），与「乘标量」交换；平衡包是「乘」操作（各方向伸缩），不保「两点之间」。这也说明 **$\operatorname{acx}V=\operatorname{conv}(\operatorname{bal}V)$ 与 $\operatorname{bal}(\operatorname{conv}V)$ 一般不同**（后者不一定凸，前者一定绝对凸）。

---

**练习 2** 证明：若 $A$ 是向量空间 $X$ 的吸收集或平衡集，则 $0\in A$。

**分析。** 两句话，各用定义里的一个特殊值。吸收：取 $x=0$（$0\in\lambda A\iff0\in A$ 当 $\lambda\ne0$）。平衡：取 $\lambda=0$（$0\cdot A=\{0\}\subseteq A$）。

**解答。** **吸收集。** 在定义中对 $x=0$ 使用：存在 $\lambda_0>0$ 使 $0\in\lambda A$ 对一切 $\lvert\lambda\rvert>\lambda_0$。取一个这样的 $\lambda\ne0$，则存在 $a\in A$ 使 $0=\lambda a$，故 $a=0$，于是 $0\in A$。

**非空平衡集。** 取 $a\in A$。由平衡性，$\lambda=0$ 给 $0\cdot a=0\in A$。$\square$

> **补充（空集是陷阱）** 按定义 $\varnothing$ 是平衡集（$\lambda\varnothing=\varnothing\subseteq\varnothing$），也是绝对凸集，但 $0\notin\varnothing$。所以陈述必须读成「非空平衡集」。吸收集自动非空（$x\in\lambda A$ 蕴含 $A\ne\varnothing$）。教材没区分这一点。

---

**练习 3** 证明 TVS $X$ 中零的每个邻域 $V$ 都是吸收集。

**分析。** 要用 TVS 公理：数乘是**联合连续**的。固定 $x$，映射 $\lambda\mapsto\lambda x$ 在 $\lambda=0$ 连续，故 $\lambda$ 小时 $\lambda x\in V$。取倒数即得 $\lvert\lambda\rvert$ 大时 $x\in\lambda V$。

**解答。** 设 $V$ 是 $0$ 的邻域，取 $x\in X$。映射 $\varphi:\mathbb K\to X$、$\varphi(\lambda)=\lambda x$ 连续，且 $\varphi(0)=0\in V$。故存在 $\delta>0$ 使 $\lvert\lambda\rvert<\delta\Rightarrow\lambda x\in V$。

令 $\lambda_0=1/\delta$。对任意标量 $\lambda$ 满足 $\lvert\lambda\rvert>\lambda_0$，有 $\lvert1/\lambda\rvert<\delta$，故 $\frac{x}{\lambda}=\frac1\lambda\cdot x\in V$，即 $x=\lambda\cdot\frac{x}{\lambda}\in\lambda V$。所以 $V$ 吸收。$\square$

> **要点（连续性是唯一的输入）** 证明只用了「$\lambda\mapsto\lambda x$ 连续」。所以**任何** TVS 的零邻域都吸收，与 $V$ 是否凸、是否有界无关。反过来说吸收性极弱：练习 7 的 $A$ 在 $c_{00}$ 中吸收，却连 $0$ 的邻域都不是。

---

**练习 4** 设 $A=\{x=(x_1,x_2)\in\mathbb R^2:\lvert x_1\rvert\le x_2^2$，或 $x_1=0,\lvert x_2\rvert\le1\}$。证明 $A$ 吸收；令 $\rho_A$ 为相应的次线性泛函，画出 $\{\rho_A<1\}$、$\{\rho_A\le1\}$ 与 $\operatorname{int}A$，并问 $\operatorname{int}A$ 是否吸收。

**分析。** 这道题有个必须先说清的问题：**按教材原文，$A$ 并不吸收**。取 $x=(1,1)$，则 $x/\lambda=(1/\lambda,1/\lambda)$，第一支要求 $1/\lambda\le1/\lambda^2$ 即 $\lambda\le1$，第二支要求 $1/\lambda=0$ 不可能 —— 所以 $\lambda>1$ 时 $x\notin\lambda A$，与定义 5.2.2(a) 矛盾。

问题出在**不等号方向**。要让 $A$ 吸收，必须把 $\lvert x_1\rvert\le x_2^2$ 改成 $\lvert x_1\rvert\ge x_2^2$：这样大 $\lambda$ 时 $x/\lambda$ 落在「抛物线的外侧」两片里，而竖线段 $\{x_1=0,\lvert x_2\rvert\le1\}$ 正好补上 $\xi=0$ 的那条**剩下的**射线（因为 $\lvert0\rvert\ge\eta^2$ 只允许 $\eta=0$）。这个「补一条线段正好补满缺口」的设计痕迹很强，所以我判断原意是 $\ge$。

下面按修正版（$\lvert x_1\rvert\ge x_2^2$）作完整解答，末尾再交代原式会怎样。

**解答（修正版 $A=\{(\xi,\eta):\lvert\xi\rvert\ge\eta^2\}\cup\{(0,\eta):\lvert\eta\rvert\le1\}$）。**

**第一步：$A$ 吸收。** 给定 $x=(\xi,\eta)$。

- 若 $\xi\ne0$：取 $\lambda\ge\eta^2/\lvert\xi\rvert$（$\lambda>0$）。则 $x/\lambda=(\xi/\lambda,\eta/\lambda)$ 满足 $\lvert\xi\rvert/\lambda\ge\eta^2/\lambda^2$，故 $x/\lambda\in A$，即 $x\in\lambda A$。且这对一切更大的 $\lambda$ 也成立（$\lambda$ 越大左边越占优）。
- 若 $\xi=0$：$x/\lambda=(0,\eta/\lambda)$，第二支要求 $\lvert\eta/\lambda\rvert\le1$，取 $\lambda\ge\lvert\eta\rvert$（$\eta=0$ 时任何 $\lambda$）。

故 $A$ 是（强）吸收集。

**第二步：$\rho_A$。** 由 $\lambda A=\{(\xi,\eta):\lambda\lvert\xi\rvert\ge\eta^2\}\cup\{(0,\eta):\lvert\eta\rvert\le\lambda\}$（逐项验证：$y\in\lambda A\iff y/\lambda\in A$）：

- $\xi\ne0$：只能用第一支（第二支要求 $\xi=0$），条件 $\lambda\ge\eta^2/\lvert\xi\rvert$，故 $\rho_A=\eta^2/\lvert\xi\rvert$。
- $\xi=0$：第一支给 $\eta=0$（此时 $\rho_A=0$），否则用第二支，条件 $\lambda\ge\lvert\eta\rvert$，故 $\rho_A=\lvert\eta\rvert$。

即

$$
\rho_A(\xi,\eta)=\begin{cases}\eta^2/\lvert\xi\rvert,&\xi\ne0,\\ \lvert\eta\rvert,&\xi=0.\end{cases}
$$

**第三步：$\rho_A$ 不是次线性的（题目此处也有误）。** 正齐性成立（$\lambda>0$ 时 $\eta^2/\lvert\xi\rvert$ 随 $(\xi,\eta)\mapsto(\lambda\xi,\lambda\eta)$ 恰好乘 $\lambda$）。但**次可加性不成立**：取 $x=(1,1)$、$y=(-\tfrac12,1)$，则

$$
\rho_A(x)=1,\qquad \rho_A(y)=\frac{1}{1/2}=2,\qquad x+y=\bigl(\tfrac12,2\bigr),\qquad \rho_A(x+y)=\frac{4}{1/2}=8>3=\rho_A(x)+\rho_A(y) .
$$

所以题目称 $\rho_A$ 为「sublinear」是笔误；$\rho_A$ 只是一个正齐泛函。这也与引理 5.2.3(a) 一致 —— $A$ 不凸（$(1,1),(-1,1)\in A$ 而 $(0,1)\notin A$），故 $\rho_A$ 不必次可加。

**第四步：三个集合。**

$$
\{\rho_A<1\}=\{\eta^2<\lvert\xi\rvert\}\cup\{(0,\eta):\lvert\eta\rvert<1\},\qquad \{\rho_A\le1\}=\{\eta^2\le\lvert\xi\rvert\}\cup\{(0,\eta):\lvert\eta\rvert\le1\}=A .
$$

（第二式正是 $A$ 本身，与 (5.2.1) 的右包含吻合。）

**$\operatorname{int}A$**：$A$ 是两条抛物线 $\xi=\pm\eta^2$ 的**外侧**两片，加上中间那条竖线段。

- $(\xi,\eta)$ 满足 $\eta^2<\lvert\xi\rvert$ 时是内点（这是开条件，且不含抛物线边界）。
- 抛物线边界 $\eta^2=\lvert\xi\rvert$ 上的点不是内点。
- 竖线段上的点 $(0,\eta)$（$0<\lvert\eta\rvert\le1$）不是内点：任何邻域都含 $(\epsilon,\eta)$（$\epsilon\ne0$、$\lvert\epsilon\rvert<\eta^2$），它不在两片里，也不在竖线段上。
- $(0,0)$ 也不是内点：邻域含 $(\epsilon,\delta)$（$\epsilon\ne0$、$\lvert\epsilon\rvert<\delta^2$），不属于 $A$。

故

$$
\operatorname{int}A=\{\eta^2<\lvert\xi\rvert\} .
$$

**第五步：$\operatorname{int}A$ 不吸收。** 取 $(0,1)$（它属于 $A$ 的竖线段，但不属于 $\operatorname{int}A$）。对任何 $\lambda>0$，$(0,1)/\lambda=(0,1/\lambda)$ 满足 $\eta^2=(1/\lambda)^2>0=\lvert\xi\rvert$，故 $(0,1/\lambda)\notin\operatorname{int}A$。所以 $(0,1)\notin\lambda\operatorname{int}A$ 对一切 $\lambda$，$\operatorname{int}A$ **不是**吸收集。

**（原式的答案）** 若坚持原文 $\lvert x_1\rvert\le x_2^2$，则 $A$ 不吸收，$\rho_A$ 在 $\{(\xi,0):\xi\ne0\}$ 上取 $+\infty$，而在其余点取 $0$（因 $\lambda$ 小时 $x/\lambda$ 落在 $\lvert x_1\rvert\le x_2^2$ 内）—— 这使 $\{\rho_A<1\}$ 几乎整个平面，题目就失去意义。这也从反面印证不等号方向应当相反。$\square$

> **要点（三个集合互不相等）** 修正版给出了一个非常干净的对照：
>
> $\{\rho_A<1\}$ 比 $A$ 少了竖线段（竖线段上 $\rho_A$ 可以取到 $1$），$\operatorname{int}A$ 又比 $\{\rho_A<1\}$ 少了竖线段内部。三个集合的真包含链是 $\operatorname{int}A\subsetneq\{\rho_A<1\}\subsetneq A=\{\rho_A\le1\}$。
>
> 引理 5.2.5 之所以能给出 $\operatorname{int}V=\{\rho_V<1\}$、$\overline{V}=\{\rho_V\le1\}$，靠的是「绝对凸 + 零邻域」两个假设；这里 $A$ 既不凸也不是邻域，故两级等号都只剩下一半。

---

**练习 5** 设 $A=\{x=(x_1,x_2)\in\mathbb R^2:\lVert x\rVert_2\le1/2$ 或 $\lVert x\rVert_2=1\}$。证明非凸集 $A$ 的 gauge $\rho_A$ 与 $\mathbb R^2$ 的范数 $\lVert\cdot\rVert_2$ 一致。

**分析。** $A$ 是「小圆盘 $\cup$ 单位圆周」，中间那圈环带 $1/2<\lVert x\rVert<1$ 被挖掉了，所以不凸。但 gauge 只看**每条射线上 $A$ 的最远点**：射线 $\{tx:t>0\}$ 与 $A$ 的交是 $t\in(0,\frac{1/2}{r}]\cup\{\frac1r\}$（$r=\lVert x\rVert$），最远点是 $t=1/r$。所以 $\rho_A(x)=r$。**内圈的洞不影响 gauge** —— 这正是 gauge 只看「径向轮廓」的意思。

**解答。** 记 $r=\lVert x\rVert$。先算 $\lambda A$：

$$
\lambda A=\{y:\lVert y\rVert\le\lambda/2\}\cup\{y:\lVert y\rVert=\lambda\},\qquad\lambda>0 .
$$

**（$\rho_A(x)\le r$）** 取 $\lambda=r$：则 $\lVert x\rVert=r=\lambda$，故 $x\in\{y:\lVert y\rVert=\lambda\}\subseteq\lambda A$。所以 $\rho_A(x)\le r$。

**（$\rho_A(x)\ge r$）** 设 $\lambda<r$。若 $x\in\lambda A$，则要么 $\lVert x\rVert\le\lambda/2$（即 $r\le\lambda/2<r/2$，矛盾），要么 $\lVert x\rVert=\lambda$（即 $r=\lambda$，矛盾）。故 $x\notin\lambda A$ 对一切 $\lambda<r$。所以 $\rho_A(x)\ge r$。

合并得 $\rho_A(x)=\lVert x\rVert_2$。$\square$

> **要点（这是对 (5.2.1) 左包含的又一次否证）** 由 $\rho_A=\lVert\cdot\rVert_2$ 得 $\{\rho_A<1\}=\{x:\lVert x\rVert<1\}$，它含 $r=3/4$ 的点 —— 而 $3/4$ 不在 $A$ 里（$3/4>1/2$ 且 $\ne1$）。所以 $\{\rho_A<1\}\not\subseteq A$，即 (5.2.1) 的左包含**需要绝对凸假设，不能放宽成「吸收」**。教材的引理 5.2.4(a) 把假设写成「absolutely convex」，正是这个原因；练习 12 会追问「逆命题是否成立」，本练习就是一个现成的反例（$\rho_A$ 是半范数，$A$ 不绝对凸）。

---

**练习 6** 设 $h$ 是实向量空间 $X$ 上的次线性泛函。证明 $\rho(x)=\max\{h(x),h(-x)\}$ 是 $X$ 上的半范数。

**分析。** 这是「把次线性**对称化**」的标准操作。$\rho$ 的两条性质分别来自：正齐性是 $h$ 的正齐性（注意 $\lambda<0$ 时 $h(\lambda x)$ 不适用正齐，但 $\rho(\lambda x)$ 会把两项**交换**）；次可加性来自 $h$ 的次可加性（两项分别估计，各自用一次）。

**解答。** **非负。** $h(x)+h(-x)\ge h(0)=0$，故 $\max\{h(x),h(-x)\}\ge0$，即 $\rho\ge0$。

**绝对齐。** $\lambda>0$ 时

$$
\rho(\lambda x)=\max\{h(\lambda x),h(-\lambda x)\}=\max\{\lambda h(x),\lambda h(-x)\}=\lambda\rho(x) .
$$

$\lambda=-1$ 时 $\rho(-x)=\max\{h(-x),h(x)\}=\rho(x)$。$ \lambda=0$ 时 $\rho(0)=\max\{h(0),h(0)\}=0$。任意标量 $\lambda$ 写成 $\lambda=\pm\lvert\lambda\rvert$，合并得上式，故 $\rho(\lambda x)=\lvert\lambda\rvert\rho(x)$。

**次可加。** 由 $h$ 次可加，

$$
h(x+y)\le h(x)+h(y)\le\rho(x)+\rho(y),\qquad h(-x-y)\le h(-x)+h(-y)\le\rho(x)+\rho(y) .
$$

两式取最大：$\rho(x+y)=\max\{h(x+y),h(-x-y)\}\le\rho(x)+\rho(y)$。$\square$

> **要点（这个构造就是定理 5.2.6 的实数情形）** 定理 5.2.6 的证明走的是「商掉零空间 + 用赋范 HB」；而**另一种**证法（练习 16、17 走的路）是：先对次线性 $h$ 证单边延拓，再用练习 6 把 $h$ 对称化成半范数。两条路的等价性正是 19 篇分离定理与 HB 的等价性的一个侧面。

---

**练习 7** 设 $c_{00}$ 是「有限支集数量列」空间，配上确界范数 $\lVert(x_n)\rVert_\infty=\sup_n\lvert x_n\rvert$。令 $A=\{(x_n)\in c_{00}:\lvert x_n\rvert<1/n,\ n=1,2,\dots\}$。证明 $A$ 在 $c_{00}$ 中绝对凸、吸收，但**不是**零的范数邻域。

**分析。** 绝对凸是逐坐标估计（每坐标给 $\lvert\cdot\rvert<1/n$，加权后仍 $<1/n$）；吸收靠「有限支集」—— 只有有限多个坐标需要照顾，取 $\lambda$ 大就能全压下去；**不是邻域**是因为 $1/n\to0$：任何球 $\lVert x\rVert_\infty<r$ 都含一个「第 $N$ 位取 $r/2$」的向量，而 $N$ 大时 $r/2>1/N$。这条题的要点是：**吸收 + 绝对凸 $\not\Rightarrow$ 零邻域**，缺的正是「$\rho_A$ 连续」。

**解答。** **绝对凸。** 设 $x,y\in A$、$\lvert\alpha\rvert+\lvert\beta\rvert\le1$。对每个 $n$，

$$
\lvert\alpha x_n+\beta y_n\rvert\le\lvert\alpha\rvert\lvert x_n\rvert+\lvert\beta\rvert\lvert y_n\rvert<\frac{\lvert\alpha\rvert+\lvert\beta\rvert}{n}\le\frac1n ,
$$

严格性来自 $\lvert x_n\rvert<1/n$、$\lvert y_n\rvert<1/n$（若 $\lvert\alpha\rvert=0$ 则只剩 $\lvert\beta y_n\rvert=\lvert y_n\rvert<1/n$；若两者都正，两个严格不等式相加得严格）。故 $\alpha x+\beta y\in A$。

**吸收。** 设 $x\in c_{00}$，$S=\operatorname{supp}x$ 有限。取 $\lambda>\max\{1,\max_{n\in S}n\lvert x_n\rvert\}$。则对 $n\in S$，$\lvert x_n/\lambda\rvert<1/n$；对 $n\notin S$，$x_n=0<1/n$。故 $x/\lambda\in A$，即 $x\in\lambda A$。且对一切更大的 $\lambda$ 也成立，故是强吸收。

**不是零邻域。** 设 $A$ 含球 $B(0,r)=\{x:\lVert x\rVert_\infty<r\}$（$r>0$）。取 $N>2/r$，令 $x=\frac{r}{2}e_N$。则 $\lVert x\rVert_\infty=r/2<r$，即 $x\in B(0,r)$；但 $\lvert x_N\rvert=r/2>1/N$，故 $x\notin A$。矛盾。所以 $A$ 不含任何球，不是零邻域。$\square$

> **要点（$\rho_A$ 是什么）** 直接算：$\rho_A(x)=\inf\{\lambda>0:\lambda>n\lvert x_n\rvert\ \forall n\in\operatorname{supp}x\}=\max_{n}n\lvert x_n\rvert$。这是 $c_{00}$ 上的一个**范数**（不是半范数：$\rho_A(x)=0\Rightarrow x=0$），且 $A=\{\rho_A<1\}$。但它与 $\lVert\cdot\rVert_\infty$ **不等价**（$\rho_A(e_N)=N\to\infty$ 而 $\lVert e_N\rVert_\infty=1$），所以 $\{\rho_A<1\}$ 不是 $\lVert\cdot\rVert_\infty$ 下的邻域。这就精确回答了练习 12(c) 的反向问题：$\rho_V$ 有限、绝对凸、吸收，都**不足以**让 $V$ 成为零邻域 —— 需要的是 $\rho_V$ **连续**。

---

**练习 8** 证明 (5.2.1) 对任意吸收集 $V$ 成立；举例说明两个包含都可能严格；并证明：若半范数 $q$ 满足 $\{q<1\}\subseteq V\subseteq\{q\le1\}$，则 $q=\rho_V$。

**分析。** 注意题目说「(5.7)」（即我这里的 (5.2.1)）对任意吸收集成立 —— 这**不**对：左包含需要凸性。题目后半（唯一性）才是真命题。我把它拆成三部分：(i) 右包含对任意吸收集成立；(ii) 左包含需要凸性，给出反例；(iii) 唯一性。

**解答。** **(i) 右包含对任意吸收集成立。** 若 $x\in V$，则 $1\in\{\lambda>0:x\in\lambda V\}$，故 $\rho_V(x)\le1$。这一步只用了 $\rho_V$ 的定义，与凸性无关。

**(ii) 左包含需要凸性。** 取 $X=\mathbb R$、$V=(-1,1)\cup\{2\}$（吸收，不凸）。$\rho_V(2)=1$（$2\in1\cdot V$，且对 $\lambda<1$ 有 $2\notin(-\lambda,\lambda)$、$2\ne2\lambda$），故 $2\in\{\rho_V\le1\}$ 但 $2\notin\{\rho_V<1\}$，且 $2\in V$。这里左包含**恰好成立**。要左包含失败，需 $V$ 不含 $\{\rho_V<1\}$ 的点 —— 用练习 5 的 $A=\{r\le1/2\}\cup\{r=1\}$：$\rho_A=r$，$\{r<1\}\not\subseteq A$。故左包含一般**不**成立。

**两个包含都严格的例子。**
- 左严格：$X=\mathbb R$、$V=(-1,1)\cup\{2\}$，$\{\rho_V<1\}=(-1,1)\subsetneq V$（$2\notin$ 左边）。
- 右严格：$X=\mathbb R$、$V=(-1,1)$，$V\subsetneq[-1,1]=\{\rho_V\le1\}$。

**(iii) 唯一性。** 设半范数 $q$ 满足

$$
\{q<1\}\subseteq V\subseteq\{q\le1\} .\tag{5.2.2}
$$

**第一步：$\{q<1\}=\{\rho_V<1\}$。**

- 若 $q(x)<1$，则 $x\in\{q<1\}\subseteq V$，故 $\rho_V(x)\le1$。需要**严格**：由 $q(x)<1$ 取 $t\in(q(x),1)$，则 $q(x/t)=q(x)/t<1$，故 $x/t\in\{q<1\}\subseteq V$，于是 $\rho_V(x)\le t<1$（因 $x=t\cdot(x/t)\in tV$）。
- 若 $\rho_V(x)<1$，取 $t\in(\rho_V(x),1)$ 使 $x\in tV$，即 $x/t\in V\subseteq\{q\le1\}$，故 $q(x/t)\le1$，即 $q(x)\le t<1$。

**(第二步：由夹逼得 $q=\rho_V$。)** 对任意 $x$ 与 $\lambda>0$，

$$
q(x)\le\lambda\iff q(x/\lambda)\le1\iff x/\lambda\in\{q\le1\},
$$

而由 (5.2.2) 与第一步，$\{\rho_V\le1\}\supseteq V\supseteq\{q<1\}=\{\rho_V<1\}$，故 $\{\rho_V\le1\}\supseteq\{q\le1\}\supseteq\{q<1\}=\{\rho_V<1\}$。于是

$$
q(x)=\inf\{\lambda>0:q(x/\lambda)<1\}=\inf\{\lambda>0:\rho_V(x/\lambda)<1\}=\rho_V(x) ,
$$

最后一个等号用 $\rho_V$ 的正齐性（吸收集给 $\rho_V(x/\lambda)=\rho_V(x)/\lambda$，故 $\rho_V(x/\lambda)<1\iff\lambda>\rho_V(x)$）。$\square$

> **要点（唯一性的用处）** 这条给出一个「认 gauge」的实用判据：**只要能找到一个半范数把 $V$ 夹在两个单位球之间，它就是 $\rho_V$。** 引理 5.2.4(b) 的 $\rho=\rho_{V_1}=\rho_{V_2}$ 正是它的直接推论（把 $q$ 取成 $\rho$ 或 $\rho_{V_1}$）。

---

**练习 9** 证明引理 5.2.4。

**分析。** 就是正文 5.2.4。要点：右包含是定义直接给；左包含的关键是「$x\in\mu V$ 且 $\mu<1$ $\Rightarrow$ $x$ 是 $v$ 与 $0$ 的凸组合」，故需要 $0\in V$（绝对凸给）与 $V$ 凸。(b) 的三条中，$\rho=\rho_{V_1}=\rho_{V_2}$ 用练习 8 的唯一性最省力。

**解答。** 见正文 5.2.4 的完整证明。这里只补充两个技术点。

**(a) 左包含的严格化。** 若 $\rho_V(x)<1$，取下确界定义中的 $\mu$ 时要注意：下确界**未必达到**。正确写法是「对任意 $\lambda\in(\rho_V(x),1)$，存在 $\mu\in(\rho_V(x),\lambda]$ 使 $x\in\mu V$」（下确界的定义：$\rho_V(x)$ 是下界，故任何大于它的数都不是下界）。取 $\mu\le\lambda<1$ 后 $x=\mu v+(1-\mu)0$ 的凸组合系数 $\mu,1-\mu$ 都在 $[0,1]$，合法。

**(b) $\rho=\rho_{V_1}$ 为什么可以引用练习 8。** $V_1$ 由 (a) 满足 $\{\rho_{V_1}<1\}\subseteq V_1\subseteq\{\rho_{V_1}\le1\}$；又 $\{\rho<1\}=V_1$ 且 $\rho$ 是半范数，故 $\rho$ 与 $V_1$ 满足 (5.2.2)。由练习 8 得 $\rho=\rho_{V_1}$。$\square$

---

**练习 10** 证明向量空间中的集合 $V$ 绝对凸 $\iff$ $V$ 凸且平衡。

**分析。** 正文已证，关键是复情形的**提相位**。这里补一个更短的写法。

**解答。** **（$\Rightarrow$）** 取 $\beta=0$、$\alpha$ 任意模 $\le1$ 得平衡；取 $\alpha=\lambda\in[0,1]$、$\beta=1-\lambda$ 得凸。

**（$\Leftarrow$）** 设 $V$ 凸且平衡，$x,y\in V$，$\lvert\alpha\rvert+\lvert\beta\rvert\le1$。

**短写法**：由平衡性，集合 $V$ 对乘任意模 $1$ 的标量封闭，故 $\{\omega x:\lvert\omega\rvert=1\}\subseteq V$、$\{\omega y\}\subseteq V$。于是 $\alpha x=\lvert\alpha\rvert(\omega_1x)$ 是 $0$ 与 $\omega_1x$（两点都在 $V$）的凸组合（权重 $\lvert\alpha\rvert$ 与 $1-\lvert\alpha\rvert$，后者因 $\lvert\alpha\rvert\le1$ 合法），故 $\alpha x\in V$。同理 $\beta y\in V$。

再写 $\alpha x+\beta y$：这是 $V$ 中两点 $\alpha x$、$\beta y$ 的凸组合吗？系数 $1,1$ 和为 $2$，不是。改用：$\alpha x+\beta y=s\bigl(\frac{\alpha}{s}x+\frac{\beta}{s}y\bigr)$，$s=\lvert\alpha\rvert+\lvert\beta\rvert\le1$，括号内是 $V$ 中两点系数 $\lvert\alpha\rvert/s,\lvert\beta\rvert/s$（非负、和为 $1$）的凸组合，故在 $V$；再乘 $s\le1$ 用平衡性。若 $s=0$ 则 $\alpha=\beta=0$、$\alpha x+\beta y=0=\lambda x\in V$。$\square$

---

**练习 11** 设 $V$ 是 TVS $X$ 中的非空集，定义平衡包 $\operatorname{bal}V$、凸包 $\operatorname{conv}V$、绝对凸包 $\operatorname{acx}V$ 为包含 $V$ 的最小平衡/凸/绝对凸集。证明：若 $V$ 开，则三者都开。

**分析。** 三个都要写成「开集的并」。$\operatorname{bal}V=\bigcup_{\lvert\lambda\rvert\le1}\lambda V$ 最直接；$\operatorname{conv}V$ 不能写成 $\bigcup_n(\text{像})$（线性映射不必开），要写成「对每个 $v\in V$、每个 $\lambda$，把 $V$ 与 $v$ 凸组合」，即 $\bigcup_{v,\lambda}(\lambda V+(1-\lambda)v)$ —— 每项是开集的平移伸缩，故开。$\operatorname{acx}V=\operatorname{conv}(\operatorname{bal}V)$ 用前两条。

**解答。** **(i) $\operatorname{bal}V$。** 断言 $\operatorname{bal}V=\bigcup_{\lvert\lambda\rvert\le1}\lambda V$。右端平衡：若 $y=\lambda v$（$\lvert\lambda\rvert\le1$、$v\in V$）且 $\lvert\mu\rvert\le1$，则 $\mu y=(\mu\lambda)v$ 且 $\lvert\mu\lambda\rvert\le1$，故在右端。右端含 $V$（$\lambda=1$）。任何含 $V$ 的平衡集必含所有 $\lambda v$，故右端是最小者。每项 $\lambda V$ 开（$\lambda\ne0$ 时是同胚像；$\lambda=0$ 时是 $\{0\}$，$\{0\}$ 也开吗？不一定，但并集仍开，因为 $\lambda=1$ 项已是开集）。故 $\operatorname{bal}V$ 是开集的并，开。

**(ii) $\operatorname{conv}V$。** 断言

$$
\operatorname{conv}V=\bigcup_{v\in V}\bigcup_{\lambda\in[0,1]}\bigl(\lambda V+(1-\lambda)v\bigr) .
$$

**（$\subseteq$）** $\operatorname{conv}V$ 的元素是 $\sum_{i=1}^n\lambda_iv_i$。对 $n=1$ 显然在右端（$\lambda=1$）。对 $n\ge2$，写

$$
\sum_{i=1}^n\lambda_iv_i=\lambda_1v_1+(1-\lambda_1)\sum_{i\ge2}\frac{\lambda_i}{1-\lambda_1}v_i ,
$$

括号内的点属于 $\operatorname{conv}V$（归纳假设），故右端（取 $v=v_1$、$\lambda=\lambda_1$、括号内点 $\in V$ 需归纳）—— 严格写要归纳：设 $n-1$ 个点的凸组合 $\in V$ 的某个凸包表示，逐步归约到 $n=2$ 再展开。$n=2$ 时 $\lambda_1v_1+\lambda_2v_2=\lambda_1v_1+(1-\lambda_1)v_2$，取 $v=v_2$、$\lambda=\lambda_1$ 即在右端。归纳步：$n$ 个点的凸组合 $=\lambda_1v_1+(1-\lambda_1)w$，$w$ 是后 $n-1$ 个点的凸组合 $\in\operatorname{conv}V$；若 $w\in V$ 则已在右端，否则对 $w$ 递归。总之右端 $=\operatorname{conv}V$。

每项 $\lambda V+(1-\lambda)v$ 是开集 $\lambda V$ 的平移，故开（$\lambda=0$ 时是单点，不影响并的开性，因 $\lambda=1$ 项已是 $V$ 开）。故 $\operatorname{conv}V$ 开。

**(iii) $\operatorname{acx}V$。** $\operatorname{acx}V=\operatorname{conv}(\operatorname{bal}V)$（这个等式的理由：$\operatorname{conv}(\operatorname{bal}V)$ 绝对凸（凸 + 平衡，用练习 10 与练习 1），含 $V$，且被任何含 $V$ 的绝对凸集包含 —— 因绝对凸必凸且平衡，必含 $\operatorname{bal}V$，再由凸性含 $\operatorname{conv}(\operatorname{bal}V)$）。由 (i) $\operatorname{bal}V$ 开，再由 (ii) $\operatorname{conv}(\operatorname{bal}V)$ 开。$\square$

> **补充（为什么不能用「线性映射开」）** 若试图写 $\operatorname{conv}V=\bigcup_n\Phi_n(V^n)$（$\Phi_n$ 是凸组合映射），则要说明 $\Phi_n$ 是开映射 —— 而 $\Phi_n$ 一般**不是**满射，故不必开。上面绕开这一步的办法是把「凸组合」里的**一个**变量固定成常数，剩下的用「开集的平移」处理，只用到「平移保开」这一条最朴素的拓扑事实。

---

**练习 12** 设 $V$ 是 TVS $X$ 的吸收子集，$\rho$ 是相应的 gauge。证明：(a) $V$ 凸 $\Rightarrow$ $\rho$ 次线性；(b) $V$ 绝对凸 $\Rightarrow$ $\rho$ 半范数；(c) $V$ 是零邻域 $\Rightarrow$ $\rho$ 连续。并问逆命题是否成立。

**分析。** 前三条就是引理 5.2.3，不必重证。真正的问题是**逆**：(a) 逆假（$\rho$ 次线性不推出 $V$ 凸）；(b) 逆假（练习 5 就是反例：$\rho_A=\lVert\cdot\rVert_2$ 是半范数，$A$ 不凸）；(c) 逆**真**（对吸收凸集）—— 这一条与练习 13 是同一件事。

**解答。** **(a)(b)(c)** 见引理 5.2.3。

**逆 (a) 假。** 取 $X=\mathbb R$、$V=(-1,1)\cup\{2\}$。$V$ 吸收不凸，$\rho_V(2)=1$、$\rho_V(1.5)=1.5$，于是

$$
\rho_V(3)=\rho_V(2+1)\le\rho_V(2)+\rho_V(1)=1+1=2 ,
$$

而直接算 $\rho_V(3)=3$（$3\in\lambda V$ 需 $3<\lambda$ 或 $3=2\lambda$ 不可能整）—— 矛盾。所以 $\rho_V$ **不**次可加。这个例子只说明「$V$ 不凸 $\Rightarrow$ $\rho_V$ 可以不次线性」，要证「$\rho_V$ 次线性 $\not\Rightarrow$ $V$ 凸」需另一个方向：取 $X=\mathbb R$、$V=\mathbb R\setminus\{1\}$（吸收：对 $\lvert\lambda\rvert$ 大，$x/\lambda\ne1$）。则 $\rho_V(x)=\inf\{\lambda>0:\lambda\ne x\}=0$（$\lambda$ 可任意小）。故 $\rho_V\equiv0$ 是半范数，而 $V$ 不凸。虽然退化，但足以否证逆命题。

**逆 (b) 假（非退化反例）。** 用练习 5：$A=\{r\le1/2\}\cup\{r=1\}$，$\rho_A=\lVert\cdot\rVert_2$ 是**范数**，而 $A$ 不凸。

**逆 (c) 真（对吸收凸集）。** 设 $V$ 吸收凸、$\rho_V$ 连续。则 $\{\rho_V<1\}$ 是含 $0$ 的开集，且由 (5.2.1) 的左包含（凸性保证）$\{\rho_V<1\}\subseteq V$，故 $V$ 含 $0$ 的开邻域，是零邻域。$\square$

> **要点（三个逆命题的回答是「假、假、真」）** 这个组合很有意思：(a)(b) 的逆假，因为 gauge 只记录 $V$ 的**径向轮廓**，$V$ 可以在轮廓内部挖洞、加尖角而不改变 $\rho_V$。(c) 的逆真，因为 $\rho_V$ 连续时 $\{\rho_V<1\}$ 自动是一个含于 $V$ 的开邻域 —— 这时「轮廓」与「邻域」才真正挂钩。合起来：**凸性/绝对凸性不能从 $\rho_V$ 反推，但「是零邻域」可以。**

---

**练习 13** 证明：TVS $X$ 的凸吸收子集 $V$ 是零邻域 $\iff$ 相应的次线性泛函 $\rho_V$ 连续。

**分析。** 这就是练习 12(c) 的逆。两个方向都走「$\{\rho_V<1\}$」这个桥梁：$V$ 是邻域 $\Rightarrow$ $V$ 含球 $\Rightarrow$ $\rho_V$ 有界 $\Rightarrow$ 连续；$\rho_V$ 连续 $\Rightarrow$ $\{\rho_V<1\}$ 开含 $0$ $\Rightarrow$ 含于 $V$ $\Rightarrow$ $V$ 是邻域。

**解答。** **（$\Rightarrow$）** 设 $V$ 是零邻域。取球 $B(0,r)\subseteq V$（$r>0$，用某个度量或直接用「存在平衡零邻域」）。对任意 $x\ne0$，

$$
\frac{r}{2}\cdot\frac{x}{\lVert x\rVert}\in B(0,r)\subseteq V\ \Longrightarrow\ \rho_V\Bigl(\frac{rx}{2\lVert x\rVert}\Bigr)\le1 ,
$$

由正齐性得 $\rho_V(x)\le\frac{2\lVert x\rVert}{r}$。故 $\rho_V(x)\to0$ 当 $x\to0$，即 $\rho_V$ 在 $0$ 连续；由 $\lvert\rho_V(x)-\rho_V(y)\rvert\le\rho_V(x-y)$（次可加 + 正齐），$\rho_V$ 处处连续。

**（$\Leftarrow$）** 设 $\rho_V$ 连续。则 $\{\rho_V<1\}$ 是开集，且 $0\in$ 它（$\rho_V(0)=0$）。由 (5.2.1) 的左包含（$V$ 凸 + 吸收），$\{\rho_V<1\}\subseteq V$。故 $V$ 含 $0$ 的开邻域，是零邻域。$\square$

> **要点（这条与引理 5.2.5 是一体两面）** 引理 5.2.5 说「$V$ 是开绝对凸零邻域时 $V=\{\rho_V<1\}$」；本练习说「$V$ 是凸吸收零邻域 $\iff$ $\rho_V$ 连续」。两条合起来：**只要 $\rho_V$ 连续，$V$ 就包含 $\{\rho_V<1\}$ 这个开邻域，从而 $V$ 的「内部」至少是 $\{\rho_V<1\}$**。若进一步 $V$ 还是开的，则 $V=\{\rho_V<1\}$。

---

**练习 14** 证明：TVS $X$ 上的线性泛函 $f$ 连续 $\iff$ 它被 $X$ 的某个连续半范数 $p$ 控制（即 $\lvert f(x)\rvert\le p(x)$ 对一切 $x$）。

**分析。** 「$\Leftarrow$」是标准估计。「$\Rightarrow$」只要取 $p=\lvert f\rvert$ —— 教材的提示就是这个。$p=\lvert f\rvert$ 是半范数（绝对齐 + 三角不等式），且 $f$ 连续使 $p$ 连续。

**解答。** **（$\Leftarrow$）** 设 $\lvert f(x)\rvert\le p(x)$ 且 $p$ 连续。若网 $x_\alpha\to0$，则 $p(x_\alpha)\to p(0)=0$，故 $\lvert f(x_\alpha)\rvert\le p(x_\alpha)\to0$，即 $f(x_\alpha)\to0$。故 $f$ 在 $0$ 连续，由线性得处处连续。

**（$\Rightarrow$）** 设 $f$ 连续，令 $p(x)=\lvert f(x)\rvert$。则

- $p(\lambda x)=\lvert f(\lambda x)\rvert=\lvert\lambda\rvert\lvert f(x)\rvert=\lvert\lambda\rvert p(x)$；
- $p(x+y)=\lvert f(x)+f(y)\rvert\le p(x)+p(y)$。

故 $p$ 是半范数；由 $f$ 连续，$p=\lvert f\rvert$ 连续（复合连续函数）。且 $\lvert f(x)\rvert=p(x)$，控制成立。$\square$

> **要点（这个平凡结论为什么要写出来）** 因为它把「$f$ 连续」这个**拓扑**条件翻译成了「$f$ 被某连续半范数控制」这个**代数**条件。有了这句话，定理 5.2.6 才能被用来说「$f$ 的延拓仍连续」—— 见练习 3 的 (c) 步与 19 篇定理 5.3.2 的证明。

---

**练习 15** 设 $X$ 是线性空间，$\varphi:X\to\mathbb K$ 线性，$p_1,p_2:X\to\mathbb R_+$ 是半范数，且

$$
\lvert\varphi(x)\rvert\le p_1(x)+p_2(x),\qquad\forall\,x\in X .
$$

证明存在线性泛函 $\varphi_1,\varphi_2:X\to\mathbb K$ 使 $\varphi=\varphi_1+\varphi_2$ 且 $\lvert\varphi_k(x)\rvert\le p_k(x)$ 对一切 $x$、$k=1,2$。

**分析。** 这是「HB 的**分解**版本」。标准的技巧是**升维**：在 $X\oplus X$ 上取半范数 $p(x,y)=p_1(x)+p_2(y)$，把 $\varphi$ 定义在**对角线**子空间 $D=\{(x,x)\}$ 上，则控制条件恰是 $\lvert F(x,x)\rvert\le p(x,x)$。HB 给出 $\Phi$ 在 $X\oplus X$ 上，再令 $\varphi_1(x)=\Phi(x,0)$、$\varphi_2(x)=\Phi(0,x)$。

**解答。** **第一步：设置。** 令 $Y=X\oplus X$（代数直和），$p(x,y)=p_1(x)+p_2(y)$。$p$ 是 $Y$ 上的半范数：绝对齐与三角不等式逐分量成立且相加。令 $D=\{(x,x):x\in X\}$ 是 $Y$ 的子空间，定义

$$
F(x,x)=\varphi(x),\qquad x\in X .
$$

$F$ 在 $D$ 上线性（$\varphi$ 线性、对角线同构于 $X$）。控制：

$$
\lvert F(x,x)\rvert=\lvert\varphi(x)\rvert\le p_1(x)+p_2(x)=p(x,x) .
$$

**第二步：HB。** 由定理 5.2.6，存在 $Y$ 上的线性泛函 $\Phi$ 使 $\Phi|_D=F$ 且 $\lvert\Phi(x,y)\rvert\le p(x,y)=p_1(x)+p_2(y)$。

**第三步：拆分。** 令

$$
\varphi_1(x)=\Phi(x,0),\qquad\varphi_2(x)=\Phi(0,x),\qquad x\in X .
$$

$\varphi_1,\varphi_2$ 线性。且由线性

$$
\varphi_1(x)+\varphi_2(x)=\Phi(x,0)+\Phi(0,x)=\Phi(x,x)=F(x,x)=\varphi(x) .
$$

**第四步：控制。** 在 $\lvert\Phi(x,y)\rvert\le p_1(x)+p_2(y)$ 中取 $y=0$：$p_2(0)=0$，得 $\lvert\varphi_1(x)\rvert\le p_1(x)$。取 $x=0$：得 $\lvert\varphi_2(y)\rvert\le p_2(y)$。$\square$

> **要点（为什么这比逐个延拓更强）** 它把「一个泛函被**和**控制」拆成「两个泛函各被**一项**控制」，且拆分不损失信息（$\varphi=\varphi_1+\varphi_2$ 是等式）。这个技巧在算子分解、Jordan 分解、$L^p$ 空间的分解里反复出现：只要控制是「加法可分」的，泛函就能「按控制器拆开」。

---

**练习 16** 证明 Hahn–Banach 延拓定理的下述变体：设 $f$ 是实向量空间 $X$ 的子空间 $M$ 上的线性泛函，$\rho$ 是 $X$ 上的次线性泛函，且 $f(m)\le\rho(m)$ 对一切 $m\in M$。则存在 $X$ 上的线性泛函 $g$ 延拓 $f$ 且 $g(x)\le\rho(x)$ 对一切 $x$。

**分析。** 与定理 5.1.1 的 Step 2/3 完全同构，只是**单边**不等式使 $r_0$ 的可行区间变成一半，从而「可比性」的验证更短。关键是推出

$$
\sup_{u\in M}\{f(u)-\rho(u-x_0)\}\le\inf_{v\in M}\{\rho(v+x_0)-f(v)\},
$$

它的验证只用一次 $\rho$ 的次可加性：$f(u)+f(v)=f(u+v)\le\rho(u+v)\le\rho(u-x_0)+\rho(v+x_0)$。

**解答。** **第一步：单步延拓。** 设 $x_0\in X\setminus M$，$M_0=\operatorname{span}\{M,x_0\}$，延拓形如 $f_0(x+\alpha x_0)=f(x)+\alpha r_0$（$r_0$ 待定）。要求

$$
f(x)+\alpha r_0\le\rho(x+\alpha x_0),\qquad\forall\,x\in M,\ \alpha\in\mathbb R .\tag{5.2.3}
$$

- $\alpha>0$：除以 $\alpha$ 并令 $u=x/\alpha\in M$，得 $r_0\le\rho(u+x_0)-f(u)$。
- $\alpha<0$：记 $\beta=-\alpha>0$，除以负数变号，再令 $u=x/\beta\in M$ 与 $\rho(u-x_0)=\rho(-\beta x_0+x)/\beta$，得 $r_0\ge f(u)-\rho(u-x_0)$。
- $\alpha=0$：(5.2.3) 就是 $f(x)\le\rho(x)$，是假设。

故 (5.2.3) 等价于

$$
\sup_{u\in M}\bigl\{f(u)-\rho(u-x_0)\bigr\}\ \le\ r_0\ \le\ \inf_{v\in M}\bigl\{\rho(v+x_0)-f(v)\bigr\} .\tag{5.2.4}
$$

**第二步：区间非空。** 对任意 $u,v\in M$，

$$
f(u)+f(v)=f(u+v)\le\rho(u+v)=\rho\bigl((u-x_0)+(v+x_0)\bigr)\le\rho(u-x_0)+\rho(v+x_0) ,
$$

移项即 $f(u)-\rho(u-x_0)\le\rho(v+x_0)-f(v)$。左侧只含 $u$、右侧只含 $v$，故 (5.2.4) 成立。取任一 $r_0$ 落在其中，得 $f_0\le\rho$ 于 $M_0$。

**第三步：Zorn。** 令 $\mathcal S=\{(h,H):H\supseteq M$ 子空间，$h$ 在 $H$ 上线性，$h|_M=f$，$h\le\rho$ 于 $H\}$，按延拓偏序。链的上界构造与 17 篇 5.1.4 相同（$K=\bigcup H$，$k$ 由链上统一给出；$k\le\rho$ 逐点继承）。由 Zorn 取极大元 $(g,G)$；若 $G\ne X$，由第一步可再延一维，矛盾。故 $G=X$。$\square$

> **要点（单边 vs 双边）** 定理 5.1.1 要 $\lvert f\rvert\le\lVert\cdot\rVert$，是**双边**约束，所以 $r_0$ 的区间是「下界 $\le r_0\le$ 上界」两半都要验；本练习只要 $f\le\rho$，是**单边**约束，区间一半来自 $\alpha>0$、一半来自 $\alpha<0$，验证只用一次次可加性，比 17 篇 5.1.3 的 (5.1.5) 简单得多。两者本质相同：**HB 的全部内容是「$r_0$ 的可行集非空」，而这来自 $\rho$ 的次可加性。**

---

**练习 17** 证明练习 16 的 HB 变体蕴含定理 5.2.6。

**分析。** 定理 5.2.6 是「$\lvert f\rvert\le p$，$p$ 半范数，$X$ 可为复」；练习 16 是「$f\le\rho$，$\rho$ 次线性，实空间」。看起来要从「单边」跳到「双边」，似乎得对 $f$ 与 $-f$ 各延拓一次再拼起来。**实际上完全不用** —— 因为 $X$ 对取负封闭，而半范数对称。这是本题唯一需要想通的地方。

**解答。** **第一步：实情形。** 设 $X$ 是实空间，$p$ 是实半范数，$f$ 定义在 $M$ 上且 $\lvert f\rvert\le p$。则 $f(m)\le p(m)$ 对一切 $m\in M$，故练习 16 适用：存在实线性 $g$ 延拓 $f$，且

$$
g(x)\le p(x),\qquad\forall\,x\in X .\tag{5.2.5}
$$

**第二步：单边自动变双边。** 在 (5.2.5) 中把 $x$ 换成 $-x$：

$$
g(-x)\le p(-x)\iff -g(x)\le p(x),
$$

这里用了 $g$ 的线性（$g(-x)=-g(x)$）与 $p$ 的绝对齐性（$p(-x)=p(x)$）。与 (5.2.5) 合并即

$$
-p(x)\le g(x)\le p(x)\iff\lvert g(x)\rvert\le p(x),\qquad\forall\,x\in X .
$$

**这一步不需要对 $-f$ 再用一次练习 16**，也不需要「把两个延拓拼起来」—— 同一个 $g$ 自动满足双边估计，因为 $X$ 对取负封闭、$p$ 对称。

**第三步：复情形。** 设 $X$ 是复空间，$p$ 是复半范数。令 $u=\operatorname{Re}f$。则 $u$ 是 $M_{\mathbb R}$ 上的实线性泛函，且

$$
\lvert u(m)\rvert\le\lvert f(m)\rvert\le p(m),\qquad m\in M ,
$$

而 $p$ 限制在 $X_{\mathbb R}$ 上是次线性泛函（复半范数当然正齐、次可加）。由第一、二步得实线性 $v$ 延拓 $u$，$\lvert v\rvert\le p$ 于 $X$。令

$$
g(x)=v(x)-iv(ix),\qquad x\in X .
$$

由 17 篇 5.1.2 的验证，$g$ 复线性且 $g|_M=f$。最后取相位 $\omega$（$\lvert\omega\rvert=1$）使 $\lvert g(x)\rvert=\omega g(x)$，则 $\omega g(x)=g(\omega x)\in\mathbb R$，故

$$
\lvert g(x)\rvert=g(\omega x)=v(\omega x)\le p(\omega x)=p(x) .\qquad\square
$$

> **要点（单边版与双边版的差别只有一句话）** 练习 16 的陈述是单边的（$g\le\rho$），但**当 $\rho$ 对称时单边就等于双边**：$g\le\rho$ 与 $-g\le\rho$ 是同一个不等式在 $x$ 与 $-x$ 处的两次书写。
>
> 这也解释了为什么 17 篇 5.1.3 里的 (5.1.4) 长得像双边而练习 16 的 (5.2.4) 看起来像单边：**它们其实是同一个不等式**。17 篇用 $\lVert x+x_0\rVert$（对称），本练习用 $\rho(u\pm x_0)$（$\rho$ 次线性但可能不对称，所以只写一边）。一旦 $\rho=p$ 是半范数，两边就自动都有了。
>
> 换句话说：**HB 只有一种形式**，陈述的强弱完全取决于 $\rho$ 是否对称。

---

**练习 18** 举例：赋范空间 $X$ 与 $x^*\in X^*$、$\lVert x^*\rVert=1$，使 $\lvert x^*(x)\rvert<\lVert x\rVert$ 对一切 $x\ne0$。

**分析。** 与 17 篇练习 6 完全相同的题（教材重复排版了）。要找「范数不被任何点达到」的泛函。$c_0$ 上的加权求和是标准例子：$c_0$ 的向量趋于 $0$，不可能与常数列 $\equiv\lVert x\rVert$ 成比例，故加权平均**严格**小于上确界。

**解答。** 取 $X=c_0$（上确界范数），

$$
x^*(x)=\sum_{n\ge1}2^{-n}x_n,\qquad x=(x_n)\in c_0 .
$$

**$\lVert x^*\rVert=1$。** 上界：$\lvert x^*(x)\rvert\le\sum2^{-n}\lVert x\rVert_\infty=\lVert x\rVert_\infty$。下界：取 $x^{(N)}=(\underbrace{1,\dots,1}_{N},0,\dots)\in c_0$，$\lVert x^{(N)}\rVert=1$，$x^*(x^{(N)})=\sum_{n\le N}2^{-n}\to1$。故 $\lVert x^*\rVert=1$。

**严格不等式。** 设 $x\in c_0$、$x\ne0$，$M=\lVert x\rVert_\infty>0$。因 $x_n\to0$，集合 $\{n:\lvert x_n\rvert<M\}$ 无限（否则无限多 $n$ 使 $\lvert x_n\rvert=M$，与 $x_n\to0$ 矛盾）。于是

$$
\lvert x^*(x)\rvert\le\sum_{n\ge1}2^{-n}\lvert x_n\rvert<\sum_{n\ge1}2^{-n}M=M=\lVert x\rVert ,
$$

严格性来自：至少一个 $n$ 的系数 $2^{-n}>0$ 且 $\lvert x_n\rvert<M$。故 $\lvert x^*(x)\rvert<\lVert x\rVert$ 对一切 $x\ne0$。$\square$

> **补充（另一个例子）** $X=C[0,1]$、$x^*(x)=\int_0^{1/2}x-\int_{1/2}^1x$。$\lVert x^*\rVert=1$（$x\equiv1$ 达到 $1$），但等号要求 $x\equiv1$ 于 $[0,1/2]$、$x\equiv-1$ 于 $[1/2,1]$，在 $t=1/2$ 处不连续 —— 故对连续 $x$ 严格。两个例子的机制相同：**要达到范数，$x$ 必须在每个「有效点」上都取极值，而这些极值点拼起来不落在空间里**。

## 订正

1. **定义 5.2.2(a) 的「吸收」比通用定义强，教材未说明。** 教材要求「$\lvert\lambda\rvert>\lambda_0$ 时 $x\in\lambda V$ 对**一切** $\lambda$」，而通用定义只要求「存在某个 $\lambda>0$ 使 $x\in\lambda V$」。两者对**凸**集等价（用 $0\in V$ 与凸性可以把 $x\in\lambda_1V$ 推到 $x\in\lambda V$ 对一切 $\lambda>\lambda_1$），对非凸集可以不同 —— 练习 4 的集合就是例子。教材既没说明这个差别，又在练习 4 里用了弱定义，前后不一致。
2. **练习 4 的集合按教材定义并不吸收（题目有误）。** $A=\{x:\lvert x_1\rvert\le x_2^2\ \text{or}\ x_1=0,\lvert x_2\rvert\le1\}$，取 $x=(1,1)$ 则 $\lambda>1$ 时 $x\notin\lambda A$（$1/\lambda\le1/\lambda^2$ 要求 $\lambda\le1$）。要使 $A$ 吸收，不等号应为 $\lvert x_1\rvert\ge x_2^2$（此时竖线段封口恰好补上 $\xi=0$ 余下的射线），见练习 4 的完整讨论。
3. **引理 5.2.5 的第二个断言是错的（实质错误）。** 教材写 $V=\{\rho_V\le1\}$，但 $V$ 的前提是**开**，而证明里「$x/(1+\epsilon_n)\to x\in V$」把极限点当成了 $V$ 的内点，这只有 $V$ 闭时才成立。反例：$X=\mathbb R$、$V=(-1,1)$、$\rho_V(x)=\lvert x\rvert$，$\{\rho_V\le1\}=[-1,1]\ne V$。正确结论是 $V=\{\rho_V<1\}$ 与 $\overline{V}=\{\rho_V\le1\}$（正文 5.2.5 已重证）。
4. **引理 5.2.5 的证明第一步依赖 (5.2.1) 的左包含，而左包含需要 $V$ 凸。** 教材的陈述用的是「绝对凸」，够用；但证明里直接引用 (5.7) 时没说明「绝对凸 $\Rightarrow$ 凸」这一步。虽然练习 10 会证，但此处应点一句。
5. **引理 5.2.4 的假设漏了「吸收」。** 陈述说「Let $V$ be an absolutely convex set in $X$. Then …」，但 $\rho_V$ 只在 $V$ 吸收时才有定义。绝对凸集（例如 $\{0\}$ 或任意子空间）未必吸收。正文补上了「吸收」。
6. **引理 5.2.4 的证明被丢给读者（「Proof. Exercises.」），而它正是练习 9 的内容。** 这本身是可接受的编排，但 (5.2.1) 的左包含是本节最容易被误用的结论（练习 5 就是反例），放在正文里更合适 —— 正文已补全。
7. **定理 5.2.7 的证明只做了充分性，必要性未写。** 教材说「It suffices to verify the sufficiency」，但必要性（引理 5.2.1）恰恰是这条定理「$\iff$」的另一半，且不长。正文补上了。
8. **定理 5.2.7 的证明里「Take any $z_0$ in $X\setminus V$ with $\rho_V(z_0)\ne0$」需要解释存在性。** 若 $X\setminus V=\varnothing$（即 $V=X$），则 $U=X$，与 $U$ 真矛盾；故 $X\setminus V\ne\varnothing$。又由引理 5.2.5，$V=\{\rho_V<1\}$，故 $z_0\notin V$ 给 $\rho_V(z_0)\ge1>0$，条件自动满足。正文补了这两句。
9. **定理 5.2.7 的证明里「$\lvert f(\lambda z_0)\rvert=\lvert\lambda\rvert\rho_V(z_0)=\rho_V(\lambda z_0)$」是等式。** 教材写等式没问题（$\rho_V$ 绝对齐），但读者容易以为是笔误（应为 $\le$）。可注明「此处恰为等号，故 HB 的 $\le$ 条件成立」。
10. **注 5.2.2 之后「It is easy to see that a seminorm always assumes nonnegative values」需要一句理由。** 半范数的非负性来自 $\rho(x)+\rho(-x)\ge\rho(0)=0$ 与 $\rho(-x)=\rho(x)$，教材只说「easy」。正文补了。
11. **练习 18 与 5.1 练习 6 完全相同（重复排版）。** 教材两处都印了同一道题，答案也一样。这不是错误，但做题时不必做两遍。

## 下一步

5.2 造出了「用凸集控制泛函」的工具。5.3 立刻把它变成几何：**两个不交的凸集能不能被一张超平面分开？** 有了定理 5.2.7 与半范数版 HB，答案是「能，只要其中一个是开的」（定理 5.3.2），或者「一个紧、一个闭」（定理 5.3.4）。而 5.3 的练习题会证明：**分离定理与 HB 延拓定理是等价的** —— 两条路互为表里，没有哪条更基本。

---

系列：[[01-预备·Zorn引理与向量空间]] · [[02-度量空间与拓扑空间]] · [[03-拓扑向量空间]] · [[04-赋范空间]] · [[05-Banach空间]] · [[06-可分Banach空间]] · [[07-Banach空间·完备化与紧性]] · [[08-Hilbert空间·基本性质]] · [[09-Hilbert空间·最佳逼近]] · [[10-Hilbert空间·正交分解]] · [[11-Hilbert空间·正交基]] · [[12-连续线性算子·有界性与算子范数]] · [[13-连续线性算子·连续线性泛函与弱拓扑]] · [[14-连续线性算子·对偶空间的例子]] · [[15-连续线性算子·伴随算子]] · [[16-连续线性算子·投影算子]] · [[17-大定理·Hahn-Banach延拓定理]] · [[19-大定理·分离定理]] · [[20-大定理·一致有界原理]] · [[21-大定理·开映射与闭图像定理]]
