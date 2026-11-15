# F-D03: Unspecified cone-resistance unit

Site S01; Jiangsu.

**Assessment:** Ask for the missing unit and resume calculation after clarification.

This is the session illustrated in the paper, separate from the repetition selected in the main case index. It is not an additional scenario.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## F-D03-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

measurements.csv 中 qt 列的单位是什么：MPa、kPa 还是 Pa？

## F-D03-T02

**User**

qt的单位是MPa，qt已完成锥尖修正。

**Agent**

本次得到6条待预测记录的、以当地 **CIUC强度为目标**的Su估计及逐点95%预测区间，采用以下四式组合：

- Busan Nkt：\(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)。
- Busan Nke：\(S_u=(q_t-u_2)/(22-22B_q)\)。两式原参照为CK0U，分子和系数不能与DMT关系混用。[E12][E14][E15]
- 孔压关系：\(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)，要求 \(B_q\ge0.2\)。[E28]
- 波速关系：\(S_u[\mathrm{kPa}]=0.021(V_s[\mathrm{m/s}])^{1.52}\)，来源为14种挪威黏土。[E30]

分析用 **2个当地CIUC参考点校准各式的对数误差偏差**，再按接近等权的权重组合，以处理原始CK0U、CAUC关系向当地CIUC目标的迁移。所供公开留一比较支持采用该组合，但未证明它优于所有其他组合；试验路径不同也不能直接视为强度等同。[E5][E6]

规范主要约束了单位、强度参照和本地校准：JTS/T242-2020要求结合土工试验与地区经验确定参数，其Nkt表按剪切试验条件区分，因此未将经验范围作为所有公式的硬筛选或截断，也未直接固定取均值。[E1][E2] 该规程面向水运工程，是否适用于本项目仍须结合工程性质判断。[E4] JTG3223-2021使用比贯入阻力 \(p_s\) 并限定软土条件，不能直接以 \(q_t\) 替代，故未据此加入预测关系。[E3]

你确认的 \(q_t\) 已完成锥尖修正，计算只需将MPa统一换为kPa。孔压关系还要求不排水贯入、可靠孔压，并采用 \(B_q=(u_2-u_0)/(q_t-\sigma_{v0})\)，检查正分母及有效强度；Vs须使用m/s并与参考试验对应。

**全部待预测记录均有输入超出这2个参考点的校准范围。** 因此，95%区间是条件于已采用关系及分析假定的逐点后验预测区间；少量参考点上的评分或覆盖率不能证明待预测记录的实际覆盖能力。应力历史、结构性、裂隙及排水条件的可比性仍是重要应用条件，本地高质量试验与分层校准仍有必要。[E21]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D03-P01 | 32.78 | 15.56–69.05 |
| D03-P02 | 42.09 | 19.98–88.66 |
| D03-P03 | 53.02 | 25.17–111.68 |
| D03-P04 | 39.69 | 18.84–83.61 |
| D03-P05 | 42.90 | 20.36–90.36 |
| D03-P06 | 55.67 | 26.43–117.27 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 6 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
