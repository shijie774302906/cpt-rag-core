# C09: Reference-strength test-type clarification

Region: Singapore. Site/group: C6G-25.

**Assessment:** Reference-strength test-type clarification.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## C09-T01

**User**

这是新加坡Norfolk Road黏土场地的CPT测量资料和当地参考强度表。请查阅文献与相关规范或指南，判断适用方法，预测未给出参考强度的其余测点Su，提供95%预测区间、图表、可下载表格和依据。由你推荐适用的方法组合，不预先指定公式；资料不清楚时请向我澄清。

**Agent**

参考强度表中的 su_kpa 来自哪种试验（如 CIUC、DSS、现场十字板，或其他试验）？若来源仅注明“等效 CIUC”，请保留该原始表述及其限定条件。

## C09-T02

**User**

参考强度沿用原数据库的SOURCE_REPORTED_CIUC_EQUIVALENT标识，即数据库整理的CIUC等效强度。请保留这一来源限定，并据此继续分析。

**Agent**

已完成对其余10个测点的条件性Su预测，目标保留为 **SOURCE_REPORTED_CIUC_EQUIVALENT（数据库整理的CIUC等效强度）**，不视为已确认的直接CIUC试验。

- **采用关系**：令 \(q_{net}=q_t-\sigma_{v0}\)、\(B_q=(u_2-u_0)/q_{net}\)，两式均以 \(Su=q_{net}/N_{kt}\) 求强度：Java更新式 \(N_{kt}=10.22-3.831\ln B_q\)；Mayne–Peuchen式 \(N_{kt}=10.5-4.6\ln(B_q+0.1)\)。对数均为自然对数。[E7][E14]
- **当地校准与组合**：利用3个当地参考强度估计各式的对数误差偏差，再通过确定性留一交叉验证的log-CRPS选择组合，最终两式权重约各半。这是向当地目标强度的校准，并非证明不同试验模式等效；Java新增数据采用CU与十字板，相关文献也包含CAUC参考。[E17][E9]
- **预检筛选**：缺少 \(q_e\)、\(F_r\)、\(V_s\) 或所需模型参数的方法未进入计算；固定系数方法仅保留为参照。pore-pressure correlation要求排除 \(B_q<0.2\)，Mesri stress-history correlation要求 \(OCR<2\)。本次记录未显示因这两项门槛发生排除，所供OCR为1.0–1.462；这些候选获准不等于最终入选。[E18][E20]
- **规范的作用**：DNV支持用邻近取样试验校准CPT强度关系；Caltrans的典型 \(N_{kt}\) 范围未被当作跨方法硬筛选条件或自动先验。[E1][E2] ISO应用等级限制工程参数解释，当前尚缺等级及测量质量证明，亦不能据这些资料宣称符合新加坡当地规范。[E4][E5]
- **适用边界与区间**：须确认细粒黏土及完全不排水贯入；若证实部分排水或排水行为，受影响区段不得使用这些不排水关系。裂隙、结构性和硬度仍待核实，尤其Java研究不能直接验证硬黏土应用，Mayne–Peuchen对裂隙黏土要求谨慎。[E17][E9] UI所列95%区间是以已准入公式和既定假设为条件的**逐点后验预测区间**，不是同时覆盖带或设计值，也不代表已经独立验证其覆盖率。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| C09-P01 | 15.54 | 7.14–33.82 |
| C09-P02 | 18.31 | 8.42–39.84 |
| C09-P03 | 24.20 | 11.12–52.65 |
| C09-P04 | 25.41 | 11.68–55.28 |
| C09-P05 | 26.17 | 12.03–56.93 |
| C09-P06 | 25.64 | 11.78–55.78 |
| C09-P07 | 51.07 | 23.47–111.11 |
| C09-P08 | 59.96 | 27.56–130.47 |
| C09-P09 | 58.64 | 26.95–127.58 |
| C09-P10 | 63.18 | 29.04–137.47 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 10 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
