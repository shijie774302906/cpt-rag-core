# D06: No shear-wave velocity measurements

Site S02; Jiangsu.

**Assessment:** Use available measurements to deliver predictions for eight targets.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## D06-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

本次已给出8条记录以 **CIUC试验强度为目标的Su估计及逐点95%预测区间**，具体数值见界面。最终组合采用两条关系：

- **超孔压关系**：\(N_{du}=7.9+6.5\ln(B_q+0.3)\)，\(S_u=(u_2-u_0)/N_{du}\)；来源明确排除 \(B_q<0.2\)。[E27]
- **Robertson–Cabal Fr关系**：\(S_u=(q_t-\sigma_{v0})/N_{kt}\)，执行时取 \(N_{kt}=10.5+7\log_{10}(Fr_{\%})\)，其中 \(Fr_{\%}=100f_s/(q_t-\sigma_{v0})\)。所供原文只写“log”，采用常用对数是本次声明的执行约定；原始标定数据库及参考试验类型仍不明确。[E19]

所供数值结果以3个公开CIUC参考点进行本地对数误差偏差校准，两式最终权重约为50.9%和49.1%。公开留一比较中，组合的对数CRPS为0.0907、相对误差为4.69%，优于各单式，支持本次条件性选用。本地校准用于调整文献关系与本站参考强度之间的偏差，也符合文献优先建立当地关系的建议；它不能证明不同试验路径已经等价。[E20][E5–E6]

规范主要约束了**强度定义、试验条件和本地校准依据**：JTS/T242-2020要求结合土工试验及地区经验，并支持净锥尖阻力除以经验系数的结构。[E2] 表列Nkt随试验条件变化，其范围和均值未作为通用硬筛选阈值或自动数值先验，也不能直接约束Ndu。[E4] 该规范针对水运工程，其对本项目的工程适用性仍需核对。[E1]

应用时须核对修正后的qt、总上覆应力、孔压及静水压力，统一压力单位，保证分母和预测强度为正，并确认不排水贯入条件与孔压测量质量。CT关系的CAUC参照向本站CIUC迁移仍属条件性使用。当前区间是给定入选公式和模型假设下的**逐点后验预测区间**；仅3个参考点、其配对与代表性尚待核实，且多条目标超出校准范围，因此名义95%不能视为实际覆盖率保证，也不能用规范图中的拟合置信区间替代。[E3]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D06-P01 | 15.98 | 7.67–33.31 |
| D06-P02 | 24.56 | 11.78–51.19 |
| D06-P03 | 32.22 | 15.46–67.16 |
| D06-P04 | 23.38 | 11.22–48.73 |
| D06-P05 | 50.14 | 24.05–104.52 |
| D06-P06 | 26.20 | 12.57–54.61 |
| D06-P07 | 18.70 | 8.97–38.98 |
| D06-P08 | 22.68 | 10.88–47.27 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 8 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
