---
title: "MCP 协议深度解析——为 AI 工作流构建自定义工具服务器"
date: 2026-04-12
tags: [MCP, Model Context Protocol, AI工具集成, MCP Server开发, AI工作流]
categories: [AI工具实战]
description: "跳过入门，直接讲如何从零搭建生产可用的 MCP Server：协议细节、Streamable HTTP vs SSE 传输层选型、token 预算管理、与 CI/CD 集成的真实踩坑记录。"
---

市面上 99% 的 MCP 文章都在讲「MCP 是什么」和「怎么用现成的 server」。这篇不一样——我假设你已经知道 MCP 的基本概念，直接讲**自己写一个 MCP Server** 的实现细节、踩坑和生产级优化。

读完这篇，你能独立搭建一个可以接入 Claude 的 MCP Server，理解两种传输层的本质差异，并且知道怎么控制 token 开销不让账单爆炸。

---

## 为什么要自己写 MCP Server？

现成的 MCP Server（GitHub、Slack、数据库等）能覆盖通用场景，但一旦你有内部系统——私有 API、自研工具链、定制化工作流——就必须自己动手。

更重要的是：**MCP Server 是你控制 AI 能力边界的地方**。你决定暴露哪些工具、怎么格式化返回值、token 预算怎么分配。这些决策直接影响 AI 的行为质量和成本。

---

## MCP 协议核心结构

先快速过一遍协议层，后面的实现细节才有意义。

MCP 是一个 JSON-RPC 2.0 协议，定义了三类原语：

| 原语 | 方向 | 用途 |
|------|------|------|
| **Tools** | Server → Client | AI 可调用的函数，有输入 schema |
| **Resources** | Server → Client | 可读取的数据源（文件、API 响应等） |
| **Prompts** | Server → Client | 预定义的提示模板 |

```mermaid
graph LR
    A[Claude / AI Client] -->|JSON-RPC 请求| B[MCP Server]
    B -->|工具调用结果| A
    B --> C[内部 API]
    B --> D[数据库]
    B --> E[文件系统]
```

协议握手流程：

```mermaid
sequenceDiagram
    participant C as Claude
    participant S as MCP Server
    C->>S: initialize (协议版本, 客户端能力)
    S->>C: initialize 响应 (服务端能力, 工具列表)
    C->>S: initialized (确认)
    C->>S: tools/call (工具名, 参数)
    S->>C: 工具执行结果
```

---

## 传输层选型：Streamable HTTP vs SSE

这是最容易踩坑的地方，也是大多数文章跳过的部分。

### SSE（Server-Sent Events）

旧版 MCP 规范（2024-11-05）使用 SSE。客户端通过 GET 建立长连接，服务端推送事件流；客户端通过 POST 发送请求。

```
GET /sse          ← 建立 SSE 连接
POST /messages    ← 发送 JSON-RPC 请求
```

**问题**：SSE 是单向流，需要维护两个 HTTP 连接。在有负载均衡、反向代理的环境下，长连接容易被超时断开，需要额外的重连逻辑。

### Streamable HTTP（推荐）

新版规范（2025-03-26）引入 Streamable HTTP，用单个 POST 端点处理所有通信：

```
POST /mcp         ← 所有请求走这里
```

服务端可以返回：
- 普通 JSON 响应（单次请求/响应）
- SSE 流（需要流式输出时）

**优势**：无状态，天然兼容负载均衡，部署更简单。

| 特性 | SSE | Streamable HTTP |
|------|-----|-----------------|
| 连接数 | 2（GET + POST） | 1（POST） |
| 负载均衡 | 需要粘性会话 | 无状态，直接支持 |
| 流式输出 | 原生支持 | 按需切换 |
| 规范版本 | 2024-11-05 | 2025-03-26 |
| 推荐场景 | 遗留系统兼容 | 新项目首选 |

---

## 动手：用 TypeScript 写一个 MCP Server

用官方 SDK，不要手写 JSON-RPC。

### 安装依赖

```bash
npm install @modelcontextprotocol/sdk zod express
npm install -D typescript @types/node @types/express
```

### 最小可运行示例

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { z } from "zod";
import express from "express";

const app = express();
app.use(express.json());

// 创建 MCP Server 实例
const server = new McpServer({
  name: "my-internal-tools",
  version: "1.0.0",
});

// 注册工具：查询内部 API
server.tool(
  "get_deploy_status",
  "获取指定服务的最新部署状态",
  {
    service: z.string().describe("服务名称，如 api-gateway"),
    env: z.enum(["staging", "production"]).describe("环境"),
  },
  async ({ service, env }) => {
    // 调用你的内部 API
    const status = await fetchDeployStatus(service, env);
    return {
      content: [
        {
          type: "text",
          // 关键：控制返回内容的 token 量
          text: formatDeployStatus(status),
        },
      ],
    };
  }
);

// Streamable HTTP 传输层
const transport = new StreamableHTTPServerTransport({
  sessionIdGenerator: undefined, // 无状态模式
});

app.post("/mcp", async (req, res) => {
  await transport.handleRequest(req, res, req.body);
});

await server.connect(transport);
app.listen(3000, () => console.log("MCP Server running on :3000"));
// 注意：顶层 await 需要 ESM 模式。在 package.json 中添加 "type": "module"
```

### 工具 Schema 设计原则

工具的 input schema 直接影响 AI 的调用质量。几个实战原则：

```typescript
// 差：参数描述模糊，AI 容易传错
server.tool("query_db", "查询数据库", {
  query: z.string(),
});

// 好：明确约束，减少 AI 猜测
server.tool(
  "query_db",
  "执行只读 SQL 查询，返回最多 100 行结果",
  {
    sql: z
      .string()
      .describe("只读 SELECT 语句，禁止 INSERT/UPDATE/DELETE")
      .max(2000),
    limit: z
      .number()
      .int()
      .min(1)
      .max(100)
      .default(20)
      .describe("返回行数上限"),
  },
  async ({ sql, limit }) => {
    // 服务端再做一次校验，不信任 AI 的自我约束
    if (!/^\s*SELECT/i.test(sql)) {
      return { content: [{ type: "text", text: "错误：只允许 SELECT 语句" }] };
    }
    // ...
  }
);
```

---

## Token 预算管理：最容易被忽视的生产问题

工具返回值直接进入 context window。如果你的工具返回一个 10000 行的日志文件，每次调用就烧掉几万 token。

### 问题场景

```typescript
// 危险：直接返回原始数据
async ({ service }) => {
  const logs = await getLogs(service); // 可能返回 MB 级数据
  return { content: [{ type: "text", text: JSON.stringify(logs) }] };
};
```

### 解决方案：分层返回

```typescript
async ({ service, detail_level }) => {
  const logs = await getLogs(service);

  if (detail_level === "summary") {
    // 摘要模式：只返回关键指标
    return {
      content: [
        {
          type: "text",
          text: `最近 1 小时：${logs.errorCount} 个错误，${logs.warnCount} 个警告。最新错误：${logs.latestError?.message ?? "无"}`,
        },
      ],
    };
  }

  // 详情模式：截断 + 分页
  const truncated = logs.entries.slice(0, 50);
  return {
    content: [
      {
        type: "text",
        text: [
          `共 ${logs.total} 条日志，显示最新 50 条：`,
          ...truncated.map((l) => `[${l.level}] ${l.timestamp} ${l.message}`),
          logs.total > 50 ? `\n... 还有 ${logs.total - 50} 条，使用 offset 参数翻页` : "",
        ].join("\n"),
      },
    ],
  };
};
```

### Token 预算估算表

| 返回内容类型 | 典型 token 量 | 建议上限 |
|-------------|--------------|---------|
| 状态摘要 | 50–200 | 500 |
| 结构化数据（JSON） | 500–2000 | 2000 |
| 日志/文本 | 1000–50000 | 3000（截断） |
| 代码文件 | 500–10000 | 4000（截断） |

**原则：工具返回值应该是「答案」，不是「原始数据」。** 在 server 端做好过滤和格式化，让 AI 拿到的是已经处理过的信息。

---

## 与 CI/CD 集成：真实案例

我在一个内部项目里把 MCP Server 接入了 GitHub Actions 流水线，让 Claude 能直接查询构建状态、触发部署、读取测试报告。

### 架构

```mermaid
graph TB
    A[Claude Desktop / API] -->|MCP 协议| B[MCP Server]
    B --> C[GitHub Actions API]
    B --> D[内部部署系统]
    B --> E[测试报告存储]
    
    subgraph 工具集
        F[get_pipeline_status]
        G[trigger_deploy]
        H[get_test_report]
    end
    
    B --- F
    B --- G
    B --- H
```

### 关键踩坑：工具幂等性

`trigger_deploy` 这类有副作用的工具，AI 可能在一次对话里多次调用（比如确认失败后重试）。必须在 server 端做幂等保护：

```typescript
server.tool(
  "trigger_deploy",
  "触发指定服务的部署，同一 commit 在 10 分钟内只能触发一次",
  {
    service: z.string(),
    commit_sha: z.string().length(40).describe("完整的 40 位 commit SHA"),
    env: z.enum(["staging", "production"]),
  },
  async ({ service, commit_sha, env }) => {
    // 幂等检查：同一 commit 10 分钟内不重复触发
    const recentDeploy = await getRecentDeploy(service, commit_sha, env);
    if (recentDeploy && Date.now() - recentDeploy.triggeredAt < 10 * 60 * 1000) {
      return {
        content: [
          {
            type: "text",
            text: `部署已在 ${Math.round((Date.now() - recentDeploy.triggeredAt) / 1000)} 秒前触发，当前状态：${recentDeploy.status}。部署 ID：${recentDeploy.id}`,
          },
        ],
      };
    }

    const deploy = await triggerDeploy(service, commit_sha, env);
    return {
      content: [
        {
          type: "text",
          text: `部署已触发。ID：${deploy.id}，预计完成时间：${deploy.estimatedDuration} 秒`,
        },
      ],
    };
  }
);
```

### 权限控制

MCP Server 是你的 AI 和内部系统之间的网关，权限控制必须在这里做，不能依赖 AI 的「自我约束」：

```typescript
// 在 transport 层做认证，并将调用者信息存入模块级 Map
// 注意：MCP SDK 的 tool handler 不会自动传递 Express req 的自定义属性，
// 需要通过闭包或 AsyncLocalStorage 等方式桥接上下文。
// 下面用 AsyncLocalStorage 实现线程安全的上下文传递：
import { AsyncLocalStorage } from "async_hooks";

const callerStorage = new AsyncLocalStorage<{ id: string; permissions: string[] }>();

app.post("/mcp", async (req, res) => {
  const token = req.headers.authorization?.replace("Bearer ", "");
  if (!isValidToken(token)) {
    res.status(401).json({ error: "Unauthorized" });
    return;
  }

  const caller = await getCallerFromToken(token);
  // 用 AsyncLocalStorage 在整个请求生命周期内传递调用者上下文
  callerStorage.run(caller, async () => {
    await transport.handleRequest(req, res, req.body);
  });
});

// 在工具内部通过 AsyncLocalStorage 获取调用者，做细粒度权限检查
server.tool("trigger_deploy", "...", { env: z.enum(["staging", "production"]) }, async ({ env }) => {
  const caller = callerStorage.getStore();
  if (env === "production" && !caller?.permissions.includes("deploy:production")) {
    return {
      content: [{ type: "text", text: "错误：你没有生产环境部署权限" }],
      isError: true,
    };
  }
  // ...
});
```

---

## 错误处理：让 AI 知道发生了什么

工具出错时，不要直接抛异常——返回结构化的错误信息，让 AI 能理解并决定下一步：

```typescript
// 差：抛异常，AI 拿到的是 Internal Server Error
async ({ service }) => {
  const data = await fetchData(service); // 可能抛异常
  return { content: [{ type: "text", text: data }] };
};

// 好：捕获并格式化错误
async ({ service }) => {
  try {
    const data = await fetchData(service);
    return { content: [{ type: "text", text: formatData(data) }] };
  } catch (err) {
    const message = err instanceof Error ? err.message : "未知错误";
    return {
      content: [
        {
          type: "text",
          text: `查询失败：${message}。建议：检查服务名称是否正确，或稍后重试。`,
        },
      ],
      isError: true, // 标记为错误，AI 会知道这次调用失败了
    };
  }
};
```

---

## 本地调试：用 MCP Inspector

官方提供了 MCP Inspector，可以直接在浏览器里测试你的 server：

```bash
npx @modelcontextprotocol/inspector
```

启动后访问 `http://localhost:5173`，填入你的 server 地址，就能手动调用工具、查看请求/响应的完整 JSON。

比写测试脚本快得多，强烈推荐在开发阶段用这个。

---

## 生产部署 Checklist

```
□ 使用 Streamable HTTP 传输层（新项目）
□ 工具 schema 有清晰的 description 和约束
□ 返回值做了截断/摘要，单次不超过 3000 token
□ 有副作用的工具做了幂等保护
□ 在 transport 层做了认证
□ 在工具内部做了细粒度权限检查
□ 错误返回结构化信息 + isError: true
□ 用 MCP Inspector 做过手动测试
□ 有健康检查端点（/health）
□ 日志记录了每次工具调用（服务名、参数摘要、耗时）
```

---

## 最佳实践总结

**工具设计**：一个工具做一件事，名字用动词+名词（`get_deploy_status`，不是 `deploy`）。参数 schema 越精确，AI 调用越准确。

**返回值**：永远在 server 端做数据处理，返回「答案」而不是「原始数据」。token 是钱，别浪费。

**安全**：MCP Server 是 AI 和内部系统的边界，认证和权限控制必须在这里做，不能信任 AI 的自我约束。

**传输层**：新项目用 Streamable HTTP，不要用 SSE，除非你有遗留系统兼容需求。

---

## 延伸阅读

- [MCP 官方规范](https://modelcontextprotocol.io/specification/2025-03-26)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
