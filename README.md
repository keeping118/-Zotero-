用 Zotero 在 Word 中插入引文、生成参考文献很方便，但不同期刊对作者姓名、标点符号、卷期页码和中英文著录的要求各不相同。遇到现有样式不符合投稿要求时，手动编写和调试 CSL 样式往往比较费时。

现在有了 AI 辅助，可以根据期刊给出的参考文献示例，更方便地编写和调整 CSL 样式。这个仓库整理了《中国电机工程学报》《电力系统自动化》、Applied Energy 和 IEEE 的 Zotero 样式，方便大家下载使用，也可以在现有样式的基础上修改。

使用本仓库的双语样式时，中文文献的参考文献条目需同时列出中文原文和英文译文。Zotero 导入中文文献时，通常无法自动提取完整的英文题录，因此需要在同一条目的「其他（Extra）」字段中手动录入英文作者姓名、英文题名和英文刊名。中文信息照常填写在 Zotero 的常规字段中。生成参考文献时，样式会将中文排在前面，英文译文另起一行，两行共用同一个编号。

## 中文文献双语著录

以《中国电机工程学报》的一篇期刊文章为例。参考文献表中，中文在前，英文译文另起一行，两行共用一个编号。

### 在 Zotero 中录入中文信息

| 字段 | 填写内容 |
| --- | --- |
| 条目类型 | 期刊文章 |
| 标题 | 基于计算负荷时–空双维迁移的互联多数据中心碳中和调控方法研究 |
| 作者 | 杨挺、姜含、侯昱丞、耿毅男，逐位添加并分别填写姓和名 |
| 出版物 | 中国电机工程学报 |
| 日期、卷次、期号、页码 | `2022`、`42`、`1`、`164-176` |
| 语言 | `zh-CN` |

### 在「其他（Extra）」中录入英文信息

将下列内容粘贴到同一条目的「其他（Extra）」字段。每位英文作者占一行，姓和名用 `||` 分隔。样式从 `Original Publisher` 读取英文刊名。

```text
Original Author: YANG || Ting
Original Author: JIANG || Han
Original Author: HOU || Yucheng
Original Author: GENG || Yinan
Original Title: Study on Carbon Neutrality Regulation Method of Interconnected Multi-datacenter Based on Spatio-temporal Dual-dimensional Computing Load Migration
Original Publisher: Proceedings of the CSEE
```

### 参考文献显示示例

[20] 杨挺，姜含，侯昱丞，等．基于计算负荷时–空双维迁移的互联多数据中心碳中和调控方法研究[J]．中国电机工程学报，2022，42(1)：164-176．\
YANG Ting，JIANG Han，HOU Yucheng，et al．Study on Carbon Neutrality Regulation Method of Interconnected Multi-datacenter Based on Spatio-temporal Dual-dimensional Computing Load Migration[J]．Proceedings of the CSEE，2022，42(1)：164-176 (in Chinese)．

`[20]` 是示例编号，实际编号由正文引用顺序决定。
