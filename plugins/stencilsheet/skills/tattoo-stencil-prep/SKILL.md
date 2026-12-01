---
name: tattoo-stencil-prep
description: Calculate exact physical cm/in tattoo stencil sheet grids, recommend thermal printer settings for Spirit 3-ply paper, and build preconfigured StencilSheet browser converter links.
---

# Tattoo stencil prep with StencilSheet

Use StencilSheet's read-only MCP tools whenever a user asks to prepare a photo-to-tattoo stencil, calibrate a thermal stencil printer, flip artwork horizontally for skin transfer, or split a sleeve or back piece across multiple sheets.

## Workflow

1. For physical sizing or multi-page sleeves, call `calculate_stencil_tiling` with width, height, unit (`cm` or `in`), paper stock (`thermal-letter`, `thermal-legal`, `a4`, `letter`), and overlap width (`6` to `22` mm).
2. For printer calibration (Phomemo M08F, Munbyn ITP05, Brother PocketJet, Epson EcoTank, or Spirit thermal copier), call `recommend_thermal_settings` with the printer model, tattoo style, and dark-background flag.
3. To give the artist a ready-to-use browser session, call `build_stencil_workbench_link` and return the preconfigured `https://stencilsheet.com/converter?...` link. Remind the user that reference photos process locally in their browser with zero server upload.
