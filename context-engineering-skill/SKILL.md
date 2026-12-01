---
name: context-engineering
description: >
  Agent 上下文工程 Skill。设计或评审任何 AI Agent 时，使用本 Skill
  对上下文管道（Context Pipeline）进行系统性规划，涵盖分层、记忆、
  检索、排序、压缩、Token Budget、Compaction、多 Agent Handoff、
  可观测性七大环节，输出可落地的架构决策与代码骨架。
trigger:
  - 设计/实现 Agent
  - 新增记忆/RAG/工具模块
  - Context 超出预算或成本过高
  - Agent 出现"遗忘"或前后矛盾
  - 多 Agent 协作架构设计
  - 准备上线前的架构评审
---

# Context Engineering Skill
> 本 Skill 源自《AI Agent上下文工程：从提示词优化到上下文压缩的全链路实践》
> 架构师视角整理，用于 Agent 设计开发全生命周期。

---

## 一、使用本 Skill 的前置问题（必须回答）

在开始任何 Context 设计前，先回答以下 5 个问题：

```
1. 目标模型的 Context Window 是多少 Token？
2. 该 Agent 的典型任务时长（短会话 / 长任务 / 持续运行）？
3. 是否涉及多 Agent 协作？
4. 工具调用频率和典型返回大小？
5. 是否有成本/延迟 SLA 要求？
```

答案决定后续每一步的具体策略选择。

---

## 二、Context Pipeline 七步走

每次设计 Agent 时，依序完成以下七个环节。**不可跳过**。

```
Step 1: 分层设计     → 确定 Static / Dynamic 边界
Step 2: 记忆分层     → Short / Working / Long-Term
Step 3: 检索策略     → RAG Top-K + Rerank
Step 4: 排序评分     → 计算 Context Score
Step 5: 压缩策略     → 选择截断/摘要/状态化/工具压缩
Step 6: Token Budget → 分配各模块额度
Step 7: 可观测性     → 日志、指标、告警
```

---

## 三、Step 1 — 上下文分层设计

### 原则
将所有上下文按变化频率分为三层：

| 层级 | 名称 | 内容 | 变化频率 | 策略 |
|------|------|------|----------|------|
| L0 | Static Context | Agent 身份、系统规则、工具定义、安全策略、输出格式 | 极低（版本级别） | 置于 Prompt 最前，启用 Prompt Cache |
| L1 | Session Context | 任务状态（Working Memory）、用户偏好、当前会话目标 | 中（任务级别） | 结构化存储，按需注入 |
| L2 | Dynamic Context | 对话历史、RAG 结果、工具返回、实时数据 | 高（每轮） | 按 Budget 动态装配 |

### 组装顺序（Prompt Assembly Order）

```
[L0 Static]       System + Tools + Business Rules
      ↓
[L1 Session]      Working Memory + User Profile + Task State
      ↓
[L2 Dynamic]      Short History + RAG + Tool Results
      ↓
[User Query]      当前用户输入
```

> ⚠️ 规范：Static 层内容一旦上线不得随意修改，改动须走版本评审，避免破坏 Prompt Cache。

---

## 四、Step 2 — 记忆分层设计

### 三种记忆类型

```
Short-Term Memory   最近 N 轮对话      存在内存/Redis，TTL = 会话时长
Working Memory      当前任务结构化状态  持久化，每轮 LLM 调用后更新
Long-Term Memory    用户偏好/历史决策  持久化，按 Memory Score 写入
```

### Working Memory Schema（必须定义）

每个 Agent 必须定义自己的 Working Memory Schema，不得用自由文本替代：

```json
{
  "goal": "string — 当前任务目标",
  "status": "string — 任务阶段枚举",
  "decisions": ["array — 已确定决策列表"],
  "constraints": ["array — 业务约束"],
  "pending": ["array — 待解决事项"],
  "context_refs": ["array — 相关 Context ID 引用"]
}
```

### Long-Term Memory 写入策略

```
Memory Score = Importance × Recency × Relevance

写入阈值: Score ≥ 0.5

Importance 评分参考:
  用户明确业务约束     → 0.9
  已确认技术/业务决策  → 0.85
  用户偏好             → 0.7
  任务结果             → 0.6
  普通问答             → 0.2
  闲聊                 → 0.05
```

> ⚠️ 规范：禁止"全量保存聊天记录"替代 Long-Term Memory。Memory 必须是经过筛选的结构化事实，不是聊天流水账。

---

## 五、Step 3 — 检索策略（RAG）

### 检索原则

```
目标: Information Retrieval → Context Selection
禁止: Information Retrieval → Context Dump
```

### 标准检索流程

```
Query → Embedding → Vector Search (Top-20)
                           ↓
                      Rerank (Top-5)
                           ↓
                    Token Budget Check
                           ↓
                    Context Assembly
```

### 检索 Token 预算

每次 RAG 检索注入 Context 的 Token 上限需在 Agent 设计文档中明确定义，
参考默认值：

```yaml
rag_budget:
  max_chunks: 5
  max_tokens_per_chunk: 800
  max_total_tokens: 4000
```

---

## 六、Step 4 — Context Ranking（排序评分）

每个 Context 候选项在装配前必须打分排序：

```
Score = 0.50 × Relevance
      + 0.20 × Trust
      + 0.15 × Freshness
      + 0.15 × Quality
```

| 维度 | 计算方式 | 说明 |
|------|----------|------|
| Relevance | 向量相似度或关键词匹配分 | 与当前 Query 的相关程度 |
| Trust | 来源权重（系统 > 用户 > 外部） | 信息可信度 |
| Freshness | 1 - 时间衰减系数 | 信息新鲜度 |
| Quality | 格式完整性、长度合理性 | 信息质量 |

只选 Top-N 进入最终 Context，N 由 Token Budget 决定。

---

## 七、Step 5 — 压缩策略

根据任务类型选择合适的压缩策略（可组合使用）：

### 策略对照表

| 策略 | 适用场景 | Token 节省 | 信息损失风险 |
|------|----------|-----------|------------|
| 截断（Truncation） | 短会话、实时对话 | ★★★ | ★★★ |
| 摘要（Summarization） | 中长会话 | ★★★ | ★★ |
| 状态化（State Extraction） | 任务型 Agent | ★★★★ | ★ |
| 工具结果压缩（Tool Result Compression） | 工具密集型 Agent | ★★★ | ★ |

### 状态化压缩标准 Schema

```json
{
  "summary_version": "v1",
  "compressed_at": "ISO8601",
  "original_turns": 50,
  "goal": "任务目标",
  "constraints": [],
  "decisions": [],
  "open_questions": [],
  "facts": [],
  "tool_results_summary": [],
  "next_action": ""
}
```

> ⚠️ 规范：禁止用"请总结以上对话"替代结构化压缩。摘要必须基于预定义 Schema，确保关键字段不丢失。

### 工具结果 Token 预算（默认值，可在 Agent 配置中覆盖）

```yaml
tool_token_budget:
  default:        1000
  database_query: 2000
  search:         3000
  web_fetch:      4000
  code_execution: 2000
```

超出预算的工具结果必须经过 Result Processor 压缩后再注入 Context。

---

## 八、Step 6 — Token Budget 分配

### 分配模板

```
总 Context Window: W

System (L0):        W × 5%   (上限 8K)
Tools:              W × 8%   (上限 15K)
Working Memory:     W × 6%
Short History:      W × 15%
Long-Term Memory:   W × 5%
RAG:                W × 20%
Tool Results:       W × 15%
Output Reserve:     W × 12%
Safety Margin:      W × 8%
─────────────────────────────
Dynamic Budget:     剩余部分
```

### 压缩触发阈值

```
使用率 < 60%     → 正常运行
60% ~ 75%        → 淘汰低分 Context（Score < 0.3）
75% ~ 85%        → 触发 Summarization
> 85%            → 强制 Compaction（状态化重构）
```

> ⚠️ 规范：每个 Agent 必须在启动时声明 Token Budget 配置。
> 禁止以"模型支持 128K 所以不需要管理"为由跳过此步骤。

---

## 九、Compaction 执行规程

当 Token 使用率超过 85% 时触发 Compaction：

### 信息优先级分类（P 级保护）

| 级别 | 内容 | 策略 |
|------|------|------|
| P0 — 不可丢 | 用户业务约束、已确认技术选型、当前任务状态、安全策略 | 永久保存，结构化存储 |
| P1 — 重要 | 重要工具结果、关键中间决策 | 摘要后保存 |
| P2 — 可压缩 | 普通对话历史、非关键检索结果 | 压缩为摘要 |
| P3 — 可删除 | 寒暄、重复信息、低分 Context | 直接丢弃 |

### Compaction 执行顺序

```
1. 提取所有 P0 信息 → 写入 Working Memory
2. 摘要 P1 信息     → 写入 Compaction Summary
3. 压缩 P2 信息     → 保留摘要
4. 删除 P3 信息
5. 重新装配 Context → 验证 Token 使用率 < 60%
6. 记录 Compaction 事件到 Event Log
```

---

## 十、多 Agent 上下文隔离（Context Isolation）

### 原则：结构化 Handoff，禁止全量 Context 传递

```
❌ 禁止: Agent A 全部 Context → Agent B
✅ 要求: Agent A 结构化交接单 → Agent B
```

### 标准 Handoff Schema

```json
{
  "handoff_id": "uuid",
  "from_agent": "agent_a",
  "to_agent": "agent_b",
  "task": "任务名称",
  "result": {},
  "confidence": 0.0,
  "constraints": [],
  "decisions_made": [],
  "open_questions": [],
  "context_refs": []
}
```

> ⚠️ 规范：Handoff payload 大小不得超过 2000 Token。
> Agent 间禁止传递原始对话历史、原始工具返回值。

---

## 十一、Event Sourcing（长任务必须实现）

任务时长超过 10 轮交互，或涉及多 Agent 协作时，必须启用 Event Sourcing：

### 标准事件结构

```json
{
  "event_id": "evt_xxxxx",
  "agent_id": "string",
  "session_id": "string",
  "type": "decision_made | tool_called | state_changed | compaction_triggered | error",
  "timestamp": "ISO8601",
  "payload": {},
  "context_snapshot_ref": "optional — 压缩前快照引用"
}
```

### 必须记录的事件类型

```
task_created          任务创建
goal_updated          目标变更
decision_made         关键决策确定
constraint_added      约束条件新增
tool_called           工具调用
state_changed         任务状态迁移
compaction_triggered  上下文压缩触发
error_occurred        错误发生
task_completed        任务完成
```

---

## 十二、Prompt Cache 优化规范

### 组装顺序规范（强制）

```
位置 1 (稳定): System Prompt
位置 2 (稳定): Tool Definitions
位置 3 (稳定): Business Rules / Static Knowledge
位置 4 (动态): Working Memory / Task State
位置 5 (动态): RAG Results / Tool Results
位置 6 (动态): Recent Conversation
位置 7 (动态): Current User Query
```

> ⚠️ 规范：位置 1-3 的内容任何改动都需要评估对缓存命中率的影响，
> 生产环境每周统计一次 `cached_tokens / input_tokens` 比率，目标 ≥ 60%。

---

## 十三、Step 7 — 可观测性（Observability）

### 每次 LLM 调用必须记录的日志字段

```json
{
  "ts": "ISO8601",
  "session_id": "string",
  "agent_id": "string",
  "model": "string",
  "input_tokens": 0,
  "cached_tokens": 0,
  "output_tokens": 0,
  "context_breakdown": {
    "system": 0,
    "tools": 0,
    "working_memory": 0,
    "short_history": 0,
    "long_memory": 0,
    "retrieval": 0,
    "tool_results": 0
  },
  "compaction": {
    "triggered": false,
    "tokens_before": 0,
    "tokens_after": 0
  },
  "budget_utilization": 0.0,
  "latency_ms": 0
}
```

### 必须配置的告警指标

| 指标 | 告警阈值 | 意义 |
|------|----------|------|
| budget_utilization | > 85% | 即将触发 Compaction |
| cache_hit_rate | < 40% | Static Context 被意外修改 |
| tool_result_tokens | > 5000/次 | 工具结果未压缩直接注入 |
| compaction_frequency | > 3次/会话 | Budget 分配不合理 |
| context_latency | > 500ms | Context 构建性能问题 |

---

## 十四、架构评审 Checklist

在 Agent 上线前，逐项确认：

### 设计阶段

- [ ] 是否定义了 Token Budget 分配方案？
- [ ] 是否区分了 Static / Dynamic Context？
- [ ] 是否定义了 Working Memory Schema？
- [ ] 是否实现了独立的 Context Builder 组件？
- [ ] 是否为每个工具设置了 Token 上限？

### 记忆与检索

- [ ] 是否实现了 Short-Term / Working / Long-Term 三层记忆？
- [ ] Long-Term Memory 是否有写入策略（Memory Score）？
- [ ] RAG 是否有 Rerank + Token 上限？
- [ ] 是否避免了"全量聊天记录"作为记忆？

### 压缩与 Compaction

- [ ] 是否实现了压缩触发阈值（建议 80%）？
- [ ] 摘要压缩是否基于结构化 Schema？
- [ ] 是否定义了 P0/P1/P2/P3 信息分级？
- [ ] 工具结果是否经过 Result Processor 处理？

### 多 Agent（如适用）

- [ ] Agent 间是否只传递结构化 Handoff？
- [ ] Handoff payload 是否 ≤ 2000 Token？
- [ ] 是否实现了 Event Sourcing？

### 可观测性

- [ ] 是否记录了每次调用的 Context 明细？
- [ ] 是否配置了 budget_utilization / cache_hit_rate 告警？
- [ ] 是否能回答"Agent 为什么忘记了某条信息"？

---

## 十五、Context Engineering 核心原则（速查）

```
原则 1: Context Window 是有限预算，不是无限仓库
原则 2: Static 在前，Dynamic 在后，启用 Prompt Cache
原则 3: 状态用 Working Memory 管理，不用聊天记录承担
原则 4: 检索是筛选，不是倾倒（Selection, not Dump）
原则 5: 工具结果必须经过 Processor，禁止原始注入
原则 6: 压缩目标是信息密度↑，而非 Token 压缩率↑
原则 7: P0 信息在任何压缩中都不可丢失
原则 8: 多 Agent 传递结论，不传递思考过程
原则 9: 每次调用都要有 Context 明细日志
原则 10: Agent 智能 ≈ 模型能力 × 上下文质量 × 状态一致性
```
