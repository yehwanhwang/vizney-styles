---
name: Starbucks style
spec: dashboard.md/0.1
extends: DESIGN.md
number: 12
tagline: Coffeehouse, Stars, Warm
tagline_ko: 커피하우스, 별, 따뜻함
source: https://www.starbucks.com/rewards, https://www.starbucks.com/menu, https://www.starbucks.co.kr/
sample: https://git.vizney.com/gallery/starbucks/
author: Vizney (https://www.vizney.com)
license: reference only — not an official design; trademarks belong to their owners
colors:
  canvas: "#fffcf7"
  panel: "#f3e9d9"
  panel-2: "#f7f0e4"
  heading: "#2c3d28"
  ink: "#252626"
  body: "#474542"
  text-2: "#615e5a"
  muted: "#615e5a"
  eyebrow: "#7a5231"
  line: "#dbd6ce"
  line-2: "#b0aca5"
  hair: "#e2d6c1"
  ui-green: "#00754a"
  status-green: "#006242"
  status-gold: "#cba258"
  status-black: "#171717"
data:
  categorical: ["#00875a", "#b98426", "#c82014"]
  other: "#bfb199"
  comparison: "#a39c90"
  categorical_text: ["#006241", "#8f6e32", "#b3170d"]
  sequential: ["#63b394", "#3d9d7b", "#178663", "#006e4a", "#005236"]
  diverging: ["#6f4c0c", "#a87718", "#cfa551", "#e0d5c0", "#63b394", "#178663", "#005236"]
  good: "#006241"
  bad: "#c82014"
typography:
  sans: { en: "Hanken Grotesk", ko: "NanumBarunGothic" }
  mono: "SFMono-Regular"
radius: {status-card: "32px", panel: "24px", tooltip: "12px", pill: "50px", bar: "3px"}
spacing: {page: "32px", page-mid: "24px", page-phone: "16px", gap: "24px", section: "64px", panel: "22px 28px"}
layout: {maxWidth: "1400px", columns: 12}
files: {tokens: tokens.json, css: tokens.css, tableau: starbucks.tps, powerbi: powerbi-theme.json, prompts: prompt.md, sample_data: steps.csv}
---

# Starbucks style — DASHBOARD.md

**Coffeehouse, Stars, Warm** · 커피하우스, 별, 따뜻함

A dashboard design spec read from the way Starbucks shows its rewards program to members: the three status cards in green, gold and black, the reward steps from a small add-on to coffee beans, numbers written with a star after them (`200★`), days when Stars count double, and the cream pages with large rounded panels and pill buttons. It turns those into a rewards monthly report on a cream page: status cards as the KPI row, the reward steps as a ladder of bars against plan, and one green for the thing each title names. It carries the values, rules and checks an AI coding agent needs to rebuild it.

```
npx @vizney/styles@latest add starbucks
# or, without Node:
curl -fsSL https://raw.githubusercontent.com/yehwanhwang/vizney-styles/main/install.sh | sh -s -- starbucks
```

That puts `DASHBOARD.md` in the project root and the `dashboard-style` agent skill (build, restyle, review) in `.claude/skills/dashboard-style/`, together with `tokens.css`, `tokens.json`, `starbucks.tps`, `powerbi-theme.json` and `prompt.md`. Coding agents that read skills pick it up whenever a task touches a dashboard or a chart; any other agent can be told to follow `DASHBOARD.md`.

- Live sample: https://git.vizney.com/gallery/starbucks/?lang=en (Korean `?lang=ko`; one region `&region=west`, `midwest`, `south` or `northeast`)
- Raw file for your project: https://raw.githubusercontent.com/yehwanhwang/vizney-styles/main/starbucks/DASHBOARD.md
- Package: [starbucks-dashboard-style.zip](starbucks-dashboard-style.zip) (unzip in your project root) · the skill: [skill/SKILL.md](skill/SKILL.md)
- Files in this folder: [tokens.json](tokens.json) (the source of every value here), [tokens.css](tokens.css), [starbucks.tps](starbucks.tps) (Tableau), [powerbi-theme.json](powerbi-theme.json), [prompt.md](prompt.md), [steps.csv](steps.csv) (the data behind the sample's Figure 1)
- Blog post: [English](https://www.vizney.com/style-starbucks/) · [한국어](https://kr.vizney.com/style-starbucks/)
- Catalog: VIZNEY STYLES · 12 · https://www.vizney.com/gallery/ (Vizney Styles is a line of [Vizney](https://www.vizney.com))

Not an official Starbucks design, and not affiliated with or endorsed by Starbucks. A reference style read from the design visible on its public website (starbucks.com) and other public touchpoints such as stores. It includes no logos, typefaces, photos or data. Trademarks belong to their owners. The sample's company, Vizney Roasters, its rewards program and all its numbers are fictional.


## Visual Theme & Atmosphere

A warm coffeehouse report that talks to the people who run a loyalty program. The page is cream `#fffcf7`; every figure and table sits on one large rounded panel `#f3e9d9` (24px corners, no border, no shadow). Titles and big numbers are a dark coffee-leaf green `#2c3d28`, small uppercase labels a kraft brown `#7a5231`, and every control is a pill.

Colour is rationed:

- **Data green `#00875a`** marks the one thing a title names: one bar, two days, one line. Everything else is beige `#bfb199` or grey-beige `#a39c90`.
- **The status colours** (green `#006242`, gold `#cba258`, black `#171717`) are the frames of the three status cards, and in one figure (the status radar) they name the three statuses. They never stand for anything else.
- **Red `#c82014`** (text `#b3170d`) only for values below plan, with ▼.

Three devices carry the report:

- **Status cards (the KPI row).** Three large rounded cards in the status colours, each with the status name, the yearly line (`600★ or more a year`), an earn-rate pill (`1.25★ per $1`), members as one big number against plan, and a track to the status line: dim for further away, bright for within 100★, a tick for the line, mid for already past it.
- **Star ladder (Figure 1).** One row per reward step, `30★` to `350★`, with the reward under its star cost; a bar from zero for the Stars redeemed and an ink tick for plan. Only the step the title names is green.
- **Star notation and the status radar.** Every Star value is a number followed by ★, drawn as an SVG star so it looks the same in every font. Days when Stars count double are the named dots in Figure 2. Figure 3 compares the average Green, Gold and Black member as a radar, each axis running to the Black average so Black is the outer ring.

Measured in a browser on December 6, 2026 on starbucks.com (the rewards page, the menu, a product page) and starbucks.co.kr: rewards page surfaces `#fffcf7`, `#f3e9d9`, `#f1ece4`, headings `#2c3d28`, eyebrow `#7a5231`, outlines `#dbd6ce` and `#b0aca5`; brand tokens Starbucks Green `#006241`, Accent Green `#00754a`, House Green `#1e3932`, Gold `#cba258`, Red `#c82014`; body 16/24 at −0.16px; pill buttons with 50px corners; status cards `#006242`, `#cba258`, `#171717` with 32px corners; reward steps as tabs with a 4px green indicator. The logo, the siren, the wordmark, the brand's own typefaces (SoDo Sans, Lander, Pike), photos, cup art, product names and the real program values are not used.


## Color Palette & Roles

| Token | Hex | Role |
|---|---|---|
| canvas | `#fffcf7` | The page |
| panel | `#f3e9d9` | Every figure and table card, 24px corners, no border or shadow |
| panel-2 | `#f7f0e4` | Cream text on the green and black status cards; the code pane |
| heading | `#2c3d28` | Headline, titles, big numbers |
| ink | `#252626` | Table cells, plan ticks, pill outlines, the Black ring |
| body | `#474542` | Body text |
| text-2 | `#615e5a` | Subtitles, axis text, notes (5.4:1 on the panel) |
| eyebrow | `#7a5231` | Uppercase labels: company, `FIGURE 1`, section numbers (5.7:1) |
| line / line-2 | `#dbd6ce` / `#b0aca5` | Table rules and the header rule / axis and table head rules |
| hair | `#e2d6c1` | Grid lines inside figures |
| ui-green | `#00754a` | Primary button, Send pill, the selected tab's 4px indicator |
| status-green / -gold / -black | `#006242` / `#cba258` / `#171717` | The three status cards |


## Data Colors

| Use | Values |
|---|---|
| The one thing the title names | `#00875a`, text `#006241` |
| Context | bars `#bfb199`, dots and the other line `#a39c90` |
| Plan | a 2.5px ink `#252626` tick, never a second colour |
| Statuses (Figure 3 only) | Green `#00875a`, Gold `#b98426`, Black `#252626` outline |
| Below plan | `#c82014`, text `#b3170d`, with ▼ |
| Sequential (for your own heatmaps) | `#63b394` `#3d9d7b` `#178663` `#006e4a` `#005236` |
| Diverging | `#6f4c0c` `#a87718` `#cfa551` `#e0d5c0` `#63b394` `#178663` `#005236` (behind plan → ahead) |

Rules:

- One green per figure: the bar, day or line the title names. A card that is mostly green highlights nothing.
- Statuses keep their colours only where all three are compared. Elsewhere a status is named in words.
- Red never names a series; good changes are green text with ▲.
- Checked with the dataviz `validate_palette.js` (OKLab) on `#f3e9d9`: `#00875a`, `#b98426`, `#c82014` pass all pairs with two warnings (green and gold are ΔE 7.7 for colour-blind readers, gold is 2.73:1 on the panel), so Figure 3 keys every status, nests Green inside Gold and names each in its tooltip. The green sequence and both diverging arms pass `--ordinal`. The beige context colours have no chroma on purpose; names and values carry them.


## Typography Rules

- **One sans per language.** English **Hanken Grotesk** (SIL OFL, Google Fonts) 400–700 in place of the brand's own sans; Korean **NanumBarunGothic** (SIL OFL, jsDelivr), the face starbucks.co.kr uses. Titles and numbers 700, labels 600.
- No serif, no display face, no monospaced numbers outside code; tabular figures everywhere.
- ★ is an SVG star at 0.78em after the number, never a font glyph, so it matches across fonts.
- Korean uses `word-break: keep-all` and keeps a number with its unit (`692만 명`, `4.12억★`).

| Role | Size and weight |
|---|---|
| Headline | 38px/1.16/700, −0.015em (Korean 36px/1.26) |
| Three numbers | label 14px/600 → value 36px/700 with the unit 20px → change 14px/600 |
| Status card | name 24px/700, yearly line 14px/600, members 62px/700 with the unit 32px, track 14px tall |
| Section | number 15px/700 kraft, letter-spaced .1em + title 28px/700 |
| Figure | `FIGURE 1` 13px/700 uppercase .1em kraft → title 21px/1.25/700 → subtitle 14px `#615e5a` → keys 13px/600 |
| Header | company 13px/700 uppercase kraft, report 19px/700, period 14px/600 |
| Axis and labels | 12–13.5px |


## Numbers, Dates & Units

| Measure | English | Korean |
|---|---|---|
| Members | `6.92M`, `372K`, `8.6K` | `692만`, `37.2만`, `8,600` |
| Members with unit | `6.92M members` | `692만 명` |
| Stars | `412M★`, `4.1M★`, `850K★` | `4.12억★`, `9,700만★`, `85만★` |
| Star steps and lines | `30★`, `600★ or more a year` | `30★`, `1년 600★ 이상` |
| Earn rate | `1.25★ per $1` | `1달러당 1.25★` |
| Money | `$7.40`, `$53` | `7.40달러`, `53달러` |
| Share | `36%`, `78% already kept` | `36%`, `78% 이미 유지` |
| Change | `▲ 3.2% vs plan`, `▼ 18.0%` | `계획 대비 ▲ 3.2%` |
| Ratio | `3.8×`, `×3.4` | `3.8배`, `×3.4` |
| Period | `November 2026`, `Nov 24` | `2026년 11월`, `11월 24일` |

Minus is the true minus sign `−`. Changes carry ▲ or ▼ and say what they are against; the colour follows whether the change is good for that measure. Missing values are an en dash `–`.


## Layout Principles

- Width up to 1400px, 32px page padding (24 below 1360px, 16 below 640px), 24px gaps, 64px between sections. At most seven views per section.
- **Header (64px).** Company as a kraft eyebrow, the report name, the period; on the right the region pills (the chosen one filled black) and EN/KO. A 1px `#dbd6ce` rule under it.
- **First screen.** The headline (the result) with three numbers on its right (active members, Stars earned, Stars redeemed, each against plan); the three status cards; Figure 1 star ladder | Figure 2 dots by weekday, Figure 2 exactly as wide as one status card so their edges line up.
- **01 Status before Dec 31 (5 | 7).** Figure 3 status radar | Table 1 the groups to send a 50★ offer.
- **02 Stars and sign-ups (5 | 7).** Table 2 new members by state | Figure 4 Stars earned and redeemed by month.
- **03 How it's built** (the workbench), then the footer.
- Every card: figure number → finding title → subtitle → keys → view → note. Side-by-side cards end on one line; the view takes the extra height.


## Component Stylings

**Status card.** 32px corners, 22px 32px padding, the status colour as the whole card; cream `#f7f0e4` text on green and black, coffee-leaf `#2c3d28` on gold. Name and earn-rate pill (1px outline, 50px corners) on the first row; the yearly line; members in 62px with the change against plan on the right; a track of three parts with 2px gaps and a 3px tick at the line; a caption row with who is within 100★ and the share already past the line. The cards share a subgrid so their rows line up.

**Star ladder (Figure 1).** Rows of equal height with a hair rule between them. Left column: the star cost in 17px/700 with ★, the reward in 13.5px `#615e5a` beside it (above the bar below 480px). Bars from zero, at most 26px tall with 3px corners, `#bfb199`; the named bar `#00875a` with its value in `#006241` 16px/700 and `▲ 41% vs plan`. A 2.5px ink tick for plan extends 5px past each bar. Values sit after the longer of bar and tick.

**Dots by weekday (Figure 2).** One row per weekday, one `#a39c90` dot per day (5.5px, a 1px panel ring, nudged apart), the normal day as a dotted `#615e5a` line with its value. The named days are 9px `#00875a` dots joined by a 3px green line to their weekday's normal, labelled with date and value.

**Status radar (Figure 3).** Six axes from the top, clockwise: spend a month, visits a month, average ticket, mobile orders, food with a drink, active a year on. Each runs from zero to the Black average, so Black is an ink outline at the edge; two hair rings at a third and two thirds. Gold filled at 28% with a 2.5px outline, Green filled at 30% with a 2px outline, 3.5px vertex dots. Each axis carries its name (13px/600) and one number, Gold over Green (`×3.8`, 17px/700). The key names Black as the outer ring.

**Lines (Figure 4).** The named series `#00875a` 3.5px, the other `#a39c90` 3px, round joins; grid lines `#e2d6c1` with Star values; end labels with name and value; a bracket between the two ends with the gap in 22px/700.

**Tables.** No vertical rules, no zebra, no filled cells. Rows 45–56px with 1px `#dbd6ce` rules, a 1px `#b0aca5` rule under the head; head 12.5px/700 uppercase. Decisions as pills: Send filled `#00754a`, Hold outlined. Sparklines 84 × 26px in coffee-leaf, red when behind plan by more than 10%. Six rows, then a `Show all` pill.

**Tooltip.** White, 12px corners, a soft shadow; head 14px/700, then rows of a colour key, value (700) and label.

**Buttons.** Pills: 33px for filters (1px ink outline; chosen filled black), 42px for actions; the primary `#00754a` with white text. Press scales to .95. Focus is a 2px coffee-leaf ring inside a 5px `#d4e9e2` ring.


## Charts

| Question | View |
|---|---|
| Who is near a status line before it closes? | Headline + status cards with a track to the line |
| Are members, Stars earned and redeemed on plan? | Three numbers against plan |
| Which rewards run over or under plan? | Star ladder: bars by step with plan ticks |
| Did a promotion day work? | Dots by weekday, the promotion days named |
| What is a member worth at each status? | Status radar, each axis to the top status |
| Who gets an offer? | Table of groups with cost per result and Send/Hold |
| Are Stars piling up? | Two lines, earned and redeemed, the gap labelled |
| Which areas lag on sign-ups? | Table, furthest behind plan first, with sparklines |

- A title states the finding (`Brewed coffee and tea rewards ran 41% over plan`), never the chart type.
- Pick the view from the data: separate items are bars, not a staircase or waterfall; one series over time is a line, not a filled area; a profile of several measures across two or three groups is a radar. If a plain bar or table reads better, use it.
- Bars start at zero. Never a dual axis, pie, donut, gauge, 3D or a stacked area of unrelated parts.


## Depth & Elevation

Flat panels on cream, no borders and no shadows. The status cards are the only full-colour surfaces. The tooltip is the only element with a shadow.


## Interaction & Motion

- One filter: the region pills, kept in the URL (`?region=west|midwest|south|northeast`), with `?lang=en|ko`. Every card follows it; arrow keys move between pills.
- Every view has a tooltip on hover and focus, arrow-key and Home/End control with Esc to leave, a polite live region that reads the item, and a visually hidden data table.
- Motion, eased `cubic-bezier(.25,.46,.45,.94)`, under 1s, never repeating: bars grow from zero (0.5s, 60ms apart); dots pop (0.4s); lines draw left to right (0.9s); the radar grows from its centre (0.6s).
- `prefers-reduced-motion` shows the final state at once.


## Accessibility

- Text ≥ 4.5:1 on the panel: heading 9.7:1, text-2 5.4:1, eyebrow 5.7:1, green text `#006241` 6.2:1, red text `#b3170d` 5.7:1.
- Good and bad are never colour alone: ▲ ▼ and the words (`vs plan`, `Hold`).
- Statuses are always named next to their colour; green and gold never meet without a key.
- Each view's container is focusable with a label that states the finding; the hidden table carries the same values.


## Responsive Behavior

| Width | Layout |
|---|---|
| ≥ 1360px | As above |
| 1024–1359px | Smaller status numbers; sections 1 \| 1 |
| 900–1023px | One column per section; status cards stay three across |
| 640–899px | Status cards stack |
| < 640px | Star ladder labels move above the bars; tables drop columns; the three numbers wrap |

Nothing overflows or overlaps at 390px.


## Tool Mapping

**Tableau.** Paste the palettes from `starbucks.tps` into `Preferences.tps`. Dashboard `#fffcf7`, each sheet in a container `#f3e9d9` with 24px corners. Status cards: three BANs in coloured containers. Star ladder: a horizontal bar of Stars redeemed by step with a reference line per cell for plan (ink, 2.5px). Radar: a polygon chart over six measures scaled to the top status. Fonts: Tableau Book unless Hanken Grotesk is installed on every viewing machine and the server.

**Power BI.** Import `powerbi-theme.json` (panel visuals with 24px corners, no border, Hanken Grotesk with Segoe UI fallback). Star ladder: a bar chart with a target line. Radar: a radar custom visual or a Deneb (Vega-Lite) visual. Misses: conditional font colour `#b3170d` with ▼; never a coloured cell background.

**Web.** `tokens.css` gives every value as CSS variables. Draw with SVG; keep numbers as text.


## Do's and Don'ts

**Do**

- Keep the page cream with large rounded panels, pills for every control.
- Give each title one green thing; leave the rest beige.
- Write every Star value with ★ after the number.
- Use the status colours as card frames and, where all three are compared, as names.
- Choose the view from the data, then check it against a plain bar or table.

**Don't**

- Don't paint panel backgrounds, cells or zones with data colours.
- Don't use the siren logo, the wordmark, cup art, photos, the brand's typefaces, real product names or the real program values.
- Don't stack separate items into a staircase or fill an area under one series.
- Don't use red for anything but a miss, or gold as a highlight outside the statuses.
- No dual axes, pies, donuts, gauges, gradients or shadows on cards.


## Agent Prompt Guide

Start from the prompts in `prompt.md`. Before you finish, check:

1. The page is cream `#fffcf7` with figures on `#f3e9d9` panels (24px corners, no border or shadow); every control is a pill.
2. The KPI row is the three status cards with a track to each status line.
3. Each title names one thing and only that is green `#00875a`; context is beige; red only for misses with ▼.
4. Every Star value is a number followed by an SVG ★.
5. Each view fits its data (bars for separate items, lines over time, a radar only for profiles across groups); titles state findings.
6. Numbers follow "Numbers, Dates & Units" in both languages.
7. Text contrast ≥ 4.5:1; good and bad never rely on colour alone.
8. Every view has a tooltip, keyboard control and a hidden data table; nothing overlaps at 390px.
9. No logo, wordmark, cup art, photo, brand typeface, real product name or real number.
