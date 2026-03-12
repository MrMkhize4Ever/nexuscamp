# NexusCampus — Production MVP

**South African university discovery platform**
Built by NexusCode Digital · Ntokozo Miles Mkhize

---

## Project Structure

```
/nexuscampus
├── index.html              ← HTML shell + security headers
├── style.css               ← All styles (neural aesthetic + mobile overrides)
├── vercel.json             ← Vercel deployment config + HTTP security headers
├── .gitignore
│
├── /js
│   ├── analytics.js        ← Plausible + PostHog event tracking module
│   ├── map.js              ← Mapbox-ready GeoJSON + marker module
│   └── app.js              ← All application logic (async data loader)
│
└── /data
    └── universities.json   ← All 26 SA universities (edit data here)
```

## Deploying to Vercel

### Option A — Vercel CLI (recommended)
```bash
npm install -g vercel
cd nexuscampus
vercel          # follow prompts — deploys in ~30 seconds
```

### Option B — Vercel Dashboard
1. Push this folder to a GitHub repo
2. Go to https://vercel.com/new
3. Import the repo
4. **No build settings needed** — it's a static site
5. Click Deploy

The `vercel.json` in this repo sets all security HTTP headers automatically on Vercel.

---

## Updating University Data

Edit `/data/universities.json` — no code changes needed.

Add a university by copying an existing entry and updating:
- `name`, `abbr`, `location`, `province`
- `established`, `students`, `knownFor`
- `applyLink`, `website`
- `lat`, `lng` — required for future Mapbox map
- `mapEmbed` — Google Maps iframe URL

Redeploy to Vercel (or push to GitHub) — the new data loads automatically via `fetch`.

---

## Activating Analytics

### Plausible (privacy-first, GDPR-compliant)
1. Create account at https://plausible.io
2. Add your domain
3. Add to `<head>` in `index.html`:
   ```html
   <script defer data-domain="yourdomain.co.za"
           src="https://plausible.io/js/plausible.js"></script>
   ```
4. Done — `analytics.js` detects `window.plausible` automatically

**Events tracked automatically:**
- `pageview` — on load and SPA page changes
- `university_view` — when a student opens a university card
- `apply_click` — when a student clicks Apply (highest-value event)
- `search_query` — what students search for
- `university_saved` — when a university is saved to My Applications
- `university_removed` — when a university is removed

### PostHog
1. Create account at https://posthog.com
2. Add PostHog snippet to `<head>` in `index.html`
3. `analytics.js` detects `window.posthog` automatically — no other changes needed

---

## Activating Mapbox

1. Get free token at https://mapbox.com
2. Add to `<head>` in `index.html`:
   ```html
   <link href='https://api.mapbox.com/mapbox-gl-js/v3.2.0/mapbox-gl.css' rel='stylesheet'>
   <script src='https://api.mapbox.com/mapbox-gl-js/v3.2.0/mapbox-gl.js'></script>
   ```
3. Add a map container `<div id="map" style="width:100%;height:500px"></div>` where you want it
4. In `app.js`, after `loadData()` resolves, call:
   ```js
   NexusMap.init('YOUR_MAPBOX_TOKEN', universities);
   ```
5. Call `NexusMap.highlight('UCT')` when a user views a university to fly to it on the map

All 26 universities have `lat`/`lng` coordinates in the JSON.

---

## Mobile Performance

The app auto-detects low-end devices and slow connections using:
```js
const IS_MOBILE  = window.matchMedia('(max-width: 768px)').matches;
const IS_LOW_END = navigator.hardwareConcurrency <= 4 || navigator.deviceMemory <= 2;
const LITE_MODE  = IS_MOBILE || IS_LOW_END || prefersReducedMotion;
```

**Disabled on LITE_MODE:**
- Neural network canvas (42 nodes, continuous animation)
- Concentric ring animation
- Particle count reduced: 80 → 20
- 3D parallax mouse tracking
- Custom cursor → native cursor

**Always on (content never removed):**
- Search, autocomplete, results
- Save / Track / Apply buttons
- My Applications tracker
- Funding & scholarships panel
- Toast notifications

---

## Performance Targets

| Metric | Target | How |
|--------|--------|-----|
| First load | < 2s on 3G | No JS frameworks, async data fetch |
| Total size | < 1MB | style.css ~39KB, app.js ~52KB, JSON ~20KB |
| Mobile FPS | Smooth | LITE_MODE disables heavy canvas |
| Data usage | Minimal | Fonts preconnected, no images, no CDN JS |

---

## Contact

**Ntokozo Miles Mkhize** · NexusCode Digital
ntokozomkhize911@gmail.com · 069 424 9448 · Cape Town
