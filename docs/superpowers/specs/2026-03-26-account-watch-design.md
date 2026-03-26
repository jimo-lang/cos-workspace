# Account Watch — Design Spec

**Date:** 2026-03-26
**Project:** BD Hub (`projects/groupon/CoS_prospector/`)
**Author:** Justin Imo
**Status:** Approved for implementation

---

## Overview

Account Watch is a feature added to the BD Hub dashboard that monitors Salesforce for accounts released from five specific watched reps' ownership. When an account falls out of a watched rep's name (tracked via `Previous_Account_Owner__c`), Justin is notified within ~2 minutes — via a live hub panel and a browser push notification — and can claim the account directly from the hub with one click.

---

## Problem

Certain reps at Groupon hold accounts for a limited time. When those accounts are released (deassigned), they become available for other reps to claim. Justin needs to know immediately when this happens so he gets first dibs before others.

---

## Watched Reps

Configured as a constant in `server.js`. Names must match `Previous_Account_Owner__c` values exactly (case-sensitive). When building the SOQL IN clause, names are single-quoted and comma-joined dynamically from this array. If a name ever contains an apostrophe, it must be escaped as `\'` in the SOQL string.

```js
const WATCHED_REPS = [
  'Rory Darnay',
  'Micah Pepper',
  'Katie Grass',
  'Evan Hargis',
  'Joshua Atwood',
];
```

---

## Architecture

### Server

**`GET /api/account-watch`**

Queries Salesforce for accounts where:
- `Previous_Account_Owner__c` IN `WATCHED_REPS`
- `Acct_Owner_Change_Date__c = TODAY`

SOQL (IN list built dynamically from `WATCHED_REPS`):
```sql
SELECT Id, Name, Phone, Owner.Name, OwnerId,
       Previous_Account_Owner__c, Acct_Owner_Change_Date__c,
       Account_Status__c, Sales_Pipeline_Stage__c
FROM Account
WHERE Previous_Account_Owner__c IN ('Rory Darnay','Micah Pepper','Katie Grass','Evan Hargis','Joshua Atwood')
AND Acct_Owner_Change_Date__c = TODAY
ORDER BY Acct_Owner_Change_Date__c DESC
```

Note: `Acct_Owner_Change_Date__c` is a Date field (not Datetime), so all accounts released today share the same value. The `ORDER BY` does not guarantee a stable intra-day sort — row order within a day is arbitrary. This does not affect correctness; the "New" badge logic relies on ID diffing, not sort order.

- Cached server-side for 2 minutes (same pattern as `/api/dashboard`)
- Returns: `{ accounts: [...], fetchedAt: ISO string }`

---

**`POST /api/account-watch/claim`**

Body: `{ accountId: string }`

- Validates `accountId` matches SF ID format (`/^[a-zA-Z0-9]{15,18}$/`) — returns 400 immediately if not
- Uses Justin's SF user ID from `sfCache.currentUserId` (see getSFCreds extension below)
- PATCHes `Account.OwnerId` to Justin's user ID via SF REST API: `PATCH /services/data/v60.0/sobjects/Account/{accountId}`
- Returns: `{ success: boolean, accountId, error? }`

**Extension to `getSFCreds()`:** The existing function already queries `SELECT Name FROM User WHERE Username = 'jimo@groupon.com'`. Extend this single query to also fetch `Id`: `SELECT Id, Name FROM User WHERE Username = 'jimo@groupon.com'`. Store `Id` as `sfCache.currentUserId` alongside the existing `sfCache.currentUserName`. No second network call needed.

---

### Frontend

**Placement:** Full-width card inserted between the KPI strip and the Rep Activity card in `index.html`, immediately after the `<div class="kpi-strip kpi-strip-7">` closing tag and before the Rep Activity `<div class="card">`.

**Polling:** `setInterval` every 2 minutes. On each poll, compares returned account IDs against the set seen on the previous fetch. New IDs trigger:
1. Green highlight + pulsing "New" badge on the row
2. Browser push notification (if permission granted)

Note: the seen-IDs set is initialized from the page-load fetch. Accounts that arrived while the tab was closed are not highlighted as new on reload — they appear as normal rows. This is intentional and out of scope to change.

**Notification permission:** On page load, check `localStorage.getItem('notif-asked')`. If not set, call `Notification.requestPermission()` and set `notif-asked=1` in localStorage regardless of outcome. This avoids redundant async calls on subsequent loads. The browser natively blocks repeat prompts, but skipping the call entirely is cleaner. If permission is denied, browser notifications are silently skipped; the hub panel is unaffected.

**Notification format:**
> BD Hub — Account Available
> [Account Name] — was [Previous Owner]
> *(click to focus tab)*

---

### UI — Available Accounts Card

```
┌─────────────────────────────────────────────────────────────────┐
│ Available Accounts          [3 new]            Updated 1 min ago │
│ Watching: Rory Darnay · Micah Pepper · Katie Grass · ...        │
├──────────────────┬──────────────┬──────────────┬───────┬────────┤
│ Account          │ Was Owned By │ Current Owner│ Status│        │
├──────────────────┼──────────────┼──────────────┼───────┼────────┤
│ 🟢 Nobu LA       │ Rory Darnay  │ Unassigned   │ Pros. │ Claim  │
│ 🟢 SoulCycle BH  │ Katie Grass  │ Unassigned   │ Pros. │ Claim  │
│    Yamashiro     │ Evan Hargis  │ Unassigned   │ Pros. │ Claim  │
└──────────────────┴──────────────┴──────────────┴───────┴────────┘
```

- **Green rows** = new since last poll (`.row-new` CSS class)
- **"New" badge** in header accumulates across all polls since page load (e.g., `[3 new]`). Includes a small × dismiss button that resets the count to zero and clears all `.row-new` highlights without reloading.
- **Claim button** is disabled immediately on click (prevents double-submit); re-enabled only on failure. On success: row updates to "Owned by you", button removed, toast shown.
- **Stale indicator:** if the last poll returned an SF error, the "Updated X min ago" timestamp turns `var(--text-muted)` color and appends "(stale)". Stale state and empty state can coexist — both render simultaneously if applicable.
- **Empty state** shown when no accounts released today

---

## Data Flow

```
Page load
  → check localStorage for notif-asked; if not set, request permission + set flag
  → GET /api/account-watch
  → render all accounts, store IDs as "seen" (baseline — not highlighted as new)

Every 2 min
  → GET /api/account-watch
  → diff against seen IDs
  → new accounts → highlight row (.row-new) + fire browser notification
  → update seen IDs + refresh timestamp

Claim click
  → disable Claim button immediately
  → POST /api/account-watch/claim { accountId }
  → success → add accountId to client-side claimedIds Set
             → update row to "Owned by you", remove button, toast success
  → failure → re-enable button, toast error with SF message

On subsequent polls
  → accounts in claimedIds render as "Owned by you" (button absent)
  → claimedIds entries are excluded from the new-ID diff (no re-highlight, no re-notification)
  → claimedIds persists in memory for the lifetime of the page session
```

---

## Files Changed

| File | Change |
|---|---|
| `server.js` | Add `WATCHED_REPS` constant; extend `getSFCreds()` to fetch and cache `currentUserId`; add `GET /api/account-watch`; add `POST /api/account-watch/claim` with accountId validation |
| `public/index.html` | Add Available Accounts card after `kpi-strip-7` div, before Rep Activity card |
| `public/app-hub.js` | Add `initAccountWatch()`, 2-min polling loop, `renderAccountWatch()`, `claimAccount()`, notification permission logic |
| `public/shared.css` | Add `.row-new` green highlight, stale timestamp style |

---

## Error Handling

- SF unavailable on poll → show last cached result; timestamp turns muted and appends "(stale)"; no notification fired
- Claim fails → toast error with SF error message; Claim button re-enabled; row stays claimable
- Claim receives invalid accountId format → server returns 400; frontend shows toast error
- Notification permission denied → silently skip notifications; hub panel unaffected
- No accounts today → empty state shown (not an error)

---

## Out of Scope

- Assigning to other reps (claim-for-self only)
- Persistent notification history / missed alerts log
- Configuring watched reps from the UI (server constant only)
- Watching for accounts released on prior days
- Accounts dropped while the hub tab is closed will not be highlighted as new on next page load
