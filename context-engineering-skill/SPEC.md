# Context Engineering 设计规范
> 版本：v1.0 | 适用范围：所有 AI Agent 项目
> 本规范与 SKILL.md 配套使用，SKILL.md 是操作指引，本文件是强制性约束。

---

## 第一章 总则

### 1.1 适用范围

本规范适用于所有使用大语言模型（LLM）的 Agent 系统，包括但不限于：

- 单 Agent 对话系统
- 多 Agent 协作系统
- 工具调用（Tool Calling）密集型 Agent
- RAG 增强型 Agent
- 长任务自动化 Agent

### 1.2 核心公式

```
Agent Intelligence ≈ Model Capability × Context Quality × State Consistency
```

模型能力由选型决定，Context Quality 和 State Consistency 由工程实现决定。
本规范约束后两者。

### 1.3 强制级别说明

| 级别 | 标记 | 含义 |
|------|------|------|
| 强制 | 【MUST】 | 违反视为设计缺陷，上线前必须修复 |
| 推荐 | 【SHOULD】 | 有合理理由可豁免，须在 ADR 中说明 |
| 可选 | 【MAY】 | 视项目情况决定 |

---

## 第二章 Context 分层规范

### 2.1 【MUST】三层分离

每个 Agent 的 Context 必须明确划分为三层，不得混用：

```
L0 Static    — 系统指令、工具定义、安全策略、业务规则
L1 Session   — Working Memory、用户画像、任务状态
L2 Dynamic   — 对话历史、RAG 结果、工具返回、实时数据
```

### 2.2 【MUST】Prompt Assembly 顺序

```
L0 Static → L1 Session → L2 Dynamic → User Query
```

禁止将 Dynamic 内容（如工具结果、用户输入）置于 Static 之前。

### 2.3 【MUST】Static 层变更管理

L0 Static 层内容的任何修改必须：

1. 记录变更原因（ADR）
2. 评估对 Prompt Cache 命中率的影响
3. 在测试环境验证后方可上线
4. 变更前后版本须可回滚

### 2.4 【SHOULD】Prompt Cache 命中率

生产环境 `cached_tokens / input_tokens` 目标值：

```
简单对话 Agent:   ≥ 50%
工具密集型 Agent: ≥ 40%
长任务 Agent:     ≥ 30%
```

---

## 第三章 Working Memory 规范

### 3.1 【MUST】定义 Schema

每个 Agent 必须在设计文档中定义 Working Memory 的 JSON Schema，
字段含义和类型须明确注释。

最小必要字段：

```json
{
  "goal":        "当前任务目标 (string, required)",
  "status":      "任务阶段，枚举值 (string, required)",
  "decisions":   "已确定决策列表 (array<string>, required)",
  "constraints": "业务/技术约束列表 (array<string>, required)",
  "pending":     "待解决事项 (array<string>, required)"
}
```

### 3.2 【MUST】每轮更新

每次 LLM 调用结束后，必须根据输出更新 Working Memory，不得跨轮积累后批量更新。

### 3.3 【MUST】持久化

Working Memory 必须持久化到外部存储（Redis / 数据库），
不得仅保存在进程内存中（进程重启即丢失）。

### 3.4 【MUST】禁止用对话替代 State

```
❌ 禁止: 通过翻查聊天记录获取"数据库用什么"
✅ 要求: 从 Working Memory.decisions 直接读取
```

---

## 第四章 长期记忆规范

### 4.1 【MUST】Memory Score 写入门槛

```
Memory Score = Importance × Recency × Relevance

写入长期记忆的条件: Score ≥ 0.5
```

### 4.2 【MUST】信息类型分级

写入前必须打标 `memory_type`：

| 类型 | 保存策略 | 过期策略 |
|------|----------|----------|
| `user_preference` | 长期保存 | 用户主动更新 |
| `business_decision` | 长期保存 | 任务结束后归档 |
| `task_fact` | 任务期间保存 | 任务完成后清理 |
| `tool_result` | 短期保存 | TTL 24h |
| `conversation` | 不保存 | — |

### 4.3 【MUST】禁止全量存储

```
❌ 禁止: 将所有对话消息写入长期记忆
✅ 要求: 仅写入通过 Memory Score 筛选的结构化事实
```

---

## 第五章 Token Budget 规范

### 5.1 【MUST】启动时声明 Budget

每个 Agent 必须在配置文件中声明 Token Budget 分配：

```yaml
# agent-config.yaml
token_budget:
  context_window: 128000      # 模型最大窗口
  system:         6000
  tools:          12000
  working_memory: 8000
  short_history:  20000
  long_memory:    5000
  retrieval:      25000
  tool_results:   15000
  output_reserve: 20000
  safety_margin:  10000
  # dynamic_budget = context_window - sum(above) = 7000
```

### 5.2 【MUST】每个工具声明 Token 上限

```yaml
tool_token_budget:
  <tool_name>: <max_tokens>  # 必填
```

无上限声明的工具，默认限制为 1000 Token，超出部分截断。

### 5.3 【MUST】压缩触发阈值配置

```yaml
compaction:
  warn_threshold:  0.75   # 开始降级低价值 Context
  compress_threshold: 0.80 # 触发 Summarization
  force_threshold: 0.85   # 强制 Compaction
```

### 5.4 【MUST】禁止"窗口即预算"假设

```
❌ 禁止: 将 Context Limit 等同于 Application Budget
✅ 要求: 明确计算 dynamic_budget = context_window - Σ(reserved)
```

---

## 第六章 上下文压缩规范

### 6.1 【MUST】结构化摘要 Schema

使用摘要压缩时，必须基于预定义 Schema，禁止自由文本摘要：

```json
{
  "schema_version": "1.0",
  "compressed_at":  "ISO8601",
  "original_turns": "integer",
  "goal":           "string",
  "constraints":    ["array"],
  "decisions":      ["array"],
  "open_questions": ["array"],
  "facts":          ["array"],
  "tool_summary":   ["array"],
  "next_action":    "string"
}
```

### 6.2 【MUST】P 级信息保护

Compaction 过程中必须遵守以下保护规则：

| 级别 | 内容 | Compaction 中的处理 |
|------|------|-------------------|
| P0 | 用户业务约束、已确认选型、任务状态 | **绝不删除**，转移到 Working Memory |
| P1 | 重要工具结果、关键中间决策 | 摘要后保留 |
| P2 | 普通对话历史、非关键检索 | 可压缩为摘要 |
| P3 | 寒暄、重复信息、低分 Context | 直接删除 |

### 6.3 【MUST】工具结果必须经过 Processor

```
❌ 禁止: Tool Raw Output → 直接注入 Context
✅ 要求: Tool Raw Output → Result Processor → Structured Summary → Context
```

Result Processor 至少需完成：
1. 过滤超出 Token 预算的部分
2. 提取关键字段（非全量字段）
3. 输出结构化 JSON

### 6.4 【SHOULD】压缩效率指标

```
Compression Efficiency = Useful Information Retained / Context Tokens

优秀: > 0.8
合格: 0.6 ~ 0.8
需优化: < 0.6
```

注意：评估指标是信息密度，不是 Token 压缩比。

---

## 第七章 检索规范（RAG）

### 7.1 【MUST】检索后必须 Rerank

原始向量检索（Top-K）结果不得直接注入 Context，必须经过 Rerank 筛选。

### 7.2 【MUST】检索 Token 预算

```yaml
retrieval:
  initial_candidates: 20     # 向量检索候选数
  after_rerank:        5     # Rerank 后保留数
  max_tokens_per_chunk: 800
  max_total_tokens:    4000
```

### 7.3 【MUST】相关性阈值

低于相关性阈值的检索结果不注入 Context（避免噪声）：

```
min_relevance_score: 0.6  # 推荐默认值，可按项目调整
```

---

## 第八章 多 Agent 规范

### 8.1 【MUST】结构化 Handoff

Agent 间交接信息必须使用标准 Handoff Schema，禁止传递原始对话历史：

```json
{
  "handoff_id":       "uuid (required)",
  "from_agent":       "string (required)",
  "to_agent":         "string (required)",
  "task":             "string (required)",
  "result":           "{} (required)",
  "confidence":       "float 0~1 (required)",
  "constraints":      "[] (required)",
  "decisions_made":   "[] (required)",
  "open_questions":   "[] (required)"
}
```

### 8.2 【MUST】Handoff Size 限制

```
Handoff payload ≤ 2000 Token
```

超出限制时，必须压缩后再传递，不得豁免。

### 8.3 【MUST】Context Isolation

每个 Agent 维护独立的 Context，不得共享全局 Context 对象。

### 8.4 【MUST】长任务启用 Event Sourcing

任务轮次 > 10 轮或涉及多 Agent 协作时，必须启用 Event Sourcing。

必须记录的最小事件集：

```
task_created | decision_made | state_changed |
compaction_triggered | error_occurred | task_completed
```

---

## 第九章 可观测性规范

### 9.1 【MUST】Context 明细日志

每次 LLM 调用必须记录以下字段（格式不限，内容必须完整）：

```
session_id, agent_id, model,
input_tokens, cached_tokens, output_tokens,
context.system, context.tools, context.working_memory,
context.short_history, context.long_memory,
context.retrieval, context.tool_results,
compaction.triggered, compaction.tokens_before, compaction.tokens_after,
budget_utilization, latency_ms
```

### 9.2 【MUST】告警配置

以下告警必须在上线前配置完成：

| 指标 | 阈值 | 告警级别 |
|------|------|----------|
| `budget_utilization` | > 85% | WARNING |
| `budget_utilization` | > 95% | CRITICAL |
| `cache_hit_rate` | < 40% | WARNING |
| `tool_result_tokens` | > 5000/次 | WARNING |
| `compaction_frequency` | > 3次/小时 | WARNING |
| `context_build_latency` | > 500ms | WARNING |

### 9.3 【SHOULD】Context Evaluation

上线后每两周至少执行一次以下评估指标检测：

| 指标 | 说明 | 目标 |
|------|------|------|
| Context Recall | 关键事实是否被保留 | ≥ 90% |
| Context Precision | 注入的 Context 是否真正有用 | ≥ 70% |
| Compression Loss | 压缩前后任务成功率下降 | ≤ 5% |
| Token Efficiency | 完成同类任务的平均 Token 消耗 | 周环比 ≤ +10% |

---

## 第十章 Context Builder 组件规范

### 10.1 【MUST】独立 Context Builder

每个 Agent 项目必须实现独立的 Context Builder 组件，
不允许在业务逻辑代码中直接拼接字符串构建 Context。

### 10.2 【MUST】接口标准

Context Builder 必须暴露以下能力：

```
Build(request)   → 构建完整 Context，自动计算 Token，触发压缩
GetBudget()      → 返回当前 Token 使用明细
GetPolicy()      → 返回当前压缩策略
Explain(item_id) → 解释某条 Context 为何被保留/压缩/删除
```

### 10.3 【MUST】Context Store 数据库

持久化 Context 信息时，必须包含以下字段：

```sql
context_type   VARCHAR  -- system/memory/fact/decision/task_state/tool_result/summary/retrieval
importance     FLOAT    -- P 级转换的浮点值
token_count    INT
created_at     DATETIME
session_id     VARCHAR
```

---

## 第十一章 禁止事项（Anti-Patterns）

以下行为在所有 Agent 项目中明确禁止：

| # | 禁止行为 | 原因 |
|---|----------|------|
| 1 | 将全部聊天记录塞入 Context | Token 爆炸，噪声导致模型注意力分散 |
| 2 | RAG 检索结果不过滤直接注入 | Context Dump，污染有效信息 |
| 3 | 工具原始返回直接注入 Context | 单次工具调用可能吞掉整个窗口 |
| 4 | 用对话记录替代 Working Memory | 状态不稳定，Token 浪费 |
| 5 | 只用 Summary 不保存原始事实 | 有损压缩，P0 信息丢失 |
| 6 | Context 无 Token Budget 声明 | 上线后无法管理成本和性能 |
| 7 | 多 Agent 传递全量 Context | 信息污染，Token 成本 N 倍膨胀 |
| 8 | 自由文本摘要（不用 Schema） | 关键字段随机丢失，不可审计 |
| 9 | 以"模型支持大窗口"跳过 Budget 规划 | Context Limit ≠ Application Budget |
| 10 | 不记录 Context 明细日志 | 无法排查"Agent 为何遗忘"类问题 |

---

## 附录 A：Agent 设计文档必填项

每个新 Agent 项目的设计文档必须包含以下章节：

```
1. Token Budget 分配表
2. Working Memory Schema 定义
3. Memory Policy（长期记忆写入策略）
4. Context 分层说明（L0/L1/L2 各含什么）
5. 压缩策略选型及触发阈值
6. 工具 Token Budget 配置
7. 多 Agent Handoff Schema（如适用）
8. Event Sourcing 事件清单（如适用）
9. 可观测性日志字段和告警配置
10. Context Engineering Checklist 确认签字
```

---

## 附录 B：版本历史

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| v1.0 | 2026-12-01 | 初版，基于《AI Agent上下文工程》全链路实践整理 |
