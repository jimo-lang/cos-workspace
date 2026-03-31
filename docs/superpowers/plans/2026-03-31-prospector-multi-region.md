# Prospector Multi-Region Selection Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single-region dropdown in BD Prospector with a multi-select pill interface that lets users search one, several, or all 13 regions simultaneously.

**Architecture:** The HTML sidebar gets a pills container replacing the `<select>`. Client JS tracks selected regions in a `Set`, fires parallel `/api/search` requests per qualifying region on search, and merges/deduplicates results by `business.id`. Per-region offset `Map` handles Load More pagination. No server changes required.

**Tech Stack:** Vanilla JS, Express (server untouched), existing `.filter-chip` CSS class

---

## File Map

| File | What changes |
|---|---|
| `public/prospector.html` | Replace region `<select>` with pills container; add category note element |
| `public/app-prospector.js` | Replace region state + all dependent logic (pills, union categories, parallel search) |

---

## Task 1: Replace region dropdown with pills container in HTML

**Files:**
- Modify: `public/prospector.html` (region select section ~lines 156–161, category section ~lines 163–167)

- [ ] **Step 1: Replace the region `<select>` block**

Find this block in `prospector.html`:
```html
    <div>
      <label>Region</label>
      <select id="region-select">
        <option value="">Select region…</option>
      </select>
    </div>
```

Replace with:
```html
    <div>
      <label>Region</label>
      <button id="select-all-regions-btn" style="width:100%;padding:7px 12px;background:#f3f4f6;border:1px solid #d1d5db;border-radius:8px;font-size:13px;font-weight:600;cursor:pointer;margin-bottom:8px;text-align:left;transition:background .15s" onmouseover="this.style.background='#e5e7eb'" onmouseout="this.style.background='#f3f4f6'">Select All</button>
      <div id="region-pills" style="display:flex;flex-wrap:wrap;gap:6px;"></div>
      <div id="region-counter" style="font-size:12px;color:#9ca3af;margin-top:6px;">0 region(s) selected</div>
    </div>
```

- [ ] **Step 2: Add category coverage note element**

Find the category `<div>` block:
```html
    <div>
      <label>Category</label>
      <select id="category-select" disabled>
        <option value="">Select category…</option>
      </select>
    </div>
```

Replace with:
```html
    <div>
      <label>Category</label>
      <select id="category-select" disabled>
        <option value="">Select category…</option>
      </select>
      <div id="region-cat-note" style="font-size:11px;color:#9ca3af;margin-top:5px;"></div>
    </div>
```

- [ ] **Step 3: Verify HTML renders without JS errors**

Open `http://localhost:3000/prospector` in browser. The sidebar should show an empty pills area with a "Select All" button and "0 region(s) selected" counter. No JS errors in console (region pills won't be populated yet until JS is updated).

- [ ] **Step 4: Commit**

```bash
cd C:/Users/jimo/Desktop/CoS/projects/groupon/CoS_prospector
git add public/prospector.html
git commit -m "feat: replace region dropdown with pills container (HTML)"
```

---

## Task 2: Update JS state and wire region pills

**Files:**
- Modify: `public/app-prospector.js`

This task replaces region-related state variables and wires up the pills UI. No search logic changes yet.

- [ ] **Step 1: Replace `currentRegion` and add new state variables**

Find at the top of `app-prospector.js`:
```javascript
let currentOffset = 0;
let currentRegion = '';
let currentCategory = '';
let currentTotal = 0;
```

Replace with:
```javascript
let currentCategory = '';

// Multi-region state
let selectedRegions = new Set();   // Set of region name strings
let regionOffsets = new Map();     // regionName → current offset (for Load More)
let exhaustedRegions = new Set();  // regions that returned 0 results (no more pages)
```

- [ ] **Step 2: Add `buildRegionPills`, `toggleRegion`, `updateRegionUI` functions**

Add these functions after the `SEVERITY_ORDER` line (before `init()`):

```javascript
// ─── Region Pills ─────────────────────────────────────────────────────────────
function buildRegionPills() {
  const container = document.getElementById('region-pills');
  regionsData.forEach(r => {
    const pill = document.createElement('button');
    pill.className = 'filter-chip';
    pill.dataset.region = r.name;
    pill.textContent = r.name;
    pill.addEventListener('click', () => toggleRegion(r.name));
    container.appendChild(pill);
  });
}

function toggleRegion(name) {
  if (selectedRegions.has(name)) {
    selectedRegions.delete(name);
  } else {
    selectedRegions.add(name);
  }
  updateRegionUI();
  populateCategories();
}

function updateRegionUI() {
  const count = selectedRegions.size;
  const total = regionsData.length;
  document.querySelectorAll('#region-pills .filter-chip').forEach(pill => {
    pill.classList.toggle('active', selectedRegions.has(pill.dataset.region));
  });
  document.getElementById('region-counter').textContent = `${count} region(s) selected`;
  const btn = document.getElementById('select-all-regions-btn');
  btn.textContent = count === total && total > 0 ? 'Deselect All' : 'Select All';
}
```

- [ ] **Step 3: Wire Select All button**

Add after the `updateRegionUI` function:

```javascript
document.getElementById('select-all-regions-btn').addEventListener('click', () => {
  if (selectedRegions.size === regionsData.length) {
    selectedRegions.clear();
  } else {
    regionsData.forEach(r => selectedRegions.add(r.name));
  }
  updateRegionUI();
  populateCategories();
});
```

- [ ] **Step 4: Update `init()` to call `buildRegionPills` instead of populating select**

Find in `init()`:
```javascript
    const regionSel = document.getElementById('region-select');
    regions.forEach(r => {
      const opt = document.createElement('option');
      opt.value = r.name;
      opt.textContent = r.name;
      opt.dataset.categories = JSON.stringify(r.categories);
      regionSel.appendChild(opt);
    });
```

Replace with:
```javascript
    buildRegionPills();
```

- [ ] **Step 5: Remove old region-select change listener**

Find and delete this block entirely:
```javascript
// ─── Region change ────────────────────────────────────────────────────────────
document.getElementById('region-select').addEventListener('change', function () {
  populateCategories(this.value);
});
```

- [ ] **Step 6: Fix filter chip listener to not pick up region pills**

The existing listener at `document.querySelectorAll('.filter-chip')` will now accidentally target region pills too. Scope it to only the filter row:

Find:
```javascript
document.querySelectorAll('.filter-chip').forEach(btn => {
  btn.addEventListener('click', function () {
    document.querySelectorAll('.filter-chip').forEach(b => b.classList.remove('active'));
    this.classList.add('active');
    activeFilter = this.dataset.filter;
    renderResults();
    updateStats();
  });
});
```

Replace with:
```javascript
document.querySelectorAll('.filter-row .filter-chip').forEach(btn => {
  btn.addEventListener('click', function () {
    document.querySelectorAll('.filter-row .filter-chip').forEach(b => b.classList.remove('active'));
    this.classList.add('active');
    activeFilter = this.dataset.filter;
    renderResults();
    updateStats();
  });
});
```

- [ ] **Step 7: Update `handleDeepLink` to use pills instead of select**

Find:
```javascript
function handleDeepLink(targetCategory) {
  const regionSel = document.getElementById('region-select');
  let foundRegion = null;

  for (const r of regionsData) {
    if (r.categories.includes(targetCategory)) {
      foundRegion = r;
      break;
    }
  }

  if (!foundRegion) {
    showToast('Category not available in any region', 'error');
    return;
  }

  regionSel.value = foundRegion.name;
  populateCategories(foundRegion.name);

  const catSel = document.getElementById('category-select');
  const opt = Array.from(catSel.options).find(o => o.value === targetCategory);
  if (opt) {
    catSel.value = targetCategory;
    document.getElementById('search-btn').disabled = false;
    setTimeout(() => doSearch(false), 150);
  }
}
```

Replace with:
```javascript
function handleDeepLink(targetCategory) {
  let foundRegion = null;
  for (const r of regionsData) {
    if (r.categories.includes(targetCategory)) { foundRegion = r; break; }
  }
  if (!foundRegion) { showToast('Category not available in any region', 'error'); return; }

  selectedRegions.add(foundRegion.name);
  updateRegionUI();
  populateCategories();

  const catSel = document.getElementById('category-select');
  const opt = Array.from(catSel.options).find(o => o.value === targetCategory);
  if (opt) {
    catSel.value = targetCategory;
    document.getElementById('search-btn').disabled = false;
    updateCategoryNote(targetCategory);
    setTimeout(() => doSearch(false), 150);
  }
}
```

- [ ] **Step 8: Verify pills load and toggle correctly**

Open `http://localhost:3000/prospector`. You should see 13 region pills in the sidebar. Click a few — they should highlight indigo and the counter should update. "Select All" should select all 13; clicking again should deselect all. No console errors.

- [ ] **Step 9: Commit**

```bash
git add public/app-prospector.js
git commit -m "feat: wire multi-region pills and state (no search logic yet)"
```

---

## Task 3: Update category dropdown to use region union + coverage note

**Files:**
- Modify: `public/app-prospector.js`

- [ ] **Step 1: Rewrite `populateCategories` to use `selectedRegions`**

Find the entire `populateCategories` function:
```javascript
// ─── Populate categories (gap-sorted, badged) ─────────────────────────────────
function populateCategories(regionName) {
  const catSel = document.getElementById('category-select');
  catSel.innerHTML = '<option value="">Select category…</option>';
  catSel.disabled = true;
  document.getElementById('search-btn').disabled = true;

  if (!regionName) return;

  const region = regionsData.find(r => r.name === regionName);
  const categories = region ? region.categories : [];

  const sorted = [...categories].sort((a, b) => {
    const ga = inventoryGaps[a];
    const gb = inventoryGaps[b];
    const oa = ga ? (SEVERITY_ORDER[ga.severity] !== undefined ? SEVERITY_ORDER[ga.severity] : 5) : 6;
    const ob = gb ? (SEVERITY_ORDER[gb.severity] !== undefined ? SEVERITY_ORDER[gb.severity] : 5) : 6;
    return oa !== ob ? oa - ob : a.localeCompare(b);
  });

  sorted.forEach(c => {
    const opt = document.createElement('option');
    opt.value = c;
    const gap = inventoryGaps[c];
    if (gap && gap.severity !== 'ok' && gap.severity !== 'surplus' && gap.gap > 0) {
      opt.textContent = c + ' — ' + gap.gap + '% gap';
      if (gap.severity === 'critical') opt.style.fontWeight = '600';
    } else {
      opt.textContent = c;
    }
    catSel.appendChild(opt);
  });

  catSel.disabled = false;
}
```

Replace with:
```javascript
// ─── Populate categories (gap-sorted, badged, union across selected regions) ──
function populateCategories() {
  const catSel = document.getElementById('category-select');
  const prevCat = catSel.value;
  catSel.innerHTML = '<option value="">Select category…</option>';
  catSel.disabled = true;
  document.getElementById('search-btn').disabled = true;
  document.getElementById('region-cat-note').textContent = '';

  if (selectedRegions.size === 0) return;

  // Union of all categories across selected regions
  const catSet = new Set();
  selectedRegions.forEach(name => {
    const r = regionsData.find(r => r.name === name);
    if (r) r.categories.forEach(c => catSet.add(c));
  });

  const sorted = [...catSet].sort((a, b) => {
    const ga = inventoryGaps[a];
    const gb = inventoryGaps[b];
    const oa = ga ? (SEVERITY_ORDER[ga.severity] !== undefined ? SEVERITY_ORDER[ga.severity] : 5) : 6;
    const ob = gb ? (SEVERITY_ORDER[gb.severity] !== undefined ? SEVERITY_ORDER[gb.severity] : 5) : 6;
    return oa !== ob ? oa - ob : a.localeCompare(b);
  });

  sorted.forEach(c => {
    const opt = document.createElement('option');
    opt.value = c;
    const gap = inventoryGaps[c];
    if (gap && gap.severity !== 'ok' && gap.severity !== 'surplus' && gap.gap > 0) {
      opt.textContent = c + ' — ' + gap.gap + '% gap';
      if (gap.severity === 'critical') opt.style.fontWeight = '600';
    } else {
      opt.textContent = c;
    }
    catSel.appendChild(opt);
  });

  catSel.disabled = false;

  // Retain previous selection if still in union
  if (prevCat && catSet.has(prevCat)) {
    catSel.value = prevCat;
    document.getElementById('search-btn').disabled = false;
    updateCategoryNote(prevCat);
  }
}

function updateCategoryNote(cat) {
  const el = document.getElementById('region-cat-note');
  if (!cat || selectedRegions.size === 0) { el.textContent = ''; return; }
  const qualifying = [...selectedRegions].filter(name => {
    const r = regionsData.find(r => r.name === name);
    return r && r.categories.includes(cat);
  });
  el.textContent = `${qualifying.length} of ${selectedRegions.size} region(s) include this category`;
}
```

- [ ] **Step 2: Update the category select change listener to call `updateCategoryNote`**

Find:
```javascript
document.getElementById('category-select').addEventListener('change', function () {
  document.getElementById('search-btn').disabled = !this.value;
});
```

Replace with:
```javascript
document.getElementById('category-select').addEventListener('change', function () {
  document.getElementById('search-btn').disabled = !this.value;
  updateCategoryNote(this.value);
});
```

- [ ] **Step 3: Verify category behavior**

Open `http://localhost:3000/prospector`. Select 2-3 regions — the category dropdown should populate with the union. Select a category — the note beneath should show "X of Y region(s) include this category". Deselect a region — if the category is still in the union, it stays selected; if not, it resets. No console errors.

- [ ] **Step 4: Commit**

```bash
git add public/app-prospector.js
git commit -m "feat: category dropdown uses union of selected regions + coverage note"
```

---

## Task 4: Rewrite doSearch for parallel multi-region search

**Files:**
- Modify: `public/app-prospector.js`

- [ ] **Step 1: Rewrite `doSearch` for parallel multi-region**

Find the entire `doSearch` function:
```javascript
async function doSearch(loadMore) {
  const region = document.getElementById('region-select').value;
  const category = document.getElementById('category-select').value;
  const limit = document.getElementById('limit-select').value;

  if (!region || !category) return;

  if (!loadMore) {
    closePanel();
    currentOffset = 0;
    allResults = [];
    currentRegion = region;
    currentCategory = category;
  }

  document.getElementById('search-btn').disabled = true;
  document.getElementById('search-btn').textContent = 'Searching…';
  showLoading();

  try {
    const resp = await fetch(`/api/search?region=${encodeURIComponent(region)}&category=${encodeURIComponent(category)}&limit=${limit}&offset=${currentOffset}`);
    const data = await resp.json();

    if (!resp.ok) {
      showError(data.error || 'Search failed');
      return;
    }

    currentTotal = data.total;
    currentOffset += data.returned;
    allResults = loadMore ? [...allResults, ...data.results] : data.results;

    renderResults();
    updateStats();

    const canLoadMore = currentOffset < Math.min(currentTotal, 200);
    document.getElementById('load-more-btn').style.display = canLoadMore ? 'inline-block' : 'none';
    document.getElementById('toolbar-info').textContent =
      `${allResults.length} results shown • ${currentTotal} total on Yelp • "${category}" in ${region}`;

  } catch (e) {
    showError(e.message);
  } finally {
    document.getElementById('search-btn').disabled = false;
    document.getElementById('search-btn').textContent = 'Search Yelp';
  }
}
```

Replace with:
```javascript
async function doSearch(loadMore) {
  const category = document.getElementById('category-select').value;
  const limit = parseInt(document.getElementById('limit-select').value);

  if (selectedRegions.size === 0 || !category) return;

  // Regions that have this category in their shopping list
  const qualifying = [...selectedRegions].filter(name => {
    const r = regionsData.find(r => r.name === name);
    return r && r.categories.includes(category);
  });

  if (qualifying.length === 0) return;

  if (!loadMore) {
    closePanel();
    allResults = [];
    currentCategory = category;
    regionOffsets = new Map(qualifying.map(name => [name, 0]));
    exhaustedRegions = new Set();
  }

  // For load more, only search regions still have pages left
  const toSearch = loadMore
    ? qualifying.filter(name => !exhaustedRegions.has(name))
    : qualifying;

  if (toSearch.length === 0) return;

  document.getElementById('search-btn').disabled = true;
  document.getElementById('search-btn').textContent = 'Searching…';
  if (!loadMore) showLoading();

  // Fire parallel requests
  const requests = toSearch.map(async name => {
    const offset = regionOffsets.get(name) || 0;
    try {
      const resp = await fetch(
        `/api/search?region=${encodeURIComponent(name)}&category=${encodeURIComponent(category)}&limit=${limit}&offset=${offset}`
      );
      if (!resp.ok) {
        const err = await resp.json().catch(() => ({}));
        throw new Error(err.error || `HTTP ${resp.status}`);
      }
      const data = await resp.json();
      return { name, results: data.results || [], error: null };
    } catch (e) {
      return { name, results: [], error: e.message };
    }
  });

  const responses = await Promise.all(requests);

  // Track failures and update offsets / exhaustion
  const failed = [];
  responses.forEach(({ name, results, error }) => {
    if (error) { failed.push(name); return; }
    if (results.length === 0) {
      exhaustedRegions.add(name);
    } else {
      regionOffsets.set(name, (regionOffsets.get(name) || 0) + results.length);
    }
  });

  // Merge new results, deduplicate by business id
  const existingIds = new Set(allResults.map(b => b.id));
  responses.forEach(({ results }) => {
    results.forEach(b => {
      if (!existingIds.has(b.id)) {
        existingIds.add(b.id);
        allResults.push(b);
      }
    });
  });

  document.getElementById('search-btn').disabled = false;
  document.getElementById('search-btn').textContent = 'Search Yelp';

  if (failed.length > 0 && failed.length < toSearch.length) {
    showToast(`Search failed for ${failed.length} region(s) — showing partial results`, 'error');
  } else if (failed.length > 0 && failed.length === toSearch.length) {
    showError('Search failed for all regions. Check your connection.');
    return;
  }

  renderResults();
  updateStats();

  // Show Load More if any qualifying regions still have pages
  const hasMore = qualifying.some(name => !exhaustedRegions.has(name) && !failed.includes(name));
  document.getElementById('load-more-btn').style.display = hasMore ? 'inline-block' : 'none';

  const regionLabel = qualifying.length === 1
    ? qualifying[0]
    : `${qualifying.length} regions`;
  document.getElementById('toolbar-info').innerHTML =
    `<strong>${allResults.length}</strong> results · "${escHtml(category)}" in ${escHtml(regionLabel)}`;
}
```

- [ ] **Step 2: Update the bulk push to send region list in description**

The bulk push button sends `region: currentRegion` — update it to send a joined string. Find in the push button listener:
```javascript
      body: JSON.stringify({ businesses: selected, region: currentRegion, category: currentCategory }),
```

Replace with:
```javascript
      body: JSON.stringify({ businesses: selected, region: [...selectedRegions].join(', '), category: currentCategory }),
```

- [ ] **Step 3: Update the panel push button to send region list**

Find in the panel push button listener:
```javascript
      body: JSON.stringify({
        businesses: [panelBiz],
        region: currentRegion,
        category: currentCategory,
      }),
```

Replace with:
```javascript
      body: JSON.stringify({
        businesses: [panelBiz],
        region: [...selectedRegions].join(', '),
        category: currentCategory,
      }),
```

- [ ] **Step 4: Verify end-to-end search**

Open `http://localhost:3000/prospector`.

Single region test:
- Select "South Bay" only → pick "Massage" → Search. Should return results. Load More should work. Push a result to SF should succeed.

Multi-region test:
- Select "South Bay" + "Coastal" + "Long Beach" → pick "Bowling" → Search. Should return merged results from all 3 regions. Counter in toolbar should say "X results · 'Bowling' in 3 regions". No duplicate business IDs in results.

All regions test:
- Click "Select All" (all 13 selected) → pick "Pizza" → Search. Should fire 13 parallel requests and merge results. Button should say "Deselect All".

Category note test:
- Select "Beverly Hills & WeHo" + "Santa Clarita & North County" → pick "Pilates" (only in Beverly Hills). Note should say "1 of 2 region(s) include this category". Search should only search Beverly Hills.

Load More exhaustion test:
- After searching, click "Load More" repeatedly until button disappears. Should disappear only when all regions return 0 new results.

- [ ] **Step 5: Commit**

```bash
git add public/app-prospector.js
git commit -m "feat: parallel multi-region search with merge, dedup, and load more"
```

---

## Final Verification

- [ ] All 4 tasks committed cleanly
- [ ] Select All / Deselect All toggles correctly
- [ ] Category union populates correctly; category retained on partial deselection
- [ ] "X of Y region(s) include this category" note is accurate
- [ ] Search fires parallel requests and merges deduplicated results
- [ ] Load More advances per-region offsets; button hides when all exhausted
- [ ] Partial failure shows toast with count; total failure shows error state
- [ ] Push to SF still works (single via panel, bulk via toolbar)
- [ ] Existing All/New/In SF filter chips still work (not broken by region pill class conflict fix)
- [ ] Deep-link `?category=Massage` still works (selects first region that has it, auto-searches)
