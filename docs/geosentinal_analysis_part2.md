# GeoSentinal — Complete Professional Code Analysis
### Part 2: Custom Hooks, Utilities & Python Backend

---

## 🪝 Custom Hooks (`src/hooks/`)

Custom hooks are functions that start with `use` and encapsulate stateful logic. They keep components clean by moving data-fetching and business logic out of JSX.

---

## 📄 `useAIAnalysis.js` — AI Model Hook

This hook is the **direct interface to the SiamUnet model**. It is a standalone version of the same logic in `AppContext.jsx` — used in components that want local AI control without the global context.

### Exported Constants (shared across components):
```js
export const DAMAGE_COLORS = {
    background: '#1e293b',    // Dark slate  — class 0
    no_damage: '#22c55e',     // Green       — class 1
    minor_damage: '#facc15',  // Yellow      — class 2
    major_damage: '#f97316',  // Orange      — class 3
    destroyed: '#ef4444',     // Red         — class 4
};
```
**Why export these as constants?** Both `DamageVisualization.jsx` (the chart bars) and `model_inference.py` (the actual pixel coloring) use the same 5-class color system. Exporting them from one place ensures the legend always matches the heatmap.

### The `runAnalysis` function flow:
1. **Sets `loading: true`** → UI shows spinner
2. **POST to `/api/analyze`** with `{ disaster_name, index }`
3. **Receives from backend:**
   - `heatmap` — base64 PNG of colored damage mask
   - `overlay` — base64 PNG of damage mask blended onto original image
   - `statistics` — pixel counts and percentages per damage class
   - `severity_level` — 'low' | 'medium' | 'high' | 'critical'
4. **Transforms data** — converts raw pixels to `km²` (`total_pixels * 0.0001`), computes `populationImpact` as `(destroyed + major_damage) * 1000`
5. **On error** → falls back to `generateMockResults()` so demo still works

---

## 📄 `useAnalytics.js` — Dashboard Analytics Hook

Contains **3 exported hooks**:

### `useAnalytics()`
Fetches from `/api/analytics/summary`. On failure, falls back to the local `dashboard_analytics.json` file.
Returns: `kpis`, `typeDistribution`, `temporalTrends`, `geographicDistribution`, `topDisasters`

### `useTopDisasters(metric)`
Fetches from `/api/analytics/top-disasters?metric=${metric}`.
The `metric` parameter determines which ranking to show: `casualties`, `economic_loss`, `displaced`, or `area`.

### `useEventsTable(filters)`
Fetches from `/api/analytics/events?type=X&severity=Y&year=Z`.
Builds the URL query string from the `filters` object using `URLSearchParams`. Returns a paginated list of disaster events for the events table.

---

## 📄 `useLocationData.js` — 3,000+ Location Points Hook

This is the **most data-intensive hook** in the project.

### Module-level data processing (runs once, at import time):
```js
import coordinatesData from '../data/coordinates_data.json';  // ~16MB
import disastersJson from '../data/disasters.json';

// Build a lookup map: disaster_name → full disaster object
const disasterDataMap = {};
for (const disaster of disastersJson.disasters) {
    const disasterName = disaster.xbd_data?.disaster_name;
    if (disasterName) disasterDataMap[disasterName] = disaster;
}
```
**Why at module level?** This runs only once when the module is first imported — not on every component render. Critical for performance with 16MB of data.

### `useLocationData()` — the main hook:
```js
for (const [disasterName, data] of Object.entries(coordinatesData)) {
    for (const imgLoc of data.image_locations) {
        allLocations.push({
            id: id++,
            image_id: imgLoc.image_id,
            // NOTE: coordinates_data stores [lon, lat] but Leaflet needs [lat, lon]
            coordinates: [imgLoc.coordinates[1], imgLoc.coordinates[0]],
            building_count: imgLoc.building_count || 0,
            // Enrich with disaster-level data from disasters.json
            casualties: fullDisasterData?.casualties || 0,
            xbd_data: { disaster_name: disasterName, image_id: imgLoc.image_id }
        });
    }
}
```
**The coordinate swap** (`[lon, lat]` → `[lat, lon]`) is critical. The xBD dataset stores coordinates in GeoJSON order (longitude first), but Leaflet uses geographic order (latitude first). Without this swap, every marker would appear on the wrong continent.

### `useDisasterData()`
Simply reads `disasters.json` directly — no API needed. Returns the 10 high-level disaster objects (one per event, not one per image).

### `useHeatmapData()`
Fetches `[lat, lon, intensity]` triplets from `/api/locations/heatmap`. The intensity is the casualty count — higher casualties = brighter heatmap spot.

---

## 📄 `useStatistics.js` — Pre-computed Statistics Hook

The simplest hook — just reads the pre-computed `statistics.json` synchronously:
```js
setData(statisticsData);  // No async needed — JSON imported at build time
```
Returns structured slices: `overview`, `disastersByType`, `monthlyData`, `severityDistribution`, `topRegions`, `topDeadliest`.

**Why pre-compute?** Aggregating 3,000+ location records on every page load would be slow. The `generate_dashboard_stats.py` script computes everything once and saves it as JSON.

---

## 🔧 Utility Files (`src/utils/`)

---

## 📄 `api.js` — HTTP API Client

A clean abstraction over `fetch()`. Every function:
1. Calls the correct Flask endpoint
2. Checks `response.ok` (HTTP 200-299)
3. Returns parsed JSON or throws an error

Key functions:
| Function | Endpoint | Purpose |
|---|---|---|
| `fetchDisasters()` | `GET /api/disasters` | All 10 disaster objects |
| `fetchDisasterById(id)` | `GET /api/disaster/:id` | Single disaster by numeric ID |
| `fetchDisasterByName(name)` | `GET /api/disaster/name/:name` | Single disaster by xBD slug |
| `getImageUrl(name, type, index)` | Returns URL string | Constructs image URL (not a fetch) |
| `analyzeDisaster(name, index)` | `POST /api/analyze` | Triggers AI model inference |
| `checkHealth()` | `GET /api/health` | Ping to check if backend is running |

---

## 📄 `dataService.js` — Local Data Query Layer

Works entirely on the **already-imported JSON data** — no network calls. Functions include:

- **`getAllDisasters()`** — returns all 10 disasters
- **`getDisastersByType(type)`** — filters by flood/earthquake/fire/etc.
- **`getDisastersByDateRange(start, end)`** — date comparison with JS `Date` objects
- **`getRecentDisasters(count)`** — sorts by date descending, returns top N
- **`searchDisasters(keyword)`** — searches name, location, country, description
- **`getDisasterColor(type)`** — maps type to hex color used on the map
- **`getSeverityColor(severity)`** — maps severity to hex color for badges
- **`formatNumber(num)`** — regex to add commas (`1234567` → `"1,234,567"`)
- **`formatDate(dateString)`** — `2018-09-14` → `"Sep 14, 2018"`

---

## 📄 `locationService.js` — Geospatial Utilities

Pure functions (no state, no React) for spatial operations:

### `calculateDistance(lat1, lon1, lat2, lon2)` — Haversine Formula
```js
const R = 6371; // Earth's radius in km
const dLat = toRadians(lat2 - lat1);
const a = Math.sin(dLat/2)² + cos(lat1)*cos(lat2)*Math.sin(dLon/2)²;
return R * 2 * atan2(√a, √(1-a));
```
The **Haversine formula** calculates the great-circle distance between two points on a sphere. Used in `getDisastersByLocation()` to find disasters within a radius.

### `filterDisasters(disasters, filters)` — Multi-criteria filter
Applies type, severity, date range, country, and minimum casualties filters in sequence. Each filter is optional — only applied if the filter value is set.

### `sortDisasters(disasters, sortBy, order)` — Flexible sorter
Switch on `sortBy` field: `date`, `casualties`, `displaced`, `economicLoss`, `affectedArea`, `name`. The `order` parameter reverses the comparison for ascending/descending.

### `formatCoordinates(lat, lng)` — Display formatting
Converts decimal degrees to compass notation: `-14.473` → `"14.4730°S"`.

---

## 📄 `chartConfig.js` — Chart.js Theme Config

Centralizes all Chart.js visual options so every chart looks consistent with the dark theme:

- `defaultChartOptions` — applied to bar and line charts: dark grid lines, slate-colored axis labels, dark tooltip background
- `pieChartOptions` — legend on the right, tooltip shows percentage of total
- `doughnutChartOptions` — same as pie but with `cutout: '70%'` (creates the hole in the middle)
- `lineChartOptions` — smooth curves with `tension: 0.4`, dot markers
- `barChartOptions` — horizontal bars (`indexAxis: 'y'`), no legend

---

## 🐍 Python Backend (`backend/`)

The backend is a **Flask REST API** that:
1. Serves xBD satellite images from disk
2. Runs the SiamUnet model for damage inference
3. Reads pre-computed JSON files for analytics endpoints

---

## 📄 `app.py` — Flask API Server

```python
app = Flask(__name__)
CORS(app, resources={r"/api/*": {"origins": ["http://localhost:3000", "http://localhost:5173"]}})
```

**Why CORS?** The frontend runs on port 3000, backend on port 5000 — different origins. Without CORS headers, the browser blocks all API calls. The `flask-cors` library adds the necessary `Access-Control-Allow-Origin` headers.

### Key Routes:

**`GET /api/health`** — Always returns `{"status": "healthy"}`. Used by the frontend to detect if backend is online before showing "Backend offline" warnings.

**`GET /api/disasters`** — Loads and returns `disasters.json`. Cached in `XBDDataProcessor.disasters_cache` after first load.

**`GET /api/images/<name>/<type>?index=0&image_id=xxx`** — Serves actual PNG satellite images from disk. Supports:
- `type = before` → `*_pre_disaster.png`
- `type = after` → `*_post_disaster.png`
- `type = thumbnail` → creates a 300×300 downscaled version via PIL

**`POST /api/analyze`** — The most important endpoint. Flow:
```
1. Parse { disaster_name, index, image_id } from request body
2. Resolve file paths via XBDDataProcessor
3. Load SiamUnet model (lazy — only on first request)
4. Run model_inference.analyze_disaster(pre_path, post_path)
5. Convert numpy arrays → base64 PNG strings
6. Return { heatmap, overlay, statistics, severity_level }
```
The **lazy model loading** (`if not model_loaded`) means the server starts instantly and only loads the 50MB+ model when the first analysis is requested.

**`GET /api/statistics`** — Reads `statistics.json` if it exists, otherwise computes basic stats from the disasters list.

---

## 📄 `model_inference.py` — The AI Brain

### Class: `SiamUnet(nn.Module)` — The Deep Learning Model

The **Siamese U-Net** architecture is specifically designed for **change detection** — comparing two images taken at different times.

**Why Siamese?** A standard U-Net can segment one image. A Siamese network runs TWO identical encoder streams (shared weights) and then computes differences between their feature maps. This makes it inherently good at detecting what CHANGED between pre and post-disaster images.

**Architecture walkthrough:**
```
Pre-image → Encoder1 (16ch) → Pool → Encoder2 (32ch) → Pool → Encoder3 (64ch) → Pool → Encoder4 (128ch) → Pool → Bottleneck (256ch)
Post-image → [same encoders, shared weights]

# Segmentation heads (is this a building or not?)
Bottleneck → UpConv4 → cat(skip, enc4) → Decoder4 → ... → conv_s → 2 classes (building/no building)

# Damage classification head (the KEY output)
diff = bottleneck_post - bottleneck_pre     ← difference at deepest feature level
diff → UpConv4_c → cat(diff, enc4_post - enc4_pre) → ... → conv_c → 5 classes
```

**The `_block` static method** creates a standard convolutional block:
`Conv2d → BatchNorm → ReLU → Conv2d → BatchNorm → ReLU`

BatchNorm stabilizes training by normalizing layer outputs. ReLU is the non-linear activation function. Every encoder/decoder stage uses this pattern.

### Class: `ModelInference` — Inference Pipeline

**`preprocess_image(path)`:**
```python
img = Image.open(path).convert('RGB')   # Load and ensure 3 channels
img_tensor = transforms.Compose([
    transforms.Resize((256, 256)),       # Normalize spatial dimensions
    transforms.ToTensor(),               # HxWxC numpy → CxHxW tensor, scales 0-255 → 0.0-1.0
])(img)
return img_tensor.unsqueeze(0)          # Add batch dimension: [C,H,W] → [1,C,H,W]
```

**`run_inference(pre_path, post_path)`:**
```python
with torch.no_grad():                   # Disable gradient computation (faster, less memory)
    out_pre, out_post, out_damage = model(pre_img, post_img)
damage_pred = torch.argmax(out_damage, dim=1)  # Pick highest-probability class per pixel
```
`argmax` across the 5-channel output gives one class label (0-4) per pixel.

**`generate_heatmap(damage_mask)`:**
Maps each class integer to an RGB color:
```
Class 0 (background): slate gray
Class 1 (no damage):  green
Class 2 (minor):      yellow
Class 3 (major):      orange
Class 4 (destroyed):  red
```

**`calculate_damage_scores(damage_mask)`:**
```python
severity_score = (minor * 0.25 + major * 0.60 + destroyed * 1.0) / total_pixels * 100
```
Weighted severity: destroyed pixels count 4x more than minor damage. Score 0-100.

**`generate_demo_damage_mask(pre_path, post_path)`** — The fallback when model weights are absent:
```python
diff = cv2.absdiff(pre_gray, post_gray)   # Pixel-level absolute difference
diff = cv2.GaussianBlur(diff, (5,5), 0)   # Smooth noise
damage_mask[diff < 15] = 1    # Very little change → no damage
damage_mask[diff 15-40] = 2   # Moderate change → minor
damage_mask[diff 40-80] = 3   # Large change → major
damage_mask[diff >= 80] = 4   # Massive change → destroyed
```
Actual satellite pixel differences correlate strongly with physical damage — this heuristic produces visually meaningful results even without the trained model.

---

## 📄 `data_processor.py` — xBD Dataset File Manager

`XBDDataProcessor` handles all disk I/O for the xBD dataset:

**`get_image_path(disaster_name, type, index)`:**
```python
pattern = f"{disaster_name}_*_pre_disaster.png"
matching_files = sorted(list(images_path.glob(pattern)))
return matching_files[index]   # index 0 = first image pair
```
Uses glob patterns to find files without knowing their exact names. Searches both `train/` and `test/` subdirectories.

**`get_all_image_pairs(disaster_name)`:**
For every `_pre_disaster.png`, finds the matching `_post_disaster.png` by string replacement:
```python
post_img = images_path / f"{base_name}_post_disaster.png"
```

**`create_thumbnail(image_path, size=(300,300))`:**
PIL's `thumbnail()` method resizes in-place while maintaining aspect ratio. Uses `LANCZOS` resampling (highest quality downscale algorithm).

---

## 📄 `analytics_routes.py` — Analytics API Routes

All routes read from `dashboard_analytics.json` — a pre-computed file. This means analytics queries are **instant** (JSON file read) instead of expensive database queries.

Routes:
| Endpoint | Returns |
|---|---|
| `GET /api/analytics/kpis` | Executive KPI metrics |
| `GET /api/analytics/type-distribution` | Count by disaster type |
| `GET /api/analytics/top-disasters?metric=casualties` | Top disasters ranked by metric |
| `GET /api/analytics/events?type=X&severity=Y&year=Z` | Filtered event list |
| `GET /api/analytics/summary` | All of the above combined |

The `/events` endpoint applies server-side filtering using list comprehensions:
```python
if disaster_type:
    filtered = [e for e in filtered if e['type'] == disaster_type]
```

---

## 📄 `location_routes.py` — Location API Routes

Reads from `disaster-locations.json`. Routes:

| Endpoint | Purpose |
|---|---|
| `GET /api/locations` | All location points |
| `GET /api/locations/filter?type=X&severity=Y` | Filtered locations |
| `GET /api/locations/search?q=harvey` | Name/location text search |
| `GET /api/locations/bounds` | Min/max lat/lon for map fitting |
| `GET /api/locations/heatmap` | `[[lat, lon, intensity], ...]` for heatmap layer |

The **bounds endpoint** is used to auto-zoom the map to fit all visible markers.

---
