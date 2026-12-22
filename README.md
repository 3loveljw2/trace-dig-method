# 溯源深挖法 · Trace-Dig Method

[![Docs Check](https://github.com/3loveljw2/trace-dig-method/actions/workflows/docs-check.yml/badge.svg)](https://github.com/3loveljw2/trace-dig-method/actions/workflows/docs-check.yml)

一套通用研究推理方法：从二手结论出发，逐层挖到能指导行动的根因。适用于市场分析、用户研究、技能设计、产品定位、消费心理等任何「先搜一下答案」的问题。

## 解决什么问题

直接搜到的结论（数据、观点、"最佳实践"）是知识里最脆的一层：可能是营销话术、样本偏差或过时数据。本方法把「搜结论」改成「挖链条」，每一层要求给出依据，无依据的结论直接弃用。

## 原理

```
目标问题（先分层：对象分层 / 问题分层）
    │
第1层  搜结论（现有说法）→ 只作参考，不采信
第2层  溯源：这个结论由什么得出？依据不可查 → 弃用
第3层  挖机制：为什么会这样？（心理 / 经济 / 社会机制）
第4层  挖根因：这个机制为什么存在？
收敛   挖到「可行动」为止（能指导决策的那一层）
```

每一层必做三件事：① 分析这层需要什么资料 → ② 按需检索 → ③ 证据分级（🟢 数据 / 🟡 研究 / 🔴 推测）。

**四条纪律**

1. 结论只作假设：先看依据，依据不可查不采信。
2. 挖到可行动就停：能转化为决策即收敛。
3. 防结论幻觉：区分「别人说的」与「验证过的」，同一结论至少 2 个独立来源。
4. 不确定要标注：推测明确标为推测，不混入事实陈述。

**三种视角**：大众视角管第 1-2 层（目标群体的说法与依据），高效思维管第 3-4 层（机制与根因），自我追问管收敛层（适用性与边界）。三视角交叉：共识点最该采信，分歧点最该验证。

## 示例

**消费心理**（小众手工品牌的三层客群）
- 普通年轻人：买好看不贵 → 悦己消费报告 → 即时犒赏 → 压力补偿 → 行动：小物线做零压力入门
- 中产通勤：品质 + 身份感 → 通勤体面 → 中产焦虑 → 行动：通勤线做克制高级感
- 高净值：独特 + 手工价值 → 反撞衫 / 共创 → 消费主权 → 行动：定制线「另一半由你完成」

**技能设计**（一个 AI skill 应该怎么做）
- 第 1 层：搜「skill 怎么做」→ 参考
- 第 2 层：溯源依据（官方工程博客 / 课程）→ 采信有依据的
- 第 3 层：挖机制（为什么渐进式披露 → token 效率 + 触发准确）
- 第 4 层：根因（agent 上下文有限 → 按需加载是最优解）
- 收敛：八阶段 SOP

## 目录

```
trace-dig-method/
├── README.md              # 本文件
├── method.md              # 方法论完整版
├── examples/
│   ├── consumer-psychology.md
│   └── skill-design.md
└── LICENSE                # MITNC-1.0
```

---

## English

A general research-and-reasoning method. A conclusion found by searching is the most fragile layer of knowledge — it may be marketing copy, sample bias, or outdated data. The method replaces "search for the answer" with "dig the chain":

```
goal question (layer the object / layer the question)
Layer 1  search conclusions → reference only, never trusted
Layer 2  trace the source: what is this claim based on? (unverifiable → discard)
Layer 3  dig the mechanism: why does this happen?
Layer 4  dig the root cause: why does this mechanism exist?
converge stop at "actionable"
```

At every layer: ① what material is needed → ② retrieve on demand → ③ grade evidence (🟢 data / 🟡 research / 🔴 speculation).

Rules: conclusions are hypotheses; stop at actionable; cross-check with ≥2 independent sources; label speculation.

Docs: [method.md](method.md) (full method) · [examples/](examples/) (consumer psychology, skill design, AI memory market analysis).

## License

[MITNC-1.0](LICENSE) — MIT-style terms for everyone except Anthropic, PBC.

**License note (changed 2026-12-22):** MITNC-1.0 is a source-available MIT-style license that excludes Anthropic, PBC and its affiliates; it is **not** OSI-approved open source (GitHub lists it as "Other"). Commits, tags and releases published before 2026-12-22 remain under their original license.
