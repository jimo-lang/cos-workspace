# Lead Scanner Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `/lead-scanner` page to BD Hub that scrapes a business website, extracts contact fields into an editable WANTED-poster form, checks for SF dupes, and pushes a new Lead with Urgent__c=true — all in a Cowboy Bebop theme.

**Architecture:** New page (`lead-scanner.html` + `app-lead-scanner.js`) served by a new Express route. Two new API routes in `server.js`: `/api/scrape` (cheerio HTML parsing) and `/api/lead-check-dupe` (SOQL query). Push reuses the existing `POST /api/leads` endpoint unchanged.

**Tech Stack:** Node.js/Express, cheerio (new), axios (existing), vanilla JS frontend, Space Mono + Bebas Neue fonts

---

## File Map

| File | Action | Responsibility |
|---|---|---|
| `package.json` | Modify | Add cheerio dependency |
| `server.js` | Modify | Add `/lead-scanner` route, `/api/scrape`, `/api/lead-check-dupe` |
| `public/lead-scanner.html` | Create | Full Bebop-themed page markup |
| `public/app-lead-scanner.js` | Create | All page logic: scan, populate, dupe check, push, success |
| `public/index.html` | Modify | Add Lead Scanner nav item |
| `public/prospector.html` | Modify | Add Lead Scanner nav item |
| `public/gap-analyzer.html` | Modify | Add Lead Scanner nav item (if sidebar present) |
| `public/bulk-claim.html` | Modify | Add Lead Scanner nav item (if sidebar present) |

---

## Task 1: Install cheerio + verify Urgent__c field name

**Files:**
- Modify: `package.json`
- Modify: `server.js` (add cheerio require)

- [ ] **Step 1: Install cheerio**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
npm install cheerio
```

Expected: `package.json` now lists `"cheerio": "^1.x.x"` under dependencies.

- [ ] **Step 2: Add cheerio require to server.js**

At the top of `server.js`, after the existing requires, add:

```js
const cheerio = require('cheerio');
```

- [ ] **Step 3: Verify Urgent__c field name via SOQL**

Run this in a terminal to check what the actual API field name is:

```bash
sf org display --target-org jimo@groupon.com --json | node -e "
const d=JSON.parse(require('fs').readFileSync('/dev/stdin','utf8'));
const token=d.result.accessToken, url=d.result.instanceUrl;
const https=require('https');
const soql=encodeURIComponent('SELECT QualifiedApiName FROM FieldDefinition WHERE EntityDefinition.QualifiedApiName = \'Lead\' AND QualifiedApiName LIKE \'%rgent%\'');
https.get(url+'/services/data/v60.0/query?q='+soql,{headers:{Authorization:'Bearer '+token}},(r)=>{let b='';r.on('data',c=>b+=c);r.on('end',()=>console.log(b))});
"
```

If that's too complex, just run a quick Node script:

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
node -e "
const {exec}=require('child_process'),{promisify}=require('util'),axios=require('axios');
const run=promisify(exec);
run('sf org display --target-org jimo@groupon.com --json').then(({stdout})=>{
  const d=JSON.parse(stdout);
  const token=d.result.accessToken,url=d.result.instanceUrl;
  const soql=encodeURIComponent(\"SELECT QualifiedApiName,Label FROM FieldDefinition WHERE EntityDefinition.QualifiedApiName='Lead' AND QualifiedApiName LIKE '%rgent%'\");
  return axios.get(url+'/services/data/v60.0/query?q='+soql,{headers:{Authorization:'Bearer '+token}});
}).then(r=>console.log(JSON.stringify(r.data.records,null,2))).catch(console.error);
"
```

Expected: output shows the exact field API name (e.g. `Urgent__c`). Note it — you'll use it in Task 2.

If no results, try `LIKE '%urg%'` or `LIKE '%riority%'`. If the field doesn't exist at all, omit it from the payload and note this for the user.

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add package.json package-lock.json server.js
git commit -m "chore: install cheerio for lead scanner scraping"
```

---

## Task 2: Add `/lead-scanner` page route + `/api/scrape` endpoint

**Files:**
- Modify: `server.js` — add page route and scrape API

- [ ] **Step 1: Add the page route**

In `server.js`, after the existing page routes (around line 52), add:

```js
app.get('/lead-scanner', (req, res) => res.sendFile(path.join(__dirname, 'public', 'lead-scanner.html')));
```

- [ ] **Step 2: Add the `/api/scrape` route**

Add after the `/api/business/:id` route. Replace `URGENT_FIELD` with the verified field name from Task 1:

```js
// ─── GET /api/scrape ──────────────────────────────────────────────────────────
app.get('/api/scrape', async (req, res) => {
  const { url } = req.query;
  if (!url) return res.status(400).json({ error: 'url is required' });

  let html;
  try {
    const resp = await axios.get(url, {
      timeout: 8000,
      headers: { 'User-Agent': 'Mozilla/5.0 (compatible; BDHubScanner/1.0)' },
      maxRedirects: 5,
    });
    html = resp.data;
    if (typeof html !== 'string') throw new Error('Non-HTML response');
  } catch (e) {
    return res.status(422).json({ error: 'fetch_failed', message: e.message });
  }

  const $ = cheerio.load(html);

  // ── Helpers ────────────────────────────────────────────────────────────────
  function meta(name) {
    return $(`meta[property="${name}"]`).attr('content') ||
           $(`meta[name="${name}"]`).attr('content') || '';
  }

  // Extract JSON-LD blocks
  const jsonld = [];
  $('script[type="application/ld+json"]').each((_, el) => {
    try { jsonld.push(JSON.parse($(el).html())); } catch {}
  });

  const org = jsonld.find(b => b['@type'] === 'LocalBusiness' || b['@type'] === 'Restaurant' ||
    b['@type'] === 'FoodEstablishment' || b['@type'] === 'Organization' || b['@type'] === 'Store') || {};
  const addr = org.address || {};

  function field(value, confidence) {
    return { value: (value || '').trim(), confidence: (value || '').trim() ? confidence : null };
  }

  // ── Company ───────────────────────────────────────────────────────────────
  const company =
    org.name ||
    meta('og:site_name') ||
    $('h1').first().text().trim() ||
    $('title').text().split(/[-|·]/)[0].trim();

  // ── Phone ─────────────────────────────────────────────────────────────────
  let phone = org.telephone || '';
  let phoneConf = 'confirmed';
  if (!phone) {
    const telHref = $('a[href^="tel:"]').first().attr('href') || '';
    phone = telHref.replace('tel:', '');
    phoneConf = phone ? 'confirmed' : null;
  }
  if (!phone) {
    const match = html.match(/\(?\d{3}\)?[\s.\-]\d{3}[\s.\-]\d{4}/);
    phone = match ? match[0] : '';
    phoneConf = phone ? 'review' : null;
  }

  // ── Address ───────────────────────────────────────────────────────────────
  const street = addr.streetAddress || '';
  const city   = addr.addressLocality || '';
  const state  = addr.addressRegion || '';
  const zip    = addr.postalCode || '';
  const addrConf = street ? 'confirmed' : (city ? 'review' : null);

  // ── Names ─────────────────────────────────────────────────────────────────
  let firstName = '', lastName = '';
  if (org.employee?.[0]?.name) {
    const parts = org.employee[0].name.trim().split(' ');
    firstName = parts[0] || '';
    lastName  = parts.slice(1).join(' ') || '';
  }

  // ── Notes ─────────────────────────────────────────────────────────────────
  const notes = meta('og:description') || meta('description') ||
    $('p').first().text().trim().slice(0, 200);

  const fields = {
    company:   field(company,   org.name ? 'confirmed' : (meta('og:site_name') ? 'confirmed' : 'review')),
    phone:     { value: phone.trim(), confidence: phoneConf },
    street:    field(street, addrConf),
    city:      field(city,   addrConf),
    state:     field(state,  addrConf),
    zip:       field(zip,    zip ? 'confirmed' : null),
    website:   field(meta('og:url') || url, 'confirmed'),
    firstName: field(firstName, firstName ? 'review' : null),
    lastName:  field(lastName,  lastName  ? 'review' : null),
    notes:     field(notes, notes ? 'review' : null),
  };

  const extractedCount = Object.values(fields).filter(f => f.value).length;
  const reviewCount    = Object.values(fields).filter(f => f.confidence === 'review').length;

  res.json({ fields, extractedCount, reviewCount });
});
```

- [ ] **Step 3: Manual test the scrape route**

Start the server if not running:
```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector && node server.js &
```

Test with a real business URL:
```bash
curl "http://localhost:3000/api/scrape?url=https://zatoichibbq.com" | node -e "const d=JSON.parse(require('fs').readFileSync('/dev/stdin','utf8'));console.log(JSON.stringify(d,null,2))"
```

Expected: JSON response with `fields` object, each field has `value` and `confidence`. `extractedCount` > 0.

Test error case:
```bash
curl "http://localhost:3000/api/scrape?url=https://thisdomaindoesnotexist99999.com"
```
Expected: `{"error":"fetch_failed","message":"..."}` with HTTP 422.

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add server.js
git commit -m "feat: add /lead-scanner route and /api/scrape endpoint"
```

---

## Task 3: Add `/api/lead-check-dupe` endpoint

**Files:**
- Modify: `server.js`

- [ ] **Step 1: Add dupe check route**

Add to `server.js` after the `/api/scrape` route:

```js
// ─── GET /api/lead-check-dupe ─────────────────────────────────────────────────
app.get('/api/lead-check-dupe', async (req, res) => {
  const { phone, company, domain } = req.query;
  if (!phone && !company && !domain) {
    return res.status(400).json({ error: 'At least one of phone, company, domain is required' });
  }

  let creds;
  try { creds = await getSFCreds(); }
  catch (e) { return res.status(500).json({ error: `SF auth failed: ${e.message}` }); }

  const conditions = [];
  if (phone) {
    // Strip non-digits, use LIKE for format-independent matching
    const digits = phone.replace(/\D/g, '');
    if (digits.length >= 7) conditions.push(`Phone LIKE '%${digits.slice(-7)}%'`);
  }
  if (company) {
    const safe = company.replace(/'/g, "\\'").slice(0, 80);
    conditions.push(`Company LIKE '%${safe}%'`);
  }
  if (domain) {
    const safe = domain.replace(/'/g, "\\'").replace(/^www\./, '').slice(0, 80);
    conditions.push(`Website LIKE '%${safe}%'`);
  }

  const whereClause = conditions.join(' OR ');
  const soql = encodeURIComponent(
    `SELECT Id, Company, Phone, Website, CreatedDate, Owner.Name FROM Lead WHERE ${whereClause} ORDER BY CreatedDate DESC LIMIT 5`
  );

  try {
    const resp = await axios.get(
      `${creds.url}/services/data/v60.0/query?q=${soql}`,
      { headers: { Authorization: `Bearer ${creds.token}` } }
    );
    const records = (resp.data.records || []).map(r => ({
      id:          r.Id,
      company:     r.Company,
      phone:       r.Phone,
      website:     r.Website,
      createdDate: r.CreatedDate,
      ownerName:   r.Owner?.Name,
      sfUrl:       `${creds.url}/lightning/r/Lead/${r.Id}/view`,
    }));
    res.json({ dupes: records, count: records.length });
  } catch (e) {
    const msg = e.response?.data?.[0]?.message || e.message;
    res.status(500).json({ error: msg });
  }
});
```

- [ ] **Step 2: Manual test dupe check**

```bash
curl "http://localhost:3000/api/lead-check-dupe?company=test" | node -e "const d=JSON.parse(require('fs').readFileSync('/dev/stdin','utf8'));console.log(JSON.stringify(d,null,2))"
```

Expected: `{ "dupes": [...], "count": N }` — may be empty array if no matches. No 500 errors.

- [ ] **Step 3: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add server.js
git commit -m "feat: add /api/lead-check-dupe SOQL endpoint"
```

---

## Task 4: Create `lead-scanner.html`

**Files:**
- Create: `public/lead-scanner.html`

This is the full Bebop-themed page. Copy the approved mockup from the brainstorm session and wire it to real data attributes. The mockup is at:
`projects/groupon/CoS_prospector/.superpowers/brainstorm/975-1776180610/bebop-immersive.html`

- [ ] **Step 1: Create `public/lead-scanner.html`**

Create `public/lead-scanner.html` using the immersive mockup as the base. Key structural requirements:

1. **Keep all CSS inline** in a `<style>` tag (matches pattern of other pages). Import fonts from Google Fonts.

2. **IDs needed by `app-lead-scanner.js`** — every interactive element must have an id:

| Element | ID |
|---|---|
| URL input | `scan-url` |
| SCAN TARGET button | `btn-scan` |
| Status line text | `scan-status` |
| Field: company | `field-company` |
| Field: phone | `field-phone` |
| Field: street | `field-street` |
| Field: city | `field-city` |
| Field: state | `field-state` |
| Field: zip | `field-zip` |
| Field: website | `field-website` |
| Field: firstName | `field-first-name` |
| Field: lastName | `field-last-name` |
| Field: notes | `field-notes` (textarea) |
| Badge: company | `badge-company` |
| Badge: phone | `badge-phone` |
| Badge: street | `badge-street` |
| Badge: city | `badge-city` |
| Badge: zip | `badge-zip` |
| Badge: firstName | `badge-first-name` |
| Badge: lastName | `badge-last-name` |
| Dupe check card body | `dupe-body` |
| COLLECT BOUNTY button | `btn-push` |
| Success bar container | `success-bar` (hidden by default) |
| Success bar text | `success-text` |
| Success bar SF link | `success-sf-link` |
| Session counter | `session-counter` |
| Sidebar leads count | `sidebar-leads-today` |
| Sidebar dupes count | `sidebar-dupes-today` |

3. **Fields section** starts hidden (`display:none`, id=`fields-section`) — shown after first successful scan.

4. **COLLECT BOUNTY button** starts disabled — enabled after scan completes (and dupe check resolves or user clicks "Push Anyway").

5. **Urgent row** — render as a visually checked (read-only) checkbox, always on. No interactivity needed.

6. **"Open native SF form instead" button** — `onclick="window.open('https://groupon-dev.lightning.force.com/lightning/o/Lead/new?count=1&nooverride=1&useRecordTypeCheck=1&navigationLocation=LIST_VIEW','_blank')"`.

7. **Nav items** — match the pattern from `index.html` sidebar. Active item is Lead Scanner.

8. **Script tag at bottom:** `<script src="app-lead-scanner.js"></script>`

- [ ] **Step 2: Verify page loads**

Open `http://localhost:3000/lead-scanner` in browser. Should see the Bebop-themed page with empty form, disabled push button, no fields section visible.

- [ ] **Step 3: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/lead-scanner.html
git commit -m "feat: add lead-scanner.html — Cowboy Bebop theme"
```

---

## Task 5: Create `app-lead-scanner.js`

**Files:**
- Create: `public/app-lead-scanner.js`

- [ ] **Step 1: Create the JS file**

Create `public/app-lead-scanner.js` with this full implementation:

```js
// ─── State ────────────────────────────────────────────────────────────────────
let sessionLeads = 0;
let sessionDupes = 0;
let dupeAcknowledged = false;

// ─── Helpers ──────────────────────────────────────────────────────────────────
function $(id) { return document.getElementById(id); }

function setBadge(id, confidence) {
  const el = $(id);
  if (!el) return;
  if (!confidence) { el.textContent = ''; el.className = 'badge'; return; }
  const map = { confirmed: ['badge badge-hi', 'Confirmed'], review: ['badge badge-med', 'Review'] };
  const [cls, text] = map[confidence] || ['badge', ''];
  el.className = cls;
  el.textContent = text;
}

function setField(id, value, confidence) {
  const el = $(id);
  if (!el) return;
  el.value = value || '';
  el.classList.toggle('hit',   !!value && confidence !== null);
  el.classList.toggle('empty', !value);
}

function extractDomain(url) {
  try { return new URL(url).hostname.replace(/^www\./, ''); }
  catch { return url; }
}

function daysSince(dateStr) {
  const d = Math.floor((Date.now() - new Date(dateStr)) / 86400000);
  return d === 0 ? 'today' : d === 1 ? '1 day ago' : `${d} days ago`;
}

// ─── Scan ─────────────────────────────────────────────────────────────────────
async function doScan() {
  const url = $('scan-url').value.trim();
  if (!url) return;

  $('btn-scan').disabled = true;
  $('btn-scan').textContent = 'SCANNING...';
  $('scan-status').textContent = 'Connecting to target...';
  $('scan-status').style.color = '';
  if ($('fields-section')) $('fields-section').style.display = 'none';
  $('btn-push').disabled = true;
  $('success-bar').style.display = 'none';
  dupeAcknowledged = false;

  try {
    const resp = await fetch(`/api/scrape?url=${encodeURIComponent(url)}`);
    const data = await resp.json();

    if (!resp.ok) {
      $('scan-status').textContent = `TARGET UNREACHABLE — ${data.message || 'check URL and try again'}`;
      $('scan-status').style.color = '#e07060';
      return;
    }

    // Populate fields
    const f = data.fields;
    setField('field-company',   f.company?.value,   f.company?.confidence);   setBadge('badge-company',   f.company?.confidence);
    setField('field-phone',     f.phone?.value,     f.phone?.confidence);     setBadge('badge-phone',     f.phone?.confidence);
    setField('field-street',    f.street?.value,    f.street?.confidence);    setBadge('badge-street',    f.street?.confidence);
    setField('field-city',      f.city?.value,      f.city?.confidence);
    setField('field-state',     f.state?.value,     f.state?.confidence);
    setField('field-zip',       f.zip?.value,       f.zip?.confidence);       setBadge('badge-zip',       f.zip?.confidence);
    setField('field-website',   f.website?.value,   f.website?.confidence);
    setField('field-first-name',f.firstName?.value, f.firstName?.confidence); setBadge('badge-first-name',f.firstName?.confidence);
    setField('field-last-name', f.lastName?.value,  f.lastName?.confidence);  setBadge('badge-last-name', f.lastName?.confidence);
    setField('field-notes',     f.notes?.value,     f.notes?.confidence);

    $('scan-status').textContent = `${data.extractedCount} fields extracted · ${data.reviewCount} flagged for review · checking SF for dupes...`;
    if ($('fields-section')) $('fields-section').style.display = '';

    // Dupe check
    await checkDupe(f);

  } catch (e) {
    $('scan-status').textContent = `ERROR — ${e.message}`;
    $('scan-status').style.color = '#e07060';
  } finally {
    $('btn-scan').disabled = false;
    $('btn-scan').textContent = 'SCAN TARGET';
  }
}

// ─── Dupe Check ───────────────────────────────────────────────────────────────
async function checkDupe(fields) {
  const params = new URLSearchParams();
  if (fields.phone?.value)   params.set('phone',   fields.phone.value);
  if (fields.company?.value) params.set('company', fields.company.value);
  if (fields.website?.value) params.set('domain',  extractDomain(fields.website.value));

  try {
    const resp = await fetch(`/api/lead-check-dupe?${params}`);
    const data = await resp.json();

    const dupeBody = $('dupe-body');
    if (!dupeBody) { $('btn-push').disabled = false; return; }

    if (data.count === 0) {
      dupeBody.innerHTML = `
        <div class="db-clear">
          <span class="check-icon">✓</span> No duplicates found in Salesforce
        </div>`;
      $('btn-push').disabled = false;
      const statusEl = $('scan-status');
      if (statusEl) statusEl.textContent = statusEl.textContent.replace('checking SF for dupes...', `no dupes · ready to push`);
    } else {
      sessionDupes++;
      updateSidebarStats();
      const dupe = data.dupes[0];
      dupeBody.innerHTML = `
        <div class="dupe-warning">
          <div class="dupe-title">⚠ Duplicate Detected</div>
          <div class="dupe-name">${escHtml(dupe.company || '—')}</div>
          <div class="dupe-meta">Lead · Created ${daysSince(dupe.createdDate)} · Owner: ${escHtml(dupe.ownerName || '—')}</div>
          <a class="dupe-link" href="${escHtml(dupe.sfUrl)}" target="_blank">View existing record in SF ↗</a>
          <div class="dupe-actions">
            <button class="btn-xs" onclick="window.open('${escHtml(dupe.sfUrl)}','_blank')" style="background:transparent;color:var(--dim);border:1px solid var(--border);border-radius:3px;cursor:pointer;padding:5px 10px;font-family:'Space Mono',monospace;font-size:9px">View Only</button>
            <button class="btn-xs" onclick="acknowledgeDupe()" style="background:rgba(192,48,42,.15);color:#e07060;border:1px solid rgba(192,48,42,.25);border-radius:3px;cursor:pointer;padding:5px 10px;font-family:'Space Mono',monospace;font-size:9px">Push Anyway</button>
          </div>
        </div>
        <div class="db-clear" style="opacity:.4"><span class="check-icon">✓</span> Phone · Domain · Name checked</div>`;
      // Keep push button disabled until acknowledged
      const statusEl = $('scan-status');
      if (statusEl) statusEl.textContent = statusEl.textContent.replace('checking SF for dupes...', `1 dupe found`);
    }
  } catch (e) {
    const dupeBody = $('dupe-body');
    if (dupeBody) dupeBody.innerHTML = `<div class="db-clear" style="color:var(--dim)">⚠ Dupe check unavailable — SF error</div>`;
    $('btn-push').disabled = false;
  }
}

function acknowledgeDupe() {
  dupeAcknowledged = true;
  $('btn-push').disabled = false;
  const dupeBody = $('dupe-body');
  if (dupeBody) {
    const warn = dupeBody.querySelector('.dupe-warning');
    if (warn) warn.style.opacity = '.5';
    const actions = dupeBody.querySelector('.dupe-actions');
    if (actions) actions.innerHTML = '<span style="font-family:Space Mono,monospace;font-size:9px;color:var(--dim)">Acknowledged — push unlocked</span>';
  }
}

function escHtml(s) {
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

// ─── Push ─────────────────────────────────────────────────────────────────────
async function doPush() {
  const company   = $('field-company')?.value.trim();
  const phone     = $('field-phone')?.value.trim();
  const street    = $('field-street')?.value.trim();
  const city      = $('field-city')?.value.trim();
  const state     = $('field-state')?.value.trim();
  const zip       = $('field-zip')?.value.trim();
  const website   = $('field-website')?.value.trim();
  const firstName = $('field-first-name')?.value.trim();
  const lastName  = $('field-last-name')?.value.trim();
  const notes     = $('field-notes')?.value.trim();

  if (!company) {
    alert('Company name is required before pushing.');
    return;
  }

  $('btn-push').disabled = true;
  $('btn-push').textContent = 'TRANSMITTING...';

  const biz = {
    name:      company,
    phone,
    address:   street,
    city,
    state,
    zip,
    yelpUrl:   website,
    firstName,
    lastName,
    notes,
  };

  try {
    const resp = await fetch('/api/leads', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ businesses: [biz], category: 'Lead Scanner', region: 'LA' }),
    });
    const data = await resp.json();
    const result = data.results?.[0];

    if (result?.success) {
      sessionLeads++;
      updateSidebarStats();
      updateSessionCounter();

      const sfId  = result.id;
      const sfUrl = `https://groupon-dev.lightning.force.com/lightning/r/Lead/${sfId}/view`;

      // Show success bar
      $('success-bar').style.display = '';
      $('success-text').textContent  = `See you, Space Cowboy... "${company}" was pushed to Salesforce.`;
      $('success-sf-link').href      = sfUrl;

      // Reset form
      resetForm();
    } else {
      const errMsg = result?.error || 'Unknown SF error';
      $('btn-push').textContent = 'COLLECT BOUNTY';
      $('btn-push').disabled = false;
      alert(`SF error: ${errMsg}`);
    }
  } catch (e) {
    $('btn-push').textContent = 'COLLECT BOUNTY';
    $('btn-push').disabled = false;
    alert(`Network error: ${e.message}`);
  }
}

// ─── Reset form ───────────────────────────────────────────────────────────────
function resetForm() {
  ['field-company','field-phone','field-street','field-city','field-state',
   'field-zip','field-website','field-first-name','field-last-name','field-notes'].forEach(id => {
    const el = $(id);
    if (el) { el.value = ''; el.className = el.tagName === 'TEXTAREA' ? 'field-textarea' : 'field-input'; }
  });
  ['badge-company','badge-phone','badge-street','badge-zip','badge-first-name','badge-last-name'].forEach(id => {
    const el = $(id);
    if (el) { el.textContent = ''; el.className = 'badge'; }
  });
  const dupeBody = $('dupe-body');
  if (dupeBody) dupeBody.innerHTML = '<div class="db-clear" style="opacity:.4">Run a scan to check for duplicates.</div>';
  $('scan-url').value = '';
  $('scan-status').textContent = '';
  if ($('fields-section')) $('fields-section').style.display = 'none';
  $('btn-push').disabled = true;
  $('btn-push').textContent = 'COLLECT BOUNTY';
  dupeAcknowledged = false;
}

// ─── Sidebar stats ────────────────────────────────────────────────────────────
function updateSidebarStats() {
  const leadsEl = $('sidebar-leads-today');
  const dupesEl = $('sidebar-dupes-today');
  if (leadsEl) leadsEl.textContent = `${sessionLeads} pushed`;
  if (dupesEl) dupesEl.textContent = `${sessionDupes} flagged`;
}

function updateSessionCounter() {
  const el = $('session-counter');
  if (el) el.innerHTML = `Current session: <span>#${String(sessionLeads).padStart(3,'0')}</span>`;
}

// ─── Init ─────────────────────────────────────────────────────────────────────
$('btn-scan').addEventListener('click', doScan);
$('scan-url').addEventListener('keydown', e => { if (e.key === 'Enter') doScan(); });
$('btn-push').addEventListener('click', doPush);
```

- [ ] **Step 2: Test the full scan → push flow manually**

1. Open `http://localhost:3000/lead-scanner`
2. Paste a real business URL (e.g. `https://zatoichibbq.com`) and click SCAN TARGET
3. Verify: fields populate, confidence badges appear, dupe check runs
4. If no dupe: COLLECT BOUNTY button should be enabled
5. Click COLLECT BOUNTY — verify "See You Space Cowboy..." success bar appears with SF link
6. Click the SF link — verify it opens the newly created Lead in Salesforce

- [ ] **Step 3: Test dupe detection**

1. Re-scan the same URL you just pushed
2. Dupe check should find the Lead you just created
3. Verify "Push Anyway" unlocks the button, "View Only" opens SF link

- [ ] **Step 4: Test error state**

1. Enter `https://thisdomaindoesnotexist99999.com` and scan
2. Verify status line shows "TARGET UNREACHABLE" in red
3. Fields section should stay hidden

- [ ] **Step 5: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/app-lead-scanner.js
git commit -m "feat: add app-lead-scanner.js — scan, dupe check, push, success state"
```

---

## Task 6: Wire up `Urgent__c` in `POST /api/leads`

**Files:**
- Modify: `server.js` — `POST /api/leads` handler

- [ ] **Step 1: Add Urgent__c to the lead payload**

In `server.js` around line 436, in the `POST /api/leads` handler, find the `lead` object construction and add the urgent field (using the verified name from Task 1):

```js
const lead = {
  LastName: biz.lastName || biz.name?.split(' ').slice(-1)[0] || '--',
  FirstName: biz.firstName || '',
  Company: biz.name,
  Phone: biz.phone,
  Street: biz.address || biz.street || '',
  City: biz.city,
  State: biz.state,
  PostalCode: biz.zip,
  Website: biz.yelpUrl,
  Country: 'US',
  Feature_Country__c: 'US',
  LeadSource: category === 'Lead Scanner' ? 'Web' : 'Yelp',
  Status: 'Open - Not Contacted',
  ...(category === 'Lead Scanner' && { Urgent__c: true }),  // ← only set for Lead Scanner pushes; replace field name if verified differently in Task 1
  Description: biz.notes ||
    `Yelp Rating: ${biz.rating}/5 | Reviews: ${biz.reviews} | Category: ${category} | Region: ${region} | Yelp: ${biz.yelpUrl}`,
};
```

Note: `FirstName` and `LastName` are now populated from `biz.firstName`/`biz.lastName` when available (from Lead Scanner), falling back to the existing behavior for Prospector pushes.

- [ ] **Step 2: Test that Prospector pushes still work**

Open Prospector, run a search, push one result. Verify no errors. The `Urgent__c: true` addition should be harmless for Prospector leads too.

- [ ] **Step 3: Test that Urgent field is set on Lead Scanner push**

After pushing from Lead Scanner, open the created Lead in SF. Verify the Urgent field is checked/set.

If SF returns a field validation error about `Urgent__c`, the field name is wrong — check the output from Task 1 Step 3 and update accordingly.

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add server.js
git commit -m "feat: set Urgent__c=true on all leads, populate FirstName/LastName from Lead Scanner"
```

---

## Task 7: Add Lead Scanner nav item to all pages

**Files:**
- Modify: `public/index.html`
- Modify: `public/prospector.html`
- Modify: `public/gap-analyzer.html` (if it has a sidebar)
- Modify: `public/bulk-claim.html` (if it has a sidebar)

- [ ] **Step 1: Add nav item to `index.html`**

In `public/index.html`, find the sidebar nav section. After the BD Analytics link, add:

```html
<a href="/lead-scanner" class="nav-item"><span class="nav-icon">🎯</span> Lead Scanner</a>
```

- [ ] **Step 2: Add nav item to `prospector.html`**

Check if `prospector.html` has a sidebar nav. If yes, add the same link in the same relative position. If no sidebar, skip.

- [ ] **Step 3: Check gap-analyzer.html and bulk-claim.html**

```bash
grep -l "nav-item\|sidebar" C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/public/gap-analyzer.html C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector/public/bulk-claim.html 2>/dev/null
```

Add the nav item to any file that has a sidebar nav.

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/index.html public/prospector.html public/gap-analyzer.html public/bulk-claim.html
git commit -m "feat: add Lead Scanner nav item to all BD Hub pages"
```

---

## Task 8: Final end-to-end verification

- [ ] **Step 1: Full happy path**

1. Open `http://localhost:3000/lead-scanner`
2. Scan a business URL you haven't pushed before
3. Verify all scraped fields populate correctly
4. Verify dupe check shows "No duplicates found"
5. Click COLLECT BOUNTY
6. Verify "See You Space Cowboy..." bar with correct business name
7. Click "View lead in SF ↗" — confirm lead exists in SF with correct fields
8. Confirm Lead has Urgent field set
9. Session counter in sidebar increments

- [ ] **Step 2: Dupe happy path**

1. Scan the same URL again
2. Confirm dupe is detected with SF link
3. Confirm push button is disabled
4. Click "Push Anyway" — confirm button unlocks
5. Push — confirm another lead is created (intentionally)

- [ ] **Step 3: Nav check**

Visit Dashboard, Prospector, and any other pages — confirm "🎯 Lead Scanner" nav item appears and links correctly.

- [ ] **Step 4: Final commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add -A
git commit -m "feat: Lead Scanner complete — Bebop theme, scrape, dupe check, SF push"
```
