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

Configured as a constant in `server.js`:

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

Ordered by `Acct_Owner_Change_Date__c DESC`.

SOQL:
```sql
SELECT Id, Name, Phone, Owner.Name, OwnerId,
       Previous_Account_Owner__c, Acct_Owner_Change_Date__c,
       Account_Status__c, Sales_Pipeline_Stage__c
FROM Account
WHERE Previous_Account_Owner__c IN ('Rory Darnay','Micah Pepper','Katie Grass','Evan Hargis','Joshua Atwood')
AND Acct_Owner_Change_Date__c = TODAY
ORDER BY Acct_Owner_Change_Date__c DESC
```

- Cached server-side for 2 minutes (same pattern as `/api/dashboard`)
- Returns: `{ accounts: [...], fetchedAt: ISO string }`

---

**`POST /api/account-watch/claim`**

Body: `{ accountId: string }`

- Fetches Justin's SF user ID on first call via `SELECT Id FROM User WHERE Username = 'jimo@groupon.com'`, caches it
- PATCHes `Account.OwnerId` to Justin's user ID via SF REST API
- Returns: `{ success: boolean, accountId, error? }`

---

### Frontend

**Placement:** Full-width card inserted between the KPI strip and the Rep Activity card in `index.html`.

**Polling:** `setInterval` every 2 minutes. On each poll, compares returned account IDs against the set seen on the previous fetch. New IDs trigger:
1. Green highlight + pulsing "New" badge on the row
2. Browser push notification (if permission granted)

**Notification permission:** Requested once on page load via `Notification.requestPermission()`. Result stored in `localStorage` so the prompt is only shown once. If denied, the hub panel still works — browser notifications are silently skipped.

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

- **Green rows** = new since last poll
- **"New" badge** in header shows count of new accounts since page load
- **Claim button** → calls `POST /api/account-watch/claim` → on success, row updates to "Owned by you", button removed, toast shown
- **Empty state** shown when no accounts released today

---

## Data Flow

```
Page load
  → request notification permission (once)
  → GET /api/account-watch
  → render all accounts, store IDs as "seen"

Every 2 min
  → GET /api/account-watch
  → diff against seen IDs
  → new accounts → highlight row + fire browser notification
  → update seen IDs

Claim click
  → POST /api/account-watch/claim { accountId }
  → success → update row UI + toast
  → failure → toast error
```

---

## Files Changed

| File | Change |
|---|---|
| `server.js` | Add `WATCHED_REPS` constant, `/api/account-watch` GET, `/api/account-watch/claim` POST, SF user ID caching |
| `public/index.html` | Add Available Accounts card between KPI strip and Rep Activity |
| `public/app-hub.js` | Add `initAccountWatch()`, polling loop, `renderAccountWatch()`, `claimAccount()`, notification logic |
| `public/shared.css` | Add `.account-watch-*` styles, `.row-new` highlight |

---

## Error Handling

- SF unavailable on poll → show last cached result with stale indicator; no notification fired
- Claim fails → toast error with SF error message; row stays claimable
- Notification permission denied → silently skip notifications; hub panel unaffected
- No accounts today → empty state shown (not an error)

---

## Out of Scope

- Assigning to other reps (claim-for-self only)
- Persistent notification history / missed alerts log
- Configuring watched reps from the UI (server constant only)
- Watching for accounts released on prior days
