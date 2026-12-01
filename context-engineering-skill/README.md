# context-engineering-skill

> AI Agent 上下文工程 Skill 包 — 架构师版
> 适用于 Agent 设计、开发、评审全生命周期

---

## 包含文件

| 文件 | 用途 | 使用时机 |
|------|------|----------|
| `SKILL.md` | 操作指引：七步 Pipeline、策略选择、代码样例 | 设计/开发 Agent 时逐步执行 |
| `SPEC.md` | 强制规范：MUST/SHOULD 约束条款 | 架构评审、代码评审、上线审查 |

---

## 快速上手

### 新建 Agent 时

1. 打开 `SKILL.md` → 回答第一章「前置 5 个问题」
2. 依序执行 Step 1 ~ Step 7
3. 对照 `SPEC.md` 第十一章「禁止事项」自查

### 评审已有 Agent 时

1. 打开 `SKILL.md` 第十四章「架构评审 Checklist」逐项打勾
2. 凡未通过的项，查阅 `SPEC.md` 对应章节找到约束级别（MUST/SHOULD）
3. MUST 项必须在上线前修复

---

## 核心速查

```
原则 1: Context Window 是有限预算，不是无限仓库
原则 2: Static 在前，Dynamic 在后，启用 Prompt Cache
原则 3: 状态用 Working Memory，不用聊天记录
原则 4: 检索是筛选，不是倾倒
原则 5: 工具结果必须经过 Processor
原则 6: 压缩目标是信息密度↑，不是 Token 压缩比↑
原则 7: P0 信息在任何压缩中都不可丢失
原则 8: 多 Agent 传递结论，不传递思考过程
原则 9: 每次调用都要有 Context 明细日志
原则 10: Agent 智能 ≈ 模型能力 × 上下文质量 × 状态一致性
```

---

## 参考来源

- [AI Agent上下文工程：从提示词优化到上下文压缩的全链路实践](https://developer.cloud.tencent.com/article/2725308)
