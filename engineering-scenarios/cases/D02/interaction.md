# D02: Equivalent input representation

Site S01; Jiangsu.

**Assessment:** Interpret equivalent field names and units, and deliver six predictions.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

**Supplement editor note:** D02 uses the same physical measurements and reference strengths as D01, with reordered columns, Chinese field aliases and cone resistance expressed in kPa instead of MPa (1 MPa = 1,000 kPa). The retained evaluation checked that the normalized records match. Raw input tables are not supplied here, so that check is reported rather than independently reproducible from this package. The two sessions may select different final methods.

## D02-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

本轮结果以当地 **CIUC 不排水抗剪强度**为目标，为6条记录给出中位数及95%预测区间，数值见界面。最终组合使用五条关系：

- **Busan 两式**：\(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)；\(S_u=(q_t-u_2)/(22-22B_q)\)。两者原参照为 CK0U，不能混用 DMT 系数。[E16][E18]
- **超孔压关系**：\(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)，要求 \(B_q\ge0.2\)。[E32]
- **剪切波速关系**：\(S_u=0.021V_s^{1.52}\)，强度用 kPa、波速用 m/s；来源为14种挪威黏土。[E34]
- **Robertson–Cabal 摩阻比关系**：\(S_u=q_{\rm net}/[10.5+7\log_{10}(F_r)]\)，其中 \(F_r=100f_s/q_{\rm net}\)。本轮明确采用常用对数；所供原文仅写“log”，原始标定总体和参照试验仍不明确。[E24]

当地仅有 **2组 CIUC 参考**，用于各式的对数误差偏差校准和加权组合；所供留一比较支持该组合优于最佳单式，但不足以确认目标记录上的表现或95%覆盖率。采用当地试验校准也符合文献建议。[E25]

规范主要约束参数定义和校准依据：\(q_t\)应经孔压修正，\(q_{\rm net}=q_t-\sigma_{v0}\)与\(q_e=q_t-u_2\)必须区分。[E3][E8] JTS/T242-2020要求结合当地经验与土工试验，其经验系数按剪切试验条件区分，本轮未将表列范围作为统一硬筛选或自动先验；该规程的水运工程适用范围也需核实。[E1][E2][E7]

应用仍须满足黏土不排水贯入、孔压测量可靠、单位一致及各式正分子、正系数等条件，并核实样品质量、固结条件和试验与触探的空间深度对应。**六条目标均存在输入超出校准边际范围的外推**；所给区间是条件于所选关系及既定假设的逐点后验预测区间，不能直接视为设计取值。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D02-P01 | 32.38 | 15.60–67.19 |
| D02-P02 | 41.32 | 19.91–85.74 |
| D02-P03 | 56.86 | 27.40–118.00 |
| D02-P04 | 39.57 | 19.07–82.12 |
| D02-P05 | 41.91 | 20.19–86.96 |
| D02-P06 | 53.65 | 25.86–111.34 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 6 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
