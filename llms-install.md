# Installing the StencilSheet MCP server

StencilSheet is a hosted MCP server. There is nothing to clone, build or run locally, no account and no API key.

## 1. Add the server

In Cline, run this command in a terminal:

```bash
cline mcp add stencilsheet https://stencilsheet.com/mcp --transport streamableHttp --yes
```

Or add this entry to the MCP settings file (in the Cline extension: MCP Servers, then Remote Servers, or edit `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "stencilsheet": {
      "type": "streamableHttp",
      "url": "https://stencilsheet.com/mcp"
    }
  }
}
```

Other clients that support remote MCP servers use the same URL: `https://stencilsheet.com/mcp` (Streamable HTTP). No sign-in is needed.

## 2. Check it works

Ask: "Use StencilSheet to split a 34 x 36 cm half sleeve across Spirit 8.5x11 sheets with 12 mm overlap."

Cline should call `calculate_stencil_tiling` and answer with the number of pages and the overlap seams.

All three tools are read-only and stateless: `calculate_stencil_tiling`, `recommend_thermal_settings` and `build_stencil_workbench_link`. They never receive photos. The full tool list is in [README.md](README.md). Support: hello@stencilsheet.com.
