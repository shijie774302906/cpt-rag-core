# C07: Hong Kong clay site

Region: Hong Kong. Site/group: C6G-13.

**Assessment:** Hong Kong clay site.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## C07-T01

**User**

这是香港一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

本次已完成18条目标记录的Su估计，采用7条本地参考强度资料校准；95%区间是**逐点后验预测区间**，以获准公式及D7假设成立为条件，并非设计取值或全剖面同时覆盖区间。

- **最终采用关系**：仅选用normalized effective-resistance correlation：
  \(Q_U=(q_t-u_2)/\sigma'_{v0}\)，\(N_{kt}=8.2Q_U^{0.3}\)，\(S_u=(q_t-\sigma_{v0})/N_{kt}\)。其原始强度基准为K₀固结不排水三轴压缩（CAUC）。[E11][E6] 另审查了DSS关系 \(0.22\sigma'_{v0}OCR^{0.8}\) 和平均加载关系 \(0.25\sigma'_{v0}OCR^{0.8}\)，但两者未进入最终预测，且不能视作同一种强度。[E15][E16]

- **预检查排除**：多种Bq相关方法在25条记录中有24条输入无效，因此未运行；输出未说明具体阈值，不能直接归因为Bq＜0.2。Mesri stress-history correlation要求OCR＜2，23条不满足该条件。其他方法因缺少摩阻比、波速或模型参数而排除；固定系数仅作参考，不参与最终选择。这些是方法资格筛选，不代表全部相关记录均被删除。

- **本地校准与选择**：以本地参考试验校准公式相对于“报告的CIUC等效强度”的对数偏差，再通过确定性留一交叉验证，以log-CRPS选择最终公式子集。这样处理CAUC向目标试验模式的转换，而不是直接假定两者等同；规范明确指出Su受剪切模式、固结条件及初始应力等影响。[E3][E4]

- **规范的作用**：JTS/T242支持结合本地土工试验和地区经验确定参数；其经验Nkt范围未被当作通用淘汰阈值或自动数值先验，也不构成本站验证。[E5][E6] 香港PWDM要求查明分层，并提醒取样扰动及敏感黏土的试验可靠性问题。[E10][E2]

- **应用前提仍需确认**：贯入必须充分不排水，部分排水粉土／过渡土及排水颗粒土不能套用这些不排水Su关系。PWDM针对施工时段的不排水假设，不能证明CPTu贯入也不排水。[E10] 还需核实裂隙、胶结、敏感性及参考试验的代表性；QU应保持一致的原位有效应力口径，欠固结或非静水孔压条件下不得无依据替换成静水有效应力。[E12]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| C07-P01 | 51.62 | 21.47–124.08 |
| C07-P02 | 81.74 | 34.00–196.48 |
| C07-P03 | 66.55 | 27.69–159.98 |
| C07-P04 | 62.83 | 26.14–151.02 |
| C07-P05 | 70.72 | 29.42–170.00 |
| C07-P06 | 51.32 | 21.35–123.35 |
| C07-P07 | 53.82 | 22.39–129.37 |
| C07-P08 | 60.19 | 25.04–144.68 |
| C07-P09 | 66.61 | 27.71–160.13 |
| C07-P10 | 90.54 | 37.66–217.64 |
| C07-P11 | 99.35 | 41.33–238.83 |
| C07-P12 | 76.59 | 31.86–184.11 |
| C07-P13 | 83.35 | 34.68–200.37 |
| C07-P14 | 89.70 | 37.32–215.62 |
| C07-P15 | 100.88 | 41.97–242.50 |
| C07-P16 | 61.44 | 25.56–147.70 |
| C07-P17 | 65.61 | 27.29–157.71 |
| C07-P18 | 76.82 | 31.96–184.65 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 18 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
