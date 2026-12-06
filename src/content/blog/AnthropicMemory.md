
---
title: 'Anthropic Memory'
pubDate: 2026-12-06
description: 'Anthropic 在memory上的一些分享'
author: 'binlong Zhang'
tags: ["Agent", "LLM Engieering", "Agent Memory"]
---

不能算是新的话题，不过看起来Anthropic在这块也有发力，这一块对Agent来说，基本也算是长期需要的一个模块

# Memory notes

https://arxiv.org/abs/2504.13171
> 大意是在用户还没提出query时，针对上下文提前进行推理，预判用户query等从而降低后续用户query达到之后的响应速度
> 
> 本质上人类也是这么做的，但是 这个一般成本是比较高的，真正落地的话估计重点也在trade off


重要事件/会话标记，这里可以选用LLM微调，或者基于规则标记，以作为需要回忆/提炼的内容

# Memory can be a prediction about what the future will need
标题总结的很不错，这也侧面说明相对重复性的工作Memory会比较有效。

当然这里的重复的抽象程度决定了复用的复杂程度，越抽象复用性越好，细节越少，使用难度更大
> 这也侧面说明这一步需要比较强的推理能力，同时这也意味着记忆提取，尤其是抽象记忆，需要深度思考，需要强模型


Anthropic的post举例说记住已经验证的事实可以在未来工作时候省去check，这个收益的观点待商榷


可用的benchmark
https://continual-learning-bench.com/news/cl-bench-1-0/


也提到了一些失败后的经验总结是需要验证的，更抽象的知识或者经验也应该有逐渐验证的步骤，不过这个最好还是能离线做

# Claude has learned to judge salience

要尽量记录看不到的东西而不是可以显式获得的


# Steering Claude to write memory

引导模型使用记忆通常是有效的，但是引导模型记忆哪些内容不一定，其拉高了下限但是也压低了上限(尤其对一些比较强的模型，引导反而限制了他的能力)

![引导模型记忆哪些内容的结果：提示词示例与记忆相关引导效果](AnthropicMemory/anthropic-memory-guidance-prompt-example.png)

# Dreaming can correct memory
- Dreaming阶段用于测试和验证记忆
- 存在case不使用dreaming无法解决
    - 错误的记忆会导致其无法解决问题
    - Dreaming之后记忆会纠正，纠正后可以正常解决问题

# Dreaming can build new memory representations

- 这里说了下search和cluade自己Dreaming搭配起来效果更好，然在没有搜索的时候memory会非常有效
- wiki并非在所有场景都有用，主要有两点
    - 任务最好跨多个文档
    - 文档集本身比较适合抽象（否则容易膨胀）

# Dreaming can promote notes up the memory hierarchy
- 长期注入会话的记忆必须非常小心（足够精准、精简、小、索引）

# Dreaming can focus memory on a specific goal
- 提示模型Dreaming将来要解决的问题(如果使用场景是可预测的，可以获得不错的收益)

# Dreaming can fill in gaps a session leaves behind
- Dreaming可以跨会话的收集通用模式和纠错



---

- Dreaming的频率和范围很难控制可以
    - 让Dreaming尽可能集中在可能发生改动或者
    - 针对将来的任务集中调整
- 搜索交互历史作为也是一个记忆的选择，其和记忆/wiki搭配某些场景更有效