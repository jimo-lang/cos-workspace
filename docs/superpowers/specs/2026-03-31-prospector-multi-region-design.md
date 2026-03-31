# Prospector Multi-Region Selection

**Date:** 2026-03-31
**Project:** BD Hub — Prospector
**Status:** Approved for implementation

## Problem

The Prospector currently limits searches to one region at a time. Users cannot search a category across multiple regions or all regions simultaneously, requiring repeated searches to cover the full PDS territory.

## Solution

Replace the single-region dropdown with a multi-select pill interface. Users can select one region, a few, or all 13 at once. Searches fire in parallel across all selected regions and results are merged into a single deduplicated list.

---

## Design

### 1. UI — Region Selection (sidebar)

Replace `<select id="region-select">` with:

- A **"Select All" / "Deselect All"** toggle button (full width, matches existing button style). Binary behavior: when fewer than all regions are selected (including zero), clicking selects all; when all regions are selected, clicking deselects all. No indeterminate state.
- **13 region pills** — one per `SHOPPING_LIST` entry, using the existing `.filter-chip` / `.filter-chip.active` style. Pills wrap to multiple rows at the default sidebar width (~2–3 per row).
- A **counter line** beneath: `X region(s) selected` in muted text
- Search button stays disabled until ≥1 region selected + category chosen
- **Initial state:** no regions pre-selected; category dropdown empty; Search button disabled

### 2. Category Dropdown

- Populates with the **union** of categories across all selected regions (any category available in at least one selected region)
- After the user selects a category, a note beneath the dropdown shows: **"X of Y selected regions include this category"** — so the user knows how many regions will actually be searched
- On region selection change: re-populate the category union; retain the currently selected category if it still appears in the new union, otherwise reset to empty
- Gap severity sort and badge display unchanged (`— N% gap`, critical bold)
- Search button re-disables only if the selected category is no longer in the new union

### 3. Search & Merge Logic

On search:
1. Identify selected regions that include the chosen category in their shopping list — skip any that don't
2. Fire **parallel** `GET /api/search` requests, one per qualifying region (existing endpoint, no server changes)
3. Merge all result arrays; deduplicate by `business.id` keeping first occurrence — a business appearing near a region boundary may be returned by multiple regions; showing it once is correct and intentional
4. Display merged list in the table as today

**Error handling:** if one or more parallel requests fail (network error, Yelp rate limit, etc.), display partial results from the regions that succeeded and show a toast: "Search failed for N region(s) — showing partial results." Partial success is acceptable; total failure (all requests fail) shows an error state as today.

### 4. Load More

- Per-region pagination offsets tracked in a `Map<regionName, offset>`
- "Load More" fires another round of parallel requests advancing each region's offset
- A region is considered exhausted when its last response returned 0 results; exhausted regions are skipped in subsequent rounds
- Button hides when all qualifying regions are exhausted

---

## Files Changed

| File | Change |
|---|---|
| `public/prospector.html` | Replace region `<select>` with pills container |
| `public/app-prospector.js` | Multi-region state, parallel search, merge/dedup, per-region offset tracking, error handling |
| `server.js` | No changes required |

---

## Out of Scope

- Cross-region inventory gap aggregation
- Region grouping or saved region presets
- Any changes to The Drop or BD Hub dashboard
