# 精读论文分享：AI-Researcher: Autonomous Scientific Innovation
论文链接：

[https://arxiv.org/pdf/2505.18705](https://arxiv.org/pdf/2505.18705)

## 文章内容

### Abstract + Inrtro + Conclusion

1.  实现了一个全自动的research agent system(from literature review to pulication-ready manuscript preparation)，取名叫‘AI-Researcher’
2.  构造了Scientist-Bench：可以用于评测research agent system，benchmark评测的research领域主要是AI相关
3.  AI-Researcher智能体系统在开放问题上表现比follow guided idea更好

### Detailed Reading

1.  Scientist-Bench的构造：

    1.  选取一些领域中的优秀顶会文章（target paper y），提取出每篇文章的core research questions（agent instruction I）
    2.  Bench的任务分为两个level

        1.  level1: 可用信息 = Reference papers(15-20 relevant references from target paper y) + Instruction
        2.  level2:可用信息 = Reference papers(15-20 relevant references from target paper y)

2.  Evaluation:

    1.  Stage 1: 检查生成的代码能否执行
    2.  Stage 2: 评估文章的贡献大小(Compare with target paper y)

3.  The AI-Researcher Framework

    1.  Literature Review
    2.  Idea Generation: 取了个很高大上的名字'Divergent-Convergent Discovery'，但是实质上就是让system先生成5个idea，然后根据一定的规则来选取了一个？
    3.  New Algorithm Design, Implementation and Validation：

        1.  也是比较经典的一个agent产生想法，一个agent实现代码，一个agent验证反馈；
        2.  在validation方法的时候先在小dataset上验证，然后再全面验证；若多次验证都不行，则标记为代码'infeasible'（其实这里我有一点疑惑，代码infeasible的话就中断结束了，还是会换一个idea继续做其他的paper；因为最近在忙其他事，也来不及深入看代码了，有友友知道的话欢迎留言）

4.  Automated Scientific Documentation：这里会遇见上下文管理的问题

    1.  Synthesize Research Artifacts
    2.  Template-Guided Structure
    3.  Hierarchical Documentation Process（就是说把复杂写作分解为多个模块）

5.  Experiments:作者提出了六个问题，然后一一解答，总体上大概是以下这些结论

    1.  AI-Researcher Framework略低于人类，但是大概达到了人类水平（基于他们的benchmark得出的结论，其中有一个'comparable'的概念，不过我不太确定这个comparable是有多comparable，从分数上来看是1分以内（全集分数是从-3 ~ +3））
    2.  AI-Researcher Framework在开放问题更出色
    3.  缺陷：

        1.  常常忽略sota技术（还是喜欢被训练过很多次的简单的技术）
        2.  理论分析能力有限（常常只关心表层的算力和复杂性问题）
        3.  Mathematical Formalism Limitations：总是喜欢用标准的东西，而不是自己去根据特定领域去设计数学基础
        4.  Sequential Logic Limitations: llm内在的幻觉 + 在面对复杂问题时总是喜欢关注描述等等，反正就时没有novel的理论见解和认知上的突破

6.   **Future Research Directions:** 

    1.   **domain-specialized model optimization through targeted fine-tuning on research corpora to enhance field specific knowledge representation and reasoning patterns（大概就是说还是做细分领域，目前基模能力很难做到general?）** 
    2.   **development of sophisticated agent frameworks that augment base model capabilities with structured workflows verification mechanisms, and specialized reasoning modules designed for scientific inquiry domains(继续完善workflow，增强相关的reasoning模块)** 

7.  Implementation Fidelity Issues in Multi-turn Code Generation

    1.  发现了一个问题：模型其实知道某个知识，但是在多轮对话中容易忘掉（单轮是可以的）
    2.  未来的可能解决：

        1.  预训练和后训练的时候引入多轮agentic tasks
        2.  develop evaluation metrics for implementation fidelity
        3.  实现检查机制，避免过早结束

8.  Memory Management Challenges in Extended Scientific Workflows

    1.  Scientific discovery needs both the internal memory capability(context window) and external memory management systems of the underlying architecture
    2.  Architecture limitation: 就是说单单使用上下文窗口这样的model内置的东西，不太能解决好long-horizon的问题
    3.  Information Retrieval Barriers: 前期很多重要的实验日志被压缩，导致关键信息缺失，这非常麻烦
9.  Future Directions: 其实也就是基模提升和context engineering?

    1.  Advanced Memory Systems
    2.  Fundamental Model Improvements

10.  Evaluation Frameworks for Automated Scientific Systems

    1.  现在的reviewer agent还是不能很好地去把控论文的quality dimensions——including novelty, feasibility and potential impact
    2.  反而对论文风格、格式等比较看重

  

## 个人思考

1.  在ai-research中应用LLM/Agent是非常很难办的，因为solution space和reward都很难去确定，需要一种“meta cognitive”的能力；这也是文章中提到的观点，这个能力的缺失也是LLM一直以来的缺陷
2.  AI-Research的关键之一是怎么让AI来beyond human cognitive从而complement人类；一个人的认知总是有限的，但是LLM的知识储备能够弥补这一点，所以无论是自己在research过程中使用LLM，还是去研究ai-research，一个很重要的mindset大概应该是怎样让LLM来弥补人类的知识缺口，去完成人类很难做到的事
3.  Document Agent或许值得好好挖掘，如何更好地进行上下文管理，才能让agent发挥更好的作用
4.  Reasoning, Context Engineering, Foundation Model... 瓶颈还是在这些老生常谈的问题
5.  目前设计Agent System，大抵就是必须不断堆各种模块？让每个agent只做那么一件事情？
6.  现在构建出来的agent system能力我感觉还是主要取决于foundation model和context engineering， 所以在构建的时候必须去思考，这个框架怎么才能unleash model的能力，什么样的框架才能够不被基模提升而打败（要去做未来一两年，甚至更多年的基模提升，也提升不了的东西）；context engineering究竟要怎么搭建，有没有范式？能不能总结一些规律？

  