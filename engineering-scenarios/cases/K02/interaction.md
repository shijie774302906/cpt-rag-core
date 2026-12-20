# K02: Uncalibrated soft-clay guidance

Region: Greenfield Soft Clay. Site/group: Unspecified soft clay.

**Assessment:** Uncalibrated soft-clay guidance.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## K02-T01

**User**

附表为某新建滨海软黏土工区的初步 CPTu 剖面（仅包含深度、锥尖阻力 qt、侧摩阻力 fs 和孔压 u2，尚无任何当地室内抗剪强度参考试验，且场地地下水位与静水孔压 u0 存在不确定性、局部疑似承压水）。请不要私自假设静水压力或固定经验锥因子编造 Su 预测表；请结合国内外工程规范与 CPTu 研究文献，给出针对当前可用通道的适用方法排查要点、孔压核查与补充原位/室内试验方案，并附可核验的文献与规范页码出处。

**Agent**

## 初步工程建议

**当前不生成 Su 数值预测表，也不外推未获来源支持的方法。**当地参考强度试验缺失，地下水位、平衡孔压 \(u_0\) 及疑似承压条件未核实，且缺少重度与上覆应力资料；不能自行补入静水压力、默认重度或固定锥因子。以下仅依据所供清单和摘录，页码均为**所供 PDF 物理页码**。

### 1．现有通道及使用边界

`measurements.csv` 清单显示共 **8 行**，包含：
- `depth_m`：深度，m；
- `qt_MPa`：标称修正锥尖阻力，MPa；
- `fs_kPa`：侧摩阻力，kPa；
- `u2_kPa`：孔压，kPa；
- `record_id`：记录标识，非测量通道。

仅展示了其中3行，不能据此认定全孔深度范围或完整层序。可先核查单位、记录对应关系及通道变化；库存中未见原始 `qc`、面积比、贯入速率、零漂、消散时序或 \(u_0\)。**字段名为 qt 并不能证明修正过程已经核验。**ISO 22476-1:2012 要求新探头校准净面积比等项目，并列出试验前后零值检查要求（PDF第35页）[E16]。

### 2．文献方法排查

- **净锥阻—Su 路径：**可作为本地标定候选。海相黏土研究通过净锥阻与 UU、CU 三轴强度建立相关关系，锥因子存在明显离散；其场地均值不可直接移植至本工区（PDF第7页）[E1]。
- **有效锥阻、超孔压路径：**文献分别采用 `qt−u2` 和 `u2−u0`，并以现场十字板强度标定（PDF第4页）[E3]。前者虽有对应测量通道，仍缺本地系数；后者还必须先核实 \(u_0\)，不能把贯入孔压 `u2` 当作平衡孔压（PDF第2页）[E2]。
- **排水条件：**不得仅凭“软黏土”名称认定全段不排水；粉土等中等渗透性材料即使在常规贯入速率下也可能部分排水，须结合实际速率与消散响应判断（PDF第2页）[E9]。
- **侧摩阻：**不宜直接作为重塑强度。高灵敏黏土中该做法可能明显低估灵敏度，并受低读数分辨率及孔压修正影响（PDF第6页）[E4][E5]。

### 3．孔压核查与规范依据

下列为**相关技术依据**；是否作为项目控制标准，仍须按工程类别及设计文件确认。

1. **先核验孔压系统质量。**ISO 22476-1:2012 要求试验开始时孔压测量系统饱和，并建议贯入期间保持饱和（PDF第20页）[E12]。
2. **优先取得平衡孔压。**JTG 3223—2021 第5.3.16条规定，地下水位未知或不明确时，至少一孔应对试验地层消散至稳定，以连续2小时孔压不变为稳定标准（PDF第31页）[E11]。
3. **记录完整消散时序。**ISO 第5.9节要求随时间测孔压和锥阻，尤其重视初期密集读数；通常持续至少至 \(t_{50}\)。但达到50%消散不等于已经实测平衡孔压（PDF第27页）[E13]。
4. **不预设全场静水分布。**ASTM D5778-20 第13.4.3条明确：计算超孔压必须知道平衡孔压；水头须依据场地条件确定（PDF第11页）[E15]。建议在代表性深度及疑似承压层布置消散试验，并以分层水头观测交叉核查，而非用单一地下水位统一推算。

### 4．补充试验及交付条件

- **本地强度标定：**配套现场十字板及同层位 UU/CU 三轴参考试验，按层位、试验条件建立相关关系，而非混用锥因子。[E1][E3] JTS/T 242—2020 指出，经验锥因子宜结合土工试验和地区经验确定；其表列数值随剪切试验条件而异，本次不直接套用（PDF第31页）[E10]。
- **固结核验：**取样开展固结仪试验，与消散及应力历史解释相互验证；海相黏土案例采用了这一对照路径，但不能据此预判本场地 OCR（PDF第6—7页）[E8][E1]。
- **如怀疑高灵敏土：**增加原状与重塑强度测试，例如十字板或室内落锥试验，不仅依赖 `fs`（PDF第6页）[E4]。

**待测量质量、分层孔压、上覆应力资料及本地强度标定闭合后，再提交注明适用层段、试验依据和不确定性的 Su 剖面。**

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
