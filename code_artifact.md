# 面向不规则临床纵向数据的多模态连续时间联合建模技术报告

## 摘要

真实世界临床数据具有**不规则采样**、**高维多指标缺失**、**动态治疗干预**以及**死亡竞争风险**等核心挑战。传统的离散时间序列模型难以在连续时间轴上精确刻画生理指标的动态演化与反事实治疗响应。本报告提出并系统阐述了一套融合**受控 Ornstein-Uhlenbeck (OU) 隐状态动力学**、**ContiFormer 连续时间点过程**与**变分摊销滤波**的临床多模态联合建模框架。报告首先明确了三张核心临床基础表的关联关系与记录粒度；其次，构建了统一的历史与未来治疗路径连续编码机制、多指标低秩加对角条件相关观测模型，以及严格满足非负性与积分可解性的 ContiFormer 条件强度函数；在推断与理论层面，严格界定了变分下界（ELBO）中 Jensen 不等式的成立条件，并系统分析了模型参数的结构与实际可辨识性；最后，设计了区分“已有患者动态预测”与“新患者冷启动泛化”的双轨评估协议、已知数据生成过程（DGP）的模拟验证实验、死亡竞争风险敏感性分析，并规划了向 Switching OU、联合多指标 MDN 及长程状态空间模型演进的后续研究路线。

---

## 1. 引言与研究背景

在重症监护（ICU）、肿瘤随访及慢性病管理等临床场景中，电子健康记录（EHR）持续记录着患者的静态基线特征、不规则采样的实验室检验与生命体征、动态调整的治疗干预措施以及最终的临床终点事件（如疾病复发、器官衰竭或全因死亡）。

对这类数据进行精准建模面临四大核心难题：
1. **时间不规则性与信息性采样（Informative Sampling）**：临床检验的采样频率往往与患者病情严重程度高度相关，简单的离散时间网格插值会引入严重偏差并丢失采样密度本身蕴含的风险信息。
2. **历史治疗与未来路径的表征割裂**：模型不仅需要拟合历史治疗下的生理轨迹，还需在给定未来计划治疗方案的条件下进行反事实轨迹推演（Rollout），这要求历史与未来干预具有严格一致的数学编码。
3. **多指标瞬时相关与高缺失率**：单次采血往往仅检测部分指标，且同一器官系统的指标（如肝功能 ALT/AST）在潜状态之外仍存在显著的瞬时残差相关性。
4. **死亡竞争风险（Competing Risks）**：死亡作为终止事件会截断后续的纵向观测与其他非致命临床事件，若将其简单视为非信息性右删失（Naive Censoring），将导致目标事件风险的严重高估或偏差。

为系统解决上述问题，本报告建立了一套端到端的连续时间联合概率模型与评估规范。

---

## 2. 临床数据结构与预处理规范

为消除多源临床数据融合与时序对齐中的歧义，严格定义核心临床数据库中的三张基础表、主外键约束及记录粒度如下：

### 2.1 三张核心临床表的关联关系与记录粒度

| 表名 | 记录粒度 (Granularity) | 主键 (PK) | 外键 (FK) | 关联关系 | 核心字段示例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 患者基线表 (`Patient_Baseline`)** | **患者级**（每位患者唯一一条静态记录） | `patient_id` | 无 | 基准主表（1 对多） | 人口学特征（年龄、性别）、既往史、基线分期、入组时间 $t_{\text{enroll}}$ |
| **2. 纵向检验与体征表 (`Longitudinal_Labs`)** | **不规则时间戳-指标级**（单次采血/测量产生多条记录） | `lab_record_id` | `patient_id`, `visit_id` | 与基线表为 $N:1$ | 测量时间戳 $t_{i,j}$、指标代码 `biomarker_id`、观测值 $y_{i,j,m}$、缺失掩码 $m_{i,j,m}$ |
| **3. 治疗干预与临床事件表 (`Treatment_Events`)** | **区间/事件级**（给药起止区间或临床终点事件） | `event_record_id` | `patient_id`, `visit_id` | 与基线表为 $N:1$ | 干预类型/药物代码、剂量、开始时间 $t_{\text{start}}$、结束时间 $t_{\text{end}}$、事件类型（复发、死亡、删失） |

### 2.2 时序对齐与防数据泄露约束

1. **统一连续时间原点**：所有绝对时间戳均转换为相对于入组时间 $t_{\text{enroll}}$ 的连续相对时间 $t \ge 0$（单位：天或小时）。
2. **同时间戳冲突消解**：若 `Longitudinal_Labs` 中同一患者在同一精确时间戳 $t_{i,j}$ 存在同一指标的多条记录，按“检验科复核标记优先 $\rightarrow$ 剔除极端仪器异常值 $\rightarrow$ 算术均值聚合”规则去重，确保每个时间戳对应唯一的观测向量 $\mathbf{y}_{i,j} \in \mathbb{R}^M$ 及对应的观测掩码 $\mathbf{m}_{i,j} \in \{0, 1\}^M$。
3. **严格因果边界（防泄露）**：在任意预测界标时刻（Landmark Time）$t_0$，模型状态滤波仅允许访问满足 $t_{i,j} \le t_0$ 的检验记录与 $t_{\text{start}} \le t_0$ 的历史治疗记录；$(t_0, t_0 + \Delta]$ 区间内的治疗计划仅作为已知条件控制输入，严禁引入任何未来观测信息。

---

## 3. 统一连续时间生成与推断模型

### 3.1 统一未来治疗路径的连续编码

为保证历史拟合与未来反事实轨迹推演（Rollout）在特征空间上的严格一致性，定义统一的连续时间控制输入编码 $\mathbf{u}(t) \in \mathbb{R}^{d_u}$。

对于临床涉及的 $R$ 种治疗手段，在任意连续时刻 $t \ge 0$ 构造瞬时治疗强度向量 $\mathbf{a}(t) = [a_1(t), a_2(t), \dots, a_R(t)]^\top$：
* **持续给药干预**（如静脉泵注、连续口服疗程）：在给药区间 $[t_{\text{start}}, t_{\text{end}}]$ 内采用分段常数剂量率编码：
  $$a_r(t) = \frac{\text{dose}_r}{t_{\text{end}} - t_{\text{start}}} \cdot \mathbb{I}\big(t \in [t_{\text{start}}, t_{\text{end}}]\big)$$
* **瞬时脉冲干预**（如单次推注、手术、放疗）：引入药代/药效动力学（PK/PD）指数衰减核函数，将离散冲击平滑映射为连续残留效应：
  $$a_r(t) = \sum_{t_p \le t} \text{dose}_{r,p} \cdot \exp\big(-\gamma_r (t - t_p)\big)$$
  其中 $\gamma_r > 0$ 为可学习的药物代谢衰减率。

历史区间 $[0, t_0]$ 与未来预测区间 $(t_0, t_0 + \Delta]$ 共享同一个参数化编码网络 $\mathbf{u}(t) = g_{\text{treat}}(\mathbf{a}(t))$，直接注入隐状态动力学方程与 ContiFormer 注意力层。

### 3.2 受控连续时间隐状态动力学

假设每位患者的潜在生理状态 $\mathbf{z}(t) \in \mathbb{R}^d$ 由基线特征 $\mathbf{x}_{\text{base}}$ 决定初始分布 $\mathbf{z}(0) \sim \mathcal{N}(\boldsymbol{\mu}_0(\mathbf{x}_{\text{base}}), \mathbf{\Sigma}_0(\mathbf{x}_{\text{base}}))$，并随时间遵循受控多维 Ornstein-Uhlenbeck (OU) 随机微分方程：

$$\mathrm{d}\mathbf{z}(t) = -\mathbf{\Theta}\big(\mathbf{z}(t) - \boldsymbol{\mu} - \mathbf{B}\mathbf{u}(t)\big)\mathrm{d}t + \mathbf{\Sigma}_z^{1/2}\mathrm{d}\mathbf{W}(t)$$

其中：
* $\mathbf{\Theta} \in \mathbb{R}^{d \times d}$ 为均值回归速率矩阵（特征值实部大于 0 以保证稳态存在）；
* $\boldsymbol{\mu} \in \mathbb{R}^d$ 为自然基线平衡态；
* $\mathbf{B} \in \mathbb{R}^{d \times d_u}$ 为治疗干预对生理平衡态的调节矩阵；
* $\mathbf{\Sigma}_z$ 为扩散协方差矩阵，$\mathbf{W}(t)$ 为标准 $d$ 维布朗运动。

该受控 OU 过程在分段常数控制输入下具备解析转移密度，既支持高效的状态预测，又天然契合生理指标的稳态回归特性。

### 3.3 多指标条件相关观测模型

针对高维临床检验指标 $\mathbf{y}(t) \in \mathbb{R}^M$，明确区分“由共享潜状态 $\mathbf{z}(t)$ 驱动的跨时间相关性”与“同一时刻的瞬时条件相关性”。给定时刻 $t$ 的隐状态 $\mathbf{z}(t)$，观测模型定义为：

$$\mathbf{y}(t) \mid \mathbf{z}(t) \sim \mathcal{N}\big(\mathbf{C}\mathbf{z}(t) + \mathbf{d}, \; \mathbf{\Sigma}_\epsilon\big)$$

针对观测噪声协方差矩阵 $\mathbf{\Sigma}_\epsilon \in \mathbb{R}^{M \times M}$，设计两种结构并在实验中对照验证：
1. **条件独立基准（Diagonal）**：$\mathbf{\Sigma}_\epsilon = \text{diag}(\sigma_1^2, \dots, \sigma_M^2)$，假设跨指标相关性完全由低维隐状态 $\mathbf{z}(t)$ 解释。
2. **低秩加对角结构（Low-Rank + Diagonal）**：
   $$\mathbf{\Sigma}_\epsilon = \mathbf{L}\mathbf{L}^\top + \mathbf{D}, \quad \mathbf{L} \in \mathbb{R}^{M \times r} \; (r \ll M), \quad \mathbf{D} = \text{diag}(\sigma_1^2, \dots, \sigma_M^2)$$
   该结构能够显式捕捉同一批次采血或特定器官系统在潜状态之外的瞬时残差相关性，同时将协方差参数量从 $O(M^2)$ 压缩至 $O(Mr)$。

**部分缺失数据的精确边缘化**：若时刻 $t_{i,j}$ 仅观测到指标子集 $\mathcal{O}_{i,j} \subseteq \{1, \dots, M\}$，利用多元高斯分布的边缘化性质，直接提取对应子均值 $[\mathbf{C}\mathbf{z}(t_{i,j}) + \mathbf{d}]_{\mathcal{O}_{i,j}}$ 与子协方差矩阵 $[\mathbf{\Sigma}_\epsilon]_{\mathcal{O}_{i,j}, \mathcal{O}_{i,j}}$ 计算精确对数似然，无需任何均值或前向填补。

### 3.4 基于 ContiFormer 的连续时间强度与死亡竞争风险建模

为在连续时间轴上联合建模临床目标事件（$k=1$，如疾病复发/恶化）与死亡竞争风险（$k=2$），引入基于 ContiFormer 的连续时间点过程模块。

设截至时刻 $t^-$ 的历史信息滤子为 $\mathcal{H}_{t^-}$，ContiFormer 维护一条连续演化的隐状态轨迹 $\mathbf{h}(t) \in \mathbb{R}^{d_h}$：
* **观测间隙的连续演化**：在相邻观测时刻 $(t_j, t_{j+1})$ 之间，$\mathbf{h}(t)$ 融合潜状态 $\mathbf{z}(t)$ 与治疗控制 $\mathbf{u}(t)$，由神经常微分方程（Neural ODE）驱动：
  $$\frac{\mathrm{d}\mathbf{h}(t)}{\mathrm{d}t} = f_{\text{ODE}}\big(\mathbf{h}(t), \mathbf{z}(t), \mathbf{u}(t), t\big)$$
* **观测时刻的瞬时跳变更新**：在每个新观测或事件到达时刻 $t_j$，通过连续时间多头注意力机制融合历史轨迹信息：
  $$\mathbf{h}(t_j^+) = \text{Attn}_{\text{CT}}\big(\mathbf{h}(t_j^-), \mathcal{H}_{t_j}\big)$$

**条件强度函数定义**：第 $k \in \{1, \dots, K\}$ 类临床事件的瞬时原因别风险（Cause-Specific Hazard / Conditional Intensity）严格定义为：

$$\lambda_k(t \mid \mathcal{H}_{t^-}) = \lim_{\Delta t \to 0^+} \frac{\mathbb{P}\big(N_k(t + \Delta t) - N_k(t) = 1 \mid \mathcal{H}_{t^-}\big)}{\Delta t} = \psi_k\big(\mathbf{w}_k^\top \mathbf{h}(t) + b_k\big)$$

其中 $\psi_k(x) = s_k \log\big(1 + \exp(x / s_k)\big)$ 为带可学习尺度参数 $s_k > 0$ 的 Softplus 激活函数，严格保证 $\lambda_k(t \mid \mathcal{H}_{t^-}) > 0$ 且二阶光滑。

**点过程对数似然与数值积分**：在观测窗口 $[0, T]$ 内，事件序列 $\{(t_e, k_e)\}_{e=1}^E$ 的对数似然为：

$$\log p\big(\{(t_e, k_e)\}_{e=1}^E \mid \mathbf{Z}\big) = \sum_{e=1}^E \log \lambda_{k_e}(t_e \mid \mathcal{H}_{t_e^-}) - \int_0^T \sum_{k=1}^K \lambda_k(s \mid \mathcal{H}_{s^-}) \, \mathrm{d}s$$

补偿项积分 $\Lambda(t_j, t_{j+1}) = \int_{t_j}^{t_{j+1}} \sum_{k=1}^K \lambda_k(s \mid \mathcal{H}_{s^-}) \, \mathrm{d}s$ 采用 **Gauss-Legendre 数值求积**（或将其作为增广状态 $\frac{\mathrm{d}\Lambda}{\mathrm{d}t} = \sum_k \lambda_k(t)$ 与 ODE 求解器同步积分），确保梯度反向传播的数值稳定性。

**竞争风险下的累积发生率函数（CIF）**：在存在死亡竞争风险（$k=2$）时，目标事件（$k=1$）在预测窗口 $[t_0, t]$ 内的真实风险通过累积发生率函数评估，而非传统的 Kaplan-Meier 估计：

$$\text{CIF}_1(t \mid t_0, \mathcal{H}_{t_0}) = \int_{t_0}^{t} S(s \mid t_0, \mathcal{H}_{t_0}) \, \lambda_1(s \mid \mathcal{H}_{t_0}) \, \mathrm{d}s$$

其中总无事件生存函数为 $S(s \mid t_0, \mathcal{H}_{t_0}) = \exp\Big(-\int_{t_0}^s \big[\lambda_1(u \mid \mathcal{H}_{t_0}) + \lambda_2(u \mid \mathcal{H}_{t_0})\big] \, \mathrm{d}u\Big)$。

### 3.5 变分推断、ELBO 与 Jensen 不等式的严格条件

由于非线性观测与点过程似然的耦合，真实后验分布 $p_\theta(\mathbf{Z} \mid \mathbf{Y}, \mathcal{E})$ 不可解析求解。我们引入由神经网络参数化的摊销变分后验 $q_\phi(\mathbf{Z} \mid \mathbf{Y}, \mathcal{E})$，通过最大化证据下界（ELBO）进行联合优化。

令 $\mathcal{D} = (\mathbf{Y}, \mathcal{E})$ 表示全部纵向观测与临床事件数据，边际对数似然满足：

$$\log p_\theta(\mathcal{D}) = \log \int p_\theta(\mathcal{D}, \mathbf{Z}) \, \mathrm{d}\mathbf{Z} = \log \mathbb{E}_{q_\phi(\mathbf{Z} \mid \mathcal{D})} \left[ \frac{p_\theta(\mathcal{D}, \mathbf{Z})}{q_\phi(\mathbf{Z} \mid \mathcal{D})} \right]$$

应用 Jensen 不等式得到变分下界：

$$\log \mathbb{E}_{q_\phi} \left[ \frac{p_\theta(\mathcal{D}, \mathbf{Z})}{q_\phi(\mathbf{Z} \mid \mathcal{D})} \right] \ge \mathbb{E}_{q_\phi} \left[ \log \frac{p_\theta(\mathcal{D}, \mathbf{Z})}{q_\phi(\mathbf{Z} \mid \mathcal{D})} \right] = \mathcal{L}_{\text{ELBO}}(\theta, \phi; \mathcal{D})$$

**Jensen 不等式严格成立条件与等号条件**：
1. **绝对连续性（支集覆盖条件）**：必须满足 $p_\theta(\mathbf{Z} \mid \mathcal{D}) \ll q_\phi(\mathbf{Z} \mid \mathcal{D})$，即在 $p_\theta(\mathcal{D}, \mathbf{Z}) > 0$ 的区域内，$q_\phi(\mathbf{Z} \mid \mathcal{D}) > 0$ 几乎处处成立，以保证重要性权重 $W = \frac{p_\theta(\mathcal{D}, \mathbf{Z})}{q_\phi(\mathbf{Z} \mid \mathcal{D})}$ 处处有良好定义。
2. **可积性条件**：随机变量 $W$ 需满足 $W > 0$ 且 $\mathbb{E}_{q_\phi}[\vert{}\log W\vert{}] < \infty$。
3. **严格凹性与等号成立充要条件**：由于对数函数 $\log(\cdot)$ 在 $(0, +\infty)$ 上是**严格凹函数**，不等式取等号当且仅当重要性权重 $W$ 在 $q_\phi$ 测度下几乎处处为常数，即：
   $$q_\phi(\mathbf{Z} \mid \mathcal{D}) = p_\theta(\mathbf{Z} \mid \mathcal{D}) \quad \text{a.e.} \iff D_{\text{KL}}\big(q_\phi(\mathbf{Z} \mid \mathcal{D}) \,\Vert{}\, p_\theta(\mathbf{Z} \mid \mathcal{D})\big) = 0$$

---

## 4. 模型理论性质：参数可辨识性分析

连续时间隐变量模型在实际临床应用中常面临结构不可辨识（Structural Non-identifiability）与实际不可辨识（Practical Non-identifiability）问题。本节明确界定关键辨识瓶颈及对应的约束机制：

1. **潜空间旋转与尺度不变性**：
   * **问题**：对任意可逆矩阵 $\mathbf{P} \in \mathbb{R}^{d \times d}$，变换 $\tilde{\mathbf{z}}(t) = \mathbf{P}\mathbf{z}(t)$、$\tilde{\mathbf{C}} = \mathbf{C}\mathbf{P}^{-1}$、$\tilde{\mathbf{\Theta}} = \mathbf{P}\mathbf{\Theta}\mathbf{P}^{-1}$ 保持观测似然完全不变。
   * **约束方案**：固定扩散矩阵为单位阵 $\mathbf{\Sigma}_z = \mathbf{I}_d$（或下三角正定阵），并对观测矩阵 $\mathbf{C}$ 施加前 $d \times d$ 子块为单位阵的锚定约束（Anchor Constraints），消除潜空间的任意旋转与缩放自由度。
2. **均值回归率 $\mathbf{\Theta}$ 与采样间隔 $\Delta t$ 的耦合**：
   * **问题**：当临床观测间隔 $\Delta t$ 远大于生理弛豫时间 $1/\theta$ 时，OU 过程在相邻两次采样间已迅速趋近稳态分布，导致回归率 $\theta$ 与扩散方差 $\sigma^2$ 难以分离（仅能辨识稳态方差 $\sigma^2 / (2\theta)$）。
   * **缓解方案**：在预处理阶段统计各指标的有效采样频率分布，对 $\mathbf{\Theta}$ 的对角元施加弱信息 Log-Normal 先验以稳定优化，并在报告中标注高频与低频指标的参数置信区间。
3. **治疗效应 $\mathbf{B}$ 与自然基线漂移 $\boldsymbol{\mu}$ 的混淆**：
   * **问题**：若特定亚组患者几乎全部接受同一种治疗，则治疗效应与基线漂移共线。
   * **诊断方案**：要求训练队列满足治疗分配的正性/重叠假设（Positivity / Overlap），并在参数估计后计算局部 Fisher 信息矩阵的条件数（Condition Number）作为可辨识性诊断指标。

---

## 5. 实验设计与评估协议

### 5.1 双轨评估协议：已有患者预测 vs. 新患者泛化

为严格杜绝跨患者信息泄露并精准对齐不同临床部署场景，将模型评估拆分为两套独立协议：

| 评估协议 | 数据划分方式 | 临床应用场景 | 核心评估重点 |
| :--- | :--- | :--- | :--- |
| **1. 已有患者动态预测 (Within-Patient / Landmark)** | 同一患者按时间界标 $t_0$ 切分：历史 $[0, t_0]$ 用于在线状态滤波，未来 $(t_0, t_0+\Delta]$ 用于轨迹与风险评估 | 住院/随访患者的实时病情预警与个体化治疗方案调整 | 摊销滤波后验的更新速度、个体化轨迹外推精度与实时校准度 |
| **2. 新患者冷启动泛化 (New-Patient / Out-of-Sample)** | 严格按 `patient_id` 进行患者级划分（Train / Val / Test 互不重叠） | 新入院或首次就诊患者的基线风险分层与初始治疗规划 | 基线特征到初始隐状态先验 $p(\mathbf{z}_0 \mid \mathbf{x}_{\text{base}})$ 的泛化能力与跨人群鲁棒性 |

### 5.2 模拟数据实验设计

由于真实临床数据存在未观测混杂且真实动力学参数不可知，必须首先在已知数据生成过程（DGP）的模拟数据集上验证模型的参数恢复能力与不确定性校准度。

* **数据生成过程（DGP）**：
  1. 隐状态由预设真值参数 $(\mathbf{\Theta}^*, \boldsymbol{\mu}^*, \mathbf{B}^*, \mathbf{\Sigma}_z^*)$ 的受控 OU 过程生成；
  2. 观测时间点由非齐次泊松过程生成，其采样强度与隐状态范数 $\|\mathbf{z}(t)\|$ 正相关，以模拟真实临床中的**信息性采样**；
  3. 多指标观测值按低秩加对角协方差 $\mathbf{\Sigma}_\epsilon^*$ 采样，并按预设缺失机制随机掩码；
  4. 目标临床事件与死亡竞争事件由预设强度参数通过 **Ogata Thinning 算法** 联合采样生成。
* **评估指标与消融对照**：
  * **参数恢复精度**：计算估计参数 $(\hat{\mathbf{\Theta}}, \hat{\mathbf{B}}, \hat{\mathbf{\Sigma}}_\epsilon)$ 相对于真值的偏差（Bias）与均方根误差（RMSE）。
  * **轨迹与不确定性校准**：在未来预测窗口评估负对数似然（NLL）、连续分级概率评分（CRPS）以及 90% 预测区间的经验覆盖率（Empirical Coverage）。
  * **消融实验**：在不同采样稀疏度（稀疏 / 中等 / 密集）下，系统对比“离散时间插值基线”、“忽略治疗编码”、“条件独立观测模型”与“完整连续时间联合模型”的性能差异。

### 5.3 死亡竞争风险敏感性分析

为量化模型对死亡信息性删失的鲁棒性，设计以下敏感性分析方案：
1. **三类策略对比**：在同一临床测试集上对比以下三种建模策略对目标事件（$k=1$）预测的影响：
   * **Joint Model（本文方法）**：通过共享隐状态 $\mathbf{h}(t)$ 联合建模目标事件风险 $\lambda_1(t)$ 与死亡竞争风险 $\lambda_2(t)$，并输出 $\text{CIF}_1(t)$。
   * **Naive Censoring**：将死亡事件简单视为非信息性右删失。
   * **IPCW（逆删失概率加权）**：基于边际删失模型对观测样本进行逆概率加权校正。
2. **亚组校准评估**：按基线死亡风险将测试患者划分为低、中、高死亡率亚组，分别报告各亚组的时间依赖 Brier Score（Time-dependent Brier Score）与 CIF 校准曲线，验证联合建模在高死亡风险人群中的偏差消除效果。

---

## 6. 局限性与后续扩展路线

为进一步提升模型在复杂临床长程管理中的表达能力与理论完备性，规划以下四项后续扩展方向：

### 6.1 状态切换 Ornstein-Uhlenbeck 过程（Switching OU）

针对患者在“稳定期”、“急性加重期”与“治疗缓解期”之间发生动力学突变（Regime Switching）的现象，将单一 OU 过程扩展为连续时间马尔可夫切换随机微分方程：

$$\mathrm{d}\mathbf{z}(t) = -\mathbf{\Theta}_{s(t)}\big(\mathbf{z}(t) - \boldsymbol{\mu}_{s(t)} - \mathbf{B}_{s(t)}\mathbf{u}(t)\big)\mathrm{d}t + \mathbf{\Sigma}_{s(t)}^{1/2}\mathrm{d}\mathbf{W}(t)$$

其中离散临床状态 $s(t) \in \{1, \dots, S\}$ 遵循由治疗依赖转移速率矩阵 $\mathbf{Q}(\mathbf{u}(t))$ 驱动的连续时间马尔可夫链（CTMC），从而精准刻画不同病程阶段下截然不同的生理动力学与药物响应。

### 6.2 联合多指标混合密度网络（Multivariate MDN）

针对临床指标普遍存在的多峰分布、重尾及偏态特征，将高斯观测似然升级为多变量混合密度网络（Multivariate MDN）：

$$p\big(\mathbf{y}(t) \mid \mathbf{z}(t)\big) = \sum_{c=1}^{C} \pi_c(\mathbf{z}(t)) \, \mathcal{N}\big(\mathbf{y}(t) \mid \boldsymbol{\mu}_c(\mathbf{z}(t)), \mathbf{\Sigma}_c(\mathbf{z}(t))\big)$$

各混合分量的协方差矩阵 $\mathbf{\Sigma}_c$ 采用 Cholesky 分解或低秩结构参数化，并结合 Copula 函数进一步解耦边缘分布的非高斯性与多指标间的非线性相依结构。

### 6.3 神经网络摊销滤波的理论误差分析

针对使用神经网络编码器 $q_\phi(\mathbf{z}(t) \mid \mathcal{H}_t)$ 近似真实贝叶斯滤波后验 $p(\mathbf{z}(t) \mid \mathcal{H}_t)$ 的做法，建立三层误差分解理论框架：

$$\mathcal{E}_{\text{total}} \le \underbrace{\mathcal{E}_{\text{approx}}(\mathcal{F})}_{\text{变分族近似误差}} + \underbrace{\mathcal{E}_{\text{amort}}(\phi)}_{\text{摊销间隙 (Amortization Gap)}} + \underbrace{\mathcal{E}_{\text{disc}}(\Delta t)}_{\text{ODE/SDE 数值离散误差}}$$

通过分析采样间隔、网络容量与数值步长对三项误差收敛速率的影响，为临床实时推理场景下的计算预算分配提供理论依据。

### 6.4 更丰富的长程依赖结构

针对超长随访周期（如数年慢病随访或数千条高频 ICU 监护记录）下标准连续时间注意力 $O(L^2)$ 复杂度与梯度衰减瓶颈，后续将探索：
* **多尺度连续时间注意力（Multi-scale CT-Attention）**：显式分离高频生命体征波动与低频慢病演变趋势。
* **连续时间状态空间模型（Continuous-time SSM / S4 / Mamba 变体）**：以近线性复杂度 $O(L \log L)$ 或 $O(L)$ 高效捕获超长程临床历史依赖。

---

## 7. 总结

本报告围绕临床纵向多模态数据的连续时间联合建模，从底层三表数据规范出发，系统构建了包含统一治疗路径编码、受控 OU 隐状态动力学、低秩加对角条件相关观测模型及 ContiFormer 竞争风险点过程的完整技术方案。在理论上严格完善了 Jensen 不等式的成立条件并分析了模型参数的可辨识性；在实验上确立了模拟数据参数恢复、死亡竞争风险敏感性分析及已有/新患者双轨评估协议，为后续的临床验证与系统部署奠定了坚实基础。