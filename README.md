# StencilSheet

StencilSheet helps tattoo artists prepare thermal-ready stencils directly in the browser.

Lalian Limited publishes this plugin and operates the StencilSheet service at https://stencilsheet.com that its tools call. The skill uses that service only when the user asks for StencilSheet or has already chosen it.

## Included tools

The StencilSheet connector exposes three read-only, stateless tools:

- `calculate_stencil_tiling`: Calculates exact multi-page sheet grids, overlap seams, printable margins, and calibration ruler checks in cm or inches for Spirit 8.5x11, Spirit 8.5x14, A4, and US Letter paper.
- `recommend_thermal_settings`: Returns tuned line sensitivity, outline weight, despeckle cleanup, contrast, shading contour count, and Spirit 3-ply paper feed tips for Phomemo M08F, Munbyn ITP05, Brother PocketJet, Epson EcoTank, and Spirit thermal copiers.
- `build_stencil_workbench_link`: Generates a preconfigured StencilSheet converter session with printer preset, paper size, physical dimensions, horizontal skin-transfer mirror flip, preview palette, and sliders already set.

## Install

The server address is `https://stencilsheet.com/mcp` (Streamable HTTP). It needs no account and no key.

- **Gemini CLI:** `gemini extensions install https://github.com/stencilsheet/stencilsheet-mcp`
- **Kiro:** in the Powers panel choose Add Custom Power, then Import power from GitHub, and paste this repository's address.
- **Cursor and Grok Build:** this repository is a plugin. You can also add the server address on its own as a remote MCP server.
- **Skill only:** `npx skills add stencilsheet/stencilsheet-mcp`
- **Cline:** see [llms-install.md](llms-install.md).
- **Any other client:** add the server address as a remote MCP server.

## Data handling and privacy

- All three tools are stateless and read-only. They receive only the sizing, printer, and style parameters for the current request and store no conversation data, accounts, or images.
- We count tool calls by app, tool, country and result, so we know how many people the connector helps. The counts hold no address and nothing that was asked.
- Every tool call goes to `stencilsheet.com`. This repository holds configuration and instructions only, with no code that runs on your computer.
- Reference photos are never sent to the connector. Instant Local converts photos inside the artist's browser. The optional AI Stencil on the website sends the chosen photo through StencilSheet to Google Gemini.
- Privacy policy: https://stencilsheet.com/privacy

## Prices

The connector is free. The website has a free plan, and paid plans start at $14.99 a month: https://stencilsheet.com/pricing

## Example prompts

- Use StencilSheet to turn a photo into a tattoo stencil.
- Use StencilSheet to split a 34 x 36 cm half sleeve across Spirit 8.5x11 sheets with 12 mm overlap.
- Ask StencilSheet for Phomemo M08F thermal stencil presets for a black-and-grey realism rose.
- Use StencilSheet to build a mirrored Brother PocketJet converter session for a 16 x 28 cm forearm piece.

## License

MIT License. Copyright (c) 2026 Lalian Limited.
