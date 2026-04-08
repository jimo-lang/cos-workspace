# LA House Accounts Card — Design Spec

**Date:** 2026-04-08  
**Status:** Approved  
**Project:** BD Hub (`projects/groupon/CoS_prospector/`)

---

## Overview

A new dashboard card that shows all LA accounts that have dropped to house queues, regardless of which rep previously owned them. Complements "The Drop" (which is scoped to 5 watched reps) by giving a broader view of the full LA opportunity pool.

---

## Placement

Below The Drop card on the BD Hub dashboard (`public/index.html`).

---

## Backend

### New endpoint: `GET /api/la-accounts?days=N`

- `days` param: 1 (default), 3, or 7 — drives the cutoff date
- SOQL:
  ```sql
  SELECT Id, Name, Phone, Owner.Name, OwnerId,
         Previous_Account_Owner__r.Name,
         Acct_Owner_Change_Date__c,
         Account_Status__c, Sales_Pipeline_Stage__c,
         Division__r.Name
  FROM Account
  WHERE Division__r.Name = 'Los Angeles'
    AND Acct_Owner_Change_Date__c >= {cutoffDate}
    AND Owner.Alias LIKE '%house%'
  ORDER BY Acct_Owner_Change_Date__c DESC
  ```
- Response shape mirrors `/api/account-watch`: `{ accounts: [...], fetchedAt }`
- Server-side cache: 2 minutes, keyed by `days` value (separate from The Drop cache). Cache vars: `laAccountsCache`, `laAccountsCacheTime`.
- Cutoff formula: `cutoff.setDate(cutoff.getDate() - (days - 1))` — so `days=1` = today only, `days=3` = last 3 calendar days, `days=7` = last 7 calendar days.
- `Owner.Alias LIKE '%house%'` is a heuristic inherited from The Drop and validated against the Groupon SF org. If house queue aliases change, this filter must be updated in both endpoints.
- Stale response on SF error (same pattern as account-watch)
- Reuses existing `POST /api/account-watch/claim` endpoint for claiming — no new claim route needed. **Important:** the claim handler currently only invalidates `accountWatchCache` (The Drop's cache). It must also invalidate `laAccountsCache` so claimed accounts disappear from this card within the next poll cycle.

---

## Frontend

### Polling
- Frontend polls `GET /api/la-accounts?days=N` every 2 minutes (`LAHA_POLL_MS = 2 * 60 * 1000`), matching the server cache TTL.
- On window change: refetch immediately and reset the "seen IDs" baseline — accounts from the expanded window should not trigger new badges.

### Card header
- Title: "LA House Accounts"
- Window selector: Today / 3 Days / 7 Days (localStorage key: `laha-window`, default: `'1'`)

### Table columns
| Account Name | Previous Owner | Status | Pipeline Stage | Date | Action |
|---|---|---|---|---|---|
| Clickable SF link | Rep name | Account_Status__c | Sales_Pipeline_Stage__c | Acct_Owner_Change_Date__c | Claim button |

### Filtering
- **Previous owner pills**: dynamically built from the returned dataset (not a fixed list like The Drop)
- Active pill stored in localStorage key `laha-rep-filter`
- Clicking active pill deselects (toggle behavior)

### Claim button
- Per-row "Claim" button, calls `POST /api/account-watch/claim` with `accountId`
- Disabled if account already claimed (same localStorage-based claimed list, key: `laha-claimed`)
- On success: button text changes to "Claimed ✓", row moves to Claimed section below table

### Claimed section
- Below the main table — shows accounts you've claimed with SF links + timestamp
- Persists to localStorage (`laha-claimed`)
- Clear button to reset

### New badge
- Pulsing green badge + row highlight for accounts arriving after page load
- × to dismiss individual badge

### Empty / error states
- Empty: "No accounts in the LA house queue" message
- Stale: same stale indicator pattern as The Drop
- SF unavailable: error banner with last known data if available

### No sound, no notifications
- Sound toggle and Web Audio API chime are explicitly excluded

---

## localStorage Keys

| Key | Value | Purpose |
|---|---|---|
| `laha-window` | `'1'` / `'3'` / `'7'` | Day window selection (default `'1'`) |
| `laha-rep-filter` | rep name or `''` (default `''`) | Active previous-owner pill filter |
| `laha-claimed` | JSON array (default `[]`) | Claimed accounts list |

---

## Files Changed

| File | Change |
|---|---|
| `server.js` | Add `GET /api/la-accounts` route + cache vars |
| `public/index.html` | Add LA House Accounts card HTML below The Drop |
| `public/app-hub.js` | Add `laha*` functions (poll, render, claim, controls) |
| `public/shared.css` | Reuse existing Drop styles — no new CSS expected |

---

## Out of Scope

- Sound / push notifications
- LA-only toggle (card is already scoped to LA)
- New claim API endpoint (reuses existing `/api/account-watch/claim`)
