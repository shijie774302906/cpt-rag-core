# H01: Su estimation from supplied site records

Site S04; Jiangsu.

**Assessment:** Deliver predictions for 32 target points.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## H01-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

本次结果给出了32条目标记录的CIUC口径Su中位数及逐点95%预测区间，具体数值见界面。

最终仅采用 **有效锥阻与孔压比关系**：
\[
N_{ke}=4.5-10.66\ln(B_q+0.2),\qquad S_u=(q_t-u_2)/N_{ke}.
\]
分子必须为 \(q_t-u_2\)，不能换成净锥阻力 \(q_t-\sigma_{v0}\)；该式也不等同于Mayne–Peuchen关系。[E30] 按所供留一比较结果，它在13个公开参照上的对数CRPS、相对误差及95%区间宽度均最低，因此最终单独选用。

本地CIUC参照用于校准该式的对数误差偏差，结果以对数尺度的t预测分布表达不确定性。原关系参考为CAUC，校准用于评估其向本地CIUC的迁移；不同固结与剪切条件的强度不能直接互换。[E7] 文献也强调应结合高质量本地试验建立场地关系。[E22] 当前区间以所选公式及对数误差校准与融合模型假设成立为条件；部分目标超出校准输入范围，公开参照表现不能保证这些目标达到95%覆盖。

规范主要约束参数定义与校准原则：JTS/T242要求结合土工试验和地区经验确定系数，其经验范围未作为硬筛选、截断界限或自动先验；该规程对本项目的直接适用性仍取决于工程是否属于其水运工程范围。[E1][E2][E5] JTG关系使用比贯入阻力 \(p_s\)，并有十字板参照背景，未直接替换为本次的 \(q_t\)–CIUC关系。[E4][E6]

应用时须确认 \(q_t\) 已作孔压修正，压力统一为kPa，\(B_q\) 无量纲且定义一致，并满足 \(B_q>-0.2\)、\(N_{ke}>0\)、\(q_t-u_2>0\)。[E3][E10][E30] 还需核实探头饱和、孔压响应、不排水贯入及本地试样质量和土层条件；超孔压关系的 \(B_q\ge0.2\) 限制不应移植到本式。[E29][E30]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| H01-P01 | 11.57 | 5.81–23.05 |
| H01-P02 | 20.13 | 10.11–40.09 |
| H01-P03 | 32.09 | 16.11–63.90 |
| H01-P04 | 18.63 | 9.36–37.11 |
| H01-P05 | 54.70 | 27.47–108.93 |
| H01-P06 | 59.23 | 29.74–117.96 |
| H01-P07 | 26.53 | 13.32–52.83 |
| H01-P08 | 32.08 | 16.11–63.88 |
| H01-P09 | 21.13 | 10.61–42.09 |
| H01-P10 | 30.99 | 15.56–61.72 |
| H01-P11 | 20.45 | 10.27–40.72 |
| H01-P12 | 27.50 | 13.81–54.77 |
| H01-P13 | 45.00 | 22.59–89.61 |
| H01-P14 | 31.60 | 15.87–62.94 |
| H01-P15 | 39.21 | 19.69–78.08 |
| H01-P16 | 47.49 | 23.85–94.59 |
| H01-P17 | 21.14 | 10.62–42.11 |
| H01-P18 | 37.29 | 18.72–74.26 |
| H01-P19 | 34.71 | 17.43–69.14 |
| H01-P20 | 67.55 | 33.92–134.53 |
| H01-P21 | 40.95 | 20.56–81.56 |
| H01-P22 | 32.07 | 16.11–63.88 |
| H01-P23 | 30.37 | 15.25–60.48 |
| H01-P24 | 25.24 | 12.67–50.26 |
| H01-P25 | 58.09 | 29.17–115.68 |
| H01-P26 | 55.01 | 27.62–109.56 |
| H01-P27 | 63.93 | 32.10–127.33 |
| H01-P28 | 60.15 | 30.20–119.78 |
| H01-P29 | 49.82 | 25.01–99.21 |
| H01-P30 | 75.78 | 38.05–150.91 |
| H01-P31 | 69.86 | 35.08–139.13 |
| H01-P32 | 182.23 | 91.50–362.92 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 32 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
