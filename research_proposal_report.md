# 面向信息性不规则临床随访的潜在状态与联合观测过程建模：理论框架与数学推导报告
---

## 一、 研究背景、临床数据结构与研究边界

### 1.1 临床数据结构与连续时间坐标

在 HIV/AIDS 长期抗病毒治疗（ART）随访队列中，原始临床数据由三张通过 `病例报告ID` 关联的表构成：

* **病例报告信息表**：1. 每一行表示一个患者的就诊记录，主要包括1. 个人信息；2. 初次就诊（及在系统中登记）时的临床信息（既往史，症状）和检测信息；3. 最近一次随访（复诊）时的检测信息
* **化验汇总表**：
	1. 每一行表示一条检测/化验记录
	    
	    > 一个患者从首次确诊抗体阳性并录入系统开始，可能做多次检测，但不同患者的检测次数和时间间隔不一样
    
	1. 每条检测记录可能有2种情况：
	        
	        1. 检测了表头列出的所有检测项目
	            
	        2. （大部分）只检测了部分检测项目，如只有CD4/8，或只有病毒载量
            
3. 每一列表示一种检测指标，如CD4，病毒载量，还有白细胞、血小板、总胆固醇等其他指标

**随访汇总表**
1. 每条数据对应一次随访记录
    
2. 该表格的价值在于，**记录了首次治疗与最近一次随访“之间”的所有随访，以及每次随访时的治疗方案** ，即之前表2中空缺的部分，从而就能知道患者的完整治疗方案变化轨迹，和检测指标变化轨迹对应起来

以 ART 启动日期为时间零点，定义连续相对时间坐标（以年或天为统一连续单位）：
$$t_{ij} = \frac{\text{随访日期}_{ij} - \text{ART开始日期}_i}{\text{时间单位}} \ge 0$$


### 1.2 核心科学问题

真实世界长期随访队列同时存在四类耦合的统计难题：（1）**信息性不规则复诊（Informative Visiting / Presence, IP）**——患者复诊时机依赖于潜在病情演化与既往随访历史；（2）**异步检测缺失（Informative Observation, IO）**——单次复诊中医生开具哪些化验项目同样隐含临床判断；（3）**随访批次自适应左删失（Adaptive Left-Censoring）**——HIV 病毒载量受不同时期/试剂检测下限 $c_i$ 截断；（4）**分段常值治疗方案动态调整**。

设计解决的问题为：**如何在统一概率框架下联合建模连续时间潜在生理状态过程与上述三类信息性观测机制，建立满足概率一致性的在线顺序滤波与联合似然推断方法，并实现较可靠的连续时间概率预测**

### 1.3 研究边界与基本假设

1. **观察性条件预测**：治疗方案由医生依据既往病情与副作用动态调整，因此给定未来治疗情景路径的条件预测 $\mathbb{P}(\cdot \mid \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]})$ 属于观察性条件预测，不宣称估计换药的干预因果效应；外推时严格按预设情景路径进行，严禁泄漏未来真实用药记录。
2. **核心任务边界**：主任务聚焦于**固定未来时间点（Fixed-Horizon）$t + \Delta$ 的连续时间概率预测**及未来时间窗复诊风险预测；将“下一次自然复诊时刻与届时指标的联合分布预测”作为扩展任务。
3. **终止事件边界**：观察截止按右删失处理；死亡、失访、转院等竞争风险事件在第一阶段进行全面统计审计与敏感性分析，暂不全部并入主模型。
4. **单向驱动条件独立性假设**：在给定控制路径 $\mathbf{u}_{[0, T]}$ 条件下，潜在生理状态过程的随机演化不受复诊跳跃事件 $N_t$ 的反向因果扰动（临床干预对生理状态的影响全部通过观察到的治疗路径 $\mathbf{u}_t$ 进入动力学方程）。

### 1.4 相关工作综述与文献横向对比

本研究处于**机器学习连续时间潜状态建模**与**生物统计信息性观测/左删失联合建模**的交叉处，现有文献可归纳为三条主线：

1. **机器学习不规则临床时序与连续时间潜状态**：早期代表包括 Latent ODE（Rubanova et al., *NeurIPS 2019*，结合 Poisson 点过程）、GRU-ODE-Bayes（De Brouwer et al., *NeurIPS 2019*）与 CRU（Schirmer et al., *ICML 2022*，线性 SDE + 闭式 Kalman 滤波）；近两年（2023–2026）发展出 ContiFormer（*NeurIPS 2023*）、GraFITi（*AAAI 2024*，稀疏二分图）等强判别式架构，以及 LIFTS / HyperNSDE（*2026*）等联合驱动轨迹与掩码的新兴生成式探索。**局限**：绝大多数工作面向 ICU 短期高频监护（MIMIC/PhysioNet），普遍缺少慢病多年随访中的分段治疗控制 $\mathbf{u}_t$、随年份动态变动的左删失检测下限 $c_i$，且常采用单峰高斯输出或独立多任务加权损失。
2. **生物统计两阶段信息性缺失（IP + IO）与 HIV 左删失联合模型**：密歇根大学团队近期提出的 EHRJoint（Du, Shi, & Mukherjee, *2024/2025*）与 GIVEHR（Yang, Shi, & Mukherjee, *2026*）系统揭示了常规 EHR 中的两阶段缺失机制（信息性复诊 IP + 复诊内信息性检测 IO），并指出**仅校正 IP 而不校正 IO 反而可能放大偏差**；HIV 经典联合模型（Wu *2002*、Thiébaut et al. *2005*、Andrinopoulou et al. *2014*）则建立了 CD4 与左删失 VL（Tobit 似然）的统计范式。**局限**：多依赖静态个体随机效应（shared frailty），难以刻画跨多年换药过程中的在线动态潜状态滤波与概率校准预测。
3. **连续时间随机滤波与近似推断**：点过程自适应滤波（Brown et al., *2001*）、Latent SDE 连续时间粒子滤波（Deng et al., *TMLR 2022/2024*）与假设密度滤波 ADF（Simon et al., *2025/LDC 2026*）为非高斯观测下的在线状态更新提供了理论工具。

| 代表工作 / 方法                                  |                  连续时间动态潜状态                   | 治疗控制 $\mathbf{u}_t$ |   信息性复诊（IP）   |    异步掩码（IO）    |       动态左删失（VL）        |          顺序滤波与严格联合似然          | 典型场景                   |
| :----------------------------------------- | :------------------------------------------: | :-----------------: | :-----------: | :------------: | :--------------------: | :---------------------------: | :--------------------- |
| **Latent ODE** (*NeurIPS 2019*)            |                  Neural ODE                  |          ✗          |  ✓ (Poisson)  |       ✗        |           ✗            |          变分近似 (VAE)           | ICU (PhysioNet)        |
| **GRU-ODE-Bayes** (*NeurIPS 2019*)         |                   GRU-ODE                    |          ✗          |      隐式       |       ✗        |           ✗            |           类贝叶斯跳变更新            | ICU (MIMIC)            |
| **CRU** (*ICML 2022*)                      |                    线性 SDE                    |          ✗          |       ✗       |       ✗        |           ✗            |         闭式 Kalman 滤波          | ICU / 通用时序             |
| **ContiFormer** (*NeurIPS 2023*)           |                   连续时间注意力                    |          ✗          |       ✗       |     掩码作输入      |           ✗            |           判别式单高斯输出            | ICU / 通用时序             |
| **GraFITi** (*AAAI 2024*)                  |                  ✗ (稀疏二分图)                   |          ✗          |       ✗       |     掩码作输入      |           ✗            |            判别式点预测             | ICU (MIMIC)            |
| **LIFTS / HyperNSDE** (*2026*)             |               Neural SDE / SSM               |          ✗          |       ✓       |       ✓        |           ✗            |          变分 / 前后向滤波           | ICU / 通用 EHR           |
| **EHRJoint / GIVEHR** (*2024–2026*)        |                    静态随机效应                    |         协变量         |       ✓       |       ✓        |           ✗            |          估计方程 / 静态似然          | 慢病 EHR                 |
| **Thiébaut (2005) / Andrinopoulou (2014)** |                  LME / NLME                  |         协变量         |     脱落/生存     |      部分缺失      |       ✓ (Tobit)        |           静态随机效应似然            | HIV (CD4+VL)           |
| **本文理论框架**                                 | **CT-HMM / Controlled OU / ContiFormer-MDN** |     **✓（分段常值）**     | **✓（潜状态+历史）** | **✓（状态/套餐依赖）** | **✓（自适应 $c_i$ + 双口径）** | **✓（精确闭式 / KS+ADF / 多峰联合似然）** | **HIV/AIDS 长期 ART 队列** |

### 1.5 三层递进理论架构与工程范围界定

为兼顾理论完备性与工程可控性，下文将整体框架划分为**核心必做范围（Core Scope）**与**按需可选扩展（Optional Extensions）**，均在完备概率空间 $(\Omega, \mathcal{F}, \mathbb{P})$ 下针对任意独立患者展开（省略患者下标，以 $i \in \{1, \dots, N\}$ 索引复诊次序）：

| 理论层次 | 潜在状态表征 | 连续时间动力学 / 编码机制 | 滤波与似然推断特性 | 工程定位 |
| :--- | :--- | :--- | :--- | :--- |
| **第一部分**<br>Informative CT-HMM | 有限离散状态<br>$Z_t \in \{1, \dots, S\}$ | 连续时间马尔可夫链<br>生成元矩阵 $\mathbf{Q}(\mathbf{u}_t)$ | **零近似误差的精确闭式矩阵指数滤波** | **核心必做**（临床可解释解析基石，快速验证 IP+IO 与左删失） |
| **第二部分**<br>Controlled OU / SDE | 低维连续向量<br>$\mathbf{X}_t \in \mathbb{R}^K$ | 受控线性扩散（Controlled OU）<br>*(可选：非齐次 / Switching OU)* | Van Loan 解析核 + KS 方程 + 精确 1D Tobit ADF<br>*(可选：粒子滤波 SMC)* | **核心必做（OU + ADF）**<br>*(SMC 与 Switching 为按需扩展)* |
| **第三部分**<br>ContiFormer-MDN | 有限维摊销滤波向量<br>$\mathbf{h}_t = \text{Encoder}_\theta(\mathcal{F}_t)$ | 因果连续时间注意力 + 相对时间衰减偏置 | 多峰高斯混合（MDN）+ Tobit 左删失 + 信息性观测联合似然 | **高性能主力扩展**<br>*(依据真实队列样本量决定是否作为主推预测模型)* |

---

## 二、 第一部分：离散潜在状态——信息性连续时间隐马尔可夫模型（Informative CT-HMM）

本部分将患者潜在生理状态建模为 $S$ 个具有明确临床含义的离散状态（如免疫受损期、急性免疫重建期、稳定抑制期、病毒反弹/代谢毒性风险期等）。约定所有离散状态分布向量 $\boldsymbol{\pi}_t \in \Delta^{S-1}$ 均为 **$1 \times S$ 行向量**（满足 $\boldsymbol{\pi}_t \mathbf{1} = 1$，其中 $\mathbf{1} = (1, \dots, 1)^\top \in \mathbb{R}^S$）。

### 2.1 初始状态分布与连续时间马尔可夫链（CTMC）

1. **基线初始分布**：给定静态基线协变量 $\mathbf{s} \in \mathcal{S}_0$，$t = 0$ 时刻初始状态分布为：
   $$\boldsymbol{\pi}_0(\mathbf{s}) = \operatorname{softmax}\big(f_\theta(\mathbf{s})\big) \in \Delta^{S-1}$$
2. **受控生成元矩阵**：潜在状态 $\{Z_t\}_{t \ge 0}$ 按分段常值治疗方案 $\mathbf{u}_t \in \mathcal{U}$ 控制的生成元矩阵（转移速率矩阵）$\mathbf{Q}(\mathbf{u}_t) \in \mathbb{R}^{S \times S}$ 演化，满足：
   $$q_{ab}(\mathbf{u}) \ge 0 \quad (a \neq b), \qquad q_{aa}(\mathbf{u}) = -\sum_{b \neq a} q_{ab}(\mathbf{u}) \quad \Longleftrightarrow \quad \mathbf{Q}(\mathbf{u})\mathbf{1} = \mathbf{0}$$
   在 $\mathbf{u}$ 恒定的区间 $\Delta t$ 内，无观测条件下的状态转移概率矩阵满足 Kolmogorov 前向方程 $\frac{d\mathbf{P}}{dt} = \mathbf{P}\mathbf{Q}(\mathbf{u})$，其唯一解为：
   $$\mathbf{P}(\Delta t; \mathbf{u}) = \exp\big(\mathbf{Q}(\mathbf{u})\Delta t\big)$$
   天然满足 Chapman–Kolmogorov 半群恒等式 $\mathbf{P}(\Delta t_1 + \Delta t_2; \mathbf{u}) = \mathbf{P}(\Delta t_1; \mathbf{u})\mathbf{P}(\Delta t_2; \mathbf{u})$。

### 2.2 三类信息性观测机制

1. **信息性复诊点过程（IP）**：设 $\{N_t\}_{t \ge 0}$ 为复诊计数过程，跳跃停时为 $0 = T_0 < T_1 < \dots < T_N \le T_{\text{end}}$。在离散状态 $Z_{t^-} = s$ 下，复诊瞬时强度为 $\lambda_s > 0$，定义对角强度矩阵 $\boldsymbol{\Lambda} = \operatorname{diag}(\lambda_1, \dots, \lambda_S)$。若强度依赖距上次复诊已过时间 $a_t = t - T_{N_{t^-}}$，可将 $a_t$ 划分为若干分段（如 0–30天、30–90天、90–180天、>180天），各段内取常对角矩阵 $\boldsymbol{\Lambda}^{(k)}$。
2. **异步检测掩码过程（IO）**：第 $i$ 次复诊时刻 $T_i$，定义二值检测指示向量 $\mathbf{M}_i \in \{0, 1\}^D$。记 $\mathbf{H}_{T_i^-}$ 为复诊到达前（不含本次掩码 $\mathbf{M}_i$ 与化验值 $\mathbf{Y}_i^{\text{obs}}$）的历史特征（含到达间隔 $a_{T_i} = T_i - T_{i-1}$）。给定 $Z_{T_i} = s$，掩码条件概率为：
   $$q_\theta(\mathbf{m}_i \mid s, \mathbf{H}_{T_i^-}) = \prod_{d=1}^D q_{\theta, d}(s, \mathbf{H}_{T_i^-})^{m_{i,d}}\big(1 - q_{\theta, d}(s, \mathbf{H}_{T_i^-})\big)^{1 - m_{i,d}}$$
   针对临床“检查套餐”共现，如肝功、血常规、血脂成套开具，可将单通道掩码归并为套餐组掩码以避免独立性假设导致的证据重复计数。
3. **指标发射与随访批次自适应左删失**：仅对实际检出通道（$m_{i,d} = 1$）求积 $\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid s, \mathbf{m}_i) = \prod_{d: m_{i,d}=1}\ell_{\theta, d}(y_{i,d}^{\text{obs}} \mid s)$：
   * **常规连续指标（$d \neq d_{\text{VL}}$）**：$Y_{i,d} \mid (Z_{T_i}=s, M_{i,d}=1) \sim \mathcal{N}(\mu_{s,d}, \sigma_{s,d}^2)$；
   * **HIV 病毒载量左删失（$d = d_{\text{VL}}$，对数 VL 尺度）**：设潜在真实对数载量 $Y_{i,\text{VL}}^* \sim \mathcal{N}(\mu_{s,\text{VL}}, \sigma_{s,\text{VL}}^2)$，第 $i$ 次检测已知下限为 $c_i$，删失指示 $\delta_i = \mathbb{I}(Y_{i,\text{VL}}^* \le c_i)$，实际记录值 $Y_{i,\text{VL}} = \max(Y_{i,\text{VL}}^*, c_i)$。记观测量 $y_{i,\text{VL}}^{\text{obs}} = (y_{i,\text{VL}}, \delta_i)$，其关于测度 $\delta_{c_i} + \mathrm{Leb}_{(c_i, \infty)}$ 的 Tobit 混合似然为：
     $$\ell_{\theta, \text{VL}}\big(y_{i, \text{VL}}^{\text{obs}} \mid s\big) = \begin{cases} \displaystyle \Phi\!\left(\frac{c_i - \mu_{s,\text{VL}}}{\sigma_{s,\text{VL}}}\right), & \delta_i = 1 \text{（左删失）} \\[12pt] \displaystyle \frac{1}{\sigma_{s,\text{VL}}}\phi\!\left(\frac{y_{i,\text{VL}} - \mu_{s,\text{VL}}}{\sigma_{s,\text{VL}}}\right), & \delta_i = 0 \text{（定量检出）} \end{cases}$$
     其中 $\Phi(\cdot)$ 与 $\phi(\cdot)$ 分别为标准正态分布的 CDF 与 PDF。

### 2.3 精确连续时间前向滤波与一步闭式联合似然推导

**定理 1（无复诊区间联合前推与生存概率精确闭式解）**
在区间 $(T_{i-1}, T_i)$ 内治疗方案 $\mathbf{u}$ 与复诊强度矩阵 $\boldsymbol{\Lambda}$ 保持恒定（若有方案切换或 $a_t$ 分段切点，则按切点分段连乘）。定义无复诊联合转移矩阵 $P_{ab}^{\text{no-visit}}(\Delta t) \triangleq \mathbb{P}(Z_{T_{i-1}+\Delta t} = b, \, N_{T_{i-1}+\Delta t} - N_{T_{i-1}} = 0 \mid Z_{T_{i-1}} = a, \mathbf{u})$。则有：
1. $\mathbf{P}^{\text{no-visit}}(\Delta t) = \exp\!\big((\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda})\Delta t\big)$；
2. 令 $\tilde{\boldsymbol{\pi}}_i^- \triangleq \boldsymbol{\pi}_{i-1}^+ \exp\!\big((\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda})\Delta T_i\big)$（其中 $\Delta T_i = T_i - T_{i-1}$），其行和 $Z_i^{\text{surv}} \triangleq \tilde{\boldsymbol{\pi}}_i^- \mathbf{1}$ 严格等于区间无复诊生存概率 $\exp\!\left(-\int_{T_{i-1}}^{T_i} \bar{\lambda}_{r^-}\,dr\right)$，且归一化向量 $\boldsymbol{\pi}_i^- = \tilde{\boldsymbol{\pi}}_i^- / Z_i^{\text{surv}}$ 即为复诊到达前的精确滤波分布 $\mathbb{P}(Z_{T_i^-} = \cdot \mid \mathcal{F}_{T_i^-})$。

**证明**：
1. 考察无穷小时间步 $[t, t+h)$（$h \downarrow 0$）。在 $t+h$ 时刻处于状态 $b$ 且截至 $t+h$ 未发生复诊，包含两类互斥路径：（i）$t$ 时刻已在状态 $b$，在 $[t, t+h)$ 内既未跳离 $b$（概率 $1 + q_{bb}h + o(h)$）也未发生复诊（概率 $1 - \lambda_b h + o(h)$）；（ii）$t$ 时刻处于某状态 $c \neq b$，在 $[t, t+h)$ 内跃迁至 $b$（概率 $q_{cb}h + o(h)$）且未复诊。于是：
   $$P_{ab}^{\text{no-visit}}(t+h) = P_{ab}^{\text{no-visit}}(t)(1 + q_{bb}h - \lambda_b h) + \sum_{c \neq b} P_{ac}^{\text{no-visit}}(t) q_{cb} h + o(h)$$
   移项除以 $h$ 并令 $h \downarrow 0$，写成矩阵形式即得线性微分方程：
   $$\frac{d\mathbf{P}^{\text{no-visit}}(t)}{dt} = \mathbf{P}^{\text{no-visit}}(t)\big(\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda}\big), \qquad \mathbf{P}^{\text{no-visit}}(0) = \mathbf{I}$$
   唯一解为 $\mathbf{P}^{\text{no-visit}}(\Delta t) = \exp\!\big((\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda})\Delta t\big)$。
2. 令 $\tilde{\boldsymbol{\pi}}_t \triangleq \boldsymbol{\pi}_{i-1}^+ \mathbf{P}^{\text{no-visit}}(t - T_{i-1})$，记其行和为 $S(t) \triangleq \tilde{\boldsymbol{\pi}}_t \mathbf{1} = \mathbb{P}(N_t - N_{T_{i-1}} = 0 \mid \mathcal{F}_{T_{i-1}}, \mathbf{u})$，归一化滤波分布为 $\boldsymbol{\pi}_t = \tilde{\boldsymbol{\pi}}_t / S(t)$。对 $S(t)$ 求导并利用 $\mathbf{Q}(\mathbf{u})\mathbf{1} = \mathbf{0}$：
   $$\frac{dS(t)}{dt} = \tilde{\boldsymbol{\pi}}_t\big(\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda}\big)\mathbf{1} = -\tilde{\boldsymbol{\pi}}_t \boldsymbol{\Lambda}\mathbf{1} = -S(t)\big(\boldsymbol{\pi}_t \boldsymbol{\Lambda}\mathbf{1}\big) = -S(t)\bar{\lambda}_t$$
   其中 $\bar{\lambda}_t = \sum_{s=1}^S \pi_t(s)\lambda_s = \mathbb{E}[\lambda_{Z_t} \mid \mathcal{F}_t]$ 为过滤边缘复诊强度。结合初值 $S(T_{i-1}) = 1$ 积分即得：
   $$\log Z_i^{\text{surv}} = \log S(T_i^-) = -\int_{T_{i-1}}^{T_i} \bar{\lambda}_{r^-}\,dr \quad \Longrightarrow \quad Z_i^{\text{surv}} = \exp\!\left(-\int_{T_{i-1}}^{T_i} \bar{\lambda}_{r^-}\,dr\right)$$
   由贝叶斯条件概率定义，$\pi_i^-(s) = \mathbb{P}(Z_{T_i^-}=s, N_{T_i^-}-N_{T_{i-1}}=0 \mid \mathcal{F}_{T_{i-1}}) / \mathbb{P}(N_{T_i^-}-N_{T_{i-1}}=0 \mid \mathcal{F}_{T_{i-1}}) = \tilde{\pi}_i^-(s) / Z_i^{\text{surv}}$。证毕。 $\blacksquare$

---

**定理 2（复诊时刻三步顺序更新与精确边缘负对数似然）**
在复诊时刻 $T_i$，定义 $1 \times S$ 行向量 $\boldsymbol{\lambda} = (\lambda_1, \dots, \lambda_S)$、$\mathbf{q}_i = (q_\theta(\mathbf{m}_i \mid s, \mathbf{H}_{T_i^-}))_{s=1}^S$、$\boldsymbol{\ell}_i = (\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid s, \mathbf{m}_i))_{s=1}^S$。令：
$$\tilde{\boldsymbol{\pi}}_i^+ = \tilde{\boldsymbol{\pi}}_i^- \odot \boldsymbol{\lambda} \odot \mathbf{q}_i \odot \boldsymbol{\ell}_i, \qquad C_i \triangleq \tilde{\boldsymbol{\pi}}_i^+ \mathbf{1}, \qquad \boldsymbol{\pi}_i^+ = \frac{\tilde{\boldsymbol{\pi}}_i^+}{C_i}$$
且令末次复诊 $T_N$ 至行政截止 $T_{\text{end}}$ 的右删失生存因子为 $C_{\text{end}} = \boldsymbol{\pi}_N^+ \exp\!\big((\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda})(T_{\text{end}} - T_N)\big)\mathbf{1}$。则：
1. $\boldsymbol{\pi}_i^+$ 为复诊后的精确后验滤波分布 $\mathbb{P}(Z_{T_i} = \cdot \mid \mathcal{F}_{T_i})$；
2. 单患者完整观测轨迹的精确边缘负对数似然为：
   $$\mathcal{L}_{\mathrm{NLL}}^{\text{CT-HMM}}(\theta) = -\sum_{i=1}^{N} \log C_i - \log C_{\text{end}}$$

**证明**：
依次定义三步条件更新分布：
$$\boldsymbol{\pi}_i^N = \frac{\boldsymbol{\pi}_i^- \odot \boldsymbol{\lambda}}{\bar{\lambda}_i}, \qquad \boldsymbol{\pi}_i^M = \frac{\boldsymbol{\pi}_i^N \odot \mathbf{q}_i}{\bar{q}_i}, \qquad \boldsymbol{\pi}_i^+ = \frac{\boldsymbol{\pi}_i^M \odot \boldsymbol{\ell}_i}{\bar{\ell}_i}$$
其中边缘化常数分别为 $\bar{\lambda}_i = (\boldsymbol{\pi}_i^- \odot \boldsymbol{\lambda})\mathbf{1}$、$\bar{q}_i = (\boldsymbol{\pi}_i^N \odot \mathbf{q}_i)\mathbf{1}$、$\bar{\ell}_i = (\boldsymbol{\pi}_i^M \odot \boldsymbol{\ell}_i)\mathbf{1}$。将 $\tilde{\boldsymbol{\pi}}_i^- = Z_i^{\text{surv}}\boldsymbol{\pi}_i^-$ 代入 $\tilde{\boldsymbol{\pi}}_i^+$ 并逐项约去分子分母：
$$\tilde{\boldsymbol{\pi}}_i^+ = Z_i^{\text{surv}}\,\boldsymbol{\pi}_i^- \odot \boldsymbol{\lambda} \odot \mathbf{q}_i \odot \boldsymbol{\ell}_i = \big(Z_i^{\text{surv}}\,\bar{\lambda}_i\,\bar{q}_i\,\bar{\ell}_i\big)\,\boldsymbol{\pi}_i^+$$
两侧右乘 $\mathbf{1}$ 并利用 $\boldsymbol{\pi}_i^+ \mathbf{1} = 1$，得 $C_i = Z_i^{\text{surv}}\,\bar{\lambda}_i\,\bar{q}_i\,\bar{\ell}_i$。取负对数并结合定理 1：
$$-\log C_i = \int_{T_{i-1}}^{T_i} \bar{\lambda}_{r^-}\,dr - \log \bar{\lambda}_i - \log \bar{q}_i - \log \bar{\ell}_i$$
对 $i=1,\dots,N$ 求和并加上 $-\log C_{\text{end}} = \int_{T_N}^{T_{\text{end}}} \bar{\lambda}_{r^-}\,dr$，即得标记点过程的精确边缘负对数似然。证毕。 $\blacksquare$

### 2.4 精确闭式连续时间预测公式

给定当前滤波分布 $\boldsymbol{\pi}_t$ 与未来治疗情景 $\mathbf{u}_{[t, t+\Delta]}$，无条件（不以未来复诊为条件）的未来状态先验为 $\boldsymbol{\pi}_{t+\Delta \mid t} = \boldsymbol{\pi}_t \exp(\mathbf{Q}(\mathbf{u})\Delta)$：
* **常规连续指标**：精确 $S$ 成分高斯混合分布 $\sum_{s=1}^S \pi_{t+\Delta \mid t}(s)\,\mathcal{N}(y \mid \mu_{s,d}, \sigma_{s,d}^2)$；
* **HIV 病毒载量双口径预测（对数尺度）**：下限 $c$ 处点概率质量 $p_c = \sum_{s=1}^S \pi_{t+\Delta \mid t}(s)\Phi(\alpha_s)$（$\alpha_s = \frac{c - \mu_{s,\text{VL}}}{\sigma_{s,\text{VL}}}$），临床记录值条件期望为 $\sum_{s=1}^S \pi_{t+\Delta \mid t}(s)\big[\mu_{s,\text{VL}} + \sigma_{s,\text{VL}}\phi(\alpha_s) + (c - \mu_{s,\text{VL}})\Phi(\alpha_s)\big]$（推导见命题 3）；
* **未来 $\Delta$ 时间窗复诊概率**：
  $$\mathbb{P}\big(\Delta T \le \Delta \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}\big) = 1 - \boldsymbol{\pi}_t \exp\!\Big(\big(\mathbf{Q}(\mathbf{u}) - \boldsymbol{\Lambda}\big)\Delta\Big)\mathbf{1}$$

---

## 三、 第二部分：连续潜在状态——受控扩散与联合随机滤波理论推导

为克服离散状态在高维多指标联合演化中的组合爆炸与阶梯效应，本部分将潜在状态推广至连续低维欧氏空间 $\mathbf{X}_t \in \mathbb{R}^K$。

### 3.1 连续时间潜在生理状态动力学

1. **初始高斯先验**：$\mathbf{X}_0 \mid \mathbf{s} \sim \pi_0(\cdot \mid \mathbf{s}) = \mathcal{N}\big(\boldsymbol{\mu}_0(\mathbf{s}), \mathbf{P}_0(\mathbf{s})\big)$。
2. **受控线性扩散（Controlled OU 过程）**：
   $$d\mathbf{X}_t = \big(\mathbf{A}\mathbf{X}_t + \mathbf{B}\mathbf{u}_t + \mathbf{b}\big)\,dt + \boldsymbol{\Sigma}\,d\mathbf{W}_t$$
   其中 $\mathbf{W}_t$ 为 $K$ 维标准布朗运动。为保证长期动力学具备**均值回复与渐近平稳性（Hurwitz 稳定性）**，可将漂移矩阵参数化为：
   $$\mathbf{A} = -\big(\mathbf{L}\mathbf{L}^\top + \epsilon\mathbf{I}_K\big) + \big(\mathbf{S} - \mathbf{S}^\top\big), \qquad \epsilon > 0$$
   对任意非零复向量 $\mathbf{v} \in \mathbb{C}^K$，$\operatorname{Re}(\mathbf{v}^*\mathbf{A}\mathbf{v}) = -\mathbf{v}^*(\mathbf{L}\mathbf{L}^\top + \epsilon\mathbf{I}_K)\mathbf{v} \le -\epsilon \|\mathbf{v}\|^2 < 0$，从而严格保证 $\mathbf{A}$ 的全部特征值实部均为负（且 $\mathbf{A}$ 恒可逆）。
3. **非齐次与体制切换扩展**：在 ART 急性免疫重建期与长期维持期存在显著动力学差异时，可扩展为随阶段演化的非齐次线性扩散 $(\mathbf{A}(t), \mathbf{B}(t), \mathbf{b}(t), \boldsymbol{\Sigma}(t))$，或与第一部分离散马尔可夫链 $Z_t \in \{1,\dots,S\}$ 结合为**体制切换连续扩散（Switching Controlled OU）** $(\mathbf{A}_{Z_t}, \mathbf{B}_{Z_t}, \mathbf{b}_{Z_t}, \boldsymbol{\Sigma}_{Z_t})$。

### 3.2 Controlled OU 解析高斯转移核与 Van Loan 块矩阵求法

**命题 1（Controlled OU 精确转移核与 Van Loan 恒等式）**
在治疗方案 $\mathbf{u}$ 保持常值的区间 $[s, t]$（记 $\Delta t = t - s$、$\mathbf{c}_{\mathbf{u}} \triangleq \mathbf{B}\mathbf{u} + \mathbf{b}$、$\mathbf{Q}_c \triangleq \boldsymbol{\Sigma}\boldsymbol{\Sigma}^\top$），条件转移分布严格为高斯分布：
$$\mathbf{X}_t \mid (\mathbf{X}_s, \mathbf{u}) \sim \mathcal{N}\big(\boldsymbol{\Phi}(\Delta t)\mathbf{X}_s + \mathbf{m}_{\mathbf{u}}(\Delta t), \; \mathbf{Q}_{\text{proc}}(\Delta t)\big)$$
其中 $\boldsymbol{\Phi}(\Delta t) = e^{\mathbf{A}\Delta t}$，$\mathbf{m}_{\mathbf{u}}(\Delta t) = \mathbf{A}^{-1}\big(e^{\mathbf{A}\Delta t} - \mathbf{I}_K\big)\mathbf{c}_{\mathbf{u}}$，且 $\mathbf{Q}_{\text{proc}}(\Delta t) = \int_0^{\Delta t} e^{\mathbf{A}\tau}\mathbf{Q}_c e^{\mathbf{A}^\top \tau}\,d\tau$ 可通过单次 $2K \times 2K$ 块矩阵指数精确求得：
$$\exp\!\left(\begin{pmatrix} -\mathbf{A} & \mathbf{Q}_c \\ \mathbf{0} & \mathbf{A}^\top \end{pmatrix}\Delta t\right) = \begin{pmatrix} \mathbf{F}_1 & \mathbf{G}_1 \\ \mathbf{0} & \mathbf{F}_2 \end{pmatrix} \quad \Longrightarrow \quad \boldsymbol{\Phi}(\Delta t) = \mathbf{F}_2^\top, \qquad \mathbf{Q}_{\text{proc}}(\Delta t) = \mathbf{F}_2^\top \mathbf{G}_1$$

**证明**：
1. 令 $\mathbf{Y}_r = e^{-\mathbf{A}r}\mathbf{X}_r$，对其应用 Itô 引理：
   $$d\mathbf{Y}_r = -\mathbf{A}e^{-\mathbf{A}r}\mathbf{X}_r\,dr + e^{-\mathbf{A}r}\big[(\mathbf{A}\mathbf{X}_r + \mathbf{c}_{\mathbf{u}})\,dr + \boldsymbol{\Sigma}\,d\mathbf{W}_r\big] = e^{-\mathbf{A}r}\mathbf{c}_{\mathbf{u}}\,dr + e^{-\mathbf{A}r}\boldsymbol{\Sigma}\,d\mathbf{W}_r$$
   从 $s$ 积分至 $t$ 并左乘 $e^{\mathbf{A}t}$，得：
   $$\mathbf{X}_t = e^{\mathbf{A}\Delta t}\mathbf{X}_s + \left(\int_0^{\Delta t} e^{\mathbf{A}\tau}\,d\tau\right)\mathbf{c}_{\mathbf{u}} + \int_s^t e^{\mathbf{A}(t-r)}\boldsymbol{\Sigma}\,d\mathbf{W}_r$$
   因 $\mathbf{A}$ 可逆，$\int_0^{\Delta t} e^{\mathbf{A}\tau}\,d\tau = \mathbf{A}^{-1}(e^{\mathbf{A}\Delta t} - \mathbf{I}_K)$；由 Itô 积分的高斯性与 Itô 等距即得条件协方差 $\mathbf{Q}_{\text{proc}}(\Delta t) = \int_0^{\Delta t} e^{\mathbf{A}\tau}\mathbf{Q}_c e^{\mathbf{A}^\top \tau}\,d\tau$。
2. 记 $\mathbf{M} = \begin{pmatrix} -\mathbf{A} & \mathbf{Q}_c \\ \mathbf{0} & \mathbf{A}^\top \end{pmatrix}$，对 $\mathbf{E}(\tau) = \exp(\mathbf{M}\tau) = \begin{pmatrix} \mathbf{F}_1(\tau) & \mathbf{G}_1(\tau) \\ \mathbf{0} & \mathbf{F}_2(\tau) \end{pmatrix}$ 求导 $\mathbf{E}'(\tau) = \mathbf{M}\mathbf{E}(\tau)$，比较各子块得：
   $$\mathbf{F}_2'(\tau) = \mathbf{A}^\top \mathbf{F}_2(\tau) \implies \mathbf{F}_2(\tau) = e^{\mathbf{A}^\top \tau} = \boldsymbol{\Phi}(\tau)^\top$$
   $$\mathbf{G}_1'(\tau) = -\mathbf{A}\mathbf{G}_1(\tau) + \mathbf{Q}_c e^{\mathbf{A}^\top \tau}, \qquad \mathbf{G}_1(0) = \mathbf{0}$$
   两侧左乘积分因子 $e^{\mathbf{A}\tau}$ 得 $\frac{d}{d\tau}\big(e^{\mathbf{A}\tau}\mathbf{G}_1(\tau)\big) = e^{\mathbf{A}\tau}\mathbf{Q}_c e^{\mathbf{A}^\top \tau}$，从 $0$ 积分至 $\Delta t$ 即得 $\mathbf{F}_2(\Delta t)^\top \mathbf{G}_1(\Delta t) = e^{\mathbf{A}\Delta t}\mathbf{G}_1(\Delta t) = \mathbf{Q}_{\text{proc}}(\Delta t)$。证毕。 $\blacksquare$

### 3.3 信息性复诊点过程、异步掩码与生存概率不等式

1. **潜在条件强度与过滤边缘强度**：定义已过时间 $a_t = t - T_{N_{t^-}}$（左连续过程，$da_t = dt$ 于 $t \neq T_i$，$a_{T_i^+} = 0$）。潜在状态条件复诊强度定义为：
   $$\lambda_t = \lambda_\theta(\mathbf{X}_{t^-}, \mathbf{H}_{t^-}, t) = \operatorname{softplus}\big(g_\theta(\mathbf{X}_{t^-}, \mathbf{H}_{t^-}, t)\big) + \epsilon > 0$$
   其在自然观测过滤 $\mathcal{F}_t = \sigma\big(\mathbf{s}, \mathbf{u}_{[0,t]}, N_{[0,t]}, \{(T_i, \mathbf{M}_i, \mathbf{Y}_i^{\text{obs}}) : T_i \le t\}\big)$ 下的边缘可观测强度为 $\bar{\lambda}_t \triangleq \mathbb{E}[\lambda_t \mid \mathcal{F}_{t^-}]$。
2. **未来生存概率的严格表达**：令 $\Delta T \triangleq T_{N_t + 1} - t$。在单向驱动假设下，给定 $\mathcal{F}_t$、未来控制 $\mathbf{u}_{[t, t+s]}$ 以及整条未来潜在轨迹 $\mathbf{X}_{[t, t+s]}$，区间 $(t, t+s]$ 内无复诊发生时历史特征沿确定性无跳跃轨道 $\mathbf{H}_r^{(0)}$（如 $a_r = a_t + (r-t)$）演化，条件生存概率为 $\exp\!\big(-\int_t^{t+s}\lambda_\theta(\mathbf{X}_r, \mathbf{H}_r^{(0)}, r)\,dr\big)$。对未知未来潜在轨迹取期望，由全期望公式得：
   $$\mathbb{P}\big(\Delta T > s \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+s]}\big) = \mathbb{E}\!\left[\exp\!\left(-\int_t^{t+s} \lambda_\theta\big(\mathbf{X}_r, \mathbf{H}_r^{(0)}, r\big)\,dr\right) \;\middle|\; \mathcal{F}_t, \mathbf{u}_{[t, t+s]}\right]$$
   由于 $z \mapsto e^{-z}$ 严格凸，由 Jensen 不等式可知上式严格大于 $\exp\!\big(-\int_t^{t+s} \mathbb{E}[\lambda_\theta(\mathbf{X}_r, \mathbf{H}_r^{(0)}, r) \mid \mathcal{F}_t, \mathbf{u}]\,dr\big)$（除非强度退化为与 $\mathbf{X}_r$ 无关的确定函数），故**不能用单一均值轨迹直接代入指数积分**。
3. **异步检测掩码与观测发射**：形式与第一部分一致，将离散状态 $s$ 替换为连续状态 $\mathbf{X}_{T_i}$：掩码条件概率为 $q_\theta(\mathbf{m}_i \mid \mathbf{X}_{T_i}, \mathbf{H}_{T_i^-})$，常规连续指标发射为 $\mathcal{N}(\mu_{\theta,d}(\mathbf{X}_{T_i}), \sigma_{\theta,d}^2(\mathbf{X}_{T_i}))$，病毒载量左删失发射为分段 Tobit 似然 $\ell_{\theta,\text{VL}}(y_{i,\text{VL}}^{\text{obs}} \mid \mathbf{X}_{T_i})$。

### 3.4 连续状态滤波演化与三步顺序贝叶斯更新

定义后验滤波测度 $\pi_t(dx) \triangleq \mathbb{P}(\mathbf{X}_t \in dx \mid \mathcal{F}_t)$。

**定理 3（点过程观测下的 Kushner–Stratonovich 滤波方程与三步顺序更新）**
设潜在扩散过程 $\{\mathbf{X}_t\}$ 的无穷小生成元为 $\mathcal{L}_{\mathbf{u}_t, t}$，其形式伴随（Fokker–Planck 前向算子）为 $\mathcal{L}_{\mathbf{u}_t, t}^*$。则：
1. 对任意有界光滑测试函数 $\varphi \in C_b^2(\mathbb{R}^K)$，滤波测度在仅观察复诊点过程 $N_t$ 下满足 Kushner–Stratonovich 方程：
   $$d\pi_t(\varphi) = \pi_t\big(\mathcal{L}_{\mathbf{u}_t, t}\varphi\big)\,dt + \frac{\pi_{t^-}\big(\varphi(\lambda_t - \bar{\lambda}_{t^-})\big)}{\bar{\lambda}_{t^-}}\big(dN_t - \bar{\lambda}_{t^-}\,dt\big)$$
2. **无复诊区间（$t \in (T_{i-1}, T_i)$，$dN_t = 0$）**：滤波密度 $p_t(x) = \pi_t(dx)/dx$ 满足非线性偏微分方程：
   $$\frac{\partial p_t(x)}{\partial t} = \mathcal{L}_{\mathbf{u}_t, t}^* p_t(x) - \Big(\lambda_\theta(x, \mathbf{H}_t, t) - \bar{\lambda}_t\Big)p_t(x), \qquad \bar{\lambda}_t = \int \lambda_\theta(x, \mathbf{H}_t, t)p_t(x)\,dx$$
   且该演化严格保持总概率质量守恒（$\frac{d}{dt}\int p_t(x)\,dx = 0$）。
3. **复诊时刻 $T_i$（$dN_{T_i} = 1$）**：依次揭示复诊到达、检测掩码 $\mathbf{m}_i$ 与化验结果 $\mathbf{y}_i^{\text{obs}}$ 时，滤波分布按严格三步顺序贝叶斯更新跃迁（$\pi_i^- \to \pi_i^N \to \pi_i^M \to \pi_i^+$）：
   $$\pi_i^N(dx) = \frac{\lambda_\theta(x, \mathbf{H}_{T_i^-}, T_i)\,\pi_i^-(dx)}{\int \lambda_\theta(x', \mathbf{H}_{T_i^-}, T_i)\,\pi_i^-(dx')}, \quad \pi_i^M(dx) = \frac{q_\theta(\mathbf{m}_i \mid x, \mathbf{H}_{T_i^-})\,\pi_i^N(dx)}{\int q_\theta(\mathbf{m}_i \mid x', \mathbf{H}_{T_i^-})\,\pi_i^N(dx')}, \quad \pi_i^+(dx) = \frac{\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x, \mathbf{m}_i)\,\pi_i^M(dx)}{\int \ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x', \mathbf{m}_i)\,\pi_i^M(dx')}$$

**推导与守恒验证**：
* 在无复诊区间将 $dN_t = 0$ 代入弱形式方程，得 $\frac{d}{dt}\int \varphi(x)p_t(x)\,dx = \int (\mathcal{L}_{\mathbf{u}_t, t}\varphi)(x)p_t(x)\,dx - \int \varphi(x)(\lambda_\theta - \bar{\lambda}_t)p_t(x)\,dx$。由伴随算子定义 $\int (\mathcal{L}\varphi)p = \int \varphi (\mathcal{L}^* p)$ 及 $\varphi$ 的任意性即得密度方程。取 $\varphi \equiv 1$：因 $\mathcal{L}1 = 0$，有 $\int \mathcal{L}^* p_t(x)\,dx = 0$，且 $\int (\lambda_\theta - \bar{\lambda}_t)p_t(x)\,dx = \bar{\lambda}_t - \bar{\lambda}_t \cdot 1 = 0$，故总质量恒为 $1$。
* 在复诊跃迁瞬间 $dN_{T_i} = 1$（$dt = 0$），弱形式方程给出跃迁量 $\Delta \pi_{T_i}(\varphi) = \frac{\pi_{T_i^-}(\varphi \lambda) - \bar{\lambda}_{T_i^-}\pi_{T_i^-}(\varphi)}{\bar{\lambda}_{T_i^-}} = \frac{\pi_{T_i^-}(\varphi \lambda)}{\bar{\lambda}_{T_i^-}} - \pi_{T_i^-}(\varphi)$，故 $\pi_i^N(\varphi) = \pi_{T_i^-}(\varphi) + \Delta\pi_{T_i}(\varphi) = \frac{\pi_i^-(\varphi\lambda)}{\bar{\lambda}_i}$，即得第一步更新；其后在给定到达事件的过滤下依次应用贝叶斯定理即得第二步 $\pi_i^M$ 与第三步 $\pi_i^+$。 $\blacksquare$

### 3.5 条件顺序分解的链式边缘化联合似然

**定理 4（链式边缘化恒等式与逐步边缘化负对数似然）**
基于定理 3 的三步顺序分布 $(\pi_i^-, \pi_i^N, \pi_i^M)$，定义三个条件边缘化量：
$$\bar{\lambda}_i = \int \lambda_\theta(x, \mathbf{H}_{T_i^-}, T_i)\,\pi_i^-(dx), \quad \bar{q}_i(\mathbf{m}_i \mid \Delta N_i = 1) = \int q_\theta(\mathbf{m}_i \mid x, \mathbf{H}_{T_i^-})\,\pi_i^N(dx), \quad \bar{\ell}_i(\mathbf{y}_i^{\text{obs}} \mid \Delta N_i = 1, \mathbf{m}_i) = \int \ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x, \mathbf{m}_i)\,\pi_i^M(dx)$$
则三者乘积严格等于在复诊前先验 $\pi_i^-$ 下的联合积分：
$$\bar{\lambda}_i \cdot \bar{q}_i(\mathbf{m}_i \mid \Delta N_i = 1) \cdot \bar{\ell}_i(\mathbf{y}_i^{\text{obs}} \mid \Delta N_i = 1, \mathbf{m}_i) = \int \lambda_\theta(x, \mathbf{H}_{T_i^-}, T_i)\,q_\theta(\mathbf{m}_i \mid x, \mathbf{H}_{T_i^-})\,\ell_\theta(\mathbf{y}_i^{\text{obs}} \mid x, \mathbf{m}_i)\,\pi_i^-(dx)$$
由此，单患者在 $[0, T_{\text{end}}]$ 内完整轨迹（令 $N = N_{T_{\text{end}}}$）的精确边缘负对数似然（Stepwise Marginal NLL）为：
$$\mathcal{L}_{\mathrm{NLL}}(\theta) = \sum_{i=1}^{N} \left[ \int_{T_{i-1}}^{T_i} \bar{\lambda}_{r^-}\,dr - \log \bar{\lambda}_i - \log \bar{q}_i(\mathbf{m}_i \mid \Delta N_i = 1) - \log \bar{\ell}_i(\mathbf{y}_i^{\text{obs}} \mid \Delta N_i = 1, \mathbf{m}_i) \right] + \int_{T_N}^{T_{\text{end}}} \bar{\lambda}_{r^-}\,dr$$

**证明**：
将 $\pi_i^N(dx) = \frac{\lambda_\theta \pi_i^-(dx)}{\bar{\lambda}_i}$ 与 $\pi_i^M(dx) = \frac{q_\theta \pi_i^N(dx)}{\bar{q}_i} = \frac{q_\theta \lambda_\theta \pi_i^-(dx)}{\bar{\lambda}_i \bar{q}_i}$ 依次代入 $\bar{\ell}_i$ 的定义：
$$\bar{\ell}_i = \int \ell_\theta \cdot \frac{q_\theta \lambda_\theta}{\bar{\lambda}_i \bar{q}_i}\,\pi_i^-(dx) \quad \Longrightarrow \quad \bar{\lambda}_i \cdot \bar{q}_i \cdot \bar{\ell}_i = \int \lambda_\theta\,q_\theta\,\ell_\theta\,\pi_i^-(dx)$$
*(这严格说明：不能将 $\lambda_\theta, q_\theta, \ell_\theta$ 各自独立对 $\pi_i^-$ 积分后再相乘，因三者共享未知潜状态 $x$。)* 再由标记点过程的 Jacod–Watanabe 对数似然定理，边缘可预测强度 $\bar{\lambda}_{r^-}$ 与条件标记密度 $\bar{q}_i \bar{\ell}_i$ 组合即得 $[0, T_{\text{end}}]$ 上的总负对数似然（含末项右删失生存积分 $\int_{T_N}^{T_{\text{end}}}\bar{\lambda}_{r^-}\,dr$）。证毕。 $\blacksquare$

### 3.6 非高斯左删失下的近似滤波：精确 1D Tobit Gaussian ADF 与粒子滤波

由于 $\lambda_\theta$、$q_\theta$ 与 VL 左删失似然破坏了高斯封闭性，实际推断采用递进谱系：（1）退化线性高斯下的精确 Kalman 滤波；（2）**高斯假设密度滤波（Gaussian ADF）**；（3）**粒子滤波（SMC）**。下面给出线性高斯发射下左删失病毒载量的**精确 1D Gaussian ADF 矩匹配更新定理**：

**命题 2（左删失观测的精确 1D Gaussian ADF 矩匹配更新）**
设观测前潜在状态先验为 $\mathbf{x} \sim \mathcal{N}(\boldsymbol{\mu}, \mathbf{P})$，潜在对数病毒载量线性高斯发射为 $y^* = \mathbf{h}^\top \mathbf{x} + d_0 + \varepsilon$（$\varepsilon \sim \mathcal{N}(0, \sigma^2)$ 独立于 $\mathbf{x}$）。记预测均值 $m_y = \mathbf{h}^\top \boldsymbol{\mu} + d_0$、预测方差 $v_y = \mathbf{h}^\top \mathbf{P} \mathbf{h} + \sigma^2$、标准差 $s_y = \sqrt{v_y}$ 及 Kalman 增益 $\mathbf{k} = \mathbf{P}\mathbf{h}/v_y$。当观察到左删失事件 $E = \{y^* \le c\}$ 时，令 $\alpha = \frac{c - m_y}{s_y}$ 及逆 Mills 比 $\lambda_{\text{IMR}}(\alpha) \triangleq \frac{\phi(\alpha)}{\Phi(\alpha)}$，则：
1. 该事件的精确边缘似然为 $\mathbb{P}(E) = \Phi(\alpha)$；
2. 后验分布 $\mathbb{P}(\mathbf{x} \in \cdot \mid E)$ 的**精确一阶矩与二阶矩**为：
   $$\boldsymbol{\mu}^+ = \boldsymbol{\mu} - \mathbf{k}\,s_y \lambda_{\text{IMR}}(\alpha), \qquad \mathbf{P}^+ = \mathbf{P} - \mathbf{k}\mathbf{k}^\top v_y\Big(\alpha \lambda_{\text{IMR}}(\alpha) + \lambda_{\text{IMR}}(\alpha)^2\Big)$$
   且 $\mathbf{P}^+$ 恒保持严格正定。

**证明**：
1. 由联合高斯性，$(\mathbf{x}, y^*)$ 联合正态，边际 $y^* \sim \mathcal{N}(m_y, v_y)$，故 $\mathbb{P}(y^* \le c) = \Phi(\alpha)$；且条件分布为 $\mathbf{x} \mid y^* \sim \mathcal{N}\big(\boldsymbol{\mu} + \mathbf{k}(y^* - m_y), \; \mathbf{P} - v_y\mathbf{k}\mathbf{k}^\top\big)$。
2. 令标准正态 $Z = (y^* - m_y)/s_y$，则事件 $E$ 等价于 $\{Z \le \alpha\}$。利用 $\phi'(z) = -z\phi(z)$ 与分部积分计算上截断标准正态前两阶矩：
   $$\mathbb{E}[Z \mid Z \le \alpha] = \frac{1}{\Phi(\alpha)}\int_{-\infty}^{\alpha} z\phi(z)\,dz = -\frac{\phi(\alpha)}{\Phi(\alpha)} = -\lambda_{\text{IMR}}(\alpha)$$
   $$\mathbb{E}[Z^2 \mid Z \le \alpha] = \frac{1}{\Phi(\alpha)}\left(\big[-z\phi(z)\big]_{-\infty}^\alpha + \int_{-\infty}^\alpha \phi(z)\,dz\right) = 1 - \alpha\lambda_{\text{IMR}}(\alpha)$$
   故 $\operatorname{Var}(Z \mid Z \le \alpha) = 1 - \alpha\lambda_{\text{IMR}}(\alpha) - \lambda_{\text{IMR}}(\alpha)^2 \in (0, 1)$。
3. 由全期望与全协方差公式：
   $$\boldsymbol{\mu}^+ = \mathbb{E}\big[\mathbb{E}[\mathbf{x} \mid y^*] \mid E\big] = \boldsymbol{\mu} + \mathbf{k}\,s_y\,\mathbb{E}[Z \mid Z \le \alpha] = \boldsymbol{\mu} - \mathbf{k}\,s_y \lambda_{\text{IMR}}(\alpha)$$
   $$\mathbf{P}^+ = \big(\mathbf{P} - v_y\mathbf{k}\mathbf{k}^\top\big) + \mathbf{k}\mathbf{k}^\top \operatorname{Var}(y^* \mid E) = \mathbf{P} - \mathbf{k}\mathbf{k}^\top v_y\big(1 - \operatorname{Var}(Z \mid Z \le \alpha)\big)$$
   代入 $\operatorname{Var}(Z \mid Z \le \alpha)$ 即得目标式。因 $\mathbf{P} - v_y\mathbf{k}\mathbf{k}^\top \succ \mathbf{0}$ 且 $\operatorname{Var}(y^* \mid E) > 0$，故 $\mathbf{P}^+ \succ \mathbf{0}$ 恒成立。证毕。 $\blacksquare$

### 3.7 前推一致性与病毒载量双口径预测公式

1. **Chapman–Kolmogorov 前推算子一致性**：定义将 $s$ 时刻潜在分布前推至 $t$ 时刻（不含观测滤波更新）的前推算子 $\mathcal{P}_{s,t}^{\mathbf{u}}$，其满足前推复合恒等式：
   $$\mathcal{P}_{s,t}^{\mathbf{u}} = \mathcal{P}_{r,t}^{\mathbf{u}} \circ \mathcal{P}_{s,r}^{\mathbf{u}}, \qquad \forall \, 0 \le s \le r \le t$$
   *(注：前推算子先作用 $\mathcal{P}_{s,r}^{\mathbf{u}}$ 再作用 $\mathcal{P}_{r,t}^{\mathbf{u}}$，与作用于测试函数的后向 Koopman 半群算子复合顺序相反。)*
2. **固定时间点 $t + \Delta$ 的预测分布与 VL 双口径期望**：令 $\pi_{t+\Delta \mid t} = \mathcal{P}_{t, t+\Delta}^{\mathbf{u}}(\pi_t)$。常规指标预测密度为 $\int \mathcal{N}(y \mid \mu_{\theta,d}(x), \sigma_{\theta,d}^2(x))\,\pi_{t+\Delta \mid t}(dx)$。对病毒载量，区分潜在真实值 $Y_{\text{VL}}^*$ 与临床记录值 $Y_{\text{VL}} = \max(Y_{\text{VL}}^*, c)$：

**命题 3（左删失病毒载量临床记录值条件期望公式）**
在对数 VL 尺度上，给定潜在状态 $x$，令 $\alpha(x) = \frac{c - \mu_{\theta,\text{VL}}(x)}{\sigma_{\theta,\text{VL}}(x)}$。则临床记录值 $Y_{t+\Delta, \text{VL}} = \max(Y_{t+\Delta, \text{VL}}^*, c)$ 在检测下限 $c$ 处具有点概率质量 $p_c = \int \Phi(\alpha(x))\,\pi_{t+\Delta \mid t}(dx)$，其精确条件期望为：
$$\mathbb{E}\big[Y_{t+\Delta, \text{VL}} \;\big|\; \mathcal{F}_t, \mathbf{u}_{[t, t+\Delta]}\big] = \int \Big[\mu_{\theta,\text{VL}}(x) + \sigma_{\theta,\text{VL}}(x)\phi(\alpha(x)) + \big(c - \mu_{\theta,\text{VL}}(x)\big)\Phi(\alpha(x))\Big]\,\pi_{t+\Delta \mid t}(dx)$$

**证明**：
固定 $x$，简记 $\mu = \mu_{\theta,\text{VL}}(x)$、$\sigma = \sigma_{\theta,\text{VL}}(x)$、$\alpha = \frac{c - \mu}{\sigma}$，并令 $Y^* = \mu + \sigma Z$（$Z \sim \mathcal{N}(0, 1)$）。则：
$$\mathbb{E}\big[\max(Y^*, c) \mid x\big] = c\,\mathbb{P}(Z \le \alpha) + \mathbb{E}\big[(\mu + \sigma Z)\,\mathbb{I}(Z > \alpha)\big] = c\,\Phi(\alpha) + \mu\big(1 - \Phi(\alpha)\big) + \sigma\int_\alpha^\infty z\phi(z)\,dz$$
由 $\int_\alpha^\infty z\phi(z)\,dz = [-\phi(z)]_\alpha^\infty = \phi(\alpha)$，整理即得 $\mu + \sigma\phi(\alpha) + (c - \mu)\Phi(\alpha)$。再对 $\pi_{t+\Delta \mid t}(dx)$ 积分即证。 $\blacksquare$

*(注：临床记录值的预测区间必须由该混合分布 CDF 求逆分位数得到，不能直接套用正态对称区间；若需反变换回原始病毒拷贝数尺度，须通过分布变换而非直接对期望取指数，避免 Jensen 不等式偏差。)*

---

## 四、 第三部分：非马尔可夫连续时间注意力混合密度融合框架（ContiFormer-MDN）

### 4.1 从无穷维滤波测度到非马尔可夫摊销编码

在一阶马尔可夫框架（第一、二部分）中，全部历史信息被压缩进当前有限维状态 $Z_t$ 或 $\mathbf{X}_t$；当长期随访中存在跨多期的高阶趋势或非马尔可夫依赖时，可将有限维神经网络状态向量 $\mathbf{h}_t = \text{Encoder}_\theta(\mathcal{F}_t) \in \mathbb{R}^H$ 视为对严格滤波测度 $\pi_t$ 的**摊销参数化近似（Amortized Filtering Approximation）**，通过**连续时间因果自注意力（Continuous-Time Transformer）**直接建模任意历史时间戳对目标查询时刻的长程贡献。

### 4.2 因果连续时间注意力与相对时间衰减核

定义可学习连续时间编码映射 $\boldsymbol{\psi}(t) = \big[w_0 t + b_0, \, \sin(\mathbf{w} t + \mathbf{b})\big] \in \mathbb{R}^H$。将基线特征编码为 $t=0$ 处的初始词元 $\mathbf{e}_0 = \mathbf{W}_s \mathbf{s} + \boldsymbol{\psi}(0)$，历史随访事件编码为 $\mathbf{e}_j = \mathbf{W}_o [\mathbf{y}_j^{\text{obs}} \odot \mathbf{m}_j, \, \mathbf{m}_j, \, \mathbf{u}_j] + \boldsymbol{\psi}(T_j)$（$j \ge 1$）。对任意未来查询时刻 $t_q = t + \Delta$ 及情景治疗方案 $\mathbf{u}_q$，构造查询向量 $\mathbf{q}(t_q, \mathbf{u}_q) = \mathbf{W}_q [\boldsymbol{\psi}(t_q), \mathbf{u}_q]$。

为严格保证因果性并显式注入连续时间衰减先验，第 $h$ 个注意力头对历史位置 $j$（$T_j \le t$）的注意力权重定义为：
$$\alpha_{h}(t_q, T_j) = \frac{\exp\!\left(\dfrac{\mathbf{q}_h^\top \mathbf{k}_{h, j}}{\sqrt{d_h}} - \gamma_h (t_q - T_j)_+\right)}{\sum_{T_l \le t} \exp\!\left(\dfrac{\mathbf{q}_h^\top \mathbf{k}_{h, l}}{\sqrt{d_h}} - \gamma_h (t_q - T_l)_+\right)}, \qquad \gamma_h = \operatorname{softplus}(\tilde{\gamma}_h) > 0$$
其中 $-\gamma_h (t_q - T_j)_+$ 为可学习的指数时间衰减偏置，使模型在保留长程记忆的同时对远期陈旧记录自动降权。

### 4.3 多峰高斯混合发射头（MDN）与联合观测训练目标

标准深度连续时间模型（如单高斯输出的 Neural ODE / ContiFormer）只能输出单峰正态预测，难以刻画真实 HIV 随访中的偏态长尾与“持续抑制 vs. 突然病毒反弹”的双峰风险。为此，在注意力表示 $\mathbf{h}(t_q, \mathbf{u}_q)$ 之上引入 **$M$ 成分高斯混合密度头（Mixture Density Network, MDN）**：
$$p_\theta\big(Y_{t_q, d}^* = y \;\big|\; \mathcal{F}_t, \mathbf{u}_q\big) = \sum_{m=1}^M w_{m, d}(\mathbf{h})\,\mathcal{N}\big(y \;\big|\; \mu_{m, d}(\mathbf{h}), \, \sigma_{m, d}^2(\mathbf{h})\big), \qquad \sum_{m=1}^M w_{m, d}(\mathbf{h}) = 1$$

* **VL 自适应左删失混合似然**：当第 $i$ 次复诊的病毒载量发生左删失（$\delta_i = 1$）时，精确边缘似然为混合 CDF 概率 $\sum_{m=1}^M w_{m,\text{VL}}(\mathbf{h}_i)\,\Phi\!\left(\frac{c_i - \mu_{m,\text{VL}}(\mathbf{h}_i)}{\sigma_{m,\text{VL}}(\mathbf{h}_i)}\right)$；其临床记录值双口径期望直接按命题 3 对 $M$ 个分量以权重 $w_{m,\text{VL}}(\mathbf{h})$ 加权求和即得。
* **信息性观测联合目标**：同一连续时间注意力表示可并行驱动复诊强度头 $\lambda_\theta(\mathbf{h}(r^-), r) = \operatorname{softplus}(g_\theta(\mathbf{h}(r^-))) + \epsilon$（Transformer Hawkes 点过程）与异步掩码头 $q_{\theta,d}(\mathbf{h}(T_i^-))$，通过统一负对数似然联合优化：
  $$\mathcal{L}_{\text{joint}}^{\text{CT-Trans}}(\theta) = \int_0^{T_{\text{end}}} \lambda_\theta(\mathbf{h}(r^-), r)\,dr - \sum_{i=1}^N \left[\log \lambda_\theta(\mathbf{h}(T_i^-), T_i) + \log q_\theta(\mathbf{m}_i \mid \mathbf{h}(T_i^-)) + \log \ell_\theta^{\text{MDN}}(\mathbf{y}_i^{\text{obs}} \mid \mathbf{h}(T_i^-), \mathbf{m}_i)\right]$$

---

## 五、 分阶段实施路线与实验验证设计

### 5.1 渐进式实施路线与工作量控制

* **阶段 A（真实队列数据可行性审计 ）**：核查 `病例报告ID` 唯一性、日期逻辑一致性与同日记录合并规则；检验复诊间隔 $\Delta T$ 与前次 CD4/VL 的相关性（证实 IP）；统计 14 项指标检出率与“检查套餐”共现矩阵（证实 IO 结构）；核查 VL 检测下限 $c_i$ 随年份/批次的分布；审计死亡/失访/转院比例并建立严格按患者隔离的训练/验证/测试划分。
* **阶段 B（第一部分：Informative CT-HMM 精确解析模型）**：实现生成元矩阵 $\mathbf{Q}(\mathbf{u})$、精确矩阵指数滤波、IP+IO 联合似然与 Tobit 左删失（采用 K-means 初始化避免状态合并），在真实队列上测试状态数 $S \in \{3, 4, 5, 6\}$，提取临床状态转移图谱并验证信息性观测增益。
* **阶段 C（第二部分：Controlled OU + 精确 Kalman / 1D Tobit ADF）**：实现 Hurwitz 稳定 Controlled OU、Van Loan 精确转移核与 1D Tobit ADF 更新，并按需接入信息性复诊/掩码更新，量化连续状态相对离散状态在平滑演变指标上的优势。
* **阶段 D（第三部分：ContiFormer-MDN 联合观测主力模型）**：针对长程非马尔可夫趋势与多峰概率分布，实现连续时间因果注意力 + $M$ 成分高斯混合 Tobit 输出 + 信息性复诊/掩码联合目标，并与阶段 B/C 形成完整的“精确离散 $\to$ 连续扩散 $\to$ 神经注意力混合密度”闭环对照。
* **【按需扩展】阶段 E（粒子滤波 SMC 近似误差验证）**：仅当阶段 C 的 Gaussian ADF 在强非高斯后验下出现明显校准偏差时，在核心子集上补充 SMC 对比实验。
* **【按需扩展】阶段 F（非齐次扩散 / Switching Controlled OU）**：仅当阶段 C 在跨多年长跨度外推中出现系统性阶段残差时引入，不作为第一版必做项。

### 5.2 精简精锐对照基线、消融实验与多维评价体系

* **对照基线**：
  * 经典临床与统计基线：LOCF、线性混合效应模型（LME）；
  * 经典连续时间深度基线：ODE-RNN（*NeurIPS 2019*）；
  * 2022–2025 前沿不规则时序代表：CRU（*ICML 2022*，对应非信息性 Controlled OU）、ContiFormer（*NeurIPS 2023*）、GraFITi（*AAAI 2024*）或 Selective SSM（*2024–2025*）；
  * 本文三层递进模型：Informative CT-HMM、Controlled OU（Tobit ADF）、ContiFormer-MDN 联合观测模型。
* **核心消融维度**：(1) 离散态 vs. 连续态 vs. 连续时间注意力混合密度；(2) 非信息性 vs. 仅 IP vs. 完整 IP+IO；(3) 单通道独立掩码 vs. 检查套餐分组掩码；(4) VL 普通高斯回归 vs. 自适应 Tobit 左删失似然；(5) 单峰高斯输出 vs. 多峰高斯混合（MDN）输出；(6) Gaussian ADF vs. 粒子滤波（SMC）。
* **多维评价体系（采用 Rolling-Origin 滚动预测起点评估）**：
  * **点预测精度**：MAE、RMSE；
  * **概率分布质量与校准**：负对数似然（NLL，VL 按删失混合似然评估）、连续分级概率评分（CRPS）、90% 预测区间覆盖率（PICP）与平均区间宽度、概率积分变换（PIT）校准曲线；
  * **复诊时间预测**：Visit-time NLL 及 30天/90天/180天复诊窗口发生率 Brier Score 与校准差距；
  * **分层稳健性**：按 ART 治疗阶段、基线 CD4 分层与随访稀疏度分层报告指标及置信区间。
