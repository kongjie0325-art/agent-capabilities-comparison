# Skills 实操项目

## 项目结构

```
skills/
├── README.md
├── devops/
│   ├── SKILL.md          # DevOps 部署 Skill
│   └── templates/
│       ├── deploy.sh      # 部署脚本模板
│       └── rollback.sh    # 回滚脚本模板
├── network/
│   ├── SKILL.md          # 网络配置 Skill
│   └── templates/
│       ├── vpn-config.md
│       └── firewall-rules.sh
├── code-review/
│   └── SKILL.md          # 代码审查 Skill
└── tdd/
    └── SKILL.md          # TDD 工作流 Skill
```

## 使用方式

每个 Skill 是一个 `SKILL.md` 文件，可以直接放到 Agent 的 Skills 目录：

- **Claude Code**: `~/.claude/skills/`
- **Codex CLI**: `AGENTS.md` 引用
- **其他 Agent**: 参照各自文档

---

## DevOps Deploy Skill

```yaml
---
name: devops-deploy
description: 标准 DevOps 部署流程
trigger: auto
when: 用户提出部署/发布/上线要求
priority: high
---

# DevOps Deploy Skill

## 阶段 1：代码分析
- [ ] 检查代码语法和类型
- [ ] 检查安全漏洞（npm audit/pip audit）
- [ ] 检查依赖版本兼容性
- [ ] 检查配置文件格式

## 阶段 2：构建
- [ ] 执行构建命令（npm build / go build / pip install）
- [ ] 验证构建产物
- [ ] 记录构建版本号

## 阶段 3：测试
- [ ] 运行单元测试
- [ ] 运行集成测试
- [ ] 运行端到端测试（如适用）
- [ ] 检查测试覆盖率

## 阶段 4：部署
- [ ] 确认部署目标环境
- [ ] 备份当前版本
- [ ] 执行数据库迁移（如有）
- [ ] 推送代码/镜像
- [ ] 更新服务

## 阶段 5：验证
- [ ] 健康检查端点 (healthz)
- [ ] Smoke test 核心功能
- [ ] 检查日志是否有 error
- [ ] 验证监控告警

## 阶段 6：回滚方案
- [ ] 准备回滚命令
- [ ] 定义回滚触发条件
- [ ] 验证回滚脚本可用

## 坑 (Pitfalls)
1. 部署前务必确认数据库迁移是**向前兼容**的
2. 生产环境不要直接 merge 到 main 分支
3. 环境变量差异（dev/staging/prod）是常见故障源
4. 部署后至少观察 5 分钟再离开
5. 如果部署失败，第一时间回滚，不在生产环境调试
```
