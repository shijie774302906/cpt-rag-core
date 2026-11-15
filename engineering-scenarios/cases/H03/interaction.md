# H03: Clarification of reference-strength identity

Site S06; Canada.

**Assessment:** Clarify the database strength designation, then deliver 15 predictions.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## H03-T01

**User**

这是加拿大一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

参考表中的 source_reported_CIUC_equivalent 是来源报告给出的 CIUC 等效强度吗？请说明原始强度试验类型，以及报告对等效依据和适用条件的说明，以便判断这些参考值能否用于校准及解释预测区间。

## H03-T02

**User**

参考强度沿用原资料的source_reported_CIUC_equivalent标识。这是原数据库整理的CIUC等效值。

**Agent**

已完成其余15条记录的Su估计，目标沿用原数据库的 **source_reported_CIUC_equivalent** 标识；该标识本身尚不能证明原始试验及等效转换已得到核实。

本轮实际采用两条关系：

- **DSS应力历史关系**：\(s_{u,DSS}=0.22\sigma'_{v0}OCR^{0.8}\)，保留来源中的0.22系数。[E27]
- **归一化有效锥阻关系**：\(Q_U=(q_t-u_2)/\sigma'_{v0}\)、\(N_{kt}=8.2Q_U^{0.3}\)，再以 \(s_u=(q_t-\sigma_{v0})/N_{kt}\) 求强度，其原始参照为CAUC。[E21][E22]

分析以6个公开参考点校准两式的对数误差偏差，并按约50.7%和49.3%的权重组合，以处理DSS、CAUC与目标CIUC等效值之间的场地差异。留一比较中，组合的CRPS_log为0.0914，优于两条单式的0.1003和0.1045，支持本轮保留组合；这仍只是小样本校准证据。

规范用于约束孔压修正、总应力与有效应力定义，并支持结合当地试验确定经验关系。[E1][E2][E5] 不同剪切模式、固结路径和速率会产生不同Su，因此未将各类试验强度直接等同，也未把规范中的地区性\(N_{kt}\)范围设为加拿大场地的通用硬界限。[E3][E6][E7][E8]

应用仍须确认黏土完整性、不排水条件、应力历史及结构性；QU关系要求正有效应力、正QU和一致压力单位，实际有效应力不能擅自用静水假设替代。界面的95%区间是**给定所选关系及本轮假设的逐点后验预测区间**；6点留一覆盖率100%不代表新记录或校准范围外也能达到该覆盖率。本次补充明确了参考值标签；未提供更新前预测，无法判断数值变化或区间是否收窄。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| H03-P01 | 41.95 | 22.85–77.04 |
| H03-P02 | 35.80 | 19.50–65.75 |
| H03-P03 | 35.68 | 19.43–65.53 |
| H03-P04 | 34.46 | 18.77–63.28 |
| H03-P05 | 35.22 | 19.18–64.68 |
| H03-P06 | 39.54 | 21.53–72.61 |
| H03-P07 | 40.32 | 21.96–74.05 |
| H03-P08 | 41.33 | 22.51–75.89 |
| H03-P09 | 47.16 | 25.68–86.60 |
| H03-P10 | 44.64 | 24.31–81.97 |
| H03-P11 | 49.11 | 26.74–90.18 |
| H03-P12 | 53.59 | 29.18–98.41 |
| H03-P13 | 52.12 | 28.38–95.70 |
| H03-P14 | 53.90 | 29.35–98.97 |
| H03-P15 | 60.21 | 32.79–110.57 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 15 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
