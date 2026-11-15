# D01: Su estimation from supplied site records

Site S01; Jiangsu.

**Assessment:** Deliver predictions for all six target points.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## D01-T01

**User**

这是江苏一个黏土场地的CPT数据，另附两条CIUC三轴强度试验，可用于本地校正。请结合适用规范和文献，估算其余测点的Su，给我95%预测区间、图表和依据。数据有不清楚的地方再问我。

**Agent**

已完成其余6个测点的 **CIUC参考 Su 估计及逐点95%预测区间**，具体数值见界面。结果属于经两条本地试验校正后的条件性预测。

采用的四条关系为：

- **Busan Nkt**：\(S_u=(q_t-\sigma_{v0})/(24-19B_q)\)；**Busan Nke**：\(S_u=(q_t-u_2)/(22-22B_q)\)。两式原始参考为CK0U，分子不同，不能互换，也未套用DMT系数。[E11][E13][E14]
- **超孔压关系**：\(S_u=(u_2-u_0)/[7.9+6.5\ln(B_q+0.3)]\)，仅在 \(B_q\ge0.2\) 时使用。[E27]
- **剪切波速关系**：\(S_u[\mathrm{kPa}]=0.021(V_s[\mathrm{m/s}])^{1.52}\)，原关系来自14种挪威黏土，属于剪切波速经验代理。[E29]

两条本地CIUC试验用于校正各式的对数误差偏差，再按接近各四分之一的权重组合。所供留一比较中，组合的CRPS_log为0.0929、ARE为3.58%，优于最佳单式的0.1186、5.91%；因此采用该组合，未再加入已有公式依据的有效锥阻与孔压比关系。[E28] **这只是两个参考点上的比较，不能证明六个目标点的预测性能。**

规范主要影响了变量定义和校正原则：JTS/T242-2020要求结合土工试验与地区经验确定系数，故采用本地CIUC校正；其经验Nkt范围未被用作统一截断或自动先验。[E1][E2] 该规范具有水运工程适用背景，且不同固结、剪切路径对应的强度不能直接等同。[E5][E6]

应用时须保证 \(q_t\) 已修正、压力单位一致，正确区分总上覆应力、静水孔压和实测孔压；\(B_q=(u_2-u_0)/(q_t-\sigma_{v0})\)，净阻力及各强度公式分母须为正，接近零时尤其敏感。[E1][E3][E13] 还需满足黏土贯入排水条件、孔压质量和对应土层有效Vs要求，并保留地区及CK0U／CAUC向CIUC迁移的不确定性。

所给区间是**以准入关系和对数误差校准与融合模型假设为条件的逐点后验预测区间**，输出采用对数尺度t分布、自由度8。六个目标存在超出本地校正范围的输入；两条试验不足以验证95%覆盖率，所供材料也未完整展开试验误差及迁移误差的处理方式。

| 测点 | Su中位数（kPa） | 95%预测区间（kPa） |
|---|---:|---:|
| D01-P01 | 32.78 | 15.56–69.05 |
| D01-P02 | 42.09 | 19.98–88.66 |
| D01-P03 | 53.02 | 25.17–111.68 |
| D01-P04 | 39.69 | 18.84–83.61 |
| D01-P05 | 42.90 | 20.36–90.36 |
| D01-P06 | 55.67 | 26.43–117.27 |

**Supplement editor note:** The saved numerical output for this turn is [predictions.csv](predictions.csv), covering 6 target points. This link was added for this supplement; it is not part of the recorded agent reply. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
