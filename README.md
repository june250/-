# 企查查 MCP 配置

本仓库提供 Claude Code 接入 **企查查 MCP Server** 的项目级配置。

## 包含的 MCP Servers

项目根目录下的 [`.mcp.json`](./.mcp.json) 按官方「Skills」维度拆分为四个 MCP Server，均通过 Streamable HTTP（Bearer 鉴权）连接企查查云端服务：

| 名称            | 能力          | Endpoint                                      |
| --------------- | ------------- | --------------------------------------------- |
| `qcc-company`   | 企业基础信息  | `https://agent.qcc.com/mcp/company/stream`    |
| `qcc-risk`      | 风险信息      | `https://agent.qcc.com/mcp/risk/stream`       |
| `qcc-ipr`       | 知识产权      | `https://agent.qcc.com/mcp/ipr/stream`        |
| `qcc-operation` | 经营信息      | `https://agent.qcc.com/mcp/operation/stream`  |

鉴权方式：`Authorization: Bearer <你的企查查 API Key>`。Key 可在 [企查查智能体数据平台](https://agent.qcc.com/) 控制台获取。

## 在 Claude Code 中启用

1. 在本仓库目录下启动 Claude Code。
2. 首次加载会弹出是否信任项目 MCP 配置，选择允许。
3. 执行 `claude mcp list` 查看四个 server 的连接状态，应全部为 connected。
4. 然后即可在对话中调用企业查询、风险、知产、经营等工具。

## 安全提醒

⚠️ `.mcp.json` 中直接写入了 Bearer Token。如果本仓库会被推送到公开托管平台，请：

- 将 `.mcp.json` 加入 `.gitignore`，仅在本地保留；
- 或在控制台旋转该 Key，改用企查查允许的占位符 / 环境变量引用方式；
- 泄露的 Key 应立刻作废并重新申请。

## 其他

- 企查查 MCP 已部署在云端，无需本地启动进程；任意支持 MCP 协议的客户端（Claude Code、Cursor、Cline、Cherry Studio 等）都可接入相同配置。
- 如需 SSE 模式，可把 `type` 改为 `sse` 并使用官方提供的 SSE URL。
