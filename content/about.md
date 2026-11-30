---
title: "关于"
url: /about/
hidemeta: true
ShowToc: false
ShowBreadCrumbs: true
disableShare: true
comments: false
---

我是月影，一名 AI 应用开发工程师。

这几年主要在做同一件事：把大模型塞进真实业务里，然后处理它带来的所有不确定性——检索不准、回答跑偏、动作越界、上线之后没人敢用。这个博客记录的就是这些过程中的设计决策和踩过的坑，不写入门教程。

## 做过的方向

<div class="about-cards">
<div class="about-card">
<h3>NL2SQL 查数<span class="about-time">2026.06 — 2026.10</span></h3>
<p class="about-problem">SQL 跑得通、结果也有值，但它答的可能不是用户问的那个问题。</p>
<ul>
<li>字段、指标、字段值三路召回先把范围缩小，再让模型写 SQL</li>
<li>写完之后把原问题藏起来，让它独立回译一遍「这条 SQL 在问什么」，再和原问题比对，对不上就拦下</li>
<li>回译这一步必须看不见原问题，否则它会自圆其说</li>
</ul>
</div>
<div class="about-card">
<h3>客服 Agent<span class="about-time">2025.12 — 2026.05</span></h3>
<p class="about-problem">Agent 最容易出的事故不是答错，是自作主张把事做错了。</p>
<ul>
<li>理解归模型，执行归代码：模型只输出结构化的意图，具体动作由代码按流程机执行</li>
<li>两段之间用一份带约束的意图结构隔开，动作边界因此是确定的——模型说错话，不会变成下错单</li>
</ul>
</div>
<div class="about-card">
<h3>RAG 检索系统<span class="about-time">2025.03 — 2025.09</span></h3>
<p class="about-problem">难的不是「召回不到」，是召回 10 条之后不知道该信哪条，也不知道什么时候该承认「资料里没有」。</p>
<ul>
<li>四路召回并跑：向量、HyDE、联网检索、知识图谱；用 RRF 融合，k=60，权重按各路可信度给到 1.0 / 1.0 / 0.5 / 0.7</li>
<li>rerank 之后做断崖检测：按分数落差切，gap 超过 0.15 就截断，保底留 3 条、最多 10 条</li>
<li>切片按 400 / 200 字上下限切，重叠只留一句，避免一段废话占满召回位</li>
</ul>
</div>
</div>

## 工程上的取舍

- **先跑完，再推字**：流式用伪流式实现（链路跑完、按 4 字 / 20ms 切段推），不为首字延迟牺牲链路完整性，多段 RAG 尤其如此。
- **参数写进配置，不写进故事**：切片粒度、断崖阈值、RRF 权重都是可以改的数，改完要能说清为什么改。
- **拒答是能力，不是失败**：检索不到就说检索不到，比编一段像样的答案便宜得多。

## 技术栈

| 分类 | 用的东西 |
|---|---|
| 语言与服务 | Python、FastAPI |
| 编排 | LangGraph（多段流程、状态机式节点） |
| 检索与存储 | Milvus、Qdrant、Elasticsearch、Neo4j |
| 模型 | BGE-M3 做向量，Qwen 系列做生成（本地与 API 混合） |
| 工程 | Docker、Git、Cloudflare Pages |

## 这个博客

写真实项目里的设计决策和踩过的坑，尽量写清「为什么这么定」，而不是「怎么调 API」。

不写入门教程，也不做框架功能罗列——那些东西官方文档更全。更新不定期，有想明白的事才写；订阅走 [RSS](/index.xml)。
