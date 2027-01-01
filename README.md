# Ning Fang

**AI Researcher · AI Architect · Agentic AI · FinTech**

I study how AI agents learn from experience and support financial decisions. I designed the architecture and workflow for a credit review agent and headed a team studying how AI can support interbank trading as part of a national research project.

[Website](https://fangnster.github.io/) · [Simplified Chinese](README.zh.md) · [LinkedIn](https://www.linkedin.com/in/ning-fang-6049a747/) · [Papers & patents](https://fangnster.github.io/publications/) · [ORCID](https://orcid.org/0009-0007-7916-1171)

## Featured research

[**AgentRSI**](https://github.com/fangnster/AgentRSI) · [**Polymarket Research**](https://github.com/fangnster/Polymarket-Research)

### AgentRSI · Can agents learn to teach better?

In two simulation batches, changing practice examples **improved transfer to new environments but lowered scores in the original environment**. A fixed selection rule produced the same pattern, so the gains cannot be attributed to recursive self-improvement alone.

[![Experiment 296. Across both batches, transfer scores rose and original-task scores fell under both recursive and fixed selection.](https://raw.githubusercontent.com/fangnster/AgentRSI/main/experiments/296/tradeoff.png)](https://github.com/fangnster/AgentRSI/tree/main/experiments/296)

In a separate [study of 1,536 simulated environments](https://github.com/fangnster/AgentRSI/tree/main/experiments/283), a learning history chosen with hindsight retained an estimated **8.5%** of its original advantage on fresh examples and noise. The 95% interval included zero (−5.9% to 23%). Transfer to unfamiliar codebases remains an open question.

[Research overview](https://fangnster.github.io/research/agent-rsi/) · [Experiment 296](https://github.com/fangnster/AgentRSI/tree/main/experiments/296) · [Aggregate data](https://github.com/fangnster/AgentRSI/blob/main/experiments/296/tradeoff.csv) · [Coding agent evaluation protocol](https://github.com/fangnster/AgentRSI/tree/main/protocol)

### Polymarket · How diversified is a wallet?

In a historical replay, **12 of 36 simulated fills** across distinct markets depended on just **four games**. Limiting each game to one fill reduced the count from **36 to 28**. Measuring financial exposure also requires position sizes and directions.

[![Polymarket replay. The four games accounted for 12 fills before the limit and four afterward. The other 24 fills stayed the same.](https://raw.githubusercontent.com/fangnster/Polymarket-Research/main/event-overlap/event-overlap.png)](https://github.com/fangnster/Polymarket-Research/tree/main/event-overlap)

Across 14 daily checks, every eligible record mapped to a market, with up to **1.09 million observations** in a single check. Whether related markets were grouped correctly requires a separate check.

[Research overview](https://fangnster.github.io/research/polymarket/) · [Replay analysis](https://github.com/fangnster/Polymarket-Research/tree/main/event-overlap) · [Order book example](https://github.com/fangnster/Polymarket-Research/tree/main/order-book-example) · [Data quality](https://github.com/fangnster/Polymarket-Research/tree/main/data-quality)

## Engineering projects

### [ApplyMentor Pro and SkillLens Pro](https://applymentor.com/?lang=en&utm_source=github) · Paid editions in private testing

ApplyMentor Pro checks remote eligibility and helps tailor résumés and practise interviews. The first listing appeared in **0.47–1.13 seconds** across three fresh local searches. SkillLens Pro helps recruiters trace individual contributions to code and papers.

| Top five per role · 12 engineering roles | SkillLens Pro | DINQ GitHub search |
| --- | ---: | ---: |
| Distinct accounts with relevant code | **19** | 3 |
| Median time to return five results | 13.62 s | **3.57 s** |

Excluding all prior lists left one new match for SkillLens and none for DINQ. In the earlier test, SkillLens Pro and Autumn each covered **49/72 roles**. These internal samples overlap and measure technical evidence only.

[Find jobs](https://applymentor.com/?lang=en&utm_source=github#/web-seeker) · [Find talent](https://applymentor.com/?lang=en&utm_source=github#/web-recruit) · [Results and methods](https://fangnster.pages.dev/projects/applymentor/#compare) · [Ask about Pro](https://fangnster.pages.dev/opportunities/)

### Other projects

- [AuditAI](https://github.com/fangnster/audit-ai-platform/blob/main/README.en.md) helps auditors trace findings to source documents and ties approvals to the exact draft reviewed.
- [SolonAI](https://github.com/fangnster/SolonAI) brings research, strategy and risk agents together to help users evaluate their portfolios and compare DeFi opportunities on Solana.
- [SkillSeal](https://github.com/fangnster/skillseal) explores how creators can distribute and license AI skills and how buyers can verify the version they purchased.

## Research & experience

My 20+ years in technology span cognitive modeling, semantic search and enterprise AI architecture. My doctoral research explored how context shapes text comprehension. I went on to study semantic search as a postdoctoral researcher.

Of my five granted Chinese invention patents, [the one on keyword extraction](https://patents.google.com/patent/CN101067808B/en) had 34 citing patent families listed by Google Patents in December 2026.

[Banking AI](https://fangnster.github.io/research/ai-agents/) · [Research notes](https://fangnster.github.io/notes/) · [RSS](https://fangnster.github.io/rss.xml)

**Technical focus** · LLMs, agent evaluation, knowledge graphs, distributed systems, MLOps, quantitative research, Web3 and DeFi. I work with Python, Rust, TypeScript, PostgreSQL and Redis.

[Get in touch](https://fangnster.github.io/opportunities/) about AI engineering, financial systems or research collaborations.
