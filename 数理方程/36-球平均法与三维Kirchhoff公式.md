# 36 球平均法与三维Kirchhoff公式

> 系列：[[35-dAlembert公式的分解证明与半无界弦]] · [[33-波方程的Cauchy问题与dAlembert公式]] · [[31-线性波方程的能量泛函与四种边值问题]]

一维有 d'Alembert 公式，靠的是**特征坐标** $\xi=x+t$、$\eta=x-t$ 把方程拆成 $u_{\xi\eta}=0$。$n\ge2$ 时这条路走不通：$\partial_t^2-\Delta$ 不能分解成两个实的一阶算子，也没有"通解"。

但还有另一条路，而且更通用 —— **把 $n$ 维问题压回一维**：

> 不去求 $u(x,t)$ 本身，先求它在球面 $\partial B_\rho(x)$ 上的**平均值** $M_u(\rho,t;x)$。这个平均值作为 $(\rho,t)$ 的函数，满足一个**一维**的方程。解出来，再令 $\rho\to0$ 取回 $u$。

这条路叫**球平均法**（method of spherical means），是 Stokes 1886 年给出的。它给出三维的 Kirchhoff 公式，也是 [[37-二维波方程与降维法]] 的降维法的起点。

先花两节把 $c^2$ 去掉、把 $S(t)$ 的正则性说清楚 —— 这两件事讲稿放在球平均法之前，不是闲笔。

---

## 36.1 先去掉 $c^2$

一般的 Cauchy 问题

$$
\begin{cases}
u_{tt}-c^2\Delta u=f(x,t), & (x,t)\in\mathbb R^n\times(0,\infty),\\
u(x,0)=\varphi(x),\quad u_t(x,0)=\psi(x), & x\in\mathbb R^n
\end{cases}
\tag{36.1}
$$

可以整体缩放时间。令

$$
\hat t:=ct,\qquad U(x,\hat t):=u(x,\hat t/c).
$$

则 $u_t=cU_{\hat t}$、$u_{tt}=c^2U_{\hat t\hat t}$，代入 (36.1)：

$$
c^2U_{\hat t\hat t}-c^2\Delta U=f(x,\hat t/c)
\ \Longrightarrow\
U_{\hat t\hat t}-\Delta U=c^{-2}f(x,\hat t/c),
$$

$$
U(x,0)=\varphi(x),\qquad U_{\hat t}(x,0)=\frac{1}{c}u_t(x,0)=\frac{\psi(x)}{c}.
$$

**结论**：波速 $c$ 只通过三件事出现 —— 源项乘 $c^{-2}$、初速度乘 $c^{-1}$、时间刻度乘 $c$。所以在证明公式时**一律取 $c=1$**，最后把 $t$ 换成 $ct$ 即可。

> 这解释了为什么 Kirchhoff 公式里所有积分都定在"半径 $=t$ 的球面"上：半径就是 $ct$，$c=1$ 时等于 $t$。换成 $c\ne1$，球面半径要写 $ct$，公式里所有 $t$ 也要跟着换 —— 与 [[33-波方程的Cauchy问题与dAlembert公式]] 订正 2 里"球的扩张速度必须等于波速"是同一件事。

**三个子问题**（与 [[35-dAlembert公式的分解证明与半无界弦]] §35.1 同构）：

$$
\text{(I)}\begin{cases}u_{tt}-\Delta u=f,\\ u(\cdot,0)=u_t(\cdot,0)=0,\end{cases}\qquad
\text{(II)}\begin{cases}u_{tt}-\Delta u=0,\\ u(\cdot,0)=\varphi,\ u_t(\cdot,0)=0,\end{cases}\qquad
\text{(III)}\begin{cases}u_{tt}-\Delta u=0,\\ u(\cdot,0)=0,\ u_t(\cdot,0)=\psi.\end{cases}
$$

依赖关系也相同：**(III) 是砖**，(II) $=(\text{解 III 但初速度取 }\varphi\text{ 的那个})_t$，(I) 靠齐次化。所以只需解 (III)。

---

## 36.2 波算子 $S(t)$ 与它的正则性

由解的唯一性（[[33-波方程的Cauchy问题与dAlembert公式]] §33.4），可以定义波算子

$$
S(t):C(\mathbb R^n)\longrightarrow C^{?}(\mathbb R^n),\qquad \psi\longmapsto u(\cdot,t),
\tag{36.2}
$$

其中 $u$ 解 (III)。

**值域里的"?"是这一节要回答的。** 讲稿给的说法是：

> 关于 $S(t)[\psi]$ 的正则性，不同于 Laplace 方程与热方程的梯度估计，**连续的初值只会带来连续的解函数** $u(x,t)$。

这句话的意思是：**波方程没有平滑效应**。热方程 $\psi\in C^0$（甚至 $L^2$）在任意 $t>0$ 立刻给出 $C^\infty$ 解（[[25-热方程的梯度估计与Harnack不等式]] 的梯度估计就是这个平滑性的定量版）；波方程不给。**波只搬运，不抹平。**

但"连续的初值只给连续的解"这句要按维数修：

| 维数 | $\psi\in C^0$ 时 $u(\cdot,t)$ 的正则性 | 原因 |
|---|---|---|
| $n=1$ | $C^1$（**提升一阶**） | $u=\frac12\int_{x-t}^{x+t}\psi$，求导给两个端点值 |
| $n=2$ | $C^0$，且 $u_t$ 还需要 $\psi\in C^1$（**更差**） | Poisson 公式含权 $\frac{1}{\sqrt{t^2-r^2}}$，$\partial_t$ 使奇性从 $-\frac12$ 阶变 $-\frac32$ 阶，不再可积 |
| $n=3$ | $C^0$（**恰好不提升**） | $u=tM_\psi(t;x)=\frac{t}{\lvert\partial B_t\rvert}\int_{\partial B_t}\psi$，球面积分不损失光滑性 |

所以讲稿那句话在 **$n=3$ 精确成立**，一维要改、二维更弱。而这三个差别不是技术细节 —— **它的根源是 Huygens 原理**，见 §36.7 与 [[37-二维波方程与降维法]]。

> **判据**：想判断"某个方程有没有平滑效应"，看它的基本解。热核 $G_t\sim e^{-|x|^2/4t}$ 是**光滑有界的概率密度**（卷积必抹平）；波的基本解是**δ 函数沿特征线**（$\partial_t$ 作用于球面测度），卷积不抹平。**"抹不抹平"看基本解是函数还是测度。**

`补充`：$S(t)$ 的算子性质也值得记 —— 它是**酉群**（在 $H^1\times L^2$ 上保范数），所以 $\lVert S(t)\psi\rVert$ 不衰减（对照 [[27-热半群理论]] 的 $e^{t\Delta}$ 是压缩半群）。**正则性不提升与范数不衰减，是同一件事的两个表现：都没有"遗忘机制"。**

---

## 36.3 球平均函数

固定 $(x,t)$，记 $\partial B_\rho(x)$ 为以 $x$ 为心、半径 $\rho$ 的球面，$|\partial B_\rho(x)|$ 为其面积。定义

$$
M_u(\rho,t;x):=\frac{1}{|\partial B_\rho(x)|}\int_{\partial B_\rho(x)}u(y,t)\,d\sigma_y,
\qquad
M_\psi(\rho;x):=\frac{1}{|\partial B_\rho(x)|}\int_{\partial B_\rho(x)}\psi(y)\,d\sigma_y .
\tag{36.3}
$$

由球面平均的连续性，

$$
\lim_{\rho\to0^+}M_u(\rho,t;x)=u(x,t),\qquad \lim_{\rho\to0^+}M_\psi(\rho;x)=\psi(x)
\tag{36.4}
$$

**逐点成立**（$u(\cdot,t)$、$\psi$ 连续即可）。

**注意 $\rho$ 与 $t$ 的角色**：$\rho$ 只是一个辅助变量，$M_u$ 对 $\rho$ 的依赖完全是几何的；真正的时间变量是 $t$。整个方法的巧妙之处就是**用 $\rho$ 冒充第二个"时间"**，把 $n$ 维方程变成 $(\rho,t)$ 平面上的二维方程。

三维时 $|\partial B_\rho|=4\pi\rho^2$，所以

$$
M_u=\frac{1}{4\pi\rho^2}\int_{\partial B_\rho}u\,d\sigma,\qquad u(x,t)=tM_\psi(t;x)=\frac{1}{4\pi t}\int_{\partial B_t(x)}\psi\,d\sigma .
$$

---

## 36.4 $M_u$ 满足的方程

### 36.4.1 对 $t$ 求导

$\partial_t$ 与球面积分可交换（积分区域不随 $t$ 变）：

$$
(M_u)_{tt}=\frac{1}{|\partial B_\rho(x)|}\int_{\partial B_\rho(x)}u_{tt}(y,t)\,d\sigma_y .
\tag{36.5}
$$

### 36.4.2 对 $\rho$ 求一阶导

先把 $M_u$ 写成"半径固定"的形式。用 $|\partial B_\rho(0)|=|\partial B_1(0)|\rho^2$（三维）：

$$
M_u=\frac{1}{|\partial B_1(0)|\rho^2}\int_{\partial B_\rho(0)}u(x+y,t)\,d\sigma_y
=\frac{1}{|\partial B_1(0)|}\int_{\partial B_1(0)}u(x+\rho y,t)\,d\sigma_y .
$$

第二步是把 $y\mapsto\rho y$ 缩放回去：$d\sigma_y$ 带出因子 $\rho^2$，正好与分母的 $\rho^2$ 抵消。**这一步是全部计算的关键**：把"半径在变"换成"半径固定、函数在变"。

现在 $\rho$ 只出现在被积函数的自变量里，求导畅通：

$$
(M_u)_\rho=\frac{1}{|\partial B_1(0)|}\int_{\partial B_1(0)}\sum_{i=1}^{n}u_{x_i}(x+\rho y,t)\,y_i\,d\sigma_y
=\frac{1}{|\partial B_1(0)|}\int_{\partial B_1(0)}\langle\nabla u(x+\rho y,t),\vec\nu\rangle\,d\sigma_y,
$$

其中 $\vec\nu=y$ 正是 $\partial B_1(0)$ 的单位外法向。换回 $\partial B_\rho(x)$（$d\sigma_y=\rho^2d\sigma$、$\vec\nu$ 不变）：

$$
(M_u)_\rho=\frac{1}{|\partial B_\rho(0)|}\int_{\partial B_\rho(x)}\frac{\partial u}{\partial\vec\nu}\,d\sigma
=\frac{1}{|\partial B_\rho(0)|}\int_{B_\rho(x)}\Delta u(y,t)\,dy .
\tag{36.6}
$$

最后一步是散度定理。**注意分母是球面面积 $|\partial B_\rho|$、分子是体积分** —— 这个"面积当分母、体积当分子"的搭配是后面系数能对上的原因，抄的时候不要想当然改成体积。

### 36.4.3 对 $\rho$ 求二阶导

对 (36.6) 再求一次 $\rho$ 的导数，**分母和分子都在变**：

$$
(M_u)_{\rho\rho}=\left(\frac{1}{|\partial B_\rho|}\right)'_\rho\int_{B_\rho(x)}\Delta u\,dy
+\frac{1}{|\partial B_\rho|}\cdot\frac{d}{d\rho}\int_{B_\rho(x)}\Delta u\,dy .
$$

第一项：$\dfrac{d}{d\rho}\dfrac{1}{|\partial B_1|\rho^2}=-\dfrac{2}{|\partial B_1|\rho^3}$。
第二项：$\dfrac{d}{d\rho}\int_{B_\rho}\Delta u=\int_{\partial B_\rho}\Delta u\,d\sigma$（球坐标分层）。

$$
(M_u)_{\rho\rho}=-\frac{2}{|\partial B_1|\rho^3}\int_{B_\rho(x)}\Delta u\,dy
+\frac{1}{|\partial B_1|\rho^2}\int_{\partial B_\rho(x)}\Delta u\,d\sigma_y .
\tag{36.7}
$$

注意第二项的分母 $|\partial B_1|\rho^2=|\partial B_\rho|$，**与 (36.5) 中 $(M_u)_{tt}$ 的积分完全一样**（那里被积的是 $u_{tt}$，这里被积的是 $\Delta u$，而 $u_{tt}=\Delta u$）。于是相减时这一项**抵消**：

$$
(M_u)_{tt}-(M_u)_{\rho\rho}=\frac{2}{|\partial B_1|\rho^3}\int_{B_\rho(x)}\Delta u\,dy
=\frac{2}{\rho}\cdot\frac{1}{|\partial B_\rho|}\int_{B_\rho(x)}\Delta u\,dy
=\frac{2}{\rho}(M_u)_\rho .
\tag{36.8}
$$

最后一个等号用了 (36.6)。

### 36.4.4 结果

$$
(M_u)_{tt}=(M_u)_{\rho\rho}+\frac{2}{\rho}(M_u)_\rho,\qquad \rho>0 .
\tag{36.9}
$$

**这是一维的 Euler–Poisson–Darboux 方程。** $(\rho,t)$ 是二维变量，方程只在 $\rho$ 方向有一个"修正项" $\frac2\rho(M_u)_\rho$。$n$ 维时这个系数是 $\frac{n-1}{\rho}$：

$$
(M_u)_{tt}=(M_u)_{\rho\rho}+\frac{n-1}{\rho}(M_u)_\rho .
\tag{36.10}
$$

> **$n$ 维波方程被压成了一个一维方程** —— 这是球平均法的全部内容。而 (36.10) 里的 $\frac{n-1}{\rho}$ 就是 Huygens 原理的维数依赖的代数来源：这个系数的取值决定了方程能否在 $\rho=0$ 处"干净地"降阶（见 [[37-二维波方程与降维法]] §37.5）。

---

## 36.5 化掉 $\frac2\rho$：$V=\rho M_u$

(36.9) 里的 $\frac2\rho(M_u)_\rho$ 是障碍 —— 直接对 $M_u$ 用一维 d'Alembert 公式不行。**换元消掉它。**

令

$$
V(\rho,t;x):=\rho\,M_u(\rho,t;x).
$$

逐项算：

$$
V_\rho=M_u+\rho(M_u)_\rho,\qquad V_{\rho\rho}=2(M_u)_\rho+\rho(M_u)_{\rho\rho},
$$

$$
V_{tt}=\rho(M_u)_{tt}=\rho\left[(M_u)_{\rho\rho}+\frac2\rho(M_u)_\rho\right]=\rho(M_u)_{\rho\rho}+2(M_u)_\rho=V_{\rho\rho}.
$$

**$\frac2\rho$ 项被 $\rho$ 乘掉，$M_u+\rho(M_u)_\rho$ 那一项求导时多出来的 $(M_u)_\rho$ 正好补上。** 两次都刚好，不是巧合 —— $\frac{n-1}{\rho}$ 这个系数的设计就是为了让 $\rho^{(n-1)/2}M_u$ 或 $\rho M_u$（$n=3$）消掉它。

于是 $V$ 满足

$$
\begin{cases}
V_{tt}=V_{\rho\rho}, & (\rho,t)\in(0,+\infty)\times(0,+\infty),\\[4pt]
V(\rho,0;x)=0,\quad V_t(\rho,0;x)=\rho M_\psi(\rho;x), & \rho>0,\\[4pt]
V(0,t;x)\equiv0, & t>0 .
\end{cases}
\tag{36.11}
$$

初值两行的来源：$V(\rho,0)=\rho M_u(\rho,0;x)=\rho M_\varphi(\rho;x)$，而 (III) 规定 $\varphi=0$，故为零；$V_t(\rho,0)=\rho\partial_tM_u|_{\rho,0}=\rho M_\psi$ ✓（因 $\partial_tu(\cdot,0)=\psi$）。

**边界条件 $V(0,t)=0$ 是白送的**：$V=\rho M_u$，$\rho=0$ 时乘积为零（$M_u$ 有界）。

**所以 $V$ 满足的是一个半无界弦问题** —— 正是 [[35-dAlembert公式的分解证明与半无界弦]] §35.6 的形状，只是把 $x$ 换成了 $\rho$。用奇延拓解：

$$
V(\rho,t;x)=\frac12\int_{t-\rho}^{t+\rho}y\,M_\psi(y;x)\,dy,\qquad 0\le\rho\le t .
\tag{36.12}
$$

**为什么只要 $0\le\rho\le t$**：半无界弦的两支公式里，$x\le t$ 那支才用到延拓。我们最后要让 $\rho\to0$，只在 $\rho\le t$ 的范围里就够，所以不必写出第二支。**这一步是"只取需要的部分"，不是遗漏。**

> **初值的奇性自动满足。** 半无界弦的奇延拓要求初值是奇函数：$V_t(\rho,0)=\rho M_\psi(\rho)$，而 $\rho$ 是奇函数、$M_\psi$ 是 $\rho$ 的偶函数（球面平均对 $\rho$ 只依赖 $|\rho|$），所以乘积是奇函数 ✓。**不需要额外检查延拓的相容性，结构自带。**

---

## 36.6 取回 $u$：Kirchhoff 公式

由 (36.4)，$u=\lim_{\rho\to0^+}M_u=\lim_{\rho\to0^+}\frac{V(\rho,t;x)}{\rho}$。用 (36.12)：

$$
u(x,t)=\lim_{\rho\to0^+}\frac{1}{2\rho}\int_{t-\rho}^{t+\rho}yM_\psi(y;x)\,dy .
$$

这是 $\frac{1}{2\rho}\int_{t-\rho}^{t+\rho}F(y)dy$ 在 $\rho\to0$ 的极限，$F(y)=yM_\psi(y)$。它是 $F$ 在 $t$ 处的**对称平均**，极限就是 $F(t)$：

$$
u(x,t)=t\,M_\psi(t;x)=\frac{1}{|\partial B_t(x)|}\int_{\partial B_t(x)}t\,\psi(y)\,d\sigma_y
=\frac{1}{4\pi t^2}\int_{\partial B_t(x)}t\psi\,d\sigma_y=\frac{1}{4\pi t}\int_{\partial B_t(x)}\psi\,d\sigma_y .
\tag{36.13}
$$

**这是 (III) 的解。** 再由 §35.3 的"求导技巧"得 (II) 的解，两者相加得

**定理 36.6.1（Kirchhoff 公式）.** 三维波方程 Cauchy 问题（$\varphi\in C^2$、$\psi\in C^1$）的解为

$$
u(x,t)=\frac{\partial}{\partial t}\left[\frac{1}{|\partial B_t(x)|}\int_{\partial B_t(x)}t\,\varphi(y)\,d\sigma_y\right]
+\frac{1}{|\partial B_t(x)|}\int_{\partial B_t(x)}t\,\psi(y)\,d\sigma_y,\qquad (x,t)\in\mathbb R^3\times(0,\infty).
\tag{36.14}
$$

### 36.6.1 两个口算验算

- $\varphi\equiv1$、$\psi\equiv0$：第一项 $=\partial_t\left[\frac{1}{4\pi t^2}\cdot t\cdot4\pi t^2\right]=\partial_t t=1$。查 $u\equiv1$：$\Delta u=u_{tt}=0$ ✓，$u(\cdot,0)=1$ ✓，$u_t(\cdot,0)=0$ ✓
- $\varphi\equiv0$、$\psi\equiv1$：第二项 $=\frac{1}{4\pi t^2}\cdot t\cdot4\pi t^2=t$。查 $u=t$：$\Delta u=u_{tt}=0$ ✓，$u(\cdot,0)=0$ ✓，$u_t(\cdot,0)=1$ ✓

**两个都是"常数初值给线性解"。** 这类验算不用动笔就能查系数，是抄公式后最快的自检。

### 36.6.2 与 Evans 标准式的等价性

教科书（如 Evans §2.4）常写成

$$
u(x,t)=\frac{1}{4\pi t^2}\int_{\partial B_t(x)}\left[t\psi(y)+\varphi(y)+\langle\nabla\varphi(y),y-x\rangle\right]d\sigma_y .
\tag{36.15}
$$

(36.14) 与 (36.15) 看着差别很大（一个含 $\partial_t$ 与 $t\varphi$、一个含 $\varphi$ 与 $\nabla\varphi$ 的内积），**实际完全等价**。验算如下。

记 $I(t):=\int_{\partial B_t(x)}\varphi\,d\sigma$。用 $d\sigma=t^2d\omega$（$\omega$ 是单位球面参数）：

$$
I'(t)=\int_{\partial B_1(x)}\left[2t\,\varphi(x+t\omega)+t^2\langle\nabla\varphi(x+t\omega),\omega\rangle\right]d\omega
=\frac{2}{t}I(t)+\int_{\partial B_t(x)}\langle\nabla\varphi,\vec\nu\rangle\,d\sigma .
$$

于是 (36.14) 的第一项

$$
\frac{\partial}{\partial t}\left[\frac{I(t)}{4\pi t}\right]=\frac{1}{4\pi}\left[-\frac{I}{t^2}+\frac{I'}{t}\right]
=\frac{1}{4\pi}\left[-\frac{I}{t^2}+\frac{2I}{t^2}+\frac1t\int_{\partial B_t}\langle\nabla\varphi,\vec\nu\rangle\right]
=\frac{1}{4\pi t^2}\int_{\partial B_t}\varphi\,d\sigma+\frac{1}{4\pi t}\int_{\partial B_t}\langle\nabla\varphi,\vec\nu\rangle\,d\sigma,
$$

即

$$
=\frac{1}{4\pi t^2}\int_{\partial B_t(x)}\left[\varphi(y)+t\langle\nabla\varphi(y),\vec\nu\rangle\right]d\sigma_y .
$$

而 $y-x=t\vec\nu$，故 $t\langle\nabla\varphi,\vec\nu\rangle=\langle\nabla\varphi(y),y-x\rangle$ —— 与 (36.15) 的第三项一致 ✓。第二项 $\frac{1}{4\pi t^2}\int t\psi$ 也一致 ✓。

**所以两个公式是同一个东西，只是"把 $\partial_t$ 算完"与"留着 $\partial_t$"的区别。** 留着 $\partial_t$ 的版本（36.14）更容易记，因为 (II) 与 (III) 的结构一眼可见（一个求导、一个不求导）。

`补充`：这个等价性还给出一个附带结论 —— **$\partial_t$ 作用在球平均上时，面积随 $t$ 膨胀会贡献 $\varphi/t$ 那一项**。漏掉它就会差一个 $\frac{1}{4\pi t^2}\int\varphi$。这是教科书公式之间"看起来不一样"的最常见原因。

---

## 36.7 强 Huygens 原理

(36.13) 说的是：$t$ 时刻 $x$ 处的值，**只取决于 $\psi$ 在球面 $\partial B_t(x)$ 上的值**，与球内的值无关。

这就是**强 Huygens 原理**（strict Huygens principle）：**波前过后，空间回到静止。** 三维的声波、光波都是这样 —— 你听见一声响之后，空气立刻恢复平静，不会"余音绕梁"。

一维也是（d'Alembert：只看两端点 $x\pm t$）。但**二维不是** —— 二维的波前过后还有"尾巴"，见 [[37-二维波方程与降维法]]。

| 维数 | 依赖集 | 强 Huygens |
|---|---|---|
| $n=1$ | 两点 $\{x-t,x+t\}$ | 是 |
| $n=2$ | 圆盘 $B_t(x)$（全体） | **否**（有尾迹） |
| $n=3$ | 球面 $\partial B_t(x)$ | 是 |
| $n$ 奇数 | 球面 $\partial B_t(x)$ | 是 |
| $n$ 偶数 | 实心球 $B_t(x)$ | 否 |

**这个奇偶二分来自 (36.10) 里的 $\frac{n-1}{\rho}$**：$n$ 为奇数时 $n-1$ 为偶数，EPD 方程可以用"降阶"化成普通波方程（$n=3$ 用 $\rho$ 就够，$n=5$ 要 $\rho^3$ 一类），于是解只依赖球面；$n$ 为偶数时降不干净，必须保留体积分，于是有尾迹。

`补充`：强 Huygens 的严格表述与证明需要更细的工具（Hadamard 的"下降法"、或 Fourier 侧看 $\frac{\sin t|\xi|}{|\xi|}$ 的支集），本课不展开。**但结论一定要记住，因为它决定"能不能用球面数据算 $u$"** —— 三维可以（Kirchhoff），二维不行（必须对整个圆盘积分）。

---

![[fig-36-1-波方程维数依赖与Huygens原理.png]]

## 订正

1. **§二 说"连续的初值只会带来连续的解函数"，在 $n=1$ 不成立、$n=2$ 更弱。** 一维 $\psi\in C^0$ 给 $u(\cdot,t)\in C^1$（提升一阶，因 $u=\frac12\int_{x-t}^{x+t}\psi$）；二维 Poisson 公式的权 $\frac{1}{\sqrt{t^2-r^2}}$ 使 $\partial_t$ 后奇性升到 $-\frac32$ 阶而不可积，连 $u_t$ 都要 $\psi\in C^1$。这句话只在 $n=3$（以及奇数 $n\ge3$）精确成立。§36.2 的表已按维数分开。

2. **§二 的 $C^{?}(\mathbb R^n)$ 留了问号。** 讲稿沿用手稿，但按上一批的 [[33-波方程的Cauchy问题与dAlembert公式]] 也没填。现在可以填一部分：**$n=3$ 时 $\psi\in C^k\Rightarrow S(t)\psi\in C^k$（不提升）**，$n=1$ 时 $+1$ 阶。**"?"不是一个固定的 $C^k$，它依赖维数**，所以留空其实是对的做法，但要说明为什么。

3. **§三 把 $M_u$ 的定义写了两遍。** 第 4 页上"令 $M_u:=\cdots$、$M_\psi:=\cdots$"之后，紧接着又写"球平均函数为 $M_u:=\cdots$"，是重复。不影响内容，但读起来像漏了一段。

4. **§三 的 $(M_u)_{\rho\rho}$ 第一步没有说明"分母也在求导"。** 讲稿写 $\left(\frac{1}{|\partial B_\rho|}\right)'_\rho\int_{B_\rho}\Delta u+\frac{1}{|\partial B_\rho|}\int_{\partial B_\rho}\Delta u$，这个 $(\cdot)'_\rho$ 记号容易读成"对整个乘积求导"。实际是**乘积法则**：分母的导数乘分子 + 分母乘分子的导数。第一项给出 $-\frac{2}{|\partial B_1|\rho^3}$，第二项给出 $+\frac{1}{|\partial B_\rho|}\int_{\partial B_\rho}$。**这两项一负一正，正是它们与 $(M_u)_{tt}$ 相减时第二项抵消、第一项存活。**

5. **§三 的 $(M_u)_\rho=\frac{1}{|\partial B_\rho(0)|}\int_{B_\rho(x)}\Delta u\,dy$ 里，"面积当分母、体积当分子"没有任何提示。** 这是全篇最容易抄错的一处：直觉会写 $\frac{1}{|B_\rho|}$（体积当分母）。正确性靠量纲判断——$M_u$ 的量纲是 $u$、对 $\rho$ 求导是 $u/L$；右边 $\frac{1}{\text{面积}}\cdot\text{体积}\cdot\frac{u}{L^2}=\frac{u}{L}$ ✓。**若误用体积当分母，量纲变成 $u/L^2$，立刻能查出来。**

6. **$V=\rho M_u$ 的换元只说"令"，没解释为什么是 $\rho$。** 原因是 (36.9) 的系数 $\frac2\rho$：要消掉它，乘的因子 $f(\rho)$ 必须满足 $f''=0$ 且 $2f'=\frac2\rho f$，即 $f=\rho$。**这不是猜出来的，是解出来的。** $n$ 维时系数 $\frac{n-1}\rho$ 对应 $f=\rho^{(n-1)/2}$（$n=3$ 时 $f=\rho$ ✓）。§36.5 补了这段动机。

7. **半无界弦的解 (36.12) 只给 $0\le\rho\le t$，没有说明为什么可以只要这一段。** 由 [[35-dAlembert公式的分解证明与半无界弦]] (35.17)，$\rho\le t$ 对应第二支（用了延拓），$\rho\ge t$ 对应第一支。最终要取 $\rho\to0$，只需 $\rho\le t$。**讲稿给了范围但没给理由，读者会以为公式在 $\rho>t$ 失效或有别的形式。**

8. **Kirchhoff 公式 (36.14) 与常见教科书写法（Evans 式 (36.15)）的等价性没有交代。** 两个式子一个含 $\partial_t$ 与 $t\varphi$、一个含 $\varphi$ 与 $\langle\nabla\varphi,y-x\rangle$，看起来是两个不同的公式。**实际只差"$\partial_t$ 算没算完"**，核算的关键是 $I'(t)=\frac2tI+\int\langle\nabla\varphi,\nu\rangle$ 里的 $\frac2tI$ 项（球面积随 $t$ 膨胀的贡献）。§36.6.2 给了完整推导。

9. **定理只写了 $\varphi\in C^2$、$\psi\in C^1$（承 §35 的表述），但 §三 的推导实际用到"$\psi$ 连续即可给 $u$ 连续"。** 这两件事不矛盾（定理要的是 $C^2$ 经典解，球平均法给出的是更弱的连续解），但讲稿把"定理的 $C^2$"与"球平均法只要求 $\psi$ 连续"并排放，没说清哪个是"解"的门槛、哪个是"构造"的门槛。**判据：构造过程用到的光滑性 $\le$ 解的定义所需的光滑性，中间差的那部分靠"弱解"或"极限"补。**

---

系列：[[35-dAlembert公式的分解证明与半无界弦]] · [[37-二维波方程与降维法]] · [[39-线性波方程的有限传播速度与时空锥]] · [[40-惠更斯原理与维数奇偶二分]] · [[33-波方程的Cauchy问题与dAlembert公式]]
