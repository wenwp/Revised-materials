# 录用后手稿与支撑材料主编级交叉校核报告

- **校核对象**：
  - 正文：`Manuscript File-revised-new.docx`（配套 PDF 共 27 页）
  - 支撑材料：`Supplementary material-revised-new.docx`（配套 PDF 共 15 页）
- **校核维度**：正文与支撑材料交叉一致性、公式与符号严谨性、图表内容与图注核查、数据与算术验算、参考文献完整性与格式、排版与期刊（*Journal of Building Engineering*, Elsevier）出版规范。
- **严重程度分级**：
  - **🔴 P0（必须修正 — 实质性错误/公式错误/数据矛盾/图表硬伤）**：直接影响论文科学正确性或出版质量，提交终稿前务必全部修复。
  - **🟠 P1（重要修正 — 交叉引用错误/正文与支撑材料不一致/重复段落）**：导致读者困惑或前后矛盾，强烈建议逐条修正。
  - **🟡 P2（参考文献专项核查 — 作者名倒置/缺项/格式不统一）**：影响文献检索与排版质量，需在 EndNote/参考文献库中统一修正。
  - **🟢 P3（语言、排版、缩写与期刊规范完善）**：提升终稿专业度与一次性通过出版社校样（Proof）的概率。

---

## 一、🔴 P0 必须修正（公式、图表、数据与正文核心硬伤）

### 1.1 公式错误（正文 & 支撑材料）

| 编号 | 位置 | 问题描述 | 修改建议 |
| :--- | :--- | :--- | :--- |
| **P0-1** | **正文** FIGURE 5（Page 8）及 FIGURE 19（Page 18）图内公式 | 两张流程图中的刚度公式存在**两处完全相同的复制错误**：<br>1. $EI_0 = \rho H^4 / [T_1^2 \gamma_1^2 (\gamma_1^2 + \alpha_0^2)]$ **遗漏了分子中的 $4\pi^2$**（对照正文 Eq. (2) 和 SM Eq. (S1) 应为 $4\pi^2 \rho H^4 / [\cdots]$）；<br>2. **$GA_0 = GA_0 = \alpha_0^2 / H^2 EI_0$** 出现了重复的 `GA_0 =`。 | 重新编辑 FIGURE 5 与 FIGURE 19 矢量图，更正为 $EI_0 = 4\pi^2 \rho H^4 / [T_1^2 \gamma_1^2 (\gamma_1^2 + \alpha_0^2)]$ 与 $GA_0 = (\alpha_0^2 / H^2) EI_0$。 |
| **P0-2** | **正文** Eq. (9)（Page 14, Line 471） | 系数分母中协方差矩阵写为 $|\Sigma_0|^{1/2}$（下标为数字 `0`），而指数部分及 Eq. (11) 中均定义为 $\Sigma_{\boldsymbol{\theta}}$（下标为 $\boldsymbol{\theta}$）。 | 将 Eq. (9) 分母中的 $|\Sigma_0|^{1/2}$ 统一更正为 $|\Sigma_{\boldsymbol{\theta}}|^{1/2}$。 |
| **P0-3** | **支撑材料** Eq. (S4)（Page 4, Line 86） | 第二行 $\sinh(\sqrt{\gamma_1^2 + \alpha_0^2})$ 中下标误写为 `1`，而同式其余项及条件 $i = 1, 2, \dots$ 均为 `i`。 | 将 $\sinh(\sqrt{\gamma_1^2 + \alpha_0^2})$ 更正为 $\sinh(\sqrt{\gamma_i^2 + \alpha_0^2})$。 |
| **P0-4** | **支撑材料** Eq. (S8)（Page 4, Line 105） | 刚度项乘以的列向量误写为加速度向量 $\{\{\ddot{y}\}, \{\ddot{\boldsymbol{\theta}}\}\}^T$（带双点），应为位移/转角向量 $\{\{y\}, \{\boldsymbol{\theta}\}\}^T$。 | 去掉 Eq. (S8) 第二项中 $y$ 和 $\boldsymbol{\theta}$ 上方的双点，改为 $\{\{y\}, \{\boldsymbol{\theta}\}\}^T$。 |
| **P0-5** | **支撑材料** Eq. (S10)–(S12)（Page 5, Lines 108–110） | 1. **符号突变且未定义**：Eq. (S6) 及 Line 101 中已定义线弯刚度 $a = EI_i/h_i$、线剪刚度 $b = GA_i/h_i$，但 Eq. (S10)–(S12) 中突然改为 $i$ 和 $j$（如 $24i+2jh^2$、$8i$），不仅未定义，且 $i$ 与楼层索引冲突；<br>2. **矩阵对称性错误**：Eq. (S11) 写作 $[K_{v\theta}] = [K_{\theta v}]$，但对于弯剪耦合体系，通常为 $[K_{\theta v}] = [K_{v\theta}]^T$（非对称分块，需核对子块上下三角正负号）；<br>3. Eq. (S12) 矩阵中缺少 `0` 和省略号 `...`，内部留白过大。 | 统一使用 Eq. (S6) 定义的刚度符号（如 $a, b$ 或明确定义常刚度情形下的符号），将 Eq. (S11) 核实并修正为 $[K_{\theta v}] = [K_{v\theta}]^T$，补全 Eq. (S12) 的零元素与省略号。 |
| **P0-6** | **支撑材料** Eq. (S19)（Page 10, Line 202） | 内层求和号误写为 $\sum_{i=1}^n$，导致对数据点 $i$ 进行了双重求和，实际应为对后验抽样样本 $s = 1, \dots, S$ 求和：$\widehat{\mathrm{lpd}} = \sum_{i=1}^n \log\left(\frac{1}{S}\sum_{s=1}^S p(y_i \mid \boldsymbol{\theta}^s)\right)$。 | 将 Eq. (S19) 内层求和号 $\sum_{i=1}^n$ 更正为 $\sum_{s=1}^S$；同时统一 Eq. (S16)–(S19) 中 $y_i$ 与 $\tilde{y}_i$ 的记号（Vehtari et al. 2017 中 WAIC/LOO 对观测点 $y_i$ 计算对数预测密度）。 |

---

### 1.2 图表硬伤与数据矛盾（正文 & 支撑材料）

| 编号 | 位置 | 问题描述 | 修改建议 |
| :--- | :--- | :--- | :--- |
| **P0-7** | **正文** FIGURE 20(b)（Page 19）& **支撑材料** FIGURE S8(b)（Page 10） | **严重的复制粘贴错误**：2 层监测结构（ID 31113）的**位移图** FIGURE 20(b)（及 FIGURE S8(b)）中标注的 $R^2$ 值（Floor 2: `-0.23 / 0.99`，Floor 1: `-0.93 / 0.99`）与**加速度图** FIGURE 20(a) 完全一字不差。但观察位移图中的蓝线（Before updating），其幅值约为真实值的 5 倍，$R^2$ 绝不可能是 `-0.23` 和 `-0.93`（对比 FIGURE 21(b) 为 `-14.83 / -22.27`，FIGURE 23(b) 为 `-29.42 / -45.26`）。 | 重新核对并修正 FIGURE 20(b) 和 FIGURE S8(b) 中位移响应的 $R^2_{\text{Before updating}}$ 与 $R^2_{\text{After updating}}$ 数值。 |
| **P0-8** | **正文** FIGURE 11(b)（Page 14）& **支撑材料** FIGURE S7(b)（Page 9） | **坐标轴数量级缺失（相差 1000 倍）**：Eq. (7) 和 Eq. (10) 中参数 $b$ 的先验均值为 $0.00053 = 0.53 \times 10^{-3}$，但 FIGURE 11(b) 和 FIGURE S7(b) 的横轴 $b$ 刻度显示为 `-2` 到 `3`（先验中心约 `0.5`，后验中心约 `2.5`），**遗漏了 $\times 10^{-3}$ 数量级标注**。按图面数值代入将导致 $T_1 \approx 1000\text{ s}$。 | 在 FIGURE 11(b) 与 FIGURE S7(b) 的横轴标签注明 `$b$ ($\times 10^{-3}$)` 或将横轴刻度还原为真实数量级。 |
| **P0-9** | **正文** Section 7 Conclusions 第 3 条（Page 22, Line 727） | 结论明确宣称 *"The reconstructed three-dimensional displacement field also agreed closely with the actual results."*，但在 **Section 5（Case study）正文和支撑材料中，均没有任何三维位移场重建结果的展示、对比图或量化分析**（仅在 FIGURE 1 Step 4 中有缩略示意图，FIGURE 16 仅为建筑群几何布置图）。 | 删除结论中关于“三维位移场与实际结果吻合”的过度表述（或将其改为对 Step 4 可视化潜力的说明），或者在 Section 5 / 支撑材料中补充对应的三维位移场对比结果。 |
| **P0-10** | **支撑材料** Section S2.5.1（Page 6, Line 142）vs Table S4（Page 7） | 正文称 *"with errors of no more than 3%"*，但 **Table S4** 中更新后 $T_2$ 的相对误差为 **3.37%**（> 3%），直接矛盾。此外，正文写 *"natural frequencies"*（频率），而 Table S4 列出的是**周期**（$T_1, T_2, T_3$）。 | 将正文更正为 *"natural periods"*，并将 *"no more than 3%"* 改为 *"within 3.5%"*（或 *"within 4%"*）。 |
| **P0-11** | **支撑材料** Section S2.5.1（Page 7, Line 154）vs FIGURE S5(a) | 正文称 *"the $R^2$ values for acceleration responses at all floors exceed 0.94"*，但 **FIGURE S5(a) Floor 1** 的实测标注为 **$R^2_{\text{P-R}} = 0.90$**（未超过 0.94）。此外，Line 151 称传统 PSO 方法 *"with an average $R^2$ below 0.80"*，经核对仅加速度均值（0.778）低于 0.80，位移均值（0.868）高于 0.80。 | 将 *"exceed 0.94"* 修正为 *"reach or exceed 0.90"*（或写明平均 $R^2$ 为 0.96）；明确 *"below 0.80"* 针对加速度响应。 |
| **P0-12** | **正文** FIGURE 5（Page 8）图内文字 | 右下角 `"Responses & periods"` 框内写为 **`T_{1a}, T_{1a}`**（两个都是 `T_{1a}`），且顶部标题 `"Mechanical model"` 断行成 `"Mechanic"` / `"al model"`（无连字符）。 | 将 `T_{1a}, T_{1a}` 更正为 `T_{1a}, T_{2a}`（或与 Eq. (1) 一致的 $T_1^{\text{eig}}, T_2^{\text{eig}}$），调整文本框宽度避免单词断裂。 |
| **P0-13** | **正文** FIGURE 1（Page 4）、FIGURE 3（Page 6）、FIGURE 4（Page 7）、FIGURE 19（Page 18）图内拼写与下标错误 | 1. **FIGURE 1**：出现两处 `"Predictied responses"`（应为 `Predicted`）、两处 `"paramaters"`（应为 `parameters`）、一处 `"Step1:"` 缺空格；<br>2. **FIGURE 3**：出现两处 `"Reponses & modals"`（应为 `Responses`）；<br>3. **FIGURE 4**：`"Samples 2"` 框内写为 `X_{12}, X_2~X_{n2}`（缺下标 2，应为 `X_{22}`）；`"Samples m"` 框内写为 `X_{13}, X_{23}~X_{n3}`（应为 `X_{1m}, X_{2m}~X_{nm}`）；<br>4. **FIGURE 19**：Step 1 写为 `"Difficult-obtain structural parameters"`（漏 `to-`）。 | 逐一修改上述四张示意图的源图并重新插入。 |
| **P0-14** | **支撑材料** FIGURE S5、FIGURE S10(b)、FIGURE S13(a)、FIGURE S14 图内硬伤 | 1. **FIGURE S5(a) & (b)** 图例：`"Coventional method (PSO)"`（漏字母 `n`，应为 `Conventional`）；<br>2. **FIGURE S10(b) Floor 6**：`"R^2_{After updaing} = 0.98"`（漏字母 `t`，应为 `updating`），且 **FIGURE S10(a)** Floor 7 的 `-0.5` 与 Floor 6 的 `0.5` 纵轴刻度文字重叠；<br>3. **FIGURE S13(a) Floor 2**：纵轴下限标注为 **`0.5`**（遗漏负号，应为 `-0.5`），且 Floor 3 的 $R^2_{\text{C-R}}=-0.01$ 与曲线重叠；<br>4. **FIGURE S14**：`RE_MIDR` 子图纵轴上限设为 `50`，导致 Proposed method 红色柱体（约 `54`，见正文 FIGURE 26）**顶部被截断**。 | 修复四张图的文字拼写、坐标轴负号与纵轴范围（将 FIGURE S14 中 `RE_MIDR` 纵轴上限改为与正文 FIGURE 26 一致的 `60`）。 |
| **P0-15** | **正文** FIGURE 27 & FIGURE 28（Page 21）图例缺失 | 两张箱线图图例中均有 **`Mean`** 项，但左侧**没有任何对应图例符号**（空白），且图中未清晰标出均值点。 | 在箱线图中补充均值标记（如空心方块/菱形）并在图例中显示对应符号，或直接从图例中删除 `Mean` 一行。 |
| **P0-16** | **正文** & **支撑材料** 残留修订着色与高亮 | **正文**中仍有 **54 个段落为蓝色字体**（修订标记未清除）、**1 处红色文字**（FIGURE 18 题注中含红字）、**3 处黄色高亮**（P41 / P86 / P145）；**支撑材料**中仍有 **2 处蓝色字体**（Section S3.1 标题及 Line 203–204）。 | 终稿定稿前，将全文及表格中所有字体颜色统一恢复为自动/黑色，并清除全部黄色高亮。 |

---

## 二、🟠 P1 重要修正（交叉引用错误、正文与支撑材料不一致、重复段落）

### 2.1 方程、章节、图表交叉引用错误

| 编号 | 位置 | 原文内容 | 问题与修改建议 |
| :--- | :--- | :--- | :--- |
| **P1-1** | **正文** Section 1 末尾（Page 3, `[P17]`） | *"Section 5 validates the proposed approach through a case study of a building cluster, and Section 7 concludes the paper."* | **遗漏了 Section 6**（`6. Scope of application and future extensions`）。应补充 *"Section 6 discusses the scope of application and future extensions, and Section 7 concludes the paper."* |
| **P1-2** | **正文** Section 4.2（Page 14, Line 479） | *"Because the Markov Chain Monte Carlo (MCMC) sampling method [64, 65] yields accurate posterior estimates, it is employed to solve **Eq. (9)**."* | **方程引用错误**：Eq. (9) 是先验分布 $p(\boldsymbol{\theta}\mid\mathcal{M})$，MCMC 求解的是贝叶斯后验分布 **Eq. (5)**（结合先验 Eq. (9) 与似然 Eq. (12)）。 |
| **P1-3** | **正文** Section 4.2（Page 12, Lines 451–454） | 连续两句重复同一含义，且交叉引用不准确：*"Note that the variations of the period ratio and damping ratio are not propagated to the responses, so the response credible intervals reflect only the uncertainty in $T_1$ (**see Section 6**). Furthermore, the period ratio and damping ratio of the unmonitored buildings are fixed at the mean values of the monitored buildings, so their variability is not propagated to the response credible intervals."* | 1. **删除重复句**，合并为一句；<br>2. **Section 6 并未讨论响应置信区间（credible intervals）**（该说明实际在 **Section 5.2**），应将 `(see Section 6)` 改为 `(see Section 5.2)` 或删除。 |
| **P1-4** | **正文** Section 3.2.4（Page 8, Line 313）vs Table 1 | 正文称 *"the swarm size, number of independent starts, parameter bounds, maximum number of iterations, **and computational platform** are reported in Table 1."* | **Table 1 中没有“计算平台（computational platform）”一栏**（硬件配置仅在 Section 3.3.3 中提及）。建议在 Table 1 中增加一栏 `Computational platform`，或从该句中删去 `and computational platform`。 |
| **P1-5** | **正文** Section 5.1（Page 17, Line 574） | *"S3 moves the reference to the corner building 33221 and adopts the Harichandran-Vanmarcke model [73]. **FIGURE 18** represents the unfavourable case of a recording station at the edge of the cluster..."* | FIGURE 18 展示了全部四个工况（S0–S3），此处主语应为 **`S3`**（或 *"This scenario"*），并在合适位置引用 `(FIGURE 18)`。 |
| **P1-6** | **正文** Section 5.2.1（Page 19, Line 615） | *"The results **for all floors** are presented in FIGURE 20 to FIGURE 22, and the complete responses for all floors are shown in FIGURE S8 to FIGURE S10..."* | FIGURE 21（5 层）仅展示 Floor 1/5，FIGURE 22（8 层）仅展示 Floor 4/8，并非“所有楼层”。应与 Line 621 统一改为 *"The results **at selected floors** are presented in FIGURE 20 to FIGURE 22..."*。 |
| **P1-7** | **正文** FIGURE 26 Note 2（Page 21）vs **支撑材料** FIGURE S14 | 正文 Note 2 列出支撑材料 FIGURE S14 包含的指标：`(MSEa(t), RMSEa(t), MAEa(t), MSEd(t), RMSEd(t))` 和 `REIa`。 | **遗漏了 `MAE_d(t)`**（FIGURE S14 中实际包含 `MAE_d(t)`）。应在括号内补全 `MAEd(t)`。 |
| **P1-8** | **支撑材料** Section S2.3（Page 3, Line 71） | *"...flexural stiffness and $EI_0$ shear stiffness $GA_0$ ... as shown in **Eq. (S1)~(S4)**."* | 1. 语序错误：应为 `flexural stiffness EI_0 and shear stiffness GA_0`；<br>2. 仅 **Eq. (S1)–(S2)** 是刚度公式，Eq. (S3)–(S4) 是周期比/特征值方程，应改为 **Eq. (S1)–(S2)**。 |
| **P1-9** | **支撑材料** Section S2.3（Page 4, Line 106） | *"where matrices $M, K_{vv}, K_{v\theta}, K_{\theta v},$ and $K_{\theta\theta}$ are presented in **Eq. (S9)~(S10)**."* | **方程引用漏项**：紧随其后的是 4 个公式 Eq. (S9)–(S12)，应更正为 **Eq. (S9)–(S12)**。 |
| **P1-10** | **支撑材料** Section S3.2（Page 10, Line 204） | *"$p_{\text{WAIC}}$ is the estimated effective number of parameters and is computed by **Eq. (S19)**..."* | **方程引用错误**：$p_{\text{WAIC}}$ 是 **Eq. (S18)**，而 Eq. (S19) 是 $\mathrm{lpd}$ 的蒙特卡洛近似公式（且 Line 201 未引用 Eq. (S19)）。应更正为 **Eq. (S18)**，并在 Line 201 补上对 Eq. (S19) 的引用。 |

---

### 2.2 正文与支撑材料数据、图注、线型及重复内容核查

| 编号 | 位置 | 问题描述 | 修改建议 |
| :--- | :--- | :--- | :--- |
| **P1-11** | **正文** Section 3.3.3（Page 10, Lines 371–373 & 376–378） | **整段完全重复**：Table 3 上方 *"The five-story RC frame used in the previous validation was updated using the RSN8089 ground motion, and each procedure was repeated 10 times with different random seeds. All tests were conducted on the same computational platform (CPU: AMD Ryzen Threadripper PRO 3975WX with 32 cores, no GPU)."* 在 Table 3 下方被原封不动复制了一遍。 | 删除 Table 3 下方的重复段落（Lines 376–378）。 |
| **P1-12** | **正文** Section 3.3.3（Line 387）vs **支撑材料** Table S4 / S5 / S7（同一 5 层框架 + RSN8089） | 同一 5 层 RC 框架（ID 32113）在 RSN8089 地震动下：<br>1. 支撑材料 **Table S4** 更新周期为 `0.4975 / 0.1565 / 0.0804 s`（误差 `1.90% / 3.37% / 2.07%`），而 **Table S7 (GM3=RSN8089)** 为 `0.4873 / 0.1520 / 0.0769 s`（误差 `0.18% / 0.41% / 6.37%`）；<br>2. 正文 Section 3.3.3 报告 PC-MS-PSO 的 $\overline{\mathrm{RE}_{I_a}}$ 为 **11.02%**（10 次独立重复均值），而支撑材料 Table S5 报告为 **12.36%**（单次代表性结果）。 | 建议在 Table S7 或 Section 3.3.3 处加一句说明：由于 PSO 具有随机性，Table S4/S5 为单次代表性更新结果，而 Table S7 / Section 3.3.3 为独立随机运行结果（或 10 次重复均值），避免审稿人/读者误认为数据矛盾。 |
| **P1-13** | **支撑材料** Table S7（Page 8）相对误差算术精度核验 | 按 Table S7 给出的 4 位小数周期（Actual: `0.4882, 0.1514, 0.0821`）复算相对误差，部分行存在 `0.03%–0.06%` 舍入差异：<br>- GM1 $T_2$: 报告 `0.29%` vs 复算 `0.26%`；<br>- GM2 $T_2 / T_3$: 报告 `2.01% / 0.18%` vs 复算 `1.98% / 0.12%`；<br>- GM3 $T_3$: 报告 `6.37%` vs 复算 `6.33%`；<br>- GM4 $T_2$: 报告 `0.03%` vs 复算 `0.07%`。 | 若相对误差系由未舍入的原始浮点数计算所得，属正常现象，但建议在表注注明 *"Relative errors were calculated using unrounded period values"*，或按表中四位有效数字统一重算。 |
| **P1-14** | **正文** FIGURE 7 题注 & 正文（Page 9, Lines 354–355） | 1. 题注称重构响应为 **`red dashed line`**，但图例中实际为**红色点划线（`red dash-dot line`）**；<br>2. 正文先写 `PC-MS-PSO`、后写 `PSO`，紧接着写 *"identified by subscripts 'C-R' and 'P-R', respectively"*，**顺序颠倒**（应为 `'P-R'` and `'C-R'`；支撑材料 Line 149 同理需核对顺序）。 | 统一线型描述为 `red dash-dot line`；更正下标对应顺序为 `"P-R" (Proposed–Reference) and "C-R" (Conventional–Reference)`。 |
| **P1-15** | **正文** Section 5.2.1（Page 19, Lines 623–624）vs FIGURE 23–25 | 正文称 *"the **blue dash-dotted line** represents the response estimated by the conventional simplified model; the **red dashed line** indicates the posterior mean response..."*，但 FIGURE 23–25 实际图例中 Conventional method 为**蓝色虚线/点线**，Proposed method (mean) 为**红色点划线（dash-dot）**。 | 修正正文线型描述，使其与 FIGURE 23–25 图例严格一致。 |
| **P1-16** | **正文** Table 6 vs FIGURE 17（Page 17） | Table 6 中工况 S0 的 Reference point 为 `——`，FIGURE 17 题注也写 `(31113 for S1 and S2; 33221 for S3)`，但 **FIGURE 17 图内标注写的是 `31113 (S0, S1, S2)`**。 | 将 FIGURE 17 图内标注修改为 `31113 (S1, S2)`，与 Table 6 及图注保持一致。 |
| **P1-17** | **正文** FIGURE 12 题注（Page 14） | 题注写 *"FIGURE 12. **Posterior** predictive distribution of $T_1$..."*，但子图 (a) 展示的是 **Prior** predictive distribution；此外图例写 `"Observed T_1"`，但该 39 栋建筑为未监测建筑，题注称为 `"ground-truth FE periods"`。 | 题注改为 *"Prior and posterior predictive distributions of $T_1$..."*；图例中 `"Observed T_1"` 建议统一为 `"Ground-truth T_1"`（FIGURE 15(a) 与 FIGURE S7(c) 同理）。 |
| **P1-18** | **正文** Section 4.3.1 / FIGURE 13(b)（Page 15）vs Section 7 Conclusions（Page 22, Line 722） | Conclusions 称 *"When the number of monitored structures reached 15, the 99.5% credible-interval width converged to **below 0.3**"*，但 FIGURE 13(b) 中样本数为 15 时数值恰好为 **`0.30`**（样本数为 20 时才降至 `0.24`），且缺少单位 `s`。 | 将 Conclusions 中 *"below 0.3"* 更正为 *"approximately 0.30 s"*（或 *"to 0.30 s and below"*）。 |
| **P1-19** | **正文** Section 4.3.2（Page 15, Lines 508–529） | Eq. (13)–(15) 处未标明哪一个是 `Model 1`、`Model 2`、`Model 3`，下文 Line 525 直接出现 `Model 2`、`Model 3`、`Model 1`。 | 在 Eq. (13)–(15) 正文引出句中明确对应关系：`Model 1 (Eq. (13))`、`Model 2 (Eq. (14))`、`Model 3 (Eq. (15))`。 |
| **P1-20** | **正文** FIGURE 8（Page 10）左图雷达图刻度不统一 | 左侧雷达图中，上/右轴（$\overline{R^2_{a(t)}}, \overline{r_{a(t)}}$）采用小数刻度 `0.6–1.0`，而下/左轴（$\overline{R^2_{d(t)}}, \overline{r_{d(t)}}$）采用百分比刻度 `60%–100%`。另外 Table 3 与图中标签 `PSO-particle*10` 在正文中未作解释。 | 将左侧雷达图四条轴全部统一为小数刻度 `0.6–1.0`；在正文首次提及 300 粒子常规 PSO 时加注 `(denoted as PSO-particle*10)`。 |
| **P1-21** | **正文** Section 4.2（Page 13, Line 467）统计学表述严谨性 | *"$\sigma_{T_1}$ is treated as an unknown parameter and inferred jointly with a and b, with a **Gaussian prior distribution** with a scale of 1."* 标准差 $\sigma_{T_1} > 0$ 不能取无界正态先验（通常为 **Half-Normal** 先验）。 | 核实代码（PyMC/Stan 等）中的实际先验分布，若为半正态分布，请将 `Gaussian prior` 更正为 **`Half-Normal prior`**。 |
| **P1-22** | **正文** 符号冲突（同一符号多重含义） | 1. **$\gamma$**：Eq. (2) 中 $\gamma_1$ 为特征值参数，Eq. (15)/(18) 中 $\gamma$ 又作为层数周期系数；<br>2. **$\rho$**：Eq. (2) / Algorithm 1 中 $\rho$ 为单位长度质量，Table 6 中 $\rho$ 又作为 Pearson 相关系数（而全文其余部分如 Section 3.3.1、Table 2、FIGURE 10、FIGURE 26 均用 **$r$** 表示 Pearson 相关系数）；<br>3. **$\lambda$**：Eq. (1) 中 $\lambda_1, \lambda_{T,1}, \lambda_{T,2}$ 为权重系数，Algorithm 1 Step 1 中 $\lambda = T_1/T_2$ 又作为周期比；<br>4. **$\mu$**：刚度修正系数 $\mu$ 与均值向量 $\boldsymbol{\mu}_{\boldsymbol{\theta}}$ 共用字母。 | 强烈建议将 Table 6 中的 Pearson 相关系数 $\rho$ 统一改为 **$r$**（或 $r_{\text{GM}}$），将 Eq. (15)/(18) 中的 $\gamma$ 改用其他符号（如 $c_N$），避免核心物理量符号冲突。 |

---

## 三、🟡 P2 参考文献专项校核（正文 78 篇 & 支撑材料 22 篇）

> 好消息：经脚本逐条核验，正文 78 篇与支撑材料 22 篇参考文献**均 100% 被正文引用、无漏引、无超范围引用，且首次出现顺序完全递增**。
> 但参考文献列表的**元数据质量与排版格式存在大量 EndNote 导入错误**，必须集中清理：

### 3.1 作者姓名严重错误（名-姓倒置 / 损坏的机构名）

| 位置 | 现有写法 | 问题诊断与正确写法 |
| :--- | :--- | :--- |
| **正文 [9]** | `Jiazeng S, Changhao Z, Cheng Ning L.` | **名-姓倒置**！应为 `Shan J, Zhang C, ...`（请核对第三作者姓名，通常为 `Li C` 或 `Liu C`）。 |
| **正文 [59]** & **SM [1]** | `Rune B, Lingmi Z, Palle A.` | **名-姓倒置**！经典 FDD 论文作者应为 **`Brincker R, Zhang L, Andersen P.`**，且标题缺末词 `decomposition`（应为 *Modal identification of output-only systems using frequency domain decomposition*）。 |
| **正文 [55]** | `Yecheng Z, Huimin Z, Ying L.` | **名-姓倒置**！应为 **`Zhang Y, Zhao H, Long Y.`**（且缺少期刊/预印本来源信息）。 |
| **SM [2]** | `S.A, S.H, Hajirezayi S, Bahai H.` | **作者名损坏**！前两位作者仅剩缩写 `S.A, S.H`，请补全真实姓氏与首字母。 |
| **SM [8]** | `Wei T, Shun W, Qi X, Yong X.` | **名-姓倒置**！应为 **`Tian W, Weng S, Xia Q, Xia Y.`**。 |
| **SM [9]** | `Michael L, Matthias W.` | **名-姓倒置**！应为 **`Link M, Weiland M.`**。 |
| **正文 [28]** & **SM [16]** | `Code P.` | EndNote 导入 Eurocode 8 时的典型解析错误（把 `Price/Part/Code` 当作者）。应改为 **`CEN (European Committee for Standardization).`**（且末位 `2005;10` 意义不明，应删去 `;10`）。 |
| **SM [15]** | `318 ACIC.` | 机构名损坏！应为 **`ACI Committee 318.`**。 |
| **正文 [54]** | `contributors O.` | 应为 **`OpenStreetMap contributors.`**（且 `Apri.,25, 2025` 拼写错误，应为 `April 25, 2025`）。 |
| **正文 [56]** | `Research G.` | 应为 **`Google Research.`**（同样 `Apri.,25, 2025` 应改为 `April 25, 2025`）。 |
| **正文 [68]** | `KIUREGHIAN AD.` | 全大写且姓氏拆分错误（`Der Kiureghian A.`，对照正文 [71] 正确写法 `Der Kiureghian A`）；且标题全大写 `A COHERENCY MODEL...`。 |

### 3.2 信息缺失、拼写错误与格式不统一

1. **缺失期刊名、卷期、页码/文章号**：
   - **正文 [6]**（Blasi et al.）：`approaches2025.` — **缺少期刊名、卷期、页码**，且 `approaches` 与 `2025` 之间无空格！
   - **正文 [8]** & **SM [13]**（He et al., 2023）：缺少卷号与页码（*Earthquake Engineering & Structural Dynamics*）。
   - **正文 [39]**（Li et al., 2025）：缺少卷号与页码/文章号。
   - **正文 [55]**（CMAB, 2024）：缺少期刊名/数据集发布平台与 DOI。
   - **SM [19]**（Zhang C, Wen, W. & Zhai, C., 2024）：作者格式混用 `&` 与多余逗号，且缺少卷号与文章号（*Engineering Structures*）。
   - **正文 [74]**（Lin et al.）：`Greece2019.` 缺少空格与标点；**正文 [75]**（Lu X.）：`Press 2021.` 缺少分号。
2. **明显拼写与冗余错误**：
   - **正文 [2]**：`www. fema. gov`（含多余空格）及句号后双空格；
   - **正文 [4]、[5]**：`Second Edition ed.`、`Third Edition ed.`（重复 `ed.`）；
   - **正文 [31]、[34]**：作者列表中出现 `, and `（其余文献均不用 `and`），且 **[31]** 标题全大写；
   - **正文 [69]**：`Crc Press` 应为 `CRC Press`；
   - **SM [7]**（Chen X., 2016）：标题连写及拼写错误 `BuildingSeismic`、`SceneVisualiztion`（应为 `Building Seismic`、`Scene Visualization`）；
   - **正文 [61]** & **SM [20]**：期刊名 `Smart Materials Structures` 漏了 `and`（对照 [59] 为 `Smart Materials and Structures`）。
3. **DOI 格式与空格全局不统一（涉及 40+ 条文献）**：
   - 几乎所有带 DOI 的文献在页码/文章号后的句号与 DOI 之间**缺少空格**（如 `110100.https://doi.org/...`、`2433-68.10.1007/...`、`203-11.doi:10.1061/...`）；
   - 存在 4 种混用格式：`https://doi.org/10.xxx`、`doi:10.xxx`、裸 `10.xxx`、无 DOI。建议在 EndNote 输出样式中**统一为 `https://doi.org/10.xxxx` 且前面加一个空格**，并补全缺失 DOI 的文献。

---

## 四、🟢 P3 语言、排版、缩写与期刊规范完善

### 4.1 缺失 Elsevier (*Journal of Building Engineering*) 必备声明板块
- 经核查，正文末尾仅有 `Data availability` 和 `Acknowledgements`，**缺少 Elsevier 录用终稿标准要求的**：
  1. **`CRediT authorship contribution statement`**（作者贡献声明）
  2. **`Declaration of competing interest`**（利益冲突声明）
- 请确认是否已单独在投稿系统提交，或按期刊要求补充至正文末尾（参考文献之前）。

### 4.2 首次出现未定义或前后不一致的缩写与术语
| 位置 | 问题 | 修改建议 |
| :--- | :--- | :--- |
| **正文 Abstract**（Page 1） | `PFA`、`MIDR`、`RC` 在摘要中首次出现均未给出英文全称。 | 按 Elsevier 规范，在摘要首次出现时补全全称（`peak floor acceleration (PFA)`, `maximum interstory drift ratio (MIDR)`, `reinforced concrete (RC)`）。 |
| **正文** `THA`（P24）、`MDOF`（P35）、`GIS`（P50）、`HV`（Table 6）、`HAZUS`（P145） | 均在正文首次出现时未定义全称（`MDOF` 在正文与支撑材料均未定义；`HV` 在 Table 6 中使用但正文未给缩写；`HAZUS` 缺少参考文献引用）。 | 首次出现时补全：`time-history analysis (THA)`、`multi-degree-of-freedom (MDOF)`、`Geographic Information Systems (GIS)`、`Harichandran-Vanmarcke (HV)`，并为 HAZUS 阈值补充对应参考文献。 |
| **正文** Section 3.3.1（Page 9, Line 334） | `maximum interstory displacement ratio (REMIDR)` | 与全文 `maximum interstory drift ratio (MIDR)` 不一致，应将 `displacement` 改为 `drift`。 |
| **正文** Section 3.2.2（Page 6, Line 252） | `The relationship among the parameters T, \alpha_0 and \gamma_1` | 遗漏下标与比值，对照 FIGURE 2 题注应为 $T_1/T_2, \alpha_0,$ and $\gamma_1$。 |
| **正文** Section 4.3.2（Page 15, Line 520） | `15 structures were designed as monitored structures` | 词义误用，`designed` 应改为 **`designated`**（或 `selected`）。 |
| **正文** Section 5.2.2（Page 21, Lines 661 & 671） | `FIGURE 27 and FIGURE 28 presents`；`As shown in FIGURE 27 the proposed` | 主谓一致错误（改为 `present`）；`FIGURE 27` 后缺逗号。 |
| **正文** Section 6（Page 22, Line 699） | `reported results.Relaxing these conditions` | 句号后缺空格。 |
| **正文** Acknowledgements（Page 23） | `(No. 52578573 )` | 右括号前多一个空格。 |
| **支撑材料** Page 2–6 多处笔误 | - Page 2, Line 47: `structures[12] However`（缺句号）；<br>- Page 3, Line 58: `GB500011-2010`（多一个 `0`，应为 `GB 50011-2010`）；<br>- Page 3, Line 61: `"strong-beam, weak-column "`（引号前多余空格）；<br>- Page 6, Line 123: `y_{m,i} and \hat{y}_{m,i} and represent`（多一个 `and`）；<br>- Page 6, Line 125: `I_a and \hat{I}_a indicates`（改为复数 `indicate`）；<br>- Cover Page: `Supplementary Materials`（复数）vs 正文 `Supplementary Material`（单数）；`FIGUREs. S1 to S14`（改为 `Figures S1–S14`）。 | 逐一修正。 |

### 4.3 全文格式与英美拼写统一
1. **英式/美式拼写混用**：全文主体偏美式（`utilize` 5次、`optimize` 13次、`minimize` 3次、`modeling`），但夹杂英式拼写（`utilised` 2次、`optimised/optimisation` 3+1次、`minimise` 1次、`analyse` 1次、`modelled/modelling` 2次、`centre` 2次、`realisation` 1次、`unfavourable` 1次）。建议全篇（含 SM）统一为**美式英语**。
2. **术语变体统一**：
   - `interstory`（正文 6 次、SM 2 次）vs `inter-story`（SM 9 次）；
   - `flexure-shear coupling` / `flexure-shear coupled` / `flexural-shear coupled` / `bending-shear coupling` 四种写法混用；
   - `Elpd_WAIC` / `Elpd_PSIS-LOO`（正文）vs `ELPD_WAIC` / `ELPD_PSIS-LOO`（SM）；
   - `first period` / `fundamental period` / `first-order period` 建议统一（`first-order period` 属中式直译，建议改为 `fundamental period`）。
3. **标点与排版细节**：
   - **断行/孤行问题**：正文 Page 9 Lines 358–359 句子中间出现意外换行（`...are shown in` / `Table 2...`）；Page 17 Line 571 `Four scenarios were considered (Table 6 and` 意外居中对齐；Page 20–21 FIGURE 26 的 `Note` 跨页分离；SM Page 6–7 Table S4 标题与表格跨页分离且表头 `Per` / `iod` 断词；SM Page 11 底部 `S4.2` 标题孤立。
   - **题注句号不统一**：`FIGURE 2`、`FIGURE 19`、`FIGURE S1`、`FIGURE S2` 编号后缺句号；部分题注末尾有句号、部分无句号；`Table 2` 题注 `( the 7-story...` 左括号后多空格。
   - **标题末尾句号**：正文 `5.2.` 标题与 SM `S4.3` 标题末尾多了一个句号 `.`（其余标题均无）。
   - **空格规范**：数字与 `%` 之间（`99.5 %` vs `99.5%`）、正文文字与参考文献方括号 `[n]` 之间（无空格 28 处 vs 有空格 36 处）建议全局查找替换统一。
   - **有效数字**：SM Table S5 中 `MAE = 1.2×10^-2` 为 2 位有效数字，建议与同列 `3.38×10^-4`、`1.80×10^-2` 统一为 3 位有效数字（`1.20×10^-2`）。

---

## 五、终稿提交前核查清单（Checklist）

- [ ] 修复正文 **FIGURE 5 & 19** 图内公式（补 $4\pi^2$、删重复 `GA_0 =`）及 FIGURE 1/3/4/5/8/11(b)/17/19/20(b)/27/28 图内硬伤
- [ ] 修复支撑材料 **Eq. (S4)、(S8)、(S10)–(S12)、(S19)** 公式错误，及 **FIGURE S5/S7(b)/S8(b)/S10/S13/S14** 图内硬伤
- [ ] 核对并修正正文 **Eq. (9)** 下标、**Section 1 遗漏 Section 6**、**Eq. (9) 误引**、**Table 3 下方重复段落**、**Section 7 三维位移场过度结论**
- [ ] 核对并修正支撑材料 **Table S4（3.37% vs 3%）**、**FIGURE S5（0.90 vs 0.94）**、**Eq. (S1)~(S4)/(S9)~(S10)/(S19)** 误引
- [ ] 清除正文（54 段蓝字 + 1 处红字 + 3 处黄亮）和支撑材料（2 处蓝字）的全部修订颜色与高亮
- [ ] 修正正文与支撑材料参考文献中的**作者名倒置（[9]、[55]、[59]、SM [1]/[2]/[8]/[9]）**、损坏机构名（`Code P.`、`318 ACIC.`、`contributors O.`、`Research G.`）、缺卷期文献（[6]、[8]、[39]、[55]、SM [13]/[19]）及 DOI 格式与空格
- [ ] 补齐摘要缩写定义、正文中未定义缩写（`THA`、`MDOF`、`GIS`、`HV`）、以及 Elsevier 要求的 `CRediT authorship contribution statement` 与 `Declaration of competing interest`
- [ ] 统一英美拼写、符号（$r$ vs $\rho$）、题注标点与跨页孤行排版，重新导出 PDF 终检
