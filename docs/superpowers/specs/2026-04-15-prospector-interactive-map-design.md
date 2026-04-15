# Prospector Interactive Map — Design Spec

**Date:** 2026-04-15  
**Project:** BD Hub · Prospector Tool  
**File:** `projects/groupon/CoS_prospector/`

---

## Overview

Add a geographic city/market selector to the Prospector tool using Leaflet.js. A SoCal map with 7 clickable city pins becomes the default landing state and the primary way to set your search territory. The existing sub-region pills and category/search controls are preserved below it.

---

## The 7 Markets

| City | Lat | Lng | Sub-regions |
|------|-----|-----|-------------|
| Bakersfield | 35.3733 | -119.0187 | None (single region) |
| Santa Barbara | 34.4208 | -119.6982 | None (single region) |
| Ventura | 34.2783 | -119.2929 | None (single region) |
| LA | 34.0522 | -118.2437 | All 13 existing regions |
| Inland Empire | 34.0556 | -117.1825 | None (single region) |
| Orange County | 33.7175 | -117.8311 | None (single region) |
| San Diego | 32.7157 | -117.1611 | None (single region) |

---

## UI Design

### 1. Main Content Area — Landing State (replaces empty state box)

Before any search is run, the main content area shows a full Leaflet.js tile map (OpenStreetMap) spanning the entire results area. The map is centered on SoCal (~lat 33.9, lng -118.2, zoom 7) and shows 7 labeled city pin markers.

- Clicking a pin selects that city market and transitions the view to the results table (same as today, but now pre-filtered to that market's regions)
- A hint bar at the bottom of the map reads: "Click a city to set your market · then pick a category and search"
- Once a search runs, the map is hidden and the results table takes over (same as today)
- A small "Change Market" button in the toolbar re-opens the map (resets to landing state)

### 2. Sidebar — New "Market" Section

A new section is added at the **top** of the sidebar filter controls, above the existing "Region" section.

**Section header:** "Market"

**List/Map toggle** (two small buttons — List | Map):
- **List view** (default): 7 city pills rendered as `.filter-chip` buttons, same style as existing region pills. Only one city can be active at a time.
- **Map view**: A collapsible mini Leaflet.js map, 160px tall, renders inside the sidebar. Same 7 pins. Clicking a pin selects that city.

Selecting a city (via pill or sidebar map pin or main map pin) always:
1. Highlights that city pill as active
2. Updates the "Region" section below

### 3. Sidebar — Region Section (preserved, updated)

The existing "Region" pills section remains unchanged in behavior with one addition:

- **LA selected** → shows all 13 existing sub-region pills with Select All button (current behavior)
- **Any other city selected** → shows a single pre-selected pill for that city (e.g., "San Diego") styled distinctly (light blue background). User can proceed directly to category + search.

The section label updates to reflect the selected city: "Sub-regions — LA" or "Region — San Diego".

---

## Data / Server Changes

### New regions in `SHOPPING_LIST` (`server.js`)

Add 6 new entries with the same full category list as existing LA regions (copy from Beverly Hills & WeHo as the baseline):

```js
{ name: 'Bakersfield',    lat: 35.3733, lng: -119.0187, categories: [...full list] },
{ name: 'Santa Barbara',  lat: 34.4208, lng: -119.6982, categories: [...full list] },
{ name: 'Ventura',        lat: 34.2783, lng: -119.2929, categories: [...full list] },
{ name: 'Inland Empire',  lat: 34.0556, lng: -117.1825, categories: [...full list] },
{ name: 'Orange County',  lat: 33.7175, lng: -117.8311, categories: [...full list] },
{ name: 'San Diego',      lat: 32.7157, lng: -117.1611, categories: [...full list] },
```

### City → Region Mapping (client-side, `app-prospector.js`)

Add a `CITY_MAP` constant:

```js
const CITY_MAP = {
  'LA': ['Beverly Hills & WeHo','Central Valley','Coastal','Downtown & East',
         'Greater South LA','Hollywood & Silver Lake','Long Beach','NoHo & Burbank',
         'Pasadena & San Gabriel Valley','Santa Clarita & North County',
         'South Bay','West Valley & Calabasas','Westside'],
  'Bakersfield':   ['Bakersfield'],
  'Santa Barbara': ['Santa Barbara'],
  'Ventura':       ['Ventura'],
  'Inland Empire': ['Inland Empire'],
  'Orange County': ['Orange County'],
  'San Diego':     ['San Diego'],
};
```

When a city is selected, `regionsData` is filtered to only those regions whose `name` is in `CITY_MAP[city]`. The region pills re-render accordingly.

### Leaflet.js

Load via CDN in `prospector.html`:
```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
```

---

## DOM Structure — Landing / Results State Toggle

Two sibling containers inside `.main`, after the `.topbar`:

```html
<div id="map-state">   <!-- shown on landing, hidden after first search -->
  <div id="main-map"></div>
  <div class="map-hint">Click a city to set your market · then pick a category and search</div>
</div>
<div class="split-view" id="split-view" style="display:none">  <!-- shown after search -->
  <div class="table-wrap" id="content">...</div>
  <div class="detail-panel" id="detail-panel">...</div>
</div>
```

Toggle logic:
- On search run: `#map-state` → `display:none`, `#split-view` → `display:flex`
- On "Change Market": `#split-view` → `display:none`, `#map-state` → `display:flex`, results cleared, detail panel closed

Both map surfaces (main map + sidebar mini-map + sidebar city pills) always sync to the same `selectedCity` variable. Selecting a city on any surface calls the shared `selectCity(name)` function.

## Sync Between Map Surfaces

A single `selectCity(name)` function handles all city selection regardless of source (main map pin, sidebar pill, sidebar mini-map pin). It:
1. Sets `selectedCity = name`
2. Updates all city pill active states
3. Filters `regionsData` to `CITY_MAP[name]`
4. Re-renders region pills
5. Pans main map to city coordinates (if map state is visible)

## Category List for New Cities

All 6 new non-LA cities use the **full union of all existing region categories** — copy the category array from `Pasadena & San Gabriel Valley` which has the widest set (~60 categories). This ensures no categories are missing for new markets.

## Technical Notes

- **Sidebar mini-map init**: call `map.invalidateSize()` after the 220ms CSS transition completes (the sidebar map container animates open). Use `setTimeout(() => sidebarMap.invalidateSize(), 230)`.
- **CITY_MAP name safety**: on `init()`, assert that every name in `CITY_MAP['LA']` exists in `regionsData`. Log a warning if any don't match.
- **"Change Market" button**: placed in the topbar immediately after the breadcrumb, before `toolbar-info`. Hidden when map state is active; visible when results state is active.
- **`logo-sub` text**: remains "Pacific South · LA" — updating it per city is out of scope.
- **Deep-links**: existing `?category=` deep-link continues to work; city is always LA by default. Adding `?city=` param is out of scope.
- **Toggle button style**: two small buttons styled as a paired toggle (similar to `.filter-chip` but side-by-side with shared border radius), labels "List" and "Map". Active state uses dark fill (`background:#1d1d1f; color:#fff`).

## Interaction Flow

```
Land on /prospector
  → Full SoCal map shown (no results yet)
  → User clicks "LA" pin on main map (or sidebar pill/map)
    → LA highlighted in sidebar (all 3 surfaces sync)
    → All 13 sub-region pills appear below
    → User selects regions, picks category, hits Search
    → #map-state hides, #split-view appears with results

  → User clicks "San Diego" pin
    → San Diego highlighted in sidebar  
    → Single "San Diego" region pill shown (pre-selected)
    → User picks category, hits Search
    → #map-state hides, #split-view appears

User wants to change market mid-session
  → Clicks "Change Market" button in topbar
    → #split-view hides, #map-state re-appears
    → Results cleared, detail panel closed
    → Process repeats
```

---

## Files Changed

| File | Change |
|------|--------|
| `server.js` | Add 6 new entries to `SHOPPING_LIST` |
| `prospector.html` | Add Leaflet CDN links; add main map container; add "Change Market" button to topbar |
| `app-prospector.js` | Add `CITY_MAP`; add city selection logic; add Leaflet map init (main + sidebar mini); update region pill rendering; update landing/results state toggle |
| `shared.css` | Minor: map container styles, city pill styles, market section label |

---

## Out of Scope

- No server-side changes to the search API (regions are passed by name, same as today)
- No changes to the detail panel, push-to-SF flow, or any other Prospector features
- No persistence of selected city to localStorage (resets on page load)
