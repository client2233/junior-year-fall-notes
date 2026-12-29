# 14 TRPO 与 PPO

> 系列：[[01-强化学习概论]] · [[02-多臂赌博机]] · [[03-马尔科夫决策过程]] · [[04-贝尔曼方程与状态值]] · [[05-最优策略与贝尔曼最优性方程]] · [[06-动态规划方法]] · [[07-公式推导全集]] · [[08-蒙特卡洛方法]] · [[09-MC 与 TD]] · [[10-n 步自举]] · [[11-值函数逼近与 TD(λ)]] · [[12-深度值函数逼近与 DQN]] · [[13-策略梯度方法]] · [[14-TRPO 与 PPO]]

[[13-策略梯度方法]] 走完了「从值函数转向直接优化策略」的第一步，并在 §13.5 留下了一个悬念：重要性采样把梯度写成了一个可微的**代理目标函数**，理论上允许拿同一批轨迹多更新几步，但新旧策略一旦走太远，估计就会失效。这一讲把这条线接下去 —— **TRPO** 用理论下界和 KL 散度信赖域把步长锁死，保证单调改进；**PPO** 再把这套昂贵的二阶约束优化压缩成几行一阶代码，成为今天最常用的策略梯度算法。

## 14.1 为什么普通策略梯度会崩溃：步长问题

REINFORCE 的更新式是 $\theta_{t+1}=\theta_t+\alpha G_t\nabla_\theta\log\pi(a_t\mid s_t;\theta_t)$。它在实践中有两大痛点：

1. **步长极难选，且迈错一步就可能彻底崩溃**。在监督学习里，数据集是固定的，步长大了顶多在极小值附近震荡，调小学习率就能拉回来。但强化学习里**策略决定了数据分布** —— 步长一旦迈坏，新策略变差 $\Rightarrow$ 采回来的轨迹全是差状态、低回报 $\Rightarrow$ 在坏数据上算出的梯度继续把策略推向深渊。这种正反馈会把训练直接打崩。
2. **数据效率低，且容易过早收敛到次优的近确定性策略**。标准策略梯度目标
   $$
   L^{\mathrm{PG}}(\theta)=\hat{\mathbb{E}}_t\bigl[\log\pi_\theta(a_t\mid s_t)\hat A_t\bigr]
   $$
   采一批数据只能做一次梯度上升；如果硬拿同一批轨迹对 $L^{\mathrm{PG}}$ 连做多步更新，既没有理论依据，经验上也会引发破坏性的大幅更新。

**核心问题由此立住**：如何利用当前策略 $\pi_{\mathrm{old}}$ 采出的数据，构造一个能安全迈出「非平凡步长」、最好能**保证策略性能单调不降**的更新方案？

## 14.2 性能差异引理与局部替代回报函数

考虑无限视界折扣 MDP $(\mathcal{S},\mathcal{A},P,r,\rho_0,\gamma)$，策略 $\pi$ 的期望折扣回报为

$$
\eta(\pi)=\mathbb{E}_{s_0,a_0,\dots\sim\pi}\left[\sum_{t=0}^{\infty}\gamma^t r(s_t)\right]
$$

状态-动作值 $Q_\pi$、状态值 $V_\pi$ 与优势函数 $A_\pi(s,a)=Q_\pi(s,a)-V_\pi(s)$ 沿用标准定义。

### 14.2.1 性能差异引理（Kakade & Langford, 2002）

任意两个策略 $\pi$ 与 $\tilde\pi$ 的真实回报之差，可以**精确**写成新策略轨迹上、旧策略优势函数的折扣和：

$$
\eta(\tilde\pi)=\eta(\pi)+\mathbb{E}_{\tau\sim\tilde\pi}\left[\sum_{t=0}^{\infty}\gamma^t A_\pi(s_t,a_t)\right]
$$

**证明**（裂项相消）。利用 $A_\pi(s_t,a_t)=\mathbb{E}_{s_{t+1}\sim P(\cdot\mid s_t,a_t)}[r(s_t)+\gamma V_\pi(s_{t+1})-V_\pi(s_t)]$：

$$
\begin{aligned}
\mathbb{E}_{\tau\sim\tilde\pi}\left[\sum_{t=0}^{\infty}\gamma^t A_\pi(s_t,a_t)\right]
&=\mathbb{E}_{\tau\sim\tilde\pi}\left[\sum_{t=0}^{\infty}\gamma^t\bigl(r(s_t)+\gamma V_\pi(s_{t+1})-V_\pi(s_t)\bigr)\right]\\
&=\mathbb{E}_{\tau\sim\tilde\pi}\left[\sum_{t=0}^{\infty}\gamma^t r(s_t)\right]+\mathbb{E}_{\tau\sim\tilde\pi}\left[\sum_{t=0}^{\infty}\bigl(\gamma^{t+1}V_\pi(s_{t+1})-\gamma^t V_\pi(s_t)\bigr)\right]\\
&=\eta(\tilde\pi)-\mathbb{E}_{s_0\sim\rho_0}\bigl[V_\pi(s_0)\bigr]\\
&=\eta(\tilde\pi)-\eta(\pi)
\end{aligned}
$$

引入**未归一化折扣访问频率** $\rho_\pi(s)=P(s_0=s)+\gamma P(s_1=s)+\gamma^2 P(s_2=s)+\cdots=\sum_{t=0}^{\infty}\gamma^t P(s_t=s\mid\pi)$，把对时间步的求和换成对状态的求和：

$$
\eta(\tilde\pi)=\eta(\pi)+\sum_s \rho_{\tilde\pi}(s)\sum_a \tilde\pi(a\mid s)A_\pi(s,a)
$$

**这条恒等式直接蕴含了经典策略改进定理**：只要在每个状态 $s$ 上期望优势都非负（$\sum_a \tilde\pi(a\mid s)A_\pi(s,a)\ge 0$），就必然有 $\eta(\tilde\pi)\ge\eta(\pi)$；精确策略迭代取贪婪动作 $\tilde\pi(s)=\arg\max_a A_\pi(s,a)$ 正是它的特例。

但在函数逼近设定下，由于估计误差和逼近误差，几乎不可避免会在某些状态上出现 $\sum_a \tilde\pi(a\mid s)A_\pi(s,a)<0$。而且更麻烦的是：**$\rho_{\tilde\pi}(s)$ 复杂地依赖于待求的新策略 $\tilde\pi$** —— 在算出 $\tilde\pi$ 之前，你根本不知道它的状态访问分布，没法直接优化。

### 14.2.2 两个核心技巧：构造可计算的局部替代函数

**技巧 1：忽略状态分布变化**。直接用旧策略的状态访问频率 $\rho_\pi(s)$ 替换 $\rho_{\tilde\pi}(s)$，定义局部替代函数：

$$
L_\pi(\tilde\pi)=\eta(\pi)+\sum_s \rho_\pi(s)\sum_a \tilde\pi(a\mid s)A_\pi(s,a)
$$

虽然做了近似，但对任意可微参数化策略 $\pi_\theta$，**$L$ 与 $\eta$ 在 $\theta_0$ 处一阶匹配**：

$$
L_{\pi_{\theta_0}}(\pi_{\theta_0})=\eta(\pi_{\theta_0}),\qquad
\nabla_\theta L_{\pi_{\theta_0}}(\pi_\theta)\Big|_{\theta=\theta_0}=\nabla_\theta\eta(\pi_\theta)\Big|_{\theta=\theta_0}
$$

这意味着在 $\theta_0$ 足够小的邻域内，只要 $L$ 变大，$\eta$ 就一定变大 —— 但它依然没回答「步长究竟能迈多大」。

**技巧 2：重要性采样处理动作分布**。对单个状态 $s$ 上的动作求和，用采样分布 $q(a\mid s)$ 做重要性采样：

$$
\sum_a \pi_\theta(a\mid s)A_{\theta_{\mathrm{old}}}(s,a)=\mathbb{E}_{a\sim q(\cdot\mid s)}\left[\frac{\pi_\theta(a\mid s)}{q(a\mid s)}A_{\theta_{\mathrm{old}}}(s,a)\right]
$$

令 $q=\pi_{\theta_{\mathrm{old}}}$，并把未归一化访问频率 $\sum_s \rho_{\theta_{\mathrm{old}}}(s)[\cdots]$ 改写成归一化期望 $\frac{1}{1-\gamma}\mathbb{E}_{s\sim\bar\rho_{\theta_{\mathrm{old}}}}[\cdots]$（其中 $\bar\rho=(1-\gamma)\rho$），于是优化 $L_{\theta_{\mathrm{old}}}(\theta)$ 等价于最大化：

$$
\mathbb{E}_{s\sim\bar\rho_{\theta_{\mathrm{old}}},\,a\sim\pi_{\theta_{\mathrm{old}}}}\left[\frac{\pi_\theta(a\mid s)}{\pi_{\theta_{\mathrm{old}}}(a\mid s)}A_{\theta_{\mathrm{old}}}(s,a)\right]
$$

到此为止，**期望里的所有采样分布全都是旧策略 $\pi_{\theta_{\mathrm{old}}}$**，新策略 $\pi_\theta$ 只出现在分子的概率比里 —— 完全可以基于旧策略已采出的数据去估并优化新策略。

> **补充（$A$ 换成 $Q$ 不影响最优解）** TRPO 原论文式 (14) 把优化目标里的 $A_{\theta_{\mathrm{old}}}(s,a)$ 换成了 $Q_{\theta_{\mathrm{old}}}(s,a)$，因为 $\sum_a \pi_\theta(a\mid s)V_{\theta_{\mathrm{old}}}(s)=V_{\theta_{\mathrm{old}}}(s)$ 与 $\theta$ 无关，只差一个常数。但在有限样本蒙特卡洛估计下，保留 $-V(s)$（即用优势函数 $A$）就是 [[13-策略梯度方法]] §13.9 讲的**基线降方差**，因此实际实现（以及 PPO）一律直接用优势估计 $\hat A_t$。

## 14.3 广义随机策略的单调改进保证（TRPO 理论核心）

### 14.3.1 从保守策略迭代（CPI）到任意随机策略

Kakade & Langford (2002) 先前针对**混合策略** $\pi_{\mathrm{new}}(a\mid s)=(1-\alpha)\pi_{\mathrm{old}}(a\mid s)+\alpha\pi'(a\mid s)$ 推过一个下界：

$$
\eta(\pi_{\mathrm{new}})\ge L_{\pi_{\mathrm{old}}}(\pi_{\mathrm{new}})-\frac{2\epsilon\gamma}{(1-\gamma)^2}\alpha^2,\qquad \epsilon=\max_s\bigl|\mathbb{E}_{a\sim\pi'}[A_\pi(s,a)]\bigr|
$$

但神经网络策略没法写成这种显式混合形式。TRPO 论文最核心的理论贡献，是把混合系数 $\alpha$ 替换成两个任意随机策略之间的**最大总变分散度**（Total Variation divergence）：

$$
D_{\mathrm{TV}}(p\|q)=\frac12\sum_i|p_i-q_i|,\qquad D_{\mathrm{TV}}^{\max}(\pi,\tilde\pi)=\max_s D_{\mathrm{TV}}\bigl(\pi(\cdot\mid s)\|\tilde\pi(\cdot\mid s)\bigr)
$$

**定理 1（Schulman et al., 2015）** 令 $\alpha=D_{\mathrm{TV}}^{\max}(\pi_{\mathrm{old}},\pi_{\mathrm{new}})$，$\epsilon=\max_{s,a}|A_{\pi_{\mathrm{old}}}(s,a)|$，则对任意随机策略都有：

$$
\eta(\pi_{\mathrm{new}})\ge L_{\pi_{\mathrm{old}}}(\pi_{\mathrm{new}})-\frac{4\epsilon\gamma}{(1-\gamma)^2}\alpha^2
$$

### 14.3.2 定理 1 的证明骨架（耦合视角）

TRPO 附录给出了两种证明：**$\alpha$-耦合（coupling）**与**摄动理论**。耦合证明特别直觉，四步就能看穿 $O(\alpha^2)$ 误差从哪来：

1. **$\alpha$-耦合的存在性**：若 $D_{\mathrm{TV}}(p\|q)\le\alpha$，则存在联合分布 $(a,\tilde a)\mid s$，使其边缘分布分别是 $\pi$ 和 $\tilde\pi$，且 $P(a\neq\tilde a\mid s)\le\alpha$（直觉：用同一随机种子分别采样，至少 $1-\alpha$ 比例的步子里两策略选出完全相同的动作）。
2. **单步期望优势的上界**：记 $\bar A(s)=\mathbb{E}_{\tilde a\sim\tilde\pi}[A_\pi(s,\tilde a)]$。利用 $\mathbb{E}_{a\sim\pi}[A_\pi(s,a)]=0$，有
   $$
   |\bar A(s)|=\bigl|\mathbb{E}_{(a,\tilde a)}[A_\pi(s,\tilde a)-A_\pi(s,a)]\bigr|=P(a\neq\tilde a\mid s)\cdot\bigl|\mathbb{E}_{a\neq\tilde a}[A_\pi(s,\tilde a)-A_\pi(s,a)]\bigr|\le 2\alpha\epsilon
   $$
3. **第 $t$ 步状态分布偏移带来的误差**：记 $n_t$ 为前 $t$ 步（$i<t$）两策略动作不一致的次数。只要 $n_t=0$，两策略走过的状态完全相同，期望抵消；只有在 $n_t>0$（概率 $P(n_t>0)\le 1-(1-\alpha)^t$）时才产生差异，因此
   $$
   \bigl|\mathbb{E}_{s_t\sim\tilde\pi}[\bar A(s_t)]-\mathbb{E}_{s_t\sim\pi}[\bar A(s_t)]\bigr|\le P(n_t>0)\cdot 2\max_s|\bar A(s)|\le 4\alpha\epsilon\bigl(1-(1-\alpha)^t\bigr)
   $$
4. **对所有时间步折扣求和**：
   $$
   |\eta(\tilde\pi)-L_\pi(\tilde\pi)|\le\sum_{t=0}^{\infty}\gamma^t\cdot 4\alpha\epsilon\bigl(1-(1-\alpha)^t\bigr)=4\alpha\epsilon\left(\frac{1}{1-\gamma}-\frac{1}{1-\gamma(1-\alpha)}\right)=\frac{4\alpha^2\gamma\epsilon}{(1-\gamma)\bigl(1-\gamma(1-\alpha)\bigr)}\le\frac{4\alpha^2\gamma\epsilon}{(1-\gamma)^2}
   $$

**一句话读懂 $O(\alpha^2)$ 的物理意义**：$L_\pi(\tilde\pi)$ 已经精确计入了 $\tilde\pi$ 第一次偏离 $\pi$ 带来的优势（一阶项），它忽略的仅仅是「前面已经偏离过一次（概率 $\sim\alpha$）、导致状态分布变了，在变了的状态上又偏离一次（优势 $\sim\alpha$）」所造成的**二阶耦合误差**。

> **补充（摄动理论证明的对照）** 附录 B 用矩阵预解式 $G=(I-\gamma P_\pi)^{-1}$、$\Delta=P_{\tilde\pi}-P_\pi$ 做了另一套纯代数证明：利用恒等式 $\tilde G-G=\gamma G\Delta G+\gamma^2 G\Delta G\Delta\tilde G$，直接把 $\eta(\tilde\pi)-\eta(\pi)=r(\tilde G-G)\rho_0$ 拆成一阶项 $\gamma v\Delta\rho_\pi=L_\pi(\tilde\pi)-L_\pi(\pi)$ 和二阶余项 $\gamma^2 rG\Delta G\Delta\tilde G\rho_0$，再用矩阵 $\ell_1$ 算子范数 $\|G\|_1=\frac{1}{1-\gamma}$ 与 $\|\Delta\|_1\le 2\alpha$ 界出完全相同的 $\frac{4\gamma\epsilon}{(1-\gamma)^2}\alpha^2$。两条路殊途同归。

### 14.3.3 从 TV 到 KL，与 MM 单调改进算法

利用总变分散度与 KL 散度的关系 $D_{\mathrm{TV}}(p\|q)^2\le D_{\mathrm{KL}}(p\|q)$（见 [[01-熵、相对熵与互信息]] 中的 Pinsker 不等式，标准形式甚至更紧，带 $\frac12$ 系数），定义 $D_{\mathrm{KL}}^{\max}(\pi,\tilde\pi)=\max_s D_{\mathrm{KL}}(\pi(\cdot\mid s)\|\tilde\pi(\cdot\mid s))$，定理 1 直接给出：

$$
\eta(\tilde\pi)\ge M_\pi(\tilde\pi)\triangleq L_\pi(\tilde\pi)-C D_{\mathrm{KL}}^{\max}(\pi,\tilde\pi),\qquad C=\frac{4\epsilon\gamma}{(1-\gamma)^2}
$$

如果在每次迭代中求解 $\pi_{i+1}=\arg\max_\pi M_{\pi_i}(\pi)$，由于 $M_{\pi_i}(\pi_i)=\eta(\pi_i)$ 且 $\eta(\pi)\ge M_{\pi_i}(\pi)$ 处处成立，必然有：

$$
\eta(\pi_{i+1})-\eta(\pi_i)\ge M_{\pi_i}(\pi_{i+1})-M_{\pi_i}(\pi_i)\ge 0
$$

这就构成了一个标准的 **MM 算法**（Minorization-Maximization，与 EM 算法同类）：每次构造一个在当前点相切、处处位于真实目标下方的代理下界 $M_i$，最大化这个下界就保证真实目标 $\eta(\pi_0)\le\eta(\pi_1)\le\eta(\pi_2)\le\cdots$ **严格单调不降**。

![[fig-14-1-TRPO单调下界与PPO截断目标.png]]

## 14.4 从理论到实用 TRPO：四步近似与采样估计

理论算法（Algorithm 1）虽然漂亮，但直接落地会卡死在三个地方，TRPO 通过四步近似把它变成实用算法：

| 理论形式 | 落地障碍 | 实用 TRPO 的近似 |
|---|---|---|
| 惩罚项 $L-C D_{\mathrm{KL}}^{\max}$ | $\gamma=0.99$ 时 $C=\frac{4\epsilon\gamma}{(1-\gamma)^2}\approx 4\times 10^4\epsilon$，步长小到几乎不动；且惩罚系数难调 | **近似 1**：改用**信赖域硬约束** $D_{\mathrm{KL}}^{\max}(\theta_{\mathrm{old}},\theta)\le\delta$（常取 $\delta=0.01$） |
| 最大 KL 约束 $D_{\mathrm{KL}}^{\max}\le\delta$ | 状态空间巨大或连续时，等于施加无穷多个约束，无法求解 | **近似 2（技巧 3）**：用旧策略状态分布下的**平均 KL 散度** $\bar D_{\mathrm{KL}}^{\rho_{\theta_{\mathrm{old}}}}(\theta_{\mathrm{old}},\theta)=\mathbb{E}_{s\sim\rho_{\theta_{\mathrm{old}}}}[D_{\mathrm{KL}}(\pi_{\theta_{\mathrm{old}}}(\cdot\mid s)\|\pi_\theta(\cdot\mid s))]\le\delta$ 替代 |
| 精确期望与真实优势 $A$ | 环境模型未知，无法算精确求和 | **近似 3（技巧 4）**：用旧策略采样轨迹做**蒙特卡洛样本均值**估计目标和约束 |
| 非线性约束优化 | 神经网络参数数万维，直接求解代价极高 | **近似 4**：目标**一阶线性近似** + KL 约束**二阶泰勒近似** + **共轭梯度** + **回溯线搜索** |

由此得到 TRPO 的标准优化问题：

$$
\begin{aligned}
\max_\theta\quad & \mathbb{E}_{s\sim\bar\rho_{\theta_{\mathrm{old}}},\,a\sim\pi_{\theta_{\mathrm{old}}}}\left[\frac{\pi_\theta(a\mid s)}{\pi_{\theta_{\mathrm{old}}}(a\mid s)}A_{\theta_{\mathrm{old}}}(s,a)\right]\\
\text{s.t.}\quad & \mathbb{E}_{s\sim\bar\rho_{\theta_{\mathrm{old}}}}\Bigl[D_{\mathrm{KL}}\bigl(\pi_{\theta_{\mathrm{old}}}(\cdot\mid s)\,\|\,\pi_\theta(\cdot\mid s)\bigr)\Bigr]\le\delta
\end{aligned}
$$

### 14.4.1 两种采样方案：Single Path vs Vine

用蒙特卡洛估计上述目标函数和 $Q$/$A$ 值时，论文给出了两种采样方案：

| | 单路径（Single Path） | 藤蔓（Vine） |
|---|---|---|
| 采样方式 | 采 $s_0\sim\rho_0$，沿 $\pi_{\theta_{\mathrm{old}}}$ 跑完整轨迹，轨迹上每个 $(s_t,a_t)$ 都进目标，回报折扣和作 $\hat Q$ | 先跑主干轨迹选出 $N$ 个状态的 rollout 集；从每个状态 $s_n$ 分支采 $K$ 个动作，各自跑短 rollout 估 $\hat Q(s_n,a_{n,k})$ |
| 降方差机制 | 标准策略梯度（可配基线/GAE） | 同一状态 $s_n$ 的 $K$ 条分支共用**公共随机数（CRN）**，大幅压低同一状态下不同动作 $Q$ 值之差的方差 |
| 目标估计量 | 普通重要性采样 | 离散小空间直接求和 $\sum_k\pi_\theta(a_k\mid s_n)\hat Q$；大/连续空间用**自归一化估计量**（自动免去 baseline） |
| 优点 | **不需要状态重置**，可直接用于真实物理系统 | 相同 $Q$ 样本量下局部优势估计**方差更低** |
| 缺点 | 优势估计方差较高 | **要求系统能重置到任意中间状态**（仅限模拟器），且模拟器调用次数多 |

## 14.5 高效求解信赖域问题：Fisher 信息、自然梯度与共轭梯度

### 14.5.1 线性化目标 + 二次化约束 = 自然策略梯度

在 $\theta_{\mathrm{old}}$ 附近展开 TRPO 优化问题：

- **目标一阶展开**：$L_{\theta_{\mathrm{old}}}(\theta)\approx L_{\theta_{\mathrm{old}}}(\theta_{\mathrm{old}})+g^{\mathsf T}(\theta-\theta_{\mathrm{old}})$，其中 $g=\nabla_\theta L_{\theta_{\mathrm{old}}}(\theta)\big|_{\theta=\theta_{\mathrm{old}}}$（正是标准策略梯度）。
- **KL 约束二阶展开**：因为 $D_{\mathrm{KL}}(\theta_{\mathrm{old}}\|\theta_{\mathrm{old}})=0$ 且在 $\theta=\theta_{\mathrm{old}}$ 处取极小值，其零阶项与一阶导数均为 $0$，于是
  $$
  \bar D_{\mathrm{KL}}(\theta_{\mathrm{old}},\theta)\approx\frac12(\theta-\theta_{\mathrm{old}})^{\mathsf T}A(\theta_{\mathrm{old}})(\theta-\theta_{\mathrm{old}})
  $$
  其中 $A(\theta_{\mathrm{old}})_{ij}=\dfrac{\partial^2}{\partial\theta_i\partial\theta_j}\bar D_{\mathrm{KL}}(\theta_{\mathrm{old}},\theta)\Big|_{\theta=\theta_{\mathrm{old}}}$。

这个 Hessian 矩阵 $A(\theta_{\mathrm{old}})$ 不是别人，正是概率分布族的**费舍尔信息矩阵（FIM, Fisher Information Matrix）**。

### 14.5.2 为什么 KL 散度的 Hessian 就是 Fisher 信息矩阵

对参数化分布族 $f(x;\theta)$，定义**得分函数**（score）为 $s(\theta)=\nabla_\theta\log f(X;\theta)$。在正则条件下，$\mathbb{E}[s(\theta)]=\int\nabla_\theta f(x;\theta)\,\mathrm{d}x=\nabla_\theta 1=0$。Fisher 信息定义为得分的协方差（方差），且在二次可微时等于负对数似然的期望 Hessian：

$$
\mathcal{I}(\theta)=\mathbb{E}\bigl[s(\theta)s(\theta)^{\mathsf T}\bigr]=-\mathbb{E}\bigl[\nabla_\theta^2\log f(X;\theta)\bigr]
$$

而 KL 散度 $D(\theta,\theta')=\int f(x;\theta)\log\frac{f(x;\theta)}{f(x;\theta')}\,\mathrm{d}x$ 对第二个参数 $\theta'$ 求二阶导并在 $\theta'=\theta$ 处取值时，分子 $\log f(x;\theta)$ 对 $\theta'$ 求导为 $0$，恰好剩下：

$$
\left.\frac{\partial^2 D(\theta,\theta')}{\partial\theta'_i\partial\theta'_j}\right|_{\theta'=\theta}=-\int f(x;\theta)\left.\frac{\partial^2\log f(x;\theta')}{\partial\theta'_i\partial\theta'_j}\right|_{\theta'=\theta}\mathrm{d}x=\bigl[\mathcal{I}(\theta)\bigr]_{ij}
$$

**核心几何含义**：Fisher 信息矩阵衡量的是「参数 $\theta$ 动一点，概率分布会变多少」—— 即**分布空间上 KL 散度的局部曲率**。

令更新步 $d=\theta-\theta_{\mathrm{old}}$，对近似问题 $\max_d\,g^{\mathsf T}d\ \text{s.t.}\ \frac12 d^{\mathsf T}Ad\le\delta$ 写拉格朗日函数 $\mathcal{L}(d,\lambda)=g^{\mathsf T}d-\lambda(\frac12 d^{\mathsf T}Ad-\delta)$，令对 $d$ 导数为 $0$ 得 $g-\lambda Ad=0$，即：

$$
d=\frac{1}{\lambda}A^{-1}g
$$

这就是**自然梯度（Natural Gradient）**方向 $A^{-1}g$。它相对普通欧氏梯度 $g$ 有两大本质优势：

1. **参数化无关（坐标系不变性）**：普通梯度依赖参数的坐标系表示，换一种网络参数化方式最速方向就变了；自然梯度在**概率分布流形**上找最速方向，与参数化方式无关。
2. **自动校正不同量纲的敏感度**：$\Delta\theta_i=\partial J/\partial\theta_i$ 本身量纲不统一（例如高斯策略的均值与方差对分布变化的敏感度截然不同）。$A^{-1}$ 会自动把「对分布极其敏感的方向」步长压小、把「平缓方向」步长放大。

### 14.5.3 统一视角：几个经典算法其实只是换了约束

| 算法 | 优化目标（近似后） | 约束形式 | 更新特点 |
|---|---|---|---|
| **标准策略梯度（PG）** | $\max_\theta g^{\mathsf T}(\theta-\theta_{\mathrm{old}})$ | 欧氏球 $\frac12\|\theta-\theta_{\mathrm{old}}\|^2\le\delta$ | 在参数空间迈步，不考虑分布曲率 |
| **自然策略梯度（NPG）** | $\max_\theta g^{\mathsf T}(\theta-\theta_{\mathrm{old}})$ | KL 二次近似 + **固定拉格朗日步长** $1/\lambda$ | $\theta_{\mathrm{new}}=\theta_{\mathrm{old}}+\frac{1}{\lambda}A^{-1}g$，不强制检验真实约束 |
| **TRPO** | $\max_\theta L_{\theta_{\mathrm{old}}}(\theta)$ | 强制满足 $\bar D_{\mathrm{KL}}(\theta_{\mathrm{old}},\theta)\le\delta$ | 用 CG 求方向 $A^{-1}g$，算最大步长 $\beta$ 并做**回溯线搜索** |
| **策略迭代（PI）** | $\max_\pi L_{\pi_{\mathrm{old}}}(\pi)$ | 无约束 | 每步直接贪婪跳到最大优势动作 |

### 14.5.4 共轭梯度（CG）+ Fisher-向量乘积 + 回溯线搜索

对数万参数的神经网络，显式构造 $A\in\mathbb{R}^{d\times d}$ 或求逆 $A^{-1}$ 在内存（$O(d^2)$）和计算（$O(d^3)$）上都不可能。TRPO 的工程解法分三步：

1. **用共轭梯度法（CG）近似解线性方程组 $Ax=g$**：
   解 $Ax=g$ 等价于最小化二次函数 $f(x)=\frac12 x^{\mathsf T}Ax-g^{\mathsf T}x$。CG 迭代只需提供「矩阵-向量乘积」黑盒 $y\mapsto Ay$，完全不需要把 $A$ 存下来：
   - 初始化 $x^{(1)}$，$k=1$；计算梯度（残差）$g_k=Ax^{(k)}-g$，若 $\|g_k\|=0$ 停止；
   - 构造共轭方向 $d^{(k)}=-g_k+\beta_{k-1}d^{(k-1)}$，其中 $\beta_{k-1}=\dfrac{(d^{(k-1)})^{\mathsf T}Ag_k}{(d^{(k-1)})^{\mathsf T}Ad^{(k-1)}}$（$k=1$ 时 $\beta_0=0$）；
   - 算步长 $\lambda_k=-\dfrac{g_k^{\mathsf T}d^{(k)}}{(d^{(k)})^{\mathsf T}Ad^{(k)}}$，更新 $x^{(k+1)}=x^{(k)}+\lambda_k d^{(k)}$。

   **如何高效算 $Ay$（附录 C.1）**：把策略写为「状态 $s\mapsto$ 分布参数 $\mu_\theta(s)\mapsto$ 分布」，则 $D_{\mathrm{KL}}(\pi_{\theta_{\mathrm{old}}}\|\pi_\theta)=\mathrm{kl}(\mu_\theta,\mu_{\mathrm{old}})$。求二阶导时二阶雅可比项因 $\mathrm{kl}'(\mu_{\mathrm{old}},\mu_{\mathrm{old}})=0$ 自动消失，只剩 $A=J^{\mathsf T}MJ$（$J=\partial\mu/\partial\theta$，$M=\mathrm{kl}''$ 是分布参数空间的简单矩阵）。且 TRPO 使用的是**解析 FIM**（对动作积分而非用采样动作的梯度外积 $\nabla\log\pi\nabla\log\pi^{\mathsf T}$），并在 **10% 子采样数据**上算 $Ay$、迭代 $k=10$ 次即可，使 CG 总开销与算一次梯度 $g$ 相当。

2. **计算最大允许步长 $\beta$**：
   把 CG 解出的搜索方向 $s\approx A^{-1}g$ 代入二次约束 $\frac12(\beta s)^{\mathsf T}A(\beta s)=\delta$，得：
   $$
   \beta=\sqrt{\frac{2\delta}{s^{\mathsf T}As}}
   $$
   其中 $s^{\mathsf T}As$ 只需一次 Fisher-向量乘积（甚至可直接复用 CG 的中间结果）。

3. **回溯线搜索（Backtracking Line Search）**：
   因为 $L_{\theta_{\mathrm{old}}}(\theta)$ 和 $\bar D_{\mathrm{KL}}(\theta_{\mathrm{old}},\theta)$ 都是**非线性**的，二次近似给出的 $\theta_{\mathrm{old}}+\beta s$ 未必真的满足真实 KL 约束、也未必真的提升了真实代理目标。因此从 $\beta$ 开始按指数衰减（$\alpha^j\beta,\ j=0,1,2,\dots$）试探，直到**同时满足** $\bar D_{\mathrm{KL}}(\theta_{\mathrm{old}},\theta)\le\delta$ 且 $L_{\theta_{\mathrm{old}}}(\theta)>L_{\theta_{\mathrm{old}}}(\theta_{\mathrm{old}})$ 为止。没有这一步，算法偶尔会迈出灾难性大步。

## 14.6 从 TRPO 到 PPO：为什么需要一阶近似

TRPO 在理论和实证上都很强，但工程上有三个硬伤：

1. **实现复杂、开销不小**：涉及二阶近似、HvP/Fisher-向量乘积、共轭梯度迭代、回溯线搜索，调试和扩展到超大规模模型都很麻烦。
2. **与参数共享架构不兼容**：在视觉任务（如 Atari）中，策略网络 $\pi_\theta$ 和价值网络 $V_\theta$ 通常共享卷积主干（甚至共享辅助任务特征），总损失同时包含策略项、价值误差项和熵正则项；TRPO 的纯策略 KL 硬约束很难干净地放进这种联合优化里。
3. **与含噪声层（如 Dropout）不兼容**：随机前向会破坏二阶曲率估计和线搜索的一致性。

**PPO（Proximal Policy Optimization，Schulman et al., 2017）的定位非常明确**：只用**一阶优化（SGD / Adam）**，在「采样一批数据」和「在这批数据上做 $K$ 轮小批量梯度上升」之间交替，做到**与 TRPO 相当甚至更好的数据效率与稳定性**，同时代码只比 vanilla 策略梯度多改几行。

## 14.7 PPO-Penalty：自适应 KL 惩罚系数

第一条思路最直接：既然 TRPO 理论上本来就建议用 KL 惩罚项（只是固定 $\beta$ 在不同任务、甚至同一任务不同阶段都很难调），那就让 **$\beta$ 根据每次更新后的实际 KL 散度自适应调整**。

每次更新执行两步：
1. 用若干轮小批量 SGD/Adam 最大化带 KL 惩罚的目标函数：
   $$
   L^{\mathrm{KLPEN}}(\theta)=\hat{\mathbb{E}}_t\left[\frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\mathrm{old}}}(a_t\mid s_t)}\hat A_t-\beta D_{\mathrm{KL}}\bigl(\pi_{\theta_{\mathrm{old}}}(\cdot\mid s_t)\,\|\,\pi_\theta(\cdot\mid s_t)\bigr)\right]
   $$
2. 计算本次更新后的经验平均 KL 散度 $d=\hat{\mathbb{E}}_t\bigl[D_{\mathrm{KL}}(\pi_{\theta_{\mathrm{old}}}(\cdot\mid s_t)\|\pi_\theta(\cdot\mid s_t))\bigr]$，按目标值 $d_{\mathrm{target}}$ 调整 $\beta$：
   - 若 $d<d_{\mathrm{target}}/1.5$，则 $\beta\leftarrow\beta/2$（步子迈太小，放松惩罚）；
   - 若 $d>1.5\times d_{\mathrm{target}}$，则 $\beta\leftarrow 2\beta$（步子迈太大，加重惩罚）；
   - 否则 $\beta$ 保持不变。

$\beta$ 的初值不敏感，算法会很快把它调到合适量级。虽然 PPO-Penalty 显著优于固定 $\beta$，但实验表明它的整体表现仍不如更简单的 **PPO-Clip**。

## 14.8 PPO-Clip：截断替代目标与悲观下界

记新旧策略的概率比为 $r_t(\theta)=\dfrac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\mathrm{old}}}(a_t\mid s_t)}$（更新起点处 $r_t(\theta_{\mathrm{old}})=1$）。TRPO 优化的未约束代理目标（源自 CPI）是 $L^{\mathrm{CPI}}(\theta)=\hat{\mathbb{E}}_t[r_t(\theta)\hat A_t]$。

PPO-Clip 提出的核心目标函数如下（超参数通常取 $\epsilon=0.2$）：

$$
L^{\mathrm{CLIP}}(\theta)=\hat{\mathbb{E}}_t\left[\min\Bigl(r_t(\theta)\hat A_t,\ \mathrm{clip}\bigl(r_t(\theta),\,1-\epsilon,\,1+\epsilon\bigr)\hat A_t\Bigr)\right]
$$

**不要只看 $\mathrm{clip}$，真正精妙的是外层那个 $\min$**（对照上图右两幅曲线）：

| 情形 | 优化方向 | 越过「变好」边界时 | 越过「变差」边界时 |
|---|---|---|---|
| **$\hat A_t>0$**（好动作） | 想增大 $r_t(\theta)$ | $r_t>1+\epsilon$：$\min$ 选中截断项 $(1+\epsilon)\hat A_t$，**梯度变 $0$**，不再继续推高概率 | $r_t<1-\epsilon$：$\min$ 选中未截断项 $r_t\hat A_t$，**保留正梯度**，把走偏的策略拉回来 |
| **$\hat A_t<0$**（坏动作） | 想减小 $r_t(\theta)$ | $r_t<1-\epsilon$：$\min$ 选中截断项 $(1-\epsilon)\hat A_t$，**梯度变 $0$**，不再继续压低概率 | $r_t>1+\epsilon$：$\min$ 选中未截断项 $r_t\hat A_t$，**保留负梯度**，把走偏的策略拉回来 |

**一句话看穿它的设计**：$L^{\mathrm{CLIP}}$ 对「让目标变好」的越界更新一律封顶截断（消除把 $r_t$ 推离 $[1-\epsilon,1+\epsilon]$ 的动机），对「让目标变差」的越界更新则毫不手软地保留原值（保留纠偏梯度）。因此：
- 它始终是 $L^{\mathrm{CPI}}$ 的**悲观下界（pessimistic lower bound）**，与 TRPO 构造下界的哲学一脉相承；
- 在 $\theta_{\mathrm{old}}$（即 $r=1$）附近，$L^{\mathrm{CLIP}}$ 与 $L^{\mathrm{CPI}}$ 一阶完全一致；远离 $\theta_{\mathrm{old}}$ 时自动抑制过度更新。

> **补充（不可微点在工程上为何不成问题）** $L^{\mathrm{CLIP}}$ 在折点 $r_t=1-\epsilon$ 与 $r_t=1+\epsilon$ 处不可微。工程上不构成障碍，原因有二：（1）这两个孤立点的勒贝格测度为 $0$，浮点优化中精确踩中的概率几乎为零；（2）PyTorch 等自动微分框架对 `min` / `clip` 这类分段函数会自动取**次梯度**（左导数或右导数），梯度流完全正常。

## 14.9 完整的 Actor-Critic 风格 PPO：联合损失、GAE 与算法流程

当策略和价值函数共享神经网络参数时，必须把策略替代项、价值函数回归误差和熵正则项合并到一个目标函数里同时最大化：

$$
L_t^{\mathrm{CLIP+VF+S}}(\theta)=\hat{\mathbb{E}}_t\Bigl[L_t^{\mathrm{CLIP}}(\theta)-c_1 L_t^{\mathrm{VF}}(\theta)+c_2 S[\pi_\theta](s_t)\Bigr]
$$

三项各自的分工非常清楚：

1. **策略项 $L_t^{\mathrm{CLIP}}(\theta)$**：在信赖区间内提升高优势动作的概率。
2. **价值函数平方误差项 $L_t^{\mathrm{VF}}(\theta)=\bigl(V_\theta(s_t)-V_t^{\mathrm{target}}\bigr)^2$**（前有负号，最大化总目标即最小化误差）：
   - 对长度为 $T$ 的轨迹段（Rollout Buffer），目标回报 $V_t^{\mathrm{target}}=\hat A_t^{\mathrm{GAE}}+V_{\theta_{\mathrm{old}}}(s_t)$；
   - **关键细节**：计算 $V_t^{\mathrm{target}}$ 用的是固定的旧参数 $\theta_{\mathrm{old}}$（不回传梯度），正在被更新的只有 $V_\theta(s_t)$，这与 [[12-深度值函数逼近与 DQN]] 中固定目标网络的道理相通。
3. **策略熵奖励项 $S[\pi_\theta](s_t)$**：鼓励分布保持不确定性、防止策略过早塌缩为次优确定性策略（回应 §14.1 的第二个痛点）：
   $$
   H\bigl(\pi_\theta(\cdot\mid s_t)\bigr)=\begin{cases}
   -\sum_{a\in\mathcal{A}}\pi_\theta(a\mid s_t)\log\pi_\theta(a\mid s_t), & \text{离散动作空间}\\[4pt]
   \dfrac12\log\bigl(2\pi e\,\sigma_\theta^2(s_t)\bigr), & \text{一维高斯连续动作}
   \end{cases}
   $$
   （连续控制若用独立网络，实验中常省去熵项；Atari 等视觉任务常取 $c_1=1,\ c_2=0.01$。）

### 14.9.1 截断版广义优势估计（GAE）

现代 PPO 通常采用 A3C 风格的固定长度轨迹段（每个并行 actor 跑 $T$ 步，$T$ 远小于整幕长度，天然兼容 RNN）。对应的**截断版 GAE**（Schulman et al., 2015a）定义为：

$$
\hat A_t=\delta_t+(\gamma\lambda)\delta_{t+1}+(\gamma\lambda)^2\delta_{t+2}+\cdots+(\gamma\lambda)^{T-t-1}\delta_{T-1}
$$

其中单步 TD 误差 $\delta_t=r_t+\gamma V(s_{t+1})-V(s_t)$。

这与 [[10-n 步自举]] 和 [[11-值函数逼近与 TD(λ)]] 里的 $\lambda$-回报是**同一个偏差-方差调节旋钮**：
- $\lambda=0$：$\hat A_t=\delta_t=r_t+\gamma V(s_{t+1})-V(s_t)$，单步 TD 优势（方差最小、偏差最大）；
- $\lambda=1$：$\hat A_t=-V(s_t)+\sum_{k=t}^{T-1}\gamma^{k-t}r_k+\gamma^{T-t}V(s_T)$，完全裂项为 $T-t$ 步截断回报减基线（偏差最小、方差最大）；
- 实践中常取 $\gamma=0.99,\ \lambda=0.95$，在偏差与方差之间取得极佳折中。

### 14.9.2 PPO（Actor-Critic 风格）完整算法流程

```text
for iteration = 1, 2, ... do
    for actor = 1, 2, ..., N do        # N 个并行智能体同时采样
        用旧策略 π_{θ_old} 在环境中运行 T 个时间步
        用截断 GAE 计算优势估计 Â_1, ..., Â_T 与目标值 V_t^{target}
    end for
    在收集到的 NT 条样本上，用 Adam 对目标函数 L^{CLIP+VF+S}(θ) 优化 K 轮（minibatch 大小 M ≤ NT）
    θ_old ← θ
end for
```

## 14.10 策略梯度、TRPO 与 PPO 的全景对照与实证结论

### 14.10.1 三代策略优化方法对照

| 维度 | Vanilla PG (REINFORCE / A2C) | TRPO | PPO (Clip) |
|---|---|---|---|
| 目标函数 | $\hat{\mathbb{E}}_t[\log\pi_\theta(a_t\mid s_t)\hat A_t]$ | $\hat{\mathbb{E}}_t[r_t(\theta)\hat A_t] $\hat{\mathbb{E}}_t[\min(r_t\hat A_t,\mathrm{clip}(r_t,1\pm\epsilon)\hat A_t)]$ |
| 步长控制机制 | 固定学习率 $\alpha$（易崩溃） | 硬约束 $\bar D_{\mathrm{KL}}(\theta_{\mathrm{old}},\theta)\le\delta$ + 线搜索 | 概率比截断（软约束/悲观下界） |
| 优化器阶数 | 一阶（SGD / Adam） | **二阶**（FIM + 共轭梯度 + 线搜索） | **一阶**（SGD / Adam） |
| 单批数据复用 | 只能更新 1 步 | 每批求解 1 次信赖域子问题 | 可安全做 **$K$ 轮小批量更新**（如 $K=3\sim 15$） |
| 参数共享 / Dropout | 兼容 | **不兼容** | **完全兼容** |
| 理论保证 | 局部收敛（需极小步长） | 近似于单调改进 MM 下界 | 启发式悲观下界，经验鲁棒性极佳 |

### 14.10.2 两篇原论文的核心实证结论

- **TRPO（MuJoCo 运动控制 + 7 款 Atari 游戏）**：
  - 使用通用神经网络（连续控制用高斯策略 MLP，Atari 用 3.35 万参数 CNN）和统一 $\delta=0.01$，几乎不调参就能从零学出游泳、单足跳跃、双足行走步态及游戏策略。
  - **关键消融**：固定 KL 约束显著比固定惩罚系数的 NPG 更鲁棒（NPG 在 Hopper/Walker 上无法学会向前移动）；无导数方法 CEM/CMA 随参数规模增大样本复杂度急剧恶化；平均 KL 约束与理论上更严格的最大 KL 约束效果接近。
- **PPO（7 个 MuJoCo 连续控制 + 3D Roboschool 人形机器人 + 49 款 Atari 游戏）**：
  - **替代目标消融（7 个 MuJoCo 环境、21 次运行平均标准化得分）**：无截断/惩罚得分为 **$-0.39$**（在 HalfCheetah 上彻底崩溃，不如随机策略）；固定 KL 最高 **$0.72$**（$\beta=3$）；自适应 KL 最高 **$0.74$**（$d_{\mathrm{target}}=0.01$）；**PPO-Clip（$\epsilon=0.2$）最高 $0.82$**，全面领先。
  - **Atari 49 款游戏对比**：按「整个训练期间平均回报」（衡量样本效率与学习速度），PPO 赢 **30** 款（ACER 18 款，A2C 1 款）；按「最后 100 回合平均回报」（最终性能），PPO 赢 **19** 款，略逊于带经验回放的 ACER（28 款），但实现复杂度低了一个量级。

> **补充（本讲用到的信息论概念）** 课件第 34–35 页回顾了熵 $H(X)=-\sum_i p_i\log p_i$、交叉熵 $H(P,Q)=-\int P(x)\log Q(x)\,\mathrm{d}x$ 与 KL 散度 $D_{\mathrm{KL}}(P\|Q)=\mathbb{E}_{x\sim P}\bigl[\log\frac{P(x)}{Q(x)}\bigr]$。更系统的性质（Gibbs 不等式、Pinsker 不等式、链式法则）见信息论系列 [[01-熵、相对熵与互信息]]。在 TRPO/PPO 里它们各司其职：**KL 散度**度量新旧策略分布距离以限制步长，**策略熵**衡量动作随机性以维持探索。

## 14.11 小结

| 内容                        | 核心结论                                                                                                                                              |                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 策略梯度的核心痛点                 | 策略决定数据分布，步长迈坏导致「差策略 $\to$ 差数据 $\to$ 策略崩溃」                                                                                                         |                                                             |
| 性能差异引理                    | $\eta(\tilde\pi)=\eta(\pi)+\sum_s\rho_{\tilde\pi}(s)\sum_a\tilde\pi(a\mid s)A_\pi(s,a)$                                                           |                                                             |
| 局部替代函数 $L_\pi(\tilde\pi)$ | 用 $\rho_\pi$ 替换 $\rho_{\tilde\pi}$，再配合重要性采样；在 $\theta_{\mathrm{old}}$ 处与 $\eta$ 一阶匹配                                                              |                                                             |
| TRPO 单调改进定理               | $\eta(\tilde\pi)\ge L_\pi(\tilde\pi)-C D_{\mathrm{KL}}^{\max}(\pi,\tilde\pi)$，$C=\frac{4\epsilon\gamma}{(1-\gamma)^2}$，属 MM 算法                    |                                                             |
| 实用 TRPO 四步近似              | 惩罚项 $\to$ 硬约束 $\delta$；最大 KL $\to$ 平均 KL；蒙特卡洛估计（Single Path / Vine）；线性+二次近似 + CG + 线搜索                                                            |                                                             |
| Fisher 信息矩阵               | $A=\nabla_\theta^2\bar D_{\mathrm{KL}}(\theta_{\mathrm{old}},\theta)\big                                                                          | _{\theta_{\mathrm{old}}}$ 是 KL 散度的局部曲率；自然梯度 $A^{-1}g$ 坐标系无关 |
| 高效求解                      | CG 只依赖 Fisher-向量乘积 $y\mapsto J^{\mathsf T}MJy$（10% 子采样、10 步迭代），最大步长 $\beta=\sqrt{2\delta/(s^{\mathsf T}As)}$ 后做回溯线搜索                              |                                                             |
| PPO-Penalty               | 无约束目标 $r_t\hat A_t-\beta D_{\mathrm{KL}}$，按实际 KL 与 $d_{\mathrm{target}}$ 的比值乘/除 $2$ 动态调 $\beta$                                                   |                                                             |
| PPO-Clip                  | $\min(r_t\hat A_t,\mathrm{clip}(r_t,1-\epsilon,1+\epsilon)\hat A_t)$；「变好越界截断、变差越界保留」，是 $L^{\mathrm{CPI}}$ 的悲观下界                                   |                                                             |
| 完整 PPO 与 GAE              | $L^{\mathrm{CLIP}}-c_1 L^{\mathrm{VF}}+c_2 S[\pi_\theta]$ + 截断 GAE $\hat A_t=\sum_{l=0}^{T-t-1}(\gamma\lambda)^l\delta_{t+l}$ + 并行采样 + $K$ 轮 Adam |                                                             |

---

## 订正

以下勘误核对自课程课件《强化学习原理：TRPO 及 PPO》以及两篇论文中文翻译版：

1. **课件第 11–12 页定理 1 与系数 $C$ 的分子写成了 $2\varepsilon\gamma$，与同页右侧嵌入的原文 Algorithm 1 截图（$C=4\epsilon\gamma/(1-\gamma)^2$）自相矛盾**。系数 $2$ 来自 Kakade & Langford (2002) 的混合策略下界（TRPO 论文式 6），而 TRPO 推广到任意随机策略的定理 1（论文式 8）系数是 **$4$**。另外，若从 $D_{\mathrm{TV}}^2$ 换到 $D_{\mathrm{KL}}$ 时采用紧版 Pinsker 不等式 $D_{\mathrm{TV}}(p\|q)^2\le\frac12 D_{\mathrm{KL}}(p\|q)$，系数确实可以减半为 $2$；但论文与课件第 12 页写的都是更松的 $D_{\mathrm{TV}}^2\le D_{\mathrm{KL}}$，此时 $C$ 应与定理 1 一致为 $\frac{4\epsilon\gamma}{(1-\gamma)^2}$。

2. **PPO 原论文式 (11)、翻译版第 5 页式 (11) 以及课件第 29 页的截断 GAE 末项指数写成了 $(\gamma\lambda)^{T-t+1}\delta_{T-1}$，应为 $(\gamma\lambda)^{T-t-1}\delta_{T-1}$**。代入末步 $t=T-1$ 立即可验：$\hat A_{T-1}=\delta_{T-1}=(\gamma\lambda)^0\delta_{T-1}$，指数必须是 $(T-1)-(T-1)=0=T-t-1$。同理，PPO 翻译版第 14 页与课件第 30 页中，$V_t^{\mathrm{target}}$ 的求和上界误写为 $T$（应为 $\sum_{i=t}^{T-1}\gamma^{i-t}r_i+\gamma^{T-t}V_\theta(s_T)$，否则多加了 $r_T$），下一行 $\hat A_t^{\mathrm{GAE}}$ 展开中 $r_{T-1}$ 的系数也误写为 $\gamma^{T-t+1}$（应为 $\gamma^{T-t-1}$）。

3. **课件第 19 页共轭梯度法 Step 3 中 $\beta_{k-1}$ 的分母写成了 $(d^{(k-1)})^{\mathsf T}Ad^{(k)}$，存在循环依赖，应为 $(d^{(k-1)})^{\mathsf T}Ad^{(k-1)}$**。计算 $\beta_{k-1}$ 时新的共轭方向 $d^{(k)}=-g_k+\beta_{k-1}d^{(k-1)}$ 尚未生成，分母必须是上一步方向 $d^{(k-1)}$ 自身的二次型。

4. **课件第 9 页由求和改期望时，下一行写 $L_\pi(\tilde\pi)$ 漏掉了归一化系数 $\frac{1}{1-\gamma}$**。在「求 $\arg\max_\theta L_{\theta_{\mathrm{old}}}(\theta)$」时，去掉正的常数 $\frac{1}{1-\gamma}$ 不影响最优解；但写成等式 $L_\pi(\tilde\pi)=\eta(\pi)+\mathbb{E}_{s\sim\bar\rho_{\mathrm{old}},a\sim\pi_{\theta_{\mathrm{old}}}}[\cdots]$ 时左右量级差了 $\frac{1}{1-\gamma}$ 倍（$\gamma=0.99$ 时差 100 倍），会破坏第 10 页「$\nabla_\theta L_{\pi_{\theta_{\mathrm{old}}}}(\pi_\theta)\big|_{\theta_{\mathrm{old}}}=\nabla_\theta\eta(\pi_\theta)\big|_{\theta_{\mathrm{old}}}$」的等号。

5. **课件第 27 页 PPO-Penalty 目标函数与第 28 页文字中，待优化参数 $\theta$ 与 $\theta'$ 混用**。第 27 页写作 $\arg\max_\theta\mathbb{E}[\frac{\pi_{\theta'}(a\mid s)}{\pi_{\theta_k}(a\mid s)}\cdots]$，外层优化变量是 $\theta$，内层分子却写 $\theta'$，应统一为对同一个待更新参数求极大。

6. **课件第 35 页交叉熵公式 $H(P,Q)=-\mathbb{E}_{P(x)}Q(x)=-\int P(x)\log Q(x)\,\mathrm{d}x$ 中间漏了 $\log$**，应为 $-\mathbb{E}_{x\sim P}[\log Q(x)]$。

7. **TRPO 翻译版附录 B 第 21 页有两处笔误**：式 (50) 倒数第二行把 $\sum_a(\tilde\pi-\pi)p(s'\mid s,a)$ 误写为 $p_\pi(s'\mid s)-p_{\tilde\pi}(s'\mid s)$（减号前后写反，应为 $p_{\tilde\pi}-p_\pi$）；同页下方推导 $\|\Delta\|_1$ 时左侧误标为 $\|\Delta\|_\infty$（右侧按列求和取最大，实际上正是矩阵的 $\ell_1$ 算子范数 $\|\Delta\|_1$）。

8. **课件第 6 页策略改善理论推导第 5 行与第 7 行的状态下标各漏加了 1**：第 5 行应为 $\mathbb{E}_{\pi'}[R_{t+2}+\gamma v_\pi(s_{t+2})\mid s_{t+1},a_{t+1}=\pi'(s_{t+1})]$，第 7 行末尾应为 $\gamma^3 v_\pi(s_{t+3})$。

---

系列：[[01-强化学习概论]] · [[02-多臂赌博机]] · [[03-马尔科夫决策过程]] · [[04-贝尔曼方程与状态值]] · [[05-最优策略与贝尔曼最优性方程]] · [[06-动态规划方法]] · [[07-公式推导全集]] · [[08-蒙特卡洛方法]] · [[09-MC 与 TD]] · [[10-n 步自举]] · [[11-值函数逼近与 TD(λ)]] · [[12-深度值函数逼近与 DQN]] · [[13-策略梯度方法]] · [[14-TRPO 与 PPO]]
