# 录用后终校意见：正文与 Supplementary Material 交叉核对

**核对对象**
- 正文：`Manuscript File-revised-new.docx`（下称 MS）
- 支撑材料：`Supplementary material-revised-new.docx`（下称 SM）

**核对方法**
- 逐段提取两份文件的正文、表格、图题和 MathType 公式编号及交叉引用域。
- 导出两份文件中的全部插图（MS 共 41 个、SM 共 34 个），逐图读取图中的数值、图例、坐标轴，与正文表述对照。
- 对表中数值重新计算（如 Table S4、S7 的相对误差），统计参考文献的首次引用顺序和覆盖情况。

**核对范围的限制**：MathType 公式对象内部的符号无法逐字检查，只核对了编号与引用。建议作者在 PDF 校样中另行逐式检查。

**严重程度分级**
- 🔴 **A 级**：数据或事实不一致，必须改。
- 🟠 **B 级**：图、表、引用错误或缺漏，应当改。
- 🟡 **C 级**：语言、格式、规范问题，建议改。

---

## 一、A 级：数据、事实与逻辑不一致（必须修改）

### A1. Fig. 9 的结构编号与 Fig. S1 相差 1（0 起始与 1 起始混用）
- **位置**：MS 第 4.2 节 FIGURE 9；SM S2.1 节 FIGURE S1。
- **问题**：两张图都标为“Structure number”，同一栋楼在两图中“修正前（FDD）”周期误差应当相同，实际上编号整体错开一位。例如：

  | Fig. 9 编号 | Fig. 9 中 T1 修正前误差 | Fig. S1 编号 | Fig. S1 中 T1 误差 |
  |---|---|---|---|
  | 2 | ≈2.2% | 3 | ≈2.3% |
  | 10 | ≈2.0% | 11 | ≈2.1% |
  | 22 | ≈9.1% | 23 | ≈9.1% |
  | 30 | ≈12.2% | 31 | ≈12.2% |
  | 31 | ≈22.4% | 32 | ≈22.5% |
  | 42 | ≈16% | 43 | ≈16% |
  | 45 | ≈20% | 46 | ≈20% |

  T2 也是同样情况：Fig. 9 中 48 和 53 号对应 Fig. S1 中 49 和 54 号。另外，Fig. 9 中 2、4、10、11 号缺少 T2 点，对应的正是 Fig. S1 中 3、5、12 等号缺少 T2。
- **修改**：统一采用 1 起始编号，重新导出 Fig. 9（横坐标加 1）。同时建议在 SM 中给出“编号（1–54）↔ 五位 ID（如 31113）”的对应表，见 A13。

### A2. Fig. 20（及 Fig. S8）位移子图的 R² 与加速度子图完全相同
- **位置**：MS FIGURE 20(b)、SM FIGURE S8(b)（2 层监测结构，ID 31113）。
- **问题**：位移子图的 R²_Before = −0.23 / −0.93、R²_After = 0.99 / 0.99，与加速度子图逐位相同。但位移图中修正前曲线（蓝虚线）幅值约为参考值的 4–5 倍，R² 不可能为 −0.23。对比 5 层结构（Fig. 21 / S9）：位移的 R²_Before 为 −14.83 至 −22.27，加速度仅为 −0.66 至 0.14。可以判断 Fig. 20(b) 的标注是从加速度子图复制过来的。
- **修改**：重新计算 31113 的位移 R² 并更新 Fig. 20(b) 和 Fig. S8(b)。同时请核查 Fig. 23(b)（ID 31123）：其 R²_P-R（0.98 / 0.97）也与加速度子图相同，只有 R²_C-R 不同，请一并复核。

### A3. 第 3.3.2 节 R² 下标的“respectively”对应关系写反
- **位置**：MS 第 3.3.2 节：“…compares the reconstructed responses obtained by **the PC-MS-PSO method and the conventional method (PSO)**… identified by subscripts **“C-R” and “P-R”, respectively**.”
- **问题**：按 respectively 的顺序，PC-MS-PSO 对应了 C-R，与 Fig. 7 图中定义（P-R = 所提方法）相反。SM S2.5.1 中的顺序是对的。
- **修改**：改为“…identified by subscripts “P-R” and “C-R”, respectively.” 第 5.2.1 节的同一句前文没有列出方法顺序，建议明确写成“…for the proposed (P-R) and conventional (C-R) methods”。

### A4. 第 3.3.2 节、SM S2.5.1 的“conventional PSO”与第 3.3.3 节的等预算 PSO 结论相互矛盾，且未交代设置
- **问题**：Fig. 7 和 Fig. S5 中 conventional PSO 明显较差（如 S5 中加速度 R²_C-R 均值约 0.78，所提方法约 0.96）。而第 3.3.3 节的等预算对比结论是三种方法精度“nearly identical”，区别仅在耗时。读者无法判断 Fig. 7 / S5 中的 conventional PSO 用了什么粒子数和迭代数。如果是单次运行、30 粒子，其计算预算只有 PC-MS-PSO 的 1/10，两节比较的前提不同。
- **修改**：在第 3.3.2 节或 SM S2.5.1 中补一句，例如：“Here, the conventional PSO denotes a single run with 30 particles and 100 iterations (i.e., one-tenth of the PC-MS-PSO budget); an equal-budget comparison is given in Section 3.3.3.”

### A5. 同一工况（5 层框架、RSN8089）的周期和 REIa 在三处给出三套数值
- **周期不一致**：
  - SM Table S4（RSN8089 修正后）：T1/T2/T3 = 0.4975 / 0.1565 / 0.0804 s，误差 1.90% / 3.37% / 2.07%。
  - SM Table S7 中 GM3（即 RSN8089_CCHURCH_HORCN18E）：0.4873 / 0.1520 / 0.0769 s，误差 0.18% / 0.41% / 6.37%。
- **REIa 不一致**：
  - SM Table S5：REIa = 12.36%。
  - MS 第 3.3.3 节：“REIa was 11.02% for both PC-MS-PSO and MS-PSO”。
- **REMIDR**：Table S5 为 4.76%，Fig. S6(c) 中 GM3 为 4.76%，两者一致。说明 Table S5 与 GM3 是同一次运行，但 Table S4 的周期却与 Table S7 的 GM3 行不同。
- **修改**：统一数据来源。或者明确说明哪些表是单次运行结果、哪些是 10 个随机种子的均值（第 3.3.3 节为 10 次重复），并在表注中写明。

### A6. SM S2.5.1 的文字结论与 Fig. S5 / Table S4 不符
- “**the R² values for acceleration responses at all floors exceed 0.94**”：Fig. S5(a) 中 Floor 1 的 R²_P-R = **0.90**，与该句矛盾。可改为“the average R² of the acceleration responses is 0.96, with values ranging from 0.90 to 0.99”。
- “**with errors of no more than 3%**”：Table S4 中修正后 T2 的误差为 **3.37%**。改为“no more than 3.4%”或“below 4%”。
- “A comparison of the first three natural **frequencies**”：表中给出的是周期，改为“periods”。
- “**conventional … average R² below 0.80**”：只对加速度成立（0.778）；位移 R²_C-R 均值约 0.87。改为“an average acceleration R² below 0.80”。

### A7. Fig. 27 / Fig. 28 未画出均值，正文却据“均值”下结论，且趋势描述与图相反
- **位置**：MS 第 5.2.2 节；FIGURE 27、28。
- **问题 1**：两图图例都有“Mean”条目，但没有对应符号，箱体中也没有画出均值点。正文“Its **mean** PFA error remains below 15% across all four scenarios”因此无法从图中核实。
- **问题 2**：正文称 PFA 方面“the nonuniform-input scenarios generally produce slightly higher errors than S0”，而 MIDR 方面“show no clear increase under nonuniform inputs”。但从图上看：
  - Fig. 27（PFA，所提方法）：S0 中位数约 0.12，S1–S3 中位数约 0.09–0.10，非均匀工况反而略低。
  - Fig. 28（MIDR，所提方法）：S0 上四分位约 0.15，S1–S3 约 0.25–0.30，非均匀工况的箱体明显变高。

  文字描述与图示趋势正好相反，或者至少无法由图支持。
- **修改**：
  1. 在 Fig. 27 / 28 中画出均值符号（或删去图例中的“Mean”）。
  2. 建议在正文或 SM 中增加一张小表，列出 S0–S3 两种方法的 mean / median REPFA 和 REMIDR。
  3. 按实际数值重写这段比较。
  4. 结论第 (3) 条中“with mean PFA errors below 15% and no clear increase in MIDR errors under nonuniform inputs”同步修改。
- **附带问题**：Fig. 27 中 S2 的 conventional 上须超出 1.0 被截断；Fig. 28 中 S2 的 conventional 上须超出 10 被截断。请扩大纵轴，或在图注中注明截断。

### A8. 第 5.1 节把 S3 误写成 FIGURE 18
- **原文**：“S3 moves the reference to the corner building 33221… **FIGURE 18 represents** the unfavourable case of a recording station at the edge of the cluster…”
- **修改**：“**S3 represents** the unfavourable case of a recording station at the edge of the cluster, with larger separation distances and arrival-time differences (FIGURE 18d, h).”

### A9. 参考建筑在 S0 中的角色：Fig. 17、图题、Table 6 三处不一致
- Fig. 17 图内标注“31113 (**S0**, S1, S2)”。
- Fig. 17 图题写“31113 for **S1 and S2**; 33221 for S3”。
- Table 6 中 S0 的 Reference point 为“——”。
- **修改**：S0 为一致输入，不需要参考点。建议把图内标注改为“31113 (S1, S2)”。
- **另请核实**：第 5.1 节称“The RSN8089 record is prescribed at the base of a **monitored** reference building”。31113 是监测楼（Fig. 20），但 33221 是否为监测楼？Fig. 17 中星号覆盖了建筑标记，无法判断。如果不是，请改写该句。

### A10. Fig. 17 中可数的建筑数量与 15 栋监测 / 39 栋未监测不符
- 放大计数结果：实心方块（monitored）12 个，星号 2 个，空心圆约 38 个，合计约 52 个，不是 54 个。即使两个星号都算监测楼，也只有 14 栋，不是 15 栋。
- **修改**：请作者核对是否有标记重叠或遗漏，重新出图，并保证与 Fig. 16（三维布局）、Fig. 9（15 栋）一致。

### A11. 结论第 (2) 条“below 0.3”与 Fig. 13 不符
- Fig. 13(b) 中，15 栋监测楼对应的平均可信区间宽度为 **0.30**，不是“below 0.3”；低于 0.3 的是 20 栋时的 0.24。
- **修改**：“When the number of monitored structures reached 15, the average 99.5% credible-interval width decreased to approximately 0.30 and remained stable thereafter.”
- 同句“first-order period”改为“first period”或“fundamental period”。

### A12. 结论第 (3) 条“reconstructed three-dimensional displacement field agreed closely”缺乏支撑
- 正文第 5 节没有任何图或指标对比三维位移场，只有 Fig. 1 中的缩略示意图。
- **修改**：删除该句，或在 SM 中补一张“reference vs. predicted displacement field”的对比图（含某一时刻或峰值的误差）并在正文中引用。

### A13. Fig. 11(b) 中参数 b 的量纲（×10⁻³）未说明，与正文给出的数值不一致
- 正文：GB 50009 中 b = **0.00053**，先验均值“according to GB50009-2012”，协方差为单位阵。
- 图中：Prior of b 的峰值在 **≈0.5**，Posterior of b 的峰值在 **≈2.45**。
- 反算验证：Fig. 12 后验均值线在 H²/∛B = 400 处约为 1.27 s，即 0.29 + 2.45×10⁻³×400 ≈ 1.27，说明图中的 b 是以 10⁻³ 为单位的。Fig. 13(a) 中先验 CoV_b = 1.89 = 1/0.53，也证实这一点。
- **修改**：
  - Fig. 11(b) 横轴标为“b (×10⁻³)”。
  - 正文 Eq. (10) 附近说明“b is expressed in units of 10⁻³ in the inference, so that the prior mean vector is [0.25, 0.53]ᵀ”。
  - 若采用归一化，单位协方差阵的含义也需要相应说明。
  - Fig. S7(b) 同样处理。

### A14. Fig. 12 的图题与左图内容不符
- 图题：“**Posterior** predictive distribution of T1 … the solid line represents the **posterior** mean prediction”。但左图是先验预测（图注为“…using the prior distribution of θ”）。
- 图例写“Observed T1”，图题写“dots denote ground-truth FE periods”，两处用词不同。
- **修改**：“FIGURE 12. Predictive distributions of T1 for the 39 unmonitored buildings obtained with (a) the prior and (b) the posterior distribution of θ; dots denote ground-truth FE periods; bands denote 99.5% credible intervals; solid lines denote the predictive mean.” 并给两个子图加 (a)、(b)。

### A15. 第 4.2 节对 Fig. 9 的描述与图不完全相符
- 正文：“The PC-MS-PSO procedure was then applied to **refine** these period estimates… After model updating, **most** period errors are reduced to within 5%.”
- 图中实际情况：
  - T2 修正后：15 栋中只有 8 栋 ≤5%；4 栋 2 层楼为 12%–18%。
  - 有若干栋修正后误差反而增大。T1：编号 2（2.2%→5.6%）、4（0.2%→5.1%）、33（0.6%→4.7%）。T2：编号 30（2.6%→7.0%）、33（3.8%→6.4%）。
- **修改**：如实表述，例如：“After model updating, 12 of the 15 T1 errors and 8 of the 15 T2 errors are within 5%; the larger T2 errors (12–18%) occur for the 2-story buildings, for which the second mode contributes little to the measured response.”（解释部分请作者确认）。结论第 (1) 条“with most errors reduced to within 5%”同步修改。
- 同段“extract the initial estimates of the **first three** modal periods”，而图和后续分析都只用前两阶周期，建议改为“first two”，或说明第三阶未用于修正。

### A16. RSN8089 分量描述错误
- SM S2.5.1：“the **E–W component** of the 2011 Christchurch earthquake (RSN8089)”。
- SM Table S6 中记录名为 **RSN8089_CCHURCH_HORCN18E**，即 N18E 分量，不是 E–W。
- **修改**：“the N18E horizontal component (HORCN18E) of the 2011 Christchurch earthquake…”

### A17. 第 4.2 节与 Section 6 的交叉引用错误
- 原文：“…so the response credible intervals reflect only the uncertainty in T1 (**see Section 6**).” Section 6 并未讨论这一点；相应内容在第 5.2 节末段。
- **修改**：改为“(see Section 5.2)”。同时紧接的下一句（“Furthermore, the period ratio and damping ratio … so their variability is not propagated to the response credible intervals.”）与前句意思重复，建议删除。

### A18. 第 5.2.1 节“all floors”与图不符
- 原文：“The results for **all floors** are presented in FIGURE 20 to FIGURE 22, and the complete responses for all floors are shown in FIGURE S8 to FIGURE S10”。Fig. 21、22 只给了两个楼层。
- **修改**：“Responses at selected floors are presented in FIGURE 20 to FIGURE 22, and the complete responses for all floors are shown in FIGURE S8 to FIGURE S10…”

### A19. 第 3.3.3 节整段重复
- “The five-story RC frame used in the previous validation was updated using the RSN8089 ground motion, and each procedure was repeated 10 times with different random seeds. All tests were conducted on the same computational platform (CPU: AMD Ryzen Threadripper PRO 3975WX with 32 cores, no GPU).”在 Table 3 前后各出现一次。
- **修改**：删除 Table 3 之后的那一段。同时“listed in **the** Table 3”改为“listed in Table 3”。

### A20. 第 5.2.2 节使用 HAZUS 阈值但未引用
- “…below the **HAZUS** Slight thresholds for drift-sensitive (0.4%) and acceleration-sensitive (0.25 g)…”：参考文献表中没有 HAZUS。
- HAZUS 中加速度敏感非结构构件的 Slight 中位值随设防等级变化（High-code 0.30 g、Moderate-code 0.25 g、Low/Pre-code 0.20 g）。
- **修改**：补充引用 FEMA, *Hazus Earthquake Model Technical Manual*（注明版本，如 Hazus 5.1, 2022），并写明采用的设计等级（如“moderate-code”）。如果按 high-code，0.238 g 与 0.30 g 的比较结论不变，但所引数值需要更正。

### A21. SM S3.2 对 ELPD 的定义与正文矛盾
- SM 原文：“utilizes the transformed, **negative-log** versions of WAIC and PSIS-LOO—denoted ELPD_WAIC and ELPD_PSIS-LOO”。
- 正文：“ELPD-based WAIC/LOO, **higher is better**”。Fig. 14 中也是“higher is better”。
- ELPD 是对数预测密度，不是负对数。
- **修改**：“…uses the expected log pointwise predictive density (ELPD) forms of WAIC and PSIS-LOO (i.e., WAIC and LOO on the log-score scale, where higher values indicate better predictive performance)…”

---

## 二、B 级：图的问题（应当修改）

| # | 图号 | 问题 | 修改建议 |
|---|---|---|---|
| B1 | Fig. 1 | “structural **paramaters**”拼错 2 处；“**Predictied** responses”；“visualization of␣␣a building cluster”有双空格；图中数据源为 USBuildingFootprints / TUDelft，与 Step 1 文字（OSM、CMAB、Open Buildings）不完全一致 | 改为 parameters / Predicted；数据源与正文一致，或正文写“e.g.” |
| B2 | Fig. 3 | “**Reponses & modals**”出现 2 处；Strategy 1 未体现 μ，但正文说同时修正 μ | 改为“Responses & modes”；Strategy 1 的 DSP 框加 μ |
| B3 | Fig. 4 | Samples 2 中“X12, **X2**~Xn2”应为 X22；Samples m 中“X13, X23~Xn3”应为 X1m, X2m~Xnm；正文写“original vector X1 … n−1 vectors”，图中为 X11/X12… | 统一下标规则（如 X1 为初始向量，X_{i,k} 为第 k 次启动的第 i 个粒子） |
| B4 | Fig. 5 | “**Mechanic al** model”断词；公式“GA0 = GA0 = α0²/H²EI0”重复；“**T1a , T1a**”应为 T1a, T2a | 修正后重新出图 |
| B5 | Fig. 19 | “**Difficult-obtain** structural parameters”应为 Difficult-to-obtain；同样有“GA0 = GA0 =”重复；“Structural Number”与 Fig. 9 / S1 的“Structure number”不一致 | 同上 |
| B6 | Fig. 7 | 图题称所提方法为“red **dashed** line”，图中为点划线（dash-dot）；有效分辨率约 139 dpi | 改为“red dash-dot line”；重新导出高分辨率图 |
| B7 | Fig. 8 | 左侧雷达图中 R²_d(t)、r_d(t) 两轴刻度为“60%–100%”，而 R² 和 r 无量纲，与 R²_a(t)、r_a(t) 轴（0.6–1.0）不统一；图例“PSO-particle*10”含义不直观 | 刻度改为 0.6–1.0；图例和 Table 3 改为“PSO (300 particles)” |
| B8 | Fig. 10 | 图题“monitored **structure**”应为复数 | 改为“monitored structures” |
| B9 | Fig. 12、13、15 | 正文引用“FIGURE 13(a)-(b)”“FIGURE 15(a)/(b)”，但子图题没有 (a)/(b) 标号（Fig. 11、14 有） | 补齐 (a)/(b) |
| B10 | Fig. 13 | 横轴“The number of **samples**”应为“number of monitored structures”；0 点表示先验，正文未说明 | 改横轴名；图题注明“0 denotes the prior” |
| B11 | Fig. 14、15 | “Model_1/2/3”下划线写法与正文“Model 1”不一致；“Elpd_PSIS-LOO”“Elpd_WAIC”与 SM 中“ELPD_…”大小写不一致；Fig. 14 图例遮挡了参考虚线 | 统一为“Model 1”“ELPD_PSIS-LOO”“ELPD_WAIC”，调整图例位置 |
| B12 | Fig. 16 | 坐标标签“600.0”与“600.0”重叠，Z 轴“-1.0”无意义 | 清理坐标标注 |
| B13 | Fig. 18 | 行标题“Arrival-time difference removed”，图题为“wave-passage delay removed”，Table 6 为“delay removed”，三处说法不同；色标为非线性分段（−0.5–0 与 0–1 刻度间距不同），未说明 | 统一术语；图题注明色标为分段线性 |
| B14 | Fig. 22 | 加速度和位移子图的横轴都缺时间刻度数字；位移子图“R²_Before **updaing**”“After **updaing**”拼错 | 补刻度、改拼写 |
| B15 | Fig. 25 | “R²_C-R = −1.0”，与其余两位小数格式不一致 | 改为“−1.00” |
| B16 | Fig. 26 | 嵌入的 PNG 宽 48 414 px，左侧约 3/4 为空白，顶部残留一条箭头线，靠 Word 裁剪显示，排版时可能出错；图注中“Other statistical metrics (…)”漏列 MAE_d(t)；REMIDR 轴为小数（0–5），正文用百分数 | 裁剪后重新导出；图注补 MAE_d(t)；统一用小数或百分数 |
| B17 | Fig. 27、28 | 见 A7（Mean 缺失、须线截断） | — |
| B18 | Fig. S5 | 图例“**Coventional** method”拼错 2 处；(b) 中 Floor 2 的位移曲线从约 2 s 开始、约 27.5 s 结束，与其他楼层的时间轴不一致（绘图数据被截断或错位） | 修正拼写；重新绘制 Floor 2 |
| B19 | Fig. S6 | (a) 中 GM6 误差棒出现两个上端帽；(a) 轴名“Ground motion”，(c) 为“Ground Motion”，大小写不一 | 修正 |
| B20 | Fig. S7 | 子图标题“Updated with N **samples**”，与正文“monitored structures”不一致；(c) 的两套图例字号差异很大 | 统一术语与字号 |
| B21 | Fig. S10 | Floor 5 中“=0. 09”多一个空格；位移子图“updaing”拼错 8 处 | 修正 |
| B22 | Fig. S12 | 横轴“**Timc** (s)” | 改为“Time (s)” |
| B23 | Fig. S8 / Fig. 20 | 2 层楼的 Fig. S8 与 Fig. 20 完全相同（2 层楼只有两层） | 可保留，但 SM 中可注明“identical to FIGURE 20 as all floors are shown” |
| B24 | 全部插图分辨率 | Word 已把图片压缩到约 220 dpi，部分图更低：Fig. 6 照片约 131 dpi，Fig. 7 约 139 dpi，Fig. 12 约 199 dpi，SM Fig. S14 第二部分约 199 dpi | 校样阶段另交原始高分辨率图（Elsevier 要求：线条图 ≥1000 dpi，组合图 ≥500 dpi，照片 ≥300 dpi）；Word 中关闭“压缩图片” |
| B25 | 图题格式 | FIGURE 2、17、18、27、28 用“Normal”样式，其余为“Caption”；FIGURE 2 和 FIGURE 19 编号后缺“.”；FIGURE 6 的来源写法“(from https://www.strongmotioncenter.org)”不规范 | 统一图题样式与标点；来源改为“Source: CESMD (https://www.strongmotioncenter.org), Station 24386.”（台站号请核实） |

---

## 三、B 级：表格问题

| # | 表号 | 问题 | 修改建议 |
|---|---|---|---|
| T1 | Table 1 | “Parameter bounds: See Table S3”：Table S3 只针对 5 层算例给出初始值，边界以 N、T1 表示，具有通用性 | 可写“Bounds as in Table S3 (expressed in terms of N and T1)” |
| T2 | Table 2 | 标题“( the 7-story”括号后多空格；物理指标列无“(%)”，而 Table S5 列头有“(%)”；“R2”在表头中的上标格式需在 PDF 中确认 | 统一列头格式 |
| T3 | Table 3、Table 6 | 表题用“Normal”样式，Table 1、2、4、5 为“Caption”样式；Table 6 题“The four scenarios of **seismic field**”措辞不当 | 统一为 Caption；改为“Ground-motion scenarios considered for the building cluster” |
| T4 | Table 5 | T1 范围写“approx. 0.2-1.2 s”，Fig. 10 中监测楼 T1 最大约 1.27 s；数值区间用连字符，应为 en dash | 改为“approx. 0.2–1.3 s”，全文数值区间统一用“–” |
| T5 | Table 6 | 见 A9（S0 的参考点）；“——”宜改为“—”或“N/A” | — |
| T6 | Table S4 / S7 | 见 A5 | — |
| T7 | Table S7 | 按表中 4 位小数周期复算，部分误差与表列不符：GM1 T2 应为 0.26%（表中 0.29%）；GM2 T2 1.98%（2.01%），T3 0.12%（0.18%）；GM4 T2 0.07%（0.03%），T1 0.88%（0.89%）；GM3 T3 6.33%（6.37%）。可能是用未取整的周期计算所致。另外列头“The first three periods”缺单位“(s)” | 用原始数据重算，或把周期多报一位小数；列头加“(s)” |
| T8 | Table S5 | MAE“1.2×10⁻²”与其他项的有效数字不一致 | 改为“1.20×10⁻²” |
| T9 | Table S6 | “Time interval”缺单位“(s)”；表中列出 RSN1066“**Verification**”记录，但 S2.5.2 正文没有提及它的用途 | 补单位，并在正文说明 RSN1066 的用途；未使用则删除 |
| T10 | SM S1 | “The PDF file includes: FIGUREs. S1 to S14” | 改为“Figures S1–S14; Tables S1–S7”（数量已核对，正确） |

---

## 四、公式与交叉引用

1. **第 4.2 节“it is employed to solve Eq. (9)”**：Eq. (9) 是参数先验。MCMC 求解的是后验，即 Eq. (5) 结合 Eqs. (8)–(12)。应改为“…to sample the posterior distribution defined by Eqs. (5) and (8)–(12)”。
2. **Eq. (12)（似然函数）在正文中没有被编号引用**。可在“is given by:”处改为“is given by Eq. (12):”。
3. **SM S2.3“matrices M_θ, K_θθ, … are presented in Eq. (S9)~(S10)”**：Eq. (S8) 与 (S13) 之间有 S9–S12 四个公式，列出的矩阵为 5 个，引用应为“Eqs. (S9)–(S12)”，请作者核对。
4. **SM Eq. (S18) 没有被引用**。可在“the usual posterior simulations labeled θˢ”后补“, as in Eq. (S18)”。
5. **第 4.2 节**：先写“the Bayesian model class used in this paper can be expressed as Eq. (8)”（GB 50009 形式，即 Model 1），但第 4.3.2 节最终选用 Model 2，第 5 节也用 Model 2。建议改为“the Bayesian model class used **in this section for illustration**…”。
6. **第 4.3.2 节没有明确写出 Model 1/2/3 与 Eqs. (13)–(15) 的对应关系**。仅凭“respectively”和括号难以对应。建议加一句：“Model 1, Model 2 and Model 3 denote the model classes in Eqs. (13), (14) and (15), respectively.”
7. **σ 的先验**：“σ … with a **Gaussian** prior distribution with a scale of 1”。σ 必须为正，应为 **half-normal** prior（HalfNormal(1)）。请与代码核对后修改。
8. **第 3.2.1 节**：“the j-th **fundamental** period”，fundamental 只指第一阶，应改为“the j-th natural period”。
9. **第 3.3.1 节**：“relative error of the maximum interstory **displacement** ratio (REMIDR)”，SM Table S1 和全文其他地方都是“drift ratio”，统一为“maximum interstory drift ratio”。同句“three physical relative-error indicators, **such as**”改为“namely”。
10. **第 1 节末段的章节说明**：“Section 5 validates…, and Section 7 concludes the paper”漏了 Section 6。改为“…Section 6 discusses the scope of application and future extensions, and Section 7 concludes the paper.”
11. **SM 一般性问题**：S2.5.1 中“A comparison of the first three natural frequencies”和 S2.5.2 中“with the actual frequencies”，所比较的都是周期，统一改为“periods”。
12. **SM S3.1** 只有一张图，没有正文。建议补一句：“FIGURE S7 shows the prior and posterior distributions of a and b and the predicted T1 of the unmonitored structures for 5, 10, 15 and 20 monitored structures (see Section 4.3.1 of the main text).”

---

## 五、参考文献（正文 78 条、SM 22 条）

**总体情况**：两份文件中的文献均按首次出现顺序连续编号，没有遗漏或跳号，正文中的引用编号与文献表一一对应。另需新增 HAZUS 文献（见 A20）。

### 5.1 作者姓名写反或写错（必须修改）
| 文献 | 现写法 | 修改为 |
|---|---|---|
| MS [9] | Jiazeng S, Changhao Z, Cheng Ning L. | **Shan J, Zhang C, Loong CN.**（正文“Shan et al.”正确） |
| MS [10] | 正文写“**Emre et al.**[10]” | Emre 是名，姓为 Aytulun，正文改为“**Aytulun et al.** [10]” |
| MS [59] / SM [1] | Rune B, Lingmi Z, Palle A. | **Brincker R, Zhang L, Andersen P.** |
| MS [68] | KIUREGHIAN AD. A COHERENCY MODEL … | **Der Kiureghian A.** A coherency model for spatially varying ground motions.（标题改为句首大写） |
| MS [54] | contributors O. | **OpenStreetMap contributors.** |
| MS [56] | Research G. | **Google Research.** |
| MS [28] / SM [16] | Code P. Eurocode 8 … 2005;10 | **CEN.** Eurocode 8: Design of structures for earthquake resistance – Part 1 (EN 1998-1:2004). Brussels: European Committee for Standardization; 2004.（删去“2005;10”） |
| SM [2] | S.A, S.H, Hajirezayi S, Bahai H. | 按原文核对完整作者（应为 Hosseini Kordkheili SA, Momeni Massouleh SH, Hajirezayi S, Bahai H.） |
| SM [8] | Wei T, Shun W, Qi X, Yong X. | 姓名写反，应为 **Tian W, Weng S, Xia Q, Xia Y.**（请核对） |
| SM [9] | Michael L, Matthias W. | **Link M, Weiland M.** |
| SM [15] | 318 ACIC. | **ACI Committee 318.** |
| SM [19] | Zhang C, Wen, W. & Zhai, C. | **Zhang C, Wen W, Zhai C.**，并补卷号、文章号 |

### 5.2 信息不全（应补齐卷、期、页或 DOI）
- **MS [6]** Blasi et al.：“…modelling approaches2025.”缺期刊名，且标题与年份之间缺空格。
- **MS [8] / SM [13]** He et al. 2023 EESD：缺卷号、页码、DOI。
- **MS [10]**：缺 DOI。
- **MS [55]** CMAB：缺出处（期刊、预印本或数据库）及 URL/DOI。
- **MS [13]、[14]、[15]、[36]、[38]、[45]、[46]、[52]、[53]、[76]**：缺 DOI。Elsevier 不强制，但同一文献表中有的有、有的没有，建议统一。

### 5.3 格式问题
- **MS [2]**：“FEMA (www. fema. gov)”中有多余空格，且“Guide.  FEMA”为双空格。建议写成“FEMA E-74. Washington, DC: FEMA; 2012.”
- **MS [4]、[5]**：“Second Edition ed.”“Third Edition ed.”中“ed.”重复。另外 FEMA P-58-3 的 2018 年版是 **Second Edition**，请核实“Third Edition”是否有误。
- **MS [5]** 在正文中被称为“Related studies have also shown…”，但 [5] 是 FEMA P-58-3 本身，不是“related studies”。建议改为“FEMA P-58 Volume 3 shows that…”。
- **MS [31]、[34]**：“Crowley H, **and** Pinho R.”“Guler K, Ercan Y, **and** Kocak A.”中多余的“and”应删除；[31] 标题全大写，改为句首大写。
- **MS [33]**：“seismology: Citeseer”，Citeseer 不是出版者。改为“Proceedings of the First European Conference on Earthquake Engineering and Seismology, Geneva, 2006. Paper 1150.”
- **MS [54]、[56]**：“Accessed on **Apri.,25**, 2025”改为“Accessed 25 April 2025”。
- **MS [61] / SM [20]**：“Smart Materials Structures”改为“Smart Materials **and** Structures”。
- **MS [69]**：“Crc Press”改为“CRC Press”。Zerva 一书首版为 2009 年，请核实是否引用 2016 年重印版。
- **MS [74]**：“Chania, **Greece2019**”缺空格。
- **MS [1]**：建议补报告号“FEMA 389”，与正文“FEMA 389”对应。
- **SM [7]**：“Regional **BuildingSeismic** … 3D **SceneVisualiztion**”有拼写和空格错误，应为“Regional Building Seismic … 3D Scene Visualization”。
- DOI 写法“10.xxx”“https://doi.org/…”“doi:…”三种混用，且部分 DOI 紧贴页码（如“2001;10:441.10.1088/…”）。按期刊格式统一，通常为“https://doi.org/…”。
- 期刊名缩写和大小写不统一，如“Soft computing”“Engineering, construction and architectural management”，请统一用全称并采用标题式大小写。

### 5.4 SM 正文中的文献表述
- “Chinese seismic code **GB500011-2010** [14]”改为“GB 50011-2010”。
- “continuous flexure-shear coupled model proposed by **Miranda et al.**[3, 4]”：两篇文献均只有两位作者，改为“Miranda and Taghavi [3, 4]”。
- “frame structures[12] However,”在 [12] 后缺句号。

---

## 六、C 级：语言与格式

### 6.1 正文
1. **修订痕迹残留**：MS 中有 **538 处文字仍为蓝色**（0000FF），SM 中有 4 处，另有 36 处黄色高亮（位于域代码上）。终稿须全部改为黑色并清除高亮，否则会被带入排版稿。
2. **标题格式**：“1.Introduction”“2.Methodology…”“3.Model updating…”“3.3.Performance…”等编号后缺空格；“5.2. Cluster-scale response-reconstruction … scenarios.”末尾多句号，且“response-reconstruction”不应加连字符。
3. **英式与美式拼写混用**：optimisation / optimization、utilise / utilize、analyse、realisation、unfavourable、centre、modelled、labelled、favourable 等混用。JBE 不限定拼写体系，但全文须统一，建议统一为美式。
4. **第 6 节**：“…reported results.**Relaxing**”句号后缺空格。
5. **第 1 节**：“engineering demand parameter[5].␣␣PFA”有双空格；第 4.2 节“monitoring systems,␣␣while”有双空格。
6. **第 5.2.2 节**：“FIGURE 27 and FIGURE 28 **presents**”改为“present”；“As shown in FIGURE 27 the proposed…”在 27 后加逗号。
7. **第 5.2 节步骤序数**：“First… Second… **Thirdly**… Finally”，“Thirdly”改为“Third”。
8. **第 4.3.1 节**：“the influence of monitored **structure size**”有歧义，改为“the number of monitored structures”；“gradient experimental design”改为“parametric study”。
9. **第 4.3.2 节**：“Existing studies indicate that the physical assumptions … can significantly change the direction of convergence of the posterior distribution.”无引用，请补文献或改为作者自己的观点表述。
10. **第 4.3.2 节**：“15 structures were **designed** as monitored structures”改为“designated”。
11. **第 3.3.2 节**：“The selection of floors is guided by optimal sensor placement principles, **combining** the modal assurance criterion [61]”改为“based on the modal assurance criterion [61]”。
12. **第 3.2.2 节**：“Considering that the flexure-shear coupling MDOF model…”与“flexure-shear coupled model”混用，全文统一为“flexure-shear coupled MDOF model”。SM 中还有“bending-shear coupling model”，一并统一。
13. **致谢**：“(No. 52578573␣)”括号前多空格。
14. **数值区间**统一用 en dash：“75-85%”“1.17-1.82”“S1-S3”“(a-d)”等。
15. **百分号前空格不统一**：“99.5 %”与“99.5%”、“24.07 %”与“10 %”混用，统一为无空格（99.5%）。
16. **“Bayes' theorem”与“Bayes’ theorem”**：直、弯撇号混用。
17. **Fig. 1 与 Step 1 中的数据集名称不一致**，见 B1。
18. **标题页**：两份文件都没有标注通讯作者和邮箱。如果单独提交了 Title page 可以忽略，否则须在作者行加“*”，并给出 Corresponding author 信息。

### 6.2 SM
1. S2.1 中“24.07 % … **15 %** … 30.77 %”小数位不统一，改为“15.00%”。按 Fig. S1 复核：T1 超过 10% 的为 13/54 = 24.07%，正确。
2. S2.2 中“'strong-beam, weak-column ' type”引号内多空格。
3. S2.3 第一段“flexural stiffness  and  shear stiffness”中，“and”后有双空格（MathType 对象前后）。
4. S2.5.2 中“six seismic records were selected for updating, their basic information … is provided”是逗号粘连句，改为“…for updating; their basic information is provided in Table S6.”
5. 小节标题大小写不统一：“S2.5 Experimental Validation and analysis…”“S2.5.1 Numerical Validation”，统一为句首大写。

---

## 七、已核对一致的项目

以下项目逐项核对无误，供作者放心：
- 摘要与正文、Fig. 26 一致：MIDR 平均相对误差 129%→13%，PFA 27%→14%；R²_a 0.03→0.33，R²_d −9.57→0.14，r_a 0.41→0.68，r_d 0.37→0.65。
- Fig. 26 文字描述：所提方法 MIDR 误差绝大多数 <50%，传统方法约 1/3 超过 150%；PFA 所提方法多数 <40%，传统方法达约 80%。与直方图一致。
- Van Nuys 算例：Fig. 7 平均 R²_P-R = 0.84，与 Table 2 一致；“除 2 层外均改善、平均提升约 0.06”与图中 4 个楼层计算一致（+0.0575）；“REPFA、REIa 约 11%”与 Table 2 的 10.50% / 11.00% 一致。
- 第 3.3.3 节耗时：4402 s 与 31 593 s、31 010 s 相比约减少 86%，与 Fig. 8 和结论一致；三种方案评价次数均为 30 000，与 Table 3 一致。
- Fig. 10 的相关系数（T1–H、T1–N 均为 0.98，T1–T2 为 1.00，μ–N 为 −0.93）与第 4.2 节文字一致。
- Fig. 13：15 栋时 CoV_a = 0.19、CoV_b = 0.10，均 <0.2；R² = 0.92 >0.9。与第 4.3.1 节一致（结论处问题见 A11）。
- Fig. 15(b)：Model 2 平均误差 13%（Model 1 为 17%，Model 3 为 19%），与第 4.3.2 节、第 5.2.1 节“approximately 13%”一致。
- Fig. 14：两个准则下均为 Model 2 > Model 3 > Model 1，与正文一致。
- Table 4 中 3×2×3×3 = 54，与“full factorial”一致；Table S2（6.6–3–6.6 m，10 跨 × 7.2 m）与 Fig. S4 一致。
- Table S4 中修正前误差 4.88% / 30.05% / 73.20% 与修正后 1.90% / 3.37% / 2.07% 复算无误。
- Fig. S6(c) 中各 GM 的 REMIDR 与 S2.5.2“除 GM5 外均约在 10% 以内”一致（GM6 为 10.90%）。
- SM 封面所列图表数量（Fig. S1–S14、Table S1–S7）与实际一致；正文引用的 SM 章节、图、表（S2.1、S2.2、S2.3、S2.5.1、S2.5.2、S3.2、Table S1、S3，Fig. S7、S8–S14，Eq. (S3)、(S4)）均存在且对应正确。
- 正文 Eq. (1)–(18) 与 SM Eq. (S1)–(S19) 连续编号，没有断号。

---

## 八、需作者对照原始数据或代码确认的事项

1. A2：Fig. 20(b) 和 Fig. S8(b) 的位移 R²，以及 Fig. 23(b) 的 R²_P-R。
2. A5：Table S4、Table S5、Table S7、第 3.3.3 节分别来自哪一次运行。
3. A7：S0–S3 两种方法的 PFA 和 MIDR 均值。
4. A10：Fig. 17 的建筑总数和监测楼数量；33221 是否为监测楼。
5. A13：贝叶斯推断中 b 是否以 10⁻³ 为单位，以及 σ 的先验形式。
6. 五位建筑 ID 的编码规则（如 31113、32122、33221、32113）。建议在 Table 4 表注中说明，例如“ID = 3 | story index | story-height index | length index | width index”。其中 SM 5 层算例 ID 32113 的第 4 位与其 72 m 长度（Table S2）似乎不符，请一并核实。
7. 公式三处：Eq. (S9)–(S12) 的引用范围；Eq. (9) 处的 MCMC 求解对象；MathType 公式内部的符号（本次未逐字核对，请在 PDF 校样中逐式检查）。
