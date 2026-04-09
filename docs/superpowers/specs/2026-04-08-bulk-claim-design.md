# "Gotta Claim 'Em All" — Bulk Claim Page Design Spec

**Date:** 2026-04-08  
**Status:** Approved  
**Project:** BD Hub (`projects/groupon/CoS_prospector/`)

---

## Overview

A standalone `/bulk-claim` page that lets Justin search, filter, and bulk-select LA house accounts, then claim them all at once in Salesforce. Pokémon-themed UI ("Gotta Claim 'Em All"). Complements the one-by-one claiming on the LA House Accounts card.

---

## Page Route & Files

| File | Purpose |
|---|---|
| `public/bulk-claim.html` | New page, served at `GET /bulk-claim` |
| `public/app-bulk-claim.js` | All JS for the page |
| `server.js` | New `GET /api/la-accounts-all` endpoint + static route for the new page |
| `public/shared.css` | No changes — page uses its own inline styles |

The page is self-contained with its own CSS (Pokémon theme diverges from the dashboard's look). It links back to the dashboard via "← Dashboard".

---

## Backend

### New endpoint: `GET /api/la-accounts-all`

Same SOQL as `GET /api/la-accounts` but **no date filter** — returns all LA house accounts regardless of `Acct_Owner_Change_Date__c`.

```sql
SELECT Id, Name, Phone, BillingCity, BillingState,
       Owner.Name, OwnerId,
       Previous_Account_Owner__r.Name,
       Acct_Owner_Change_Date__c,
       Account_Status__c, Sales_Pipeline_Stage__c,
       Division__r.Name
FROM Account
WHERE Owner.Alias LIKE '%house%'
  AND BillingState = 'CA'
  AND (BillingCity LIKE '%Los Angeles%'
    OR BillingCity LIKE '%Santa Monica%'
    OR BillingCity LIKE '%Venice%'
    OR BillingCity LIKE '%Marina del Rey%'
    OR BillingCity LIKE '%Long Beach%'
    OR BillingCity LIKE '%Malibu%'
    OR BillingCity LIKE '%Redondo Beach%'
    OR BillingCity LIKE '%Manhattan Beach%'
    OR BillingCity LIKE '%Hermosa Beach%'
    OR BillingCity LIKE '%Torrance%'
    OR BillingCity LIKE '%Hawthorne%'
    OR BillingCity LIKE '%El Segundo%')
ORDER BY Name
```

- **Why billing address instead of Division__r.Name:** Division field is null on house accounts in the Groupon SF org — billing address is the reliable LA filter.
- **Cache:** 5-minute server-side cache (single key, no `days` param). Cache var: `laAccountsAllCache`, `laAccountsAllCacheTime`.
- **Response shape:** `{ accounts: [...], fetchedAt, total }` where each account has: `{ id, name, phone, city, prevOwner, changeDate, status, pipelineStage }`
- **Stale + 503 patterns:** same as other endpoints
- **Claiming:** reuses existing `POST /api/account-watch/claim`. Claim handler must also invalidate `laAccountsAllCache`.
- **Static route:** `GET /bulk-claim` serves `public/bulk-claim.html`

---

## Frontend

### Page structure

```
┌─ Top Nav ──────────────────────────────────────────────────┐
│  ← Dashboard   |   Gotta Claim 'Em All   |  312 in the wild│
├─ Pokédex Filter ───────────────────────────────────────────┤
│  🔍 [keyword input]   [active tag ×]                       │
├─ Stats row ────────────────────────────────────────────────┤
│  Showing N accounts · X selected       0 / 312 caught      │
├─ Table ────────────────────────────────────────────────────┤
│  ☐  | Account | City | Prev. Trainer | Status             │
│  ☑  | ...     | ...  | ...           | ...               │
├─ [sticky bottom bar when ≥1 selected] ─────────────────────┤
│  ⚪ X selected · ready to catch   [Release all] [⚡ CLAIM] │
└────────────────────────────────────────────────────────────┘
```

### Top nav (Pokémon themed)
- Red/black Pokéball gradient header with pixel-font title "Gotta Claim 'Em All"
- Subtitle: "LA House Accounts · Bulk Claimer"
- "← Dashboard" back link
- "X in the wild" badge showing total account count

### Pokédex filter bar
- Text input — filters account name in real-time (client-side), case-insensitive
- Active keyword shown as a dismissable tag
- No server round-trip on filter — all data loaded once on page load

### Table
- Columns: ☐ | Account Name | City | Prev. Trainer | Status
- "Select All" checkbox in header — selects all currently visible (filtered) rows
- Clicking an already-selected "Select All" deselects all visible rows
- Each row has an individual checkbox
- Selected rows highlighted with gold left border
- Status shown as Pokémon-type-styled pills (e.g., "Unclaimed", "Low Capacity")

### Sticky selection bar
- Hidden when 0 rows selected; appears when ≥1 selected
- Shows: spinning Pokéball icon · "X accounts selected · ready to catch"
- "Release all" button — clears all selections
- "⚡ CLAIM 'EM ALL" button — opens confirmation modal

### Confirmation modal
- "A wild X accounts appeared!"
- Body: "You're about to claim X Salesforce accounts and assign them to yourself. This cannot be undone in bulk."
- Buttons: "Run away" (cancel) | "⚡ CATCH!" (confirm)

### Progress view (replaces table during claiming)
- Shows: "Catching X of Y…"
- Live list of results: ✓ Account Name (success) / ✗ Account Name — error message (failure)
- After all done: summary "Caught X · Failed Y"
- Failed accounts get a "Retry" button
- On complete: "← Back to Pokédex" link reloads table

### Empty / error states
- No matches: "No Pokémon found for '[keyword]'"
- SF unavailable: red error banner, retry button
- Loading: Pokéball spinner

---

## Claiming Logic

- Claims are fired **sequentially** (not parallel) via `POST /api/account-watch/claim`
- Sequential prevents SF rate-limit issues and gives per-account feedback
- Each claim: on success → row shows ✓; on failure → row shows ✗ + error
- Already-claimed accounts (in `localStorage` from either card) shown as "✓ Already yours" and excluded from the claim run

---

## localStorage

No new localStorage keys. The page is stateless — selections reset on reload. Already-claimed account IDs are read from `laha-claimed` and `aw-claimed` to pre-mark rows, but the bulk-claim page does not write to these keys (the claim endpoint response triggers a page-level in-memory update only).

---

## "Caught" counter

- Tracks claims made in the current page session (in-memory only)
- Shown in stats row as "X / total caught"
- Resets on page reload

---

## Out of Scope

- Persistent "caught" history across sessions
- Undo / bulk release
- Sorting / column ordering
- Pagination (all accounts loaded at once — expected max ~300-400)
- Integration into the main dashboard (deferred — user may add later)
