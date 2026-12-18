# FindEnergyRates Electricity plugin

A ChatGPT plugin (Agent Plugins format) for the public FindEnergyRates MCP server. It compares current US home electricity plans with live data. Read-only, no sign-in.

- MCP endpoint: https://findenergyrates.com/mcp/public (Streamable HTTP, no auth)
- Server source: https://github.com/bfabian69/findenergyrates-mcp-server
- Docs: https://findenergyrates.com/developers/mcp

## Layout
- `plugin.json`: manifest and directory listing (`extensions.com.openai`)
- `mcp.json`: the remote MCP server, auth `none`
- `skills/electricity-rates/SKILL.md`: how to use the tools
- `assets/`: icon (512) and logo (1024)

## Build the upload ZIP
```
zip -r findenergyrates-1.2.0.zip plugin.json mcp.json skills assets
```

The tools only list and compare plans. They never enroll anyone.

Find Energy Rates is a registered electricity broker in Texas (PUCT BR250242). In Texas, plans that pay a referral fee on enrollment are marked `referral: true`; ranking is by price only.

Support: support@findenergyrates.com
