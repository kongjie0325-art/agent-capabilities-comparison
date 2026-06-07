# MCP 实操项目

## 项目结构

```
mcp/
├── README.md
├── configs/
│   ├── claude-code-mcp.json      # Claude Code MCP 配置
│   ├── codex-mcp.json            # Codex CLI MCP 配置
│   └── generic-mcp.json          # 通用 MCP 配置模板
└── servers/
    ├── minimal-server/
    │   ├── package.json
    │   ├── tsconfig.json
    │   └── index.ts              # 最简 MCP Server 示例
    └── weather-server/
        ├── package.json
        ├── tsconfig.json
        └── index.ts              # 天气查询 MCP Server
```

## MCP 配置示例

### 通用 MCP 配置（claude_desktop_config.json）

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_TOKEN": "<your-token>"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/allowed/dir"
      ]
    },
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-playwright"
      ]
    },
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:pass@localhost:5432/db"
      ]
    }
  }
}
```

### 轻量配置（仅 GitHub + Filesystem）

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"]
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/opt/data"
      ]
    }
  }
}
```

---

## 最简 MCP Server 示例

一个完整的 MCP Server 只需 40 行代码：

```typescript
// servers/minimal-server/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server(
  {
    name: "minimal-server",
    version: "1.0.0",
  },
  {
    capabilities: {
      tools: {},
      resources: {},
    },
  }
);

// 定义工具
server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [
    {
      name: "greet",
      description: "向用户问好",
      inputSchema: {
        type: "object",
        properties: {
          name: { type: "string", description: "用户名字" },
        },
        required: ["name"],
      },
    },
  ],
}));

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === "greet") {
    const name = request.params.arguments?.name;
    return {
      content: [{ type: "text", text: `你好，${name}！我是你的 MCP Server。` }],
    };
  }
  throw new Error("未知工具");
});

// 启动
const transport = new StdioServerTransport();
await server.connect(transport);
```

---

## MCP Server 搭建步骤

```bash
# 1. 创建项目
mkdir my-mcp-server && cd my-mcp-server
npm init -y

# 2. 安装 MCP SDK
npm install @modelcontextprotocol/sdk

# 3. 创建 index.ts
# （见上方示例）

# 4. 构建
npx tsc

# 5. 测试（直接在命令行试）
node dist/index.js
# 输入 JSON-RPC 请求看响应

# 6. 配置到 Agent
# 在 claude_desktop_config.json 或对应配置文件中添加
```
