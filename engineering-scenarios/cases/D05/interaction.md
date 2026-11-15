# D05: Additional reference tests

Site S01; Jiangsu.

**Assessment:** Incorporate two new reference tests while retaining the requested method combination.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

**Supplement editor note:** New reference strengths were supplied for D05-P02 and D05-P05. Predictions therefore change from six points before the update to four afterward; before/after comparisons concern the four remaining target points.

## D05-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

所供结果已给出6条目标记录的 **CIUC参照Su估计及逐点95%预测区间**。这些结果属于经本地试验校准的条件性估计，尚不能视为已验证的场地强度关系。

采用了三项关系：

- **Busan净锥阻力式**：\(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)，原文参照为CKU强度。[E16][E2]
- **超孔压式**：\(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)，要求 \(B_q\ge0.2\)。[E32]
- **剪切波速式**：\(S_u=0.021V_s^{1.52}\)，Su用kPa、Vs用m/s，来源为14种挪威黏土。[E34]

本地 **2条CIUC参考试验**用于校准各式的对数误差偏差，再以接近各三分之一的权重组合。所供决策显示，该组合的公开留一法评分优于所列单式；未见增加有效锥阻与孔压比关系的增益证据。但两条参考及目标超出校准范围的情况，使这些评分不能证明目标预测精度或95%覆盖率。

规范主要约束了参数定义、试验参照和本地校准：要求采用孔压修正后的qt，统一应力与孔压基准，并按 \(B_q=(u_2-u_0)/(q_t-\sigma_{v0})\) 定义参数。[E5–E8] JTS/T242-2020要求结合土工试验和地区经验确定系数；其经验范围与均值未作为通用硬筛选或自动先验，且水运工程适用范围仍需确认。[E1][E2][E4]

应用时须逐条满足正净锥阻力、正分母及相关不排水条件，并核实孔压可靠性、Vs来源和深度配对。若Vs由qt经验式推算，应保留串联经验关系的不确定性。[E10][E11] CKU、CAUC与目标CIUC的固结路径不能直接视为等同，规范也明确区分试验条件。[E9]

所报区间是**条件于所选关系及对数误差校准与融合模型假设的逐点后验预测区间**，不是均值置信区间或方法间极差。仅两条参考不足以验证其覆盖率；所供资料也未展开对数误差校准与融合模型细节，不能据此承诺区间会缩窄。此外，资料未记录实际查看公式原页，本说明不代表已完成原页视觉核验。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D05-P01 | 32.32 | 14.97–69.75 |
| D05-P02 | 42.72 | 19.79–92.19 |
| D05-P03 | 51.01 | 23.64–110.09 |
| D05-P04 | 37.76 | 17.50–81.50 |
| D05-P05 | 42.73 | 19.80–92.23 |
| D05-P06 | 55.20 | 25.58–119.13 |

**Supplement editor note:** The saved numerical output for this turn is [predictions-before.csv](predictions-before.csv), covering 6 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

## D05-T02

**User**

我又取得了附件中两个测点的参考试验。请沿用上次确认的公式组合，加入新试验后更新其余测点的预测和区间，并说明变化。

**Agent**

本次沿用上次确认的三式，将本地CIUC参考试验由2条增至4条，更新其余4个测点。**4点的Su中位数及95%预测区间上下限均上移，按kPa计的区间宽度均未缩窄。**例如，D05-P01中位数由32.32升至35.89 kPa，区间由14.97–69.75变为17.53–73.44 kPa；D05-P06中位数由55.20升至61.57 kPa。

采用的关系仍为：

- **Busan净锥阻力式**：\(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)，原研究参照为CKU强度。[E16][E18]
- **超孔压式**：\(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)，要求\(B_q\ge0.2\)。[E32]
- **剪切波速式**：\(S_u=0.021V_s^{1.52}\)，Su用kPa、Vs用m/s，源于14种挪威黏土。[E34]

4条本地CIUC试验用于重新校准各式的对数误差偏差并更新组合权重，目前依次约为31.8%、31.5%、36.7%。这使预测向本地CIUC参照调整，并不意味着CKU、CAUC与CIUC强度天然等同。按本次决策，虽留一评分推荐两式，仍遵照你的要求保留原三式；4条参考的评分不足以证明目标预测性能。本地高质量试验校准也符合文献建议。[E25]

规范主要约束**输入定义、试验条件及本地校准**：采用孔压修正后的\(q_t\)，统一压力单位与基准，并按\(B_q=(u_2-u_0)/(q_t-\sigma_{v0})\)计算。[E5][E7][E8] JTS/T242-2020要求结合土工试验和地区经验确定系数；表7.2.4的经验范围未作为通用硬筛选、截断界限或自动先验。其水运工程适用范围仍需核实。[E1][E2][E4]

应用时须满足正净锥阻力、正分母及不排水贯入条件，核实孔压质量、Vs来源和试样深度对应；若Vs由qt经验推算，应保留串联经验关系的额外不确定性。[E10][E11] 还须核实固结路径、应力历史、加固状态及校准范围外的外推条件，不能默认不同试验参照等值。[E9]

所报区间是**条件于所选关系及对数误差校准与融合模型假设的逐点后验预测区间**。现有4条参考不足以验证95%覆盖率，所供资料也未展开对数误差校准与融合模型细节；新增试验不能据此被解释为精度已获验证或区间必然收窄。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D05-P01 | 35.89 | 17.53–73.44 |
| D05-P03 | 55.75 | 27.24–114.09 |
| D05-P04 | 41.70 | 20.38–85.34 |
| D05-P06 | 61.57 | 30.08–126.00 |

**Supplement editor note:** The saved numerical output for this turn is [predictions-after.csv](predictions-after.csv), covering 4 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
