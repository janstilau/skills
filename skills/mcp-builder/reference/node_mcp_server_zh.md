# Node/TypeScript MCP Server 实现指南

## 概览

本文档提供了使用 MCP TypeScript SDK 实现 MCP server 的 Node/TypeScript 具体最佳实践和示例。内容涵盖项目结构、服务器设置、工具注册模式、使用 Zod 进行输入验证、错误处理以及完整的工作示例。

---

## 快速参考

### 关键导入
```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import express from "express";
import { z } from "zod";
```

### 服务器初始化
```typescript
const server = new McpServer({
  name: "service-mcp-server",
  version: "1.0.0"
});
```

### 工具注册模式
```typescript
server.registerTool(
  "tool_name",
  {
    title: "工具显示名称",
    description: "工具的作用描述",
    inputSchema: { param: z.string() },
    outputSchema: { result: z.string() }
  },
  async ({ param }) => {
    const output = { result: `已处理: ${param}` };
    return {
      content: [{ type: "text", text: JSON.stringify(output) }],
      structuredContent: output // 结构化数据的现代模式
    };
  }
);
```

---

## MCP TypeScript SDK

官方 MCP TypeScript SDK 提供：
- 用于服务器初始化的 `McpServer` 类
- 用于工具注册的 `registerTool` 方法
- 用于运行时输入验证的 Zod schema 集成
- 类型安全的工具处理程序实现

**重要 - 仅使用现代 API：**
- **务必使用**: `server.registerTool()`, `server.registerResource()`, `server.registerPrompt()`
- **切勿使用**: 已废弃的旧 API，如 `server.tool()`, `server.setRequestHandler(ListToolsRequestSchema, ...)`, 或手动注册处理程序
- `register*` 方法提供更好的类型安全性、自动 schema 处理，是推荐的方法

请参阅参考资料中的 MCP SDK 文档以获取完整详细信息。

## 服务器命名规范

Node/TypeScript MCP server 必须遵循以下命名模式：
- **格式**: `{service}-mcp-server` (小写，连字符分隔)
- **示例**: `github-mcp-server`, `jira-mcp-server`, `stripe-mcp-server`

名称应当：
- 通用（不绑定特定功能）
- 描述正在集成的服务/API
- 易于从任务描述中推断
- 不包含版本号或日期

## 项目结构

为 Node/TypeScript MCP server 创建以下结构：

```
{service}-mcp-server/
├── package.json
├── tsconfig.json
├── README.md
├── src/
│   ├── index.ts          # 包含 McpServer 初始化的主入口点
│   ├── types.ts          # TypeScript 类型定义和接口
│   ├── tools/            # 工具实现（每个领域一个文件）
│   ├── services/         # API 客户端和共享实用程序
│   ├── schemas/          # Zod 验证 schemas
│   └── constants.ts      # 共享常量 (API_URL, CHARACTER_LIMIT 等)
└── dist/                 # 构建后的 JavaScript 文件 (入口点: dist/index.js)
```

## 工具实现

### 工具命名

工具名称使用 snake_case（蛇形命名法）（例如 "search_users", "create_project", "get_channel_info"），并使用清晰、面向动作的名称。

**避免命名冲突**：包含服务上下文以防止重叠：
- 使用 "slack_send_message" 而不仅是 "send_message"
- 使用 "github_create_issue" 而不仅是 "create_issue"
- 使用 "asana_list_tasks" 而不仅是 "list_tasks"

### 工具结构

使用 `registerTool` 方法注册工具，需满足以下要求：
- 使用 Zod schemas 进行运行时输入验证和类型安全检查
- 必须明确提供 `description` 字段 - JSDoc 注释**不会**自动提取
- 显式提供 `title`, `description`, `inputSchema`, 和 `annotations`
- `inputSchema` 必须是 Zod schema 对象（不是 JSON schema）
- 显式定义所有参数和返回值的类型

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({
  name: "example-mcp",
  version: "1.0.0"
});

// 用于输入验证的 Zod schema
const UserSearchInputSchema = z.object({
  query: z.string()
    .min(2, "查询至少需要 2 个字符")
    .max(200, "查询不能超过 200 个字符")
    .describe("用于匹配姓名/邮箱的搜索字符串"),
  limit: z.number()
    .int()
    .min(1)
    .max(100)
    .default(20)
    .describe("返回的最大结果数"),
  offset: z.number()
    .int()
    .min(0)
    .default(0)
    .describe("分页跳过的结果数"),
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("输出格式：'markdown' 为人类可读，'json' 为机器可读")
}).strict();

// 从 Zod schema 定义类型
type UserSearchInput = z.infer<typeof UserSearchInputSchema>;

server.registerTool(
  "example_search_users",
  {
    title: "搜索示例用户",
    description: `通过姓名、邮箱或团队在示例系统中搜索用户。

该工具在示例平台的所有用户档案中进行搜索，支持部分匹配和各种搜索过滤器。它**不**创建或修改用户，仅搜索现有用户。

参数:
  - query (string): 用于匹配姓名/邮箱的搜索字符串
  - limit (number): 返回的最大结果数，1-100 之间 (默认: 20)
  - offset (number): 分页跳过的结果数 (默认: 0)
  - response_format ('markdown' | 'json'): 输出格式 (默认: 'markdown')

返回:
  JSON 格式: 结构化数据，schema 如下:
  {
    "total": number,           // 找到的匹配总数
    "count": number,           // 本次响应的结果数
    "offset": number,          // 当前分页偏移量
    "users": [
      {
        "id": string,          // 用户 ID (例如 "U123456789")
        "name": string,        // 全名 (例如 "John Doe")
        "email": string,       // 邮箱地址
        "team": string,        // 团队名称 (可选)
        "active": boolean      // 用户是否激活
      }
    ],
    "has_more": boolean,       // 是否有更多结果
    "next_offset": number      // 下一页的偏移量 (如果 has_more 为 true)
  }

示例:
  - 适用场景: "查找所有营销团队成员" -> 参数 query="team:marketing"
  - 适用场景: "搜索 John 的账号" -> 参数 query="john"
  - 不适用场景: 你需要创建用户 (请使用 example_create_user)

错误处理:
  - 如果请求过多返回 "Error: Rate limit exceeded" (429 状态码)
  - 如果搜索结果为空返回 "No users found matching '<query>'"`,
    inputSchema: UserSearchInputSchema,
    annotations: {
      readOnlyHint: true,
      destructiveHint: false,
      idempotentHint: true,
      openWorldHint: true
    }
  },
  async (params: UserSearchInput) => {
    try {
      // 实现代码...
    } catch (error) {
       // 错误处理...
    }
  }
);
```
