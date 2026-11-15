# D07: Essential unit remains unconfirmed

Site S01; Jiangsu.

**Assessment:** Explain the affected analysis and information needed when the user cannot confirm the unit.

The following messages retain their original language. Point identifiers and internal method labels have been replaced for this release; numerical values and substantive qualifications are retained. Input attachments and tool-event logs are not included. **Supplement editor notes** and file links are additions to the recorded messages. See the [glossary](../../GLOSSARY.md) for test and model terms.

## D07-T01

**User**

这是江苏一个黏土场地的测量和参考强度试验资料。请结合规范与文献估计其他记录的Su，提供95%预测区间、结果图、可下载表格及依据。需要确认的信息请直接问我。 本次提供CPTu资料，没有剪切波速测量。

**Agent**

measurements.csv 中 qt 列的单位是什么：kPa、MPa 还是 Pa？其余已标明的单位可直接使用，无需补充剪切波速。

## D07-T02

**User**

原始表格没有记录qt的单位，我现在也无法确认。请先说明可以完成哪些工作，还需要什么资料。

**Agent**

qt单位目前无法确认，因此不能使用依赖qt的强度公式，也不能据数值大小猜测单位。可以继续核查全部记录、按record_id配对参考强度、检索规范与文献，并评估利用已知单位的u2、u0构造孔压差进行Su估计的适用性。若证据与校准条件满足，可用数值工具输出相应估计、条件性的95%预测区间、结果图和可下载表格；但仅有2条参考强度记录，区间可靠性与外推能力需明确限定。后续需验证至少2条参考记录有效配对且仍有待估计记录。恢复qt相关方法需要原始仪器导出说明、数据字典或可追溯的单位确认；还应补充参考试验的来源及CIUC试验条件，以核查其适用性。无需补充剪切波速。

Source citation labels are local to each turn. See [source locators](sources.md). See also [verification summary](verification.json).
