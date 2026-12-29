# AI 社会学

这个方向关注：把大模型智能体放进群体场景后，规范、传播、问卷回答和长期习性会怎样形成或失真。

同一篇论文只收录一次。按时间从新到旧排列。周报第 2 期未给出单篇日期，按该期覆盖区间排在第 1 期已标注日期的论文之间。

### [SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model](https://arxiv.org/abs/2612.41259)

日期：2026 年 12 月 24 日。来源：周报第 1 期。

用大模型模拟社会时，如果每个人都让模型单独推理一遍，成本很高；这篇提出一个社会世界模型：需要时看个人，不需要时直接预测群体层面的结果。他们用 1 万条社交媒体传播链、2,210 万个账号的数据来训练。切换到这种自适应方式后，预测传播规模的误差降低了 61%，消耗的 token 减少了 93.4%。

### [Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus](https://arxiv.org/abs/2612.36631)

来源：周报第 2 期。

从个人以往行为学出长期习性，再交给 AI 去模拟。谣言反应模拟的 7 项群体指标都更好，轨迹误差为 0.165，对照为 0.276。

### [Avoidance of appearance-related responses and reduced response diversity in silicon sampling](https://arxiv.org/abs/2612.36546)

来源：周报第 2 期。

AI 冒充受访者时，会回避有争议的答案，回答也更单一。真人有 72.0% 选「脸」，Claude、GPT 分别只有 2.9%、6.8%。

### [S2Bench: Evaluating Large Language Models for Survey-Grounded Social Simulation](https://arxiv.org/abs/2612.30427)

日期：2026 年 12 月 18 日。来源：周报第 1 期。

这个基准检验：让 AI 扮演真实的人来回答问卷，能否代替真人做社会实验。它整合了 15 类调查、40 年的数据，接近 4 亿条「受访者—问题—回答」记录，测试了 13 个大模型，最好的准确率也只有 40% 到 52%。告诉模型这个人的人口特征和以前的回答会有帮助；但模型变大以后提升会变慢，让它多思考一会儿也几乎没用。

### [Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling](https://arxiv.org/abs/2612.24593)

日期：2026 年 12 月 15 日。来源：周报第 1 期。

研究者先用传统的社会学模拟模型找出哪些条件有利于合作，再让大模型智能体去跑同样的场景，看一群 AI 会不会自己形成合作的规矩。结果发现，互相学习别人的做法、共同形成规范，确实能让 AI 群体更合作。可以理解成：先用简单的沙盘推演找规律，再看有语言能力的 AI 会不会照着走。
