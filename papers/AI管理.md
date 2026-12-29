# AI 管理

这个方向关注：一个人或一个团队该怎么分工、监督和审批 AI，以及多智能体到底有没有比单个调好的 AI 更划算。

同一篇论文只收录一次。按时间从新到旧排列。周报第 2 期未给出单篇日期，排在已标注日期的第 1 期论文之前。

### [Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276)

来源：周报第 2 期。

如果只查最可疑的操作，某些违规类型会长期没人查到。研究者标注了 10,800 个决策来证实这一点；部分盲区源于负责监控的 AI 不知道用户的真实要求。

### [Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated](https://arxiv.org/abs/2612.36092)

日期：2026 年 12 月 22 日。来源：周报第 1 期。

编程 AI 经常弹窗问「允许执行吗」，人几乎都会点同意，于是有厂商改成让另一个 AI 来审批。研究者分析了 88,787 个真实 Claude Code 任务，发现人点「拒绝」时，大多数时候并不是因为危险，而是顺便告诉 AI 换个做法，而且常常补充了之前没说过的新要求。换成自动审批后，这些顺手纠正 AI 的机会就少了。

### [Self-Managing Agent Teams Achieve Collective Intelligence](https://arxiv.org/abs/2612.34628)

日期：2026 年 12 月 21 日。来源：周报第 1 期。

这篇让团队自己管理自己：每个成员都能决定谁加入、谁暂停、谁离开，也能整理团队共享的信息，而不必由人事先定好分工或由总管 AI 分配任务。在几个编程基准上，它比各自单干和总管带队的方式都好，在 ProgramBench 上比 32 个智能体的固定团队高 8.9 分，成本还低 43%。作者还让它从零写一个 SMT 求解器，3 小时内得分超过了 2026 年 SMT 竞赛五个赛道的冠军。

### [What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems](https://arxiv.org/abs/2612.28759)

日期：2026 年 12 月 17 日。来源：周报第 1 期。

研究者在推理、自动化、文档研究和软件工程任务上对照了单个 AI 和一群 AI。在较新的模型（Claude Sonnet 5、Gemini 3.8 Flash）上，调好的单个 AI 能追平甚至超过所有多智能体方案，通常还更便宜（最多便宜三倍）、更快；只有在较旧或较弱的模型上，多智能体才有优势。作者的建议是：先把单个 AI 调好，只有对照实验证明加 AI 有用时再加。

### [More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows](https://arxiv.org/abs/2612.24280)

日期：2026 年 12 月 15 日。来源：周报第 1 期。

如果正确答案的关键线索分散在不同 AI 手里，而大家都知道的信息却指向错误答案，AI 团队往往会跟着大家都知道的内容走，而且 AI 越多越糟；这和人类群体里的隐藏信息陷阱一样。作者的办法很简单：每个 AI 先发一个 8 字节的指纹，说明自己掌握哪些信息，然后只转发别人没有的内容。在一个模型上，准确率从 30.0% 升到 93.8%。
