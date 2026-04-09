# "Gotta Claim 'Em All" Bulk Claim Page — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a standalone Pokémon-themed `/bulk-claim` page that loads all LA house accounts, lets the user keyword-filter + checkbox-select them, and claims them all in Salesforce sequentially with a confirmation modal and live progress view.

**Architecture:** New `GET /api/la-accounts-all` endpoint in `server.js` (BillingCity-based SOQL, 5-min cache). New `GET /bulk-claim` static route. Self-contained `public/bulk-claim.html` + `public/app-bulk-claim.js` with Pokémon theme, inline CSS, no shared styles. Claiming reuses existing `POST /api/account-watch/claim`.

**Tech Stack:** Node.js/Express, Salesforce REST API (SOQL), vanilla JS, localStorage (read-only for pre-marking claimed rows)

---

## File Map

| File | Change |
|---|---|
| `server.js` | Add cache vars after LA House Accounts block; add `GET /api/la-accounts-all` route before claim handler; add `GET /bulk-claim` static route at line ~51; invalidate `laAccountsAllCache` in claim handler |
| `public/bulk-claim.html` | New file — full Pokémon-themed page with inline CSS |
| `public/app-bulk-claim.js` | New file — all page JS (fetch, filter, select, claim, progress) |

---

## Task 1: Backend — `GET /api/la-accounts-all` endpoint

**Files:**
- Modify: `server.js`

- [ ] **Step 1: Add cache vars**

In `server.js`, after the LA House Accounts cache block (search for `const LA_ACCOUNTS_CACHE_MS`), insert:

```js
// ─── LA House Accounts (All Time) ────────────────────────────────────────────
let laAccountsAllCache = null;
let laAccountsAllCacheTime = 0;
const LA_ACCOUNTS_ALL_CACHE_MS = 5 * 60 * 1000;
```

- [ ] **Step 2: Add the static route for `/bulk-claim`**

In `server.js`, after the existing static routes at ~line 51:
```js
app.get('/prospector', (req, res) => res.sendFile(path.join(__dirname, 'public', 'prospector.html')));
app.get('/gap-analyzer', (req, res) => res.sendFile(path.join(__dirname, 'public', 'gap-analyzer.html')));
```

Add:
```js
app.get('/bulk-claim', (req, res) => res.sendFile(path.join(__dirname, 'public', 'bulk-claim.html')));
```

- [ ] **Step 3: Add `GET /api/la-accounts-all` route**

Search for `// ─── POST /api/account-watch/claim` and insert the new route **immediately before** it:

```js
// ─── GET /api/la-accounts-all ─────────────────────────────────────────────────
app.get('/api/la-accounts-all', async (req, res) => {
  const now = Date.now();
  if (laAccountsAllCache && now - laAccountsAllCacheTime < LA_ACCOUNTS_ALL_CACHE_MS) {
    return res.json(laAccountsAllCache);
  }
  try {
    const creds = await getSFCreds();
    const cities = [
      'Los Angeles', 'los angeles', 'Santa Monica', 'Venice',
      'Marina del Rey', 'Marina Del Rey', 'Long Beach', 'Long beach',
      'Malibu', 'Redondo Beach', 'Manhattan Beach', 'Hermosa Beach',
      'Torrance', 'Hawthorne', 'El Segundo', 'Culver City',
      'Los Angeles Harbor', 'TORRANCE',
    ];
    const cityList = cities.map(c => `'${c}'`).join(', ');
    const soql = encodeURIComponent(
      `SELECT Id, Name, Phone, BillingCity, BillingState, Owner.Name, OwnerId, ` +
      `Previous_Account_Owner__r.Name, Acct_Owner_Change_Date__c, ` +
      `Account_Status__c, Sales_Pipeline_Stage__c ` +
      `FROM Account ` +
      `WHERE Owner.Alias LIKE '%house%' ` +
      `AND BillingState = 'CA' ` +
      `AND BillingCity IN (${cityList}) ` +
      `ORDER BY Name`
    );
    const resp = await axios.get(
      `${creds.url}/services/data/v60.0/query?q=${soql}`,
      { headers: { Authorization: `Bearer ${creds.token}` } }
    );
    const accounts = (resp.data.records || []).map(r => ({
      id:            r.Id,
      name:          r.Name,
      phone:         r.Phone || '',
      city:          r.BillingCity || '',
      prevOwner:     r.Previous_Account_Owner__r?.Name || '',
      changeDate:    r.Acct_Owner_Change_Date__c,
      status:        r.Account_Status__c || '',
      pipelineStage: r.Sales_Pipeline_Stage__c || '',
    }));
    const result = { accounts, fetchedAt: new Date().toISOString(), total: accounts.length };
    laAccountsAllCache = result;
    laAccountsAllCacheTime = now;
    res.json(result);
  } catch (e) {
    if (laAccountsAllCache) {
      return res.json({ ...laAccountsAllCache, stale: true, sfError: e.message });
    }
    res.status(503).json({ error: `SF unavailable: ${e.message}`, accounts: [], total: 0 });
  }
});
```

- [ ] **Step 4: Invalidate `laAccountsAllCache` in the claim handler**

In `server.js`, in `POST /api/account-watch/claim`, find:
```js
    // Invalidate both account watch caches so next poll reflects the change
    accountWatchCache = null;
    laAccountsCache = {};
    laAccountsCacheTime = {};
```

Replace with:
```js
    // Invalidate all account watch caches so next poll reflects the change
    accountWatchCache = null;
    laAccountsCache = {};
    laAccountsCacheTime = {};
    laAccountsAllCache = null;
```

- [ ] **Step 5: Restart server and smoke-test**

```bash
netstat -aon | grep ':3000'
# Kill existing: taskkill //F //PID <pid>
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector && node server.js &
```

Test:
```bash
curl -s "http://localhost:3000/api/la-accounts-all" > C:/Users/jimo/Desktop/CoS/temp/laha_all.json && node -e "const d=JSON.parse(require('fs').readFileSync('C:/Users/jimo/Desktop/CoS/temp/laha_all.json','utf8')); console.log('Total:', d.total, 'Fetched:', d.fetchedAt);"
```

Expected: `Total: 300+ Fetched: 2026-...` (no error key). Second call should hit cache (fast).

Also verify:
```bash
curl -I http://localhost:3000/bulk-claim
```
Expected: `HTTP/1.1 200 OK` (will 404 until bulk-claim.html exists, that's fine — just confirm the route resolves).

- [ ] **Step 6: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add server.js
git commit -m "feat: add GET /api/la-accounts-all and /bulk-claim route"
```

---

## Task 2: `bulk-claim.html` — Pokémon-themed page shell

**Files:**
- Create: `public/bulk-claim.html`

- [ ] **Step 1: Create the HTML file**

Create `C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/public/bulk-claim.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gotta Claim 'Em All — BD Hub</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { background: #1a1a2e; color: #e2e8f0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; font-size: 14px; }

/* ── Animations ── */
@keyframes spin { to { transform: rotate(360deg); } }
@keyframes pokespin { 0%{transform:rotate(0deg)} 100%{transform:rotate(360deg)} }

/* ── Top Nav ── */
.top-nav {
  background: linear-gradient(135deg, #cc0000 0%, #cc0000 50%, #1a1a1a 50%, #1a1a1a 100%);
  border-bottom: 4px solid #ffcc00;
  position: relative;
  overflow: hidden;
}
.top-nav-inner { padding: 14px 24px; display: flex; align-items: center; gap: 16px; position: relative; z-index: 2; }
.top-nav::after { content: ''; position: absolute; top: 50%; left: 0; right: 0; height: 3px; background: #1a1a1a; z-index: 1; }
.pokeball-center { width: 22px; height: 22px; background: white; border: 3px solid #1a1a1a; border-radius: 50%; position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); z-index: 3; box-shadow: 0 0 0 2px #ffcc00; }
.back-link { color: #ffcc00; font-size: 12px; font-weight: 700; text-decoration: none; z-index: 4; position: relative; }
.back-link:hover { color: #fff; }
.nav-divider { width: 1px; height: 20px; background: rgba(255,255,255,0.2); z-index: 4; position: relative; }
.nav-titles { z-index: 4; position: relative; }
.page-title { font-family: 'Press Start 2P', monospace; font-size: 14px; color: #ffcc00; text-shadow: 2px 2px 0 #1a1a1a; letter-spacing: 1px; }
.page-subtitle { font-family: 'Press Start 2P', monospace; font-size: 7px; color: rgba(255,255,255,0.7); margin-top: 5px; }
.nav-spacer { flex: 1; }
.wild-badge { background: #ffcc00; color: #1a1a1a; font-size: 11px; font-weight: 800; padding: 5px 12px; border-radius: 20px; border: 2px solid #1a1a1a; z-index: 4; position: relative; }

/* ── Page body ── */
.page { max-width: 1100px; margin: 0 auto; padding: 24px; }

/* ── Filter bar ── */
.filter-bar { background: #16213e; border: 2px solid #ffcc00; border-radius: 10px; padding: 14px 18px; margin-bottom: 14px; display: flex; align-items: center; gap: 10px; }
.filter-label { font-family: 'Press Start 2P', monospace; font-size: 9px; color: #ffcc00; white-space: nowrap; }
.filter-input { background: #0f1117; border: 2px solid #374151; border-radius: 6px; color: #e2e8f0; font-size: 14px; padding: 8px 12px; flex: 1; outline: none; }
.filter-input:focus { border-color: #ffcc00; }
.filter-input::placeholder { color: #4b5563; }
.filter-tag { background: #312e81; color: #a5b4fc; font-size: 12px; padding: 4px 10px; border-radius: 20px; border: 1px solid #4f46e5; display: flex; align-items: center; gap: 6px; cursor: pointer; white-space: nowrap; }
.filter-tag .dismiss { opacity: 0.7; font-size: 14px; line-height: 1; }

/* ── Stats row ── */
.stats-row { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; }
.stats-left { color: #9ca3af; font-size: 13px; }
.stats-left strong { color: #e2e8f0; }
.caught-counter { font-family: 'Press Start 2P', monospace; font-size: 9px; color: #ffcc00; }

/* ── Table ── */
.table-wrap { background: #16213e; border: 2px solid #2d3a5e; border-radius: 10px; overflow: hidden; }
table { width: 100%; border-collapse: collapse; }
thead { background: #0f1623; }
thead th { padding: 10px 14px; text-align: left; font-size: 9px; font-weight: 700; color: #ffcc00; text-transform: uppercase; letter-spacing: .08em; border-bottom: 2px solid #ffcc00; font-family: 'Press Start 2P', monospace; }
thead th:first-child { width: 40px; text-align: center; }
tbody tr { border-bottom: 1px solid #1e2a45; transition: background 0.1s; }
tbody tr:last-child { border-bottom: none; }
tbody tr:hover:not(.row-claimed) { background: #1e2a45; }
tbody tr.row-selected { background: #1a2a1a; border-left: 3px solid #ffcc00; }
tbody tr.row-claimed { opacity: 0.5; }
tbody td { padding: 10px 14px; }
tbody td:first-child { text-align: center; }
.acct-name { font-weight: 600; color: #e2e8f0; }
.prev-owner { font-size: 12px; color: #9ca3af; }
input[type=checkbox] { width: 16px; height: 16px; accent-color: #cc0000; cursor: pointer; }
input[type=checkbox]:disabled { cursor: default; accent-color: #4b5563; }

/* Status pills */
.pill { font-size: 10px; font-weight: 700; padding: 3px 9px; border-radius: 20px; display: inline-block; text-transform: uppercase; letter-spacing: .03em; }
.pill-normal { background: #374151; color: #d1d5db; }
.pill-caution { background: #7c4f00; color: #fcd34d; }
.pill-danger { background: #7f1d1d; color: #fca5a5; }
.pill-success { background: #14532d; color: #86efac; }
.already-yours { font-size: 11px; color: #86efac; font-weight: 600; }

/* ── Sticky selection bar ── */
.selection-bar { position: fixed; bottom: 0; left: 0; right: 0; background: linear-gradient(135deg, #cc0000, #1a1a1a); border-top: 3px solid #ffcc00; padding: 12px 32px; display: flex; align-items: center; justify-content: space-between; z-index: 100; transform: translateY(100%); transition: transform 0.2s ease; }
.selection-bar.visible { transform: translateY(0); }
.selection-info { display: flex; align-items: center; gap: 10px; }
.poke-spin { font-size: 22px; animation: pokespin 2s linear infinite; display: inline-block; }
.selection-text { font-family: 'Press Start 2P', monospace; font-size: 9px; color: #ffcc00; line-height: 2; }
.selection-text span { color: #fff; font-size: 14px; }
.btn-release { background: none; border: 2px solid #4b5563; color: #9ca3af; font-size: 12px; padding: 8px 16px; border-radius: 6px; cursor: pointer; }
.btn-claim-all { background: #ffcc00; color: #1a1a1a; font-size: 10px; font-weight: 900; padding: 11px 22px; border-radius: 6px; border: 2px solid #1a1a1a; cursor: pointer; font-family: 'Press Start 2P', monospace; box-shadow: 3px 3px 0 #1a1a1a; }
.btn-claim-all:hover { transform: translate(-1px,-1px); box-shadow: 4px 4px 0 #1a1a1a; }

/* ── Modal ── */
.modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.85); align-items: center; justify-content: center; z-index: 200; display: none; }
.modal-overlay.open { display: flex; }
.modal { background: #16213e; border: 3px solid #ffcc00; border-radius: 16px; padding: 32px 36px; max-width: 460px; width: 100%; text-align: center; box-shadow: 0 0 40px rgba(255,204,0,0.2); }
.modal-ball { font-size: 48px; margin-bottom: 14px; }
.modal-title { font-family: 'Press Start 2P', monospace; font-size: 12px; color: #ffcc00; margin-bottom: 14px; line-height: 1.7; }
.modal-body { color: #9ca3af; font-size: 14px; line-height: 1.7; margin-bottom: 26px; }
.modal-body strong { color: #ffcc00; }
.modal-warning { color: #f87171; font-size: 12px; margin-top: 10px; }
.modal-actions { display: flex; gap: 12px; justify-content: center; }
.btn-runaway { background: none; border: 2px solid #4b5563; color: #9ca3af; padding: 10px 22px; border-radius: 8px; font-size: 13px; cursor: pointer; }
.btn-catch { background: #cc0000; color: #ffcc00; border: 2px solid #ffcc00; padding: 10px 18px; border-radius: 8px; font-size: 9px; font-weight: 900; cursor: pointer; font-family: 'Press Start 2P', monospace; box-shadow: 3px 3px 0 #ffcc00; }

/* ── Progress view ── */
#progress-view { display: none; }
.progress-header { font-family: 'Press Start 2P', monospace; font-size: 11px; color: #ffcc00; margin-bottom: 16px; padding: 16px; background: #16213e; border: 2px solid #2d3a5e; border-radius: 10px; text-align: center; }
.progress-list { background: #16213e; border: 2px solid #2d3a5e; border-radius: 10px; max-height: 400px; overflow-y: auto; }
.progress-item { padding: 10px 16px; border-bottom: 1px solid #1e2a45; display: flex; align-items: center; gap: 10px; font-size: 13px; }
.progress-item:last-child { border-bottom: none; }
.p-ok { color: #86efac; font-weight: 700; }
.p-err { color: #f87171; font-weight: 700; }
.p-pending { color: #9ca3af; }
.progress-summary { margin-top: 16px; padding: 16px; background: #16213e; border: 2px solid #2d3a5e; border-radius: 10px; text-align: center; font-family: 'Press Start 2P', monospace; font-size: 10px; color: #ffcc00; display: none; }
.btn-retry { background: #7f1d1d; color: #fca5a5; border: 1px solid #f87171; padding: 6px 14px; border-radius: 6px; font-size: 11px; cursor: pointer; margin-top: 12px; }
.btn-back { display: inline-block; margin-top: 14px; color: #ffcc00; font-family: 'Press Start 2P', monospace; font-size: 9px; text-decoration: underline; cursor: pointer; background: none; border: none; }

/* ── Empty / error states ── */
.state-box { padding: 60px 20px; text-align: center; }
.state-box .icon { font-size: 48px; margin-bottom: 16px; }
.state-box p { color: #9ca3af; font-size: 14px; margin-bottom: 8px; }
.state-box .pixel-text { font-family: 'Press Start 2P', monospace; font-size: 10px; color: #ffcc00; line-height: 2; }
.btn-retry-load { background: #ffcc00; color: #1a1a1a; border: 2px solid #1a1a1a; padding: 10px 20px; border-radius: 6px; font-weight: 800; font-size: 13px; cursor: pointer; margin-top: 12px; }
.error-banner { background: #7f1d1d; border: 1px solid #f87171; color: #fca5a5; padding: 12px 16px; border-radius: 8px; margin-bottom: 14px; display: none; font-size: 13px; }

.page-pad { height: 80px; }
</style>
</head>
<body>

<!-- Top Nav -->
<div class="top-nav">
  <div class="pokeball-center"></div>
  <div class="top-nav-inner">
    <a class="back-link" href="/">← Dashboard</a>
    <div class="nav-divider"></div>
    <div class="nav-titles">
      <div class="page-title">Gotta Claim 'Em All</div>
      <div class="page-subtitle">LA House Accounts · Bulk Claimer</div>
    </div>
    <div class="nav-spacer"></div>
    <div class="wild-badge" id="wild-badge">⚪ Loading...</div>
  </div>
</div>

<div class="page">
  <!-- Error banner -->
  <div class="error-banner" id="error-banner"></div>

  <!-- Loading state -->
  <div id="loading-view" class="state-box">
    <div class="icon">⚪</div>
    <div class="pixel-text">Loading Pokédex…</div>
  </div>

  <!-- Main view (filter + table) -->
  <div id="main-view" style="display:none">
    <div class="filter-bar">
      <span class="filter-label">Pokédex</span>
      <input type="text" class="filter-input" id="filter-input" placeholder="search by name (e.g. surf, kayak, dive, sail…)" />
      <div class="filter-tag" id="filter-tag" style="display:none">
        <span id="filter-tag-text"></span>
        <span class="dismiss" onclick="clearFilter()">×</span>
      </div>
    </div>

    <div class="stats-row">
      <div class="stats-left">
        Showing <strong id="showing-count">0</strong> accounts
        · <strong id="selected-count" style="color:#ffcc00">0 selected</strong>
      </div>
      <div class="caught-counter" id="caught-counter">⚪ 0 caught</div>
    </div>

    <!-- All-claimed empty state (shown instead of table when nothing is claimable) -->
    <div id="all-claimed-view" class="state-box" style="display:none">
      <div class="icon">🏆</div>
      <div class="pixel-text">You caught 'em all!</div>
      <p style="margin-top:12px">No unclaimed accounts left in the Pokédex.</p>
    </div>

    <div class="table-wrap" id="table-wrap">
      <table>
        <thead>
          <tr>
            <th><input type="checkbox" id="select-all-cb" onchange="onSelectAllChange()" /></th>
            <th>Account</th>
            <th>City</th>
            <th>Prev. Trainer</th>
            <th>Status</th>
            <th></th>
          </tr>
        </thead>
        <tbody id="accounts-tbody"></tbody>
      </table>
    </div>
  </div>

  <!-- Progress view -->
  <div id="progress-view">
    <div class="progress-header" id="progress-header">Catching 0 of 0…</div>
    <div class="progress-list" id="progress-list"></div>
    <div class="progress-summary" id="progress-summary"></div>
  </div>

  <div class="page-pad"></div>
</div>

<!-- Sticky selection bar -->
<div class="selection-bar" id="selection-bar">
  <div class="selection-info">
    <span class="poke-spin">⚪</span>
    <div class="selection-text"><span id="bar-count">0</span> accounts selected<br>ready to catch</div>
  </div>
  <div style="display:flex;gap:10px;align-items:center">
    <button class="btn-release" onclick="releaseAll()">Release all</button>
    <button class="btn-claim-all" onclick="openModal()">⚡ CLAIM 'EM ALL</button>
  </div>
</div>

<!-- Confirmation modal -->
<div class="modal-overlay" id="modal-overlay">
  <div class="modal">
    <div class="modal-ball">⚪</div>
    <div class="modal-title" id="modal-title">A wild X accounts<br>appeared!</div>
    <div class="modal-body">
      You're about to claim <strong id="modal-count">X</strong> Salesforce accounts
      and assign them to yourself as owner.
      <div class="modal-warning">⚠️ This cannot be undone in bulk.</div>
    </div>
    <div class="modal-actions">
      <button class="btn-runaway" onclick="closeModal()">Run away</button>
      <button class="btn-catch" onclick="startClaiming()">⚡ CATCH!</button>
    </div>
  </div>
</div>

<script src="app-bulk-claim.js"></script>
</body>
</html>
```

- [ ] **Step 2: Verify file created**

```bash
ls "C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/public/bulk-claim.html"
```

- [ ] **Step 3: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/bulk-claim.html
git commit -m "feat: add bulk-claim.html Pokemon-themed page shell"
```

---

## Task 3: `app-bulk-claim.js` — all page JavaScript

**Files:**
- Create: `public/app-bulk-claim.js`

- [ ] **Step 1: Create the JS file**

Create `C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/public/app-bulk-claim.js`:

```js
// ─── State ────────────────────────────────────────────────────────────────────
let allAccounts      = [];   // full dataset from server
let filteredAccounts = [];   // after keyword filter
let selectedIds      = new Set();
let claimedIds       = new Set(); // pre-populated from localStorage
let sessionCaught    = 0;
let currentFilter    = '';

// ─── Init ─────────────────────────────────────────────────────────────────────
function loadClaimedFromStorage() {
  try {
    const laha = JSON.parse(localStorage.getItem('laha-claimed') || '[]');
    const aw   = JSON.parse(localStorage.getItem('aw-claimed') || '[]');
    [...laha, ...aw].forEach(a => { if (a.id) claimedIds.add(a.id); });
  } catch(e) {}
}

async function init() {
  loadClaimedFromStorage();
  await fetchAccounts();
}

async function fetchAccounts() {
  document.getElementById('loading-view').style.display = '';
  document.getElementById('main-view').style.display = 'none';
  document.getElementById('error-banner').style.display = 'none';

  try {
    const resp = await fetch('/api/la-accounts-all');
    if (!resp.ok) throw new Error('HTTP ' + resp.status);
    const data = await resp.json();
    if (data.stale) {
      showErrorBanner('SF data may be stale: ' + (data.sfError || 'unknown error'));
    }
    allAccounts = data.accounts || [];
    document.getElementById('wild-badge').textContent = `⚪ ${allAccounts.length} in the wild`;
    document.getElementById('loading-view').style.display = 'none';
    document.getElementById('main-view').style.display = '';
    applyFilter(currentFilter);
  } catch(e) {
    document.getElementById('loading-view').style.display = 'none';
    showErrorBanner('Could not load accounts: ' + e.message, true);
  }
}

function showErrorBanner(msg, showRetry = false) {
  const el = document.getElementById('error-banner');
  el.style.display = '';
  el.innerHTML = '⚠️ ' + escHtml(msg) +
    (showRetry ? ' <button class="btn-retry-load" onclick="fetchAccounts()" style="margin-left:12px;padding:4px 10px;font-size:12px">Retry</button>' : '');
}

// ─── Filter ───────────────────────────────────────────────────────────────────
document.addEventListener('DOMContentLoaded', () => {
  document.getElementById('filter-input').addEventListener('input', e => {
    applyFilter(e.target.value);
  });
  init();
});

function applyFilter(keyword) {
  currentFilter = keyword.trim();
  const tag = document.getElementById('filter-tag');
  const tagText = document.getElementById('filter-tag-text');

  if (currentFilter) {
    tag.style.display = 'flex';
    tagText.textContent = currentFilter;
  } else {
    tag.style.display = 'none';
  }

  const lower = currentFilter.toLowerCase();
  filteredAccounts = currentFilter
    ? allAccounts.filter(a => a.name.toLowerCase().includes(lower))
    : allAccounts.slice();

  renderTable();
}

function clearFilter() {
  document.getElementById('filter-input').value = '';
  applyFilter('');
}

// ─── Render ───────────────────────────────────────────────────────────────────
function statusPill(status) {
  const s = status.toLowerCase();
  let cls = 'pill-normal';
  if (s.includes('do not run') || s.includes('banned') || s.includes('fraud')) cls = 'pill-danger';
  else if (s.includes('hold') || s.includes('resting') || s.includes('low capacity')) cls = 'pill-caution';
  else if (s.includes('lacks a sales rep')) cls = 'pill-normal';
  return `<span class="pill ${cls}">${escHtml(status || 'Unknown')}</span>`;
}

function renderTable() {
  const tbody = document.getElementById('accounts-tbody');
  const tableWrap = document.getElementById('table-wrap');
  const allClaimedView = document.getElementById('all-claimed-view');

  // Check if ALL filterable accounts are already claimed
  const claimable = filteredAccounts.filter(a => !claimedIds.has(a.id));
  if (filteredAccounts.length > 0 && claimable.length === 0 && !currentFilter) {
    tableWrap.style.display = 'none';
    allClaimedView.style.display = '';
    updateStats();
    return;
  }
  tableWrap.style.display = '';
  allClaimedView.style.display = 'none';

  if (filteredAccounts.length === 0) {
    tbody.innerHTML = `<tr><td colspan="6">
      <div class="state-box" style="padding:40px 20px">
        <div class="icon">🔍</div>
        <div class="pixel-text">No Pokémon found<br>for "${escHtml(currentFilter)}"</div>
      </div>
    </td></tr>`;
    updateStats();
    updateSelectAll();
    return;
  }

  tbody.innerHTML = filteredAccounts.map(a => {
    const isClaimed  = claimedIds.has(a.id);
    const isSelected = selectedIds.has(a.id);
    const rowClass   = isClaimed ? 'row-claimed' : (isSelected ? 'row-selected' : '');
    const cb = isClaimed
      ? `<input type="checkbox" disabled />`
      : `<input type="checkbox" ${isSelected ? 'checked' : ''} onchange="onRowCheck('${escHtml(a.id)}', this.checked)" />`;
    const action = isClaimed
      ? `<span class="already-yours">✓ Already yours</span>`
      : '';
    return `<tr class="${rowClass}" data-id="${escHtml(a.id)}">
      <td>${cb}</td>
      <td><div class="acct-name">${escHtml(a.name)}</div></td>
      <td style="font-size:12px;color:#9ca3af">${escHtml(a.city)}</td>
      <td class="prev-owner">${escHtml(a.prevOwner)}</td>
      <td>${statusPill(a.status)}</td>
      <td>${action}</td>
    </tr>`;
  }).join('');

  updateStats();
  updateSelectAll();
  updateSelectionBar();
}

function updateStats() {
  document.getElementById('showing-count').textContent = filteredAccounts.length;
  const selectable = filteredAccounts.filter(a => !claimedIds.has(a.id));
  const sel = selectable.filter(a => selectedIds.has(a.id)).length;
  document.getElementById('selected-count').textContent = sel + ' selected';
  document.getElementById('caught-counter').textContent = `⚪ ${sessionCaught} caught`;
}

function updateSelectAll() {
  const cb = document.getElementById('select-all-cb');
  const selectable = filteredAccounts.filter(a => !claimedIds.has(a.id));
  const selected = selectable.filter(a => selectedIds.has(a.id));
  if (selected.length === 0) {
    cb.checked = false;
    cb.indeterminate = false;
  } else if (selected.length === selectable.length) {
    cb.checked = true;
    cb.indeterminate = false;
  } else {
    cb.checked = false;
    cb.indeterminate = true;
  }
}

function updateSelectionBar() {
  const bar = document.getElementById('selection-bar');
  const count = selectedIds.size;
  document.getElementById('bar-count').textContent = count;
  if (count > 0) bar.classList.add('visible');
  else bar.classList.remove('visible');
}

// ─── Selection ────────────────────────────────────────────────────────────────
function onRowCheck(id, checked) {
  if (checked) selectedIds.add(id);
  else selectedIds.delete(id);
  const row = document.querySelector(`tr[data-id="${id}"]`);
  if (row) row.className = checked ? 'row-selected' : '';
  updateStats();
  updateSelectAll();
  updateSelectionBar();
}

function onSelectAllChange() {
  const cb = document.getElementById('select-all-cb');
  const selectable = filteredAccounts.filter(a => !claimedIds.has(a.id));
  if (cb.checked) {
    selectable.forEach(a => selectedIds.add(a.id));
  } else {
    selectable.forEach(a => selectedIds.delete(a.id));
  }
  renderTable();
}

function releaseAll() {
  selectedIds.clear();
  renderTable();
}

// ─── Modal ────────────────────────────────────────────────────────────────────
function openModal() {
  const count = selectedIds.size;
  document.getElementById('modal-title').innerHTML =
    `A wild <strong style="color:#fff">${count}</strong> account${count !== 1 ? 's' : ''}<br>appeared!`;
  document.getElementById('modal-count').textContent = count;
  document.getElementById('modal-overlay').classList.add('open');
}

function closeModal() {
  document.getElementById('modal-overlay').classList.remove('open');
}

// ─── Claiming ─────────────────────────────────────────────────────────────────
async function startClaiming() {
  closeModal();
  const ids = [...selectedIds];
  if (!ids.length) return;

  // Switch to progress view
  document.getElementById('main-view').style.display = 'none';
  document.getElementById('selection-bar').classList.remove('visible');
  const progressView = document.getElementById('progress-view');
  progressView.style.display = '';

  const header   = document.getElementById('progress-header');
  const list     = document.getElementById('progress-list');
  const summary  = document.getElementById('progress-summary');
  list.innerHTML = '';
  summary.style.display = 'none';

  // Build item map for quick lookup
  const accountMap = Object.fromEntries(allAccounts.map(a => [a.id, a]));

  // Add pending rows
  ids.forEach(id => {
    const a = accountMap[id];
    list.innerHTML += `<div class="progress-item" id="prog-${escHtml(id)}">
      <span class="p-pending">⏳</span>
      <span>${escHtml(a?.name || id)}</span>
    </div>`;
  });

  let caught = 0;
  let failed = [];

  for (let i = 0; i < ids.length; i++) {
    const id = ids[i];
    const a  = accountMap[id];
    header.textContent = `Catching ${i + 1} of ${ids.length}…`;

    const itemEl = document.getElementById(`prog-${id}`);
    try {
      const resp = await fetch('/api/account-watch/claim', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ accountId: id }),
      });
      const data = await resp.json();
      if (data.success) {
        caught++;
        sessionCaught++;
        claimedIds.add(id);
        selectedIds.delete(id);
        if (itemEl) itemEl.innerHTML = `<span class="p-ok">✓</span><span>${escHtml(a?.name || id)}</span>`;
        // Scroll to bottom to show progress
        list.scrollTop = list.scrollHeight;
      } else {
        throw new Error(data.error || 'unknown error');
      }
    } catch(e) {
      failed.push(id);
      if (itemEl) itemEl.innerHTML = `<span class="p-err">✗</span><span>${escHtml(a?.name || id)}</span><span style="font-size:11px;color:#9ca3af;margin-left:6px">— ${escHtml(e.message)}</span>`;
    }
  }

  // Summary
  header.textContent = `Done!`;
  summary.style.display = '';
  summary.innerHTML = `Caught ${caught} · Failed ${failed.length}` +
    (failed.length > 0
      ? `<br><button class="btn-retry" onclick="retryFailed(${JSON.stringify(failed).replace(/"/g, '&quot;')})">⚡ Retry ${failed.length} failed</button>`
      : '') +
    `<br><button class="btn-back" onclick="window.location.reload()">← Back to Pokédex</button>`;
}

async function retryFailed(failedIds) {
  const accountMap = Object.fromEntries(allAccounts.map(a => [a.id, a]));
  let caught = 0;

  for (const id of failedIds) {
    const a = accountMap[id];
    const itemEl = document.getElementById(`prog-${id}`);
    try {
      const resp = await fetch('/api/account-watch/claim', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ accountId: id }),
      });
      const data = await resp.json();
      if (data.success) {
        caught++;
        sessionCaught++;
        claimedIds.add(id);
        if (itemEl) itemEl.innerHTML = `<span class="p-ok">✓</span><span>${escHtml(a?.name || id)}</span>`;
      } else {
        throw new Error(data.error || 'unknown error');
      }
    } catch(e) {
      if (itemEl) itemEl.innerHTML = `<span class="p-err">✗</span><span>${escHtml(a?.name || id)}</span><span style="font-size:11px;color:#9ca3af;margin-left:6px">— ${escHtml(e.message)}</span>`;
    }
  }

  // Update summary
  const summary = document.getElementById('progress-summary');
  summary.innerHTML = `Retry complete · Caught ${caught} more` +
    `<br><button class="btn-back" onclick="window.location.reload()">← Back to Pokédex</button>`;
}

// ─── Utilities ────────────────────────────────────────────────────────────────
function escHtml(s) {
  if (!s) return '';
  return String(s)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}
```

- [ ] **Step 2: Verify in browser**

Make sure the server is running, then open `http://localhost:3000/bulk-claim`. Confirm:
- Page loads with Pokémon theme, pixel font title
- Table populates with LA house accounts
- Keyword filter works (type "surf" → rows filter client-side)
- Checkboxes work — selecting rows shows sticky selection bar
- Select All / deselect All works with indeterminate state
- "Release all" clears selections
- "⚡ CLAIM 'EM ALL" opens modal with correct count
- "Run away" closes modal
- No JS console errors

Note: To test actual claiming, you'd need to claim a real account — verify the modal says "This cannot be undone in bulk" and the CATCH button fires sequential requests.

- [ ] **Step 3: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/app-bulk-claim.js
git commit -m "feat: add app-bulk-claim.js (filter, select, claim, progress)"
```

---

## Task 4: Final verification

- [ ] **Step 1: Full end-to-end smoke test**

```bash
# Confirm server running
curl -s "http://localhost:3000/api/la-accounts-all" | node -e "
const d=JSON.parse(require('fs').readFileSync('C:/Users/jimo/Desktop/CoS/temp/laha.json','utf8'));
console.log('total:', d.total, 'stale:', !!d.stale);
"
# Simpler approach:
curl -s "http://localhost:3000/api/la-accounts-all" > C:/Users/jimo/Desktop/CoS/temp/laha_all.json
node -e "const d=JSON.parse(require('fs').readFileSync('C:/Users/jimo/Desktop/CoS/temp/laha_all.json','utf8')); console.log('total:', d.total, 'first:', d.accounts[0]?.name);"
```

Expected: `total: 300+ first: <some account name>`

- [ ] **Step 2: Confirm `/bulk-claim` page loads**

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/bulk-claim
```
Expected: `200`

- [ ] **Step 3: Confirm no regressions**

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/account-watch
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/la-accounts?days=1
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/
```
All expected: `200`

- [ ] **Step 4: Confirm all 3 feature commits present**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git log --oneline -5
```

Expected commits:
- `feat: add app-bulk-claim.js (filter, select, claim, progress)`
- `feat: add bulk-claim.html Pokemon-themed page shell`
- `feat: add GET /api/la-accounts-all and /bulk-claim route`
