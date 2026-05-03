# Brainstorming Skill 逐行分析

---

## 一、`SKILL.md` — 技能主体

### Front matter（第 1-4 行）

```yaml
---
name: brainstorming
description: "You MUST use this before any creative work..."
---
```

`description` 是触发条件声明。Agent 框架用它决定何时自动激活这个 skill。关键词 `MUST` + 覆盖所有创意类工作，确保 Agent 不会跳过设计直接写代码。

---

### HARD-GATE（第 12-14 行）

```
<HARD-GATE>
Do NOT invoke any implementation skill, write any code...
</HARD-GATE>
```

XML 标签包裹的硬性禁令。这是**行为锁**：大模型对结构化标签有更强的注意力权重，比普通段落更难被忽略或绕过。专门用于防止 Agent 遇到"简单项目"时自作主张跳步。

---

### Anti-Pattern 段（第 16-18 行）

```
## Anti-Pattern: "This Is Too Simple To Need A Design"
Every project goes through this process.
```

直接命名 Agent 最常见的失败模式，并提前反驳。这是**预防性提示工程**：不等 Agent 犯错再纠正，而是提前植入反例。

---

### Checklist（第 22-32 行）

9 步清单，强制顺序执行：

| 步骤 | 作用 |
|------|------|
| 1. 探索上下文 | 防止 Agent 凭空设计，脱离现有代码 |
| 2. 视觉伴侣（可选） | 单独消息，不混入其他内容 |
| 3. 逐一澄清问题 | 限制"一次一个问题"防止用户被淹没 |
| 4. 提出 2-3 种方案 | 避免 Agent 武断选定单一方案 |
| 5. 分节展示设计 | 渐进式确认，减少返工 |
| 6. 写设计文档 | 固化成文件，可追溯 |
| 7. Spec 自审 | inline 修复，不依赖外部 review |
| 8. 用户 review gate | **明确人类把关点**，防止 AI 自嗨 |
| 9. 移交 writing-plans | 明确下游 skill，不留歧义 |

---

### Dot graph（第 36-64 行）

```dot
digraph brainstorming { ... }
```

用 Graphviz dot 语法内嵌流程图。这不是给人看的渲染图，而是**给 Agent 看的结构化状态机**。大模型能从 dot 语法中推断节点关系和边的条件，比文字列表更精确地表达分支逻辑（如"no, revise"回环）。

---

### 末尾硬性限制（第 66 行）

```
The terminal state is invoking writing-plans.
Do NOT invoke frontend-design, mcp-builder, or any other implementation skill.
```

列举具体 skill 名称来禁止，而非泛泛说"不要实现"。防止 Agent 用"别的设计 skill 不是实现 skill"来钻空子。

---

### 问题策略（第 73-78 行）

```
Before asking detailed questions, assess scope...
If the project is too large for a single spec, help the user decompose...
```

**大项目分解协议**：先判断规模，再决定是否需要拆成子项目。每个子项目独立走完 spec→plan→implement 循环。防止 Agent 对超大项目生成一份无法落地的巨型 spec。

---

### 设计隔离原则（第 94-99 行）

```
Break the system into smaller units that each have one clear purpose...
Can someone understand what a unit does without reading its internals?
```

把软件工程的**高内聚低耦合**原则直接写入提示词，并加上"文件变大是信号"这种具体启发。让 Agent 在设计阶段就倾向于边界清晰的架构。

---

### Spec 自审四项（第 119-124 行）

```
1. Placeholder scan
2. Internal consistency
3. Scope check
4. Ambiguity check
```

固定的自检清单，每次写完 spec 必做。防止 Agent 写出含 TBD、自相矛盾、或歧义需求的文档就直接交出去。

---

### 用户 Review Gate 措辞（第 129 行）

```
"Spec written and committed to `<path>`. Please review it and let me know..."
```

**固定话术模板**：规定 Agent 必须说什么，不允许自由发挥。确保用户收到明确的行动指令，而不是含糊的"我写好了"。

---

## 二、`spec-document-reviewer-prompt.md` — 子 Agent 分发模板

这个文件定义了一个**专用 reviewer 子 Agent** 的 prompt 模板。

关键设计：

| Category | What to Look For |
|----------|------------------|
| Completeness | TODOs, placeholders, "TBD", incomplete sections |
| Consistency | Internal contradictions, conflicting requirements |
| Clarity | Requirements ambiguous enough to cause wrong thing |
| Scope | Focused enough for a single plan |
| YAGNI | Unrequested features, over-engineering |

五维检查表格化，结构清晰，减少 reviewer Agent 的判断歧义。

**校准段**极为关键：

```
Only flag issues that would cause real problems during implementation planning.
Approve unless there are serious gaps...
```

主动限制误报率：不允许 reviewer 因为"风格不好"或"某节不够详细"就阻塞流程。这是防止 reviewer Agent 过度挑剔、造成无限循环的安全阀。

---

## 三、`visual-companion.md` — 浏览器视觉伴侣

这是一个完整的**浏览器实时预览子系统**的操作手册。

**架构：**

```
start-server.sh → 监听目录 → 自动 serve 最新 HTML → 用户浏览器
                                                       ↓ 点击事件
Agent 读取 $STATE_DIR/events ←────────────────────────┘
```

**核心设计决策：**

**1. 内容片段 vs 完整文档**（第 31 行）

默认只写 HTML 片段，服务端自动注入框架 CSS/JS。减少 Agent 输出大量样板代码，聚焦内容本身。

**2. 从不复用文件名**（第 99 行）

每个屏幕新建文件，服务端以修改时间排序取最新。简单可靠，避免缓存问题。

**3. 事件流设计**

```jsonl
{"type":"click","choice":"a","timestamp":...}
```

记录完整点击路径而非只记录最终选择，Agent 可以从"用户反复横跳"中识别犹豫，主动追问。

**4. 平台差异处理**

针对 Claude Code macOS/Windows/Codex/Gemini CLI 各自的进程生命周期问题，分别给出不同的启动指令。这是工程上对多平台现实的直接应对，不做抽象。

---

## 总体设计模式

| 模式 | 体现 |
|------|------|
| **强制人类把关** | HARD-GATE + User Review Gate，2 处硬性等待用户确认 |
| **预命名反模式** | 直接说"Too Simple To Need A Design"是错的，预防而非纠正 |
| **结构化状态机** | dot graph 替代文字流程描述，精确表达分支与回环 |
| **限制下游路径** | 明确指定唯一合法的后续 skill（writing-plans），封堵歧义 |
| **子 Agent 分工** | reviewer 作为独立子 Agent，主 Agent 写 spec，reviewer 检查，职责分离 |
| **保守误报设计** | reviewer 被要求"只报严重问题"，避免过度挑剔阻塞流程 |
