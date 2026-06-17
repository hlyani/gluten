# AI 大模型 / RAG / Agent / 后端工程面试面经

## 一、面试画像总结

你的能力栈可以包装成三个核心标签：

### 1. 大模型应用工程能力

你熟悉：

- RAG 全链路：文档解析、切片、Embedding、Milvus / FAISS、BM25、HNSW、混合检索、Reranker、Metadata 过滤、RAGAS 评估
- Agent 系统：LangChain、LangGraph、AutoGen、LlamaIndex、SmolAgents、多 Agent 编排、工具调用、状态管理
- Prompt Engineering：提示词版本管理、结构化输出、JSON Mode、Pydantic Schema、自动化评测
- LLM 推理优化：vLLM、KV Cache、Prefix Caching、PagedAttention、Continuous Batching、TTFT 优化
- 微调：SFT、LoRA、QLoRA、DPO、RLHF、LLaMA-Factory

面试时要突出：**你不是只会调 API，而是懂检索、推理、微调、评估、部署和生产稳定性。**

### 2. 后端与工程化能力

你熟悉：

- Python：FastAPI、asyncio、Pydantic、多线程、多进程、多协程
- Java：Spring Boot / Cloud、IOC、AOP、Nacos、Sentinel、Gateway、Seata、RabbitMQ
- 数据库：MySQL、Redis、Sharding-JDBC、事务、索引、SQL 优化
- 部署：Docker、Linux、Git、SSE 流式输出

面试时要强调：**你能把 AI 能力封装成高并发、可监控、可扩展、可落地的服务，而不是只做 Demo。**

### 3. 数据与 AI 融合能力

你具备大数据底座：

- Spark、Flink、Hive、Kafka、Kudu、StarRocks、ClickHouse、Doris
- 数仓建模、数据治理、TB / 百亿级数据处理
- AI Agent + 数据质检、生产流程自动化

适合包装成：

> 我擅长把企业已有的数据资产通过 RAG / Agent / 大模型推理能力做智能化改造。

---

## 二、自我介绍模板

> 面试官您好，我主要做 AI 应用工程和后端系统开发。技术栈上，我熟悉 Python、FastAPI、LangChain、LangGraph、Milvus、vLLM，也有 Java Spring Cloud 微服务和大数据平台经验。
>
> 在大模型方向，我比较熟悉 RAG、Agent、多模型推理服务、Prompt 工程、结构化输出、LoRA / QLoRA 微调以及推理性能优化。比如 RAG 这块，我能完整负责从文档解析、Chunking、Embedding、Milvus 向量检索、BM25 混合召回、Cross-Encoder Rerank、Metadata 过滤，到最终答案生成和评估调优的全链路。
>
> Agent 方面，我使用过 LangGraph / LangChain 设计多节点状态图，包括任务拆解、工具调用、状态持久化、异常监管、人机审批和 SSE 流式输出。
>
> 工程落地方面，我熟悉 FastAPI 异步服务、Docker 部署、vLLM 推理服务封装，也了解 KV Cache、Prefix Caching、PagedAttention、Continuous Batching 等推理优化机制。整体上，我更偏向把大模型能力真正落到企业业务系统里，而不是只做简单调用。

---

## 三、核心项目表达模板

### 项目描述模板

> 我做过一个企业知识库问答 / 数据智能分析 Agent 项目，目标是把企业内部的制度文档、业务文档、数据表说明和历史工单接入知识库，通过 RAG 和 Agent 实现自然语言问答、任务拆解和自动化处理。
>
> 技术架构上，后端使用 FastAPI 提供无状态接口，LLM 推理通过 vLLM / OpenAI-compatible API 接入，RAG 使用 Milvus 做向量检索，同时结合 BM25 做关键词召回，再通过 bge-reranker / Cross-Encoder 做精排。Agent 编排层使用 LangGraph，把流程拆成 Query Rewrite、Retriever、Reranker、Answer Generator、Tool Calling、Human Approval 等节点，并通过 Checkpointer 做状态持久化。
>
> 在效果优化上，我做了 Chunk 策略优化、Metadata 过滤、dense_weight 权重调优、Reranker 阈值控制、负样本评估和 Prompt 版本管理。性能方面，通过异步并发、SSE 流式输出、Prefix Caching、Token 分级控制和模型路由优化 TTFT 与整体响应时间。
>
> 最终这个系统解决了企业内部知识检索效率低、答案不可控、流程依赖人工的问题。

---

# 四、高频面试问题与参考回答

## 1. RAG 是什么？完整链路怎么设计？

**回答：**

RAG 是 Retrieval-Augmented Generation，核心思路是在大模型生成前，先从外部知识库检索相关上下文，再把上下文和用户问题一起交给 LLM 生成答案。

完整链路一般包括：

1. 文档接入：PDF、Word、网页、数据库、工单等
2. 文档解析：提取正文、表格、标题、层级结构
3. 文档切片：固定长度切片、语义切片、标题层级切片、滑动窗口
4. 向量化：使用 Embedding 模型生成向量
5. 建库：写入 Milvus / FAISS / ES，同时保存 metadata
6. 召回：Dense Retrieval、BM25、Hybrid Search、Metadata Filter
7. 精排：Cross-Encoder / bge-reranker
8. Prompt 组装：控制上下文长度、引用来源、回答格式
9. LLM 生成：流式输出、结构化输出、引用溯源
10. 评估优化：RAGAS、人工标注、Recall、Faithfulness、Answer Relevance

面试时可以补一句：

> 我理解 RAG 的难点不在“能不能搜到”，而在“召回是否完整、上下文是否干净、排序是否准确、答案是否忠实于原文”。

---

## 2. RAG 中 Chunk 怎么切？

**回答：**

Chunk 策略要根据文档类型决定。

常见方式有：

- 固定长度切片：实现简单，但容易切断语义
- 滑动窗口切片：通过 overlap 保留上下文
- 标题层级切片：适合制度文档、手册、合同
- 语义切片：根据段落、句子相似度或 Markdown 结构切分
- 表格特殊处理：表格不能简单按 token 切，否则行列关系会丢失

我一般会综合考虑：

- `chunk_size`
- `chunk_overlap`
- 文档结构
- 标题路径
- metadata
- embedding 模型上下文能力
- reranker 输入长度限制

例如制度类文档，我会保留：

```text
一级标题 / 二级标题 / 三级标题 + 正文内容 + 页码 + 文档来源
```

这样检索和答案溯源都会更稳定。

---

## 3. RAG 为什么需要混合检索？

**回答：**

因为 Dense Retrieval 和 Sparse Retrieval 各有优势。

Dense Retrieval 适合语义相似问题，比如用户换了一种表达方式，向量检索也能召回。

BM25 / 关键词检索适合精确匹配，比如：

- 编号
- 人名
- 产品型号
- 术语
- 错误码
- 法条条款

混合检索可以把两者结合起来。常见做法是：

```text
score = dense_weight * dense_score + sparse_weight * bm25_score
```

然后再送入 Cross-Encoder Reranker 做精排。

我会根据测试集调 `dense_weight`，例如语义问答多就提高 dense 权重，术语型、编号型问题多就提高 BM25 权重。

---

## 4. HNSW 是什么？为什么向量库常用它？

**回答：**

HNSW 是 Hierarchical Navigable Small World，一种近似最近邻搜索算法。

它的核心思想是构建多层图结构：

- 上层图节点少，用于快速跳转
- 下层图节点多，用于精细搜索
- 查询时从高层快速定位，再逐层向下逼近最近邻

优点是查询速度快，召回率高，适合大规模向量检索。

常见参数包括：

- `M`：每个节点连接的邻居数量，越大召回越好，但内存更高
- `efConstruction`：构建索引时的搜索宽度，越大构建越慢但索引质量更好
- `efSearch`：查询时搜索范围，越大召回越好但延迟更高

面试可以补充：

> 在生产中，HNSW 参数不是越大越好，需要在召回率、延迟和内存之间做权衡。

---

## 5. Cross-Encoder Reranker 和 Embedding 检索有什么区别？

**回答：**

Embedding 检索是双塔结构，问题和文档分别编码，然后通过向量相似度计算相关性。它的优点是快，适合大规模召回。

Cross-Encoder 是把 query 和 document 拼在一起输入模型，让模型直接判断相关性。它的效果通常更好，因为模型可以看到 query 和文档之间的细粒度交互，但速度较慢。

所以常见架构是：

```text
Embedding / BM25 召回 TopK → Cross-Encoder Rerank TopN → LLM 生成
```

比如先召回 Top 50，再精排成 Top 5 或 Top 10。

---

## 6. RAG 出现幻觉怎么解决？

**回答：**

我会从检索、Prompt、生成和评估四层处理。

检索层：

- 提升召回质量
- 使用混合检索
- 加 Reranker
- 使用 Metadata Filter
- 优化 Chunk 策略

Prompt 层：

- 明确要求“只能基于上下文回答”
- 无依据时回答“不知道”
- 要求引用来源
- 控制输出格式

生成层：

- 降低 temperature
- 限制最大 token
- 使用结构化输出
- 对关键字段做 Pydantic 校验

评估层：

- 构建问题集
- 加入负样本
- 评估 faithfulness、context precision、answer relevance
- 做人工抽检

可以这样总结：

> RAG 幻觉本质上通常不是单纯模型问题，而是检索质量、上下文噪声、Prompt 约束和评估闭环共同决定的。

---

## 7. LangChain 和 LangGraph 有什么区别？

**回答：**

LangChain 更像是 LLM 应用开发工具箱，提供 Prompt、Chain、Retriever、Tool、Agent 等组件，适合快速构建 RAG 或 Agent 原型。

LangGraph 更偏向复杂工作流编排，它基于状态图 StateGraph，可以显式定义节点、边、条件跳转和状态持久化，更适合生产级 Agent。

我一般会这样使用：

- 简单 RAG：LangChain 就够了
- 多步骤、多 Agent、有状态、有异常恢复：优先用 LangGraph
- 需要人机审批、任务回放、失败重试：LangGraph 更合适

---

## 8. LangGraph 中 StateGraph 怎么理解？

**回答：**

StateGraph 可以理解为一个有状态的工作流图。

它由几个部分组成：

- State：整个流程共享的状态，比如用户问题、检索结果、工具调用结果、历史消息
- Node：处理节点，比如 query rewrite、retriever、reranker、generator
- Edge：节点之间的流转关系
- Conditional Edge：根据条件动态决定下一步
- Checkpointer：持久化状态，支持恢复、回放、多轮会话

例如一个 RAG Agent 可以设计为：

```text
用户问题
 → Query Rewrite
 → Retriever
 → Reranker
 → 判断是否需要工具
 → Tool Calling
 → Answer Generator
 → Human Review / Final
```

---

## 9. 多 Agent 系统怎么设计？

**回答：**

多 Agent 不是简单堆多个角色，而是要明确职责边界和调度方式。

常见设计包括：

- Planner Agent：任务拆解
- Researcher Agent：检索资料
- Tool Agent：调用外部系统
- Writer Agent：生成回答
- Critic Agent：检查答案
- Supervisor Agent：统一调度、异常监管

我会重点关注：

- 状态共享
- 工具权限
- 任务终止条件
- 循环控制
- 错误恢复
- 人机审批
- 成本与延迟控制

比如在企业场景中，涉及写数据库、发邮件、审批流等高风险操作时，我会加入 Human-in-the-loop，让 Agent 先生成操作建议，用户确认后再执行。

---

## 10. Agent 容易失控怎么办？

**回答：**

Agent 失控常见原因有：

- 工具权限过大
- 缺少终止条件
- Prompt 约束不足
- 状态污染
- 循环调用
- 工具返回不可控

解决方式包括：

- 给每个工具定义严格 schema
- 限制最大循环次数
- 设置最大 token 和超时时间
- 做工具白名单
- 对高风险操作加审批
- 对输出做 Pydantic 校验
- 用 Supervisor 节点监控异常
- 使用 LangSmith 或日志追踪完整链路

一句话总结：

> 生产级 Agent 的关键不是“让模型自由发挥”，而是用工程约束把模型能力限制在可控边界内。

---

## 11. Prompt Engineering 你怎么做？

**回答：**

我做 Prompt 一般会分成几类：

- System Prompt：定义角色、边界和安全约束
- Task Prompt：定义任务目标
- Format Prompt：定义输出格式
- Few-shot Prompt：提供示例
- Negative Prompt / 反例：避免错误模式
- Tool Prompt：定义工具调用条件

在工程上，我会做：

- Prompt 版本管理
- 自动化评测
- 负样本集构建
- A/B 测试
- 输出结构化校验
- Prompt 与模型版本绑定

对于结构化输出，我通常会用：

- Pydantic Schema
- JSON Mode
- Function Calling
- 输出字段校验
- 异常重试和修复

---

## 12. Pydantic 在 LLM 项目中有什么用？

**回答：**

Pydantic 主要用于结构化输出校验和接口数据校验。

在 LLM 场景里，模型输出经常不稳定，比如字段缺失、类型错误、JSON 不合法。使用 Pydantic 可以定义明确 schema：

```python
class Answer(BaseModel):
    answer: str
    confidence: float
    citations: list[str]
```

LLM 输出后先解析成 Pydantic 对象，如果校验失败，可以触发：

- 自动修复
- 重试生成
- 降级处理
- 返回错误提示

这样能提高系统稳定性，尤其适合合同抽取、简历解析、工单分类、知识图谱抽取等任务。

---

## 13. 什么是 KV Cache？

**回答：**

KV Cache 是大模型推理时缓存 Transformer Attention 中 Key 和 Value 的机制。

在自回归生成中，模型每生成一个 token，都需要关注前面的 token。如果每一步都重新计算全部历史 token，成本很高。

KV Cache 会把历史 token 的 Key 和 Value 缓存下来，下一步生成时只需要计算新 token 的 Query，并复用历史 KV。

优点是：

- 降低重复计算
- 加速生成
- 对长上下文和多轮对话特别重要

但缺点是：

- 占用显存
- 并发请求多时容易造成显存压力
- 需要调度系统管理 KV Cache

---

## 14. Prefix Caching 是什么？

**回答：**

Prefix Caching 是对相同前缀 Prompt 的 KV Cache 复用。

很多业务场景中，System Prompt、工具说明、知识库模板是固定的。如果每次请求都重新计算这些前缀，会浪费大量计算。

Prefix Caching 可以把公共前缀对应的 KV Cache 缓存下来，新请求如果命中相同前缀，就可以直接复用，从而降低 TTFT。

它适合：

- 固定 System Prompt
- 固定工具描述
- 固定角色模板
- 多用户共享同一业务 Prompt

但要注意：

- Prompt 必须严格一致才能高效命中
- 动态内容不要放在前缀里
- 模板设计会影响缓存命中率

---

## 15. TTFT 是什么？怎么优化？

**回答：**

TTFT 是 Time To First Token，指用户发起请求到模型返回第一个 token 的时间。

优化方式包括：

- 使用 vLLM / TensorRT-LLM 等推理框架
- 开启 Prefix Caching
- 优化 Prompt 长度
- 减少不必要上下文
- RAG 只保留高质量 TopK
- 使用流式输出
- 模型分级路由
- 小模型处理简单任务，大模型处理复杂任务
- 合理设置 max_tokens
- 使用 Continuous Batching
- 缓存高频问题结果
- 异步并发处理检索、重排、工具调用

面试可以这样说：

> TTFT 不只由模型决定，RAG 检索、Rerank、Prompt 拼接、网络延迟和推理排队都会影响首 token 延迟。

---

## 16. vLLM 为什么快？

**回答：**

vLLM 的核心优化主要是：

- PagedAttention
- Continuous Batching
- 高效 KV Cache 管理
- OpenAI-compatible API
- 支持多请求高吞吐推理

PagedAttention 类似操作系统分页管理，把 KV Cache 拆成 block，避免连续显存分配导致的浪费。

Continuous Batching 可以动态把不同时间到来的请求加入 batch，而不是等一批请求全部结束后再处理下一批，从而提高 GPU 利用率。

所以 vLLM 在高并发在线推理场景中比普通 HuggingFace Transformers 推理更适合生产部署。

---

## 17. LoRA 和 QLoRA 有什么区别？

**回答：**

LoRA 是参数高效微调方法。它冻结大模型原始权重，只在部分线性层旁边加入低秩矩阵进行训练，从而大幅减少训练参数量。

QLoRA 是在 LoRA 基础上进一步把基础模型量化到 4bit，然后只训练 LoRA 参数。它的优势是显存占用更低，可以在较小 GPU 上微调大模型。

区别：

| 维度 | LoRA | QLoRA |
|---|---|---|
| 基座模型 | 通常 FP16 / BF16 | 4bit 量化 |
| 显存占用 | 较低 | 更低 |
| 训练成本 | 低 | 更低 |
| 精度风险 | 较小 | 量化可能带来一定影响 |
| 适用场景 | 常规 PEFT | 显存受限场景 |

---

## 18. SFT、RLHF、DPO 有什么区别？

**回答：**

SFT 是监督微调，使用人工构造的指令数据，让模型学会按照指定格式和任务回答。

RLHF 是基于人类反馈的强化学习，通常包括：

1. SFT
2. 训练 Reward Model
3. 使用 PPO 等强化学习算法优化模型

DPO 是 Direct Preference Optimization，直接使用偏好数据对模型进行优化，不需要显式训练 Reward Model，也不需要复杂的 PPO 流程。

对比：

| 方法 | 目标 | 数据 | 优点 | 缺点 |
|---|---|---|---|---|
| SFT | 学任务格式 | 指令-答案 | 简单稳定 | 对偏好对齐有限 |
| RLHF | 学人类偏好 | 偏好数据 | 对齐能力强 | 流程复杂、成本高 |
| DPO | 直接偏好优化 | chosen / rejected | 简洁高效 | 依赖高质量偏好数据 |

实际项目中：

- 先用 SFT 学业务格式和领域知识
- 再用 DPO 优化回答偏好
- RLHF 更适合大规模模型对齐平台

---

## 19. FastAPI 为什么适合 LLM 服务？

**回答：**

FastAPI 适合 LLM 服务主要因为：

- 原生支持 async / await
- 性能较好
- Pydantic 数据校验方便
- OpenAPI 文档自动生成
- 易于实现 SSE 流式输出
- 适合封装无状态接口
- 和 Python AI 生态兼容好

在 LLM 项目里，我通常会用 FastAPI 做：

- Chat API
- RAG 检索 API
- Agent 工作流 API
- 文件上传与解析接口
- SSE 流式输出接口
- 健康检查和监控接口

---

## 20. asyncio 在后端服务中怎么用？

**回答：**

asyncio 适合 I/O 密集型任务，比如：

- 调用 LLM API
- 调用向量数据库
- 调用外部工具
- 文件读取
- 网络请求
- SSE 流式输出

在 RAG / Agent 系统里，很多步骤可以异步化，比如：

```text
用户请求
 → 异步查询向量库
 → 异步 BM25 检索
 → 异步调用 Reranker
 → 异步调用 LLM
 → SSE 流式返回
```

需要注意的是：

- CPU 密集型任务不能简单用 asyncio，需要线程池、进程池或任务队列
- 不要在 async 函数里调用阻塞函数
- 要做好 timeout、异常捕获和取消任务处理

---

## 21. SSE 流式输出怎么实现？

**回答：**

SSE 是 Server-Sent Events，适合服务端持续向浏览器推送文本流。

LLM 场景中，模型生成 token 是逐步产生的，SSE 可以边生成边返回，降低用户感知延迟。

后端 FastAPI 可以用 `StreamingResponse` 返回：

```python
return StreamingResponse(generator(), media_type="text/event-stream")
```

前端可以使用：

```javascript
ReadableStream
```

或者 EventSource 解析流式数据。

要注意：

- 每个 chunk 要按 SSE 格式返回
- 连接断开要停止后端生成
- 要处理心跳包
- 要处理异常结束
- 要避免代理层缓存，比如 Nginx buffering

---

## 22. MySQL 索引优化怎么做？

**回答：**

MySQL 索引优化一般从几个方面入手：

- 根据 where、join、order by、group by 设计索引
- 使用联合索引遵循最左前缀原则
- 避免索引失效，比如函数计算、隐式类型转换、前置模糊匹配
- 使用 explain 分析执行计划
- 控制回表成本，必要时使用覆盖索引
- 大表考虑分区或分库分表
- 慢 SQL 结合业务访问模式优化

例如：

```sql
select * from orders 
where user_id = ? and status = ? 
order by create_time desc
```

可以设计联合索引：

```sql
(user_id, status, create_time)
```

---

## 23. Redis 在系统中怎么用？

**回答：**

Redis 常见用途包括：

- 缓存热点数据
- 分布式锁
- 限流
- 计数器
- Session 存储
- 排行榜
- 消息队列轻量场景

在 AI 系统中也可以用于：

- 会话状态缓存
- Prompt 模板缓存
- 高频问答缓存
- 用户限流
- Agent 中间状态缓存
- 任务队列状态管理

需要注意缓存一致性问题，常见策略是：

- Cache Aside
- 设置合理 TTL
- 删除缓存而不是更新缓存
- 防止缓存穿透、击穿、雪崩

---

## 24. RabbitMQ 在微服务中解决什么问题？

**回答：**

RabbitMQ 主要用于异步解耦、削峰填谷和可靠消息传递。

比如用户上传文档后，不需要同步等待解析、切片、Embedding、入库全部完成，而是：

```text
上传文档 → 写入任务消息 → 文档解析消费者 → Embedding 消费者 → 入库消费者
```

这样可以提高接口响应速度，也方便失败重试和任务扩展。

常见关注点：

- 消息确认 ACK
- 死信队列
- 重试机制
- 幂等处理
- 消息顺序
- 消息积压监控

---

# 五、面试官可能深挖的追问

## 追问 1：RAG 检索效果不好，你怎么排查？

**回答：**

> 我会先把问题拆成召回问题、排序问题、上下文问题和生成问题。
>
> 第一，看 TopK 召回里有没有正确 chunk。如果没有，说明是切片、Embedding、Query Rewrite、Metadata Filter 或混合检索权重问题。
>
> 第二，如果 TopK 有正确 chunk，但排序靠后，说明 Reranker 或融合排序有问题。
>
> 第三，如果正确 chunk 已经进入上下文，但模型答错，说明 Prompt 约束、上下文噪声或生成参数需要优化。
>
> 第四，如果模型回答格式不稳定，就用 JSON Mode / Pydantic Schema 做结构化约束。
>
> 我会用标准测试集记录每次调整前后的 Recall@K、MRR、Answer Relevance 和 Faithfulness。

---

## 追问 2：Agent 和普通工作流有什么区别？

**回答：**

> 普通工作流的路径通常是固定的，比如 A → B → C。Agent 的特点是可以根据上下文动态决策下一步，例如是否需要检索、是否需要调用工具、是否需要继续追问、是否需要人工审批。
>
> 但生产环境里我不会让 Agent 完全自由决策，而是会用 LangGraph 这类状态图框架，把可选路径显式定义出来，让模型只在有限范围内做决策，这样更稳定、更可控。

---

## 追问 3：你怎么做模型路由？

**回答：**

> 我会根据任务复杂度、成本、延迟和安全等级做模型路由。
>
> 比如简单分类、关键词抽取、格式转换可以走小模型；复杂推理、长文本总结、专业问答走大模型；涉及高风险操作时走更强模型并增加人工审批。
>
> 路由依据可以包括 query 长度、意图分类、历史成功率、用户等级、业务场景、模型当前负载等。
>
> 这样可以在保证效果的同时降低成本和延迟。

---

## 追问 4：如何评价一个 RAG 系统？

**回答：**

> 我会从检索质量、生成质量、用户体验和系统性能四个方面评估。
>
> 检索质量看 Recall@K、MRR、NDCG；生成质量看 Faithfulness、Answer Relevance、Context Precision；用户体验看答案可读性、引用准确性、拒答能力；系统性能看 TTFT、总延迟、QPS、GPU 利用率和错误率。
>
> 实际项目里，我会构建一批标准问题集，包括正样本、难样本和负样本，持续做回归评测。

---

## 追问 5：大模型微调什么时候比 RAG 更合适？

**回答：**

> 如果问题是知识更新、私有知识问答、文档问答，我一般优先用 RAG，因为知识可更新、可溯源、成本低。
>
> 如果问题是模型行为、输出格式、领域表达习惯、任务能力不足，比如客服话术风格、结构化抽取格式、特定领域分类能力，这时微调更合适。
>
> 很多企业场景不是二选一，而是 RAG + SFT 结合：RAG 解决知识问题，SFT 解决行为和格式问题。

---

# 六、最应该重点准备的 10 个问题

1. 你完整做过的 RAG 项目架构是什么？
2. RAG 的 Chunk、Embedding、Hybrid Search、Rerank 分别怎么优化？
3. LangGraph 和 LangChain 的区别是什么？
4. Agent 如何做状态管理、工具调用和异常恢复？
5. 如何降低 RAG 幻觉？
6. vLLM 的 PagedAttention 和 Continuous Batching 是什么？
7. KV Cache / Prefix Caching 如何优化 TTFT？
8. LoRA、QLoRA、SFT、DPO、RLHF 的区别是什么？
9. FastAPI 异步服务如何支撑高并发 LLM 请求？
10. 你如何评估一个大模型应用是否达到生产可用？

---

# 七、简历能力点建议重写版

## AI 大模型工程

- 熟练使用 Python、FastAPI、asyncio、Pydantic 开发高并发 LLM 后端服务，支持 SSE 流式输出、结构化输出和无状态接口设计。
- 熟悉 RAG 全链路，包括文档解析、Chunking、Embedding、Milvus / FAISS、BM25 混合检索、HNSW、Cross-Encoder Rerank、Metadata Filter、RAGAS 评估与 dense_weight 调优。
- 熟练使用 LangChain、LangGraph、AutoGen 等框架构建 Agent 系统，具备多 Agent 编排、StateGraph 状态管理、工具调用、Checkpointer 持久化、人机审批和异常监管经验。
- 熟悉 Prompt Engineering，具备提示词版本管理、自动化评测、负样本优化、JSON Mode / Pydantic Schema 结构化输出经验。
- 熟悉 LLM 推理优化，理解 KV Cache、Prefix Caching、PagedAttention、Continuous Batching，具备 vLLM 部署、TTFT 优化、Token 控制和多模型动态路由经验。
- 熟悉 SFT、LoRA、QLoRA、DPO、RLHF 等大模型微调和对齐方法，掌握 LLaMA-Factory 等训练工具。

## 后端与工程化

- 熟练掌握 Java、Spring Boot / Spring Cloud、Nacos、Sentinel、Gateway、Seata、RabbitMQ 等微服务技术栈。
- 熟悉 MySQL 索引优化、事务隔离、SQL 调优，熟悉 Redis 缓存、分布式锁、限流和缓存一致性设计。
- 熟悉 Docker、Linux、Git，具备 AI 服务容器化部署和生产稳定性优化经验。

## 数据与 AI 融合

- 熟悉 Spark、Flink、Hive、Kafka、StarRocks、ClickHouse、Doris 等大数据组件，具备数据治理、数仓建模和大规模数据处理经验。
- 具备将 AI Agent 应用于数据质检、知识检索、流程自动化和智能决策场景的落地经验。

---

# 八、面试回答策略

## 避免的表达

不要说：

> 我了解 RAG、Agent、微调、vLLM。

这样太泛。

## 推荐表达

应该说：

> 我做 RAG 时一般会从召回、精排、生成、评估四层优化。例如召回层会做 BM25 + Dense 混合检索，精排层用 bge-reranker，生成层用结构化 Prompt 和引用约束，评估层用标准问题集和 RAGAS 指标做回归。

## 建议多用关键词

- 全链路
- 生产级
- 可观测
- 可回放
- 可评估
- 可降级
- 状态持久化
- 混合检索
- 精排
- 负样本
- TTFT
- Token 成本
- 模型路由
- Human-in-the-loop
- 工程约束
- 业务闭环

---

# 九、压轴回答：为什么你适合这个岗位？

> 我认为自己比较适合大模型应用工程类岗位，原因有三点。
>
> 第一，我不只是会调用模型 API，而是熟悉 RAG、Agent、Prompt、微调、推理优化和评估的完整链路，能把一个大模型应用从 Demo 推到生产。
>
> 第二，我有比较扎实的后端工程能力，熟悉 FastAPI、异步并发、Java 微服务、MySQL、Redis、消息队列和 Docker 部署，能够考虑性能、稳定性、可扩展性和可维护性。
>
> 第三，我理解企业数据场景，熟悉大数据处理和数据治理，能把企业已有的数据资产和大模型能力结合起来，解决知识问答、流程自动化、数据质检、智能分析等实际业务问题。
>
> 所以我更偏向 AI 工程落地型候选人，能够同时理解模型能力、工程系统和业务场景。

---

# 十、建议背熟的项目架构图

```text
用户请求
  ↓
FastAPI 接口层
  ↓
意图识别 / Query Rewrite
  ↓
RAG 检索层
  ├─ BM25 关键词召回
  ├─ Milvus 向量召回
  ├─ Metadata Filter
  └─ Hybrid Score 融合
  ↓
Cross-Encoder / bge-reranker 精排
  ↓
LangGraph Agent 编排
  ├─ Planner
  ├─ Tool Calling
  ├─ Retriever
  ├─ Generator
  ├─ Critic
  └─ Human Approval
  ↓
LLM 推理层
  ├─ vLLM
  ├─ KV Cache
  ├─ Prefix Caching
  ├─ Model Router
  └─ SSE Streaming
  ↓
结构化输出 / Pydantic 校验
  ↓
日志追踪 / LangSmith / 评估集回归
```

这套架构说清楚，基本能覆盖大模型应用工程岗位 70% 以上高频面试点。
