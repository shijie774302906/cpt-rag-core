# T01: Screening a pore-pressure correlation outside its applicability range

Region: Jiangsu. Site/group: JSG-10.

**Assessment:** Screening a pore-pressure correlation outside its applicability range.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## T01-T01

**User**

这是江苏一个黏土场地（JSG-10）的CPTu测量资料和当地CIUC参考强度试验表。请结合工程规范与研究文献审查各经验公式的适用范围，预测其余测点的不排水抗剪强度Su，提供95%预测区间、结果图、可下载表格及完整依据。需要确认的信息请直接问我。

**Agent**

本次已形成其余 **7个测点、以CIUC为目标的Su预测及逐点95%预测区间**，但结论仍属条件性解释。

- **采用关系**：令 \(q_{net}=q_t-\sigma_{v0}\)、\(B_q=(u_2-u_0)/q_{net}\)。最终组合包括：
  - Busan：\(S_u=q_{net}/(24-19B_q)\)及 \(S_u=(q_t-u_2)/(22-22B_q)\)。[E16]
  - Java更新式：\(S_u=q_{net}/[10.22-3.831\ln(B_q)]\)。[E18]
  - Mayne QU式：\(Q_U=(q_t-u_2)/\sigma'_{v0}\)，\(S_u=q_{net}/(8.2Q_U^{0.3})\)。[E26]

- **预检查排除**：pore-pressure correlation要求 \(B_q\ge0.2\)，11条记录中3条不满足，因此该方法未进入计算；并非删除这些测点。固定系数关系仅作参考；SHANSEP、DSS等关系因缺少OCR及其他必要参数未运行。本次没有“OCR≥2”的排除判定。

- **本地校准与选择**：数值流程利用4个当地CIUC参考试验估计各式的对数误差偏差与组合权重，再按确定性的留一交叉验证（LOO）log-CRPS选择上述四式。这样处理地域和试验模式转移，而不是把CK0U、CAUC或十字板强度直接等同于CIUC；规范也明确Su受试验条件影响。[E8] 但记录匹配不代表转移已获验证，仍须核实试样质量、固结应力、剪切速率和层位代表性。

- **规范的作用**：采用“结合土工试验和当地经验确定参数”的原则；规范Nkt范围未作为通用硬筛选阈值或自动数值先验。[E4][E5] JTS与JTG分别面向水运、公路工程，项目类别未明确，不能据此宣称符合项目适用规范。[E1][E2]

- **应用边界**：须确认贯入完全不排水；低Bq本身不能单独证明部分排水。Java关系不宜直接外推至坚硬黏土；Busan不能混用DMT或加固后系数。[E21][E16] Mayne式须采用与现场孔压条件一致的有效应力；各式还须满足压力单位一致、分母为正及对数定义域等条件。[E27]

**95%区间是给定入选公式及D7假设下的逐点后验预测区间，不是设计值，也不代表已验证的95%覆盖率。** 当前仅4个参考试验，尚不足以确认其覆盖可靠性。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| T01-P01 | 94.04 | 50.29–175.85 |
| T01-P02 | 124.40 | 66.52–232.61 |
| T01-P03 | 69.41 | 37.12–129.80 |
| T01-P04 | 89.61 | 47.92–167.56 |
| T01-P05 | 89.27 | 47.74–166.93 |
| T01-P06 | 140.35 | 75.06–262.45 |
| T01-P07 | 111.03 | 59.38–207.62 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 7 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
