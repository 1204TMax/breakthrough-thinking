# Breakthrough Thinking

[中文](#中文-zh) | [English](#english-en)

A skill for AI agents to recover from stalled tasks by switching cognitive frames, testing fast, and progressing with evidence.

---

## 中文 (ZH)

> 点击查看中文完整说明：

<details open>
<summary><strong>展开 / 收起 中文说明</strong></summary>

### 这是什么

**Breakthrough Thinking** 是一个给 AI 用的“卡住破局”技能：

- 当任务执行不下去、反复失败、准备放弃时自动触发
- 从思维框架库中选 1 个最合适模型
- 产出新的假设 + 最小实验 + 成败信号
- 用证据决定继续、切换模型、还是收敛结束

### 解决的问题

很多 AI 不是“不努力”，而是“卡在同一种思路里打转”。

本技能不靠鸡血，而是靠结构化转向：

1. 识别卡住信号（重复失败、无新证据、低置信度猜测）
2. 切换思维框架（一次只用一个）
3. 快速实验验证（1~3步）
4. 证据复盘（有增量再迭代，无增量就换模型）

### 核心工作流（Breakthrough Card）

每轮卡住时固定输出：

- Dead-end（当前死路一句话）
- Model（选择的思维框架）
- Hypothesis（新的、不同类型假设）
- Test（最小实验）
- Evidence（实验结果证据）
- Next（下一步）

### 思维框架示例（原文 + 中文）

#### 1) 第一性原理（Elon Musk 常用）

> “Boil things down to the most fundamental truths… and then reason up from there.” — Elon Musk

中文：把问题拆到最基础、不可再分的事实，再从那里往上重建方案。

#### 2) 逆向思维（Charlie Munger）

> “All I want to know is where I'm going to die, so I'll never go there.” — Charlie Munger

中文：先想“怎样一定会失败”，然后避开这些路径。

#### 3) 奥卡姆剃刀（William of Ockham）

> “Entities should not be multiplied without necessity.” — William of Ockham

中文：如果有多个解释，优先最简单、假设最少的那个。

#### 4) OODA 循环（John Boyd）

> “Observe. Orient. Decide. Act.” — John Boyd

中文：观察、定向、决策、行动，快速迭代，抢占节奏。

### 使用场景

- 调试反复失败
- 研究任务停滞
- 多方案僵持无法决策
- AI 开始说“做不到/需要你手动”

### 仓库结构

```text
breakthrough-thinking/
├── SKILL.md
└── references/
    └── mental-models.md   # 130个思维框架（含创始人）
```

</details>

---

## English (EN)

> Click to view full English description:

<details>
<summary><strong>Expand / Collapse English</strong></summary>

### What it is

**Breakthrough Thinking** is a skill for AI agents to recover from stalled execution.

It activates when the agent is looping, repeatedly failing, or about to give up.

Then it:

- selects one mental model from the model library,
- generates a new hypothesis,
- runs a minimal test,
- and uses evidence to decide whether to continue, switch models, or conclude.

### Why this exists

Most failures are not from lack of effort — they come from cognitive lock-in.

This skill enforces structured reframing instead of repeating the same route.

### Core loop (Breakthrough Card)

For each stall cycle:

- Dead-end (one-line failure summary)
- Model (selected frame)
- Hypothesis (different in kind, not a tiny tweak)
- Test (1-3 concrete actions)
- Evidence (result of the test)
- Next (next action)

### Sample frameworks (original quote + Chinese translation)

#### 1) First Principles (popularized by Elon Musk)

> “Boil things down to the most fundamental truths… and then reason up from there.” — Elon Musk

中文：把问题拆到最基础、不可再分的事实，再从那里往上重建方案。

#### 2) Inversion (Charlie Munger)

> “All I want to know is where I'm going to die, so I'll never go there.” — Charlie Munger

中文：先想“怎样一定会失败”，然后避开这些路径。

#### 3) Occam’s Razor (William of Ockham)

> “Entities should not be multiplied without necessity.” — William of Ockham

中文：如果有多个解释，优先最简单、假设最少的那个。

#### 4) OODA Loop (John Boyd)

> “Observe. Orient. Decide. Act.” — John Boyd

中文：观察、定向、决策、行动，快速迭代，抢占节奏。

### Repository structure

```text
breakthrough-thinking/
├── SKILL.md
└── references/
    └── mental-models.md   # 130 mental models with creators
```

</details>

---

## License

MIT
