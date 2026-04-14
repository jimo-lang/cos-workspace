# BD Hub Visual Improvements — Design Spec

**Date:** 2026-04-14  
**Status:** Approved  
**Scope:** Dashboard refresh (Refined macOS) + Standup Summary feature + Lead Scanner visual upgrades

---

## 1. Dashboard Refresh — Refined macOS

### Goal
Polish the existing Dashboard (`index.html` / `app-hub.js` / `shared.css`) without changing layout, data, or behavior. Same cards, sharper presentation.

### KPI Cards

All 7 cards get:
- **3px colored left-accent border** matching the existing card color class (indigo → `#5856D6`, blue → `#0A84FF`, green → `#28A745`, amber → `#FF9F0A`, default → `#8A8A8E`)
- **Subtle color tint** on card background: 4% opacity version of the accent color via `background: rgba(R,G,B,0.04)` overlay
- Font weight on `.kpi-value` bumped to 800, letter-spacing tightened to `-1px`

Additional per-card enhancements:
- **Calls Today**: trend delta subtext — `↑ N vs yesterday` in green (`#34C759`). Yesterday's value is stored in `localStorage` key `kpi-calls-yesterday-value` with a companion key `kpi-calls-yesterday-date` (YYYY-MM-DD). On each dashboard load: if the stored date is yesterday, use it as the delta baseline; then save today's `callsToday` + today's date to localStorage for tomorrow. If no stored value or date is not yesterday, omit the delta entirely (don't show `↑ 0`).
- **Solid Calls**: rate subtext — `N% rate this week` (solidCalls / callsWeek × 100, rounded).

### Rep Activity Card

Justin's row (`.rep-row-me`) gets a second progress bar for talk time:
- Existing calls bar stays — label `CALLS`, week total on the right
- New talk time bar below it — label `TALK TIME`, today's talk time on the right (e.g. `2h 14m today`)
- Both bars use gradient fills: calls → `linear-gradient(90deg, #0A84FF, #5AC8FA)`, talk time → `linear-gradient(90deg, #5856D6, #AF52DE)`

Other rep rows keep the existing single calls bar (no change).

Header gets a visual-only `TODAY` pill badge (styled, no new toggle behavior).

### Files Changed
- `public/shared.css` — KPI card accent styles, rep bar label styles
- `public/index.html` — KPI card markup for accent borders + tint overlay
- `public/app-hub.js` — Calls Today trend delta, Solid Calls rate calculation

---

## 2. Standup Summary — Sidebar Nav Item

### Goal
One-click copy-pasteable standup blurb. Reads data already loaded on the Dashboard — no new API calls.

### Sidebar

Add `📋 Standup` nav item to `index.html` sidebar, positioned between Dashboard and Prospector:

```html
<a href="/standup" class="nav-item"><span class="nav-icon">📋</span> Standup</a>
```

### Route

Add `GET /standup` route in `server.js` serving `public/standup.html`.

### Standup Page (`standup.html`)

Shares the same macOS shell (menubar, sidebar, topbar) as `index.html`. Uses `shared.css`.

**Page header:**
- Title: `Today's Standup`
- Subtitle: `{weekday}, {Month} {day} · Pacific South · Auto-generated from live SF data`

**Data source:** The standup page loads the same `GET /api/dashboard` endpoint that the Dashboard uses. Data is assembled client-side in `app-standup.js`.

**Field mapping from API response:**
| Blurb field | API source | Notes |
|---|---|---|
| `callsToday` | `metrics.callsToday` | |
| `solidCalls` | `metrics.solidCalls` | |
| `solidRate` | `solidCalls / metrics.callsWeek * 100` | Omit if `callsWeek === 0` |
| `talkTimeToday` | `reps.find(r => r.name === currentUserName).talkToday` | Format as `Xh Ym`; `currentUserName` comes from API response. Fall back to `—` if rep not found. |
| `pipeline` | `metrics.pipeline` | Raw deal count — display as `{pipeline} deals` |
| `closedWon` | `metrics.closedWonWeek` | |
| `openIRs` | `metrics.openIRs` | |
| `launchIn60` | `metrics.launchIn30` | Field is named `launchIn30` in the API but represents "next 60 days" — use `launchIn30` key, display as "60 days" |
| `umDials` | `metrics.umDialsWeek` | |

**Paragraph block:**
- Card with `PARAGRAPH` label + `📋 Copy` button
- Prose template:
  > Today I made **{callsToday} calls** with **{solidCalls} solid conversations** ({solidRate}% rate) and **{talkTimeToday}** of talk time. I have **{pipeline} deals** in pipeline. Closed won this week: **{closedWon}**. Open IRs: **{openIRs}**. Accounts launching in 60 days: **{launchIn60}**. UM dials this week: **{umDials}**.
- Copy button writes plain text (no HTML bold) to clipboard

**Bullets block:**
- Card with `BULLETS` label + `📋 Copy` button
- Lines:
  ```
  📞 {callsToday} calls today — {solidCalls} solid ({solidRate}% rate), {talkTimeToday} talk time
  💰 Pipeline: {pipeline} deals
  🏆 Closed won this week: {closedWon}
  📋 Open IRs: {openIRs}
  🚀 Launching in 60 days: {launchIn60}
  📱 UM dials this week: {umDials}
  ```
- Copy button writes bullet lines joined by `\n` to clipboard

**Copy Both button:**
- Appends paragraph + blank line + bullets, copies combined to clipboard
- Positioned below both cards, right-aligned

**Missing data handling:** Individual null values render as `—` inline. Copy buttons are disabled (with `"SF data not yet loaded"` tooltip) only if *all* critical fields are null (i.e., the entire API call failed). Partial data (some fields null, others valid) still allows copying — `—` substitutes cleanly in plain text.

### Files
- `server.js` — add `/standup` route
- `public/standup.html` — new page
- `public/app-standup.js` — new JS (fetch dashboard, assemble blurb, copy handlers)

---

## 3. Lead Scanner — Visual Upgrades (`lead-scanner.html`)

All changes are CSS/animation only — no behavior changes, no JS logic changes.

### 3a. Glitch animation on title

`.episode-title` (the "SPACE COWBOY" heading) gets a periodic chromatic aberration flicker:

```css
@keyframes glitch {
  0%, 88%, 100% { text-shadow: 0 0 60px rgba(212,98,30,.2); transform: none; }
  90%  { text-shadow: -2px 0 var(--teal), 2px 0 var(--orange); transform: translate(-1px, 0); }
  91%  { text-shadow: 2px 0 var(--teal), -2px 0 var(--orange); transform: translate(1px, 0); }
  92%  { text-shadow: 0 0 60px rgba(212,98,30,.4); transform: none; }
  94%  { text-shadow: -3px 0 rgba(42,136,153,.6), 3px 0 rgba(212,98,30,.6); transform: translate(-1px, 1px) skewX(-1deg); }
  95%  { text-shadow: 0 0 60px rgba(212,98,30,.2); transform: none; }
}
animation: glitch 6s infinite;
```

### 3b. Twinkling starfield

Replace the static `.stars` CSS background with individually animated `<div class="star">` elements. Each star:
- `position: absolute`, tiny (1–2px), white or warm gold tint
- `animation: twinkle {duration}s infinite {delay}s ease-in-out`
- Duration 2.8–5.2s, delay 0–2.5s, base opacity 0.3–0.8 — all varied per star

```css
@keyframes twinkle {
  0%, 100% { opacity: var(--base); transform: scale(1); }
  50%       { opacity: 1; transform: scale(1.3); }
}
```

Render ~20 stars spread across the fixed `.stars` div. Replace the current radial-gradient background on `.stars` with `background: transparent` (stars are now DOM elements).

### 3c. Typewriter scan status line

JS-driven character-by-character output (not CSS width animation — message length is dynamic).

`app-lead-scanner.js` gets a `typewriterStatus(text, ms=30)` helper that:
1. Cancels any in-progress animation
2. Clears the status span
3. Appends one character at a time via `setInterval` at `ms` per character

Idle state (`Ready. Paste a URL and hit SCAN TARGET.`) renders immediately with no animation. Only scan-triggered messages use the typewriter effect. The blinking cursor block (`.blink`) remains as-is.

### 3d. Pulsing glow on WANTED text

`.wanted-label` gets a slow pulsing `text-shadow`:

```css
animation: poster-pulse 4s ease-in-out infinite;
@keyframes poster-pulse {
  0%, 100% { text-shadow: 0 0 20px rgba(212,98,30,.7), 0 0 40px rgba(212,98,30,.3); }
  50%       { text-shadow: 0 0 30px rgba(212,98,30,.9), 0 0 60px rgba(212,98,30,.4), 0 0 80px rgba(212,98,30,.1); }
}
```

### 3e. Gold shimmer on bounty value

`.bounty-amount` gets:
```css
text-shadow: 0 0 16px rgba(200,168,64,.5), 0 0 30px rgba(200,168,64,.2);
```
No animation — static glow is enough alongside the pulsing WANTED text.

### 3f. Cinematic success bar

`.seeyou-bar` becomes more dramatic when a push succeeds:
- Border changes to `rgba(42,136,153,.3)`, box-shadow adds a teal glow
- A sweep animation (`translateX` from -100% to 100%) runs on a pseudo-element
- "See you, Space Cowboy..." text becomes `SEE YOU, SPACE COWBOY...` in Bebas Neue, teal color
- SF link gets a small teal border pill treatment

```css
@keyframes success-glow {
  0%, 100% { box-shadow: 0 0 0 1px rgba(42,136,153,.1), 0 4px 24px rgba(42,136,153,.12); }
  50%       { box-shadow: 0 0 0 1px rgba(42,136,153,.25), 0 4px 32px rgba(42,136,153,.25); }
}
@keyframes sweep {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}
```

### Files Changed
- `public/lead-scanner.html` — all animation CSS + star DOM elements + success bar markup tweak
- `public/app-lead-scanner.js` — typewriter class toggle on scan start

---

## Out of Scope

- No changes to Prospector, Gap Analyzer, Bulk Claim pages
- No new SF API endpoints
- No changes to data logic in existing cards
- No dark mode toggle

---

## Success Criteria

- Dashboard KPI cards show accent borders and tint backgrounds matching their color
- Calls Today shows trend delta when yesterday data is available
- Rep Activity shows dual bars for Justin
- Standup page accessible via sidebar nav, generates correct blurb from live SF data, Copy buttons work
- Lead Scanner title glitches every ~6s, stars twinkle, scan status typewriters, WANTED text glows, success bar is cinematic
- No regressions on existing functionality
