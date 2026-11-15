# F-D05: Additional reference tests

Site S01; Jiangsu.

**Assessment:** Incorporate two new reference tests while retaining the requested method combination.

This is the session illustrated in the paper, separate from the repetition selected in the main case index. It is not an additional scenario.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

**Supplement editor note:** New reference strengths were supplied for D05-P02 and D05-P05. Predictions therefore change from six points before the update to four afterward; before/after comparisons concern the four remaining target points.

## F-D05-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

本次分析以本地 **CIUC不排水抗剪强度**为目标，已给出其余6条记录的估计及逐点95%预测区间，数值见界面。

实际组合使用三条关系：

- **Busan–Nkt**：\(N_{kt}=24-19B_q\)，\(S_u=(q_t-\sigma_{v0})/N_{kt}\)，原始参照为CK0U。[E12][E1]
- **CT–NΔu**：\(N_{\Delta u}=7.9+6.5\ln(B_q+0.3)\)，\(S_u=(u_2-u_0)/N_{\Delta u}\)，须满足 \(B_q\ge0.2\)。[E28]
- **CT–Vs**：\(S_u[\mathrm{kPa}]=0.021(V_s[\mathrm{m/s}])^{1.52}\)，源于14种挪威黏土的波速代理关系。[E30]

本地2组公开CIUC参照用于各式的对数误差偏差校正及组合标定，最终权重接近各三分之一。所供决策显示，组合的公开留一验证优于各单式，因此采用该子集；但样本仅2组，不能据此确认其余记录的预测表现或95%区间覆盖率。CT–Nke虽获条件准入，未进入最终组合。

规范主要约束了**强度定义、变量及本地标定方式**：JTS/T242要求结合土工试验与地区经验确定系数；其分试验条件的经验范围未被当作统一截断范围或自动先验。[E1][E2][E6] JTG3223关系使用比贯入阻力 \(p_s\)，并有灵敏度、塑性指数及十字板参照背景，故未直接替换成 \(q_t\) 和CIUC关系。[E3][E4]

应用时仍须确认黏土贯入的不排水条件、孔压可靠性、\(q_t\)修正与\(u_0\)基准，统一压力单位，并排除非正分母和无效强度。Busan关系须保留加固状态条件，不能混用DMT系数。[E15] 源关系的CK0U／CAUC与当地CIUC之间，以及地区、应力历史和土层之间的迁移仍属条件性。

这里的95%区间是**以所纳入公式及所供对数误差校准与融合模型假设为条件的逐点后验预测区间**；文献拟合统计量、规范经验范围和图示置信区间不能直接替代本站个体预测区间。[E2][E7] 所供数据没有上一版结果，无法判断数值变化，也未提供可核实的结果图或下载链接。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D05-P01 | 32.32 | 14.97–69.75 |
| D05-P02 | 42.72 | 19.79–92.19 |
| D05-P03 | 51.01 | 23.64–110.09 |
| D05-P04 | 37.76 | 17.50–81.50 |
| D05-P05 | 42.73 | 19.80–92.23 |
| D05-P06 | 55.20 | 25.58–119.13 |

**Supplement editor note:** The saved numerical output for this turn is [predictions-before.csv](predictions-before.csv), covering 6 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

## F-D05-T02

**User**

我又取得了附件中两个测点的参考试验。请沿用上次确认的公式组合，加入新试验后更新其余测点的预测和区间，并说明变化。

**Agent**

已沿用上次确认的三式组合，将本地CIUC参照由2组增至4组，更新了其余4条记录的预测及逐点95%预测区间，数值见界面。

采用的关系仍为：

- **Busan–Nkt**：\(N_{kt}=24-19B_q\)，\(S_u=(q_t-\sigma_{v0})/N_{kt}\)。[E12][E14]
- **CT–NΔu**：\(N_{\Delta u}=7.9+6.5\ln(B_q+0.3)\)，\(S_u=(u_2-u_0)/N_{\Delta u}\)，要求 \(B_q\ge0.2\)。[E28]
- **CT–Vs**：\(S_u[\mathrm{kPa}]=0.021(V_s[\mathrm{m/s}])^{1.52}\)，来自14种挪威黏土的波速代理关系。[E30]

新增参照用于重新校准各式的**对数误差偏差及组合权重**；更新后三式权重约为31.8%、31.5%、36.7%。虽然所供4点留一比较推荐另一两式组合，本次按你的要求保留原三式，没有据此更换公式。4组参照仍不足以确认其他测点的预测表现或95%覆盖率。

**实际变化是预测整体上移，并非区间必然收窄。**四个剩余测点的中位数及95%区间上下界均上升。例如，D05-P01中位数由32.32升至35.89 kPa，区间由14.97–69.75变为17.53–73.44 kPa；D05-P06中位数由55.20升至61.57 kPa。更新后的区间在kPa尺度上均略有变宽。

规范主要约束强度定义、输入变量和当地标定：JTS/T242要求结合土工试验与地区经验确定系数，并区分试验条件；其经验范围未作为统一硬截断或自动先验。[E1][E2][E6] JTG3223的关系使用比贯入阻力 \(p_s\)，具有特定灵敏度、塑性指数及十字板参照背景，因此未直接替换为本次的 \(q_t\)–CIUC关系。[E3][E4]

应用时须确认不排水贯入条件、孔压可靠性及有效波速；使用修正后的 \(q_t\)、总上覆应力和一致压力单位，按 \(B_q=(u_2-u_0)/(q_t-\sigma_{v0})\) 定义变量，并满足正分母和有效强度条件。[E1][E10] Busan的CK0U参照、CT关系的CAUC参照均不能默认等同于当地CIUC；地区、土层、应力历史及加固状态的迁移仍有条件，Busan的DMT系数也不能混用。[E12][E15]

本次95%区间是**以所纳入公式及所供对数误差校准与融合模型假设为条件的逐点后验预测区间**，并非设计取值；规范经验范围和文献图示置信区间不能直接替代它。[E2][E7]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D05-P01 | 35.89 | 17.53–73.44 |
| D05-P03 | 55.75 | 27.24–114.09 |
| D05-P04 | 41.70 | 20.38–85.34 |
| D05-P06 | 61.57 | 30.08–126.00 |

**Supplement editor note:** The saved numerical output for this turn is [predictions-after.csv](predictions-after.csv), covering 4 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
