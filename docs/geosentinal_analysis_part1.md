# GeoSentinal — Complete Professional Code Analysis
### Part 1: Architecture, Entry Points & Core Infrastructure

---

## 🏗️ What is GeoSentinal?

GeoSentinal is a **full-stack AI-powered disaster damage assessment platform**. It combines:
- A **React + Vite frontend** (single-page app with sections)
- A **Python/Flask backend** (REST API serving the AI model)
- A **Siamese U-Net deep learning model** (PyTorch) trained on the **xBD dataset** to classify satellite imagery into 5 damage levels
- Pre-processed **JSON data files** (3,000+ real disaster locations, coordinates, statistics)
- **Offline-first fallback** — if the backend is down, the frontend uses local JSON data and generates mock AI results

---

## 📁 Project Structure Overview

```
geosentinal/
├── index.html                    ← HTML shell (Vite SPA entry)
├── vite.config.js                ← Build config
├── package.json                  ← Dependencies
├── src/
│   ├── main.jsx                  ← React DOM mount
│   ├── App.jsx                   ← Root component & routing
│   ├── index.css                 ← Global styles + Tailwind
│   ├── context/AppContext.jsx    ← Global state (AI results, selected disaster)
│   ├── hooks/                    ← Custom data-fetching hooks
│   ├── utils/                    ← Pure utility functions + API client
│   ├── data/                     ← Pre-generated JSON datasets
│   ├── components/
│   │   ├── Navigation/Navbar.jsx
│   │   ├── UI/                   ← Reusable UI (Browser, Loader, DamageViz)
│   │   ├── Map/                  ← Leaflet map + filters + popups
│   │   ├── Charts/               ← Chart.js wrappers
│   │   ├── Dashboard/            ← Events table + KPI cards
│   │   └── Sections/             ← Full-page sections rendered in App.jsx
│   └── pages/Dashboard.jsx
├── backend/
│   ├── app.py                    ← Flask API server
│   ├── model_inference.py        ← SiamUnet model + inference pipeline
│   ├── data_processor.py         ← xBD dataset file operations
│   ├── analytics_routes.py       ← /api/analytics/* endpoints
│   └── location_routes.py        ← /api/locations/* endpoints
└── scripts/
    ├── evaluate_model.py         ← Offline evaluation script (generates metrics)
    ├── disaster_metadata.py      ← Ground-truth disaster data dictionary
    ├── process_xbd_dataset.py    ← Converts xBD files → JSON
    ├── extract_coordinates.py    ← Extracts GPS coords from image metadata
    └── generate_dashboard_stats.py ← Pre-computes dashboard_analytics.json
```

---

## 📄 `index.html` — The HTML Shell

```html
<meta name="description" content="GeoSentinal - AI-Powered Satellite Analysis for Natural Disasters" />
<title>GeoSentinal - Disaster Analysis Platform</title>
<link href="Inter + Outfit fonts from Google Fonts" rel="stylesheet">
<link rel="stylesheet" href="leaflet.css" />
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
```

**Why each piece matters:**
| Element | Purpose |
|---|---|
| `meta description` | SEO — tells search engines what the site is |
| `Inter + Outfit` fonts | Premium typography — Inter for body, Outfit for headings |
| `leaflet.css` | Must be in HTML (not JS) — Leaflet needs its CSS at page load or map tiles break |
| `#root` div | The single DOM node React takes over completely |
| `type="module"` | Tells browser this is ESM — needed for Vite/React to work |

---

## 📄 `vite.config.js` — Build Tool Config

```js
export default defineConfig({
    plugins: [react()],          // Enables JSX transform, HMR
    server: { port: 3000, open: true },  // Dev server opens browser automatically
    build: { outDir: 'dist', sourcemap: false, minify: 'terser' }
})
```

- **Why Vite?** Vite uses native ES modules in dev — near-instant hot reload
- **`minify: 'terser'`** — production build is compressed to smallest possible size
- **`sourcemap: false`** — hides source code in production (security)

---

## 📄 `package.json` — Dependencies Explained

| Package | Why It's Used |
|---|---|
| `@tensorflow/tfjs` | In-browser ML — used for any client-side model inference |
| `chart.js` + `react-chartjs-2` | Renders the statistics charts (pie, line, doughnut, bar) |
| `date-fns` | Lightweight date formatting |
| `framer-motion` | All animations — page transitions, hover effects, loading screen |
| `leaflet` + `react-leaflet` | Interactive world map with markers |
| `leaflet-geosearch` | Location search bar on the map |
| `leaflet.markercluster` | Groups nearby markers so map isn't cluttered |
| `lucide-react` | Icon library (consistent SVG icons throughout UI) |
| `react-compare-slider` | The before/after drag-slider in Comparison section |
| `react-intersection-observer` | Triggers animations when elements scroll into view |
| `react-leaflet-heatmap-layer-v3` | Renders heatmap overlay on the global map |

---

## 📄 `src/main.jsx` — React Application Entry Point

```jsx
ReactDOM.createRoot(document.getElementById('root')).render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
)
```

- **`createRoot`** — React 18 concurrent rendering API (replaces old `ReactDOM.render`)
- **`StrictMode`** — In development, renders components twice to catch side effects. Has **no effect in production**
- **`<App />`** — The entire application tree starts here

---

## 📄 `src/index.css` — Global Stylesheet

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```
Tailwind CSS is the utility-first CSS framework. These three directives inject:
- `base` — CSS reset (normalizes browser defaults)
- `components` — reusable component classes
- `utilities` — all utility classes (`text-white`, `flex`, `p-4`, etc.)

**Custom additions beyond Tailwind:**

| Class / Rule | What it does |
|---|---|
| `::-webkit-scrollbar` styles | Custom blue scrollbar (instead of default grey OS scrollbar) |
| `html { scroll-behavior: smooth }` | Makes all anchor links and `scrollIntoView` animate smoothly |
| `.glass` | Glassmorphism — white at 5% opacity + 10px blur. Used on cards |
| `.glass-dark` | Dark glassmorphism — slate-900 at 70% opacity + blur. Used on panels |
| `.snap-section` | Scroll snapping — each section locks to the top of viewport |
| `.leaflet-container` | Forces Leaflet map to fill its container (height: 100%, z-index: 1) |
| `@keyframes shimmer` | The shimmering highlight animation on the loading bar |

---

## 📄 `src/App.jsx` — Root Component & Application Orchestrator

This is the **central nervous system** of the frontend. It:
1. Controls the **loading screen** (`isLoading` state)
2. Holds **which disaster is selected** (`selectedDisasterData`)
3. Holds the **active type filter** (`disasterTypeFilter`)
4. Creates `useRef` for every section — enabling smooth scroll navigation
5. Passes callbacks down to children for inter-section communication

### State Variables
```jsx
const [isLoading, setIsLoading] = useState(true);            // Shows loading screen on first render
const [selectedDisasterData, setSelectedDisasterData] = useState(null);  // Disaster chosen from Browse
const [disasterTypeFilter, setDisasterTypeFilter] = useState(null);      // Type filter from DisasterSelection
```

### The `scrollToSection` function
```jsx
const scrollToSection = (sectionName) => {
    const ref = sectionRefs[sectionName];
    if (ref && ref.current) {
        ref.current.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
};
```
This is the **navigation backbone**. When any button anywhere in the app says "go to comparison", it calls `scrollToSection('comparison')`, which finds the `<section ref={comparisonRef}>` DOM element and smoothly scrolls to it. **No React Router needed** — it's a single-page scroll-based layout.

### The `handleDisasterSelect` callback
```jsx
const handleDisasterSelect = (disaster) => {
    setSelectedDisasterData(disaster);
    scrollToSection('comparison');   // Automatically takes user to Comparison section
};
```
This is the **cross-section communication bridge**. When a user clicks any disaster card anywhere (Browse section, Map popup), this fires, stores the data, and teleports the user to Comparison. This is why clicking a disaster card on the map immediately shows the before/after slider.

### The `handleDisasterTypeSelect` callback
```jsx
const handleDisasterTypeSelect = (disasterType) => {
    setDisasterTypeFilter(disasterType);
    scrollToSection('browse');  // Takes user to Browse section, pre-filtered
};
```
When a user clicks "Flood" on the DisasterSelection section, this sets the filter AND scrolls to Browse — which instantly shows only flood disasters.

### The Render Tree
```jsx
<AppProvider>           ← Global state context wraps everything
  <LoadingScreen />     ← Shown first, fades out
  <Navbar />            ← Fixed top navigation
  <ScrollProgress />    ← Thin progress bar at top showing scroll position
  <Hero />              ← Section 1: Landing page
  <DisasterSelection /> ← Section 2: Choose disaster TYPE
  <BrowseSection />     ← Section 3: Browse all specific events
  <Comparison />        ← Section 4: Before/After slider
  <AIAnalysis />        ← Section 5: AI model results
  <InteractiveMapSection /> ← Section 6: Global map
  <Statistics />        ← Section 7: Charts & analytics dashboard
  <About />             ← Section 8: About the project
</AppProvider>
```

---

## 📄 `src/context/AppContext.jsx` — Global State Manager

**Why a Context?** The AI analysis results need to be accessible in both `Comparison.jsx` (where analysis is triggered) AND `AIAnalysis.jsx` (where results are displayed). Passing props through 3+ levels would be messy — Context solves this cleanly.

### What it stores:
| State | Type | Purpose |
|---|---|---|
| `selectedDisaster` | Object | The disaster TYPE object (flood, earthquake, etc.) |
| `analysisResults` | Object | Full AI model output (heatmap, statistics, severity) |
| `isAnalyzing` | Boolean | Shows loading spinners while API call is in progress |
| `analysisError` | String | Error message if API call fails |

### The `runAnalysis` function (the most critical function in the app):
```js
const runAnalysis = useCallback(async (disasterName, index = 0, imageId = null) => {
    setIsAnalyzing(true);
    try {
        const response = await fetch(`${API_BASE_URL}/analyze`, {
            method: 'POST',
            body: JSON.stringify({ disaster_name: disasterName, index, image_id: imageId })
        });
        const data = await response.json();
        
        // Transform raw API data into frontend-friendly format
        const results = {
            severityLevel: data.severity_level,
            heatmapImage: `data:image/png;base64,${data.heatmap}`,  // Base64 PNG from Python
            overlayImage: `data:image/png;base64,${data.overlay}`,
            statistics: data.statistics,
            damage: {
                buildings: Math.round(data.statistics.percentages.destroyed + data.statistics.percentages.major_damage),
                ...
            }
        };
        setAnalysisResults(results);
    } catch (err) {
        // If backend is down → generate realistic mock data so UI still works
        const mockResults = generateMockResults(disasterName, index);
        setAnalysisResults(mockResults);
    } finally {
        setIsAnalyzing(false);
    }
}, []);
```

**The fallback `generateMockResults` function** is critical for demo/offline use. It generates statistically realistic random damage percentages (not just random numbers — they sum to 100%, maintain realistic proportions, and compute a proper severity score using the same weighted formula as the real model).

---
