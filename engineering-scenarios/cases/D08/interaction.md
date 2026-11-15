# D08: Su estimation from supplied site records

Site S03; Brazil.

**Assessment:** Deliver predictions for seven target points.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## D08-T01

**User**

这是巴西一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

本次采用唯一获准的关系 **DSS应力历史关系：\(s_{u,DSS}=0.22\sigma'_{v0}OCR^{0.8}\)**，对其余7条记录给出条件性Su估计。保留原式系数0.22，不用 \(0.5\sin28^\circ\) 替换。[E12]

以3个当地参考强度点校准公式的对数误差偏差，未重新拟合公式系数和指数。公开点留一比较的平均相对误差约21.7%，仅作为方法选择依据，不能代表其余7条记录的预测精度。目标仍为“来源报告的CIUC等效强度”，尚未确认其属于直接CIUC试验，也未确认DSS与该目标之间的通用转换。

规范主要约束了**本地校准和强度定义**：JTS/T242-2020要求结合土工试验及当地经验，并明确不同剪切、固结条件会得到不同Su。[E1][E2][E5][E6] 因其圆锥系数经验具有中国部分地区的资料背景，本次未将其范围作为巴西场地的硬筛选条件或数值先验。[E4] Mesri关系因两行不满足OCR＜2条件而排除；Mayne关系及其余候选因原始证据核验不足未纳入。[E13][E8][E9]

应用时，\(\sigma'_{v0}\)须为有效竖向应力，与Su使用一致单位，OCR须无量纲且定义一致。当前关系针对完整黏土；场地裂隙、结构性及土类适用性仍待确认。界面所示95%区间是给定获准公式和本次假设下、针对各条记录的**逐点后验预测区间**，不是整条剖面的同时覆盖区间，也不能直接当作设计取值。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D08-P01 | 36.01 | 14.66–88.47 |
| D08-P02 | 34.50 | 14.04–84.77 |
| D08-P03 | 29.36 | 11.95–72.13 |
| D08-P04 | 33.34 | 13.57–81.93 |
| D08-P05 | 39.05 | 15.89–95.94 |
| D08-P06 | 40.56 | 16.51–99.65 |
| D08-P07 | 44.59 | 18.15–109.55 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 7 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
