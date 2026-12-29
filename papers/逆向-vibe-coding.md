# 逆向 vibe coding

这个方向关注：不靠抄源码，而是通过试用、对照和检查，把软件或游戏里真正重要的行为弄清楚，并在改版、重写或长期维护时尽量保住这些行为。

同一篇论文只收录一次。周报里出现过的论文放在「周报论文」；专题检索新增的论文按子主题分组。各节内按时间从新到旧排列。

## 周报论文

### [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)

来源：周报第 2 期；专题检索（2026-12-28）也收录，并归入「版本间有价值的行为差异」「重写与迁移中保留体验」。

评测用了 65 个网页 3D 游戏、529 轮需求变更，并按需求历史决定每个构建该测什么。53 个通过最后一轮测试的版本里，有 25 个悄悄丢掉了早先仍有效的需求。

### [Spec Decay in OpenSpec: An Empirical Study of Spec-Code Contradictions](https://arxiv.org/abs/2612.40537)

来源：周报第 2 期；专题检索（2026-12-28）也收录，并归入「好体验转成行为契约」「长期维护成本与返工」。

在 257 个规格驱动仓库中，规格后来与测试相矛盾的比例是 10.1%，与代码相矛盾的比例是 7.7%。这些矛盾由三个 AI 判定，人工抽查约一半到六成属实。

### [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](https://arxiv.org/abs/2612.39766)

日期：2026 年 12 月 23 日。来源：周报第 1 期。

问题是：AI 能不能像人逛网站一样，只通过浏览器操作一个网站、不看源码，再照着做出一个外观和功能都一样的离线复制品？研究者准备了 70 个完整网站，每个任务给 AI 16 小时。结果 8 个前沿模型的总通过率只有 7.3% 到 26.1%；最好的模型能还原大部分单个页面，但多步交互流程只通过了 21.8%。

### [Vibe-It: Tracking AI Code Contributions and Developer Decisions across Revisions](https://arxiv.org/abs/2612.39567)

来源：周报第 2 期；专题检索（2026-12-28）也收录，并归入「未记录的设计灵感」。

这是一个 VS Code 插件，记录提交之间 AI 的修改和开发者的决定；代码一改，相关评审会自动标为过期。文中没有效果实验。

### [ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947)

日期：2026 年 12 月 21 日。来源：周报第 1 期；专题检索（2026-12-28）也收录，并归入「重写与迁移中保留体验」。

范围比只重建网站更大：37 个成熟应用，包括网页应用、桌面文档软件、媒体软件和命令行界面程序；AI 只能把原软件当黑盒去摸索，8 小时内从零写出一个独立实现，验收按完整使用场景进行。最好的成绩是 69.1 分（满分 100），11 个模型里有 7 个最好也低于 35 分。AI 尤其不擅长靠视觉操作的桌面软件，也经常判断错还剩多少时间、做完了没有；模型常漏掉复杂行为变体，差分验证能提升覆盖。

### [Porting a Production CFD Code from Fortran to C++ Using a Self-Hosted LLM with Bitwise Validation](https://arxiv.org/abs/2612.30539)

日期：2026 年 12 月 18 日。来源：周报第 1 期。

一个真实案例：用自己部署的开源大模型加编程智能体，把约 11 万行 Fortran 写的流体力学程序移植成 C++；整个过程接近 vibe coding，人只下指令，不写、不改、也不审代码。花了 18 个工作日，最后新旧版本的数值输出逐位一致。作者也提醒，自建模型跑得不够稳定，而且「结果一致」是否可靠，取决于拿什么测试条件去比。

### [Building Better WebAssembly Decompilers with Large Language Models](https://arxiv.org/abs/2612.26703)

日期：2026 年 12 月 16 日。来源：周报第 1 期。

反编译是把机器能执行的代码翻译回人能读的代码；WebAssembly 是浏览器和很多平台上运行的一种中间代码，它的反编译工具一直比较落后。研究者先让编程 AI 帮忙改进开源工具 Ghidra 的插件，把能通过测试的样本从 13.8% 提到 88.1%；之后再让大模型去润色结果，如果没有「哪里错了」的反馈，正确率反而会下降，有测试反馈时能到 97.1%。结论是：AI 最有价值的是帮你造好工具，而不是每次都直接替你翻译。

## 专题检索

以下 34 篇来自 2026-12-27 和 2026-12-29 的专题检索，按子主题分组。

### 版本间有价值的行为差异

#### [DiffTestGen: Change-Directed LLM-Based Testing for Exposing Behavioral Differences](https://arxiv.org/abs/2607.16024)

来源：专题检索（2026-12-27）。

这是一种变更导向的大模型差分测试方法，用联合覆盖率把版本之间的行为差异暴露出来。

#### [SAGE: Semantic-Aware Gray-Box Game Regression Testing with Large Language Models](https://arxiv.org/abs/2512.00560)

来源：专题检索（2026-12-27）。

这是面向游戏的灰盒回归测试方法，结合大模型，按覆盖率与稀有度筛选用例，并按更新日志给用例排优先级。

#### [On Automating Video Game Regression Testing by Planning and Learning](https://arxiv.org/abs/2402.12393)

来源：专题检索（2026-12-27）。同时涉及「好体验转成行为契约」。

从游戏日志增量学习 PDDL 玩法模型，再用这个模型做回归测试。

#### [Mokav: Execution-driven differential testing with LLMs](https://doi.org/10.1016/j.jss.2025.112571)

期刊：Journal of Systems and Software，第 230 卷，2025 年 12 月。来源：专题检索（2026-12-29）。[开放预印本](https://arxiv.org/abs/2406.10375)

两个版本都能跑，怎样找到一个让它们给出不同答案的输入？Mokav 把实际执行结果反馈给大模型，让它继续寻找反例。在 1,535 对已知行为有差异的 Python 竞赛程序中，它为 1,255 对找到了反例（81.7%）。这个数字衡量找出已知差异的能力。其余程序对仍有差异，只是没找到能触发的输入。

### 未记录的设计灵感

#### [Reflection at Design Actualization (RDA): A Tool and Process For Research Through Game Design](https://arxiv.org/abs/2602.12887)

来源：专题检索（2026-12-27）。

在试玩当下自动录屏，并收集细粒度的隐性设计反思，方便事后回看当时为什么这样改。

#### [Building Software by Rolling the Dice: A Qualitative Study of Vibe Coding](https://arxiv.org/abs/2512.22418)

会议：ESEC/FSE 2026 录用。来源：专题检索（2026-12-27）。同时涉及「长期维护成本与返工」。

这是一项对 Vibe Coding 的实证研究，分析其中的随机性，以及像掷骰子一样反复试、反复改的迭代方式。

#### [Using provenance and replay for qualitative analysis of gameplay sessions](https://www.sciencedirect.com/science/article/abs/pii/S1875952124001460)

来源：专题检索（2026-12-27）。

Prov-Replay / PinGU Replay 把回放和事件因果溯源图放在一起，用来同步复盘试玩中出现的意外体验。

### 对照试玩形成设计意图

#### [Playfulness as Feedback for Agentic Game Development (Play2Evolve)](https://arxiv.org/abs/2611.33457)

来源：专题检索（2026-12-27）。

用好玩度作为反馈，驱动游戏原型递归演化。首次得分 50.81，演化后为 60.05。

#### [PREFER: From Player Experience to Personalized Game Refinement](https://arxiv.org/abs/2610.19213)

来源：专题检索（2026-12-27）。

把多维玩家体验拆开，用来指导游戏规则修改。平均偏好评分提升 9.2%。

#### [Boosting Mixed-Initiative Co-Creativity in Game Design: A Tutorial](https://arxiv.org/abs/2401.05999)

来源：专题检索（2026-12-27）。

这是一份教程，讲游戏里人和工具一起创作时，交互该怎么设计。

#### [Preference-Learning Emitters for Mixed-Initiative Quality-Diversity Algorithms](https://arxiv.org/abs/2210.13839)

来源：专题检索（2026-12-27）。

从设计师历次挑选的候选方案里学习隐性偏好，再用这些偏好引导后续探索。

#### [Automatic Playtesting for Game Parameter Tuning via Active Learning](https://arxiv.org/abs/1908.01417)

来源：专题检索（2026-12-27）。

用主动学习减少玩法参数调优所需的试玩次数。

### 好体验转成行为契约

#### [Multi-Agent Specification-based Metamorphic Testing of FMU-Based Simulations](https://arxiv.org/abs/2605.25101)

会议：IEEE COMPSAC MET 2026。来源：专题检索（2026-12-27）。

当仿真没有唯一标准答案时，用蜕变关系来验证结果是否合理。

#### [PX-MBT: A framework for model-based player experience testing](https://www.sciencedirect.com/science/article/pii/S0167642324000315)

来源：专题检索（2026-12-27）。同时涉及「重写与迁移中保留体验」。

把玩家情绪如何随过程变化，写成可以自动验证的体验断言。

#### [Adversarial Specification Mining (DICE)](https://arxiv.org/abs/2103.15350)

期刊：ACM TOSEM 2021。来源：专题检索（2026-12-27）。

用对抗反例测试淘汰站不住的伪规格，并补全很少出现的运行轨迹。

#### [The Daikon system for dynamic detection of likely invariants](https://www.sciencedirect.com/science/article/pii/S016764230700161X)

来源：专题检索（2026-12-27）。

从程序运行轨迹里动态找出很可能成立的不变量，可作为行为契约的初稿。

### 重写与迁移中保留体验

#### [GameRecreationBench: Can Multimodal Coding Agents Recreate Games through Interactive Play?](https://arxiv.org/abs/2611.41733)

日期：2026 年 11 月 30 日，arXiv 预印本。来源：专题检索（2026-12-29）。

让智能体只看画面、用键鼠试玩，再用 Godot 重建游戏。研究覆盖 100 款开源游戏，其中 48 款为 3D。七套系统中最高得分为 55.12/100。表现最好的系统在开场场景拿到 69.9% 的分数，深入游玩后只有 45.7%。很多玩法在试玩时根本没被发现。验收时值得专门覆盖后期关卡、隐藏分支和不同模式。

#### [LLM-Assisted Software Migration: from Module-Level Transformation to Repository-Level Integration](https://arxiv.org/abs/2611.29942)

来源：专题检索（2026-12-27）。

综述 96 份文献，区分模块级改造和整仓集成，也区分「单元测试通过」和「运行时行为等价」。

#### [The Code of Theseus: Can Agents Rebuild Software from Recovered Design Documents?](https://arxiv.org/abs/2610.20068)

日期：2026 年 10 月 14 日，arXiv 预印本。来源：专题检索（2026-12-29）。

研究者从 10,764 个仓库恢复设计资料，另在 29 个 Commit0 程序库上做重建实验。智能体能看到接口契约和部分测试。补充恢复出的需求和架构后，重建结果的模块结构更接近原版（F1 从 0.54 升到 0.63），隐藏测试通过率从 33.7% 到 35.8%，差异不显著。架构还原与行为还原需要分别验收。

#### [Certifying Repeatable Entry-Replay Witnesses for COBOL-to-Java Migration](https://arxiv.org/abs/2610.27272)

来源：专题检索（2026-12-27）。

用端到端回放做迁移门禁，并做了注错实验：抓出 47.6% 的缺陷，但漏掉了舍入精度方面的缺陷。

#### [Agentic Method for Deterministic Validation of Legacy Code Migration (Locksmith Loop)](https://arxiv.org/abs/2607.28271)

来源：专题检索（2026-12-27）。

在双环境里把旧版当作确定性裁判，再让智能体搜索那些平时走不到、被锁死的分支。

#### [On Determinism of Game Engines used for Simulation-based Autonomous Vehicle Verification](https://arxiv.org/abs/2104.06262)

来源：专题检索（2026-12-27）。

剖析用于仿真验证的游戏引擎为什么会跑出不确定结果，并提出可接受方差域方法。

### 独立盲审与迭代纠偏

以下 8 篇来自 2026-12-29 补充检索。自我修订、独立评审与外部验证分别回答不同问题。多轮评审研究也不一定隐藏作者或前轮结论。

#### [When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents](https://arxiv.org/abs/2612.02313)

来源：arXiv 预印本，2026 年 12 月。

研究比较六类反馈。难题上，模型自行生成的失败测试在迭代反馈中表现最好，但相同推理预算下，并行提出多个候选再择优的效果更好。评估多轮返工时，应给对照组同样的预算。

#### [AI Code Review Requires Revision-Aware Evidence of Concern Resolution](https://arxiv.org/abs/2611.23275)

来源：arXiv 预印本，2026 年，立场论文与合成实验。

一条评论被关闭，或者被评论的代码行发生变化，都无法证明缺陷已修复。作者在合成的版本历史里跟踪 441 个问题，保存验证依据，并在相关依赖变化时重查。对真实团队的成本和复发率仍需另外验证。

#### [From Static to Dynamic: Benchmarking Real-World Code Review with MCR-Bench](https://arxiv.org/abs/2608.27442)

来源：arXiv 预印本，2026 年 8 月。

研究整理了五种编程语言、2,269 个真实多轮审查任务，逐轮标出缺陷状态。轮次增加后，模型更难判断旧问题是否还在、何时被修好。评价多轮审查时应逐个跟踪缺陷，不能只看最后一轮有没有意见。

#### [Self- and Other-Labels Induce Bidirectional Bias in LLM Judges](https://arxiv.org/abs/2608.18091)

来源：arXiv 预印本，2026 年。

十个模型评价叙事约束选择。控制质量后，仅仅把同一结果标为自己或别人所作，就能让评分向相反方向移动。这为隐藏作者标签提供了动机，但没有测量真实代码审查中的漏报率。

#### [SWE-Review: Closing the Loop on Issue Resolution with Agentic Code Review](https://arxiv.org/abs/2607.06065)

来源：arXiv 预印本，2026 年 7 月。

审查智能体阅读任务和候选改动，主动检查仓库，给出接受或退回的理由，再把可操作的意见交回修改方。论文分别考察评审判断是否正确，以及修改后能否真正解决原问题。这里验证了审查与修改的配合，没有单独证明隐藏前轮意见的收益。

#### [Is Three the Magic Number? An Empirical Evaluation of LLM-Based Repair Loops](https://arxiv.org/abs/2607.05197)

来源：arXiv 预印本，2026 年 7 月。

在论文测试的代码生成、测试生成和代码翻译工作中，前三到四次修复贡献了大部分收益，随后相对有限。作者强调反馈和流程的影响。换模型、换任务时应重新计量每轮新增修复、耗时和费用。

#### [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)

来源：NeurIPS 2023。

同一个模型先给出答案，再给自己反馈并修订。适合用作独立审查实验的同模型自改对照，帮助判断换评审、隔离上下文是否值得额外成本。

#### [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)

来源：2023 年，链接为 arXiv 版本。

智能体把任务反馈转成文字经验，供下次尝试参考。应用到多人审查时，可分别考察修改方保留已证实的失败经验、评审方先独立判断再接触历史这两项设计。

### 长期维护成本与返工

#### [Untangling the Spaghetti Code in Game Development: A Review of Challenges and Academic Solutions](https://arxiv.org/abs/2609.30349)

来源：专题检索（2026-12-27）。

综述 34 篇游戏代码质量研究，指出测试率偏低，以及工具难以被实际采用。

#### [Vibe Coding in Practice: Flow, Technical Debt, and Guidelines for Sustainable Use](https://arxiv.org/abs/2512.11922)

来源：专题检索（2026-12-27）。

提出 Vibe Coding 里「进入心流」和「欠下技术债」之间的权衡，并指出缺少设计理由是核心诱因。

#### [Living With Technical Debt—A Perspective From the Video Game Industry](https://www.computer.org/csdl/magazine/so/2021/06/09508260/1vQzjWdCQLK)

期刊：IEEE Software 2021。来源：专题检索（2026-12-27）。

对游戏业的实证调研：大家普遍意识到技术债，但很少系统地去还。

#### [Are the Old Days Gone? A Survey on Actual Software Engineering Processes in Video Game Industry](https://arxiv.org/abs/2009.02448)

来源：专题检索（2026-12-27）。

基于 20 份游戏开发事后复盘，整理实际开发流程与返工的分析方法。
