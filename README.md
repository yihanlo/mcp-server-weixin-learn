```json
{
  "mcpServers": {
    "mcp-server-weixin-learn": {
      "command": "java",
      "args": [
        "-Dspring.ai.mcp.server.stdio=true",
        "-jar",
        "/Users/fuzhengwei/Applications/apache-maven-3.8.4/repository/cn/bugstack/mcp/mcp-server-weixin-learn/1.0.0/mcp-server-weixin-learn-1.0.0.jar",
        "--weixin.api.original_id=YOUR_ORIGINAL_ID",
        "--weixin.api.app-id=YOUR_APP_ID",
        "--weixin.api.app-secret=YOUR_APP_SECRET",
        "--weixin.api.template_id=YOUR_TEMPLATE_ID",
        "--weixin.api.touser=YOUR_TOUSER"
      ]
    }
  }
}
```