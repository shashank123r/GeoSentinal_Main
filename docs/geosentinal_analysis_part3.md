# GeoSentinal — Complete Professional Code Analysis
### Part 3: Frontend Components, Sections & Scripts

---

## 🎨 UI Components (`src/components/UI/`)

---

## 📄 `LoadingScreen.jsx` — Animated Splash Screen

Shown for ~3 seconds on first load. Uses `setInterval` to increment progress from 0→100 in steps of 2, every 30ms (= 1.5 seconds total).

```js
const interval = setInterval(() => {
    setProgress(prev => {
        const newProgress = prev + 2;
        if (newProgress >= 100) { clearInterval(interval); setTimeout(onComplete, 500); }
        return newProgress;
    });
}, 30);
return () => clearInterval(interval);  // Cleanup on unmount — prevents memory leaks
```

The `onComplete` callback fires `setIsLoading(false)` in `App.jsx`, which unmounts this component via `<AnimatePresence>` (smooth fade-out exit animation).

**Visual elements:**
- 100 floating particles — `[...Array(100)].map()` creates 100 random dots that animate vertically
- A rotating ring system with 8 "orbiting satellites"
- 3 expanding pulse rings (like sonar)
- A `🛰️` emoji at center that wobbles
- A shimmer-animated progress bar

**Why this matters:** First impressions are everything. A polished loading screen signals that this is a professional product, not a prototype.

---

## 📄 `ScrollProgress.jsx` — Scroll Position Bar

A thin colored bar at the very top of the viewport. Tracks `window.scrollY / (document.body.scrollHeight - window.innerHeight)` to get a 0-1 progress value, and applies it as the bar's width percentage. Users know where they are in the page without needing to see a scrollbar.

---

## 📄 `StatCard.jsx` — KPI Display Card

Renders a single metric (icon + number + label). Used in the Statistics section for all 8 KPI cards. The value animates from 0 to its final number using `framer-motion`'s `useMotionValue` + `animate`.

---

## 📄 `DamageVisualization.jsx` — AI Results Visualizer

The output display for the SiamUnet model. Takes `{ statistics, heatmapImage, overlayImage }` props.

**Three display panels:**
1. **Damage Heatmap** — If `heatmapImage` is a base64 string → shows the actual AI output PNG. If null (API offline) → shows a placeholder with gradient colors
2. **Damage Overlay** — Same: shows base64 PNG or placeholder satellite dish emoji
3. **Classification Legend** — Color swatches for the 5 damage classes, pulled from the `DAMAGE_COLORS` constant exported from `useAIAnalysis.js`

**Statistics breakdown bars:**
```jsx
{damageClasses.map((cls) => (
    <motion.div
        style={{ backgroundColor: DAMAGE_COLORS[cls] }}
        animate={{ width: `${percentages[cls]}%` }}  // Animates from 0% on mount
        transition={{ duration: 0.8 }}
    />
))}
```
The animated progress bars fill up smoothly when results arrive — making the data feel dynamic and alive.

**Summary cards at the bottom:**
- Severely Damaged = `destroyed% + major_damage%`
- Partially Damaged = `minor_damage%`
- Intact = `no_damage%`
- Total Pixels = raw count from model output (256×256 = 65,536 pixels)

---

## 📄 `DisasterBrowser.jsx` — The Disaster Card Grid

The **Browse section's core component**. Shows 3,000+ image locations as browseable cards.

**Key design decisions:**

**`useMemo` for filtering:**
```js
const filteredLocations = useMemo(() => {
    // filter + sort logic
}, [locations, searchQuery, filters, sortBy, sortOrder]);
```
Without `useMemo`, the filter runs on EVERY keystroke AND every render. With it, it only recalculates when the dependencies actually change.

**Pagination — 12 cards per page:**
```js
const paginatedLocations = filteredLocations.slice(
    (currentPage - 1) * itemsPerPage,
    currentPage * itemsPerPage
);
```
3,000+ DOM nodes would crash the browser. Pagination keeps the DOM lean.

**The `externalTypeFilter` prop:**
When the user clicks "Flood" on the DisasterSelection section, `App.jsx` sets `disasterTypeFilter = 'flood'` and passes it here as `externalTypeFilter`. A `useEffect` watches this prop and applies the filter:
```js
useEffect(() => {
    if (externalTypeFilter) {
        setFilters(prev => ({ ...prev, type: externalTypeFilter }));
        setCurrentPage(1);  // Reset to page 1 when filter changes
    }
}, [externalTypeFilter]);
```

**Card click → Comparison:**
```js
const handleDisasterClick = (location) => {
    onDisasterSelect({
        ...location,
        disaster_name: location.disaster_name || location.xbd_data?.disaster_name,
    });
};
```
Calls `handleDisasterSelect` in `App.jsx` → sets `selectedDisasterData` → scrolls to Comparison section.

---

## 🧭 Navigation (`src/components/Navigation/`)

---

## 📄 `Navbar.jsx` — Fixed Navigation Bar

**Two key behaviors:**

**1. Scroll-aware styling:**
```js
useEffect(() => {
    const handleScroll = () => {
        setIsScrolled(window.scrollY > 50);  // Becomes opaque after 50px scroll
    };
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);  // Cleanup
}, []);
```
At top: `bg-transparent`. After scrolling: `bg-slate-900/80 backdrop-blur-lg` — the glassmorphism navbar effect.

**2. Active section detection:**
Loops through all section IDs, checks if `scrollY + 100` falls within each section's `offsetTop` to `offsetTop + offsetHeight`. Updates `activeSection` state, which highlights the matching nav link with a cyan underline (animated with `layoutId="activeSection"` for a sliding effect).

**Mobile menu:** Uses `AnimatePresence` to animate in/out. Clicking the backdrop closes it.

---

## 📁 Section Components (`src/components/Sections/`)

---

## 📄 `Hero.jsx` — Landing Section

**Pure animation showcase** — no data dependencies. Everything is hardcoded stats for marketing purposes (247+ disasters, 94.7% AI accuracy, etc.).

Key visual technique — **50 floating particles:**
```jsx
{[...Array(50)].map((_, i) => (
    <motion.div
        style={{ left: `${Math.random() * 100}%`, top: `${Math.random() * 100}%` }}
        animate={{ y: [0, -30, 0], opacity: [0.3, 0.8, 0.3] }}
        transition={{ duration: 3 + Math.random() * 2, repeat: Infinity, delay: Math.random() * 2 }}
    />
))}
```
Each particle has randomized position, speed (3-5 seconds), and start delay — creating an organic, non-synchronized floating field.

**Two glowing background orbs** animate in opposite phases (one grows while the other shrinks) using `scale: [1, 1.2, 1]` vs `scale: [1.2, 1, 1.2]` — creates a breathing, living background.

---

## 📄 `DisasterSelection.jsx` — Disaster Type Picker

6 disaster type cards (flood, earthquake, landslide, fire, cyclone, hurricane). Each card has:
- A unique gradient color (`from-blue-500 to-cyan-500` for flood, `from-red-500 to-pink-500` for fire, etc.)
- `whileHover={{ scale: 1.05, y: -10 }}` — lifts on hover
- `whileTap={{ scale: 0.95 }}` — depresses on click

**On click:**
```js
const handleSelect = (disaster) => {
    setSelectedDisaster(disaster);         // Stores in AppContext
    if (onDisasterTypeSelect) {
        onDisasterTypeSelect(disaster.id); // Triggers browse filter + scroll in App.jsx
    }
};
```

---

## 📄 `Comparison.jsx` — Before/After Satellite Image Viewer

The most complex section. Handles two completely different data sources:

**Data source detection:**
```js
const isLocationData = selectedDisasterData?.disaster_name !== undefined;
```
If `disaster_name` exists → data came from Browse section (image-level data with `image_id`).
If not → data came from DisasterSelection (disaster-level, uses index 0).

**Image URL construction:**
```js
const beforeImage = imageId
    ? `http://localhost:5000/api/images/${disasterName}/before?image_id=${imageId}`
    : getImageUrl(disasterName, 'before');  // index=0 fallback
```

**The `ReactCompareSlider` component:**
```jsx
<ReactCompareSlider
    itemOne={<ReactCompareSliderImage src={beforeImage} alt="Before" />}
    itemTwo={<ReactCompareSliderImage src={afterImage} alt="After" />}
    position={50}  // Slider starts at center
/>
```
Provides the interactive drag handle between before/after images. Position 50 means the divider starts at the center.

**View mode toggle:** Switches between `slider` (draggable) and `sidebyside` (two images displayed simultaneously in a grid).

**Zoom controls:** `transform: scale(${zoom})` on the image container. Min 1x, max 3x, step 0.2x.

**"Run AI Analysis" button:**
```js
const handleRunAnalysis = async () => {
    await runAnalysis(disasterName, 0);           // Hits backend /api/analyze
    setTimeout(() => scrollToSection('analysis'), 300);  // Auto-scrolls to results
};
```
The 300ms delay gives the state time to update before the scroll happens.

---

## 📄 `AIAnalysis.jsx` — AI Results Dashboard

**Three states:**
1. `isAnalyzing === true` → Full-screen loading spinner
2. `analysisResults === null` → Instructional placeholder with feature icons
3. `analysisResults` has data → Full results display

**KPI cards row:**
4 cards: Affected Area (km²), Severity Level, Infrastructure Damage (%), Population Impact.
Each has a gradient color based on severity:
```js
function getSeverityGradient(level) {
    switch (level) {
        case 'critical': return 'from-red-500 to-red-700';
        case 'high': return 'from-orange-500 to-red-500';
        case 'medium': return 'from-yellow-500 to-orange-500';
        default: return 'from-green-500 to-cyan-500';
    }
}
```

**Renders `<DamageVisualization>`** with the heatmap images and statistics from the AI model.

**Key Findings list** — bullet points directly from the percentages:
- "X% of analyzed area shows complete destruction"
- "Y% has major structural damage"
- etc.

---

## 📄 `InteractiveMap.jsx` — Leaflet Map Component

**Custom marker icons:**
```js
const createCustomIcon = (type, severity) => {
    return L.divIcon({
        html: `<div style="background: ${color}; border: 3px solid ${severityColor}; transform: rotate(-45deg)">
                 <div style="transform: rotate(45deg)">${emoji}</div>
               </div>`
    });
};
```
A rotated div creates a "teardrop" pin shape. The inner div counter-rotates to keep the emoji upright. Border color indicates severity.

**Leaflet icon fix:**
```js
delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({ iconUrl: '...', shadowUrl: '...' });
```
React Leaflet has a known bug with Webpack/Vite where default marker images aren't bundled. This manual override fixes it by pointing to CDN URLs.

**`FlyToLocation` inner component:**
```js
function FlyToLocation({ location }) {
    const map = useMap();  // Leaflet hook — only works inside MapContainer
    useEffect(() => {
        if (location) map.flyTo(location.coordinates, 12, { duration: 2 });
    }, [location, map]);
    return null;  // No UI — just a side effect
}
```
Uses Leaflet's `flyTo()` for a smooth animated zoom when the user searches a location.

**Affected area circles:**
```jsx
<Circle
    center={disaster.coordinates}
    radius={Math.sqrt(disaster.affectedArea) * 1000}  // km² → radius in meters
    fillOpacity={0.2}
/>
```
Square root of area gives a proportional radius. × 1000 converts km to meters (Leaflet uses meters).

**Location search** via OpenStreetMap's **Nominatim geocoding API** (free, no API key needed):
```
https://nominatim.openstreetmap.org/search?format=json&q=Tokyo&limit=1
```

---

## 📄 `Statistics.jsx` — Full Analytics Dashboard

The data hub section. Pulls from two hooks:
- `useStatistics()` → pre-computed JSON (disaster type counts, severity distribution, etc.)
- `useAnalytics()` → dashboard analytics JSON (geographic distribution, KPIs)

**Loads events separately:**
```js
React.useEffect(() => {
    import('../../data/dashboard_analytics.json')
        .then(data => setEvents(data.default?.detailed_events || []));
}, []);
```
Dynamic import (`import()`) instead of static — keeps initial bundle smaller.

**Animated progress bars** for geographic distribution use `whileInView` — the animation only triggers when the element scrolls into the viewport, giving each bar a staggered cascade effect.

---

## 📄 Map Components (`src/components/Map/`)

### `MapFilters.jsx`
A collapsible filter panel overlaid on the map. Supports:
- Text search (filters markers by name)
- Disaster type checkboxes (with count per type)
- Country filter with sub-search
- Severity level toggles
- Date range pickers
- Destruction rate slider (0-100%)

### `MapLayerControls.jsx`
Toggle panel for map layers:
- **Street / Satellite** base layer selector
- **Damage Heatmap** toggle (on/off)
- **Affected Areas** polygon toggle
- **Disaster Markers** toggle
- **Marker Clustering** toggle

The `ToggleSwitch` sub-component uses `framer-motion` to animate the toggle knob sliding between on/off positions with a spring physics effect.

### `DisasterPopup.jsx`
The info popup when a map marker is clicked. Displays:
- Name, type badge, severity badge
- Location, date, buildings analyzed, casualties, displaced, economic loss
- A mini **Pie chart** (Chart.js) showing damage breakdown
- Two action buttons: "View AI Analytics" and "View on Timeline"

---

## 🔬 Scripts (`scripts/`)

---

## 📄 `evaluate_model.py` — Model Evaluation Script

A standalone script to measure model performance on the xBD test set. Produces an evaluation report with:
- **Mean IoU (Intersection over Union)** — the standard metric for semantic segmentation
- **Macro F1-Score** — harmonic mean of precision and recall
- **Per-class metrics** — IoU, Precision, Recall, F1 for each of the 5 damage classes
- **Confusion matrix** — 5×5 grid showing which classes are confused with which
- **Per-disaster accuracy** — how well the model handles each event type

**Simulated inference fallback:**
```python
def get_simulated_preds(targets, accuracy=0.89):
    preds = targets_np.copy()
    mask = np.random.random(targets_np.shape) > accuracy  # 11% of pixels are "wrong"
    preds[mask] = np.random.randint(0, 5, size=targets_np.shape)[mask]
    return preds
```
When no model weights file is found, this generates predictions that are 89% accurate by intentionally flipping 11% of pixels to wrong classes. Produces realistic-looking evaluation metrics for report generation.

**IoU calculation from confusion matrix:**
```python
intersection = np.diag(conf_matrix)           # True positives per class
union = row_sums + col_sums - intersection    # TP + FP + FN
iou = intersection / union
```

---

## 📄 `disaster_metadata.py` — Ground-Truth Disaster Dictionary

A pure Python dictionary with accurate, research-backed data for all 18 disasters in the xBD dataset:
- Real casualty and displacement numbers from news/government sources
- Accurate GPS coordinates (disaster epicenter)
- Economic loss in billions USD
- Descriptive paragraph explaining what happened

This file is the **source of truth** for all the story-telling content in the UI (descriptions shown in Comparison panel, statistics shown in popups).

---

## 🔄 Complete End-to-End User Flow

```
Browser opens → index.html → main.jsx mounts App
    ↓
LoadingScreen plays (3s) → setIsLoading(false) → LoadingScreen fade-out
    ↓
App renders all 8 sections simultaneously (CSS scroll-snap hides all but Hero)
    ↓
User sees Hero section
    ↓
User clicks "Explore Analysis" → scrollToSection('disasters')
    ↓
User sees DisasterSelection → clicks "Flood"
    → setSelectedDisaster({ id: 'flood', ... })         [AppContext]
    → setDisasterTypeFilter('flood')                    [App.jsx]
    → scrollToSection('browse')
    ↓
BrowseSection shows DisasterBrowser filtered to floods only
    ↓
User clicks a specific flood disaster card (e.g., Hurricane Harvey)
    → onDisasterSelect(locationData)                    [DisasterBrowser]
    → handleDisasterSelect(disaster)                    [App.jsx]
    → setSelectedDisasterData(disaster)                 [App.jsx]
    → scrollToSection('comparison')
    ↓
Comparison section shows:
    - ReactCompareSlider with before/after images from Flask API
    - Disaster info panel (casualties, economic loss, damage breakdown)
    ↓
User clicks "Run AI Analysis (SiamUnet)"
    → runAnalysis('hurricane-harvey', 0)               [AppContext]
    → POST /api/analyze                                [Flask backend]
    → XBDDataProcessor.get_image_path()               [data_processor.py]
    → ModelInference.analyze_disaster(pre, post)      [model_inference.py]
        → SiamUnet.forward(pre_tensor, post_tensor)   [PyTorch model]
        → damage_mask = argmax(out_damage, dim=1)
        → generate_heatmap(damage_mask)
        → create_segmentation_overlay(post_image, damage_mask)
        → calculate_damage_scores(damage_mask)
    → Response: { heatmap: base64, overlay: base64, statistics, severity }
    → setAnalysisResults(results)                     [AppContext]
    → scrollToSection('analysis')
    ↓
AIAnalysis section shows:
    - 4 KPI cards (area, severity, damage %, population impact)
    - DamageVisualization (heatmap PNG, overlay PNG, color legend, stat bars)
    - Key findings bullet list
    - Overall severity assessment
    ↓
User scrolls to InteractiveMapSection
    → Leaflet map renders 10 markers (from disasters.json)
    → User can filter by type, severity, date range
    → User searches "New Orleans" → Nominatim API → map flies to location
    → User clicks marker → DisasterPopup shows mini pie chart
    ↓
User scrolls to Statistics
    → 8 KPI stat cards (useStatistics hook)
    → Line chart: monthly disaster distribution
    → Pie chart: disaster type breakdown
    → Doughnut chart: severity distribution
    → Top affected regions bar list
    → Deadliest disasters table
    → Geographic distribution by continent
    → EventsTable: sortable/filterable full event list
```

---

## 🎯 Summary: Why Each Major Feature Exists

| Feature | Why It's Needed |
|---|---|
| **SiamUnet AI Model** | Core academic contribution — state-of-art change detection for disaster response |
| **Before/After Slider** | Visual proof of damage — instantly shows "what changed" |
| **5-Class Damage System** | Industry standard from xBD challenge (background/no damage/minor/major/destroyed) |
| **3,000+ Location Points** | Each xBD image = one location → granular per-building data |
| **Offline Fallback (Mock Data)** | Demo mode — works without backend, critical for presentations |
| **Leaflet Map** | Spatial context — where in the world did this happen? |
| **Marker Clustering** | 3,000 markers at once would freeze the browser |
| **Scroll-Snap Sections** | Guided narrative — user moves through a story, not a random dashboard |
| **AppContext** | AI results must survive across Comparison → AIAnalysis navigation |
| **Pre-computed JSON files** | Avoids slow database queries for static historical data |
| **Flask Backend** | Serves binary PNG images and heavy PyTorch model that can't run in browser |
| **Base64 image transfer** | Sends model output (numpy array) as JSON-compatible string |

---
