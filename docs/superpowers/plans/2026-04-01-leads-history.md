# Leads History Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a toggleable leads history log to the BD Hub's Prospector Leads card, querying Salesforce directly for all leads created by Justin.

**Architecture:** New `GET /api/leads-history?days=N` server endpoint queries SF SOQL, parses category/region from the Description field, and caches by days value. The existing Prospector Leads card gets a "View History" toggle that lazy-loads the table on first open; "Load All Time" fires a second request with `days=0`.

**Tech Stack:** Node.js/Express, axios, Salesforce REST API, vanilla JS, localStorage

---

## File Map

| File | Change |
|---|---|
| `server.js` | Add `leadsHistoryCache` + `GET /api/leads-history` endpoint |
| `public/index.html` | Add toggle button + history container to Prospector Leads card |
| `public/app-hub.js` | Add fetch logic, `renderLeadsHistoryTable`, toggle wiring, localStorage state |

---

## Task 1: Server — `/api/leads-history` endpoint

**Files:**
- Modify: `C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/server.js`

- [ ] **Step 1: Add cache variable after `accountWatchCache` declarations**

Find this block near the top of `server.js`:
```javascript
let accountWatchCache = null;
let accountWatchCacheTime = 0;
const ACCOUNT_WATCH_CACHE_MS = 2 * 60 * 1000;
```

Add after it:
```javascript
let leadsHistoryCache = {}; // { [days]: { data: [], ts: number } }
const LEADS_HISTORY_CACHE_MS = 2 * 60 * 1000;
```

- [ ] **Step 2: Add the endpoint before the final `app.listen` call**

Find the line near the bottom of `server.js`:
```javascript
app.listen(PORT, () => {
```

Add the following endpoint immediately before it:

```javascript
// ─── GET /api/leads-history ───────────────────────────────────────────────────
app.get('/api/leads-history', async (req, res) => {
  const days = parseInt(req.query.days ?? '30', 10);
  const now = Date.now();

  if (leadsHistoryCache[days] && now - leadsHistoryCache[days].ts < LEADS_HISTORY_CACHE_MS) {
    return res.json(leadsHistoryCache[days].data);
  }

  try {
    const creds = await getSFCreds();
    const dateClause = days > 0 ? `AND CreatedDate >= LAST_N_DAYS:${days}` : '';
    const soql = `SELECT Id, Company, Description, CreatedDate FROM Lead WHERE CreatedById = '${creds.currentUserId}' ${dateClause} ORDER BY CreatedDate DESC LIMIT 500`;

    const resp = await axios.get(
      `${creds.url}/services/data/v60.0/query?q=${encodeURIComponent(soql)}`,
      { headers: { Authorization: `Bearer ${creds.token}` } }
    );

    const records = resp.data.records || [];
    const results = records.map(r => {
      const desc = r.Description || '';
      const catMatch = desc.match(/Category:\s*([^|]+)/);
      const regMatch = desc.match(/Region:\s*([^|]+)/);
      return {
        id: r.Id,
        name: r.Company || '',
        category: catMatch ? catMatch[1].trim() : '',
        region: regMatch ? regMatch[1].trim() : '',
        createdDate: r.CreatedDate,
        sfUrl: `${creds.url}/lightning/r/Lead/${r.Id}/view`,
      };
    });

    leadsHistoryCache[days] = { data: results, ts: now };
    res.json(results);
  } catch (e) {
    if (leadsHistoryCache[days]) {
      return res.json(leadsHistoryCache[days].data);
    }
    res.status(503).json({ error: e.message, cached: false });
  }
});
```

- [ ] **Step 3: Verify endpoint manually**

Restart the server:
```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
# Kill any running server first, then:
node server.js &
```

Test it:
```bash
curl "http://localhost:3000/api/leads-history?days=30"
```

Expected: JSON array of lead objects (may be empty if no leads in last 30 days). Each object should have `id`, `name`, `category`, `region`, `createdDate`, `sfUrl`.

Test all-time:
```bash
curl "http://localhost:3000/api/leads-history?days=0"
```

Expected: Larger array including all leads ever pushed.

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add server.js
git commit -m "feat: add GET /api/leads-history endpoint with SF query and cache"
```

---

## Task 2: HTML — Add toggle and history container to Leads card

**Files:**
- Modify: `C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/public/index.html`

- [ ] **Step 1: Expand the Prospector Leads card**

Find this block in `index.html`:
```html
        <!-- Prospector Leads -->
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">Prospector · Leads Pushed</div>
              <div class="card-subtitle">Since last server restart</div>
            </div>
          </div>
          <div class="card-body" id="leads-wrap">
            <div class="leads-hero" id="leads-total">0</div>
            <div class="leads-sub">leads pushed to Salesforce</div>
            <div class="bar-chart" id="leads-chart"></div>
          </div>
        </div>
```

Replace with:
```html
        <!-- Prospector Leads -->
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">Prospector · Leads Pushed</div>
              <div class="card-subtitle">Since last server restart</div>
            </div>
          </div>
          <div class="card-body" id="leads-wrap">
            <div class="leads-hero" id="leads-total">0</div>
            <div class="leads-sub">leads pushed to Salesforce</div>
            <div class="bar-chart" id="leads-chart"></div>
            <button id="leads-history-toggle" style="margin-top:12px;width:100%;padding:7px;background:#f3f4f6;border:1px solid #e5e7eb;border-radius:7px;font-size:12px;font-weight:600;cursor:pointer;color:#374151;text-align:left;transition:background .15s" onmouseover="this.style.background='#e5e7eb'" onmouseout="this.style.background='#f3f4f6'">▼ View History</button>
          </div>
          <div id="leads-history-wrap" style="display:none;border-top:1px solid #f3f4f6;padding:12px 16px 16px">
            <div id="leads-history-content"></div>
          </div>
        </div>
```

- [ ] **Step 2: Verify HTML structure in browser**

Open `http://localhost:3000`. The Prospector Leads card should now show a "▼ View History" button at the bottom. Clicking it does nothing yet (JS wiring comes in Task 3).

- [ ] **Step 3: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/index.html
git commit -m "feat: add leads history toggle and container to Leads card (HTML)"
```

---

## Task 3: JS — Fetch, render, and toggle leads history

**Files:**
- Modify: `C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/public/app-hub.js`

- [ ] **Step 1: Add leads history state variables and helper functions**

Find the `// ─── Leads ───` section in `app-hub.js`. Add the following block immediately after the closing `}` of `renderLeads`:

```javascript
// ─── Leads History ────────────────────────────────────────────────────────────
let leadsHistoryData = null;   // cached client-side after first fetch
let leadsHistoryAllTime = false; // true once "Load All Time" has been clicked

function renderLeadsHistoryTable(leads) {
  const content = document.getElementById('leads-history-content');
  if (!leads || leads.length === 0) {
    content.innerHTML = '<div style="font-size:13px;color:#9ca3af;padding:8px 0">No leads found in this period.</div>';
    return;
  }

  const rows = leads.map(l => {
    const date = new Date(l.createdDate);
    const dateStr = date.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
    const name = escHtml(l.name.length > 28 ? l.name.slice(0, 25) + '…' : l.name);
    const cat = escHtml(l.category || '—');
    const reg = escHtml(l.region || '—');
    return `<tr>
      <td style="color:#6b7280;white-space:nowrap;font-size:11px;padding:5px 8px 5px 0">${dateStr}</td>
      <td style="font-weight:500;font-size:12px;padding:5px 8px 5px 0;max-width:140px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap" title="${escHtml(l.name)}">${name}</td>
      <td style="font-size:11px;color:#6b7280;padding:5px 8px 5px 0">${cat}</td>
      <td style="font-size:11px;color:#6b7280;padding:5px 8px 5px 0">${reg}</td>
      <td style="padding:5px 0"><a href="${escHtml(l.sfUrl)}" target="_blank" rel="noopener" style="color:#6366f1;font-size:12px;text-decoration:none" title="Open in Salesforce">↗</a></td>
    </tr>`;
  }).join('');

  const allTimeBtn = leadsHistoryAllTime ? '' :
    `<div style="margin-top:10px;text-align:center">
       <button onclick="loadAllTimeHistory()" style="padding:5px 14px;background:#f3f4f6;border:1px solid #e5e7eb;border-radius:6px;font-size:12px;cursor:pointer;color:#374151">Load All Time</button>
     </div>`;

  content.innerHTML = `
    <div style="font-size:11px;color:#9ca3af;margin-bottom:6px">${leads.length} lead${leads.length !== 1 ? 's' : ''} · last ${leadsHistoryAllTime ? 'all time' : '30 days'}</div>
    <div style="overflow-x:auto">
      <table style="width:100%;border-collapse:collapse">
        <thead>
          <tr style="border-bottom:1px solid #f3f4f6">
            <th style="font-size:10px;color:#9ca3af;font-weight:600;text-transform:uppercase;padding:0 8px 6px 0;text-align:left">Date</th>
            <th style="font-size:10px;color:#9ca3af;font-weight:600;text-transform:uppercase;padding:0 8px 6px 0;text-align:left">Business</th>
            <th style="font-size:10px;color:#9ca3af;font-weight:600;text-transform:uppercase;padding:0 8px 6px 0;text-align:left">Category</th>
            <th style="font-size:10px;color:#9ca3af;font-weight:600;text-transform:uppercase;padding:0 8px 6px 0;text-align:left">Region</th>
            <th></th>
          </tr>
        </thead>
        <tbody>${rows}</tbody>
      </table>
    </div>
    ${allTimeBtn}
    <div style="margin-top:10px;text-align:center">
      <button onclick="toggleLeadsHistory()" style="padding:5px 14px;background:#f3f4f6;border:1px solid #e5e7eb;border-radius:6px;font-size:12px;cursor:pointer;color:#374151">▲ Hide History</button>
    </div>
  `;
}

async function fetchLeadsHistory(days) {
  const content = document.getElementById('leads-history-content');
  content.innerHTML = '<div style="display:flex;align-items:center;gap:8px;padding:12px 0;font-size:13px;color:#9ca3af"><div style="width:16px;height:16px;border:2px solid #e5e7eb;border-top-color:#6366f1;border-radius:50%;animation:spin .7s linear infinite"></div>Loading…</div>';

  try {
    const resp = await fetch(`/api/leads-history?days=${days}`);
    if (!resp.ok) throw new Error('SF unavailable');
    const data = await resp.json();
    if (data.error) throw new Error(data.error);
    leadsHistoryData = data;
    renderLeadsHistoryTable(data);
  } catch (e) {
    content.innerHTML = `<div style="font-size:13px;color:#dc2626;padding:8px 0">Could not load history — SF unavailable. <button onclick="fetchLeadsHistory(${days})" style="background:none;border:none;color:#6366f1;cursor:pointer;font-size:13px;text-decoration:underline">Retry</button></div>`;
  }
}

function toggleLeadsHistory() {
  const wrap = document.getElementById('leads-history-wrap');
  const btn = document.getElementById('leads-history-toggle');
  const isOpen = wrap.style.display !== 'none';

  if (isOpen) {
    wrap.style.display = 'none';
    btn.textContent = '▼ View History';
    localStorage.setItem('leads-history-open', '0');
  } else {
    wrap.style.display = 'block';
    btn.textContent = '▲ Hide History';
    localStorage.setItem('leads-history-open', '1');
    if (!leadsHistoryData) {
      fetchLeadsHistory(30);
    }
  }
}

async function loadAllTimeHistory() {
  leadsHistoryAllTime = true;
  await fetchLeadsHistory(0);
}

function initLeadsHistory() {
  document.getElementById('leads-history-toggle').addEventListener('click', toggleLeadsHistory);
  // Auto-open if was open on last visit
  if (localStorage.getItem('leads-history-open') === '1') {
    document.getElementById('leads-history-wrap').style.display = 'block';
    document.getElementById('leads-history-toggle').textContent = '▲ Hide History';
    fetchLeadsHistory(30);
  }
}
```

- [ ] **Step 2: Call `initLeadsHistory()` at page init**

Find the bottom of `app-hub.js` where page initialization happens. Look for the `loadDashboard` call or event listener setup. Add `initLeadsHistory()` call alongside the other init calls.

Find:
```javascript
loadDashboard(false);
```

Replace with:
```javascript
loadDashboard(false);
initLeadsHistory();
```

- [ ] **Step 3: Verify toggle and fetch in browser**

Open `http://localhost:3000`.

Toggle test:
- Click "▼ View History" — section should expand and show a spinner, then a table of leads (or empty state)
- Click "▲ Hide History" — section should collapse
- Refresh page — section should remain closed (localStorage `leads-history-open` = '0')
- Click "▼ View History" again, then refresh — section should auto-open and auto-fetch

Load All Time test:
- Open history (30-day view shows)
- Click "Load All Time" — should show spinner, then reload with all leads, button disappears

Error state test (optional):
- If SF is down, should show "Could not load history — SF unavailable" with a Retry button

SF link test:
- Click ↗ on any row — should open the lead record in Salesforce

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/app-hub.js
git commit -m "feat: leads history toggle, fetch, and table render"
```

---

## Final Verification Checklist

- [ ] `GET /api/leads-history?days=30` returns array of lead objects with correct fields
- [ ] `GET /api/leads-history?days=0` returns all-time leads
- [ ] Category and region parsed correctly from Description field
- [ ] 2-min cache works (second request within 2 min returns instantly)
- [ ] Toggle button opens/closes the history section
- [ ] localStorage state persists open/closed across page refresh
- [ ] Auto-fetches on load if was previously open
- [ ] "Load All Time" loads all leads and removes itself
- [ ] Empty state message shown when no leads in period
- [ ] Error state with retry shown when SF unavailable
- [ ] SF link (↗) opens correct lead record
- [ ] Weekly summary card (bar chart, total count) still works unchanged
