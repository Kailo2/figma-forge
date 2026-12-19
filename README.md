# Figma Forge

**Drop one HTML file. Take the whole Figma file.**

Figma Forge turns a single HTML page into a complete, structured Figma handoff, measured in your browser.

[![Website](https://img.shields.io/badge/Website-figmaforge.kesug.com-ff9500)](https://figmaforge.kesug.com)
[![Free trial](https://img.shields.io/badge/Start%20free-2%20hours%2C%20no%20card-111111)](https://figmaforge.kesug.com/auth?mode=signup)
[![Design Tokens](https://img.shields.io/badge/Tokens-Design%20Tokens%202025.10-111111)](https://figmaforge.kesug.com)
[![Bilingual](https://img.shields.io/badge/Languages-English%20%7C%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-111111)](https://figmaforge.kesug.com)

![Figma Forge](assets/banner.svg)

## What it does

Most design handoffs still end with a designer redrawing screens that already exist in the browser. Figma Forge removes that step.

Give it one HTML file (or paste the code). It measures every box in your browser and returns the full architecture:

- **Variables** with dark values
- **Named text styles**
- **Nested auto layout** with per-axis sizing (FIXED / HUG / FILL)
- **Variants and component properties**
- **Effect styles** and gradients as real paints
- **WCAG contrast audit** and responsive flags
- **Full node tree**

Nothing is uploaded. The analysis runs locally in your browser, with no trackers.

## Outputs from the same pass

| File | What it is |
| --- | --- |
| `code.js` | A Figma plugin script that rebuilds the structure |
| `tokens.json` | Design Tokens 2025.10 format (DTCG) |
| `design.json` | Full measured design data |
| `manifest.json` | Plugin manifest |
| HTML board | Standalone delivery board |
| PDF | Delivery document |

Plus a studio canvas for multi-page boards, move and resize guides, and a component market with 105 ready blocks. Bilingual: English and Persian.

## Pricing

| Plan | Price | Seats |
| --- | --- | --- |
| Free | 2 hours at signup, no card | 1 |
| Solo | $12/month | 1 |
| Studio | $24/month | 5 |
| Agency | $49/month | 20 |
| Enterprise | Custom | Custom |

Free time: 2 hours at signup, +1 hour for each invited friend, and free days for a confirmed bug report. The trial runs on your own HTML and shows the first two board sections; all exports unlock on a paid plan.

## Links

- Website: https://figmaforge.kesug.com
- Start free: https://figmaforge.kesug.com/auth?mode=signup
- Try the trial: https://figmaforge.kesug.com/trial
- Blog post: https://dev.to/figmaforgehq/i-built-an-html-to-figma-handoff-tool-and-it-might-save-your-sunday-266l

## About this repository

This is the public home for Figma Forge news, demos, roadmap and feedback. The product is closed source, so this repository contains no application code. Please use Issues for bug reports and feature requests.

![Figma Forge screenshot](https://figmaforge.kesug.com/assets/app-top.png)

![Figma Forge board](https://figmaforge.kesug.com/assets/app-board.png)
