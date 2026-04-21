# 企查查 MCP 配置

本仓库提供 Claude Code 接入 **企查查 MCP Server** 的项目级配置。

## 配置文件

项目根目录下的 [`.mcp.json`](./.mcp.json) 定义了 `qcc-mcp-server`，通过 Streamable HTTP 方式连接企查查官方 MCP 服务：

```json
{
  "mcpServers": {
    "qcc-mcp-server": {
      "type": "http",
      "url": "https://mcp.qcc.com/basic/stream?key=YOUR_QCC_API_KEY"
    }
  }
}
```

## 使用步骤

1. **注册账号**：前往 [企查查智能体数据平台](https://agent.qcc.com/) 注册并登录。
2. **开通 Skills**：根据业务场景按需开通企业信息相关模块。
3. **获取 API Key**：在控制台点击「获取 API Key」，完成验证后得到专属接入 URL。
4. **替换占位符**：将 `.mcp.json` 中的 `YOUR_QCC_API_KEY` 替换为你自己的 key；若官方提供了完整 URL，直接整段替换 `url` 字段即可。
5. **在 Claude Code 中启用**：
   - 在本仓库目录下启动 Claude Code，会提示是否信任并加载项目 MCP 服务器，选择允许。
   - 也可通过 `claude mcp list` 查看已注册的服务器状态。

## 说明

- 企查查 MCP 已部署在云端，无需本地启动进程，任何支持 MCP 协议的客户端（Claude Code、Cursor、Cline、Cherry Studio 等）都可接入。
- 如需切换到 SSE 模式，可将 `type` 改为 `sse` 并使用官方提供的 SSE URL。
- 请妥善保管 API Key，避免提交到公开仓库。
