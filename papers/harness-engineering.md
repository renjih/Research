# Harness engineering

这个方向关注模型外面那层脚手架：它怎样接手有确定规则的判断、怎样在长对话里出错，以及换一套脚手架后，同一个模型的行为会差多少。

同一篇论文只收录一次。按时间从新到旧排列。周报第 2 期未给出单篇日期，按该期覆盖区间排在第 1 期已标注日期的论文之间。

### [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)

日期：2026 年 12 月 24 日。来源：周报第 1 期。

这个基准让 AI 根据做过的任务修改自己的开源脚手架，模型本身不变，然后在没见过的新任务上检验效果。Claude Opus 5 在新任务上提升了 8.33 个百分点；GPT-5.5 总体只提升 0.55 个百分点，在科学类任务上训练时变好了，换到新任务反而下降了 8.33 个百分点。说明自我改进有苗头，但很容易只是把练过的题做熟了。

### [DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses](https://arxiv.org/abs/2612.39844)

来源：周报第 2 期。

固定模型、只换 harness 做对照。10 个 harness 都有越权行为，比例从 0.2% 到 17.0%。已提交 13 个修复，其中 2 个已合并。

### [The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739)

日期：2026 年 12 月 23 日。来源：周报第 1 期。

让 AI 操作电脑或控制机器人时，每一步都问大模型会很慢；这个开源平台把决策分成三层：先用写好的代码和程序处理，再交给训练好的小技能模型，最后才轮到大模型。大模型的主要工作是写程序，程序自己去感知、行动和检查结果。在一次从空手开始的通关测试里，它一次完成最终目标，用时 46 分 02 秒，没有死亡；它的反射反应时间中位数是 0.001 秒，而大模型回复一次的中位数是 2.25 秒。

### [Session Master Kit: Running a Long-Lived Autonomous Loop](https://arxiv.org/abs/2612.39690)

来源：周报第 2 期。

长期运行的主会话负责规划审查，多家 AI 干活，任务记录只追加、不改旧条目。单人在 4 个项目里处理了 1,498 个任务，完成 1,409 个。这不是对照实验。

### [Self-Induced Livelock in LLM Agent Harnesses](https://arxiv.org/abs/2612.29384)

日期：2026 年 12 月 17 日。来源：周报第 1 期。

AI 对话太长时，脚手架会把旧内容压缩成摘要，这可能把 AI 正需要的文件丢掉；AI 重新读一遍，又触发压缩，又丢掉另一个文件，于是来回打转，永远做不完。研究者在 6 个已发布的脚手架里复现了这种死循环，其中一次运行白白消耗了 1.32 亿个输入 token。他们还做了一个监控器，能及时发现并叫停这种循环。

### [Harness engineering as a capacity substitute for small language models on commodity hardware](https://arxiv.org/abs/2612.27703)

日期：2026 年 12 月 15 日。来源：周报第 1 期。

这篇直接讨论 harness engineering 这个概念。作者认为，对只能在普通电脑上跑小模型的场景，模型外面那层脚手架可以把所有有确定规则的判断从模型手里接过来，交给可检查的程序去做。在普通四核 CPU 上测试 0.8B 到 4B 的小模型，加上完整脚手架后，小模型的准确率从 17%–37% 提升到 75%–85%；一个带脚手架的 1B 模型，比不带脚手架的 4B 模型更准，延迟只有后者的约四分之一。
