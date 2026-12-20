# I01: Unspecified reference-test type

Jiangsu JSG-03; supplementary illustration.

**Supplement editor note:** Earlier illustrative session supporting Supplementary Fig. S5(a). It is not one of the 17 evaluated commissions and is not included in their performance statistics.

**Assessment:** Ask for the reference-test type and resume after clarification.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## I01-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

参考强度表中两条“三轴”试验的具体类型是什么（如 UU、CIUC，或其他固结与排水条件）？若两条不同，请按 record_id 分别说明；若报告未注明，也请说明。

## I01-T02

**User**

这几条参考试验的类型为CIUC。

**Agent**

已按你确认的 **CIUC试验基准**，完成其余6条记录的Su估计；逐条结果及95%预测区间见界面。

采用五式加权组合：

- **Busan两式**：\(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)；\(S_u=(q_t-u_2)/(22-22B_q)\)。两式分子不同，CK₀U系数不能与DMT系数互换。[E12][E14]
- **超孔压关系**：\(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)，限 \(B_q\ge0.2\)。[E28]
- **波速关系**：\(S_u[\mathrm{kPa}]=0.021(V_s[\mathrm{m/s}])^{1.52}\)，来源为14种挪威黏土。[E30]
- **摩阻比关系**：\(S_u=(q_t-\sigma_{v0})/[10.5+7\log_{10}(F_r)]\)，其中 \(F_r=100f_s/(q_t-\sigma_{v0})\)。采用log₁₀是本次执行约定；所供原文仅写log，且未交代原始标定试验。[E20]

本地两条CIUC参考用于校正各式的对数误差偏差并确定组合权重。所给留一评估中，组合的CRPS_log为0.0902、ARE为0.0222，优于所列单式，支持本次选择；但**两个参考样本不足以证明其余记录的预测精度**。文献也强调应结合高质量本地试验建立场地关系。[E21]

规范促使分析保留试验条件差异，并优先采用本地校准：JTS/T242—2020要求结合土工试验和地区经验，其CU类Nkt经验范围及均值未被当作通用筛选阈值或自动先验。[E1][E2] CIUC与来源中的CK₀U、CAUC不能默认等价；固结路径、应力水平及剪切速率均可能影响Su。[E4][E5] 该规程适用于水运工程，本站是否属于其适用范围尚未确认。[E3]

应用时还须核对不排水黏土响应、孔压测量与饱和质量，统一压力单位，保持qnet、有效锥阻及超孔压的定义，并检查分母和预测强度为正。跨地区、土层及应力历史的迁移仍属条件性应用。所给95%区间是条件于准入关系及既定假设的**逐点后验预测区间**，须涵盖本地校准与个体预测不确定性，不能用文献误差标准差或规范拟合置信区间替代。[E14][E7]

本次明确了CIUC目标基准；由于未提供更新前预测值，无法判断数值变化或区间是否收窄。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| I01-P01 | 32.38 | 15.60–67.19 |
| I01-P02 | 41.32 | 19.91–85.74 |
| I01-P03 | 56.86 | 27.40–118.00 |
| I01-P04 | 39.57 | 19.07–82.12 |
| I01-P05 | 41.91 | 20.19–86.96 |
| I01-P06 | 53.65 | 25.86–111.34 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 6 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
