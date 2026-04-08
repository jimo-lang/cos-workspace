# LA House Accounts Card Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a new "LA House Accounts" card below The Drop that shows all LA division accounts reassigned to house queues, regardless of which rep previously owned them.

**Architecture:** New `GET /api/la-accounts?days=N` endpoint in `server.js` with its own cache vars and a SOQL query scoped to `Division__r.Name = 'Los Angeles'` + house queue owner filter. Frontend in `app-hub.js` mirrors The Drop's poll/render/claim pattern with `laha`-prefixed functions and no sound/notifications. Card HTML inserted in `index.html` directly below The Drop card.

**Tech Stack:** Node.js/Express, Salesforce REST API (SOQL), vanilla JS, localStorage

---

## File Map

| File | Change |
|---|---|
| `server.js` | Add cache vars (~line 66), new `GET /api/la-accounts` route (~after line 585), invalidate `laAccountsCache` in claim handler (~line 604) |
| `public/index.html` | Insert LA House Accounts card HTML below `#account-watch-card` (~line 124) |
| `public/app-hub.js` | Add `laha*` section after `initAccountWatch` (~line 724), add `lahaInit()` call in page init |
| `public/shared.css` | No changes expected — reuses existing `.aw-*`, `.btn-claim`, `.data-table` classes |

---

## Task 1: Add server-side cache vars and `GET /api/la-accounts` endpoint

**Files:**
- Modify: `server.js` (around line 64–66 for cache vars; after line 585 for the new route)

- [ ] **Step 1: Add cache vars after the Leads History cache vars block**

In `server.js`, after the Leads History cache block (search for `// ─── Leads History Cache` — currently around line 68–70):
```js
// ─── Leads History Cache ──────────────────────────────────────────────────────
let leadsHistoryCache = {}; // { [days]: { data: [], ts: number } }
const LEADS_HISTORY_CACHE_MS = 2 * 60 * 1000;
```

Insert after that block:
```js
// ─── LA House Accounts ────────────────────────────────────────────────────────
let laAccountsCache = {};          // keyed by days value: { 1: {...}, 3: {...}, 7: {...} }
let laAccountsCacheTime = {};      // keyed by days value
const LA_ACCOUNTS_CACHE_MS = 2 * 60 * 1000;
```

- [ ] **Step 2: Add the new route before the claim handler**

Search `server.js` for the comment anchor `// ─── POST /api/account-watch/claim` and insert the new route block **immediately before** that line:

```js
// ─── GET /api/la-accounts ─────────────────────────────────────────────────────
app.get('/api/la-accounts', async (req, res) => {
  const days = parseInt(req.query.days ?? '1', 10);
  if (![1, 3, 7].includes(days)) {
    return res.status(400).json({ error: 'days must be 1, 3, or 7', accounts: [] });
  }
  const now = Date.now();
  if (laAccountsCache[days] && now - (laAccountsCacheTime[days] || 0) < LA_ACCOUNTS_CACHE_MS) {
    return res.json(laAccountsCache[days]);
  }
  try {
    const creds = await getSFCreds();
    const cutoff = new Date();
    cutoff.setDate(cutoff.getDate() - (days - 1));
    const cutoffDate = cutoff.toISOString().slice(0, 10);
    const soql = encodeURIComponent(
      `SELECT Id, Name, Phone, Owner.Name, OwnerId, Previous_Account_Owner__r.Name, ` +
      `Acct_Owner_Change_Date__c, Account_Status__c, Sales_Pipeline_Stage__c, Division__r.Name ` +
      `FROM Account ` +
      `WHERE Division__r.Name = 'Los Angeles' ` +
      `AND Acct_Owner_Change_Date__c >= ${cutoffDate} ` +
      `AND Owner.Alias LIKE '%house%' ` +
      `ORDER BY Acct_Owner_Change_Date__c DESC`
    );
    const resp = await axios.get(
      `${creds.url}/services/data/v60.0/query?q=${soql}`,
      { headers: { Authorization: `Bearer ${creds.token}` } }
    );
    const accounts = (resp.data.records || []).map(r => ({
      id:            r.Id,
      name:          r.Name,
      phone:         r.Phone || '',
      ownerName:     r.Owner?.Name || 'Unassigned',
      ownerId:       r.OwnerId,
      prevOwner:     r.Previous_Account_Owner__r?.Name || '',
      changeDate:    r.Acct_Owner_Change_Date__c,
      status:        r.Account_Status__c || '',
      pipelineStage: r.Sales_Pipeline_Stage__c || '',
      division:      r.Division__r?.Name || '',
    }));
    const result = { accounts, fetchedAt: new Date().toISOString() };
    laAccountsCache[days] = result;
    laAccountsCacheTime[days] = now;
    res.json(result);
  } catch (e) {
    if (laAccountsCache[days]) {
      return res.json({ ...laAccountsCache[days], stale: true, sfError: e.message });
    }
    res.status(503).json({ error: `SF unavailable: ${e.message}`, accounts: [] });
  }
});
```

- [ ] **Step 3: Invalidate laAccountsCache in the claim handler**

In `server.js`, in `POST /api/account-watch/claim`, find this line (~line 604):
```js
    // Invalidate account watch cache so next poll reflects the change
    accountWatchCache = null;
```

Replace with:
```js
    // Invalidate both account watch caches so next poll reflects the change
    accountWatchCache = null;
    laAccountsCache = {};
    laAccountsCacheTime = {};
```

- [ ] **Step 4: Smoke-test the endpoint**

Start the server (or restart if running):
```bash
netstat -aon | grep ':3000'
# Kill existing: taskkill //F //PID <pid>
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector && node server.js &
```

Test with curl or browser:
```
http://localhost:3000/api/la-accounts?days=1
http://localhost:3000/api/la-accounts?days=3
```

Expected: `{ accounts: [...], fetchedAt: "..." }` — array may be empty but should not error.

Also test bad param:
```
http://localhost:3000/api/la-accounts?days=5
```
Expected: `{ "error": "days must be 1, 3, or 7", "accounts": [] }` with HTTP 400.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add server.js
git commit -m "feat: add GET /api/la-accounts endpoint with per-days cache"
```

---

## Task 2: Add LA House Accounts card HTML

**Files:**
- Modify: `public/index.html` (after `#account-watch-card`, around line 124)

- [ ] **Step 1: Insert card HTML below The Drop card**

In `public/index.html`, after the closing `</div>` of `#account-watch-card` (the `<!-- The Drop -->` section, around line 124), insert:

```html
      <!-- LA House Accounts -->
      <div class="card" style="margin-bottom:14px" id="laha-card">
        <div class="card-header">
          <div>
            <div class="card-title" id="laha-title">LA House Accounts</div>
            <div style="margin-top:5px" id="laha-rep-pills"></div>
            <div id="laha-controls" style="margin-top:8px"></div>
          </div>
          <div class="aw-timestamp" id="laha-timestamp"></div>
        </div>
        <div class="card-body" style="padding-top:12px">
          <div id="laha-body">
            <div class="state-box" style="padding:20px"><div class="spinner"></div></div>
          </div>
          <div id="laha-claimed-wrap"></div>
        </div>
      </div>
```

- [ ] **Step 2: Verify HTML structure in browser**

Load `http://localhost:3000`. Confirm:
- "LA House Accounts" card appears below The Drop
- Shows spinner on load (JS not wired yet — that's Task 3)
- No visual regressions on The Drop or other cards

- [ ] **Step 3: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/index.html
git commit -m "feat: add LA House Accounts card HTML"
```

---

## Task 3: Add `laha*` JavaScript functions

**Files:**
- Modify: `public/app-hub.js` (after `initAccountWatch` function, around line 724)

- [ ] **Step 1: Add the laha section to app-hub.js**

After the closing `}` of `initAccountWatch` (around line 724), insert the entire `laha` block:

```js
// ─── LA House Accounts ────────────────────────────────────────────────────────
const LAHA_POLL_MS = 2 * 60 * 1000;
const LAHA_SF_BASE = 'https://groupon-dev.lightning.force.com';

let lahaSeenIds         = new Set();
let lahaNewIds          = new Set();
let lahaClaimedIds      = new Set();
let lahaClaimedData     = [];
let lahaCurrentAccounts = [];
let lahaIsStale         = false;
let lahaFetchedAt       = null;
let lahaWindowDays      = 1;
let lahaRepFilter       = null;

function lahaLoadPrefs() {
  lahaWindowDays = parseInt(localStorage.getItem('laha-window') || '1', 10);
  lahaRepFilter  = localStorage.getItem('laha-rep-filter') || null;
}

function lahaLoadClaimed() {
  try {
    const stored = JSON.parse(localStorage.getItem('laha-claimed') || '[]');
    lahaClaimedData = stored;
    stored.forEach(a => lahaClaimedIds.add(a.id));
  } catch(e) { lahaClaimedData = []; }
}

function lahaSaveClaimed() {
  localStorage.setItem('laha-claimed', JSON.stringify(lahaClaimedData));
}

function lahaClearClaimed() {
  lahaClaimedData = [];
  lahaClaimedIds.clear();
  lahaSaveClaimed();
  lahaRenderClaimed();
  lahaRenderAccounts(lahaCurrentAccounts);
}

function lahaSetWindow(days) {
  lahaWindowDays = days;
  localStorage.setItem('laha-window', days);
  // Reset seen baseline on window change — don't badge historical accounts
  lahaSeenIds = new Set(lahaCurrentAccounts.map(a => a.id));
  lahaNewIds.clear();
  lahaRenderControls();
  lahaPoll(false);
}

function lahaSetRepFilter(rep) {
  lahaRepFilter = lahaRepFilter === rep ? null : rep;
  localStorage.setItem('laha-rep-filter', lahaRepFilter || '');
  lahaRenderRepPills();
  lahaRenderAccounts(lahaCurrentAccounts);
}

function lahaFilterAccounts(accounts) {
  let out = accounts;
  if (lahaWindowDays < 7) {
    const cutoff = new Date();
    cutoff.setDate(cutoff.getDate() - (lahaWindowDays - 1));
    const cutoffStr = cutoff.toISOString().slice(0, 10);
    out = out.filter(a => a.changeDate >= cutoffStr);
  }
  if (lahaRepFilter) {
    out = out.filter(a => a.prevOwner === lahaRepFilter);
  }
  return out;
}

function lahaFmtTime(iso) {
  if (!iso) return '';
  const diff = Math.round((Date.now() - new Date(iso).getTime()) / 60000);
  if (diff < 1) return 'Updated just now';
  return 'Updated ' + diff + ' min ago';
}

function lahaUpdateTitle() {
  const count = lahaNewIds.size;
  const badge = count > 0
    ? ` <span class="row-new-badge">${count} new <button onclick="lahaDismissNew()" style="background:none;border:none;color:inherit;cursor:pointer;font-size:12px;padding:0 0 0 3px;line-height:1">×</button></span>`
    : '';
  document.getElementById('laha-title').innerHTML = 'LA House Accounts' + badge;
  const ts = document.getElementById('laha-timestamp');
  if (ts) {
    ts.className = 'aw-timestamp' + (lahaIsStale ? ' stale' : '');
    ts.textContent = lahaFmtTime(lahaFetchedAt) + (lahaIsStale ? ' (stale)' : '');
  }
}

function lahaDismissNew() {
  lahaNewIds.clear();
  document.querySelectorAll('#laha-body .row-new').forEach(r => r.classList.remove('row-new'));
  lahaUpdateTitle();
}

function lahaRenderControls() {
  const el = document.getElementById('laha-controls');
  if (!el) return;
  const w = lahaWindowDays;
  el.innerHTML = `
    <div style="display:flex;align-items:center;gap:6px;flex-wrap:wrap">
      <div class="aw-ctrl-group">
        <button class="aw-ctrl-btn${w===1?' active':''}" onclick="lahaSetWindow(1)">Today</button>
        <button class="aw-ctrl-btn${w===3?' active':''}" onclick="lahaSetWindow(3)">3 Days</button>
        <button class="aw-ctrl-btn${w===7?' active':''}" onclick="lahaSetWindow(7)">7 Days</button>
      </div>
    </div>`;
}

function lahaRenderRepPills() {
  const el = document.getElementById('laha-rep-pills');
  if (!el) return;
  // Build unique rep list from current accounts
  const reps = [...new Set(lahaCurrentAccounts.map(a => a.prevOwner).filter(Boolean))].sort();
  if (!reps.length) { el.innerHTML = ''; return; }
  el.innerHTML = reps.map(r =>
    `<button class="aw-rep-pill${lahaRepFilter===r?' active':''}" onclick="lahaSetRepFilter('${escHtml(r)}')" title="Filter by ${escHtml(r)}">${escHtml(r)}</button>`
  ).join('');
}

function lahaRenderAccounts(accounts) {
  const body = document.getElementById('laha-body');
  if (!body) return;

  accounts = lahaFilterAccounts(accounts || []);

  if (!accounts.length) {
    body.innerHTML = `
      <div class="state-box" style="padding:28px">
        <div class="icon">🏙️</div>
        <p>No accounts in the LA house queue</p>
      </div>`;
    return;
  }

  const rows = accounts.map(a => {
    const isNew     = lahaNewIds.has(a.id);
    const isClaimed = lahaClaimedIds.has(a.id);
    const sfUrl     = `${LAHA_SF_BASE}/lightning/r/Account/${a.id}/view`;
    const action = isClaimed
      ? `<span class="aw-claimed">✓ Owned by you</span>`
      : `<button class="btn-claim" onclick="lahaClaim('${escHtml(a.id)}', this)">Claim</button>`;
    return `
      <tr class="${isNew ? 'row-new' : ''}" data-id="${escHtml(a.id)}">
        <td>
          <a href="${sfUrl}" target="_blank" style="font-weight:600;color:var(--indigo);text-decoration:none">${escHtml(a.name)} ↗</a>
          <div style="font-size:11px;color:var(--text-muted)">${escHtml(a.phone)}</div>
        </td>
        <td><span class="aw-prev-owner">${escHtml(a.prevOwner)}</span></td>
        <td style="font-size:12px">${escHtml(a.status)}</td>
        <td style="font-size:12px;color:var(--text-secondary)">${escHtml(a.pipelineStage)}</td>
        <td style="font-size:12px;color:var(--text-secondary)">${escHtml(a.changeDate)}</td>
        <td>${action}</td>
      </tr>`;
  }).join('');

  body.innerHTML = `
    <table class="data-table">
      <thead><tr>
        <th>Account</th>
        <th>Was Owned By</th>
        <th>Status</th>
        <th>Pipeline Stage</th>
        <th>Date</th>
        <th></th>
      </tr></thead>
      <tbody>${rows}</tbody>
    </table>`;
}

async function lahaClaim(accountId, btn) {
  btn.disabled = true;
  try {
    const resp = await fetch('/api/account-watch/claim', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ accountId }),
    });
    const data = await resp.json();
    if (data.success) {
      lahaClaimedIds.add(accountId);
      const acct = lahaCurrentAccounts.find(a => a.id === accountId);
      if (acct && !lahaClaimedData.find(a => a.id === accountId)) {
        lahaClaimedData.push({ ...acct, claimedAt: new Date().toISOString() });
        lahaSaveClaimed();
      }
      const row = document.querySelector(`#laha-body tr[data-id="${accountId}"]`);
      if (row) {
        const td = row.querySelector('td:last-child');
        if (td) td.innerHTML = '<span class="aw-claimed">✓ Owned by you</span>';
      }
      lahaRenderClaimed();
      showToast('Account claimed!', 'success');
    } else {
      btn.disabled = false;
      showToast('Claim failed: ' + (data.error || 'unknown error'), 'error');
    }
  } catch (e) {
    btn.disabled = false;
    showToast('Claim failed: ' + e.message, 'error');
  }
}

function lahaRenderClaimed() {
  const wrap = document.getElementById('laha-claimed-wrap');
  if (!wrap) return;
  if (!lahaClaimedData.length) { wrap.innerHTML = ''; return; }
  const rows = lahaClaimedData.map(a => {
    const sfUrl = `${LAHA_SF_BASE}/lightning/r/Account/${a.id}/view`;
    const time  = a.claimedAt
      ? new Date(a.claimedAt).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
      : '';
    return `
      <tr>
        <td>
          <a href="${sfUrl}" target="_blank" style="font-weight:600;color:var(--indigo);text-decoration:none">${escHtml(a.name)} ↗</a>
          ${a.phone ? `<div style="font-size:11px;color:var(--text-muted)">${escHtml(a.phone)}</div>` : ''}
        </td>
        <td><span class="aw-prev-owner">${escHtml(a.prevOwner)}</span></td>
        <td style="font-size:11px;color:var(--text-muted)">${time}</td>
      </tr>`;
  }).join('');
  wrap.innerHTML = `
    <div style="border-top:1px solid var(--border);margin-top:16px;padding-top:14px">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px">
        <div style="font-size:11px;font-weight:700;color:var(--green);text-transform:uppercase;letter-spacing:.05em">✓ Claimed by You · ${lahaClaimedData.length}</div>
        <button onclick="lahaClearClaimed()" style="background:none;border:none;font-size:11px;color:var(--text-muted);cursor:pointer;padding:0;text-decoration:underline">Clear</button>
      </div>
      <table class="data-table">
        <thead><tr>
          <th>Account</th><th>Was Owned By</th><th>Claimed</th>
        </tr></thead>
        <tbody>${rows}</tbody>
      </table>
    </div>`;
}

async function lahaPoll(isInitialLoad) {
  try {
    const resp = await fetch(`/api/la-accounts?days=${lahaWindowDays}`);
    if (!resp.ok) throw new Error('HTTP ' + resp.status);
    const data = await resp.json();

    lahaIsStale  = !!data.stale;
    lahaFetchedAt = data.fetchedAt || null;

    const accounts = data.accounts || [];
    lahaCurrentAccounts = accounts;

    if (isInitialLoad) {
      accounts.forEach(a => lahaSeenIds.add(a.id));
    } else {
      accounts.forEach(a => {
        if (!lahaSeenIds.has(a.id) && !lahaClaimedIds.has(a.id)) {
          lahaNewIds.add(a.id);
          lahaSeenIds.add(a.id);
        }
      });
    }

    lahaRenderRepPills();
    lahaRenderAccounts(accounts);
    lahaRenderClaimed();
    lahaUpdateTitle();
  } catch (e) {
    lahaIsStale = true;
    if (isInitialLoad) lahaRenderAccounts([]);
    lahaUpdateTitle();
    console.warn('LA House Accounts poll failed:', e.message);
  }
}

async function initLAHouseAccounts() {
  lahaLoadPrefs();
  lahaLoadClaimed();
  lahaRenderControls();
  await lahaPoll(true);
  setInterval(() => lahaPoll(false), LAHA_POLL_MS);
}
```

- [ ] **Step 2: Wire up `initLAHouseAccounts()` in the page init**

In `app-hub.js`, find the `// ─── Init` block at the bottom of the file (around line 772). It currently reads:
```js
document.getElementById('refresh-btn').addEventListener('click', function() { loadDashboard(true); });
renderReminders();
initAccountWatch();
initGapsToggle();
loadDashboard(false);
initLeadsHistory();
```

Add `initLAHouseAccounts();` after `initAccountWatch();`:
```js
document.getElementById('refresh-btn').addEventListener('click', function() { loadDashboard(true); });
renderReminders();
initAccountWatch();
initLAHouseAccounts();
initGapsToggle();
loadDashboard(false);
initLeadsHistory();
```

- [ ] **Step 3: Verify in browser**

Load `http://localhost:3000`. Confirm:
- "LA House Accounts" card loads with data (or empty state if no accounts)
- Window selector (Today / 3 / 7) works and re-fetches
- Previous owner pills appear and filter the table
- Claim button claims an account, moves it to Claimed section, shows toast
- No JS console errors

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/app-hub.js
git commit -m "feat: add LA House Accounts JS (poll, render, claim, controls)"
```

---

## Task 4: Final verification

- [ ] **Step 1: Confirm The Drop still works correctly**

Load `http://localhost:3000`. Check The Drop card still polls, filters, and claims without errors. Confirm the claim handler invalidates both caches (claim an account, reload, verify it's gone from both cards within 2 min).

- [ ] **Step 2: Confirm localStorage isolation**

Open DevTools → Application → Local Storage. Verify `laha-*` keys are separate from `aw-*` keys and both persist across page reloads.

- [ ] **Step 3: Final commit tag**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git log --oneline -5
```

Confirm all 3 feature commits are present.
