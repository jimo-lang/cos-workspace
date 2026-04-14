# BD Hub Visual Improvements Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Refresh the Dashboard KPI/rep cards, add a Standup Summary page, and upgrade the Lead Scanner with animations and polish.

**Architecture:** Three independent subsystems all within `projects/groupon/CoS_prospector/`. Dashboard and Standup share `shared.css` and the same API endpoint. Lead Scanner is self-contained in its own HTML file. No new server endpoints except one static route.

**Tech Stack:** Node.js/Express, vanilla HTML/CSS/JS, no test framework — verification is visual (browser) + server log checks.

**Working directory for all commands:** `C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector`

**Server:** runs on port 3000. If it needs restarting:
```bash
# Find and kill existing process
netstat -aon | grep ':3000'
taskkill //F //PID <pid>
# Restart
node server.js &
```

---

## Task 1: Dashboard KPI Cards — Accent Border + Tint + Value Weight

**Files:**
- Modify: `public/shared.css` — new KPI accent CSS classes
- Modify: `public/index.html` — add accent wrapper divs to all 7 KPI cards

### Color map
| Card class | Accent hex |
|---|---|
| `.kpi-card.indigo` | `#5856D6` |
| `.kpi-card.blue` | `#0A84FF` |
| `.kpi-card.green` | `#28A745` |
| `.kpi-card.amber` | `#FF9F0A` |
| `.kpi-card` (no color class) | `#8A8A8E` |

- [ ] **Step 1: Add accent CSS to `shared.css`**

Locate the existing `.kpi-card` block (around line 175). Add these rules immediately after it:

```css
/* ─── KPI Card Accents ─────────────────────────────────────────────────────── */
.kpi-card { border-left: 3px solid #8A8A8E; }
.kpi-card.indigo { border-left-color: #5856D6; background: rgba(88,86,214,0.04); }
.kpi-card.blue   { border-left-color: #0A84FF; background: rgba(10,132,255,0.04); }
.kpi-card.green  { border-left-color: #28A745; background: rgba(40,167,69,0.04); }
.kpi-card.amber  { border-left-color: #FF9F0A; background: rgba(255,159,10,0.04); }

.kpi-value { font-weight: 800; letter-spacing: -1px; }
```

Note: `.kpi-card` already sets `background` via `var(--card)` — the new rules override it with a tinted version. The `border-left: 3px solid` on the base rule provides a default grey accent for uncolored cards.

- [ ] **Step 2: Verify cards visually in browser**

Open `http://localhost:3000`. The 7 KPI cards should each show a colored left border and a very subtle matching background tint. KPI numbers should look bolder.

- [ ] **Step 3: Commit**

```bash
git add public/shared.css
git commit -m "feat: kpi card accent borders and tint backgrounds"
```

---

## Task 2: Dashboard KPI — Calls Today Delta + Solid Calls Rate

**Files:**
- Modify: `public/app-hub.js` — trend delta logic + solid calls rate subtext
- Modify: `public/index.html` — add `<div>` containers for delta/rate subtext in KPI cards
- Modify: `public/shared.css` — `.kpi-delta` style

### How it works
- **Calls Today delta**: On each dashboard load, read `localStorage.kpi-calls-yesterday-value` and `localStorage.kpi-calls-yesterday-date`. If the stored date equals yesterday's date (YYYY-MM-DD), compute delta = `callsToday - stored`. Show `↑ N vs yesterday` if delta > 0, `↓ N vs yesterday` if negative, nothing if 0. Then save today's `callsToday` + today's date.
- **Solid Calls rate**: `Math.round(solidCalls / callsWeek * 100)`. Omit entirely if `callsWeek === 0`.

- [ ] **Step 1: Add HTML containers to KPI cards in `index.html`**

Find the Calls Today KPI card (around line 84):
```html
<div class="kpi-card indigo">
  <div class="kpi-icon">📞</div>
  <div class="kpi-label">Calls Today</div>
  <div class="kpi-value" id="kpi-calls-today">—</div>
  <div class="kpi-sub">Acc. contacted · team total</div>
</div>
```

Replace with:
```html
<div class="kpi-card indigo">
  <div class="kpi-icon">📞</div>
  <div class="kpi-label">Calls Today</div>
  <div class="kpi-value" id="kpi-calls-today">—</div>
  <div class="kpi-delta" id="kpi-calls-delta" style="display:none"></div>
</div>
```

Find the Solid Calls KPI card (around line 90):
```html
<div class="kpi-card blue">
  <div class="kpi-icon">✅</div>
  <div class="kpi-label">Solid Calls</div>
  <div class="kpi-value" id="kpi-solid-calls">—</div>
  <div class="kpi-sub">Quality calls · this week</div>
</div>
```

Replace with:
```html
<div class="kpi-card blue">
  <div class="kpi-icon">✅</div>
  <div class="kpi-label">Solid Calls</div>
  <div class="kpi-value" id="kpi-solid-calls">—</div>
  <div class="kpi-sub" id="kpi-solid-rate" style="display:none"></div>
</div>
```

- [ ] **Step 2: Add `.kpi-delta` style to `shared.css`**

After the `.kpi-sub` rule:
```css
.kpi-delta { font-size: 10px; margin-top: 3px; font-weight: 600; }
.kpi-delta.up   { color: #34C759; }
.kpi-delta.down { color: #FF3B30; }
```

- [ ] **Step 3: Add delta + rate logic to `app-hub.js`**

In `loadDashboard`, find the KPI strip block (around line 76). After the existing KPI `textContent` assignments, add:

```javascript
// Calls Today — yesterday delta
const todayStr = new Date().toISOString().slice(0, 10);
const yesterdayStr = new Date(Date.now() - 86400000).toISOString().slice(0, 10);
const storedDate = localStorage.getItem('kpi-calls-yesterday-date');
const storedVal  = parseInt(localStorage.getItem('kpi-calls-yesterday-value'), 10);
const deltaEl = document.getElementById('kpi-calls-delta');
if (deltaEl && storedDate === yesterdayStr && !isNaN(storedVal) && m.callsToday != null) {
  const delta = m.callsToday - storedVal;
  if (delta !== 0) {
    deltaEl.textContent = (delta > 0 ? '↑ ' : '↓ ') + Math.abs(delta) + ' vs yesterday';
    deltaEl.className = 'kpi-delta ' + (delta > 0 ? 'up' : 'down');
    deltaEl.style.display = '';
  }
}
if (m.callsToday != null) {
  localStorage.setItem('kpi-calls-yesterday-date', todayStr);
  localStorage.setItem('kpi-calls-yesterday-value', m.callsToday);
}

// Solid Calls — rate this week
const rateEl = document.getElementById('kpi-solid-rate');
if (rateEl && m.solidCalls != null && m.callsWeek > 0) {
  const rate = Math.round(m.solidCalls / m.callsWeek * 100);
  rateEl.textContent = rate + '% rate this week';
  rateEl.style.display = '';
}
```

- [ ] **Step 4: Verify in browser**

Open `http://localhost:3000`. Solid Calls card should show `N% rate this week` below the number (if callsWeek > 0). The Calls Today delta will only appear tomorrow after today's value has been cached — to test it manually, set `localStorage.setItem('kpi-calls-yesterday-date', yesterdayString)` and `localStorage.setItem('kpi-calls-yesterday-value', '8')` in the browser console, then reload.

- [ ] **Step 5: Commit**

```bash
git add public/index.html public/app-hub.js public/shared.css
git commit -m "feat: calls today delta and solid calls rate subtext"
```

---

## Task 3: Rep Activity — Dual Progress Bars for Justin

**Files:**
- Modify: `public/app-hub.js` — update `renderReps` template for `isMe` row
- Modify: `public/shared.css` — gradient bar styles, bar label styles

- [ ] **Step 1: Add CSS for dual bars to `shared.css`**

After the existing `.rep-bar.me` rule (around line 270):

```css
/* ─── Dual bars (Justin's row) ─────────────────────────────────────────────── */
.rep-bar-label { font-size: 8px; font-weight: 700; color: var(--text-muted); text-transform: uppercase; letter-spacing: .05em; margin-bottom: 2px; }
.rep-bar-row { margin-bottom: 5px; }
.rep-bar-row:last-child { margin-bottom: 0; }
.rep-bar.me { background: linear-gradient(90deg, #0A84FF, #5AC8FA); }
.rep-bar.me-talk { background: linear-gradient(90deg, #5856D6, #AF52DE); }
```

- [ ] **Step 2: Update `renderReps` in `app-hub.js` for Justin's row**

Find the `renderReps` function. In the `.map(r => { ... })` template, the `rep-info` div currently renders one `.rep-bar-wrap`. Replace the entire `rep-info` div with a conditional.

`cls` is already defined in the existing map body as:
```javascript
const cls = r.today < 8 ? 'danger' : r.today < 10 ? 'warn' : '';
```
Keep that line as-is. Also keep `isMe` and `initials` as defined. Add these new lines before the `return`:

```javascript
const callsBarWidth  = Math.round((r.today / maxToday) * 100);
const maxTalk = Math.max(...reps.map(r => r.talkToday || 0), 1);
const talkBarWidth   = isMe ? Math.round(((r.talkToday || 0) / maxTalk) * 100) : 0;

const repInfoHtml = isMe ? `
  <div class="rep-info">
    <div class="rep-name">${escHtml(r.name)} <span class="you-badge">You</span></div>
    <div class="rep-bar-row">
      <div class="rep-bar-label">Calls</div>
      <div class="rep-bar-wrap"><div class="rep-bar me" style="width:${callsBarWidth}%"></div></div>
    </div>
    <div class="rep-bar-row">
      <div class="rep-bar-label">Talk Time</div>
      <div class="rep-bar-wrap"><div class="rep-bar me-talk" style="width:${talkBarWidth}%"></div></div>
    </div>
  </div>
` : `
  <div class="rep-info">
    <div class="rep-name">${escHtml(r.name)}</div>
    <div class="rep-bar-wrap">
      <div class="rep-bar ${cls}" style="width:${callsBarWidth}%"></div>
    </div>
  </div>
`;
```

Also update the right-side stat groups to show talk time today on Justin's row:

```javascript
const talkStatHtml = isMe ? `
  <div class="rep-stat-group">
    <div class="rep-stat-label">Talk Time</div>
    <div class="rep-stat-today">${fmtTime(r.talkToday)}</div>
    <div class="rep-stat-week">${fmtTime(r.talkWeek)}w</div>
  </div>
` : `
  <div class="rep-stat-group">
    <div class="rep-stat-label">Talk</div>
    <div class="rep-stat-today">${fmtTime(r.talkToday)}</div>
    <div class="rep-stat-week">${fmtTime(r.talkWeek)}w</div>
  </div>
`;
```

Update the `return` in the map to use `repInfoHtml` and `talkStatHtml` instead of the hardcoded divs.

**Note:** The existing `.rep-row-me` renders a `<span class="you-badge">You<\span>` — note the backslash in the original is a typo, keep it corrected as `</span>`.

- [ ] **Step 3: Add TODAY pill to Rep Activity card header in `index.html`**

Find the Rep Activity card header (around line 165):
```html
<div class="card-header">
  <div>
    <div class="card-title">Rep Activity</div>
    <div class="card-subtitle">Calls logged + talk time · today / week</div>
  </div>
</div>
```

Replace with:
```html
<div class="card-header">
  <div>
    <div class="card-title">Rep Activity</div>
    <div class="card-subtitle">Calls logged + talk time · today / week</div>
  </div>
  <span style="font-size:9px;font-weight:700;color:var(--text-muted);background:rgba(0,0,0,.05);padding:2px 8px;border-radius:4px;letter-spacing:.04em;">TODAY</span>
</div>
```

- [ ] **Step 4: Verify in browser**

Open `http://localhost:3000`. Justin's row should show two labeled progress bars (Calls + Talk Time) with gradient fills. Other reps remain unchanged. TODAY pill appears in the card header.

- [ ] **Step 5: Commit**

```bash
git add public/app-hub.js public/shared.css public/index.html
git commit -m "feat: dual progress bars for Justin in rep activity card"
```

---

## Task 4: Standup Summary Page

**Files:**
- Modify: `server.js` — add `/standup` route (line ~54)
- Modify: `public/index.html` — add Standup nav item to sidebar
- Create: `public/standup.html` — full page
- Create: `public/app-standup.js` — data fetch + blurb assembly + copy handlers

### API response shape (from `GET /api/dashboard`)
```json
{
  "sf": {
    "fetchedAt": "...",
    "metrics": { "callsToday": N, "callsWeek": N, "solidCalls": N, "closedWonWeek": N, "openIRs": N, "launchIn30": N, "umDialsWeek": N, "pipeline": N },
    "reps": [{ "name": "Justin Imo", "today": N, "week": N, "talkToday": N, "talkWeek": N }, ...]
  }
}
```

- [ ] **Step 1: Add `/standup` route to `server.js`**

After line 54 (`app.get('/lead-scanner', ...)`):
```javascript
app.get('/standup', (req, res) => res.sendFile(path.join(__dirname, 'public', 'standup.html')));
```

- [ ] **Step 2: Add Standup nav item to `index.html` sidebar**

Find the nav section in the sidebar (around line 43). After the Dashboard link and before the Prospector link:
```html
<a href="/standup" class="nav-item"><span class="nav-icon">📋</span> Standup</a>
```

Also add the same nav item to `standup.html` (step 3) with `class="nav-item active"`.

- [ ] **Step 3: Create `standup.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Standup — BD Hub</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="shared.css">
</head>
<body>

<div class="menubar">
  <span class="menubar-apple">&#xf8ff;</span>
  <span class="menubar-app">BD Hub</span>
  <span class="menubar-item">File</span>
  <span class="menubar-item">View</span>
  <span class="menubar-item">Window</span>
  <div class="menubar-right">
    <span id="menubar-sf-status">● SF</span>
    <span id="menubar-time"></span>
  </div>
</div>

<div class="layout">
  <nav class="sidebar">
    <div class="sidebar-logo">
      <div class="traffic-lights">
        <div class="tl tl-red"></div>
        <div class="tl tl-yellow"></div>
        <div class="tl tl-green"></div>
      </div>
      <div class="logo-mark">BD</div>
      <div>
        <div class="logo-text">BD Hub</div>
        <div class="logo-sub">Pacific South · LA</div>
      </div>
    </div>
    <div class="sidebar-nav">
      <a href="/" class="nav-item"><span class="nav-icon">⊞</span> Dashboard</a>
      <a href="/standup" class="nav-item active"><span class="nav-icon">📋</span> Standup</a>
      <a href="/prospector" class="nav-item"><span class="nav-icon">🔍</span> Prospector</a>
      <a href="/gap-analyzer" class="nav-item"><span class="nav-icon">📊</span> Gap Analyzer</a>
      <a href="https://analytics.groupondev.com/#/views/BDR2026/SUMMARYVIEW?:iid=1" target="_blank" class="nav-item"><span class="nav-icon">📈</span> BD Analytics ↗</a>
      <a href="/lead-scanner" class="nav-item"><span class="nav-icon">🎯</span> Lead Scanner</a>
      <div style="margin-top:16px; padding: 0 12px; font-size:10px; color:var(--text-muted); text-transform:uppercase; letter-spacing:.06em; font-weight:600; margin-bottom:4px;">Coming Soon</div>
      <span class="nav-item" style="opacity:.4;cursor:default"><span class="nav-icon">👤</span> Rep Scorecard</span>
      <span class="nav-item" style="opacity:.4;cursor:default"><span class="nav-icon">📋</span> MBR Builder</span>
    </div>
    <div class="sidebar-footer">
      <div class="sf-status">
        <div class="sf-dot" id="sf-dot"></div>
        <span id="sf-status-text">Connecting…</span>
      </div>
      <div id="sf-org" style="font-size:10px;color:var(--text-muted)"></div>
    </div>
  </nav>

  <div class="main">
    <div class="topbar">
      <div class="topbar-breadcrumb">BD Hub / <strong>Standup</strong></div>
      <div class="topbar-meta" id="last-refreshed"></div>
    </div>

    <div class="page-content">
      <div class="page-header">
        <h1>Today's Standup</h1>
        <p id="standup-subtitle">Loading…</p>
      </div>

      <div class="banner banner-warn" id="sf-error-banner" style="display:none">
        ⚠ Salesforce unavailable — showing cached data
      </div>

      <!-- Paragraph block -->
      <div class="card" style="margin-bottom:14px">
        <div class="card-header">
          <div class="card-title">Paragraph</div>
          <button class="btn btn-secondary btn-sm" id="copy-para-btn" onclick="copyParagraph()" title="SF data not yet loaded" disabled>📋 Copy</button>
        </div>
        <div class="card-body">
          <p id="standup-para" style="font-size:14px;line-height:1.7;color:var(--text)">Loading…</p>
        </div>
      </div>

      <!-- Bullets block -->
      <div class="card" style="margin-bottom:14px">
        <div class="card-header">
          <div class="card-title">Bullets</div>
          <button class="btn btn-secondary btn-sm" id="copy-bullets-btn" onclick="copyBullets()" title="SF data not yet loaded" disabled>📋 Copy</button>
        </div>
        <div class="card-body">
          <div id="standup-bullets" style="font-size:14px;line-height:2;color:var(--text)">Loading…</div>
        </div>
      </div>

      <!-- Copy Both -->
      <div style="display:flex;justify-content:flex-end;margin-bottom:28px;">
        <button class="btn btn-secondary" id="copy-both-btn" onclick="copyBoth()" title="SF data not yet loaded" disabled>Copy Both ↗</button>
      </div>
    </div>
  </div>
</div>

<script src="app-standup.js"></script>
<script>
function updateMenubarTime() {
  const el = document.getElementById('menubar-time');
  if (!el) return;
  const now = new Date();
  el.textContent = now.toLocaleDateString('en-US', { weekday:'short', month:'short', day:'numeric' })
    + '  ' + now.toLocaleTimeString('en-US', { hour:'numeric', minute:'2-digit' });
}
updateMenubarTime();
setInterval(updateMenubarTime, 30000);
</script>
</body>
</html>
```

- [ ] **Step 4: Create `app-standup.js`**

```javascript
const MY_NAME = 'Justin Imo';

function fmt(v) { return v == null ? '—' : Number(v).toLocaleString(); }

function fmtTime(mins) {
  if (!mins) return '—';
  const m = Math.round(mins);
  if (m < 60) return m + 'm';
  const h = Math.floor(m / 60), rem = m % 60;
  return h + 'h' + (rem > 0 ? ' ' + rem + 'm' : '');
}

let blurbData = null;

function buildBlurb(dash) {
  const m = (dash && dash.sf && dash.sf.metrics) ? dash.sf.metrics : {};
  const reps = (dash && dash.sf && dash.sf.reps) ? dash.sf.reps : [];
  const me = reps.find(r => r.name === MY_NAME);

  const callsToday   = m.callsToday   != null ? m.callsToday   : null;
  const solidCalls   = m.solidCalls   != null ? m.solidCalls   : null;
  const callsWeek    = m.callsWeek    != null ? m.callsWeek    : 0;
  const talkToday    = me             != null ? me.talkToday   : null;
  const pipeline     = m.pipeline     != null ? m.pipeline     : null;
  const closedWon    = m.closedWonWeek != null ? m.closedWonWeek : null;
  const openIRs      = m.openIRs      != null ? m.openIRs      : null;
  const launchIn60   = m.launchIn30   != null ? m.launchIn30   : null;
  const umDials      = m.umDialsWeek  != null ? m.umDialsWeek  : null;

  const solidRate = (solidCalls != null && callsWeek > 0)
    ? Math.round(solidCalls / callsWeek * 100) + '%'
    : null;

  return {
    callsToday:  fmt(callsToday),
    solidCalls:  fmt(solidCalls),
    solidRate:   solidRate || '—',
    talkToday:   fmtTime(talkToday),
    pipeline:    fmt(pipeline),
    closedWon:   fmt(closedWon),
    openIRs:     fmt(openIRs),
    launchIn60:  fmt(launchIn60),
    umDials:     fmt(umDials),
    allNull: [callsToday, solidCalls, pipeline, closedWon, openIRs, launchIn60, umDials].every(v => v == null),
  };
}

function paraText(d) {
  const rateStr = d.solidRate !== '—' ? ` (${d.solidRate} rate)` : '';
  return `Today I made ${d.callsToday} calls with ${d.solidCalls} solid conversations${rateStr} and ${d.talkToday} of talk time. I have ${d.pipeline} deals in pipeline. Closed won this week: ${d.closedWon}. Open IRs: ${d.openIRs}. Accounts launching in 60 days: ${d.launchIn60}. UM dials this week: ${d.umDials}.`;
}

function bulletsText(d) {
  const rateStr = d.solidRate !== '—' ? ` (${d.solidRate} rate)` : '';
  return [
    `📞 ${d.callsToday} calls today — ${d.solidCalls} solid${rateStr}, ${d.talkToday} talk time`,
    `💰 Pipeline: ${d.pipeline} deals`,
    `🏆 Closed won this week: ${d.closedWon}`,
    `📋 Open IRs: ${d.openIRs}`,
    `🚀 Launching in 60 days: ${d.launchIn60}`,
    `📱 UM dials this week: ${d.umDials}`,
  ].join('\n');
}

function copyToClipboard(text, btnId) {
  const fallback = () => {
    const ta = document.createElement('textarea');
    ta.value = text;
    ta.style.position = 'fixed'; ta.style.opacity = '0';
    document.body.appendChild(ta);
    ta.select();
    document.execCommand('copy');
    ta.remove();
  };
  (navigator.clipboard ? navigator.clipboard.writeText(text).catch(fallback) : Promise.resolve(fallback()))
    .then(() => {
      const btn = document.getElementById(btnId);
      if (!btn) return;
      const orig = btn.textContent;
      btn.textContent = '✓ Copied';
      setTimeout(() => { btn.textContent = orig; }, 2000);
    });
}

function copyParagraph() { if (blurbData) copyToClipboard(paraText(blurbData), 'copy-para-btn'); }
function copyBullets()   { if (blurbData) copyToClipboard(bulletsText(blurbData), 'copy-bullets-btn'); }
function copyBoth()      { if (blurbData) copyToClipboard(paraText(blurbData) + '\n\n' + bulletsText(blurbData), 'copy-both-btn'); }

async function loadStandup() {
  // Date subtitle
  const now = new Date();
  document.getElementById('standup-subtitle').textContent =
    now.toLocaleDateString('en-US', { weekday: 'long', month: 'long', day: 'numeric' }) +
    ' · Pacific South · Auto-generated from live SF data';

  try {
    const resp = await fetch('/api/dashboard');
    const dash = resp.ok ? await resp.json() : null;

    // SF status
    const sfOk = dash && dash.sf && !dash.sf.sfError;
    document.getElementById('sf-dot').className = sfOk ? 'sf-dot' : 'sf-dot err';
    document.getElementById('sf-status-text').textContent = sfOk ? 'Salesforce connected' : 'SF unavailable';
    if (dash && dash.sf && dash.sf.sfError) {
      document.getElementById('sf-error-banner').style.display = 'flex';
    }
    document.getElementById('sf-org').textContent = 'jimo@groupon.com';
    if (dash && dash.sf && dash.sf.fetchedAt) {
      const d = new Date(dash.sf.fetchedAt);
      document.getElementById('last-refreshed').textContent =
        'Refreshed ' + d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    }

    blurbData = buildBlurb(dash);
    const allNull = blurbData.allNull;

    // Render paragraph
    document.getElementById('standup-para').textContent = paraText(blurbData);

    // Render bullets
    const bulletsDiv = document.getElementById('standup-bullets');
    bulletsDiv.innerHTML = bulletsText(blurbData)
      .split('\n')
      .map(line => `<div>${line}</div>`)
      .join('');

    // Enable/disable copy buttons
    ['copy-para-btn', 'copy-bullets-btn', 'copy-both-btn'].forEach(id => {
      const btn = document.getElementById(id);
      if (!btn) return;
      btn.disabled = allNull;
      btn.title = allNull ? 'SF data not yet loaded' : '';
    });

  } catch (e) {
    document.getElementById('standup-para').textContent = 'Failed to load: ' + e.message;
  }
}

loadStandup();
```

- [ ] **Step 5: Verify in browser**

Navigate to `http://localhost:3000/standup`. Confirm:
- Sidebar shows Standup as active, other nav items present
- Page header shows today's date
- Both paragraph and bullets populate with live SF data
- Copy buttons work (test in browser console: click them, check clipboard)
- If SF is down, buttons are disabled with tooltip

- [ ] **Step 6: Commit**

```bash
git add server.js public/index.html public/standup.html public/app-standup.js
git commit -m "feat: standup summary page with paragraph + bullet copy"
```

---

## Task 5: Lead Scanner — Glitch Title + Twinkling Stars

**Files:**
- Modify: `public/lead-scanner.html` — glitch CSS on `.episode-title`, replace `.stars` with DOM elements

- [ ] **Step 1: Add glitch animation to `.episode-title` in `lead-scanner.html`**

Find the existing `.episode-title` CSS rule (around line 196):
```css
.episode-title{
  font-family:'Bebas Neue',sans-serif;
  font-size:58px;letter-spacing:5px;line-height:.95;
  color:#fff;position:relative;z-index:1;
  text-shadow:0 0 60px rgba(212,98,30,.2);
}
```

Add the animation and keyframes:
```css
.episode-title{
  font-family:'Bebas Neue',sans-serif;
  font-size:58px;letter-spacing:5px;line-height:.95;
  color:#fff;position:relative;z-index:1;
  text-shadow:0 0 60px rgba(212,98,30,.2);
  animation:glitch 6s infinite;
}

@keyframes glitch{
  0%,88%,100%{text-shadow:0 0 60px rgba(212,98,30,.2);transform:none}
  90%{text-shadow:-2px 0 var(--teal),2px 0 var(--orange);transform:translate(-1px,0)}
  91%{text-shadow:2px 0 var(--teal),-2px 0 var(--orange);transform:translate(1px,0)}
  92%{text-shadow:0 0 60px rgba(212,98,30,.4);transform:none}
  94%{text-shadow:-3px 0 rgba(42,136,153,.6),3px 0 rgba(212,98,30,.6);transform:translate(-1px,1px) skewX(-1deg)}
  95%{text-shadow:0 0 60px rgba(212,98,30,.2);transform:none}
}
```

- [ ] **Step 2: Replace static `.stars` with animated DOM stars**

Find the `.stars` CSS rule (around line 38):
```css
.stars{
  position:fixed;inset:0;pointer-events:none;z-index:0;
  background: radial-gradient(1px 1px at 8% 14%,...);
}
```

Replace with:
```css
.stars{
  position:fixed;inset:0;pointer-events:none;z-index:0;
}

.star{
  position:absolute;border-radius:50%;
  animation:twinkle var(--d) infinite var(--delay) ease-in-out;
}

@keyframes twinkle{
  0%,100%{opacity:var(--base);transform:scale(1)}
  50%{opacity:1;transform:scale(1.4)}
}
```

Find the `<div class="stars"></div>` in the HTML body and replace it with the full star list:

```html
<div class="stars">
  <div class="star" style="width:1px;height:1px;top:14%;left:8%;background:#fff;--d:3.2s;--delay:0s;--base:.7"></div>
  <div class="star" style="width:2px;height:2px;top:67%;left:23%;background:rgba(200,184,112,1);--d:4.1s;--delay:.8s;--base:.8"></div>
  <div class="star" style="width:1px;height:1px;top:28%;left:39%;background:#fff;--d:2.8s;--delay:1.4s;--base:.5"></div>
  <div class="star" style="width:1px;height:1px;top:81%;left:52%;background:#fff;--d:5.0s;--delay:.3s;--base:.4"></div>
  <div class="star" style="width:1px;height:1px;top:9%;left:61%;background:#fff;--d:3.6s;--delay:2.1s;--base:.6"></div>
  <div class="star" style="width:2px;height:2px;top:52%;left:74%;background:rgba(255,220,180,1);--d:4.4s;--delay:.6s;--base:.5"></div>
  <div class="star" style="width:1px;height:1px;top:33%;left:87%;background:#fff;--d:2.9s;--delay:1.7s;--base:.5"></div>
  <div class="star" style="width:1px;height:1px;top:76%;left:94%;background:#fff;--d:3.8s;--delay:.9s;--base:.4"></div>
  <div class="star" style="width:1px;height:1px;top:90%;left:16%;background:#fff;--d:4.7s;--delay:2.5s;--base:.35"></div>
  <div class="star" style="width:1px;height:1px;top:55%;left:45%;background:rgba(200,184,112,1);--d:3.3s;--delay:1.2s;--base:.4"></div>
  <div class="star" style="width:1px;height:1px;top:88%;left:69%;background:#fff;--d:5.2s;--delay:.4s;--base:.3"></div>
  <div class="star" style="width:1px;height:1px;top:42%;left:31%;background:#fff;--d:3.9s;--delay:1.9s;--base:.45"></div>
  <div class="star" style="width:1px;height:1px;top:19%;left:78%;background:#fff;--d:3.1s;--delay:.7s;--base:.55"></div>
  <div class="star" style="width:2px;height:2px;top:61%;left:12%;background:rgba(200,184,112,1);--d:4.6s;--delay:1.1s;--base:.6"></div>
  <div class="star" style="width:1px;height:1px;top:37%;left:58%;background:#fff;--d:2.7s;--delay:2.3s;--base:.4"></div>
  <div class="star" style="width:1px;height:1px;top:72%;left:83%;background:#fff;--d:4.9s;--delay:.2s;--base:.35"></div>
  <div class="star" style="width:1px;height:1px;top:5%;left:35%;background:#fff;--d:3.4s;--delay:1.6s;--base:.5"></div>
  <div class="star" style="width:1px;height:1px;top:48%;left:92%;background:#fff;--d:4.2s;--delay:.5s;--base:.3"></div>
  <div class="star" style="width:2px;height:2px;top:95%;left:50%;background:rgba(255,220,180,1);--d:3.7s;--delay:2.0s;--base:.45"></div>
  <div class="star" style="width:1px;height:1px;top:25%;left:67%;background:#fff;--d:5.1s;--delay:1.3s;--base:.4"></div>
</div>
```

- [ ] **Step 3: Verify in browser**

Open `http://localhost:3000/lead-scanner`. Stars should twinkle independently. Wait ~6 seconds for the glitch effect on "SPACE COWBOY".

- [ ] **Step 4: Commit**

```bash
git add public/lead-scanner.html
git commit -m "feat: lead scanner glitch title + twinkling starfield"
```

---

## Task 6: Lead Scanner — Typewriter Status + WANTED Glow + Bounty Shimmer + Cinematic Success

**Files:**
- Modify: `public/lead-scanner.html` — WANTED glow, bounty shimmer, success bar CSS + markup
- Modify: `public/app-lead-scanner.js` — typewriter helper replacing direct `.textContent` assignments

- [ ] **Step 1: Add WANTED glow animation to `lead-scanner.html`**

Find the `.wanted-label` rule (around line 313):
```css
.wanted-label{
  font-family:'Bebas Neue',sans-serif;font-size:30px;
  letter-spacing:12px;color:var(--orange);
  text-shadow:0 0 20px rgba(212,98,30,.5);
  margin-left:12px;
}
```

Replace with:
```css
.wanted-label{
  font-family:'Bebas Neue',sans-serif;font-size:30px;
  letter-spacing:12px;color:var(--orange);
  margin-left:12px;
  animation:poster-pulse 4s ease-in-out infinite;
}

@keyframes poster-pulse{
  0%,100%{text-shadow:0 0 20px rgba(212,98,30,.7),0 0 40px rgba(212,98,30,.3)}
  50%{text-shadow:0 0 30px rgba(212,98,30,.9),0 0 60px rgba(212,98,30,.4),0 0 80px rgba(212,98,30,.1)}
}
```

- [ ] **Step 2: Add gold shimmer to `.bounty-amount`**

Find the `.bounty-amount` rule (around line 366):
```css
.bounty-amount{font-family:'Bebas Neue',sans-serif;font-size:22px;letter-spacing:1px;color:var(--gold);text-shadow:0 0 12px rgba(200,168,64,.3)}
```

Replace with:
```css
.bounty-amount{font-family:'Bebas Neue',sans-serif;font-size:22px;letter-spacing:1px;color:var(--gold);text-shadow:0 0 16px rgba(200,168,64,.5),0 0 30px rgba(200,168,64,.2)}
```

- [ ] **Step 3: Update `.seeyou-bar` and success markup for cinematic state**

Find the `.seeyou-bar` CSS rule (around line 211) and replace:
```css
.seeyou-bar{
  background:linear-gradient(135deg,#0a0c18,#0d0f1e);
  border:1px solid rgba(42,136,153,.3);border-radius:6px;
  padding:16px 20px;
  display:flex;align-items:center;gap:14px;
  box-shadow:0 0 0 1px rgba(42,136,153,.1),0 4px 24px rgba(42,136,153,.12);
  position:relative;overflow:hidden;
  animation:success-glow 3s ease-in-out infinite;
}
.seeyou-bar::before{
  content:'';position:absolute;inset:0;
  background:linear-gradient(90deg,transparent,rgba(42,136,153,.04) 50%,transparent);
  animation:sweep 3s linear infinite;
}

@keyframes success-glow{
  0%,100%{box-shadow:0 0 0 1px rgba(42,136,153,.1),0 4px 24px rgba(42,136,153,.12)}
  50%{box-shadow:0 0 0 1px rgba(42,136,153,.25),0 4px 32px rgba(42,136,153,.25)}
}
@keyframes sweep{
  0%{transform:translateX(-100%)}
  100%{transform:translateX(100%)}
}

.seeyou-title{font-family:'Bebas Neue',sans-serif;font-size:18px;letter-spacing:3px;color:var(--teal2)}
.seeyou-sub{font-family:'Special Elite',cursive;font-size:12px;color:var(--muted);font-style:italic}
.seeyou-link{font-family:'Space Mono',monospace;font-size:10px;color:var(--teal2);text-decoration:none;margin-left:auto;letter-spacing:.04em;white-space:nowrap;border:1px solid rgba(42,136,153,.3);padding:4px 10px;border-radius:3px;position:relative;z-index:1}
.seeyou-link:hover{border-color:var(--teal2)}
```

Update the success bar HTML in the body (around line 523):
```html
<div id="success-bar" style="display:none">
  <div class="seeyou-bar">
    <div class="seeyou-icon" style="font-size:22px;position:relative;z-index:1;">🚀</div>
    <div style="position:relative;z-index:1;">
      <div class="seeyou-title">SEE YOU, SPACE COWBOY...</div>
      <div class="seeyou-sub" id="success-text">Lead transmitted to Salesforce.</div>
    </div>
    <a id="success-sf-link" class="seeyou-link" href="#" target="_blank">View in SF ↗</a>
  </div>
</div>
```

Update `app-lead-scanner.js` line ~204 — the success text is now the subtitle, not the full message:
```javascript
$('success-bar').style.display = '';
$('success-text').textContent  = `"${company}" was pushed to Salesforce.`;
$('success-sf-link').href      = sfUrl;
```

- [ ] **Step 4: Add typewriter helper to `app-lead-scanner.js`**

Add at the top of the file, after the state variables:
```javascript
// ─── Typewriter status ────────────────────────────────────────────────────────
let _typewriterTimer = null;

function typewriterStatus(text, msPerChar) {
  msPerChar = msPerChar || 30;
  if (_typewriterTimer) { clearInterval(_typewriterTimer); _typewriterTimer = null; }
  const el = $('scan-status');
  if (!el) return;
  el.textContent = '';
  let i = 0;
  _typewriterTimer = setInterval(function() {
    el.textContent += text[i];
    i++;
    if (i >= text.length) { clearInterval(_typewriterTimer); _typewriterTimer = null; }
  }, msPerChar);
}
```

Replace all `$('scan-status').textContent = '...'` assignments that happen during an active scan with `typewriterStatus('...')`. Keep the idle/error states as direct `.textContent` assignments (no animation):

In `doScan()`:
- Line 44: `$('scan-status').textContent = 'Connecting to target...'` → `typewriterStatus('Connecting to target...')`
- Line 74: `$('scan-status').textContent = \`${data.extractedCount} fields extracted...\`` → `typewriterStatus(\`${data.extractedCount} fields extracted · ${data.reviewCount} flagged for review · checking SF for dupes...\`)`

Keep error states (line 56, 81) as direct `.textContent` (errors should appear immediately, not type out).

- [ ] **Step 5: Verify in browser**

Open `http://localhost:3000/lead-scanner`. Confirm:
- WANTED text pulses with an orange glow
- Bounty amount (¥ 2,800 woolongs) has a gold shimmer
- Paste a URL and click SCAN TARGET — status line types out character by character
- After a successful push, the success bar shows the cinematic teal glow + sweep animation

- [ ] **Step 6: Commit**

```bash
git add public/lead-scanner.html public/app-lead-scanner.js
git commit -m "feat: lead scanner WANTED glow, bounty shimmer, typewriter status, cinematic success bar"
```

---

## Final: Update Standup nav in all pages

- [ ] **Step 1: Add Standup nav item to all other HTML pages**

The sidebar nav appears in: `prospector.html`, `gap-analyzer.html`, `bulk-claim.html`, `lead-scanner.html`.

For each file, find the sidebar nav section and add (between Dashboard and the next item):
```html
<a href="/standup" class="nav-item"><span class="nav-icon">📋</span> Standup</a>
```

- [ ] **Step 2: Commit**

```bash
git add public/prospector.html public/gap-analyzer.html public/bulk-claim.html public/lead-scanner.html
git commit -m "chore: add standup nav item to all sidebar pages"
```

---

## Success Criteria

- [ ] Dashboard KPI cards: colored left border + tint on all 7 cards
- [ ] Calls Today: shows `↑ N vs yesterday` after first day of caching
- [ ] Solid Calls: shows `N% rate this week` when callsWeek > 0
- [ ] Rep Activity: Justin's row shows dual gradient bars (Calls + Talk Time)
- [ ] Standup page loads at `/standup`, sidebar nav item works, both blurb formats render, Copy buttons work
- [ ] Lead Scanner: glitch fires every ~6s, stars twinkle, WANTED pulses, bounty shimmers, scan status typewriters, success bar is cinematic
- [ ] No regressions on existing pages
