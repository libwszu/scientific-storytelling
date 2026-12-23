# 科研论文写作与论证｜从摘要到结论

从实验记录、仿真结果和图表中找出能被证据支持的主张。适用于中英文引言与摘要、独立 Results、合写 Results and Discussion 和学位论文章节。

## 快速试用

> $scientific-storytelling 请诊断这段话为什么像实验报告，按科学问题重排证据，给我一版可直接使用的正文。保留不支持原结论的结果，另列需要核对的数据。

示例输入（虚构）　“原型 A、B 的输出在 2 W 输入时分别为 0.8、0.9 W，在 5 W 输入时分别为 2.1、1.9 W。证明 B 更好。”

合适的改写　“两种原型的输出功率排序随输入功率改变。输入为 2 W 时，B 的输出比 A 高 0.1 W。输入为 5 W 时，A 的输出比 B 高 0.2 W。”

## 使用方式

- **Codex**　将 [scientific-storytelling](scientific-storytelling/SKILL.md) 所在的完整文件夹复制到用户技能目录（如 `~/.codex/skills/`），保留 agents 和 references。新会话调用 `$scientific-storytelling`。
- **ChatGPT 技能**　在[技能页](https://chatgpt.com/skills)选择添加并上传技能。只压缩 scientific-storytelling 文件夹，保留这个顶层文件夹和其中的 SKILL.md。上传打好的技能 ZIP。仓库源码 ZIP 含有其他文件，不能代替技能 ZIP。
- **工作空间**　管理员可在 OpenAI 控制台的工作空间技能页管理已有技能或上传同一技能 ZIP。若个人上传的版本已出现在管理页，先核对所有者和可见范围，避免重复创建。
- **自定义 GPT**　把 [指令](chatgpt/GPT-Instructions.txt) 的全文填入 GPT 配置的“指令”栏，将 [参考资料](chatgpt/scientific-storytelling-knowledge.md) 上传至“知识”。可用名称“科研论文写作与论证｜从摘要到结论”。上传知识文件本身不会设置指令。

## v1.2.0 · 从摘要到结论

[下载可直接导入的技能 ZIP](https://github.com/libwszu/scientific-storytelling/releases/download/v1.2.0/scientific-storytelling.zip)

- 引言按背景、文献进展、具体缺口、目的与价值组织。可以只查段尾衔接，也可以逐句指导。六类缺口都需要文献支持。
- 摘要从核心发现反推背景与问题，可按六个功能写成单段，也可使用期刊指定栏目。支持中英文限字、双语复核和方案摘要。
- 结果交代直接观察，讨论比较解释和局限，结论回答原问题。支持合写和分写。检查同一发现从讨论进入结论时是否被夸大。
- 联检时逐个对照引言承诺、实际方法、结果位置、摘要结论和适用边界。只给摘要时检查内部一致性。

## 八种用法

| 材料 | 建议请求 |
|---|---|
| 引言与参考文献 | 按问题综合文献，写四段引言。提取各段末句检查衔接，分开说明研究目的和可证实的创新。 |
| 全文与摘要 | 写 150 词以内的英文 Abstract，保留主要比较和负结果。核对引言提出的每个问题是否有数据回答。 |
| 研究计划 | 提炼可检验的问题与可能相反的答案，不提前写出实验结果。 |
| 已有初稿 | 逐段概括核心发现，按优先级找出论证断点，给我修改前后的同口径评分。 |
| 图表 | 按子问题组织所有图，给出新旧图号、证据角色与缺少的对照。 |
| 结果与讨论 | 把观察与解释分开。写英文 Results，用中文列出 Discussion 需要核实的机制。 |
| 结论 | 逐条对照引言和讨论，删去没有证据的机制断言，明确适用范围。 |
| 目标期刊样文 | 比较这些文章的论证顺序和讨论位置，标出依据，再改我的大纲。 |

## 进一步阅读

- [论证与章节指南](scientific-storytelling/references/argument.md)
- [中英文改稿示例](scientific-storytelling/references/examples.md)
- [诊断与评分口径](scientific-storytelling/references/audit.md)

所有示例均为虚构。评分只比较相同范围内的论证完整度。正式使用前由作者核对数据、图号、统计分析与引文。技能只包含文本，无可执行脚本，无外部服务依赖。
