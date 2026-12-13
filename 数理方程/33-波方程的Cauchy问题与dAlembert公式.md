# 33 波方程的Cauchy问题与dAlembert公式

> 系列：[[32-波方程的分离变量法]] · [[31-线性波方程的能量泛函与四种边值问题]] · [[26-Cauchy问题的唯一性与Tychonoff反例]]

[[32-波方程的分离变量法]] 解的是**有界区域 + 边值条件**的问题，办法是把解拆成驻波。这一篇换成**全空间 + 只有初值**：没有边界，驻波展开无从谈起，但换来一个更强的结论——**解可以用初值写成一个显式积分**（d'Alembert 公式）。

全篇的三块内容是递进的：

1. **时间反演不变**（§33.2）：波方程的"正向"与"反向"都是方程。这一条立刻把 [[26-Cauchy问题的唯一性与Tychonoff反例]] 那整套倒向唯一性的麻烦**全部取消**。
2. **局部能量守恒**（§33.3）：能量不只整体守恒，还能按光锥切片守恒。这是唯一性证明的关键。
3. **d'Alembert 公式**（§33.5–33.6）：一维的显式解。它把"波速 = 1"这件事变成"信息沿特征线以速度 1 搬运"。

---

## 33.1 Cauchy 问题

$$
\begin{cases}
\dfrac{\partial^2u}{\partial t^2}=\Delta u, & (x,t)\in\mathbb R^n\times(0,+\infty),\\[4pt]
u(x,0)=\varphi(x),\quad u_t(x,0)=\psi(x), & x\in\mathbb R^n.
\end{cases}
\tag{33.1}
$$

与有界区域的区别只有一处：**没有边界条件**。但这一点改变了一切——

- 没有边界，就没有 $\int_{\partial\Omega}$ 这一项，[[31-线性波方程的能量泛函与四种边值问题]] 的 (31.1) 变成 $\frac{d}{dt}E=0$（整体能量严格守恒）；
- 没有边界，就不能用特征函数展开（$\mathbb R^n$ 上 $-\Delta$ 只有连续谱）；
- 没有边界，**局部性**成为唯一的工具：$t$ 时刻的信息只能来自光锥内的初值。

---

## 33.2 时间反演不变性

**命题 33.2.1.** 线性波方程关于时间反演不变。

**证明.** 若 $u$ 是 (33.1) 在 $\mathbb R^n\times[t_0,T]$ 上的解，令 $v(x,t)=u(x,T-t)$，则

$$
v_t(x,t)=-u_t(x,T-t),\qquad v_{tt}(x,t)=u_{tt}(x,T-t)=\Delta u(x,T-t)=\Delta v(x,t).
$$

故 $v$ 在 $\mathbb R^n\times[0,T-t_0]$ 上解同一个方程。$\square$

**这一条的价值远超它的证明长度。** 对比 [[28-热方程的能量方法与倒向唯一性]]：

| | 热方程 | 波方程 |
|---|---|---|
| 时间反演 | **不是解**（$e^{(T-t)\Delta}$ 反向是 $e^{-\Delta(T-t)}$，无界放大） | **是解**（命题 33.2.1） |
| 倒向唯一性 | 需要额外论证：$e=\int w^2$ 的 log 凸性，$(e')^2\le ee''$ | **免费**：反演后直接是一个正向 Cauchy 问题 |
| 倒向稳定性 | 极差（Hölder 型，$\lVert u(0)\rVert\lesssim\lVert u(T)\rVert^\theta$） | **与正向相同**（能量守恒，等距） |
| 数学根源 | $e^{t\Delta}$ 是压缩半群，$t>0$ 不可逆 | $e^{\pm it\sqrt{-\Delta}}$ 是**酉群**，处处可逆 |

**第三行是最容易被忽略的**：波方程的倒向问题不仅唯一，而且**稳定**。给定 $u(\cdot,T)$ 与 $u_t(\cdot,T)$，反解 $u(\cdot,0)$ 就是把 $T$ 时刻的数据当成初值再正向演化一次（差一个 $-u_t$ 的符号），稳定性与正向完全一样。热方程反过来：数据里任何高频噪声都会被放大 $e^{\lambda T}$ 倍。

所以"倒向唯一性"这件事，热方程要费一篇的力气（[[28-热方程的能量方法与倒向唯一性]]），波方程一句话。**同样的提问，答案的困难程度差了一个数量级，原因是方程的时间可逆性，不是技巧。**

> **物理理解**（讲稿给了，但只是形象说法）：石子落水，波向四周扩散；若在水体四周施力使水体向中心汇聚，就能"倒放"这个过程。**注意这只是"可以倒放"，不代表倒放容易**——真实流体的倒放需要精确到每一个质点的反向速度，稍有偏差就散了。数学上之所以能够精确倒放，是因为线性波方程没有耗散、没有非线性、没有奇异。
>
> **补充**：一旦加上阻尼（$u_{tt}+\gamma u_t=\Delta u$，$\gamma>0$），时间反演立刻失效（$-\gamma u_t$ 变号），倒向问题重新变得病态。**可逆性是"无耗散"的等价说法。**

---

## 33.3 局部能量守恒

整体能量 $\frac12\int_{\mathbb R^n}(u_t^2+\lvert\nabla u\rvert^2)$ 守恒，但这对唯一性没用——要用它证明 $w\equiv0$，需要"某处能量为零 ⟹ 处处为零"，而整体能量没有任何局部信息。

所以要把能量装进**随波扩张的球**里。取 $x_0\in\mathbb R^n$、$r>0$，令

$$
E(t):=\frac12\int_{B_{r+t}(x_0)}\left[\left(\frac{\partial u}{\partial t}\right)^2+\lvert\nabla u\rvert^2\right]dx.
\tag{33.2}
$$

球半径以速度 $1$ 增长——**正好是波速**。这是全篇的核心选择：只有速度取 $1$，扩张的边界才恰好"追上"从 $B_r(x_0)$ 出发的波前。

**命题 33.3.1（局部能量守恒）.** 对 (33.2) 有

$$
\frac{d}{dt}E(t)=\frac12\int_{\partial B_{r+t}(x_0)}\left\lvert u_t\vec\nu+\nabla u\right\rvert^2d\sigma_x.
\tag{33.3}
$$

**证明.** 区域在动，Leibniz 法则给两项——被积函数的变化与边界的移动：

$$
\frac{d}{dt}E(t)=\int_{B_{r+t}(x_0)}\left(u_tu_{tt}+\langle\nabla u,\nabla u_t\rangle\right)dx
+\frac12\int_{\partial B_{r+t}(x_0)}\left(u_t^2+\lvert\nabla u\rvert^2\right)d\sigma_x.
$$

（第二项来自边界以速度 $1$ 沿外法向移动，见下方补注。）

第一项按 [[31-线性波方程的能量泛函与四种边值问题]] 的算法分部积分：

$$
\int_{B_{r+t}}u_t\left(u_{tt}-\Delta u\right)dx+\int_{\partial B_{r+t}}u_t\frac{\partial u}{\partial\nu}\,d\sigma_x
=\int_{\partial B_{r+t}}u_t\frac{\partial u}{\partial\nu}\,d\sigma_x,
$$

体内项因 $u_{tt}=\Delta u$ 为零。合并：

$$
\frac{d}{dt}E(t)=\int_{\partial B_{r+t}}\left[u_t\frac{\partial u}{\partial\nu}+\frac12\left(u_t^2+\lvert\nabla u\rvert^2\right)\right]d\sigma_x.
$$

**代数关键一步**：注意 $\frac{\partial u}{\partial\nu}=\langle\nabla u,\vec\nu\rangle$，于是

$$
\frac12\left\lvert u_t\vec\nu+\nabla u\right\rvert^2
=\frac12\left(u_t^2+\lvert\nabla u\rvert^2+2u_t\langle\vec\nu,\nabla u\rangle\right)
=\frac12\left(u_t^2+\lvert\nabla u\rvert^2\right)+u_t\frac{\partial u}{\partial\nu}.
$$

代回即得 (33.3)。$\square$

> **这个平方形式不是巧合。** $\frac12\lvert u_t\vec\nu+\nabla u\rvert^2$ 是"沿法向的**外向**特征组合"的模平方。若球向内收缩（§33.4），同一计算给出 $\frac12\lvert u_t\vec\nu-\nabla u\rvert^2$——**内向**组合。两式的对称性正是"波只沿 ±法向以速度 1 传播"的代数表现。

**推论（局域守恒量）.** 定义

$$
F(t):=\frac12\int_0^t\int_{\partial B_{r+s}(x_0)}\left\lvert u_s\vec\nu+\nabla u\right\rvert^2d\sigma_xds,
\tag{33.4}
$$

则 (33.3) 就是 $\frac{d}{dt}\left[E(t)-F(t)\right]=0$，即

$$
E(t)-F(t)=E(0),\qquad t\ge0.
\tag{33.5}
$$

**读法**：$E(t)$ 是 $t$ 时刻球 $B_{r+t}$ 内的总能量；$F(t)$ 是从 $0$ 到 $t$ 通过**移动的边界**流出去的能量。$E-F$ 守恒——这不是"总能量守恒"（球在膨胀，总量会变），而是"球内能量 + 流出能量 = 常数"。这是严格的**局域**能量收支。

**补注：Leibniz 法则对移动区域的写法。** 设 $\Omega(t)=\{x:\lvert x-x_0\rvert<r(t)\}$，边界法向速度 $v_\nu=\dot r(t)$，则

$$
\frac{d}{dt}\int_{\Omega(t)}h\,dx=\int_{\Omega(t)}\partial_th\,dx+\int_{\partial\Omega(t)}h\,v_\nu\,d\sigma_x.
$$

这里 $r(t)=r+t$，$v_\nu=+1$，故 (33.3) 的第二项系数是 $+\frac12$。若 $r(t)=r-t$，$v_\nu=-1$，系数变 $-\frac12$。**符号全看边界朝向哪边动**，不要凭记忆写。

---

## 33.4 唯一性

**命题 33.4.1.** (33.1) 的经典解若存在，则唯一。

**证明.** 设 $u_1,u_2$ 是两个解，$w=u_1-u_2$。则

$$
w_{tt}=\Delta w,\qquad w(x,0)=w_t(x,0)=0.
$$

**第一步：用收缩球，把能量挤到零。** 取 $x_0\in\mathbb R^n$、$r>0$，在 $B_{r-t}(x_0)$ 上定义

$$
E(t):=\frac12\int_{B_{r-t}(x_0)}\left(w_t^2+\lvert\nabla w\rvert^2\right)dx,\qquad 0\le t<r.
$$

重复 §33.3 的计算，唯一的差别是边界速度 $v_\nu=-1$：

$$
\frac{d}{dt}E(t)=\int_{\partial B_{r-t}}\left[w_t\frac{\partial w}{\partial\nu}-\frac12\left(w_t^2+\lvert\nabla w\rvert^2\right)\right]d\sigma_x
=-\frac12\int_{\partial B_{r-t}}\left\lvert w_t\vec\nu-\nabla w\right\rvert^2d\sigma_x.
$$

令

$$
F(t):=-\frac12\int_0^t\int_{\partial B_{r-s}(x_0)}\left\lvert w_s\vec\nu-\nabla w\right\rvert^2d\sigma_xds\le0.
$$

则 $\frac{d}{dt}\left[E(t)-F(t)\right]=0$，即 $E(t)-F(t)=E(0)$。而 $w$ 的初值全为零，故

$$
E(0)=\frac12\int_{B_r(x_0)}\left(w_t(x,0)^2+\lvert\nabla w(x,0)\rvert^2\right)dx=0.
$$

于是 $E(t)=F(t)\le0$。又 $E(t)\ge0$，故 $E(t)\equiv0$，$0\le t<r$。

**第二步：从"球上为零"到"处处为零"。** 固定任意 $(x,t)\in\mathbb R^n\times(0,\infty)$，取 $x_0=x$、$r>t$，则 $x\in B_{r-t}(x_0)$，故

$$
w_t(x,t)=0,\qquad\nabla w(x,t)=0.
$$

由 $(x,t)$ 任意，$\nabla w\equiv0$、$w_t\equiv0$。$\nabla w\equiv0$ 在 $\mathbb R^n$（连通）上给 $w\equiv c$（常数，可依赖 $t$）；$w_t\equiv0$ 给 $c$ 为常数；再由 $w(\cdot,0)=0$ 得 $c=0$。故 $w\equiv0$。$\square$

**为什么必须用收缩球、而不是扩张球？** 因为要证明"未来"为零，得从现在往前追溯。扩张球 $B_{r+t}$ 装的是**越来越多**的信息，$E$ 只增不减；收缩球 $B_{r-t}$ 装的是**越来越少**的信息，$t\to r$ 时球缩成一点——能量被挤到零。**方向选对了，符号就对了，结论才出来。**

这也解释了 $F\le0$ 的作用：$E=F\le0$ 才是"挤到零"；若 $F$ 是正的不减量，$E=F$ 只能说明"能量全流走了"，还得另证流走的部分不再回来。**收缩球的 $F$ 恒非正，这一步省掉了。**

> **补充（有限传播速度）**：命题 33.4.1 的证明里，"取 $r>t$、$x_0=x$"这一步隐含了**信息传播速度有限且等于 1**。它的一般形式是：$u(x,t)$ 只依赖于 $\varphi,\psi$ 在 $\overline{B_t(x)}$ 上的值和 $f$ 在锥 $\{(y,\tau):0\le\tau\le t,\ \lvert y-x\rvert\le t-\tau\}$ 上的值。
>
> 这个结论在 §33.6 的 d'Alembert 公式里可以直接看到（积分区间就是 $[x-t,x+t]$），但对 $n\ge2$ 没有初等公式，唯一性证明反而是最省力的路线。**这是"局部能量法"的真正用途：不是算解，是证明"远处的初值影响不到这里"。**

---

## 33.5 线性波算子与齐次化

把"初速度 $\psi$ 产生的解"单独提出来，定义算子

$$
S(t):C^0(\mathbb R^n)\longrightarrow C^{?}(\mathbb R^n),\qquad \psi\longmapsto u(\cdot,t),
\tag{33.6}
$$

其中 $u$ 解

$$
\begin{cases}
u_{tt}-\Delta u=0, & (x,t)\in\mathbb R^n\times(0,+\infty),\\
u(x,0)=0,\quad u_t(x,0)=\psi(x), & x\in\mathbb R^n.
\end{cases}
$$

**值域里的"?"值得说明。** 讲稿沿用手稿留了个问号，答案依赖维数与 $\psi$ 的光滑度：

- 一维：$S(t)\psi(x)=\frac12\int_{x-t}^{x+t}\psi(y)dy$（§33.6），故 $\psi\in C^k\Rightarrow S(t)\psi\in C^{k+1}$；
- $n$ 维：光滑性由 Huygens 原理控制。$n$ 为奇数（$n\ge3$）时强 Huygens 成立（波前之后严格为零），$S(t)\psi$ 与 $\psi$ 同阶光滑；$n$ 为偶数时有"尾迹"，光滑性损失一阶。

**所以"?"不是一个固定的 $C^k$。** 写笔记时不必强行填，但要记住：**一维是 +1 阶，这是 d'Alembert 公式的直接后果。**

由解的唯一性（命题 33.4.1），$S(t)$ 良定义。

**命题 33.5.1.** 令 $v(x,t)=\partial_t\left(S(t)[\psi]\right)(x)$，则 $v$ 解

$$
\begin{cases}
v_{tt}=\Delta v, & (x,t)\in\mathbb R^n\times(0,+\infty),\\
v(x,0)=\psi(x),\quad v_t(x,0)=0, & x\in\mathbb R^n.
\end{cases}
$$

**证明.** 记 $u=S(t)\psi$，则 $u_{tt}=\Delta u$、$u(\cdot,0)=0$、$u_t(\cdot,0)=\psi$。于是

$$
v(x,0)=\partial_t\left(S(t)\psi\right)\big|_{t=0}=u_t(x,0)=\psi(x),
$$

$$
v_t(x,0)=\partial_t^2\left(S(t)\psi\right)\big|_{t=0}=u_{tt}(x,0)=\Delta u(x,0)=\Delta\left(S(0)\psi\right)=0,
$$

且 $v_{tt}=\partial_t^3u=\partial_t\Delta u=\Delta v$。$\square$

**这条命题的意思是**：$S(t)$ 只管初速度；初位移的解是 $\partial_tS(t)$。两者差一个时间导数，正如 §33.6 里 $\frac12\int$ 与 $\frac12[\varphi(x+t)+\varphi(x-t)]$ 的关系。

**齐次化原理.** 与热方程完全平行（[[20-Duhamel原理与齐次化]]），令

$$
u(x,t)=\int_0^tS(t-\tau)\left[f(\cdot,\tau)\right](x)\,d\tau,
\tag{33.7}
$$

则 $u$ 满足 $u_{tt}-\Delta u=f$、$u(\cdot,0)=u_t(\cdot,0)=0$。

**验证**与 [[32-波方程的分离变量法]] §32.8 逐字相同（那里是抽象算子，这里是具体算子），差别只在 $S$ 是传播算子而非半群。

---

## 33.6 一维 Cauchy 问题与 d'Alembert 公式

### 33.6.1 特征坐标

先看只有初速度的情形：

$$
\begin{cases}
u_{tt}=u_{xx}, & (x,t)\in\mathbb R\times(0,+\infty),\\
u(x,0)=0,\quad u_t(x,0)=\psi(x), & x\in\mathbb R.
\end{cases}
\tag{33.8}
$$

**关键观察是算子分解**：

$$
\partial_t^2-\partial_x^2=(\partial_t+\partial_x)(\partial_t-\partial_x).
\tag{33.9}
$$

（直接展开：$\partial_t^2-\partial_t\partial_x+\partial_x\partial_t-\partial_x^2=\partial_t^2-\partial_x^2$，两个混合项抵消——因为它们可交换。）

沿**特征方向**换坐标：

$$
\xi=x+t,\qquad\eta=x-t.
$$

此时 $\partial_t=\partial_\xi-\partial_\eta$、$\partial_x=\partial_\xi+\partial_\eta$，于是

$$
\partial_t+\partial_x=2\partial_\xi,\qquad\partial_t-\partial_x=-2\partial_\eta.
$$

代回 (33.9)：

$$
-4\,\partial_\xi\partial_\eta u=0\quad\Longleftrightarrow\quad u_{\xi\eta}=0.
\tag{33.10}
$$

**这就把二阶方程拆成了两个一阶方程。** $u_{\xi\eta}=0$ 的通解立刻可写：

$$
u=F(\xi)+G(\eta)=F(x+t)+G(x-t).
\tag{33.11}
$$

$F$ 沿着 $x-t=\text{const}$ 不变（向右传播，速度 $1$），$G$ 沿着 $x+t=\text{const}$ 不变（向左传播，速度 $1$）。**波的"双程"结构与"速度 1"在这一步同时出现。**

### 33.6.2 定出 $F,G$

由 $u(x,0)=0$：对任意 $x$，$F(x)+G(x)=0$，故 $G=-F$。于是

$$
u(x,t)=F(x+t)-F(x-t)=\int_{x-t}^{x+t}F'(y)\,dy.
$$

由 $u_t(x,0)=\psi(x)$：

$$
u_t=F'(x+t)+F'(x-t)\ \Longrightarrow\ u_t(x,0)=2F'(x)=\psi(x),
$$

故 $F'(y)=\frac12\psi(y)$。代入：

$$
u(x,t)=S(t)[\psi](x)=\frac12\int_{x-t}^{x+t}\psi(y)\,dy.
\tag{33.12}
$$

**解的表达式就是一个滑动平均。** 这不是"抹平"（热方程的 $e^{t\Delta}$ 才抹平），而是"把初值取平均后原样搬走"——区间长度固定为 $2t$，不衰减。

### 33.6.3 只有初位移的情形

$$
\begin{cases}
u_{tt}=u_{xx},\\
u(x,0)=\varphi(x),\quad u_t(x,0)=0.
\end{cases}
$$

由命题 33.5.1，解是 $\partial_t\left(S(t)[\varphi]\right)$。用 (33.12) 对 $t$ 求导（上限 $x+t$、下限 $x-t$ 各贡献一项）：

$$
u(x,t)=\frac{\partial}{\partial t}\left[\frac12\int_{x-t}^{x+t}\varphi(y)dy\right]
=\frac12\left[\varphi(x+t)+\varphi(x-t)\right].
\tag{33.13}
$$

### 33.6.4 合成与 d'Alembert 公式

**定理 33.6.1（d'Alembert 公式）.** 设 $\varphi\in C^2(\mathbb R)$、$\psi\in C^1(\mathbb R)$、$f\in C^1(\mathbb R\times(0,\infty))$。则

$$
\begin{cases}
u_{tt}-u_{xx}=f, & (x,t)\in\mathbb R\times(0,+\infty),\\
u(x,0)=\varphi(x),\quad u_t(x,0)=\psi(x), & x\in\mathbb R
\end{cases}
\tag{33.14}
$$

存在唯一经典解，且对 $(x,t)\in\mathbb R\times(0,+\infty)$，

$$
u(x,t)=\frac12\left[\varphi(x+t)+\varphi(x-t)\right]
+\frac12\int_{x-t}^{x+t}\psi(y)\,dy
+\frac12\int_0^t\int_{x-(t-\tau)}^{x+(t-\tau)}f(y,\tau)\,dy\,d\tau.
\tag{33.15}
$$

三项分别是初位移、初速度、外力（由 (33.7) 与 (33.12) 合成）。

**验算一例**：取 $\varphi=\psi=0$、$f\equiv1$。则

$$
u(x,t)=\frac12\int_0^t\int_{x-(t-\tau)}^{x+(t-\tau)}1\,dy\,d\tau
=\int_0^t(t-\tau)\,d\tau=\frac{t^2}{2}.
$$

检查：$u_{tt}=1$，$\Delta u=u_{xx}=0$，故 $u_{tt}-u_{xx}=1=f$ ✓；$u(x,0)=0$、$u_t(x,0)=t|_{t=0}=0$ ✓。

**验算第二例**：取 $\varphi(x)=x^2$、$\psi=0$、$f=0$。则

$$
u=\frac12\left[(x+t)^2+(x-t)^2\right]=x^2+t^2.
$$

检查：$u_{tt}=2=u_{xx}$ ✓，$u(x,0)=x^2$ ✓，$u_t(x,0)=0$ ✓。

> **这两个验算值得记住**：$f\equiv1$ 的答案是 $\frac{t^2}{2}$（与 $x$ 无关），$\varphi=x^2$ 的答案是 $x^2+t^2$。它们都能在不动笔的情况下口算核对，是检查公式系数有没有抄错的最快办法。

### 33.6.5 依赖区间、影响区域与有限传播速度

(33.15) 把"谁影响谁"写得一清二楚：

- **依赖区间**：$u(x,t)$ 只依赖 $\varphi,\psi$ 在 $[x-t,x+t]$ 上、以及 $f$ 在三角形 $\{(y,\tau):0\le\tau\le t,\ \lvert y-x\rvert\le t-\tau\}$ 上的值。区间长度 $2t$——**随时间线性扩大，斜率为 $1$**。
- **影响区域**：初值在 $x_0$ 处的扰动，在 $t$ 时刻只影响 $\lvert x-x_0\rvert\le t$。这就是**光锥**。
- **有限传播速度**：扰动速度为 $1$，不能更快。这是双曲方程的定义性特征。

**这三句话在 $n\ge2$ 时不能靠公式读出**（没有初等公式），只能靠 §33.4 的能量法证明。所以：

> **一维看公式，$n$ 维看能量。** 这是本课所有双曲问题的方法分工。

**顺带回答 [[32-波方程的分离变量法]] §32.6 留下的问题**：那里三角初位移的例题，用奇延拓 + 周期 $2$ 后正是 (33.13) 的形式，折角沿 $x\pm t=\text{const}$ 传播，与本节"沿特征线搬运"完全一致。

---

![[fig-22-1-三类方程特征对比：Poisson、热核与波方程.png]]

## 订正

1. **§二 命题 2（局部能量守恒）只写 $\frac{d}{dt}\left[E(t)-F(t)\right]=0$，没说等于 $E(0)$。** 由 $\frac{d}{dt}(\cdot)=0$ 只能推出 $\cdot$ 为常数，常数是 $E(0)-F(0)=E(0)$。命题 3 里对 $w$ 用 $E(0)=0$ 是对的（$w$ 零初值），但命题 2 里若直接写 $E(t)-F(t)=0$，对一般的 $u$ 就错了。§33.3 的 (33.5) 已写全。

2. **§二 命题 2 的 $E(t)$ 定在 $B_{r+t}(x_0)$ 上，但没说明"球半径增速必须等于波速"。** 这里方程已归一化成 $u_{tt}=\Delta u$，波速为 $1$，所以 $r+t$ 对。若方程是 $u_{tt}=c^2\Delta u$，球半径必须写成 $r+ct$，否则 (33.3) 不成立（边界的 $v_\nu$ 与特征速度不匹配，$\lvert u_t\vec\nu+\nabla u\rvert^2$ 凑不出来）。**这是一个只靠"抄公式"极容易错的地方。**

3. **§二 命题 2 的证明第二行"$\frac12\int_{\partial B_{r+t}}(u_t^2+\lvert\nabla u\rvert^2)$"没有交代来历。** 它来自 Leibniz 对移动区域的求导，系数 $\frac12$ 是被积函数自带、边界速度 $v_\nu=+1$。讲稿把它和前一项并排写，看不出谁是"体积项"谁是"边界项"。§33.3 的补注已单列。

4. **§二 命题 3（唯一性）用了收缩球，但没说明为什么不能也用扩张球。** 两处 $F$ 的符号相反：扩张球的 $F\ge0$（流出能量），收缩球的 $F\le0$（"流入"其实是前任时刻欠下的账）。收缩球才能得 $E=F\le0$，一步挤到零；扩张球只能得 $E=E(0)+F\ge0$，什么都推不出来。§33.4 已补。

5. **§三 的 $S(t):C(\mathbb R^n)\to C^{?}(\mathbb R^n)$ 留了个问号，没给答案。** 讲稿注明"沿用手稿"，但这个问号不是无法回答：一维时 $\psi\in C^k\Rightarrow S(t)\psi\in C^{k+1}$（因 $S(t)\psi=\frac12\int_{x-t}^{x+t}\psi$，求导给两个端点值）；$n\ge3$ 奇数维有强 Huygens，光滑性不损失；$n$ 偶数维有尾迹，损失一阶。**至少一维那半是可以写死的。** §33.5 已补。

6. **§四 (1) 的 $\partial_t+\partial_x=2\partial_\xi$、$\partial_t-\partial_x=-2\partial_\eta$ 没给 $\xi,\eta$ 与 $x,t$ 的对应关系就用了。** 具体是 $\xi=x+t$、$\eta=x-t$，于是 $\partial_t=\partial_\xi-\partial_\eta$、$\partial_x=\partial_\xi+\partial_\eta$，才有那两个式子。少了这一步，读者无法自己复现；而且若把 $\xi,\eta$ 的顺序写反（$\xi=x-t$），符号会整体错。

7. **§四 (2) 由 $u(x,0)=0$ 推 $F(x)+G(x)=0$ 后直接写 $G(x-t)=-F(x-t)$，跳了"$G$ 与 $F$ 的自变量可任意取值"。** 这一句用到 $u(x,0)=0$ 对**所有** $x\in\mathbb R$ 成立，所以对任意 $y=x-t$ 都成立，$G(y)=-F(y)$。若只在 $[0,L]$ 上给初值（有界弦），这一步不成立，必须改用奇延拓——这正是 [[32-波方程的分离变量法]] §32.6 的做法。

8. **§四 定理给出 $f\in C^1$，但没说明"为什么非齐次项只要求 $C^1$ 而非 $C^2$"。** 看 (33.15) 第三项：被积函数是 $f$ 本身，没有它的导数；$u_{tt}$ 的存在只需 $f\in C^1$（求导时 $f$ 与积分限的 $t$ 都要可微）。**光滑性要求由"出现在积分里的对象"决定，不由方程阶数决定**——这是波方程与热方程共同的规律，但两处要求的阶数不同（热方程的非齐次项 $f\in C^0$ 就够，见 [[20-Duhamel原理与齐次化]]）。

---

系列：[[32-波方程的分离变量法]] · [[31-线性波方程的能量泛函与四种边值问题]] · [[26-Cauchy问题的唯一性与Tychonoff反例]]
