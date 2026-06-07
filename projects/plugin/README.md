# Plugin 实操项目

## 项目结构

```
plugin/
├── README.md
├── claude-code-plugin/
│   ├── SKILL.md               # 核心 Skill
│   ├── mcp.json                # 插件内的 MCP 配置
│   ├── commands/
│   │   └── vps-status.md       # 自定义 /vps-status 命令
│   └── hooks/
│       ├── pre-deploy.md       # 部署前钩子
│       └── post-deploy.md      # 部署后钩子
└── plugin-examples/
    ├── vps-monitor/             # VPS 监控插件
    │   ├── SKILL.md
    │   └── commands/
    │       └── monitor.md
    └── code-reviewer/           # 代码审查插件
        ├── SKILL.md
        └── hooks/
            └── pre-commit.md
```

## Claude Code Plugin 开发指南

### Plugin 的组成

一个 Claude Code Plugin 可以包含：

| 文件 | 必选？ | 说明 |
|------|--------|------|
| `SKILL.md` | ✅ 是 | 核心 Skill，定义插件功能 |
| `mcp.json` | ❌ 可选 | 插件自带的 MCP Server 配置 |
| `commands/*.md` | ❌ 可选 | 自定义斜杠命令 |
| `hooks/*.md` | ❌ 可选 | 事件触发钩子 |
| `agents/*.md` | ❌ 可选 | 子 Agent 定义 |

### Plugin 安装

```bash
# 从本地路径安装
/plugin install /path/to/my-plugin

# 从市场安装
/plugin marketplace install vps-monitor

# 查看已安装
/plugin list

# 卸载
/plugin remove my-plugin
```

---

## 示例：VPS 监控插件 (SKILL.md)

```yaml
---
name: vps-monitor
description: VPS 服务监控和管理
version: 1.0.0
author: kongjie0325-art
trigger: auto
when: 用户提到 VPS、服务器状态、监控
commands:
  - name: vps-status
    description: 查看指定 VPS 的状态
  - name: vps-logs
    description: 查看服务日志
  - name: vps-restart
    description: 重启服务
---

# VPS Monitor Plugin

## 概述
VPS 监控插件通过 SSH MCP 连接到远程 VPS，提供实时监控和管理功能。

## 依赖
- SSH MCP Server 必须已配置

## 命令

### `/vps-status <hostname> [service]`
查看 VPS 或指定服务的运行状态。

```
/vps-status web-01          → 查看 web-01 整体状态
/vps-status web-01 nginx    → 查看 nginx 服务状态
```

### `/vps-logs <hostname> <service> [lines=50]`
查看服务的最近日志。

### `/vps-restart <hostname> <service>`
重启指定服务，执行前会确认。

## 流程

当用户执行 `/vps-status web-01`:
1. 通过 SSH MCP 连接到 web-01
2. 执行 `uptime && free -h && df -h`
3. 执行 `systemctl list-units --type=service --state=running | head -20`
4. 汇总结果，返回可读状态报告

## 坑
- SSH 连接超时设置为 10s，超时视为服务不可用
- 敏感操作（重启/停服）必须二次确认
- 日志文件过大时自动截取最后 N 行
```

---

## 示例：部署前 Hook

```markdown
# Pre-deploy Hook

## 触发条件
在每次执行部署相关操作前触发。

## 检查清单
1. [ ] 当前分支是否允许部署？（main/staging 允许，feature 不允许）
2. [ ] 是否有未推送的提交？
3. [ ] 最近一次 CI 是否通过？
4. [ ] 目标环境是否健康？
5. [ ] 数据库迁移是否已审查？

## 如果检查失败
- 阻止部署
- 输出失败原因和修复建议
- 不要自动修改代码绕过检查
```
