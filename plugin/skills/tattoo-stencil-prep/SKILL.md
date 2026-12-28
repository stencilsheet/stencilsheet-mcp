---
name: tattoo-stencil-prep
description: Work out how many sheets a tattoo stencil needs at true size, including large stencils split across pages, get starting thermal printer settings for Phomemo, Munbyn, Brother PocketJet and Epson EcoTank, and get a link to the StencilSheet photo to stencil converter with the tattoo size, paper and mirror image for transfer paper already set. Use when the user wants to make, size or print a tattoo stencil.
---

# Tattoo stencil prep with StencilSheet

StencilSheet is a hosted service at stencilsheet.com. Lalian Limited publishes this skill and operates the service. Every tool call goes to that service.

The three tools are read-only. They work out sheets, suggest settings and build links. They do not receive or create images: the stencil is made on the website, when the user opens the link and chooses a photo.

## Start here

- **The user wants a stencil from a photo, or has given no details yet:** call `build_stencil_workbench_link` with the details they gave, share the link, and ask how big the tattoo is and which printer they use.
- **The user gives a size:** call `calculate_stencil_tiling` and say how many sheets it takes.
- **The user names a printer, or prints come out faint, patchy or muddy:** call `recommend_thermal_settings`.

## Workflow

1. For physical sizing or multi-page sleeves, call `calculate_stencil_tiling` with width, height, unit (`cm` or `in`), paper stock (`thermal-letter`, `thermal-legal`, `a4`, `letter`), and overlap width (`6` to `22` mm).
2. For printer calibration (Phomemo M08F, Munbyn ITP05, Brother PocketJet, Epson EcoTank, or Spirit thermal copier), call `recommend_thermal_settings` with the printer model, tattoo style, and dark-background flag.
3. To give the artist a ready-to-use browser session, call `build_stencil_workbench_link` and share the returned converter session from the tool output. Explain that Instant Local keeps the reference photo in the browser. Running optional AI Stencil sends it through StencilSheet to Google Gemini. The connector never receives photos.
