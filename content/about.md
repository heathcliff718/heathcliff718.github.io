---
title: "About"
layout: "page"
ShowReadingTime: false
ShowBreadCrumbs: false
---

## 这里是谁

一个正在系统自学 AI/ML 的研究者。

不是在校学生，也不是科班出身的算法工程师——只是对大模型的底层运作方式感到好奇，然后认真地给自己规划了一年的学习路线，从线性代数一路走到 LLM 后训练。

---

## 一年在做什么

制定了一张覆盖 12 个月的学习路线图，分六个阶段推进：

| 阶段 | 内容 |
|------|------|
| 数学与 ML 基础 | 线性代数、概率论、经典机器学习、训练直觉 |
| 深度学习基本功 | PyTorch、CNN / RNN / Attention / Transformer 入门 |
| 视觉与训练基本功 | CS231n、backprop、优化、regularization |
| RL 理论基础 | MDP、Bellman、策略梯度、PPO |
| LLM 核心 | Tokenizer、预训练、推理、评测（CS336 主线） |
| MiniMind 改造 | SFT、DPO / GRPO 后训练，base → SFT → DPO 实验对比 |

用的材料以 **D2L 动手学深度学习**、**CS231n**、**CS336** 为主线，**PRML** 和花书作为理论字典按需查阅，贯穿全年的项目是 **MiniMind**——一个可以从头跑通、读懂、改造的小型 LLM。

---

## 为什么写博客

学习路线规划好之后，真正难的是**输出**。

每周要有可见产出——一个 notebook、一张 loss curve、一篇源码阅读笔记，或者一个 GitHub commit。这个博客是其中一种输出形式：把 Obsidian 里的草稿整理成公开可读的文章，逼自己把模糊的理解变成清晰的表达。

会写的内容大概包括：
- LLM 核心组件的原理与实现（Tokenizer、位置编码、Attention、Normalization……）
- 论文精读笔记（Transformer、LoRA、DPO、GRPO 等）
- CS336 / CS231n 课程的学习记录与实验复盘
- 偶尔的工具向文章，比如这个博客本身是怎么搭起来的

---

## 一年后想到哪里

年底的目标很具体：

1. 能从 token 到 logits 完整讲清楚 Transformer language model
2. 能从零实现并训练一个 tiny Transformer LM
3. 完成 MiniMind 的 SFT + DPO 后训练，写出三阶段实验对比报告
4. 至少发布 2–3 篇有实质内容的技术文章

做不做得到，一年后见。
