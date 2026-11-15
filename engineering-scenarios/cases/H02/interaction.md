# H02: Su estimation from supplied site records

Site S05; Hong Kong.

**Assessment:** Deliver predictions for 18 target points.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## H02-T01

**User**

这是香港一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

本次依据7条公开参考强度，完成了18条待估记录的Su及逐点95%预测区间估计。目标仍保留原标签 **source_reported_CIUC_equivalent（来源报告的CIUC等效强度）**；不能直接认定其与CIUC或CAUC相同，规范也明确指出Su受固结条件、剪切模式及应力状态影响。[E5][E6]

实际采用单一 **归一化有效锥阻关系** 关系：
\[
Q_U=(q_t-u_2)/\sigma'_{v0},\qquad
N_{kt}=8.2Q_U^{0.3},\qquad
S_u=(q_t-\sigma_{v0})/N_{kt}.
\]
文献明确其参考试验为K₀固结不排水三轴压缩（CAUC）。[E21][E22] 本地参考用于对数尺度的偏差校准，并通过留一比较选择方法：该关系的CRPS_log较低，但ARE略高，因此保留单方法；现有证据尚未显示组合能够改善预测。其他获准进入候选审查的关系并未用于最终结果。

**规范主要约束参数定义、单位和参考试验解释。** JTS/T 242—2020区分净锥阻 \(q_t-\sigma_{v0}\) 与有效锥阻 \(q_t-u_2\)，本关系分别将二者用于Su分子和QU计算，不能混用。[E1] 规范还规定有效上覆应力的基本定义，并要求Nkt结合土工试验与地区经验确定；表列范围未被作为通用硬筛选阈值或自动数值先验。[E2][E4]

应用须保证压力单位一致、使用孔压修正后的qt，且净锥阻、有效上覆应力及QU为正。欠固结层的有效应力定义仍需澄清，不能未经核实以静水假设替代；不排水贯入条件、孔压质量，以及香港土层的应力历史、结构性和灵敏度仍是迁移限制，超出本地校准输入范围时应标明外推。当前区间由对数t预测分布表达，是**以所选关系及校准假设为条件的逐点后验预测区间**；7条参考及留一评分尚不能证明95%覆盖率，也不能用来源回归置信区间代替。[E7]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| H02-P01 | 51.62 | 21.47–124.08 |
| H02-P02 | 81.74 | 34.00–196.48 |
| H02-P03 | 66.55 | 27.69–159.98 |
| H02-P04 | 62.83 | 26.14–151.02 |
| H02-P05 | 70.72 | 29.42–170.00 |
| H02-P06 | 51.32 | 21.35–123.35 |
| H02-P07 | 53.82 | 22.39–129.37 |
| H02-P08 | 60.19 | 25.04–144.68 |
| H02-P09 | 66.61 | 27.71–160.13 |
| H02-P10 | 90.54 | 37.66–217.64 |
| H02-P11 | 99.35 | 41.33–238.83 |
| H02-P12 | 76.59 | 31.86–184.11 |
| H02-P13 | 83.35 | 34.68–200.37 |
| H02-P14 | 89.70 | 37.32–215.62 |
| H02-P15 | 100.88 | 41.97–242.50 |
| H02-P16 | 61.44 | 25.56–147.70 |
| H02-P17 | 65.61 | 27.29–157.71 |
| H02-P18 | 76.82 | 31.96–184.65 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 18 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
