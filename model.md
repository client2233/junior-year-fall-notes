# 面向信息性不规则临床随访的潜在状态与联合观测过程建模（离散 CT-HMM → 连续扩散 SDE 两阶段框架）

---

## 一、 研究背景、科学问题、研究边界与两阶段总览

### 1.1 临床数据结构

在 HIV/AIDS 抗病毒治疗（ART）长期随访队列中，原始数据由两张通过 `病例报告ID` 关联的临床表组成：

* **静态患者基线表**：包含人口学特征（性别代码、出生日期、婚姻状况代码）、基线临床特征（WHO临床分期、最可能感染途径、初始CD4检测值、初始VL检测值）及关键时间锚点（确诊HIV抗体阳性时间、本次艾滋病抗病毒治疗开始日期）。
* **动态纵向随访表**：记录随访时间戳（时间步日期、随访日期、ART启动以来时间）、观察性治疗方案以及多维生理生化指标（免疫病毒学指标：`CD4`、`CD8`、`CD4T(%)`、`HIV病毒载量`；安全性与代谢指标：`白细胞计数`、`血小板`、`血红蛋白`、`血肌酐`、`甘油三酯`、`总胆固醇`、`血糖`、`ALT`、`AST`、`T.BIL`）。

统一定义 ART 启动以来的连续相对时间坐标（以天或年为统一连续单位）：
$$t_{ij} = \frac{\text{随访日期}_{ij} - \text{ART开始日期}_i}{\text{时间单位}} \ge 0$$

### 1.2 核心科学问题

> 在长期临床随访队列中，患者潜在生理状态在连续时间上持续演化，而复诊时刻、化验项目选择（异步缺失）以及检测记录（含病毒载量检测下限左删失）均可能共同依赖于潜在病情及既往观测历史。如何在统一概率框架下联合建模潜在生理状态与信息性观测过程，并利用不规则、异步、含删失的纵向数据实现可靠的连续时间概率预测？

### 1.3 第一阶段研究边界

为保证数学严谨性与实证可验证性，本阶段明确以下研究边界：

1. **条件预测设定（非因果推断）**：治疗方案通常由医生依据既往病情与副作用动态调整，因此给定治疗路径的条件预测 $\mathbb{P}(\cdot \mid \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]})$ 属于**观察性情景下的条件预测**，不宣称估计更换治疗方案的干预因果效应；未来治疗路径未知时，须按预设临床情景路径进行外推，严禁泄漏未来实际用药记录。
2. **核心任务聚焦**：主任务聚焦于**固定未来时间点（Fixed-Horizon）的连续时间概率预测**；将“下一次自然复诊时刻的联合预测”作为第二阶段扩展任务。
3. **终止事件边界**：行政性观察截止按右删失处理；死亡、失访、转院等潜在信息性终止事件在第一阶段进行全面审计与敏感性报告，暂不全部并入主模型。

### 1.4 两阶段模型演进总览

为兼顾**临床可解释性、推断精确性**与**多维连续指标的精细外推能力**，整体建模按“先离散后连续”分为两个严格共享同一观测机制的递进部分：

| 研究部分 | 潜在状态空间 | 连续时间动力学 | 滤波与似然推断 | 核心定位与优势 |
| :--- | :--- | :--- | :--- | :--- |
| **第一部分**<br>Informative CT-HMM | 有限离散状态<br>$Z_t \in \{1, \dots, S\}$ | 连续时间马尔可夫链<br>生成元矩阵 $\mathbf{Q}(\mathbf{u}_t)$ | **精确闭式矩阵指数滤波**<br>（零近似误差） | 临床分期可解释性强；快速验证信息性复诊（IP）、检测掩码（IO）与左删失信号；提供精确解析基线 |
| **第二部分**<br>Controlled OU / SDE | 低维连续向量<br>$\mathbf{X}_t \in \mathbb{R}^K$ | 受控线性扩散 / 非齐次扩散 / Switching OU / Neural SDE | Kalman $\to$ Gaussian ADF/EKF $\to$ 粒子滤波 | 刻画多维指标的连续平滑演变与精细外推，消除离散状态的阶梯效应与组合爆炸 |

下文均针对任意独立患者展开（略去患者下标，以 $i$ 索引复诊次序），底层完备概率空间记为 $(\Omega, \mathcal{F}, \mathbb{P})$。

---

## 二、 第一部分：离散潜在状态——信息性连续时间隐马尔可夫模型（Informative CT-HMM）

本部分将患者潜在生理状态建模为有限个具有临床意义的离散状态（如免疫受损期、急性免疫重建期、稳定抑制期、病毒学反弹期、代谢/肝毒性风险期等）。全文约定离散状态分布向量 $\boldsymbol{\pi}_t \in \Delta^{S-1}$ 均为 **$1 \times S$ 行向量**（满足 $\boldsymbol{\pi}_t \mathbf{1} = 1$）。

### 2.1 基线初始状态与连续时间马尔可夫链（CTMC）

1. **初始状态先验**：给定静态基线协变量 $\mathbf{s} \in \mathcal{S}_0$，$t = 0$ 时刻初始潜在状态 $Z_0 \in \{1, \dots, S\}$ 的分布为：
   $$\boldsymbol{\pi}_0(\mathbf{s}) = \operatorname{softmax}\big(f_\theta(\mathbf{s})\big) \in \Delta^{S-1}$$
2. **状态转移生成元矩阵**：潜在状态 $\{Z_t\}_{t \ge 0}$ 在连续时间上按生成元矩阵（转移速率矩阵）$\mathbf{Q}(\mathbf{u}_t) \in \mathbb{R}^{S \times S}$ 演化，其中治疗方案 $\mathbf{u}_t$ 为分段常值路径：
   * 非对角元素 $q_{ab}(\mathbf{u}) \ge 0$（$a \neq b$）为方案 $\mathbf{u}$ 下从状态 $a$ 跃迁至状态 $b$ 的瞬时转移速率；
   * 对角元素满足 $q_{aa}(\mathbf{u}) = -\sum_{b \neq a} q_{ab}(\mathbf{u})$，即 $\mathbf{Q}(\mathbf{u})\mathbf{1} = \mathbf{0}$。

   在 $\mathbf{u}$ 保持恒定的任意时间跨度 $\Delta t$ 内，不考虑观测滤波时的转移概率矩阵由矩阵指数精确给出：
   $$\mathbf{P}(\Delta t; \mathbf{u}) = \exp\big(\mathbf{Q}(\mathbf{u})\Delta t\big)$$
   天然严格满足 Chapman–Kolmogorov 恒等式 $\mathbf{P}(\Delta t_1 + \Delta t_2; \mathbf{u}) = \mathbf{P}(\Delta t_1; \mathbf{u})\mathbf{P}(\Delta t_2; \mathbf{u})$。

### 2.2 信息性观测机制（复诊强度、异步掩码与 VL 左删失）

1. **信息性复诊点过程**：在离散状态 $Z_{t^-} = s$ 下，基础复诊强度为 $\lambda_s > 0$，记对角强度矩阵 $\boldsymbol{\Lambda} = \operatorname{diag}(\lambda_1, \dots, \lambda_S)$。若复诊强度显著依赖距上次复诊已过时间 $a_t = t - T_{N_{t^-}}$（例如 90 天定期开药高峰），可将 $a_t$ 划分为若干临床分段（如 0–30天、30–90天、90–180天、>180天），每段内取常对角矩阵 $\boldsymbol{\Lambda}^{(k)}$，依然保持纯矩阵指数闭式计算。
2. **异步检测掩码过程**：第 $i$ 次复诊到达时刻 $T_i$，记 $\mathbf{H}_{T_i^-}$ 为复诊到达前（不含本次复诊掩码 $\mathbf{M}_i$ 与化验值 $\mathbf{Y}_i^{\text{obs}}$）的历史特征（含到达间隔 $a_{T_i} = T_i - T_{i-1}$）。给定 $Z_{T_i} = s$，二值掩码 $\mathbf{M}_i = \mathbf{m}_i \in \{0, 1\}^D$ 的条件概率为：
   $$q_\theta(\mathbf{m}_i \mid s, \mathbf{H}_{T_i^-}) = \prod_{d=1}^D q_{\theta, d}(s, \mathbf{H}_{T_i^-})^{m_{i,d}} \Big(1 - q_{\theta, d}(s, \mathbf{H}_{T_i^-})\Big)^{1 - m_{i,d}}$$
   *(注：若临床化验存在明显的“检查套餐”共现，如肝功、血常规、血脂成套开具，可将 $D$ 维单指标掩码归并为套餐组掩码或引入低维潜套餐变量，避免独立性假设导致的证据重复计权。)*
3. **观测发射与 VL 自适应左删失**：给定 $Z_{T_i} = s$，仅对实际检出通道（$m_{i,d}=1$）求积 $\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid s, \mathbf{m}_i) = \prod_{d: m_{i,d}=1} \ell_{\theta, d}(y_{i,d}^{\text{obs}} \mid s)$：
   * **常规连续指标（$d \neq d_{\text{VL}}$）**：$Y_{i,d} \mid Z_{T_i}=s, M_{i,d}=1 \sim \mathcal{N}(\mu_{s,d}, \sigma_{s,d}^2)$；
   * **HIV 病毒载量左删失（$d = d_{\text{VL}}$，对数 VL 尺度）**：设第 $i$ 次检测下限为 $c_i$，删失指示 $\delta_i = \mathbb{I}(Y_{i,\text{VL}}^* \le c_i)$，观测量 $y_{i,\text{VL}}^{\text{obs}} = (y_{i,\text{VL}}, \delta_i)$：
     $$\ell_{\theta, \text{VL}}\big(y_{i, \text{VL}}^{\text{obs}} \mid s\big) = \begin{cases} \displaystyle \Phi\left( \frac{c_i - \mu_{s, \text{VL}}}{\sigma_{s, \text{VL}}} \right), & \delta_i = 1 \text{（低于检测下限，左删失）} \\[12pt] \displaystyle \frac{1}{\sigma_{s, \text{VL}}}\phi\left( \frac{y_{i, \text{VL}} - \mu_{s, \text{VL}}}{\sigma_{s, \text{VL}}} \right), & \delta_i = 0 \text{（定量检出）} \end{cases}$$
     其中 $\Phi(\cdot)$ 与 $\phi(\cdot)$ 分别表示标准正态分布的 CDF 与 PDF。

### 2.3 精确连续时间前向滤波与一步闭式联合似然

在 CT-HMM 中，无复诊生存滤波、三步贝叶斯更新与左删失非高斯似然全部存在**零近似误差的精确闭式解**：

1. **无复诊区间联合前推（$t \in (T_{i-1}, T_i)$）**：未归一化滤波行向量 $\tilde{\boldsymbol{\pi}}_t$ 满足线性微分方程 $\frac{d\tilde{\boldsymbol{\pi}}_t}{dt} = \tilde{\boldsymbol{\pi}}_t (\mathbf{Q}(\mathbf{u}_t) - \boldsymbol{\Lambda})$。在常值区间 $\Delta T_i = T_i - T_{i-1}$ 上（若存在换药或 $a_t$ 分段切换，则按切点分段连乘矩阵指数）：
   $$\tilde{\boldsymbol{\pi}}_i^- = \boldsymbol{\pi}_{i-1}^+ \exp\!\Big(\big(\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda}\big)\Delta T_i\Big)$$
   利用 $\mathbf{Q}\mathbf{1} = \mathbf{0}$，其元素和 $Z_i^{\text{surv}} \triangleq \tilde{\boldsymbol{\pi}}_i^- \mathbf{1} = \exp\big(-\int_{T_{i-1}}^{T_i} \bar{\lambda}_{r^-}\,dr\big)$ 精确等于区间无复诊生存概率，归一化后的 $\boldsymbol{\pi}_i^- = \tilde{\boldsymbol{\pi}}_i^- / Z_i^{\text{surv}}$ 即为复诊前精确滤波分布。
2. **复诊时刻 $T_i$ 的精确三步顺序贝叶斯更新**：构造 $1 \times S$ 似然向量 $\boldsymbol{\lambda} = (\lambda_1, \dots, \lambda_S)$、$\mathbf{q}_i = (q_\theta(\mathbf{m}_i \mid 1, \mathbf{H}_{T_i^-}), \dots, q_\theta(\mathbf{m}_i \mid S, \mathbf{H}_{T_i^-}))$、$\boldsymbol{\ell}_i = (\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid 1, \mathbf{m}_i), \dots, \ell_\theta(\mathbf{y}_i^{\text{obs}} \mid S, \mathbf{m}_i))$，通过逐元素乘法（$\odot$）一步完成更新：
   $$\tilde{\boldsymbol{\pi}}_i^+ = \tilde{\boldsymbol{\pi}}_i^- \odot \boldsymbol{\lambda} \odot \mathbf{q}_i \odot \boldsymbol{\ell}_i, \qquad C_i \triangleq \tilde{\boldsymbol{\pi}}_i^+ \mathbf{1}, \qquad \boldsymbol{\pi}_i^+ = \frac{\tilde{\boldsymbol{\pi}}_i^+}{C_i}$$
   标量因子 $C_i$ 严格等于区间生存概率与三步链式边缘似然的乘积：$C_i = Z_i^{\text{surv}} \cdot \bar{\lambda}_i \cdot \bar{q}_i(\mathbf{m}_i \mid \Delta N_i = 1) \cdot \bar{\ell}_i(\mathbf{y}_i^{\text{obs}} \mid \Delta N_i = 1, \mathbf{m}_i)$。
3. **行政截止右删失项与精确负对数似然**：令 $N = N_{T_{\text{end}}}$ 为 $(0, T_{\text{end}}]$ 内总复诊次数，末段无复诊生存概率为：
   $$C_{\text{end}} = \boldsymbol{\pi}_N^+ \exp\!\Big(\big(\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda}\big)(T_{\text{end}} - T_N)\Big) \mathbf{1}$$
   单患者完整轨迹的**精确负对数似然（Exact Marginal NLL）**为：
   $$\mathcal{L}_{\mathrm{NLL}}^{\text{CT-HMM}}(\theta) = -\sum_{i=1}^{N} \log C_i - \log C_{\text{end}}$$
   *(注：若动态随访表在 $T_0 = 0$ 存在超出静态基线 $\mathbf{s}$ 的化验记录，则并入基线或于 $t=0$ 执行一次初始观测更新并计入对应似然。)*

### 2.4 精确闭式连续时间预测公式

给定当前滤波分布 $\boldsymbol{\pi}_t$ 与未来治疗情景路径 $\mathbf{u}_{[t, t+\Delta]}$，预测先验分布为 $\boldsymbol{\pi}_{t+\Delta \mid t} = \boldsymbol{\pi}_t \exp(\mathbf{Q}(\mathbf{u})\Delta)$：

* **常规连续指标**：精确 $S$ 成分高斯混合分布 $p(Y_{t+\Delta, d} = y \mid \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}) = \sum_{s=1}^S \pi_{t+\Delta \mid t}(s)\,\mathcal{N}(y \mid \mu_{s,d}, \sigma_{s,d}^2)$；
* **HIV 病毒载量双口径预测（对数 VL 尺度）**：在检测下限 $c$ 处点概率质量 $p_c = \sum_{s=1}^S \pi_{t+\Delta \mid t}(s)\,\Phi(\alpha_s)$（其中 $\alpha_s = \frac{c - \mu_{s,\text{VL}}}{\sigma_{s,\text{VL}}}$），临床记录值 $Y_{\text{VL}} = \max(Y_{\text{VL}}^*, c)$ 的精确条件期望为：
  $$\mathbb{E}\big[Y_{t+\Delta, \text{VL}} \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}\big] = \sum_{s=1}^S \pi_{t+\Delta \mid t}(s) \Big[ \mu_{s, \text{VL}} + \sigma_{s, \text{VL}}\phi(\alpha_s) + (c - \mu_{s, \text{VL}})\Phi(\alpha_s) \Big]$$
* **未来 $\Delta$ 时间窗复诊概率**（无需蒙特卡洛采样）：
  $$\mathbb{P}\big(\Delta T \le \Delta \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}\big) = 1 - \boldsymbol{\pi}_t \exp\!\Big(\big(\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda}\big)\Delta\Big) \mathbf{1}$$

### 2.5 从第一部分向第二部分过渡的实证诊断标准

在第一部分验证不同状态数 $S \in \{3, 4, 5, 6, 8\}$ 后，若出现以下任一现象即自然过渡至第二部分连续潜状态模型：
1. 多维指标（免疫 + 肝肾 + 血脂代谢）独立变化导致离散状态组合爆炸，增大 $S$ 仍无法消除连续指标（如 CD4 长期平滑爬坡）的阶梯状预测误差与残差自相关；
2. 连续模型在相同 Rolling-Origin 划分下的 NLL、CRPS 或长跨度外推稳定性显著优于 CT-HMM；同时第一部分学得的临床状态转移规律可直接沉淀为医学发现或用于构建第二部分的**体制切换模型（Switching Controlled OU）**。

---

## 三、 第二部分：连续潜在状态——受控扩散与联合随机过程建模

将离散潜在状态 $Z_t \in \{1, \dots, S\}$ 推广至连续低维潜在生理状态过程 $\{\mathbf{X}_t\}_{t \ge 0}$：

### 3.1 基线协变量与初始潜在状态

设静态基线协变量向量为 $\mathbf{s} \in \mathcal{S}_0$，在 $t = 0$ 时刻诱导潜在生理状态的初始高斯先验分布：
$$\mathbf{X}_0 \mid \mathbf{s} \sim \pi_0(\cdot \mid \mathbf{s}) = \mathcal{N}\big(\boldsymbol{\mu}_0(\mathbf{s}), \, \mathbf{P}_0(\mathbf{s})\big)$$

### 3.2 连续时间潜在生理状态过程

令连续时间潜在生理状态过程 $\{\mathbf{X}_t\}_{t \ge 0}$ 取值于 $\mathbb{R}^K$，驱动各项临床指标共同演化；令 $\{\mathbf{u}_t\}_{t \ge 0}$ 取值于 $\mathcal{U}$，表示随时间变化的治疗方案控制路径（在两次方案变更之间设为分段常值路径）。遵循“先简后繁”的建模谱系：

* **第一版（受控线性扩散 / 均值回复 OU 过程，Controlled OU）**：
  $$d\mathbf{X}_t = \big(\mathbf{A}\mathbf{X}_t + \mathbf{B}\mathbf{u}_t + \mathbf{b}\big)\,dt + \boldsymbol{\Sigma}\,d\mathbf{W}_t$$
  其中 $\mathbf{W}_t$ 为标准布朗运动。该线性高斯 SDE 天然具有解析高斯转移核；对漂移矩阵 $\mathbf{A}$ 施加特征值实部为负的 Hurwitz 稳定性约束时，系统进一步具备明确的均值回复（Ornstein-Uhlenbeck）与渐近平稳性质。
* **第二版（阶段非齐次线性扩散 / 体制切换 Switching Controlled OU）**：
  $$d\mathbf{X}_t = \big(\mathbf{A}(t)\mathbf{X}_t + \mathbf{B}(t)\mathbf{u}_t + \mathbf{b}(t)\big)\,dt + \boldsymbol{\Sigma}(t)\,d\mathbf{W}_t$$
  刻画 ART 启动初期（急性免疫重建期）与长期维持期的动力学差异；也可结合第一部分的离散马尔可夫链 $Z_t \in \{1, \dots, S\}$，令参数 $(\mathbf{A}_{Z_t}, \mathbf{B}_{Z_t}, \mathbf{b}_{Z_t}, \boldsymbol{\Sigma}_{Z_t})$ 随潜在临床阶段切换。
* **第三版（Controlled Neural SDE，按需扩展）**：
  $$d\mathbf{X}_t = f_\theta(\mathbf{X}_t, \mathbf{u}_t, t)\,dt + G_\theta(\mathbf{X}_t, \mathbf{u}_t, t)\,d\mathbf{W}_t$$
  仅当线性扩散在长跨度预测上存在系统性残差且样本量充足时引入。

### 3.3 信息性复诊点过程（Informative Visit Point Process）

令 $\{N_t\}_{t \ge 0}$ 为截至相对时间 $t$ 的复诊计数过程，跳跃停时为 $0 = T_0 < T_1 < T_2 < \dots < T_i < \dots$。定义距上次复诊的已过时间（Elapsed Time）：
$$a_t = t - T_{N_{t^-}}, \qquad da_t = dt \quad (t \neq T_i), \qquad a_{T_i^+} = 0$$

在给定潜在状态 $\mathbf{X}_{t^-}$、既往随访历史特征 $\mathbf{H}_{t^-}$（包含 $a_t$、既往复诊频次等）及阶段时间 $t$ 时，潜在状态条件下的复诊强度函数定义为：
$$\lambda_t = \lambda_\theta(\mathbf{X}_{t^-}, \mathbf{H}_{t^-}, t) = \text{softplus}\big(g_\theta(\mathbf{X}_{t^-}, \mathbf{H}_{t^-}, t)\big) + \epsilon > 0$$

必须严格区分**潜在状态条件强度 $\lambda_t$** 与 **观测历史过滤下的边缘可观测强度 $\bar{\lambda}_t$**：
$$\bar{\lambda}_t \triangleq \mathbb{E}\big[\lambda_t \;\big|\; \mathcal{F}_{t^-}\big]$$

令 $\Delta T \triangleq T_{N_t + 1} - t$ 表示从当前时刻 $t$ 至下一次复诊的剩余等待时间。在给定当前观测历史 $\mathcal{F}_t$ 与未来治疗情景路径 $\mathbf{u}_{[t, t+s]}$（且潜在状态演化不受复诊跳跃反向影响）时，未来 $s$ 时间内无复诊发生的生存概率必须对未知潜在轨迹取期望，而不能直接代入单一确定路径：
$$\mathbb{P}\big(\Delta T > s \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+s]}\big) = \mathbb{E}\left[ \exp\left( -\int_t^{t+s} \lambda_\theta\big(\mathbf{X}_r, \mathbf{H}_r^{(0)}, r\big)\,dr \right) \;\middle|\; \mathcal{F}_t, \mathbf{u}_{[t, t+s]} \right]$$
其中 $\mathbf{H}_r^{(0)}$ 表示从 $\mathbf{H}_t$ 出发、在区间 $(t, r]$ 内无复诊发生时的确定性历史演化路径（例如 $a_r = a_t + (r - t)$）。

### 3.4 异步检测掩码过程（Asynchronous Detection Mask）

在第 $i$ 次复诊时刻 $T_i$，定义二值检测指示向量 $\mathbf{M}_i = (M_{i,1}, \dots, M_{i,D})^\top \in \{0, 1\}^D$（严格区分“未复诊”“复诊但未开具该化验”“开具化验但结果低于检测下限”）。记 $\mathbf{H}_{T_i^-}$ 为复诊到达前（不含本次复诊的掩码 $\mathbf{M}_i$ 与化验值 $\mathbf{Y}_i^{\text{obs}}$）的历史特征（含本次到达间隔 $a_{T_i} = T_i - T_{i-1}$）：

* **基线设定（历史条件掩码）**：$\mathbb{P}(M_{i,d} = 1 \mid \mathbf{H}_{T_i^-}) = q_{\theta, d}(\mathbf{H}_{T_i^-})$；
* **扩展设定（状态依赖条件独立 Bernoulli 模型）**：
  $$\mathbb{P}\big(\mathbf{M}_i = \mathbf{m}_i \;\big|\; \mathbf{X}_{T_i}, \mathbf{H}_{T_i^-}\big) = \prod_{d=1}^D q_{\theta, d}(\mathbf{X}_{T_i}, \mathbf{H}_{T_i^-})^{m_{i,d}} \Big(1 - q_{\theta, d}(\mathbf{X}_{T_i}, \mathbf{H}_{T_i^-})\Big)^{1 - m_{i,d}}$$
  *(注：若临床化验存在明显的“检查套餐”共现模式，可按检查套餐分组或引入低维潜套餐变量刻画通道间掩码相关性。)*

### 3.5 指标观测发射与随访批次自适应左删失机制

对于第 $i$ 次复诊中实际检测的指标（$M_{i,d} = 1$）：

1. **常规连续指标（$d \neq d_{\text{VL}}$）**：采用对角或低秩协方差高斯发射分布（在训练集上标准化，预测输出时反变换回原始临床单位）：
   $$Y_{i,d} \;\Big|\; \mathbf{X}_{T_i}, M_{i,d}=1 \;\sim\; \mathcal{N}\big(\mu_{\theta, d}(\mathbf{X}_{T_i}), \, \sigma_{\theta, d}^2(\mathbf{X}_{T_i})\big)$$
2. **HIV 病毒载量随访自适应左删失（Left-Censoring，$d = d_{\text{VL}}$）**：
   在对数 VL 尺度上，设潜在真实对数病毒载量为 $Y_{i, \text{VL}}^* \sim \mathcal{N}\big(\mu_{\theta, \text{VL}}(\mathbf{X}_{T_i}), \, \sigma_{\theta, \text{VL}}^2(\mathbf{X}_{T_i})\big)$。令第 $i$ 次检测对应的已知检测下限为 $c_i$，定义删失指示变量 $\delta_i = \mathbb{I}(Y_{i, \text{VL}}^* \le c_i)$（仅在 $M_{i, d_{\text{VL}}}=1$ 时定义），临床实际记录值为 $Y_{i, \text{VL}} = \max(Y_{i, \text{VL}}^*, c_i)$。单次观测发射似然（其中 $y_{i, \text{VL}}^{\text{obs}} = (y_{i, \text{VL}}, \delta_i)$）为：
   $$\ell_\theta\big(y_{i, \text{VL}}^{\text{obs}} \;\big|\; \mathbf{X}_{T_i}\big) = \begin{cases} \displaystyle \Phi\left( \frac{c_i - \mu_{\theta, \text{VL}}(\mathbf{X}_{T_i})}{\sigma_{\theta, \text{VL}}(\mathbf{X}_{T_i})} \right), & \delta_i = 1 \text{（低于检测下限，左删失）} \\[12pt] \displaystyle \frac{1}{\sigma_{\theta, \text{VL}}(\mathbf{X}_{T_i})}\phi\left( \frac{y_{i, \text{VL}} - \mu_{\theta, \text{VL}}(\mathbf{X}_{T_i})}{\sigma_{\theta, \text{VL}}(\mathbf{X}_{T_i})} \right), & \delta_i = 0 \text{（定量检出）} \end{cases}$$

---

## 四、 第二部分：连续状态滤波演化、顺序贝叶斯更新与联合似然预测

### 4.1 严格预测状态、无复诊滤波演化与三步顺序贝叶斯更新

1. **严格预测状态（Filtering Distribution）**：
   截至任意相对时间 $t \ge 0$，自然过滤为：
   $$\mathcal{F}_t = \sigma\Big(\mathbf{s}, \; \mathbf{u}_{[0,t]}, \; N_{[0,t]}, \; \big\{(T_i, \mathbf{M}_i, \mathbf{Y}_i^{\text{obs}}) : T_i \le t\big\}\Big)$$
   定义后验滤波分布测度 $\pi_t(dx) \triangleq \mathbb{P}(\mathbf{X}_t \in dx \mid \mathcal{F}_t)$。测度值滤波分布 $\pi_t$ 连同 $\mathbf{H}_t$、$t$ 及 $\mathbf{u}_t$ 共同构成严格预测状态；神经网络由观测历史递推编码输出的有限维向量 $\mathbf{h}_t = \text{Encoder}_\theta(\mathcal{F}_t) \in \mathbb{R}^H$ 是对 $\pi_t$ 的有限维参数化近似。
2. **无复诊区间的连续时间滤波演化（$t \in (T_{i-1}, T_i)$）**：
   滤波密度 $p_t(x) = \pi_t(dx)/dx$ 遵循非跳跃修正的 Kushner–Stratonovich 方程：
   $$\frac{\partial p_t(x)}{\partial t} = \mathcal{L}_{\mathbf{u}_t, t}^* p_t(x) - \Big(\lambda_\theta(x, \mathbf{H}_t, t) - \bar{\lambda}_t\Big) p_t(x), \qquad \bar{\lambda}_t = \int \lambda_\theta(x, \mathbf{H}_t, t) p_t(x)\,dx$$
   其中 $\mathcal{L}_{\mathbf{u}_t, t}^*$ 为潜在 SDE 的 Fokker–Planck 前向算子。该方程自动将“长间隔未复诊”的生存/风险信息同化进后验分布中。
3. **复诊时刻 $T_i$ 的三步顺序贝叶斯更新**：
   令 $\pi_i^-(dx) = p_{T_i^-}(x)dx$ 为复诊前先验滤波分布，依次执行：
   * **第一步（复诊事件发生）**：$\pi_i^N(dx) = \dfrac{\lambda_\theta(x, \mathbf{H}_{T_i^-}, T_i)\,\pi_i^-(dx)}{\int \lambda_\theta(x', \mathbf{H}_{T_i^-}, T_i)\,\pi_i^-(dx')}$
   * **第二步（检测掩码 $\mathbf{M}_i = \mathbf{m}_i$）**：$\pi_i^M(dx) = \dfrac{q_\theta(\mathbf{m}_i \mid x, \mathbf{H}_{T_i^-})\,\pi_i^N(dx)}{\int q_\theta(\mathbf{m}_i \mid x', \mathbf{H}_{T_i^-})\,\pi_i^N(dx')}$
   * **第三步（实际检出指标值 $\mathbf{Y}_i^{\text{obs}} = \mathbf{y}_i^{\text{obs}}$）**：$\pi_i^+(dx) = \dfrac{\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x, \mathbf{m}_i)\,\pi_i^M(dx)}{\int \ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x', \mathbf{m}_i)\,\pi_i^M(dx')}$，其中 $\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x, \mathbf{m}_i) = \prod_{d : m_{i,d}=1} \ell_{\theta, d}(y_{i,d}^{\text{obs}} \mid x)$。

### 4.2 滤波推断算法谱系

由于非线性复诊强度、状态依赖掩码与左删失发射似然会破坏纯高斯后验的封闭性，连续状态模型的算法实现按复杂度递进：

1. **精确 Kalman 滤波基线**：仅在“线性高斯状态 + 线性高斯观测 + 非信息性采样与掩码”的退化基准中作为解析对照；
2. **高斯假设密度滤波 / 扩展卡尔曼滤波（Gaussian ADF / EKF）**：在主模型中用矩匹配（Moment Matching）将三步顺序更新后的分布投影为高斯近似 $\pi_t \approx \mathcal{N}(\hat{\boldsymbol{\mu}}_t, \hat{\mathbf{P}}_t)$；
3. **粒子滤波（Particle Filtering, SMC）**：用加权粒子集 $\pi_t(dx) \approx \sum_{j=1}^J w_t^{(j)} \delta_{\mathbf{X}_t^{(j)}}(dx)$ 精确处理非线性强度与左删失非高斯后验（采用有效样本量 $\text{ESS}$ 阈值触发重采样）。

### 4.3 条件顺序分解的联合似然与 Chapman–Kolmogorov 一致性

1. **链式边缘化联合负对数似然（Stepwise Marginal NLL）**：
   依托三步顺序滤波分布 $(\pi_i^-, \pi_i^N, \pi_i^M)$ 进行严格链式边缘化：
   $$\bar{\lambda}_i = \int \lambda_\theta(x, \mathbf{H}_{T_i^-}, T_i)\,\pi_i^-(dx), \quad \bar{q}_i(\mathbf{m}_i \mid \Delta N_i = 1) = \int q_\theta(\mathbf{m}_i \mid x, \mathbf{H}_{T_i^-})\,\pi_i^N(dx), \quad \bar{\ell}_i(\mathbf{y}_i^{\text{obs}} \mid \Delta N_i = 1, \mathbf{m}_i) = \int \ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x, \mathbf{m}_i)\,\pi_i^M(dx)$$
   三者乘积严格等价于复诊前先验下的联合积分 $\int \lambda_\theta\,q_\theta\,\ell_\theta\,\pi_i^-(dx)$。由此得到单个患者在观察窗 $[0, T_{\text{end}}]$ 内完整轨迹（令 $N = N_{T_{\text{end}}}$）的逐步边缘化负对数似然：
   $$\mathcal{L}_{\mathrm{NLL}}(\theta) = \sum_{i=1}^{N} \left[ \int_{T_{i-1}}^{T_i} \bar{\lambda}_{r^-}\,dr - \log \bar{\lambda}_i - \log \bar{q}_i(\mathbf{m}_i \mid \Delta N_i = 1) - \log \bar{\ell}_i(\mathbf{y}_i^{\text{obs}} \mid \Delta N_i = 1, \mathbf{m}_i) \right] + \int_{T_N}^{T_{\text{end}}} \bar{\lambda}_{r^-}\,dr$$
   其中末项纳入末次随访至行政观察截止时间 $T_{\text{end}}$ 之间的右删失无复诊期；若动态随访表在 $T_0 = 0$ 存在超出静态基线 $\mathbf{s}$ 的额外化验记录，则并入基线条件或于 $t = 0$ 处执行一次初始观测更新并计入对应似然。训练时对队列中所有独立患者求和即得总负对数似然。
2. **Chapman–Kolmogorov 前推一致性**：
   两参数潜在状态转移前推算子 $\mathcal{P}_{s,t}^{\mathbf{u}}$（将 $s$ 时刻潜在分布前推至 $t$ 时刻，不含观测滤波更新）满足恒等式：
   $$\mathcal{P}_{s,t}^{\mathbf{u}} = \mathcal{P}_{r,t}^{\mathbf{u}} \circ \mathcal{P}_{s,r}^{\mathbf{u}}, \qquad \forall \, 0 \le s \le r \le t$$
   在解析 Controlled OU 及非齐次线性扩散模型中该式天然满足（用于数值单元测试）；仅当引入神经网络近似转移核 $\hat{\mathcal{P}}_{s,t}^\theta$ 且实测出现跨长跨度分布漂移时，才加入一致性正则项：
   $$\mathcal{L}_{\mathrm{CK}}(\theta) = \mathbb{E}_{s < r < t} \, D_{\mathrm{KL}}\!\left( \hat{\mathcal{P}}_{s,t}^\theta(\cdot \mid x_s) \;\middle\|\; \int \hat{\mathcal{P}}_{r,t}^\theta(\cdot \mid x_r)\,\hat{\mathcal{P}}_{s,r}^\theta(dx_r \mid x_s) \right)$$

### 4.4 连续时间预测公式

1. **主任务：固定未来时间点 $t + \Delta$ 的概率预测**
   给定 $\pi_t$ 与 $\mathbf{u}_{[t, t+\Delta]}$，预测先验分布为 $\pi_{t+\Delta \mid t} = \mathcal{P}_{t, t+\Delta}^{\mathbf{u}}(\pi_t)$：
   * **常规连续指标**：$p(Y_{t+\Delta, d} = y \mid \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}) = \int \mathcal{N}(y \mid \mu_{\theta, d}(x), \sigma_{\theta, d}^2(x))\,\pi_{t+\Delta \mid t}(dx)$；
   * **HIV 病毒载量双口径预测**：
     * **潜在真实 VL 预测**：由 $\int \mathcal{N}(y^* \mid \mu_{\theta,\text{VL}}(x), \sigma_{\theta,\text{VL}}^2(x))\,\pi_{t+\Delta \mid t}(dx)$ 输出条件均值与连续分位数区间；
     * **临床记录值预测（对数 VL 尺度，$Y_{\text{VL}} = \max(Y_{\text{VL}}^*, c)$）**：在检测下限 $c$ 处点概率质量 $p_c = \int \Phi(\alpha(x))\,\pi_{t+\Delta \mid t}(dx)$（$\alpha(x) = \frac{c - \mu_{\theta,\text{VL}}(x)}{\sigma_{\theta,\text{VL}}(x)}$），条件期望为：
       $$\mathbb{E}\big[Y_{t+\Delta, \text{VL}} \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}\big] = \int \Big[ \mu_{\theta, \text{VL}}(x) + \sigma_{\theta, \text{VL}}(x)\phi(\alpha(x)) + \big(c - \mu_{\theta, \text{VL}}(x)\big)\Phi(\alpha(x)) \Big]\,\pi_{t+\Delta \mid t}(dx)$$
       预测区间须由该混合分布 CDF 求逆分位数得到（若反变换回原始 VL 拷贝数尺度，须通过分布变换而非直接对期望取指数，避免 Jensen 不等式偏差）。
2. **未来复诊时间窗口预测**：
   $$\mathbb{P}\big(\Delta T \le \Delta \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}\big) = 1 - \mathbb{E}\!\left[ \exp\left( -\int_t^{t+\Delta} \lambda_\theta\big(\mathbf{X}_r, \mathbf{H}_r^{(0)}, r\big)\,dr \right) \;\middle|\; \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]} \right]$$
   其中期望针对从 $\mathbf{X}_t \sim \pi_t$ 出发、在控制路径 $\mathbf{u}_{[t, t+\Delta]}$ 下演化的未来潜在轨迹 $\mathbf{X}_{[t, t+\Delta]}$ 求解，$\mathbf{H}_r^{(0)}$ 为 $(t, r]$ 内无复诊发生时的确定性历史演化路径。
3. **第二阶段扩展任务（下一次自然复诊联合预测）**：
   预测联合分布 $\mathbb{P}(T_{i+1}, \mathbf{X}_{T_{i+1}}, \mathbf{M}_{i+1}, \mathbf{Y}_{i+1}^{\text{obs}} \mid \mathcal{F}_{T_i}, \mathbf{u}_{[T_i, \infty)})$ 时，通过联合模拟未来潜在状态演化路径与非齐次停时跳跃过程（Thinning 算法或粒子前向采样）实现。

---

## 五、 分阶段实施路线与实验验证设计

### 5.1 渐进式实施路线（阶段 A → F）

* **阶段 A（数据可行性审计 —— 最高优先级）**：核查 `病例报告ID` 唯一性、日期逻辑一致性、同日多条记录合并规则；绘制复诊间隔 $\Delta T$ 分布与前次 CD4/VL 水平及变化量的相关性；统计各指标检出率与“检查套餐”共现矩阵；确认 VL 检测下限 $c_i$ 是否随年份/检测批次变动；审计死亡、失访、转院及行政截止比例，建立严格按患者隔离的训练/验证/测试划分。
* **阶段 B（第一部分落地：Informative CT-HMM 精确解析模型）**：实现离散潜状态连续时间马尔可夫链 + 精确矩阵指数滤波 + 信息性复诊强度 + 异步掩码 + VL 左删失似然；先在合成数据上验证精确梯度与参数恢复，再在真实队列上测试不同状态数 $S$，验证 IP+IO 信息性观测信号并提取具有临床解释力的状态转移图谱。
* **阶段 C（第二部分起步：最小可运行连续状态基线）**：实现低维 Controlled OU + 对角高斯发射 + VL 左删失似然（暂不引入信息性复诊强度），验证连续状态相对离散状态的拟合精度与平滑外推优势。
* **阶段 D（连续状态联合信息性复诊与异步检测掩码）**：引入状态依赖复诊强度 $\lambda_\theta(\mathbf{X}_t, \mathbf{H}_t, t)$、无复诊区间生存滤波更新与历史/状态依赖检测掩码 $q_{\theta,d}$，按条件顺序分解计算联合似然，完成完整的“非信息性 $\to$ 仅 IP $\to$ IP+IO”消融实验。
* **阶段 E（滤波算法对比与理论深化）**：系统对比 Gaussian ADF/EKF 与 Particle Filtering 在非高斯左删失与非线性复诊强度后验下的近似误差与校准表现。
* **阶段 F（非线性、非齐次与体制切换扩展）**：按需引入阶段非齐次线性扩散、融合第一部分的 Switching Controlled OU、或 Neural SDE + CK 一致性正则项，验证长跨度外推稳定性。

### 5.2 基准模型、消融实验与评价指标

* **对照基线**：LOCF、线性混合效应模型（LME）、GRU-D、ODE-RNN / Latent ODE、CRU、第一部分精确 Informative CT-HMM、非信息性采样 Controlled OU、仅含复诊点过程（IP-only）的连续联合模型、完整联合观测过程模型（IP+IO）。
* **核心消融**：(1) 离散潜状态（CT-HMM）vs. 连续潜状态（Controlled OU）；(2) 无信息性观测 vs. 仅复诊强度（IP）vs. 复诊 + 掩码（IP+IO）；(3) 单通道独立掩码 vs. 检查套餐分组掩码；(4) VL 普通高斯回归 vs. 左删失 Tobit 似然；(5) Gaussian ADF vs. Particle Filter；(6) 是否引入阶段非齐次/体制切换或 CK 一致性正则。
* **多维评价体系**：
  * **点预测与分布校准（核心）**：MAE、RMSE、负对数似然（NLL）、连续分级概率评分（CRPS）、90% 预测区间覆盖率（PICP）与区间平均宽度、概率积分变换（PIT）校准曲线；
  * **复诊时间预测**：Visit-time NLL 及不同时间窗（30天/90天/180天）复诊发生率校准；
  * **分层稳健性**：采用滚动预测起点（Rolling-Origin Evaluation），按 ART 阶段、基线 CD4 水平、随访稀疏度分层报告并给出置信区间。
