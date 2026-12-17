# Installing the Borbur Salary & Tax MCP server

This is a hosted remote MCP server. Nothing needs to be cloned, built or installed, and no API key or sign-in is needed.

- Endpoint: `https://borbur.net/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "borbur": {
      "type": "streamableHttp",
      "url": "https://borbur.net/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Check that it works

Ask: "What is the net salary for 50,000 euros gross in Spain in 2026?"
The `spain_net_salary` tool should answer with the take-home pay and a link to the matching borbur.net page.

All 31 tools are read-only. Results are estimates on 2026 rules, for comparison, not tax advice.
Docs: https://borbur.net/developers/
