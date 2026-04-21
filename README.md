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

1. 在 shell 中导出你的企查查 API Key 环境变量：

   ```bash
   export QCC_API_KEY="你的企查查 API Key"
   ```

   建议写入 `~/.bashrc` / `~/.zshrc` 或使用 direnv 管理，避免每次手动设置。

2. 在本仓库目录下启动 Claude Code。
3. 首次加载会弹出是否信任项目 MCP 配置，选择允许。
4. 执行 `claude mcp list` 查看四个 server 的连接状态，应全部为 connected。
5. 然后即可在对话中调用企业查询、风险、知产、经营等工具。

## 安全提醒

⚠️ `.mcp.json` 通过 `${QCC_API_KEY}` 占位符引用环境变量，**切勿将明文 Token 写入仓库**。如果你曾误将真实 Key 提交过：

- 立即登录 [企查查控制台](https://agent.qcc.com/) 作废泄露的 Key 并重新申请；
- 仅凭 `git revert` / 删除文件不足以清除历史，必须假定明文 Token 已经外泄；
- 如需彻底从 git 历史移除，可使用 `git filter-repo` 重写历史并强制推送，但仍须先完成上一步的 Key 轮换。

## 其他

- 企查查 MCP 已部署在云端，无需本地启动进程；任意支持 MCP 协议的客户端（Claude Code、Cursor、Cline、Cherry Studio 等）都可接入相同配置。
- 如需 SSE 模式，可把 `type` 改为 `sse` 并使用官方提供的 SSE URL。
