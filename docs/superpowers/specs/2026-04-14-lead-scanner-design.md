# Lead Scanner — Design Spec
**Date:** 2026-04-14  
**Project:** BD Hub · Pacific South  
**Status:** Approved for implementation

---

## Overview

Lead Scanner is a dedicated page in BD Hub (`/lead-scanner`) that lets a BD rep paste any business website URL, scrape contact intelligence from it, review and edit the extracted fields, check for Salesforce duplicates, and push a new Lead directly to SF — all without touching the native Salesforce form.

The page uses a **Cowboy Bebop** theme: ISSP terminal aesthetic, WANTED poster for the lead record, episode title card header, woolongs bounty value, "See You Space Cowboy..." success bar after each push.

---

## User Flow

1. Rep pastes a business website URL into the ISSP Terminal input and clicks **SCAN TARGET**
2. Server scrapes the URL and returns extracted fields with confidence levels
3. Rep reviews pre-filled fields in the WANTED poster form — edits anything flagged or missing
4. Dupe check runs automatically in the right panel — surfaces any existing SF Lead by phone, company name, or website domain
5. If dupe found: rep chooses **View Only** (opens SF link) or **Push Anyway** (acknowledges and proceeds)
6. Rep clicks **COLLECT BOUNTY** — lead is created in SF
7. Success bar appears: *"See You Space Cowboy... '[Business Name]' was pushed to Salesforce."* with a direct link to the new Lead record

---

## Architecture

### New files
- `public/lead-scanner.html` — page markup (Bebop theme)
- `public/app-lead-scanner.js` — page JS (scrape, dupe check, push, success state)

### New server routes
- `GET /api/scrape?url=<url>` — fetch + parse target URL, return extracted fields + confidence
- `GET /api/lead-check-dupe?phone=&company=&domain=` — SOQL query for existing Leads

### Existing route reused
- `POST /api/leads` — unchanged; Lead Scanner sends same payload format as Prospector

### New sidebar nav entry
Added to both `index.html` and `prospector.html` sidebars:
```html
<a href="/lead-scanner" class="nav-item"><span class="nav-icon">🎯</span> Lead Scanner</a>
```

---

## Scraping (`GET /api/scrape`)

Server fetches the target URL with axios, parses HTML with **cheerio**. Extraction strategy per field:

| Field | Primary source | Fallback | Confidence |
|---|---|---|---|
| Company | `og:site_name`, JSON-LD `name` | `<title>`, `<h1>` | High / Medium |
| Phone | `tel:` href links | Regex `\(?\d{3}\)?[\s.-]\d{3}[\s.-]\d{4}` in page text | High / Medium |
| Street | JSON-LD `address.streetAddress` | Schema.org `streetAddress` meta | High / Low |
| City | JSON-LD `address.addressLocality` | Parsed from street string | High / Low |
| State | JSON-LD `address.addressRegion` | Parsed from street string | High / Low |
| Zip | JSON-LD `address.postalCode` | Regex 5-digit zip near address | High / Medium |
| Website | Canonical URL / `og:url` | Input URL | High |
| First/Last Name | JSON-LD `employee.name`, contact page text | — | Low |
| Notes | `og:description`, `<meta name="description">` | First `<p>` text | Medium |

**Confidence levels:**
- `confirmed` — found via structured data (JSON-LD, schema.org)
- `review` — found via regex or heuristic parsing
- (no badge) — not found; field left empty for manual entry

Response shape:
```json
{
  "fields": {
    "company": { "value": "Zatoichi BBQ", "confidence": "confirmed" },
    "phone":   { "value": "(323) 555-0147", "confidence": "confirmed" },
    "street":  { "value": "4812 S Figueroa St", "confidence": "review" },
    "city":    { "value": "Los Angeles", "confidence": "confirmed" },
    "state":   { "value": "CA", "confidence": "confirmed" },
    "zip":     { "value": "90037", "confidence": "confirmed" },
    "website": { "value": "https://zatoichibbq.com", "confidence": "confirmed" },
    "firstName": { "value": "", "confidence": null },
    "lastName":  { "value": "", "confidence": null },
    "notes":   { "value": "Korean-Japanese BBQ fusion...", "confidence": "review" }
  },
  "extractedCount": 7,
  "reviewCount": 2
}
```

---

## Dupe Detection (`GET /api/lead-check-dupe`)

Runs automatically after scrape. SOQL query checks existing Leads for any of:
- Phone match (LIKE pattern — strip non-digits from both sides, then query `LIKE '%digits%'` since SF stores numbers in varied formats)
- Company name match (case-insensitive, `LIKE '%name%'`)
- Website domain match (strip `www.`, check `LIKE '%domain%'`)

```sql
SELECT Id, Name, Company, Phone, Website, CreatedDate, OwnerId
FROM Lead
WHERE Phone = :phone
   OR (Company LIKE :companyPattern)
   OR (Website LIKE :domainPattern)
LIMIT 5
```

**If dupe(s) found:** right panel shows orange dupe card with company name, created date, owner, and a "View in SF ↗" link. Two action buttons: **View Only** and **Push Anyway** (requires explicit click to unlock the push button).

**If clear:** right panel shows green "✓ No duplicates found" and push button is active immediately.

---

## Lead Payload (POST /api/leads)

```json
{
  "businesses": [{
    "name":    "<company>",
    "phone":   "<phone>",
    "address": "<street>",
    "city":    "<city>",
    "state":   "<state>",
    "zip":     "<zip>",
    "yelpUrl": "<website>"   // server maps this to SF Website field — field key inherited from Prospector, not Yelp-specific
  }],
  "category": "Lead Scanner",
  "region":   "LA"
}
```

Fixed fields set by server (unchanged from Prospector):
- `Country: 'US'`
- `Feature_Country__c: 'US'`
- `Status: 'Open - Not Contacted'`
- `LeadSource: 'Web'`
- `LastName: lastName || '--'`

**New field added:**
- `Urgent__c: true` — auto-set on every Lead Scanner push. **Field name must be verified first** — implementation plan should start with a SOQL DESCRIBE on the Lead object to confirm the exact API name before wiring up.

---

## Success State

On successful push, the SF REST API returns the new Lead ID. The success bar renders:

> 🚀 *"See You Space Cowboy... '[Business Name]' was pushed to Salesforce."*  &nbsp; **View lead in SF ↗**

Link: `https://groupon-dev.lightning.force.com/lightning/r/Lead/{id}/view`

The form resets to empty, ready for the next URL. Session lead count in the sidebar increments.

---

## UI Layout

### Page header
- Session counter (increments per push, resets on page load)
- "Session NNN · ISSP Bounty Intelligence" eyebrow
- "LEAD SCANNER" title in Bebas Neue
- Bebop quote subtitle

### ISSP Terminal (full width)
- macOS-style terminal window with traffic light dots
- URL input + SCAN TARGET button
- Status line: "N fields extracted · N flagged for review · [dupe status]"

### Two-column section below terminal
**Left — WANTED Poster (extracted fields):**
- "WANTED / ISSP · Inter Solar System Police · Lead Record" header
- Fields grid: Company, Phone, Street (full width), City, Zip, First Name, Last Name, Website, Notes
- Confidence badges on each field
- Woolongs bounty bar at bottom (decorative, based on category)

**Right — Action Panel:**
- ISSP Database Check card (dupe result)
- Submit card:
  - COLLECT BOUNTY button (orange, full width)
  - Urgent auto-checked indicator (read-only checkbox, always true)
  - "Open native SF form instead" ghost button
  - SF field metadata footer (Country, Status, LeadSource, Urgent__c)

### Sidebar additions
- "🎯 Lead Scanner" nav item
- Session stats: today's leads pushed, dupes caught, SF status
- *"Whatever happens, happens."* footer quote

---

## Theme Reference

| Element | Value |
|---|---|
| Background | `#06080f` |
| Panel | `#0f1420` |
| Orange (action) | `#d4621e` |
| Teal (data/intel) | `#2a8899` |
| Gold (bounty) | `#c8a840` |
| Primary font | Bebas Neue (headers) |
| Mono font | Space Mono (labels, data) |
| Quote font | Special Elite (italic quotes) |
| Starfield | CSS radial gradients |
| CRT overlay | repeating-linear-gradient scanlines |

---

## Dependencies

- `cheerio` — HTML parsing for scrape route (new npm dependency)
- `axios` — already in use for SF API calls; also used for fetching target URLs
- No other new dependencies

---

## Error States

- **Fetch failure** (timeout, DNS, non-HTML): ISSP terminal shows "TARGET UNREACHABLE — check URL and try again" in red. No fields populated.
- **Partial scrape** (auth-gated pages, JS-heavy SPAs): fields that couldn't be extracted are left empty with no badge. Rep fills manually.
- **SF push failure**: error message shown below COLLECT BOUNTY button. Form data preserved so rep can retry.
- **`LastName` = `'--'`**: intentional fallback when no contact name is found. Matches Prospector behavior — known/accepted in Groupon SF org.

---

## Out of Scope

- OAuth / login detection for scraped pages (pages behind auth will return partial/empty data gracefully)
- Bulk URL scanning (one URL at a time)
- AI-assisted extraction (pure HTML parsing only)
- Email capture (not a SF Lead required field, added to notes if found)
