# H04: Clarification of reference-strength identity

Site S07; Brazil.

**Assessment:** Clarify the database strength designation, then deliver ten predictions.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## H04-T01

**User**

这是巴西一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

参考表中4条“三轴”强度对应哪种具体试验类型（固结方式、剪切排水条件、压缩或伸长）？若全部相同，请给出统一类型，例如 CIUC；若不同，请按 record_id 说明。

## H04-T02

**User**

参考强度沿用原资料的source_reported_CIUC_equivalent标识。这是原数据库整理的CIUC等效值。

**Agent**

本次使用4条本地参考强度校准，完成了其余10条记录的Su预测。参考标签保留为 **source_reported_CIUC_equivalent（原数据库报告的CIUC等效值）**，不将其认定为已确认的直接CIUC试验结果。

最终仅采用 **DSS应力历史关系**：
\[
s_{u,\mathrm{DSS}}=0.22\,\sigma'_{v0}\,\mathrm{OCR}^{0.8}
\]
保留原文系数0.22。[E26] 通过本地参考强度校准其对数误差偏差，使DSS关系条件性地用于该目标标签。所供决策显示，它在4条参考的留一比较中，综合评分、相对误差和区间宽度均优于归一化有效锥阻关系，因此未采用多公式加权；后者的来源基准为CAUC，也不能直接等同于本场地参考标签。[E20]

规范主要影响了**本地校准和试验条件区分**：JTS/T242-2020要求结合土工试验与地区经验，并明确Su随剪切、固结等条件变化。[E1][E2][E4] 其Nkt经验范围未被用作DSS关系的通用过滤条件或自动数值先验，也不能据此认定巴西场地符合该规范。[E3]

应用仍以不排水、完整黏土、有效上覆应力及OCR定义可靠为条件；应力和Su采用kPa，OCR须为正且无量纲。已确认裂隙时，不能直接沿用当前未折减关系。输出的95%区间是给定公式及对数误差校准与融合模型假设下、采用对数t分布的**逐点后验预测区间**，不代表整条剖面的同时覆盖；4条参考的比较也未证明实际达到95%覆盖率。此次明确了参考标签，但未提供更新前预测值，无法判断预测值或区间发生了何种数值变化。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| H04-P01 | 9.97 | 3.83–25.92 |
| H04-P02 | 9.61 | 3.70–25.00 |
| H04-P03 | 11.09 | 4.26–28.83 |
| H04-P04 | 9.81 | 3.77–25.51 |
| H04-P05 | 13.32 | 5.12–34.64 |
| H04-P06 | 12.65 | 4.86–32.90 |
| H04-P07 | 13.50 | 5.19–35.11 |
| H04-P08 | 15.63 | 6.01–40.64 |
| H04-P09 | 20.52 | 7.89–53.36 |
| H04-P10 | 29.95 | 11.51–77.88 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 10 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
