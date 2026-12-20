# C08: Canadian clay with source-reported equivalent strength

Region: Canada. Site/group: C6G-04.

**Assessment:** Canadian clay with source-reported equivalent strength.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## C08-T01

**User**

这是加拿大一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

已完成15条目标记录的Su估计及95%预测区间，具体数值见界面。主要依据与限制如下：

- **采用关系**：DSS stress-history correlation：\(s_{u,DSS}=0.22\sigma'_{v0}OCR^{0.8}\)，保留原文系数0.22。[E11] normalized effective-resistance correlation：\(Q_U=(q_t-u_2)/\sigma'_{v0}\)、\(N_{kt}=8.2Q_U^{0.3}\)，再由净锥阻力除以\(N_{kt}\)求Su；其原始强度基准为CAUC，而非已核实的CIUC。[E7]
- **本地校准与选择**：利用6条参考强度记录校准各关系的对数误差偏差，以确定性留一法的log-CRPS选择组合；最终权重约为50.7%和49.3%。这是对场地及剪切模式转移的条件性校准，不能据此认定DSS、CAUC与CIUC等同。规范也强调采用邻近取样的室内强度试验校准原位相关关系。[E1][E4]
- **预检查排除**：多种Bq类关系因21条中19条输入无效而未运行； supplied记录未给出具体触发阈值，不能断言均因\(B_q<0.2\)。Mesri stress-history correlation因全部记录不满足其\(OCR<2\)条件而排除；另排除了缺少Fr、Vs、SHANSEP或CSSM参数的关系，固定系数关系仅作参考。
- **规范的作用**：用于约束试验模式、适用性及项目校准要求，而非直接指定预测值。[E1][E2][E5] Caltrans关于\(N_{kt}<14\)需项目校准的指导，未被当作通用淘汰阈值或数值先验；这些资料也未确立加拿大项目适用的辖区要求。[E3]
- **应用条件**：须确认完全不排水贯入、DSS stress-history correlation所需的非裂隙土条件，以及有效应力、OCR与孔压状态的一致性；还需核实参考试验程序、样品质量及空间／深度配对。当前目标仍为“来源报告的CIUC等效强度”。95%区间是给定入选公式和D7假设下的**逐点后验预测区间**，其实际覆盖率尚未由本地证据验证，不应直接视为设计取值。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| C08-P01 | 41.95 | 22.85–77.04 |
| C08-P02 | 35.80 | 19.50–65.75 |
| C08-P03 | 35.68 | 19.43–65.53 |
| C08-P04 | 34.46 | 18.77–63.28 |
| C08-P05 | 35.22 | 19.18–64.68 |
| C08-P06 | 39.54 | 21.53–72.61 |
| C08-P07 | 40.32 | 21.96–74.05 |
| C08-P08 | 41.33 | 22.51–75.89 |
| C08-P09 | 47.16 | 25.68–86.60 |
| C08-P10 | 44.64 | 24.31–81.97 |
| C08-P11 | 49.11 | 26.74–90.18 |
| C08-P12 | 53.59 | 29.18–98.41 |
| C08-P13 | 52.12 | 28.38–95.70 |
| C08-P14 | 53.90 | 29.35–98.97 |
| C08-P15 | 60.21 | 32.79–110.57 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 15 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
