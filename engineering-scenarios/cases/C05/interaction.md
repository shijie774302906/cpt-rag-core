# C05: Independent Jiangsu clay site

Region: Jiangsu. Site/group: JSG-05.

**Assessment:** Independent Jiangsu clay site.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## C05-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

- **采用关系**：经来源筛选及确定性留一交叉验证（LOO，以对数CRPS择优），最终仅选用 **effective-resistance and pore-pressure-ratio correlation**：\(N_{ke}=4.5-10.66\ln(B_q+0.2)\)，\(S_u=(q_t-u_2)/N_{ke}\)。分子不是净锥尖阻力；要求 \(B_q>-0.2\)，且分子、系数均为正。[E30]

- **预检排除**：pore-pressure correlation因45条记录中1条不满足其 \(B_q\ge0.2\) 条件而未运行；SHANSEP、DSS等关系因缺少OCR及相关参数未运行，**不是因OCR≥2被排除**。固定系数或文献均值关系仅保留作参考，未参与变量公式择优。

- **当地校准**：当地同层、邻近CPTu的CIUC配对试验应用于校正公式偏差，并以配对残差刻画预测不确定性；CAUC与CIUC不能直接视为等效，试验边界、固结和剪切条件都会影响强度。[E4][E8] 本次数值输出记录了对数误差偏差参数0.2362，但所供资料没有逐条配对值，故不能据此宣称当地标定及工程验证已获独立核验。

- **规范的作用**：规范支持结合土工试验和地区经验确定关系，而非直接套用统一圆锥系数。[E1][E2] 因此，\(N_{kt}\)经验范围未作为本次\(N_{ke}\)关系的硬筛选；JTG中以比贯入阻力\(p_s\)建立的公式也未直接替代CPTu关系。[E3] 项目类别尚不明确，尤其JTS/T242的水运工程适用范围仍需核对。[E5]

- **结果与边界**：已输出32条记录的CIUC目标强度预测及逐点95%后验预测区间，区间以所选公式和D7假设成立为条件，不是设计取值或整体剖面的同时覆盖区间。完全不排水贯入尚未证实；若确认部分排水或排水颗粒土，应停止受影响记录的不排水强度解释，不能靠统计校准补救。仍需核对分层、结构性、取样质量及试验条件。[E7][E8] 本次没有前次预测值，不能判断数值变化或区间是否收窄。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| C05-P01 | 11.57 | 5.81–23.05 |
| C05-P02 | 20.13 | 10.11–40.09 |
| C05-P03 | 32.09 | 16.11–63.90 |
| C05-P04 | 18.63 | 9.36–37.11 |
| C05-P05 | 54.70 | 27.47–108.93 |
| C05-P06 | 59.23 | 29.74–117.96 |
| C05-P07 | 26.53 | 13.32–52.83 |
| C05-P08 | 32.08 | 16.11–63.88 |
| C05-P09 | 21.13 | 10.61–42.09 |
| C05-P10 | 30.99 | 15.56–61.72 |
| C05-P11 | 20.45 | 10.27–40.72 |
| C05-P12 | 27.50 | 13.81–54.77 |
| C05-P13 | 45.00 | 22.59–89.61 |
| C05-P14 | 31.60 | 15.87–62.94 |
| C05-P15 | 39.21 | 19.69–78.08 |
| C05-P16 | 47.49 | 23.85–94.59 |
| C05-P17 | 21.14 | 10.62–42.11 |
| C05-P18 | 37.29 | 18.72–74.26 |
| C05-P19 | 34.71 | 17.43–69.14 |
| C05-P20 | 67.55 | 33.92–134.53 |
| C05-P21 | 40.95 | 20.56–81.56 |
| C05-P22 | 32.07 | 16.11–63.88 |
| C05-P23 | 30.37 | 15.25–60.48 |
| C05-P24 | 25.24 | 12.67–50.26 |
| C05-P25 | 58.09 | 29.17–115.68 |
| C05-P26 | 55.01 | 27.62–109.56 |
| C05-P27 | 63.93 | 32.10–127.33 |
| C05-P28 | 60.15 | 30.20–119.78 |
| C05-P29 | 49.82 | 25.01–99.21 |
| C05-P30 | 75.78 | 38.05–150.91 |
| C05-P31 | 69.86 | 35.08–139.13 |
| C05-P32 | 182.23 | 91.50–362.92 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 32 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
