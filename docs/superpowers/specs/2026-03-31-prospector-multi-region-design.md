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

- A **"Select All"** toggle button (full width, matches existing button style)
- **13 region pills** — one per `SHOPPING_LIST` entry, using the existing `.filter-chip` / `.filter-chip.active` style
- A **counter line** beneath: `X region(s) selected` in muted text
- Search button stays disabled until ≥1 region selected + category chosen

Selecting "Select All" when none/some are active → selects all. Selecting "Select All" when all are active → deselects all.

### 2. Category Dropdown

- Populates with the **union** of categories across all selected regions
- Re-populates on every region selection change; resets selected category
- Gap severity sort and badge display unchanged (`— N% gap`, critical bold)
- Search button re-disables when region selection changes until a new category is picked

### 3. Search & Merge Logic

On search:
1. Identify selected regions that include the chosen category in their shopping list — skip any that don't
2. Fire **parallel** `GET /api/search` requests, one per qualifying region (existing endpoint, no server changes)
3. Merge all result arrays; deduplicate by `business.id` (keep first occurrence)
4. Display merged list in the table as today

### 4. Load More

- Per-region pagination offsets tracked in a `Map<regionName, offset>`
- "Load More" fires another round of parallel requests advancing each region's offset
- Regions with no remaining results are skipped in subsequent rounds
- Button hides when all regions are exhausted

---

## Files Changed

| File | Change |
|---|---|
| `public/prospector.html` | Replace region `<select>` with pills container |
| `public/app-prospector.js` | Multi-region state, parallel search, merge/dedup, per-region offset tracking |
| `server.js` | No changes required |

---

## Out of Scope

- Cross-region inventory gap aggregation
- Region grouping or saved region presets
- Any changes to The Drop or BD Hub dashboard
