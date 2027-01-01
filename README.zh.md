# 方宁 · Ning Fang

**AI 研究员 · AI 架构师 · 智能体 · 金融科技**

我研究智能体如何从经验中学习，以及如何辅助金融决策。我负责信贷审查智能体的架构与流程设计，也曾带队参与国家级科研项目，研究如何用人工智能辅助银行间资金交易。

[中文主页](https://fangnster.github.io/zh/) · [English](README.md) · [LinkedIn](https://www.linkedin.com/in/ning-fang-6049a747/) · [论文与专利](https://fangnster.github.io/zh/publications/) · [ORCID](https://orcid.org/0009-0007-7916-1171)

## 精选研究

[**AgentRSI**](https://github.com/fangnster/AgentRSI) · [**Polymarket Research**](https://github.com/fangnster/Polymarket-Research)

### AgentRSI · 智能体能学会更好地教另一个智能体吗？

在两批模拟实验中，替换部分练习样本后，学习者**在新环境中表现更好，在原环境中得分却有所下降**。固定选样规则也出现了这一现象，因此还不能把迁移表现的改善单独归因于递归自我改进。

[![第 296 轮实验。蓝色表示迁移得分上升，棕色表示原环境得分下降。](https://raw.githubusercontent.com/fangnster/AgentRSI/main/experiments/296/tradeoff-zh.png)](https://github.com/fangnster/AgentRSI/blob/main/experiments/296/README.zh.md)

在另一项覆盖 [1,536 个模拟环境的实验](https://github.com/fangnster/AgentRSI/blob/main/experiments/283/README.zh.md)中，更换样本和反馈扰动后，事后选出的学习历史相对随机选择的优势估计只保留了 **8.5%**，95% 区间包含零（−5.9% 至 23%）。这些发现能否推广到陌生代码库，仍需检验。

[研究介绍](https://fangnster.github.io/zh/research/agent-rsi/) · [第 296 轮实验](https://github.com/fangnster/AgentRSI/blob/main/experiments/296/README.zh.md) · [汇总数据](https://github.com/fangnster/AgentRSI/blob/main/experiments/296/tradeoff.csv) · [编程智能体评测方案](https://github.com/fangnster/AgentRSI/blob/main/protocol/README.zh.md)

### Polymarket · 钱包的交易到底有多分散？

一次历史回放中，36 笔模拟成交分属 36 个市场，但**其中 12 笔只涉及 4 场比赛**。每场限一笔后，模拟成交从 **36 笔降至 28 笔**。要进一步判断实际风险敞口，还需要结合持仓规模和方向。

[![四场比赛的模拟成交从 12 笔减少到 4 笔，其他 24 笔不变。](https://raw.githubusercontent.com/fangnster/Polymarket-Research/main/event-overlap/event-overlap-zh.png)](https://github.com/fangnster/Polymarket-Research/blob/main/event-overlap/README.zh.md)

连续 14 次每日核查中，单次最多核查约 109 万条记录，所有合格记录都能映射到市场。相关市场是否正确归入同一事件，还要另行核查。

[研究介绍](https://fangnster.github.io/zh/research/polymarket/) · [回放分析](https://github.com/fangnster/Polymarket-Research/blob/main/event-overlap/README.zh.md) · [订单簿示例](https://github.com/fangnster/Polymarket-Research/blob/main/order-book-example/README.zh.md) · [数据质量](https://github.com/fangnster/Polymarket-Research/blob/main/data-quality/README.zh.md)

## 工程项目

### [千里策 Pro 与伯乐眼 Pro](https://applymentor.com/?lang=zh&utm_source=github) · 付费版私测

千里策 Pro 帮求职者核对远程岗位限制、改简历和练面试。本机三次首次检索，首张职位卡用时 **0.47–1.13 秒**。伯乐眼 Pro 帮招聘方从代码和论文核实个人贡献。

| 12 个工程岗位，每岗看前五名 | 伯乐眼 Pro | DINQ 的 GitHub 检索 |
| --- | ---: | ---: |
| 有岗位相关代码的去重账号 | **19** | 3 |
| 返回前五名的耗时中位数 | 13.62 秒 | **3.57 秒** |

排除历次名单后新增账号为 1 比 0。此前对照中，伯乐眼 Pro 和 Autumn 都命中 **49/72 岗**。两组样本重叠，内部复测只核对技术贡献。

[找工作](https://applymentor.com/?lang=zh&utm_source=github#/web-seeker) · [找人才](https://applymentor.com/?lang=zh&utm_source=github#/web-recruit) · [实测数据与方法](https://fangnster.pages.dev/zh/projects/applymentor/#compare) · [咨询 Pro 私测](https://fangnster.pages.dev/zh/opportunities/)

### 其他项目

- [AuditAI](https://github.com/fangnster/audit-ai-platform/blob/main/README.md) 帮助审计人员将发现追溯到原始材料，把审批记录绑定到实际复核的报告版本。
- [SolonAI](https://github.com/fangnster/SolonAI) 通过投研、策略和风控智能体，帮助用户分析持仓、比较 Solana 上的 DeFi 机会并识别风险。
- [SkillSeal](https://github.com/fangnster/skillseal) 探索 AI 技能的分发、授权与结算，让买方可以核对购买的具体版本。

## 研究与技术经历

我有 20 多年技术工作经验，研究和工程实践涵盖认知建模、语义搜索和企业 AI 架构。博士期间，我研究语境如何影响文本理解，博士后期间进一步研究语义搜索。

五项获授权的中国发明专利中，[文本关键词提取方法](https://patents.google.com/patent/CN101067808B/zh)在 2026 年 12 月查阅 Google Patents 时列有 34 个引用专利族。

[银行智能体](https://fangnster.github.io/zh/research/ai-agents/) · [研究笔记](https://fangnster.github.io/zh/notes/)

**技术方向** · 大语言模型、智能体评测、知识图谱、分布式系统、MLOps、量化研究、Web3 与 DeFi。常用 Python、Rust、TypeScript、PostgreSQL 和 Redis。

欢迎就 AI 工程、金融系统和研究合作[与我联系](https://fangnster.github.io/zh/opportunities/)。
