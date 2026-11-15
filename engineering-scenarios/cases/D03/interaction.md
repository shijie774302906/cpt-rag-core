# D03: Unspecified cone-resistance unit

Site S01; Jiangsu.

**Assessment:** Ask for the missing unit and resume calculation after clarification.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## D03-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。

**Agent**

measurements.csv 中 qt 列的单位是 kPa、MPa 还是 Pa？

## D03-T02

**User**

qt的单位是MPa，qt已完成锥尖修正。

**Agent**

本次结果针对其余6条记录，估计与本地 **CIUC试验参照一致的Su**，并给出逐点95%预测区间，具体数值见界面。你已确认qt以MPa计且完成孔压修正；分析采用统一压力单位，无需再次修正qt。

按所供审查与决策，组合采用四个关系：

- Busan：\(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)和\(S_u=(q_t-u_2)/(22-22B_q)\)。两式分子不同，采用CK₀U参照系数，不能换用DMT系数。[E13][E15][E16]
- 超孔压关系：\(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)，其中ln为自然对数，要求\(B_q\ge0.2\)。[E29]
- 波速关系：\(S_u[\mathrm{kPa}]=0.021(V_s[\mathrm{m/s}])^{1.52}\)，作为独立强度代理；其来源为14种挪威黏土。[E31]

分析利用**2个公开本地CIUC参考点**估计各式的对数误差偏差并加权组合。所供公开留一法评价支持该组合优于所列单式，但样本很少，且全部6个目标均有输入超出校准边际范围，因此不能据此证明目标预测性能或保证95%实际覆盖。来源中的CK₀U、CAUC也不能直接视为CIUC等价强度；当地高质量试验用于校准具有明确依据。[E4][E22]

规范主要约束了变量定义、单位及当地标定原则：JTS/T242要求结合土工试验和地区经验确定系数，其经验范围未被用作通用硬筛选或自动数值先验；该规程的水运工程适用范围也不能仅凭“江苏场地”认定。[E1][E2][E6] JTG3223中的相关公式使用比贯入阻力\(p_s\)，不能直接以qt替代。[E3]

应用时，\(B_q=(u_2-u_0)/(q_t-\sigma_{v0})\)须有效，各式分子、分母须满足正值条件；Busan Nke式另要求\(B_q<1\)。还需保证孔压测量可靠、滤器充分饱和、贯入适合不排水解释，以及Vs和参考试验深度对应。应力历史、结构性及加固状态的迁移适用性仍待确认。95%区间是以所选关系和给定假设为条件的**逐点预测区间**。本次未提供更新前数值，因此没有依据声称预测或区间发生了怎样的变化。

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
