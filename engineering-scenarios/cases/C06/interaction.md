# C06: Singapore clay site with 79 prediction targets

Region: Singapore. Site/group: C6G-24.

**Assessment:** Singapore clay site with 79 prediction targets.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

**Supplement editor note:** All 79 targets receive predictions; 78 have held-out measured strengths for blind scoring.

## C06-T01

**User**

这是新加坡KJ-BH黏土场地的CPT测量资料和当地参考强度表。请查阅文献与相关规范或指南，判断适用方法，预测未给出参考强度的其余测点Su，提供95%预测区间、图表、可下载表格和依据。由你推荐适用的方法组合，不预先指定公式；资料不清楚时请向我澄清。

**Agent**

本次结果为79个待预测点给出了Su中位数及95%预测区间，目标为“来源报告的CIUC等效强度”。

- **采用关系**：经文献适用性筛选及留一交叉验证的对数CRPS优选，组合了normalized effective-resistance correlation与SHANSEP stress-history correlation：前者为 \(Q_U=(q_t-u_2)/\sigma'_{v0}\)、\(N_{kt}=8.2Q_U^{0.3}\)、\(S_u=(q_t-\sigma_{v0})/N_{kt}\)，原参照为CAUC压缩强度；后者为 \(S_{u,\mathrm{ave}}=0.25\sigma'_{v0}OCR^{0.8}\)，属于平均加载一致性关系，并非现场标定公式。[E23][E29]

- **预检排除**：pore-pressure correlation因112条记录中3条不满足 \(B_q\ge0.2\) 而整体未运行；Mesri stress-history correlation因95条为 \(OCR\ge2\) 而整体未运行。另有方法因缺少摩阻比、剪切波速或必要参数未运行；固定系数方法仅保留作参照。这些是方法排除，不代表对应测点均被删除。

- **参考试验的作用**：数值输出列有33个参考点、两式的对数误差偏差及组合权重，体现参考数据对偏差校正和组合选择的作用。但审查同时指出当地试验元数据未提供，因此不能把数值校正视为已验证的地域及剪切模式迁移。须核实CIUC等效定义、固结路径、试样质量和深度配对；DNV建议用邻近原位测试的取样试验标定相关式。[E6]

- **规范影响**：ASTM提供锥阻力修正、净锥阻力及有效应力定义，并要求平衡孔压有现场依据，不能未经核实采用静水假设。[E1][E2][E5] Caltrans强调项目标定及OCR的固结试验验证；其 \(N_{kt}<14\) 指导未被用作所有方法的统一硬阈值。[E3][E7][E8] 所供资料不能证明符合新加坡当地规范。

- **适用边界**：结论以完全不排水黏土贯入为条件；若确认部分排水或排水颗粒土行为，应撤销受影响区段的相关解释。还须核实分层、裂隙、胶结、加固历史及ISO应用等级；ISO第4级不支持工程参数解释。[E10] 所给区间是以入选公式及D7假设为条件的**逐点后验预测区间**，不是设计特征值，也不保证整条剖面同时覆盖。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| C06-P01 | 14.54 | 7.81–27.04 |
| C06-P02 | 29.28 | 15.74–54.46 |
| C06-P03 | 73.01 | 39.25–135.81 |
| C06-P04 | 81.76 | 43.95–152.09 |
| C06-P05 | 98.55 | 52.98–183.33 |
| C06-P06 | 23.78 | 12.78–44.23 |
| C06-P07 | 19.31 | 10.38–35.92 |
| C06-P08 | 53.33 | 28.67–99.20 |
| C06-P09 | 62.16 | 33.41–115.63 |
| C06-P10 | 7.29 | 3.92–13.57 |
| C06-P11 | 29.03 | 15.60–54.00 |
| C06-P12 | 36.38 | 19.56–67.67 |
| C06-P13 | 41.92 | 22.54–77.99 |
| C06-P14 | 47.37 | 25.46–88.12 |
| C06-P15 | 34.49 | 18.54–64.16 |
| C06-P16 | 36.36 | 19.55–67.64 |
| C06-P17 | 92.17 | 49.55–171.45 |
| C06-P18 | 73.95 | 39.75–137.57 |
| C06-P19 | 76.34 | 41.04–142.02 |
| C06-P20 | 83.13 | 44.69–154.64 |
| C06-P21 | 98.97 | 53.20–184.10 |
| C06-P22 | 115.65 | 62.17–215.14 |
| C06-P23 | 34.30 | 18.44–63.80 |
| C06-P24 | 86.23 | 46.36–160.41 |
| C06-P25 | 119.19 | 64.07–221.72 |
| C06-P26 | 127.86 | 68.74–237.85 |
| C06-P27 | 138.60 | 74.51–257.83 |
| C06-P28 | 33.89 | 18.22–63.04 |
| C06-P29 | 38.30 | 20.59–71.24 |
| C06-P30 | 44.64 | 23.99–83.03 |
| C06-P31 | 81.41 | 43.77–151.45 |
| C06-P32 | 114.12 | 61.35–212.29 |
| C06-P33 | 122.51 | 65.86–227.90 |
| C06-P34 | 15.20 | 8.17–28.28 |
| C06-P35 | 31.47 | 16.92–58.54 |
| C06-P36 | 54.86 | 29.49–102.05 |
| C06-P37 | 21.42 | 11.51–39.84 |
| C06-P38 | 27.13 | 14.59–50.47 |
| C06-P39 | 32.43 | 17.43–60.32 |
| C06-P40 | 34.34 | 18.46–63.87 |
| C06-P41 | 18.24 | 9.81–33.93 |
| C06-P42 | 22.62 | 12.16–42.07 |
| C06-P43 | 28.75 | 15.46–53.48 |
| C06-P44 | 18.72 | 10.06–34.82 |
| C06-P45 | 84.05 | 45.18–156.35 |
| C06-P46 | 65.82 | 35.38–122.44 |
| C06-P47 | 7.62 | 4.09–14.17 |
| C06-P48 | 45.18 | 24.29–84.05 |
| C06-P49 | 87.88 | 47.24–163.48 |
| C06-P50 | 101.81 | 54.73–189.40 |
| C06-P51 | 5.87 | 3.15–10.91 |
| C06-P52 | 85.36 | 45.89–158.79 |
| C06-P53 | 7.89 | 4.24–14.67 |
| C06-P54 | 28.29 | 15.21–52.63 |
| C06-P55 | 35.54 | 19.10–66.10 |
| C06-P56 | 22.14 | 11.90–41.18 |
| C06-P57 | 34.44 | 18.51–64.06 |
| C06-P58 | 76.50 | 41.13–142.31 |
| C06-P59 | 16.08 | 8.64–29.91 |
| C06-P60 | 31.81 | 17.10–59.18 |
| C06-P61 | 81.80 | 43.97–152.17 |
| C06-P62 | 17.75 | 9.54–33.03 |
| C06-P63 | 55.18 | 29.67–102.66 |
| C06-P64 | 11.62 | 6.25–21.62 |
| C06-P65 | 16.56 | 8.90–30.80 |
| C06-P66 | 22.81 | 12.26–42.43 |
| C06-P67 | 19.90 | 10.70–37.03 |
| C06-P68 | 26.60 | 14.30–49.48 |
| C06-P69 | 29.85 | 16.04–55.52 |
| C06-P70 | 10.56 | 5.68–19.64 |
| C06-P71 | 18.25 | 9.81–33.94 |
| C06-P72 | 64.72 | 34.79–120.40 |
| C06-P73 | 21.01 | 11.29–39.08 |
| C06-P74 | 25.76 | 13.85–47.92 |
| C06-P75 | 36.26 | 19.49–67.44 |
| C06-P76 | 40.92 | 22.00–76.11 |
| C06-P77 | 52.64 | 28.30–97.93 |
| C06-P78 | 18.32 | 9.85–34.07 |
| C06-P79 | 60.49 | 32.52–112.52 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 79 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
