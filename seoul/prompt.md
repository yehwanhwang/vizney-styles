# Prompt pack — Seoul style

Install the style in your project first:

```
npx @vizney/styles@latest add seoul
```

or run `curl -fsSL https://raw.githubusercontent.com/yehwanhwang/vizney-styles/main/install.sh | sh -s -- seoul`, or unzip `seoul-dashboard-style.zip` in the project root. Agents that read skills then load `dashboard-style` by themselves; prompts 1–4 are the same three modes (build, restyle, review) written out for agents that do not. Replace the parts in `<angle brackets>`.

## 1. A new dashboard (English)

```
Read DASHBOARD.md and follow it exactly. Build a <policy report, programme report or another public-sector report>
for <organisation> as one self-contained HTML file with fictional data, in English and Korean (?lang=en|ko, English
by default).
Header: company or organisation in Anton, the report name and period, then <the programmes or policies> as tabs on
the right (each with its colour dot; the selected one 800 with a 3px ink underline; the one filter for every card,
kept in the URL) and EN/KO. A 2px ink rule under it.
First screen: a kicker, the result in two plain sentences (the key phrase in pink), and under them a KPI row as a
ruled table of <four measures, each against its plan or target>. On the right, <the main measure> as one big Anton
number with a target bar split by <programme> (solid used, light still to go). Below, full width, a flow of
<people or cases> from <where they come from> to <programme> to <where they are now>, bands in each programme's light
step, stopped bands grey and pink only past <threshold>.
Then two sections of two views each: <where and who> and <what next month needs>, ending with a table by <area>.
Every view in the same card: figure number, finding title, subtitle, keys, view, note. Use only the values in "Data
Colors", the formats in "Numbers, Dates & Units" and the components in "Component Stylings". Never paint a
background or a table cell. No city logo, pictogram, mascot, slogan, photo, landmark or real number. Every view needs
a tooltip, keyboard control and a screen-reader table; before you finish, run the checklist in "Agent Prompt Guide"
and fix what fails.
```

## 2. 새 대시보드 (한국어)

```
DASHBOARD.md를 읽고 그대로 따라 줘. <기관>의 <정책 성과 보고, 사업 보고 등 공공 보고서>를 가상 데이터로,
HTML 파일 하나에 한국어·영어(?lang=ko|en, 기본 영어)로 만들어 줘.
머리: 기관 이름은 Anton, 보고서 이름과 기간, 오른쪽에 <사업·정책> 탭(색 점, 고른 탭은 800에 3px 먹 밑줄. 모든
카드에 걸리는 필터 하나, 주소에 남김)과 EN/KO. 아래 2px 먹 괘선.
첫 화면: 키커, 결과를 쉬운 두 문장으로(핵심 구절만 분홍), 그 아래 <계획·목표 대비 지표 넷>의 괘선 표 KPI 줄.
오른쪽에 <주요 지표>를 Anton 큰 숫자 하나로, 아래에 <사업>별 목표 막대(진한 칸이 이룬 몫, 옅은 칸이 남은 몫).
그 아래 가로 전체에 <사람·건>이 <출발점> → <사업> → <지금 상태>로 흐르는 흐름 그림(띠는 사업의 옅은 단계,
멈춘 띠는 회색, <기준>을 넘은 곳만 분홍).
그다음 그림 둘씩인 절 둘(<어디서, 누가>와 <다음 달에 할 일>), 끝에 <권역>별 표.
모든 그림은 같은 카드: 그림 번호, 결과를 말하는 제목, 부제, 범례, 그림, 주석. "Data Colors"의 값, "Numbers,
Dates & Units"의 표기, "Component Stylings"의 부품만 써. 바탕이나 표 칸을 칠하지 마. 도시 로고·픽토그램·캐릭터·
슬로건, 사진, 랜드마크, 실제 숫자는 쓰지 마. 모든 그림에 툴팁, 키보드 조작, 스크린 리더용 표를 두고, 끝내기
전에 "Agent Prompt Guide"의 점검 목록을 돌려 틀린 곳을 고쳐 줘.
```

## 3. Restyle an existing dashboard

```
Read DASHBOARD.md. Restyle the dashboard in <file> to match it without changing its data:
a white page with no cards, a 2px ink #30333a rule under the header and above each section, a 1px ink rule above
each figure; Wanted Sans for every word (800 for titles and labels) and Anton only for big numbers.
Give each series one colour from "Data Colors" and use it mostly in its light step; make the thing each title names
solid. Use pink #e00f68 only for what needs attention, never as a series; good changes are ink with ▲.
Remove coloured backgrounds and table cells; a miss is pink text with ▼. Keep every number; rewrite titles as
findings. Where the screen breaks a rule in "Do's and Don'ts" (dual axis, pie, donut, gauge, gradients), replace that
view with the one the spec names for its question in "Charts".
```

## 4. Review a dashboard against the spec

```
Read DASHBOARD.md. Review <file or screenshot> against it and report, as a table: rule, what the screen does,
pass or fail, the fix.
Cover: titles state findings; the page is white with rules and no cards; one big Anton number, other text in one
heavy grotesque; each series keeps one colour, mostly light; pink only for attention and never a series; good is ink
▲; no filled cells or zones; text ≥ 4.5:1; every view has a tooltip, keyboard control and a data table; nothing
overlaps at 390px; no city logo, pictogram, mascot, slogan, photo or own typeface. Then list the fixes in order of how
much they change the reading.
```

## 5. Reproduce Figure 1 of the sample

```
Read DASHBOARD.md and follow it exactly. Draw Figure 1 from flow.csv (columns: area, policy, status, people_k;
statuses Used again, Used once, Not started, Not enrolled) as one HTML file with an SVG on white, 1400 × 342px.
1. Frame: three columns of 11px nodes. Areas (Central, Northeast, Northwest, Southwest, Southeast) in ink #30333a;
   policies (Transit Pass, Walk Rewards, Child Care) in #0f7bea, #00c97a, #ee9500, always in that order; statuses in
   that order, ink for Used again and #8a8e97 for the rest. Node height = people on one scale; gaps fill the column.
2. Area → policy: one cubic band per area and policy, as thick as its people, in the policy's light step
   (#b7d7f9, #b3efd7, #fadfb3), mix-blend-mode multiply.
3. Policy → Used again and Used once: the same light step.
4. Policy → Not started and Not enrolled: grey #d9dbe0 at 75%; pink #fbd0e1 with a #e00f68 node segment where the
   policy keeps under 85% of the step before (first use ÷ enrolled; enrolled ÷ applied). That is Walk Rewards at
   Not started (98K) and Child Care at Not enrolled (84K).
5. Labels: column heads (Area · applied 1.56M, Policy, Where they are now); areas with their applicants; policies
   with theirs; each status with its total and share, and the pink ones with the policy and value
   (Not started 164K · Walk 98K).
6. The label "FIGURE 1", the title with the finding ("84K are waiting for a Child Care place"), the subtitle
   "Where applicants came from and where they are now · band width is people" and the keys.
Fade the bands in column by column (0.4s, 0.22s apart), add a tooltip, keyboard control and a screen-reader table,
then list which checks in "Agent Prompt Guide" pass.
```

## Tableau (for people)

1. Paste the `<color-palette>` elements from `seoul.tps` into `My Tableau Repository/Preferences.tps` and restart Tableau Desktop. The categorical palette is blue, green, yellow, then grey; the sequential palette is five blues.
2. Dashboard background `#ffffff`, sheets on white with no borders, row dividers `#e4e5e9`, text `#30333a`, headers `#6e727b`. A 1px ink line above each sheet title. Each sheet's title is the finding.
3. Monument: a BAN in Anton if installed, with a stacked bar of used and still to go by policy under it (solid and light steps).
4. Flow: a Sankey extension, or a polygon path sheet built from `flow.csv` (area → policy → status).
5. Misses: font colour `#d10c60` with ▼ in the value; never a coloured cell background.
6. Fonts: Tableau Book unless Wanted Sans and Anton are installed on every viewing machine and the server.

## Power BI (for people)

1. View → Themes → Browse for themes → `powerbi-theme.json`. Visuals come out white with square corners and no border.
2. Misses in conditional formatting: font colour `#d10c60` with ▼ in the value; never a coloured cell background.
3. Install Wanted Sans and Anton on authoring and viewing machines, or accept the Segoe UI fallback.
4. Flow: a Sankey custom visual or a Deneb (Vega-Lite) visual with the light steps as band colours.
5. Waterfall: the built-in waterfall, the shortfall as the total in `#fbd0e1`.
