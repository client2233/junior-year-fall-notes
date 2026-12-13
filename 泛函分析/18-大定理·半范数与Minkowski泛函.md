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

![[fig-18-1-Minkowski泛函与超平面分离.png]]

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

> 本节练习题及解答已汇总至 [[23-习题汇总与解析（第4–5章：连续线性算子与四大定理）]]。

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
