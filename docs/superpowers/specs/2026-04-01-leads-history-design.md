# BD Hub — Prospector Leads History

**Date:** 2026-04-01
**Project:** BD Hub
**Status:** Approved for implementation

## Problem

The "Prospector Leads" card shows a weekly bar chart of leads pushed via the Prospector tool, but it resets every Monday and has no history. There is no way to see cumulative prospecting activity over time.

## Solution

Query Salesforce directly for leads created by Justin. Expand the existing Prospector Leads card with a toggleable history log showing every lead ever pushed, defaulting to the last 30 days with an option to load all time.

---

## Design

### 1. API — `GET /api/leads-history`

New Express endpoint. Query params:
- `days` (integer, default `30`) — number of days back to query. `days=0` means all time (no date filter).

SF SOQL query — built dynamically on the server:
- When `days > 0`: append `AND CreatedDate >= LAST_N_DAYS:${days}` (integer inlined directly into the string)
- When `days === 0`: omit the date clause entirely (returns all time)

```sql
-- days=30 example:
SELECT Id, Company, Description, CreatedDate
FROM Lead
WHERE CreatedById = '005Uj000009CP77IAG'
  AND CreatedDate >= LAST_N_DAYS:30
ORDER BY CreatedDate DESC

-- days=0 (all time):
SELECT Id, Company, Description, CreatedDate
FROM Lead
WHERE CreatedById = '005Uj000009CP77IAG'
ORDER BY CreatedDate DESC
```

`Category` and `Region` are parsed from the `Description` field using the known format `"... Category: X | Region: Y | ..."`. If parsing fails (malformed or missing Description), both fields fall back to `""` — the table renders a blank cell rather than crashing.

Response shape:
```json
[
  {
    "id": "00QXX...",
    "name": "Company Name",
    "category": "Massage",
    "region": "South Bay",
    "createdDate": "2026-03-30T18:22:00.000Z",
    "sfUrl": "https://groupon-dev.lightning.force.com/lightning/r/Lead/00QXX.../view"
  }
]
```

Server-side cache: 2 minutes, keyed by `days` value so 30-day and all-time results are cached independently:
```javascript
let leadsHistoryCache = {}; // { [days]: { data, ts } }
// hit: leadsHistoryCache[days] && Date.now() - leadsHistoryCache[days].ts < 120000
// write: leadsHistoryCache[days] = { data: results, ts: Date.now() }
```
Auth via existing `getSFCreds()`.

**Error handling:** If SF is unavailable, return `{ error: "...", cached: false }` with HTTP 503. Client shows a stale indicator.

### 2. UI — Expanded Leads Card

The existing Prospector Leads card structure:

```
┌─────────────────────────────────┐
│ Prospector Leads  [X this week] │  ← existing weekly summary (unchanged)
│ [bar chart by category]         │
│                                 │
│ [▼ View History]                │  ← new toggle button
├─────────────────────────────────┤
│ Date  │ Business │ Cat │ Reg │ ↗ │  ← expandable table (hidden by default)
│ ...                             │
│ [Load All Time]                 │  ← fires days=0 request
│ [▲ Hide History]                │
└─────────────────────────────────┘
```

**Toggle behavior:**
- "View History" button fires `GET /api/leads-history?days=30` on first open (lazy load — not on page load)
- Subsequent opens use cached results until page refresh
- "Load All Time" replaces the 30-day results with a `days=0` request
- Open/closed state persisted to `localStorage` key `leads-history-open`
- If open on page load, auto-fetches on load

**Table columns:** Date (formatted `Mar 30`), Business (truncated to ~25 chars), Category, Region, SF link (↗ icon)

**Loading state:** Spinner in place of table while fetching

**Empty state:** "No leads found in this period" message

**Error state:** "Could not load history — SF unavailable" with retry button

---

## Files Changed

| File | Change |
|---|---|
| `server.js` | Add `GET /api/leads-history` endpoint + cache |
| `public/index.html` | Add toggle button + history table container to Prospector Leads card |
| `public/app-hub.js` | Add `renderLeadsHistory()`, fetch logic, toggle wiring, localStorage state |

---

## Out of Scope

- Editing or deleting leads from the history view
- Filtering history by category or region
- Pagination (scroll is sufficient for typical volumes)
- Any changes to Prospector or The Drop
