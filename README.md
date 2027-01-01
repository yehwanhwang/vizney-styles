# Vizney Styles

**This line ended in January 2027.** No new styles are added and the site is closed; old styles.vizney.com links forward to the gallery. The screens live on in the [Vizney gallery](https://www.vizney.com/gallery/) ([한국어](https://kr.vizney.com/gallery/)); this repository keeps the specs and the install command working.

Each folder is a dashboard design spec that AI coding agents can follow: a look read from a public website and worked out for dashboards, with validated data colors and an agent skill.


## Styles

| No. | Style | Feel | Screen | Spec | Post |
|---|---|---|---|---|---|
| 1 | Anthropic style | Ivory, Editorial, Quiet | [Open](https://git.vizney.com/gallery/anthropic/) | [DASHBOARD.md](anthropic/DASHBOARD.md) | [KO](https://kr.vizney.com/style-anthropic/) · [EN](https://www.vizney.com/style-anthropic/) |
| 2 | Notion style | Monochrome, Blocks, Tidy | [Open](https://git.vizney.com/gallery/notion/) | [DASHBOARD.md](notion/DASHBOARD.md) | [KO](https://kr.vizney.com/style-notion/) · [EN](https://www.vizney.com/style-notion/) |
| 3 | Netflix style | Dark, Cinematic, Bold | [Open](https://git.vizney.com/gallery/netflix/) | [DASHBOARD.md](netflix/DASHBOARD.md) | [KO](https://kr.vizney.com/style-netflix/) · [EN](https://www.vizney.com/style-netflix/) |
| 4 | Costco style | Warehouse, Receipt, No-Frills | [Open](https://git.vizney.com/gallery/costco/) | [DASHBOARD.md](costco/DASHBOARD.md) | [KO](https://kr.vizney.com/style-costco/) · [EN](https://www.vizney.com/style-costco/) |
| 5 | Singapore Airlines style | Premium, Boarding Pass, Courteous | [Open](https://git.vizney.com/gallery/singapore-airlines/) | [DASHBOARD.md](singapore-airlines/DASHBOARD.md) | [KO](https://kr.vizney.com/style-singapore-airlines/) · [EN](https://www.vizney.com/style-singapore-airlines/) |
| 6 | Shell style | Energy, Forecourt, Confident | [Open](https://git.vizney.com/gallery/shell/) | [DASHBOARD.md](shell/DASHBOARD.md) | [KO](https://kr.vizney.com/style-shell/) · [EN](https://www.vizney.com/style-shell/) |
| 7 | F1 style | Racing, Telemetry, Precise | [Open](https://git.vizney.com/gallery/f1/) | [DASHBOARD.md](f1/DASHBOARD.md) | [KO](https://kr.vizney.com/style-f1/) · [EN](https://www.vizney.com/style-f1/) |
| 8 | LEGO® style | Colorful, Stacked, Playful | [Open](https://git.vizney.com/gallery/lego/) | [DASHBOARD.md](lego/DASHBOARD.md) | [KO](https://kr.vizney.com/style-lego/) · [EN](https://www.vizney.com/style-lego/) |
| 9 | NASA style | Space, Countdown, Calm | [Open](https://git.vizney.com/gallery/nasa/) | [DASHBOARD.md](nasa/DASHBOARD.md) | [KO](https://kr.vizney.com/style-nasa/) · [EN](https://www.vizney.com/style-nasa/) |
| 10 | Dyson style | Technical, Exploded View, Clean | [Open](https://git.vizney.com/gallery/dyson/) | [DASHBOARD.md](dyson/DASHBOARD.md) | [KO](https://kr.vizney.com/style-dyson/) · [EN](https://www.vizney.com/style-dyson/) |
| 11 | Seoul style | Civic, Flow, Bright | [Open](https://git.vizney.com/gallery/seoul/) | [DASHBOARD.md](seoul/DASHBOARD.md) | [KO](https://kr.vizney.com/style-seoul/) · [EN](https://www.vizney.com/style-seoul/) |
| 12 | Starbucks style | Coffeehouse, Stars, Warm | [Open](https://git.vizney.com/gallery/starbucks/) | [DASHBOARD.md](starbucks/DASHBOARD.md) | [KO](https://kr.vizney.com/style-starbucks/) · [EN](https://www.vizney.com/style-starbucks/) |

Later screens (Nintendo, IKEA, McDonald's, Toyota, New York and highway signs) were made for the gallery only and have no spec here. The source of every screen is in the [vizney repository](https://github.com/yehwanhwang/vizney/tree/main/gallery).

Styles are independent readings of publicly visible design. They are not official designs, and they are not affiliated with or endorsed by the companies. A style never carries the company's logo, wordmark, typefaces, images or data, and every sample company and number is fictional. If a company asks for its style to be taken down, it comes down. Trademarks belong to their owners.


## Using a style

Run one of these in your project folder:

```bash
npx @vizney/styles@latest add anthropic      # Node 18+; "list" shows the styles
curl -fsSL https://raw.githubusercontent.com/yehwanhwang/vizney-styles/main/install.sh | sh -s -- anthropic   # macOS, Linux
```

It writes `DASHBOARD.md` to the project root and the `dashboard-style` skill to `.claude/skills/dashboard-style/`, and touches nothing else (`FORCE=1`, or `--force` with npx, replaces an earlier install). Without a terminal, unzip `<style>/<style>-dashboard-style.zip` in the project root. Agents that read skills load `dashboard-style` by themselves; for others, start the prompt with `Read DASHBOARD.md and follow it exactly.`


## What is in a style folder

| File | What it is |
|---|---|
| `DASHBOARD.md` | The spec: YAML front matter with the tokens, then the rules |
| `tokens.json` | The source of every token; `python3 tools/package.py <style>` builds the files below from it |
| `tokens.css` | CSS custom properties for web dashboards |
| `<style>.tps`, `powerbi-theme.json` | Color palettes for Tableau and a report theme for Power BI |
| `prompt.md` | Prompts for new builds, restyles and reviews |
| `skill/SKILL.md` | The agent skill, generated from `tools/skill.md` |
| `<style>-dashboard-style.zip` | The files above, laid out to unzip in a project root |

`npx` and `install.sh` read these files from the `main` branch: do not rename or move them.
