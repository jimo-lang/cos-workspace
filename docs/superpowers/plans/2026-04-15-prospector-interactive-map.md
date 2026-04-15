# Prospector Interactive Map Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a Leaflet.js California map to the Prospector tool — clickable city/market pins on landing, SF as a new market with 11 sub-regions, and 6 new SoCal single-region cities with outdoor/adventure categories.

**Architecture:** A `CITY_MAP` constant groups regions by market. A shared `selectCity(name)` function coordinates all three selection surfaces (main map pins, sidebar city pills, sidebar mini-map pins). Landing state shows a full-CA Leaflet map; running a search swaps it out for the existing results table.

**Tech Stack:** Vanilla JS, Node.js/Express, Leaflet.js 1.9.4 (CDN), OpenStreetMap tiles

**Spec:** `docs/superpowers/specs/2026-04-15-prospector-interactive-map-design.md`

---

## File Map

| File | What changes |
|------|-------------|
| `server.js` | Add `OUTDOOR_CATEGORIES` const + 17 new SHOPPING_LIST entries + 30 new YELP_MAP aliases |
| `public/prospector.html` | Leaflet CDN, `#map-state` landing container, Market sidebar section, Change Market button |
| `public/app-prospector.js` | `CITY_MAP`, `selectedCity`, `selectCity()`, refactor `buildRegionPills` → `renderRegionPills()`, Leaflet init (main + sidebar mini), state toggle logic |
| `public/shared.css` | Market section styles, city pill, mini-map container, map-hint bar |

---

## Task 1: Server — new regions and YELP_MAP aliases

**Files:**
- Modify: `server.js` (lines 87–181)

- [ ] **Step 1.1: Add `OUTDOOR_CATEGORIES` constant above SHOPPING_LIST (line 87)**

Insert before `const SHOPPING_LIST = [`:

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

- [ ] **Step 1.2: Append 6 SoCal single-regions to the end of `SHOPPING_LIST` (before the closing `]`)**

```js
  {
    name: 'Bakersfield', lat: 35.3733, lng: -119.0187,
    categories: OUTDOOR_CATEGORIES,
  },
  {
    name: 'Santa Barbara', lat: 34.4208, lng: -119.6982,
    categories: OUTDOOR_CATEGORIES,
  },
  {
    name: 'Ventura', lat: 34.2783, lng: -119.2929,
    categories: OUTDOOR_CATEGORIES,
  },
  {
    name: 'Inland Empire', lat: 34.0556, lng: -117.1825,
    categories: OUTDOOR_CATEGORIES,
  },
  {
    name: 'Orange County', lat: 33.7175, lng: -117.8311,
    categories: OUTDOOR_CATEGORIES,
  },
  {
    name: 'San Diego', lat: 32.7157, lng: -117.1611,
    categories: OUTDOOR_CATEGORIES,
  },
```

- [ ] **Step 1.3: Append 11 SF sub-regions to `SHOPPING_LIST`**

```js
  {
    name: 'SF - Central', lat: 37.7749, lng: -122.4194,
    categories: ['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing','Cosmetic Injections','Driving, Racing, Riding','Escape Room','Eyelashes, Eyebrow','Facial','Golf','HVAC Services','Hair Services - Color Highlights','Hamman & Saunas','Head Spa','Massage','Massage - Couples','Museums & Galleries','Nail Services','Pampering Package','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Smog Check','Spa - Day Pass','Trampoline','Waxing',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - North', lat: 37.8000, lng: -122.4200,
    categories: ['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing','Cosmetic Injections','Driving, Racing, Riding','Escape Room','Golf','HVAC Services','Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Pampering Package','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - South', lat: 37.7370, lng: -122.4120,
    categories: ['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing','Driving, Racing, Riding','Escape Room','HVAC Services','Hamman & Saunas','Head Spa','Indoor Play Area','Massage - Couples','Museums & Galleries','Nail Services','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - West', lat: 37.7600, lng: -122.4900,
    categories: ['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Cinema / Movie Theater','Climbing','Driving, Racing, Riding','Escape Room','Golf','HVAC Services','Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Parking','Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - East Bay', lat: 37.7749, lng: -122.2480,
    categories: ['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks','Arcade','Auto','Axe Throwing','Bowling','Chiropractic / Osteopathy','Cinema / Movie Theater','Climbing','Cosmetic Injections','Courses - Art','Driving, Racing, Riding','Escape Room','Eyelashes, Eyebrow','Facial','Fishing','Golf','HVAC Services','Hair Services - Color Highlights','Hamman & Saunas','Hangover IV','Head Spa','Home Cleaning & Maintenance','Horseback Riding','Hydro Colon Therapy','Indoor Play Area','Massage','Massage - Couples','Nail Services','Oil Change','Parking','Photoshoot','Pilates','Skating','Smog Check','Spa - Day Pass','Tanning','Trampoline','Vet','Waterpark','Waxing','Window Tinting',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - Berkeley', lat: 37.8716, lng: -122.2727,
    categories: ['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing','Driving, Racing, Riding','Escape Room','Golf','HVAC Services','Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - Oakland', lat: 37.8044, lng: -122.2711,
    categories: ['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing','Cosmetic Injections','Driving, Racing, Riding','Escape Room','Eyelashes, Eyebrow','Facial','Floating - Isolation Tank / Sensory Deprivation','Golf','HVAC Services','Hamman & Saunas','Head Spa','Indoor Play Area','Massage - Couples','Museums & Galleries','Nail Services','Oil Change','Pampering Package','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Shooting','Smog Check','Spa - Day Pass','Trampoline','Waxing','Window Tinting',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - Outer East Bay', lat: 37.6879, lng: -122.0651,
    categories: ['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Cinema / Movie Theater','Climbing','Cosmetic Injections','Driving, Racing, Riding','Escape Room','Facial','Golf','HVAC Services','Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Oil Change','Parking','Smog Check','Spa - Day Pass','Trampoline','Waterpark',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - Marin County', lat: 37.9637, lng: -122.5311,
    categories: ['Adventure & Thrill Activities','Alcohol Tastings & Tours','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing','Driving, Racing, Riding','Escape Room','Golf','HVAC Services','Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Oil Change','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Smog Check','Spa - Day Pass','Trampoline',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - Peninsula', lat: 37.5630, lng: -122.0430,
    categories: ['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Brunch & Breakfast','Cinema / Movie Theater','Climbing','Cosmetic Injections','Courses - Art','Driving, Racing, Riding','Escape Room','Facial','Golf','HVAC Services','Hair Services - Color Highlights','Hamman & Saunas','Head Spa','Hot Air Balloon','Indoor Play Area','Massage','Massage - Couples','Nail Services','Oil Change','Pampering Package','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Smog Check','Spa - Day Pass','Trampoline','Waterpark','Waxing',"Zoo's & Animal Attractions"],
  },
  {
    name: 'SF - Silicon Valley', lat: 37.3861, lng: -122.0839,
    categories: ['Adventure & Thrill Activities','Amusement & Theme Parks','Arcade','Axe Throwing','Bowling','Cinema / Movie Theater','Climbing','Driving, Racing, Riding','Escape Room','Golf','HVAC Services','Hamman & Saunas','Head Spa','Massage - Couples','Nail Services','Parking','African','American Food','Asian','BBQ & Southern','Brazilian','Buffet','Casual Dining','Chicken / Buffalo Wing','Chinese','European','French','Hawaiian & Poke','Healthy Food','Indian','Irish & British','Italian','Japanese','Korean','Latin American','Mediterranean','Mexican','Middle Eastern','Pizza','Seafood','Steakhouse','Thai & Vietnamese','Smog Check','Spa - Day Pass','Trampoline','Waterpark','Waxing',"Zoo's & Animal Attractions"],
  },
```

- [ ] **Step 1.4: Add new YELP_MAP entries (append to end of `YELP_MAP` object, before closing `}`)**

```js
  // Outdoor/adventure categories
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
  // SF-specific categories
  'Eyelashes, Eyebrow': 'eyelashservice',
  'Hangover IV': 'ivhydration',
  'Home Cleaning & Maintenance': 'homecleaning',
  'Photoshoot': 'photographers',
  'Vet': 'veterinarians',
  'Shooting': 'guns_ammo',
  'Horseback Riding': 'horsebackriding',
  'Parachuting / Skydiving': 'skydiving',
```

- [ ] **Step 1.5: Verify server starts and /api/regions returns 30 regions**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
node server.js &
curl http://localhost:3000/api/regions | node -e "const d=require('fs').readFileSync('/dev/stdin','utf8'); const r=JSON.parse(d); console.log('Total regions:', r.length); console.log('Sample new:', r.filter(x=>x.name==='San Diego'||x.name==='SF - Central').map(x=>({name:x.name,cats:x.categories.length})));"
```
Expected: `Total regions: 30`, SF - Central with ~57 categories, San Diego with 33 categories.

Kill the server after testing: `pkill -f "node server.js"` (or find the PID via `netstat -aon | grep ':3000'` on Windows and kill it)

- [ ] **Step 1.6: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add server.js
git commit -m "feat: add 17 new regions to SHOPPING_LIST (6 SoCal outdoor, 11 SF) + YELP_MAP aliases"
```

---

## Task 2: CSS — market section + map containers

**Files:**
- Modify: `public/shared.css` (append at end)

- [ ] **Step 2.1: Append new styles to `shared.css`**

```css
/* ─── Prospector: Market section (city-level selector) ──────────────────────── */
.market-section {
  padding: 8px 12px 0;
  border-bottom: 0.5px solid rgba(0,0,0,.08);
  flex-shrink: 0;
}
.market-section-header {
  font-size: 9px; font-weight: 700; color: var(--text-muted);
  text-transform: uppercase; letter-spacing: .06em; margin-bottom: 6px;
}
.market-toggle {
  display: flex; gap: 3px; margin-bottom: 7px;
}
.market-toggle-btn {
  flex: 1; padding: 4px 0; font-size: 10px; font-weight: 600;
  border: 0.5px solid rgba(0,0,0,.14); border-radius: 5px;
  cursor: pointer; font-family: inherit; transition: all .1s;
  background: rgba(255,255,255,.7); color: #666;
}
.market-toggle-btn.active {
  background: #1d1d1f; color: #fff; border-color: #1d1d1f;
}
.city-pills-container {
  display: flex; flex-wrap: wrap; gap: 4px; padding-bottom: 8px;
}
/* city pills reuse .filter-chip from prospector.html — no new class needed */

/* Sidebar mini-map container */
.sidebar-mini-map-wrap {
  height: 0; overflow: hidden;
  transition: height .22s ease; flex-shrink: 0;
}
.sidebar-mini-map-wrap.open { height: 160px; }
#sidebar-mini-map { width: 100%; height: 160px; }

/* ─── Prospector: Landing map state ─────────────────────────────────────────── */
#map-state {
  flex: 1; display: flex; flex-direction: column; min-height: 0;
}
#main-map { flex: 1; }
.map-hint {
  flex-shrink: 0; padding: 7px 14px;
  background: rgba(255,255,255,.72);
  border-top: 0.5px solid rgba(0,0,0,.06);
  font-size: 11px; color: var(--text-muted); text-align: center;
}

/* Change Market button */
.change-market-btn {
  padding: 5px 11px;
  background: rgba(255,255,255,.8); border: 0.5px solid rgba(0,0,0,.15);
  border-radius: 7px; font-size: 11px; font-weight: 500;
  cursor: pointer; font-family: inherit; color: var(--text-secondary);
  transition: background .1s; white-space: nowrap;
}
.change-market-btn:hover { background: #fff; color: var(--text); }

/* Region section label */
#regions-section-label {
  font-size: 9px; font-weight: 700; color: var(--text-muted);
  text-transform: uppercase; letter-spacing: .06em;
  padding: 0 0 4px 0; display: block;
}
/* Single-region city pill (pre-selected, light blue) */
.filter-chip.city-single {
  background: rgba(10,132,255,.1); color: var(--indigo);
  border-color: rgba(10,132,255,.25);
}
```

- [ ] **Step 2.2: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/shared.css
git commit -m "feat: add CSS for market section, city pills, Leaflet map containers"
```

---

## Task 3: HTML — Leaflet CDN + new sidebar section + map state container

**Files:**
- Modify: `public/prospector.html`

- [ ] **Step 3.1: Add Leaflet CDN links in `<head>` (after the existing `<link rel="stylesheet" href="shared.css">` line)**

```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
```

- [ ] **Step 3.2: Add Market section to sidebar**

In `prospector.html`, locate the sidebar filter section — the `<div style="border-top:0.5px solid rgba(0,0,0,.1);padding:8px 12px 0">` that contains the "Search" header. Insert the new Market section **immediately before** that div:

```html
<!-- Market selector (city-level) -->
<div class="market-section">
  <div class="market-section-header">Market</div>
  <div class="market-toggle">
    <button class="market-toggle-btn active" id="market-list-btn">List</button>
    <button class="market-toggle-btn" id="market-map-btn">Map</button>
  </div>
  <!-- List view: city pills -->
  <div class="city-pills-container" id="city-pills-container">
    <button class="filter-chip active" data-city="LA">LA</button>
    <button class="filter-chip" data-city="SF">SF</button>
    <button class="filter-chip" data-city="Bakersfield">Bakersfield</button>
    <button class="filter-chip" data-city="Santa Barbara">Santa Barbara</button>
    <button class="filter-chip" data-city="Ventura">Ventura</button>
    <button class="filter-chip" data-city="Inland Empire">Inland Empire</button>
    <button class="filter-chip" data-city="Orange County">Orange County</button>
    <button class="filter-chip" data-city="San Diego">San Diego</button>
  </div>
  <!-- Mini-map view (toggled) -->
  <div class="sidebar-mini-map-wrap" id="sidebar-mini-map-wrap">
    <div id="sidebar-mini-map"></div>
  </div>
</div>
```

- [ ] **Step 3.3: Add a `<span id="regions-section-label">` to the existing Region section header**

Locate `<label>Region</label>` (or the "Region" filter-section-header div) inside `.sidebar-filters`. Replace it with:

```html
<span id="regions-section-label" class="filter-section-header">Sub-regions — LA</span>
```

(Keep the `select-all-regions-btn` and `region-pills` div that follow it — don't remove those.)

- [ ] **Step 3.4: Replace the main content area's initial state**

Inside `.main`, find:
```html
<div class="split-view">
  <div id="content" class="table-wrap">
    <div class="state-box">
      <div class="icon">🔍</div>
      <p>Choose a region and category from the sidebar,<br>then click <strong>Search Yelp</strong>.</p>
    </div>
  </div>
  ...
```

Replace with:
```html
<!-- Landing: full CA map (shown before first search) -->
<div id="map-state" style="display:flex">
  <div id="main-map"></div>
  <div class="map-hint">Click a city to set your market · then pick a category and search</div>
</div>

<!-- Results: split-view table (shown after search runs) -->
<div class="split-view" id="split-view" style="display:none">
  <div id="content" class="table-wrap">
    <!-- content rendered by JS -->
  </div>
  <!-- Detail Panel (keep existing panel HTML exactly as-is) -->
  <div class="detail-panel" id="detail-panel">
    ... (existing panel HTML unchanged)
  </div>
</div>
```

- [ ] **Step 3.5: Add "Change Market" button to topbar**

In the `.topbar` div, after the breadcrumb span, add:

```html
<button class="change-market-btn" id="change-market-btn" style="display:none">← Change Market</button>
```

- [ ] **Step 3.6: Verify page loads without JS errors**

Open http://localhost:3000/prospector in a browser. The page should load. You'll see the #map-state div (empty/grey since Leaflet isn't initialized yet) and the new Market section in the sidebar. No JS console errors expected at this point.

- [ ] **Step 3.7: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/prospector.html
git commit -m "feat: add Leaflet CDN, market sidebar section, #map-state landing container"
```

---

## Task 4: JS — CITY_MAP + selectCity() + region pill refactor

**Files:**
- Modify: `public/app-prospector.js` (top of file + `buildRegionPills` + `init`)

- [ ] **Step 4.1: Add `CITY_MAP` and `selectedCity` at the top of `app-prospector.js` (after the existing state variables, ~line 20)**

```js
// ─── City/Market state ────────────────────────────────────────────────────────
let selectedCity = 'LA';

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

const CITY_COORDS = {
  'LA':           { lat: 34.0522, lng: -118.2437 },
  'SF':           { lat: 37.7749, lng: -122.4194 },
  'Bakersfield':  { lat: 35.3733, lng: -119.0187 },
  'Santa Barbara':{ lat: 34.4208, lng: -119.6982 },
  'Ventura':      { lat: 34.2783, lng: -119.2929 },
  'Inland Empire':{ lat: 34.0556, lng: -117.1825 },
  'Orange County':{ lat: 33.7175, lng: -117.8311 },
  'San Diego':    { lat: 32.7157, lng: -117.1611 },
};
```

- [ ] **Step 4.2: Replace `buildRegionPills()` with `renderRegionPills(regions)`**

Find the existing `buildRegionPills()` function (~line 23) and replace the entire function:

```js
function renderRegionPills(regions) {
  const container = document.getElementById('region-pills');
  container.innerHTML = '';
  regions.forEach(r => {
    const pill = document.createElement('button');
    pill.className = 'filter-chip';
    pill.dataset.region = r.name;
    pill.textContent = r.name;
    // Auto-select single-region cities
    if (regions.length === 1) {
      pill.classList.add('active', 'city-single');
      selectedRegions.add(r.name);
    }
    pill.addEventListener('click', () => toggleRegion(r.name));
    container.appendChild(pill);
  });
  updateRegionUI();
  populateCategories();
}
```

- [ ] **Step 4.3: Add `selectCity(name)` function (add after `updateRegionUI()`)**

```js
function selectCity(name) {
  selectedCity = name;

  // Update city pills active state
  document.querySelectorAll('#city-pills-container .filter-chip').forEach(p => {
    p.classList.toggle('active', p.dataset.city === name);
  });

  // Update region label
  const regionNames = CITY_MAP[name] || [];
  const isSingle = regionNames.length === 1;
  document.getElementById('regions-section-label').textContent =
    isSingle ? `Region — ${name}` : `Sub-regions — ${name}`;

  // Clear current region selection
  selectedRegions.clear();
  regionOffsets.clear();
  exhaustedRegions.clear();

  // Filter regionsData to this city's regions and re-render pills
  const cityRegions = regionsData.filter(r => regionNames.includes(r.name));
  renderRegionPills(cityRegions);

  // Update select-all button visibility
  document.getElementById('select-all-regions-btn').style.display =
    isSingle ? 'none' : 'block';

  // Pan main map (if initialized)
  if (window._mainMap && CITY_COORDS[name]) {
    const zoom = (name === 'LA' || name === 'SF') ? 10 : 11;
    window._mainMap.setView([CITY_COORDS[name].lat, CITY_COORDS[name].lng], zoom);
  }

  // Clear results if switching cities mid-session
  allResults = [];
  filteredResults = [];
  const toolbar = document.getElementById('toolbar-info');
  if (toolbar) toolbar.textContent = 'Select a region and category to begin prospecting.';
}
```

- [ ] **Step 4.4: Wire city pill clicks in the `init()` function**

In `init()`, after `buildRegionPills()` is called (now `renderRegionPills()`), add:

```js
// Wire city pill clicks
document.querySelectorAll('#city-pills-container .filter-chip').forEach(btn => {
  btn.addEventListener('click', () => selectCity(btn.dataset.city));
});

// Assert CITY_MAP names match loaded data (dev-time safety check)
CITY_MAP['LA'].forEach(name => {
  if (!regionsData.find(r => r.name === name)) {
    console.warn(`[CITY_MAP] LA region not found in regionsData: "${name}"`);
  }
});
```

- [ ] **Step 4.5: Update the `init()` call to `buildRegionPills()` → `renderRegionPills()`**

In `init()`, find `buildRegionPills();` and replace with:

```js
// Render LA regions by default (selectedRegions is empty Set on init — no stale state risk)
const laRegions = regionsData.filter(r => CITY_MAP['LA'].includes(r.name));
renderRegionPills(laRegions);
```

- [ ] **Step 4.6: Test city selection in browser**

Open http://localhost:3000/prospector. In the browser console:
- Click "SF" pill → sidebar should show "Sub-regions — SF" with 11 region pills
- Click "San Diego" pill → should show "Region — San Diego" with 1 pre-selected pill, category dropdown should populate
- Click "LA" pill → should show "Sub-regions — LA" with 13 region pills

- [ ] **Step 4.7: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/app-prospector.js
git commit -m "feat: add CITY_MAP, selectCity(), renderRegionPills() — city market selection wired"
```

---

## Task 5: JS — Leaflet main map + state toggle

**Files:**
- Modify: `public/app-prospector.js`

- [ ] **Step 5.1: Add `initMainMap()` function (add after `selectCity()`)**

```js
function initMainMap() {
  const mapEl = document.getElementById('main-map');
  if (!mapEl || window._mainMap) return;

  const map = L.map('main-map', { zoomControl: true })
    .setView([37.0, -120.0], 6);
  window._mainMap = map;

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>',
    maxZoom: 14,
  }).addTo(map);

  // Add a pin for each market city
  Object.entries(CITY_COORDS).forEach(([cityName, coords]) => {
    const isActive = cityName === selectedCity;
    const marker = L.marker([coords.lat, coords.lng], {
      icon: L.divIcon({
        className: '',
        html: `<div style="
          width:12px; height:12px; border-radius:50%;
          background:${isActive ? '#0a84ff' : '#555'};
          border:2px solid #fff;
          box-shadow:0 1px 4px rgba(0,0,0,.4);
          cursor:pointer;
          transition:background .15s;
        "></div>`,
        iconSize: [12, 12],
        iconAnchor: [6, 6],
      }),
    }).addTo(map);

    marker.bindTooltip(cityName, { permanent: false, direction: 'top', offset: [0, -8] });
    marker.on('click', () => {
      selectCity(cityName);
      // Refresh marker colors AFTER selectCity() to avoid stale DOM nodes
      setTimeout(() => {
        map.eachLayer(l => {
          if (l._icon) {
            const dot = l._icon.querySelector('div');
            if (dot) dot.style.background = '#555';
          }
        });
        const dot = marker._icon?.querySelector('div');
        if (dot) dot.style.background = '#0a84ff';
      }, 0);
    });
  });
}
```

- [ ] **Step 5.2: Add `showMapState()` and `showResultsState()` functions**

Note: `select-all-btn` (topbar, "Select All New" results button) and `select-all-regions-btn` (sidebar, region select-all) are two distinct elements — both stay in the DOM throughout. `showMapState()` only touches the topbar one.

```js
function showMapState() {
  document.getElementById('map-state').style.display = 'flex';
  document.getElementById('split-view').style.display = 'none';
  document.getElementById('change-market-btn').style.display = 'none';
  // Leaflet needs size recalculation after display:flex is restored
  if (window._mainMap) {
    setTimeout(() => window._mainMap.invalidateSize(), 50);
  }
  // Clear results
  allResults = [];
  filteredResults = [];
  closePanel();
  const selAllBtn = document.getElementById('select-all-btn');
  if (selAllBtn) selAllBtn.style.display = 'none';
  const loadMoreBtn = document.getElementById('load-more-btn');
  if (loadMoreBtn) loadMoreBtn.style.display = 'none';
  const pushBtn = document.getElementById('push-btn');
  if (pushBtn) pushBtn.disabled = true;
  const toolbar = document.getElementById('toolbar-info');
  if (toolbar) toolbar.textContent = 'Select a region and category to begin prospecting.';
}

function showResultsState() {
  document.getElementById('map-state').style.display = 'none';
  document.getElementById('split-view').style.display = 'flex';
  document.getElementById('change-market-btn').style.display = 'block';
}
```

- [ ] **Step 5.3: Wire Change Market button**

Find the `init()` function and add inside it (at the end, before the closing `}`):

```js
document.getElementById('change-market-btn').addEventListener('click', showMapState);
```

- [ ] **Step 5.4: Wire `doSearch()` to show results state**

In the `doSearch()` function, find the part where it starts loading (the early part before fetching). Add `showResultsState()` as the first line of the function body:

```js
async function doSearch(loadMore) {
  showResultsState();   // ← add this line at the very top
  const category = document.getElementById('category-select').value;
  ...
```

- [ ] **Step 5.5: Call `initMainMap()` at the end of `init()`**

```js
async function init() {
  // ... existing init code ...
  initMainMap();   // ← add at the very end of init()
}
```

- [ ] **Step 5.6: Test main map flow**

Open http://localhost:3000/prospector:
- Full CA map should be visible on load with 8 city pins
- Click the "LA" pin → sidebar LA pills should be highlighted, map pans to LA
- Click the "SF" pin → SF sub-region pills appear
- Select a region, pick a category, click Search → map disappears, results table appears
- Click "← Change Market" → map reappears, results cleared

- [ ] **Step 5.7: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/app-prospector.js
git commit -m "feat: Leaflet main map initialized, landing/results state toggle wired"
```

---

## Task 6: JS — Sidebar mini-map (List/Map toggle)

**Files:**
- Modify: `public/app-prospector.js`

- [ ] **Step 6.1: Add `initSidebarMap()` function (add after `initMainMap()`)**

```js
let _sidebarMapInit = false;
let _sidebarMap = null;

function initSidebarMap() {
  if (_sidebarMapInit) return;
  _sidebarMapInit = true;

  _sidebarMap = L.map('sidebar-mini-map', {
    zoomControl: false,
    attributionControl: false,
  }).setView([37.0, -120.0], 5);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 12,
  }).addTo(_sidebarMap);

  Object.entries(CITY_COORDS).forEach(([cityName, coords]) => {
    const marker = L.marker([coords.lat, coords.lng], {
      icon: L.divIcon({
        className: '',
        html: `<div style="width:8px;height:8px;border-radius:50%;background:#0a84ff;border:1.5px solid #fff;box-shadow:0 1px 3px rgba(0,0,0,.35);cursor:pointer"></div>`,
        iconSize: [8, 8],
        iconAnchor: [4, 4],
      }),
    }).addTo(_sidebarMap);

    marker.bindTooltip(cityName, { permanent: false, direction: 'top', offset: [0, -6] });
    marker.on('click', () => selectCity(cityName));
  });
}
```

- [ ] **Step 6.2: Add List/Map toggle handlers (add inside `init()` at the end)**

```js
document.getElementById('market-list-btn').addEventListener('click', () => {
  document.getElementById('market-list-btn').classList.add('active');
  document.getElementById('market-map-btn').classList.remove('active');
  document.getElementById('city-pills-container').style.display = 'flex';
  document.getElementById('sidebar-mini-map-wrap').classList.remove('open');
});

document.getElementById('market-map-btn').addEventListener('click', () => {
  document.getElementById('market-map-btn').classList.add('active');
  document.getElementById('market-list-btn').classList.remove('active');
  document.getElementById('city-pills-container').style.display = 'none';
  document.getElementById('sidebar-mini-map-wrap').classList.add('open');
  initSidebarMap();
  // Wait for CSS transition to complete before telling Leaflet its size
  setTimeout(() => _sidebarMap && _sidebarMap.invalidateSize(), 230);
});
```

- [ ] **Step 6.3: Test sidebar mini-map**

Open http://localhost:3000/prospector:
- Click "Map" toggle in sidebar → mini-map should slide open showing CA with 8 pins
- Click a pin → city selection updates
- Click "List" toggle → mini-map collapses, pills reappear

- [ ] **Step 6.4: Final smoke test**

Full user flow:
1. Land on /prospector → CA map visible
2. Click "SF" pin on main map → SF sub-regions appear in sidebar
3. Click "Select All" → all 11 SF regions selected
4. Choose "Massage" from category → search button enabled
5. Click "Search Yelp" → results table appears, "← Change Market" visible
6. Click "← Change Market" → map reappears, results cleared
7. Click "Map" toggle in sidebar → mini-map slides in
8. Click "San Diego" pin → single San Diego region pill auto-selected
9. Choose category → search → results appear for San Diego

- [ ] **Step 6.5: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/app-prospector.js
git commit -m "feat: sidebar mini-map with List/Map toggle — Prospector interactive map complete"
```
