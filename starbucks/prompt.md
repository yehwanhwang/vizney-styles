# Prompt pack — Starbucks style

Install the style in your project first:

```
npx @vizney/styles@latest add starbucks
```

or run `curl -fsSL https://raw.githubusercontent.com/yehwanhwang/vizney-styles/main/install.sh | sh -s -- starbucks`, or unzip `starbucks-dashboard-style.zip` in the project root. Agents that read skills then load `dashboard-style` by themselves; prompts 1–4 are the same three modes (build, restyle, review) written out for agents that do not. Replace the parts in `<angle brackets>`.

## 1. A new dashboard (English)

```
Read DASHBOARD.md and follow it exactly. Build a <loyalty, membership or rewards report> for <company> as one
self-contained HTML file with fictional data, in English and Korean (?lang=en|ko, English by default).
Header: the company as a kraft uppercase eyebrow, the report name and period, then <the filter, e.g. regions> as
pills on the right (the chosen one filled black; the one filter for every card, kept in the URL) and EN/KO.
First screen: the result as the headline with three numbers against plan on its right, then <the tiers or
segments> as large rounded status cards (members against plan and a track to the next line), then <the main
breakdown> as a ladder of bars from zero with a plan tick and <a promotion or daily view> as dots.
Then two sections of two views each: <who to act on> (a profile across tiers and a decision table) and <the trend
and the exceptions> (lines over time and a table, furthest behind plan first).
Every view in the same panel: figure number, finding title, subtitle, keys, view, note. One green #00875a per view
for what the title names, beige for the rest, red only for misses with ▼. Write every Star or point value with ★
after the number. Use only the values in "Data Colors", the formats in "Numbers, Dates & Units" and the components
in "Component Stylings". Pick each view from the data, not for variety. No logo, wordmark, cup art, photo, brand
typeface or real number. Every view needs a tooltip, keyboard control and a screen-reader table; before you finish,
run the checklist in "Agent Prompt Guide" and fix what fails.
```

## 2. 새 대시보드 (한국어)

```
DASHBOARD.md를 읽고 그대로 따라 줘. <회사>의 <멤버십·리워드·고객 등급 보고서>를 가상 데이터로, HTML 파일 하나에
한국어·영어(?lang=ko|en, 기본 영어)로 만들어 줘.
머리: 회사 이름은 크라프트색 대문자 눈썹 라벨, 보고서 이름과 기간, 오른쪽에 <필터, 예: 권역> 알약(고른 것은 검정
채움. 모든 카드에 걸리는 필터 하나, 주소에 남김)과 EN/KO.
첫 화면: 결과를 말하는 머리 문장과 오른쪽에 계획 대비 숫자 셋, 그 아래 <등급·세그먼트>별 큰 둥근 등급 카드(계획 대비
회원 수와 다음 문턱까지의 띠), 그 아래 <주요 분해>를 0에서 시작하는 막대 사다리와 계획 눈금으로, <행사·일별 보기>를
점으로.
그다음 그림 둘씩인 절 둘: <누구에게 무엇을 할지>(등급별 프로필과 결정 표), <추세와 예외>(시간에 따른 선과 계획에 가장
못 미친 곳부터의 표).
모든 그림은 같은 판: 그림 번호, 결과를 말하는 제목, 부제, 범례, 그림, 주석. 그림마다 제목이 짚은 것 하나만 초록
#00875a, 나머지는 베이지, 빨강은 ▼와 함께 계획 미달에만. 별·포인트 값은 숫자 뒤에 ★. "Data Colors"의 값,
"Numbers, Dates & Units"의 표기, "Component Stylings"의 부품만 써. 그림은 다양함이 아니라 데이터에 맞춰 골라 줘.
로고, 워드마크, 컵 그림, 사진, 브랜드 서체, 실제 숫자는 쓰지 마. 모든 그림에 툴팁, 키보드 조작, 스크린 리더용 표를
두고, 끝내기 전에 "Agent Prompt Guide"의 점검 목록을 돌려 틀린 곳을 고쳐 줘.
```

## 3. Restyle an existing dashboard

```
Read DASHBOARD.md. Restyle the dashboard in <file> to match it without changing its data:
a cream #fffcf7 page, every view on a #f3e9d9 panel with 24px corners and no border or shadow, pills for every
control; Hanken Grotesk in English and NanumBarunGothic in Korean; titles and big numbers in #2c3d28, uppercase
labels in #7a5231.
Make the thing each title names green #00875a and everything else beige #bfb199; plan is an ink tick, not a colour;
red #c82014 only for misses with ▼. Turn the KPI row into status cards if the data has tiers. Keep every number;
rewrite titles as findings. Where a view does not fit its data (a staircase of separate items, a filled area under
one series, a dual axis, pie, donut or gauge), replace it with the view "Charts" names for its question.
```

## 4. Review a dashboard against the spec

```
Read DASHBOARD.md. Review <file or screenshot> against it and report, as a table: rule, what the screen does,
pass or fail, the fix.
Cover: titles state findings; each view fits its data; the page is cream with rounded panels and pills; one green
per view, beige context, red only for misses; Star values carry ★; status colours only on the cards and where all
three statuses are compared; no filled cells or zones; text ≥ 4.5:1; every view has a tooltip, keyboard control
and a data table; nothing overlaps at 390px; no logo, wordmark, cup art, photo or brand typeface. Then list the
fixes in order of how much they change the reading.
```

## 5. Reproduce Figure 1 of the sample

```
Read DASHBOARD.md and follow it exactly. Draw Figure 1 from steps.csv (columns: region, step_stars, reward,
stars_redeemed_m, plan_m) as one HTML file with an SVG on a #f3e9d9 panel, 880 × 220px. Sum the four regions.
1. Frame: one row per reward step (30, 70, 120, 180, 250, 350★) with a hair rule #e2d6c1 between rows; the star
   cost in 17px/700 #2c3d28 with an SVG ★, the reward beside it in 13.5px #615e5a; a 1px #b0aca5 axis at zero.
2. Bars from zero, at most 26px tall, 3px corners, #bfb199.
3. The step furthest over plan (Brewed coffee or tea, 70★) in #00875a, with its value in #006241 and
   "▲ 41% vs plan"; every other bar has its value after it in #2c3d28 (38M★, 97M★ …).
4. Plan: a 2.5px ink #252626 tick across each bar, 5px past its top and bottom.
5. The label "FIGURE 1", the title with the finding ("Brewed coffee and tea rewards ran 41% over plan") and the
   subtitle "Stars redeemed in November by reward step. Ticks are plan".
Grow the bars from zero (0.5s, 60ms apart), add a tooltip with value, plan, share and rewards, keyboard control and
a screen-reader table, then list which checks in "Agent Prompt Guide" pass.
```

## Tableau (for people)

1. Paste the `<color-palette>` elements from `starbucks.tps` into `My Tableau Repository/Preferences.tps` and restart Tableau Desktop. The categorical palette is green, gold, red, then beige; the sequential palette is five greens.
2. Dashboard background `#fffcf7`; each sheet in a container `#f3e9d9` with 24px corners, no borders. Titles `#2c3d28`, headers `#615e5a`. Each sheet's title is the finding.
3. Status cards: three BANs in containers filled `#006242`, `#cba258` and `#171717`, cream text on green and black.
4. Star ladder: a horizontal bar of Stars redeemed by step, one bar coloured `#00875a` by a calculated field, a reference line per cell for plan in ink.
5. Misses: font colour `#b3170d` with ▼ in the value; never a coloured cell background.
6. Fonts: Tableau Book unless Hanken Grotesk is installed on every viewing machine and the server.

## Power BI (for people)

1. View → Themes → Browse for themes → `powerbi-theme.json`. Visuals come out on the panel colour with 24px corners and no border.
2. Misses in conditional formatting: font colour `#b3170d` with ▼ in the value; never a coloured cell background.
3. Install Hanken Grotesk on authoring and viewing machines, or accept the Segoe UI fallback.
4. Star ladder: a bar chart with a target line; the named bar coloured by a rule.
5. Status radar: a radar custom visual or a Deneb (Vega-Lite) visual, each measure scaled to the top status.
