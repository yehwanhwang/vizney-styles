---
name: Seoul style
spec: dashboard.md/0.1
extends: DESIGN.md
number: 11
tagline: Civic, Flow, Bright
tagline_ko: 시정, 흐름, 산뜻함
source: https://www.seoul.go.kr/seoul/brand.do, https://www.seoul.go.kr/seoul/color.do, https://www.seoul.go.kr/, https://english.seoul.go.kr/
sample: https://git.vizney.com/gallery/seoul/
author: Vizney (https://www.vizney.com)
license: reference only — not an official design; trademarks belong to their owners
colors:
  canvas: "#ffffff"
  ink: "#30333a"
  body: "#464a52"
  muted: "#6e727b"
  text-2: "#6e727b"
  line: "#cfd1d6"
  hair: "#e4e5e9"
  soft: "#f4f5f7"
  panel: "#f7f8fa"
  yellow: "#fabf13"
  focus: "#30333a"
  pink: "#e00f68"
  pink-text: "#d10c60"
  pink-light: "#fbd0e1"
  row-hover: "#fff7da"
data:
  categorical: ["#0f7bea", "#00c97a", "#ee9500"]
  other: "#e3e5e9"
  comparison: "#8a8e97"
  categorical_text: ["#0b6bd0", "#007d44", "#9a5a00"]
  sequential: ["#87b7f1", "#5a9deb", "#2f80e0", "#1266c4", "#0b4c98"]
  diverging: ["#b20a52", "#dc4a86", "#ee8fb5", "#e4e5e9", "#86b6f0", "#3f8ae4", "#0b56ac"]
  good: "#30333a"
  bad: "#e00f68"
typography:
  sans: { en: "Wanted Sans Variable", ko: "Wanted Sans Variable" }
  display: { en: "Anton", ko: "Anton" }
  mono: "SFMono-Regular"
radius: {bar: "0", tab: "2px", button: "2px", tooltip: "3px", window: "3px", dot: "50%"}
spacing: {page: "32px", page-mid: "24px", page-phone: "16px", gap: "28px", section: "76px", figure: "12px", table-row: "52px"}
layout: {maxWidth: "1400px", columns: 12}
files: {tokens: tokens.json, css: tokens.css, tableau: seoul.tps, powerbi: powerbi-theme.json, prompts: prompt.md, sample_data: flow.csv}
---

# Seoul style — DASHBOARD.md

**Civic, Flow, Bright** · 시정, 흐름, 산뜻함

A dashboard design spec read from the way the city of Seoul presents itself in public: the city brand's tall, heavy, tightly set letters on white with one letter in a bright colour, its four bright colours and the yearly Seoul colour, and the city's own policy reports (target against result, by area, by age, budget spent). It turns those into a monthly policy report on a white page: ink numerals, one pink for what needs attention, each policy in its own colour, and a full-width flow of applicants from area to policy to where they are now. It carries the values, rules and checks an AI coding agent needs to rebuild it.

```
npx @vizney/styles@latest add seoul
# or, without Node:
curl -fsSL https://raw.githubusercontent.com/yehwanhwang/vizney-styles/main/install.sh | sh -s -- seoul
```

That puts `DASHBOARD.md` in the project root and the `dashboard-style` agent skill (build, restyle, review) in `.claude/skills/dashboard-style/`, together with `tokens.css`, `tokens.json`, `seoul.tps`, `powerbi-theme.json` and `prompt.md`. Coding agents that read skills pick it up whenever a task touches a dashboard or a chart; any other agent can be told to follow `DASHBOARD.md`.

- Live sample: https://git.vizney.com/gallery/seoul/?lang=en (Korean `?lang=ko`; one policy `&policy=transit`, `&policy=walk` or `&policy=care`)
- Raw file for your project: https://raw.githubusercontent.com/yehwanhwang/vizney-styles/main/seoul/DASHBOARD.md
- Package: [seoul-dashboard-style.zip](seoul-dashboard-style.zip) (unzip in your project root) · the skill: [skill/SKILL.md](skill/SKILL.md)
- Files in this folder: [tokens.json](tokens.json) (the source of every value here), [tokens.css](tokens.css), [seoul.tps](seoul.tps) (Tableau), [powerbi-theme.json](powerbi-theme.json), [prompt.md](prompt.md), [flow.csv](flow.csv) (the data behind the sample's Figure 1)
- Blog post: [English](https://www.vizney.com/style-seoul/) · [한국어](https://kr.vizney.com/style-seoul/)
- Catalog: VIZNEY STYLES · 11 · https://www.vizney.com/gallery/ (Vizney Styles is a line of [Vizney](https://www.vizney.com))

Not an official design of the Seoul Metropolitan Government, and not affiliated with or endorsed by it. A reference style read from what can be seen on its public website (seoul.go.kr) and public materials such as brochures; it includes no logos, typefaces, photos or data. Trademarks belong to their owners. The sample's city, Vizney City, its policies, areas and all its numbers are fictional.


## Visual Theme & Atmosphere

A city report that talks to its citizens in plain, confident words. The page is white `#ffffff` with no cards and no painted backgrounds; everything is set in one heavy grotesque in a soft ink `#30333a`, never pure black. Big numbers stand in a tall condensed face, like the city brand's letters on a banner. Structure comes from rules, not boxes: a 2px ink rule under the header and above each section, a 1px ink rule above each figure.

Colour is bright but rationed, and each colour has one job:

- Each policy has its own colour, used mostly in its light step: Transit Pass blue `#0f7bea`, Walk Rewards green `#00c97a`, Child Care yellow `#ee9500` (from the 2026 Seoul colour, Morning Yellow). Solid for what is done or named, light for the rest.
- Pink `#e00f68`, the brand's main colour, only marks what needs attention: the headline's key phrase, a stopped flow under 85%, the shortfall, a value below plan, ▼. Pink never names a policy.
- Yellow `#fabf13` is UI only: the primary button and the outer focus ring.

Three devices carry the report, and each holds data:

- **Tall numeral monument (the first screen).** People using the policies as one 124px condensed number (`128만 명` · `1.28M`), with a target bar under it split by policy, each part as wide as that policy's target: the solid step is what is used, the light step what is still to go, and the share, name and `used / target` under each part.
- **One pink among ink.** Like one coloured letter in a black word: every figure is ink, grey and light policy steps, and the one thing the title names is pink.
- **The flow (Figure 1).** A full-width Sankey in three columns: applicants by area (ink nodes) → policy (solid policy nodes) → where they are now (used again, used once, not started, not enrolled). Bands in each policy's light step gather at the policy and split again; bands to the two statuses before first use turn grey, and pink where that policy keeps under 85% of the step before.

Measured in a browser on November 24, 2026 on seoul.go.kr (main page, the city brand page, the Seoul colour page) and english.seoul.go.kr: brand colours pink `#ff0a73`, yellow `#fabf13`, blue `#0082ff`, green `#00d778`; 2026 Seoul colour Morning Yellow `#fe9c00` (sRGB 254/156/0); the main page sets Pretendard at 16px with text `#222222`, second text `#616b7e`, lines `#dedede`, section titles 40px/700. The data colours sit one step off the brand values so they pass the checks below. The logo, the pictograms (heart, exclamation mark, smile) and any recombination of them, the mascots, the slogan, photos and the city's own typefaces are not used.


## Color Palette & Roles

| Token | Hex | Role |
|---|---|---|
| canvas | `#ffffff` | The page and every figure; no cards, no painted backgrounds |
| ink | `#30333a` | Headline, numerals, titles, the 2px rules, the 1px rule above each figure, the selected tab's 3px underline, the 100% target line, area nodes and good changes ▲ |
| body | `#464a52` | Body text and table cells |
| muted | `#6e727b` | Labels, subtitles, axis text, notes (4.8:1) |
| line | `#cfd1d6` | Tab and window borders |
| hair | `#e4e5e9` | Grid lines and table rules |
| soft | `#f4f5f7` | Hover on tabs |
| panel | `#f7f8fa` | The package and code panes of the workbench only |
| pink | `#e00f68` | Attention only (text `#d10c60`, light `#fbd0e1`) |
| yellow | `#fabf13` | UI only: primary button, outer focus ring |
| row-hover | `#fff7da` | Table row hover |


## Data Colors

| Use | Values |
|---|---|
| Policies (categorical) | Transit Pass `#0f7bea` (text `#0b6bd0`, light `#b7d7f9`), Walk Rewards `#00c97a` (text `#007d44`, light `#b3efd7`), Child Care `#ee9500` (text `#9a5a00`, light `#fadfb3`); other `#e3e5e9` |
| Attention | pink `#e00f68`, text `#d10c60`, light `#fbd0e1` |
| Stopped before first use (Figure 1) | grey band `#d9dbe0` at 75%, node `#8a8e97` |
| Area bar, comparison | `#e3e5e9` for a whole area, `#b3b6bd` for the users bar in a table, `#8a8e97` for the comparison series |
| Sequential (for your own heatmaps) | `#87b7f1` `#5a9deb` `#2f80e0` `#1266c4` `#0b4c98` |
| Diverging | `#b20a52` `#dc4a86` `#ee8fb5` `#e4e5e9` `#86b6f0` `#3f8ae4` `#0b56ac` (behind plan → ahead) |
| Status text | good ink `#30333a` with ▲, bad `#d10c60` with ▼ |

Rules:

- A policy keeps its colour on every view; when one policy is filtered, the views keep that policy's colour and the others drop out.
- Solid step = done, named or the largest; light step = still to go or the rest. Never a third tint.
- Pink is not a series. Use it for at most one phrase per title and the values that miss a plan or a threshold. Good is ink ▲, never green, because green is a policy.
- Checked with the dataviz `validate_palette.js` (OKLab) on `#ffffff`: the three policies pass every check with `--pairs all` (worst colour-blind pair yellow↔green ΔE 9.9 deutan, normal vision 23.7); pink added as a fourth still passes. The brand values themselves fail (green `#00d778` sits above the lightness band). The light steps do not pass as a palette of their own and are never used alone: always beside the solid step and under a name. Sequential and both diverging arms pass `--ordinal`. Green and yellow are 2.2:1 and 2.4:1 on white, so their marks carry value labels or sit beside names, and every view has a table.


## Typography Rules

- **One heavy grotesque for every word.** **Wanted Sans Variable** (SIL OFL, jsDelivr) in both English and Korean, weights 500–800; it reads as the city brand's bold letters. Titles and labels are 800.
- **One tall condensed face for big numbers.** **Anton** (SIL OFL, Google Fonts), weight 400, only for the monument, KPI values, section numbers, the company name and the one or two values a figure names. Row labels, table shares and flow values stay in Wanted Sans 800 with tabular figures.
- The city's own typefaces (Seoul Hangang, Namsan, Alimche) are free to use but not to redistribute, so the sample and the package do not load them. Install them yourself if your organisation has them.
- Korean uses `word-break: keep-all`, a no-break space inside number + unit (`22만 명`) and inside a policy name in the headline.

| Role | Size and weight |
|---|---|
| Monument | 124px Anton, line-height .86 (112 / 104 / 88 at 1359 / 1199 / 639px); the unit `만 명` or `M` 26px/800 beside it |
| Headline | 44px/1.17/800, −0.035em (English 36px); 42 / 38 / 28 at 1359 / 1199 / 639px; two sentences, the second's key phrase pink |
| Kicker | 14px/800 `#6e727b`: what and when |
| KPI | label 13.5px/800 → value 46px Anton with the unit 15px/800 → change 13px/700 |
| Section | number 56px Anton + title 32px/800, −0.035em |
| Figure | number 12px/800 letter-spaced .06em (`FIGURE 1` · `그림 1`) → title 20px/1.32/800 → subtitle 13.5px/600 `#6e727b` → keys 13px/700 |
| Table | 14px rows 52px tall; head 12.5px/800 `#6e727b` over a 1px ink rule; the share column 16px/800 |
| Header | company 27px Anton letter-spaced .03em, report 16px/800 after a 1px `#cfd1d6` divider, period 14px/600 |


## Numbers, Dates & Units

| Measure | English | Korean |
|---|---|---|
| People (large) | `1.28M`, `1.56M` | `128만`, `155.5만` |
| People (thousands) | `141K`, `84K`, `10K` | `14.1만`, `8.4만`, `1만` |
| People with unit | `1.28M` | `128만 명` (unit after a no-break space) |
| Table people | `372K` | always one decimal: `37.2만`, `31.0만` |
| Share | `72%`, `63%` (no decimals) | `72%` |
| Change in points | `5 pts`, `1 pt` | `5%p` |
| Change in % | `▼ 12% below the 160K plan` | `▼ 계획 16만보다 12%` |
| Money | `₩35.2B` | `351.8억 원`, from 1,000억: `1,250억 원` |
| Period | `November 2026 · January to November` | `2026년 11월호 · 1~11월 누적` |
| As of | `as of 2 December` | `12월 2일 기준` |
| Age band | `10s` … `70+` | `10대` … `70대 이상` |

Minus is the true minus sign `−`. Changes carry ▲ or ▼ and say what they are against (plan, target, last month); the arrow and the colour follow whether the change is good for that measure, not its direction. Missing values are an em dash `—`.


## Layout Principles

- Width up to 1400px, 32px page padding (24 below 1360px, 16 below 640px), 28px gaps, 76px between sections, a 12-column grid. At most seven views per section.
- **Header (70px).** Company in Anton, the report name, the period; on the right the policy tabs (All · Transit Pass · Walk Rewards · Child Care, each with its colour dot; the selected tab 800 with a 3px ink underline) and EN/KO. A 2px ink rule under it.
- **First screen (7 | 5), kept low so Figure 1 starts inside 810px.** Left: the kicker, the result in two sentences, and under them the KPI row as a ruled table (new users this month against plan, used it again, satisfied, budget spent). Right: the monument with the target bar, its foot level with the KPI row's.
- **Figure 1, full width, 342px tall** (its nodes and labels end inside 1440×810).
- **01 Where and who (7 | 5).** Figure 2 share of target by area | Figure 3 users by age.
- **02 What December needs (5 | 7).** Figure 4 a waterfall from what is still to go | Table 1 by area.
- **03 How it's built** (the workbench), then the footer.
- Every card: figure number → finding title → subtitle → keys → view → note. No card exists only to show a colour or a typeface. Side-by-side cards end on one line.


## Component Stylings

**Monument.** Label `People using them` (14px/800) with `Target 1.5M` on the right in `#6e727b`; the number in 124px Anton and its unit; an 18px bar of three parts with 3px gaps, each part as wide as its policy's target, solid for used and light for still to go; under each part the share in 17px/800 in the policy's text colour (pink text when it is the furthest from target), the name 13px/800 and `used / target` 12.5px `#6e727b`.

**KPI row.** A 1px ink rule on top, four cells divided by 1px `#e4e5e9`, the first flush left. Label → value → change on a subgrid so the values line up. A bad change is pink text with ▼; a good one ink with ▲.

**Flow (Figure 1).** Three columns of nodes, 11px wide (9 below 1000px, 6 below 440px): areas in ink, policies in their solid colour, statuses ink for `Used again` and `#8a8e97` for the rest. Bands are cubic curves in the policy's light step with `mix-blend-mode: multiply` where they overlap. Bands to `Not started` and `Not enrolled` are grey `#d9dbe0` at 75%, and pink `#fbd0e1` with a `#e00f68` node segment where that policy keeps under 85% of the step before (first use ÷ enrolled, enrolled ÷ applied). Labels: column heads (13px/800) with the applicant total; area names left of their nodes with their applicants; policy names right of their nodes with their applicants; each status with its total and share, and the pink policy and value beside it (`Not started 164K · Walk 98K`). Below 720px policy names shorten (Transit, Walk, Care); below 440px values stay in the tooltip.

**Area rows (Figure 2).** One row per area, furthest from target first: name and share on the left (share in Anton, pink when below the month's plan), a `#e3e5e9` bar for the whole area, the three policies as 8px dots with a 2.5px white ring on the same 0–110% scale, the target as a solid 1.5px ink line labelled `Target`. Only the furthest dot gets its name and value, in pink text.

**Age bars (Figure 3).** Three small groups of columns on one scale, one per policy; only each policy's largest column is solid (with its value in Anton), the rest light. The share the title names sits above in the policy's text colour.

**Waterfall (Figure 4).** Still to go (`#8a8e97`) → December at last month's pace (`#d9dbe0`) → each action in its policy's solid colour, labelled with the policy's dot and name → the shortfall as a `#fbd0e1` box with a 2px `#e00f68` edge (or `Over` in ink). 1px `#b3b6bd` connectors. First and last values in Anton.

**Table 1.** No vertical rules, no zebra, no filled cells. Rows 52px, 1px `#e4e5e9` rules, a 1px ink rule under the head and above the total. Users as a number with a `#b3b6bd` bar that scales with the column; share of target 16px/800; values below plan in pink text; spending with its gap to plan in points. A one-line note under the table says what pink means.

**Tooltip.** White, 1px `#cfd1d6`, 3px corners, a soft shadow; head 14px/800, then rows of a colour key, value (800) and label; a miss in pink text.

**Buttons.** 2px corners, 42px tall; secondary 1px ink border on white; the one primary button yellow `#fabf13` with ink text. Focus is a 2px ink ring inside a 5px yellow ring.


## Charts

| Question | View |
|---|---|
| Will we reach the year-end target, and who is behind? | Headline + monument with the target bar by policy |
| Is this month on plan? | KPI row with the change against plan or target |
| Where do applicants come from and where do they stop? | Flow: area → policy → status |
| Which area is furthest from its target, and which policy there? | Area rows, furthest first, policies as dots |
| Who uses each policy? | Age columns, the largest solid |
| How does the rest of the target get closed? | Waterfall from what is still to go |
| The detail by area, with spending | Table with bars |

- A title states the finding ('84K are waiting for a Child Care place'), never the chart type.
- Bars start at zero; dots and bars share one scale per view. Never a dual axis, pie, donut, gauge or 3D.
- A flow is for data that gathers and splits. If every band runs straight from one step to the next, draw bars instead.
- Do not repeat a figure's numbers in the table beside it beyond what the table is for (the detail and spending).


## Depth & Elevation

Flat. No cards, no shadows, no gradients. Depth comes from the rules: 2px ink under the header and above sections, 1px ink above figures, hairlines in tables. The tooltip is the only element with a shadow.


## Interaction & Motion

- One filter: the policy tabs, kept in the URL (`?policy=transit|walk|care`), with `?lang=en|ko`. Every card follows it; arrow keys move between tabs.
- Every view has a tooltip on hover and focus, arrow-key and Home/End control with Esc to leave, a polite live region that reads the item, and a visually hidden data table. In the flow, focusing a node keeps its bands and fades the rest to 22%.
- Motion, eased `cubic-bezier(.2,.7,.2,1)`, under 1.2s, never repeating: bars grow from the axis (0.6s, 30–60ms apart); dots pop (0.45s); flow bands fade in column by column (0.4s, 0.22s apart).
- `prefers-reduced-motion` shows the final state at once.


## Accessibility

- Text ≥ 4.5:1: ink 12.7:1, body 8.9:1, muted 4.8:1, pink text 5.3:1, policy text steps `#0b6bd0` 5.2:1, `#007d44` 5.2:1, `#9a5a00` 5.5:1.
- Good and bad are never colour alone: ▲ ▼ and the words (`below the plan`, `short`).
- A policy is always named next to its colour; the light steps never stand alone.
- Each view's container is focusable with a label that states the finding; the hidden table carries the same values.


## Responsive Behavior

| Width | Layout |
|---|---|
| ≥ 1360px | First screen 7 \| 5, KPI row of four |
| 1200–1359px | Smaller monument and headline |
| 1024–1199px | KPI row 2 × 2 |
| 900–1023px | One column: headline, monument, KPIs; sections stack |
| 640–899px | Figure 1 policy names shorten |
| < 640px | Table 1 drops three columns; Figure 1 labels only statuses with values |

Nothing overflows or overlaps at 390px.


## Tool Mapping

**Tableau.** Paste the palettes from `seoul.tps` into `Preferences.tps`. Dashboard `#ffffff`, sheets on white with no borders, a 1px ink line above each sheet title. Monument: a BAN in Anton (if installed) with a stacked bar of used and still to go by policy under it. Flow: a Sankey from the extension gallery or a polygon-path sheet; areas → policy → status from `flow.csv`. Area rows: a bar of the whole area with a dual mark of policy circles on the same axis (same scale), a reference line at 100%. Fonts: Tableau Book unless Wanted Sans and Anton are installed on every viewing machine and the server.

**Power BI.** Import `powerbi-theme.json` (white visuals, no border, square corners, Wanted Sans with Segoe UI fallback). Flow: a Sankey custom visual or a Deneb (Vega-Lite) visual. Waterfall: the built-in waterfall with the shortfall as the total, coloured `#fbd0e1`. Misses: conditional font colour `#d10c60` with ▼; never a coloured cell background.

**Web.** `tokens.css` gives every value as CSS variables. Draw with SVG; keep numbers as text.


## Do's and Don'ts

**Do**

- Keep the page white with rules, not cards.
- Put the one big number in Anton and everything else in one heavy grotesque.
- Give each policy one colour, mostly in its light step; solid for what the title names.
- Save pink for what needs attention; good changes are ink ▲.
- Write the finding as the title, in plain words.

**Don't**

- Don't paint backgrounds, table cells or zones in any colour.
- Don't use pink as a series, and don't use green for 'good'.
- Don't use the city brand's logo, pictograms (heart, exclamation mark, smile) or any recombination of them, its mascots or slogan, photos or landmark outlines, or the city's own typefaces as web fonts.
- Don't use real policy names, places or figures.
- No dual axes, pies, donuts, gauges, gradients or shadows on cards.


## Agent Prompt Guide

Start from the prompts in `prompt.md`. Before you finish, check:

1. The page is white with a 2px ink rule under the header and above each section and a 1px ink rule above each figure; no cards or filled backgrounds.
2. One big number in Anton with a target bar by policy (solid used, light still to go); KPI values in Anton, all other text in Wanted Sans.
3. Each policy has one colour on every view; pink appears only for what needs attention and never names a policy; good is ink ▲.
4. Titles state findings; every view has a figure number, title, subtitle and keys.
5. The flow (if any) gathers and splits; stopped bands are grey, pink only past the threshold, with the policy and value named.
6. Numbers follow "Numbers, Dates & Units" in both languages.
7. Text contrast ≥ 4.5:1; good and bad never rely on colour alone.
8. Every view has a tooltip, keyboard control and a hidden data table; nothing overlaps at 390px.
9. No city logo, pictogram, mascot, slogan, photo, landmark, own typeface, or real name or number.
