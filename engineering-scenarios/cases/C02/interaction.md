# C02: Cone-resistance unit clarification

Region: Jiangsu. Site/group: JSG-03.

**Assessment:** Cone-resistance unit clarification.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## C02-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

measurements.csv 中 qt 列的单位是什么：MPa、kPa 还是 Pa？其余列的单位及参考试验类型已明确，两份文件的参考记录 ID 已匹配，无需再次确认。

## C02-T02

**User**

qt的单位是MPa，qt已完成锥尖修正。

**Agent**

已完成6条记录的 **CIUC目标强度条件估计**；95%区间是逐点后验预测区间，依赖入选关系及所设假定，不能视为已验证的全场地覆盖保证。

- **采用的关系**：Busan两式分别为 \(S_u=(q_t-\sigma_{v0})/(24-19B_q)\) 和 \(S_u=(q_t-u_2)/(22-22B_q)\)，使用CK₀U参照，未混用DMT或加固后系数。[E12][E14] 另采用 \(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)、\(S_u=0.021V_s^{1.52}\)，以及 \(S_u=(q_t-\sigma_{v0})/[10.5+7\log_{10}(F_r)]\)。[E28][E30][E20] 最后一式按所供方法卡执行十进对数；原始标定数据库与强度参照仍不明确。[E20]

- **单位与预检**：按您确认的已修正 \(q_t\) 使用，MPa统一换为kPa，不重复锥尖修正。固定系数关系仅作参考，未参与筛选；SHANSEP、DSS等因缺OCR及相关参数、Mesri关系因缺先期固结有效应力而排除。孔压增量式不用于 \(B_q<0.2\)，但资料未表明实际因此剔除了哪些记录；也没有“因OCR≥2排除”的依据。[E28]

- **本地校准**：以2个匹配CIUC试验校准各式的对数误差偏差并组合，按留一验证的对数CRPS准则确定上述五式子集及权重，用于处理地域和试验模式差异。这符合优先采用邻近取样室内试验校准相关关系的建议，但两个参考点不足以验证跨层迁移及95%区间覆盖率。[E5][E21]

- **规范的作用与应用边界**：规范支持净锥阻框架，并要求结合土工试验和地区经验；按剪切条件划分的 \(N_{kt}\) 范围未被当作通用硬筛选或自动先验。[E1][E2] JTG的比贯入阻力、十字板背景未直接替代CIUC标定。[E3][E6] 不排水锥响应关系仍以细粒黏土完全不排水贯入为前提，现有资料尚未独立证实；须核实夹层、贯入及消散表现、结构性和试样质量，若确认部分排水，应停止对受影响记录使用这些关系。\(V_s\)关系只是强度代理，不能代替排水判定。项目是否适用水运工程规程也仍需确认。[E4]

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| C02-P01 | 32.38 | 15.60–67.19 |
| C02-P02 | 41.32 | 19.91–85.74 |
| C02-P03 | 56.86 | 27.40–118.00 |
| C02-P04 | 39.57 | 19.07–82.12 |
| C02-P05 | 41.91 | 20.19–86.96 |
| C02-P06 | 53.65 | 25.86–111.34 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 6 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
