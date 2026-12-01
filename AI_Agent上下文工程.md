# AI Agent上下文工程：从提示词优化到上下文压缩的全链路实践

> 来源：腾讯云开发者社区 https://developer.cloud.tencent.com/article/2725308
> 作者：网渡科技 | 修改于 2026-08-13

---

## 引言：Agent真正的瓶颈，正在从"模型能力"转向"上下文能力"

过去两年，AI Agent工程实践中有一个非常明显的变化：开发者最初把主要精力放在模型选择、Prompt编写和Tool Calling上，而进入生产环境之后，真正让系统变得复杂的往往不是这些环节，而是**上下文管理**。

一个简单的聊天机器人，只需要把用户问题发送给大模型即可：

```
用户问题 → Prompt → LLM → 回答
```

但一个真正的企业级Agent通常需要同时处理：

- 当前用户请求
- 多轮对话历史
- 用户长期偏好
- 当前任务状态
- 历史任务结果
- 工具调用记录
- 数据库查询结果
- RAG检索结果
- 外部网页或API数据
- 系统规则 / 安全策略
- Agent自身产生的中间状态
- 其他Agent返回的信息

最终发送给模型的已经不再是一个简单Prompt，而是一套动态构建出来的 **Context Package（上下文包）**。

可以把Agent的一次模型调用抽象为：

```
C_t = S + I_t + H_t + M_t + R_t + T_t + O_t
```

| 变量 | 含义 |
|------|------|
| S | System Instruction，系统指令 |
| I_t | 当前用户输入 |
| H_t | 短期对话历史 |
| M_t | 长期记忆 |
| R_t | 检索结果 |
| T_t | 工具及其执行状态 |
| O_t | Agent运行过程中的其他状态 |

因此，Agent的核心问题已经从"怎么写一个更好的Prompt？"逐渐变成：

> **在有限Token预算下，如何让模型在当前任务中获得最有价值、最可靠、最及时的上下文？**

这就是**上下文工程（Context Engineering）**真正解决的问题。

> 研究发现，即使模型具备很长的上下文窗口，关键信息位于长上下文中间位置时，模型的利用能力仍可能明显下降——这就是著名的 **"Lost in the Middle"** 现象。

---

## 一、什么是AI Agent上下文工程

### 1.1 Prompt Engineering 与 Context Engineering 的区别

**Prompt Engineering** 主要关注：如何设计一段更好的提示词，让模型完成特定任务。

**Context Engineering** 关注的是：模型在某一次推理时，到底应该看到什么信息、以什么顺序看到、哪些信息应该被压缩、哪些信息应该实时检索、哪些信息应该永久保存。

这也是为什么一个Agent即使使用同一个模型，不同上下文架构可能产生完全不同的效果。

---

## 二、Agent上下文的完整生命周期

```
User Request
    ↓
Context Builder
    ↓
Short Memory / Long Memory / Retrieval
    ↓
Context Ranking
    ↓
Context Compression
    ↓
Token Budget
    ↓
Prompt Assembly
    ↓
LLM
    ↓
Tool Calling / Final Answer
    ↓
State Update → Memory Extraction → Context Persistence
```

**七个核心环节（Agent Context Pipeline）：**

1. 上下文构建
2. 上下文分层
3. 上下文检索
4. 上下文排序
5. 上下文压缩
6. 上下文装配
7. 上下文更新

---

## 三、第一层：上下文分层设计

最常见的错误是把所有信息都放进一个 `messages` 数组。更合理的方式是把Context拆成不同层级。

### 3.1 Immutable Context（静态层）

在Agent生命周期内基本不变化的内容：

```
Agent身份 / 系统规则 / 输出格式 / 安全策略 / 工具定义 / 业务规则
```

**关键原因**：很多模型平台支持 Prompt Cache。如果请求前面的内容频繁变化，会降低缓存命中率，增加成本和延迟。

推荐顺序：

```
稳定System Prompt → 稳定Tool Definition → 稳定业务规则 → 动态Context → 用户问题
```

---

## 四、第二层：短期记忆与长期记忆

### 4.1 Short-Term Memory

保存当前任务最近发生的事件，保留最近若干轮对话。

### 4.2 Working Memory

比聊天历史更重要——它不是"用户说了什么"，而是**Agent现在知道什么，以及任务进行到了哪一步**。

```json
{
  "goal": "设计订单系统",
  "payment": ["wechat", "alipay"],
  "distribution": { "enabled": true, "level": 3 },
  "database": "MySQL",
  "backend": "Go",
  "status": "architecture_design"
}
```

这类结构化状态比几十轮自然语言对话更加稳定。成熟Agent应该从 `Conversation as State` 升级到 `State + Conversation`。

> **不要让聊天记录承担数据库的职责。**

---

## 五、第三层：长期记忆策略

建立 **Memory Policy**，定义哪些信息值得长期保存：

```
用户明确偏好    → 长期记忆
临时问题        → 不保存
重要业务决策    → 长期保存
一次性闲聊      → 丢弃
```

可以定义 Memory Score：

```
Score = Importance × Recency × Relevance
```

当Score低于阈值时，不需要进入模型Context。

---

## 六、上下文检索：不是"搜索越多越好"

RAG系统经常存在误区：找到越多文档，模型信息越充分。

正确方向：

```
Information Retrieval → Context Selection（而非 Context Dump）
```

---

## 七、Context Ranking：给上下文排序

为每个候选Context计算综合评分：

```
Score_i = α×相关性(R) + β×可信度(S) + γ×时效性(T) + δ×信息质量(Q)
```

```go
func Score(c ContextItem) float64 {
    return 0.50*c.Relevance +
           0.20*c.Trust +
           0.15*c.Freshness +
           0.15*c.Quality
}
```

然后只选择Top-N。**Context Window应该被看作有限预算，而不是无限仓库。**

---

## 八、上下文压缩：四种方式

### 方式一：简单截断

```python
messages = messages[-20:]
```

- ✅ 简单、快、不增加额外LLM调用
- ❌ 早期重要决策直接丢失

### 方式二：摘要压缩

用结构化Schema生成摘要（而非自由文本总结）：

```json
{
  "goal": "",
  "constraints": [],
  "decisions": [],
  "open_questions": [],
  "facts": [],
  "tool_results": [],
  "next_action": ""
}
```

可从几千Token压缩到几百Token，但需防止摘要模型误删关键信息。

### 方式三：状态化压缩

```
对话 → 提取事实 → 提取决策 → 提取任务状态 → 形成State
```

```json
{
  "task": { "name": "订单系统", "status": "payment_design" },
  "decisions": ["Backend=Go", "Database=MySQL", "Cache=Redis"],
  "constraints": ["支持微信支付", "支持支付宝", "三级分销"],
  "pending": ["支付回调设计", "订单状态机设计"]
}
```

最终Agent上下文只需要：`当前State + 最近对话 + 相关历史`

### 方式四：工具结果压缩

Agent最容易爆Token的地方之一是Tool Calling。正确方式：

```
Tool → Raw Result → Result Processor → Structured Result → Context
```

给每个工具设置最大Context预算：

```yaml
tools:
  order_query:    max_context_tokens: 1500
  search:         max_context_tokens: 3000
  database:       max_context_tokens: 2000
  web_search:     max_context_tokens: 4000
```

---

## 九、上下文装配：Context Builder是Agent的核心组件

Go接口设计：

```go
type ContextBuilder interface {
    Build(ctx context.Context, req BuildRequest) (*Context, error)
}

type BuildRequest struct {
    UserID       string
    Conversation string
    Query        string
    TokenBudget  int
}
```

Context应该成为独立基础设施，而不是散落在Agent代码中的大量字符串拼接。

---

## 十、Token Budget：上下文工程的核心约束

128K Context Window ≠ 128K 可用输入。需要提前预算：

```
Context Window       128K

System                6K
Tools                12K
Memory                8K
History              20K
RAG                  30K
Output Reserve       16K
Safety Margin        10K
-------------------------
实际Context Budget ≈ 26K
```

> 生产系统不应该把 `Context Limit` 当成 `Application Budget`。

---

## 十一、上下文压缩触发机制（阈值策略）

| Token使用率 | 策略 |
|------------|------|
| < 60% | 正常运行 |
| 60% ~ 75% | 优先减少低价值Context |
| 75% ~ 85% | 摘要历史 + 压缩Tool Result |
| > 85% | 强制Compaction |

```go
func NeedCompaction(used, limit int) bool {
    return float64(used)/float64(limit) >= 0.80
}
```

---

## 十二、Compaction：从截断升级为上下文重构

把大量历史状态重新编码成更小、更高价值的上下文：

```
100轮Conversation → 事实提取 → 任务状态 → 关键决策 → 未完成事项 → 工具结果摘要 → 20轮高价值Context
```

### 四级信息分类

| 类型 | 等级 | 策略 |
|------|------|------|
| 用户明确业务约束 | P0 | 永久保存 |
| 已确认技术选型 | P0 | 结构化保存 |
| 当前任务状态 | P0 | 实时更新 |
| 重要工具结果 | P1 | 摘要 |
| 普通历史对话 | P2 | 压缩 |
| 寒暄 / 重复信息 | P3 | 删除/去重 |

---

## 十三、多Agent系统中的上下文工程

避免全量Context传递导致信息污染。推荐结构化Handoff：

```json
{
  "task": "architecture_analysis",
  "result": { "backend": "Go", "database": "MySQL", "cache": "Redis" },
  "confidence": 0.92,
  "open_questions": ["是否需要消息队列"]
}
```

Agent B只需要：**结论 + 依据 + 约束 + 未解决问题**（Context Isolation）。

---

## 十四、Event Sourcing用于Agent状态管理

把每一次重要变化记录为Event：

```json
{
  "event_id": "evt_10001",
  "type": "decision_made",
  "timestamp": "2026-08-13T09:20:00Z",
  "payload": { "database": "mysql" }
}
```

事件序列：`TaskCreated → DatabaseSelected → PaymentSelected → ArchitectureCompleted → ...`

适用于：长任务、多Agent协作、Agent恢复、故障重试、审计、Debug。

---

## 十五、Prompt Cache与Context Engineering

将稳定内容置于前缀，动态内容置于后部：

```
[Stable Prefix]
System / Tools / Business Rules / Static Knowledge

[Dynamic Context]
Memory / Task State / RAG / Tool Results

[User Query]
```

收益：更好的Prompt Cache命中率 + 更低Token成本 + 更低延迟。

---

## 十六、Context Observability（上下文可观测性）

Agent日志至少应记录：

```json
{
  "session_id": "sess_001",
  "input_tokens": 18240,
  "cached_tokens": 12100,
  "output_tokens": 1300,
  "context": {
    "system": 3200, "memory": 900, "history": 4200,
    "retrieval": 6800, "tools": 2400, "task_state": 740
  },
  "compaction": { "triggered": true, "before": 31000, "after": 14200 }
}
```

这样才能定位："Agent为什么忘记用户刚才说的话？"

---

## 十七、推荐的Go Agent Context目录结构

```
agent/
├── context/
│   ├── builder.go
│   ├── budget.go
│   ├── ranking.go
│   ├── compression.go
│   ├── summarizer.go
│   └── policy.go
├── memory/
│   ├── short_term.go
│   ├── long_term.go
│   ├── vector.go
│   └── store.go
├── retrieval/
│   ├── search.go
│   ├── reranker.go
│   └── filter.go
├── state/
│   ├── state.go
│   ├── event.go
│   └── reducer.go
├── tools/
│   ├── registry.go
│   ├── executor.go
│   └── result_processor.go
└── observability/
    ├── tracing.go
    ├── metrics.go
    └── context_log.go
```

---

## 十八、常见错误与反模式

| 反模式 | 问题 | 正确做法 |
|--------|------|----------|
| 把所有聊天记录全部发送 | Token成本↑、噪声↑、注意力分散 | 分层管理，只发有价值的 |
| RAG结果全部塞给模型 | Context膨胀 | 检索系统承担过滤责任 |
| 只使用Summary不保存原始事实 | 有损压缩导致信息丢失 | Fact Store + Summary 并存 |
| Tool直接返回巨大文本 | Context灾难 | Tool → Result Processor → Structured Data → LLM |
| Context没有Token Budget | 迟早失控 | 所有生产Agent必须能回答当前Context多少Token |

---

## 十九、企业级落地四阶段路线

| 阶段 | 内容 | 目标 |
|------|------|------|
| 第一阶段 | System Prompt + Recent History + Token Counting | 防止Context无限增长 |
| 第二阶段 | Short Memory + Long Memory + Task State | 不再依赖完整聊天记录保存状态 |
| 第三阶段 | RAG + Rerank + Summary + Compaction + Tool Result Compression | 有限Token下提升信息密度 |
| 第四阶段 | Context Builder/Policy/Budget/Ranking/Compression/Cache/Observability/Evaluation | Context成为独立基础设施 |

---

## 二十、结语：Agent的核心不是记住一切，而是知道此刻需要什么

```
不是保存所有信息    → 而是保存重要信息
不是检索所有文档    → 而是检索相关信息
不是发送所有工具结果 → 而是发送有效结果
不是无限扩大Context → 而是管理Context Budget
不是简单删除历史    → 而是进行结构化Compaction
不是让Conversation承担全部状态 → 而是 Conversation + State + Memory
不是只看模型输出    → 而是观察整个Context Pipeline
```

**核心公式：**

```
Agent Intelligence ≈ Model Capability × Context Quality × State Consistency
```

模型决定Agent的上限，而上下文决定模型在具体任务中能够发挥多少能力。

> 当Agent从"聊天机器人"升级到能够连续运行数小时、数天甚至数周的业务系统之后，上下文工程就不再是优化项，而会成为Agent架构中与模型、工具、记忆和工作流同等重要的**基础设施**。
