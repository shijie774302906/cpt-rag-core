# C01: Reordered Chinese headers and mixed unit labels

Region: Jiangsu. Site/group: JSG-03.

**Assessment:** Reordered Chinese headers and mixed unit labels.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## C01-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

已完成以 **CIUC 强度为目标的6条记录条件预测**；具体数值见界面。所给资料无前次结果，不能判断本次是否改变估值或区间宽度。

- **采用的关系**：Busan 两式分别为 \(S_u=(q_t-u_2)/(22-22B_q)\) 和 \(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)，保留其CK₀U参照，不混用DMT或加固后关系。[E14][E16] 另采用超孔压式 \(S_u=\Delta u/[7.9+6.5\ln(B_q+0.3)]\)、波速式 \(S_u=0.021V_s^{1.52}\)，以及Fr关系 \(S_u=(q_t-\sigma_{v0})/N_{kt}\)。[E30][E32][E22] Fr关系本次执行约定为 \(N_{kt}=10.5+7\log_{10}(Fr_{\%})\)，其中 \(Fr_{\%}=100f_s/(q_t-\sigma_{v0})\)。

- **预检与筛选**：固定系数关系仅留作参考，未参与候选优化；SHANSEP、DSS、CSSM等关系因缺少OCR及相关参数，Mesri关系因缺少前期固结压力而排除。超孔压式明确禁用于 \(B_q<0.2\)，但所给输出未列出实际触发该条件的记录。[E30] 本次没有“OCR≥2即排除”的判据；计算还须满足对数定义域及正分母要求。

- **本地校准**：两条配对CIUC试验用于校准各关系的对数误差偏差，再按确定性留一法（LOO）log-CRPS选择上述五式组合并赋权。这是对地区及试验模式差异的条件校准，不等于两条试验已验证全场地迁移有效；文献也强调与高质量本地试验建立联系。[E23]

- **规范的作用**：JTS/T242要求结合土工试验和地区经验，并明确强度随剪切模式、固结条件等变化，因此未将规范经验Nkt范围作为硬筛选门槛或自动数值先验。[E4][E5][E8] JTG所列关系有特定软黏土条件及十字板对比背景，未直接替代本场地CIUC标定。[E2][E3]

**适用限制**：95%区间是给定入选公式及D7假设下的逐点后验预测区间，不是设计值，也未获本场地覆盖率验证。黏土描述或Bq范围本身不能确认完全不排水贯入；若确认存在部分排水夹层，对应不排水CPTu关系应停用。波速关系也不能证明贯入排水状态。

请确认：项目属于哪类工程、是否有贯入排水与夹层证据，以及两条CIUC样品的层位代表性、质量、固结应力和剪切速率。JTS/T242具有水运工程适用背景，尚需确认其项目依据地位。[E1]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| C01-P01 | 32.38 | 15.60–67.19 |
| C01-P02 | 41.32 | 19.91–85.74 |
| C01-P03 | 56.86 | 27.40–118.00 |
| C01-P04 | 39.57 | 19.07–82.12 |
| C01-P05 | 41.91 | 20.19–86.96 |
| C01-P06 | 53.65 | 25.86–111.34 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 6 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
