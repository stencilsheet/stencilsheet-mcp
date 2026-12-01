# StencilSheet MCP server and plugin

StencilSheet (`https://stencilsheet.com`) turns reference photos into thermal-ready tattoo stencils directly in the browser.

This repository hosts the public MCP server metadata (`server.json`), the Claude plugin manifest (`.claude-plugin/plugin.json`), and the OpenAI/ChatGPT plugin bundle (`plugins/stencilsheet/`) for the live remote MCP server at `https://stencilsheet.com/mcp`.

## What the MCP server does

The remote MCP server at `https://stencilsheet.com/mcp` uses Streamable HTTP with no sign-in required. It exposes three read-only, stateless helper tools:

- `calculate_stencil_tiling`: Calculates exact multi-page sheet grids, overlap seams, printable margins, and calibration ruler checks in cm or inches for Spirit 8.5x11, Spirit 8.5x14, A4, and US Letter paper.
- `recommend_thermal_settings`: Returns tuned line sensitivity, outline weight, despeckle cleanup, contrast, shading contour count, and Spirit 3-ply paper feed tips for Phomemo M08F, Munbyn ITP05, Brother PocketJet, Epson EcoTank, and Spirit thermal copiers.
- `build_stencil_workbench_link`: Generates a preconfigured `https://stencilsheet.com/converter` link with printer preset, paper size, physical dimensions, horizontal skin-transfer mirror flip, preview palette, and sliders already set.

## Data handling and privacy

- The MCP server is stateless and read-only. It receives only the sizing, printer, and style parameters passed to the three helper tools and stores no conversation data, user accounts, or images.
- Reference photos are never sent to the MCP server. Opening a generated workbench link runs Instant Local conversion 100% inside the artist's browser on iPad or desktop.
- Privacy policy: `https://stencilsheet.com/privacy`
- Terms of service: `https://stencilsheet.com/terms`
- Support and printer guide: `https://stencilsheet.com/thermal-tattoo-stencil-printer-guide` (`hello@stencilsheet.com`)

## Setup instructions

### Claude (web, desktop, and mobile)

Install **StencilSheet** from the Claude Connectors Directory, or add it as a custom connector:

- Server URL: `https://stencilsheet.com/mcp`
- Authentication: None

### Claude Code

```bash
claude mcp add --transport http stencilsheet https://stencilsheet.com/mcp
```

### ChatGPT

Search for **StencilSheet** in ChatGPT Plugins / Apps, or connect `https://stencilsheet.com/mcp` with no authentication required.

### Cursor

Add the following entry to `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "stencilsheet": {
      "url": "https://stencilsheet.com/mcp"
    }
  }
}
```

### VS Code

Add the following entry to `.vscode/mcp.json`:

```json
{
  "servers": {
    "stencilsheet": {
      "type": "http",
      "url": "https://stencilsheet.com/mcp"
    }
  }
}
```

## Example prompts

- `Split a 34 x 36 cm half sleeve across Spirit 8.5x11 sheets with 12 mm overlap.`
- `Recommend Phomemo M08F thermal stencil settings for a black-and-grey realism rose.`
- `Build a mirrored Brother PocketJet converter link for a 16 x 28 cm forearm piece.`

## License

MIT License. Copyright (c) 2026 Lalian Limited.
