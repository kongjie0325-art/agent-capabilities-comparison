# 🤖 Agent Capabilities Comparison: Skills vs MCP vs Plugin

## 全能 Agent 的三大核心能力

这是一个关于 **AI Agent** 三大核心能力的深度分析项目：

| 能力 | 本质 | 作用 |
|------|------|------|
| 🔧 **Skills** | 知识 + 流程模板 | **告诉 Agent 怎么做** |
| 🔗 **MCP** | 工具调用标准协议 | **让 Agent 能做** |
| 🧩 **Plugin** | 特定功能扩展 | **增加某个能力** |

---

### 🧠 一句话理解

- **Skills** = 大脑经验（怎么做好一件事）
- **MCP** = 手和脚（怎么调用外部工具）
- **Plugin** = 特殊工具包（某个垂直功能的封装）

---

## 📚 内容目录

| 文件 | 内容 |
|------|------|
| [docs/01-skills-deep-dive.md](docs/01-skills-deep-dive.md) | Skills 深度解析 — 格式、最佳实践、生态系统 |
| [docs/02-mcp-deep-dive.md](docs/02-mcp-deep-dive.md) | MCP 深度解析 — 协议、服务器、客户端生态 |
| [docs/03-plugin-deep-dive.md](docs/03-plugin-deep-dive.md) | Plugin 深度解析 — 各框架插件架构对比 |
| [docs/04-horizontal-comparison.md](docs/04-horizontal-comparison.md) | 横向对比 + 选择指南 |
| [docs/05-framework-architecture.md](docs/05-framework-architecture.md) | 主流框架架构图（Claude Code / Codex / Cline / Roo Code / OpenHands） |
| [docs/06-ai-agent-timeline.md](docs/06-ai-agent-timeline.md) | AI Agent 发展时间线（2024 → 2026） |

---

## 🗺️ 主流 Agent 框架架构图

```
用户请求
   │
   ▼
┌──────────────────────────────┐
│        Planner Skill         │ ← 决定怎么做
│    (Skills: 流程 + 经验)      │
└──────────┬───────────────────┘
           │
┌──────────▼───────────────────┐
│         Memory               │ ← 跨会话记忆
│   (短期上下文 + 长期记忆)      │
└──────────┬───────────────────┘
           │
┌──────────▼───────────────────┐
│         RAG                  │ ← 知识检索
│   (文档/代码库/知识库)         │
└──────────┬───────────────────┘
           │
┌──────────▼───────────────────┐
│         MCP                  │ ← 执行层
│   (GitHub/FileSystem/Docker) │
└──────────┬───────────────────┘
           │
┌──────────▼───────────────────┐
│        Plugin                │ ← 功能补充
│   (Notion/Jira/Weather)      │
└──────────┬───────────────────┘
           │
┌──────────▼───────────────────┐
│     结果验证 & Self-Check    │ ← 闭环反馈
└──────────────────────────────┘
```

---

## 📊 一句话总结：你的场景最优配置

如果您做 **开发 / VPS / 自动化**：

| 层次 | 推荐配置 |
|------|---------|
| **模型** | GPT-5 / Claude Opus 4 |
| **Skills** | DevOps Skills + Network Skills + 代码审查 |
| **Memory** | 长期记忆（Hermes / Claude Memory） |
| **MCP** | GitHub + Filesystem + Browser + Docker |
| **Plugin** | 按需安装，如 Shadowrocket / VPS 监控 |

**能力增益估算：**

```
仅模型           ≈  1x
模型 + Plugin    ≈  2x
模型 + MCP       ≈  5x
模型 + Skills    ≈  8x
模型 + Skills + MCP + Memory  ≈  20x+
```

> 📌 Skills 决定质量上限，Memory 决定连续性，MCP 决定执行力，Plugin 补齐生态缺口。

---

## 🧬 三个独立子项目

本项目包含三个独立的实操子项目：

| 子项目 | 说明 |
|--------|------|
| `projects/skills/` | Skills 最佳实践示例 — DevOps / Network / Code Review |
| `projects/mcp/` | MCP Server 搭建和配置示例 |
| `projects/plugin/` | Claude Code Plugin 开发示例 |

---

## 📖 许可

MIT — 自由使用、修改、分享。
