# Prospector Interactive Map — Design Spec

**Date:** 2026-04-15  
**Project:** BD Hub · Prospector Tool  
**File:** `projects/groupon/CoS_prospector/`

---

## Overview

Add a geographic city/market selector to the Prospector tool using Leaflet.js. A California map with city pins becomes the default landing state and the primary way to set your search territory. The existing sub-region pills and category/search controls are preserved below it.

Two market groups:
- **LA + 6 SoCal cities** — outdoor/adventure category list for SoCal non-LA cities
- **San Francisco** — 11 sub-regions, each with their own category list (similar to LA)

---

## Markets

### SoCal Markets (8 total)

| City | Lat | Lng | Sub-regions | Category Type |
|------|-----|-----|-------------|---------------|
| LA | 34.0522 | -118.2437 | All 13 existing | Full list |
| Bakersfield | 35.3733 | -119.0187 | None | Outdoor/Adventure only |
| Santa Barbara | 34.4208 | -119.6982 | None | Outdoor/Adventure only |
| Ventura | 34.2783 | -119.2929 | None | Outdoor/Adventure only |
| Inland Empire | 34.0556 | -117.1825 | None | Outdoor/Adventure only |
| Orange County | 33.7175 | -117.8311 | None | Outdoor/Adventure only |
| San Diego | 32.7157 | -117.1611 | None | Outdoor/Adventure only |

### San Francisco Market (1 market, 11 sub-regions)

| Sub-region | Lat | Lng |
|------------|-----|-----|
| SF - Central | 37.7749 | -122.4194 |
| SF - North | 37.8000 | -122.4200 |
| SF - South | 37.7370 | -122.4120 |
| SF - West | 37.7600 | -122.4900 |
| SF - East Bay | 37.7749 | -122.2480 |
| SF - Berkeley | 37.8716 | -122.2727 |
| SF - Oakland | 37.8044 | -122.2711 |
| SF - Outer East Bay | 37.6879 | -122.0651 |
| SF - Marin County | 37.9637 | -122.5311 |
| SF - Peninsula | 37.5630 | -122.0430 |
| SF - Silicon Valley | 37.3861 | -122.0839 |

SF market pin location on main map: lat 37.75, lng -122.4 (city center). Clicking it selects SF and reveals all 11 sub-region pills.

---

## UI Design

### 1. Main Content Area — Landing State (replaces empty state box)

Before any search is run, the main content area shows a full Leaflet.js tile map (OpenStreetMap) spanning the entire results area. The map is centered on California (~lat 37.0, lng -120.0, zoom 6) to show both NorCal (SF) and SoCal markets. Shows labeled city pin markers for all markets (LA, SF, and the 6 SoCal cities).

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
- **SF selected** → shows all 11 SF sub-region pills + Select All button (same behavior as LA)
- **Any other SoCal city selected** → shows a single pre-selected pill for that city (e.g., "San Diego") styled distinctly (light blue background). User can proceed directly to category + search.

The section label updates to reflect the selected city: "Sub-regions — LA" or "Region — San Diego".

---

## Data / Server Changes

### New regions in `SHOPPING_LIST` (`server.js`)

**6 new SoCal single-regions** — each gets the outdoor/adventure category list only:

```js
{ name: 'Bakersfield',    lat: 35.3733, lng: -119.0187, categories: OUTDOOR_CATEGORIES },
{ name: 'Santa Barbara',  lat: 34.4208, lng: -119.6982, categories: OUTDOOR_CATEGORIES },
{ name: 'Ventura',        lat: 34.2783, lng: -119.2929, categories: OUTDOOR_CATEGORIES },
{ name: 'Inland Empire',  lat: 34.0556, lng: -117.1825, categories: OUTDOOR_CATEGORIES },
{ name: 'Orange County',  lat: 33.7175, lng: -117.8311, categories: OUTDOOR_CATEGORIES },
{ name: 'San Diego',      lat: 32.7157, lng: -117.1611, categories: OUTDOOR_CATEGORIES },
```

Where `OUTDOOR_CATEGORIES` is the following shared constant (extract to top of file):

```js
const OUTDOOR_CATEGORIES = [
  'Alpine Slide Park','Amusement Park','Amusement Park Ride',
  'Arboretum / Botanical Garden','Boat - Motor','Boat - Sail',
  'Bungee Jumping','Climbing - outdoor','Dolphin Watching','Fishing',
  'Golf - Mini Golf','Golf - Recreational',
  'Horse Back Riding - Recreational','Horse Back Riding - Training',
  'Hot Air Balloon','Jet Ski','Kayaking - Recreational','Leisure park',
  'On A Boat / Cruise','Parachuting / Skydiving',
  'Parachuting / Skydiving - Tandem','Paragliding / Hang Gliding',
  'Parasailing','Pontoon Boat Rental','Roller Coasters',
  'Sailing - Recreational','Tour - Boat','Waterpark',
  'Whale / Wildlife Watching','White Water Rafting',
  'Wind Tunnel / Skydiving - Indoor','Zip-Line','Zoo / Animal Park',
];
```

**11 new SF sub-regions** — each has its own category list (see SF Category Lists section below).

### City → Region Mapping (client-side, `app-prospector.js`)

Add a `CITY_MAP` constant:

```js
const CITY_MAP = {
  'LA': ['Beverly Hills & WeHo','Central Valley','Coastal','Downtown & East',
         'Greater South LA','Hollywood & Silver Lake','Long Beach','NoHo & Burbank',
         'Pasadena & San Gabriel Valley','Santa Clarita & North County',
         'South Bay','West Valley & Calabasas','Westside'],
  'SF': ['SF - Central','SF - North','SF - South','SF - West',
         'SF - East Bay','SF - Berkeley','SF - Oakland','SF - Outer East Bay',
         'SF - Marin County','SF - Peninsula','SF - Silicon Valley'],
  'Bakersfield':   ['Bakersfield'],
  'Santa Barbara': ['Santa Barbara'],
  'Ventura':       ['Ventura'],
  'Inland Empire': ['Inland Empire'],
  'Orange County': ['Orange County'],
  'San Diego':     ['San Diego'],
};
```

When a city is selected, `regionsData` is filtered to only those regions whose `name` is in `CITY_MAP[city]`. The region pills re-render accordingly.

### SF Category Lists (per sub-region)

```js
// SF - Central
['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks',
 'Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater',
 'Climbing','Cosmetic Injections','Driving, Racing, Riding','Escape Room',
 'Eyelashes, Eyebrow','Facial','Golf','HVAC Services','Hair Services - Color Highlights',
 'Hamman & Saunas','Head Spa','Massage','Massage - Couples','Museums & Galleries',
 'Nail Services','Pampering Package','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Smog Check','Spa - Day Pass','Trampoline','Waxing',"Zoo's & Animal Attractions"]

// SF - North
['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing',
 'Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing',
 'Cosmetic Injections','Driving, Racing, Riding','Escape Room','Golf','HVAC Services',
 'Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Pampering Package','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"]

// SF - South
['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks',
 'Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater',
 'Climbing','Driving, Racing, Riding','Escape Room','HVAC Services',
 'Hamman & Saunas','Head Spa','Indoor Play Area','Massage - Couples',
 'Museums & Galleries','Nail Services','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"]

// SF - West
['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing',
 'Bowling','Cinema / Movie Theater','Climbing','Driving, Racing, Riding',
 'Escape Room','Golf','HVAC Services','Hamman & Saunas','Head Spa',
 'Massage - Couples','Nail Services','Parking',
 'Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"]

// SF - East Bay
['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks',
 'Arcade','Auto','Axe Throwing','Bowling','Chiropractic / Osteopathy',
 'Cinema / Movie Theater','Climbing','Cosmetic Injections','Courses - Art',
 'Driving, Racing, Riding','Escape Room','Eyelashes, Eyebrow','Facial',
 'Fishing','Golf','HVAC Services','Hair Services - Color Highlights',
 'Hamman & Saunas','Hangover IV','Head Spa','Home Cleaning & Maintenance',
 'Horseback Riding','Hydro Colon Therapy','Indoor Play Area',
 'Massage','Massage - Couples','Nail Services','Oil Change','Parking',
 'Photoshoot','Pilates','Skating','Smog Check','Spa - Day Pass',
 'Tanning','Trampoline','Vet','Waterpark','Waxing','Window Tinting',
 "Zoo's & Animal Attractions"]

// SF - Berkeley
['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing',
 'Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing',
 'Driving, Racing, Riding','Escape Room','Golf','HVAC Services',
 'Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"]

// SF - Oakland
['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks',
 'Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater',
 'Climbing','Cosmetic Injections','Driving, Racing, Riding','Escape Room',
 'Eyelashes, Eyebrow','Facial','Floating - Isolation Tank / Sensory Deprivation',
 'Golf','HVAC Services','Hamman & Saunas','Head Spa',
 'Indoor Play Area','Massage - Couples','Museums & Galleries','Nail Services',
 'Oil Change','Pampering Package','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Shooting','Smog Check','Spa - Day Pass','Trampoline','Waxing',
 'Window Tinting',"Zoo's & Animal Attractions"]

// SF - Outer East Bay
['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing',
 'Bowling','Cinema / Movie Theater','Climbing','Cosmetic Injections',
 'Driving, Racing, Riding','Escape Room','Facial','Golf','HVAC Services',
 'Hamman & Saunas','Head Spa','Massage - Couples','Nail Services',
 'Oil Change','Parking','Smog Check','Spa - Day Pass','Trampoline',
 'Waterpark',"Zoo's & Animal Attractions"]

// SF - Marin County
['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks',
 'Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater',
 'Climbing','Driving, Racing, Riding','Escape Room','Golf','HVAC Services',
 'Hamman & Saunas','Head Spa','Massage - Couples','Nail Services',
 'Oil Change','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"]

// SF - Peninsula
['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing',
 'Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing',
 'Cosmetic Injections','Courses - Art','Driving, Racing, Riding','Escape Room',
 'Facial','Golf','HVAC Services','Hair Services - Color Highlights',
 'Hamman & Saunas','Head Spa','Hot Air Balloon','Indoor Play Area',
 'Massage','Massage - Couples','Nail Services','Oil Change','Pampering Package','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Smog Check','Spa - Day Pass','Trampoline','Waterpark','Waxing',
 "Zoo's & Animal Attractions"]

// SF - Silicon Valley
['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing',
 'Bowling','Cinema / Movie Theater','Climbing','Driving, Racing, Riding',
 'Escape Room','Golf','HVAC Services','Hamman & Saunas','Head Spa',
 'Massage - Couples','Nail Services','Parking',
 'African','American Food','Asian','BBQ & Southern','Brazilian','Buffet',
 'Casual Dining','Chicken / Buffalo Wing','Chinese','European','French',
 'Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian',
 'Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern',
 'Pizza','Seafood','Steakhouse','Thai & Vietnamese',
 'Smog Check','Spa - Day Pass','Trampoline','Waterpark','Waxing',
 "Zoo's & Animal Attractions"]
```

### New YELP_MAP entries needed

These outdoor/adventure categories don't have Yelp aliases yet and need to be added to `YELP_MAP`:

```js
'Alpine Slide Park': 'skiing',
'Amusement Park': 'amusementparks',
'Amusement Park Ride': 'amusementparks',
'Arboretum / Botanical Garden': 'botanicalgardens',
'Boat - Motor': 'boatrentals',
'Boat - Sail': 'sailing',
'Bungee Jumping': 'bungeejumping',
'Climbing - outdoor': 'rockclimbing',
'Dolphin Watching': 'whalewatching',
'Fishing': 'fishing',
'Golf - Mini Golf': 'minigolf',
'Golf - Recreational': 'golf',
'Horse Back Riding - Recreational': 'horsebackriding',
'Horse Back Riding - Training': 'horsebackriding',
'Jet Ski': 'jetskis',
'Kayaking - Recreational': 'kayaking',
'Leisure park': 'parks',
'On A Boat / Cruise': 'boatcharters',
'Parachuting / Skydiving - Tandem': 'skydiving',
'Paragliding / Hang Gliding': 'hanggliding',
'Parasailing': 'parasailing',
'Pontoon Boat Rental': 'boatrentals',
'Roller Coasters': 'amusementparks',
'Sailing - Recreational': 'sailing',
'Tour - Boat': 'boatcharters',
'Whale / Wildlife Watching': 'whalewatching',
'White Water Rafting': 'rafting',
'Wind Tunnel / Skydiving - Indoor': 'skydiving',
'Zoo / Animal Park': 'zoos',
// SF-specific new categories
'Eyelashes, Eyebrow': 'eyelashservice',
'Hangover IV': 'ivhydration',
'Home Cleaning & Maintenance': 'homecleaning',
'Photoshoot': 'photographers',
'Vet': 'veterinarians',
'Shooting': 'guns_ammo',
```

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

## Category Lists

- **6 non-LA SoCal cities**: use `OUTDOOR_CATEGORIES` (33 outdoor/adventure TG categories only — no food, no beauty/wellness services)
- **SF sub-regions**: each has its own category list as defined in the SF Category Lists section above
- **LA sub-regions**: unchanged (existing lists)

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
| `server.js` | Add `OUTDOOR_CATEGORIES` const; add 6 SoCal + 11 SF entries to `SHOPPING_LIST`; add new YELP_MAP entries |
| `prospector.html` | Add Leaflet CDN links; add main map container; add "Change Market" button to topbar |
| `app-prospector.js` | Add `CITY_MAP`; add city selection logic; add Leaflet map init (main + sidebar mini); update region pill rendering; update landing/results state toggle |
| `shared.css` | Minor: map container styles, city pill styles, market section label |

---

## Out of Scope

- No server-side changes to the search API (regions are passed by name, same as today)
- No changes to the detail panel, push-to-SF flow, or any other Prospector features
- No persistence of selected city to localStorage (resets on page load)
