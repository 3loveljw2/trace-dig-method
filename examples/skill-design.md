# 示例B：技能设计（AI skill 怎么做）

> 目标：某个 AI skill 应该怎么做

- 第1层：搜"skill 怎么做"的结论（官方指南等）→ 只作参考
- 第2层：溯源这些结论的依据（官方工程博客/课程）→ 采信有依据的部分
- 第3层：挖机制——为什么渐进式披露？→ token 效率 + 触发准确性
- 第4层：挖根因——agent 上下文有限 → 按需加载是最优解
- **收敛：八阶段 SOP（Use Case → 检索 → 方案确认 → 拆解 → 实践验证 → 沉淀 → 归档 → 蒸馏）**

## 推论：什么样的 skill 是好 skill

- 触发条件清晰（什么时候该用，什么时候不该用）
- 内容按需加载（不把所有知识堆在上下文里）
- 有明确的输入/输出契约
- 可验证（有 SOP、有验收标准）
- 可迭代（版本管理、经验蒸馏回流）

---

# Worked Example B: Skill Design (how to build an AI skill)

> Goal: how should a given AI skill be built?

- Layer 1: search conclusions on "how to build a skill" (official guides etc.) → reference only
- Layer 2: trace the basis of those conclusions (official engineering blogs/courses) → adopt what has a basis
- Layer 3: dig the mechanism — why progressive disclosure? → token efficiency + trigger accuracy
- Layer 4: dig the root cause — agent context is finite → on-demand loading is the optimal solution
- **Converge: an eight-phase SOP (Use Case → Retrieval → Solution Confirmation → Decomposition → Practice Validation → Settling → Archiving → Distillation)**

## Corollary: what makes a good skill

- Clear trigger conditions (when to use it, and when not to)
- On-demand content loading (don't pile all knowledge into the context)
- A clear input/output contract
- Verifiable (has an SOP and acceptance criteria)
- Iterable (versioning, experience-distillation backflow)
