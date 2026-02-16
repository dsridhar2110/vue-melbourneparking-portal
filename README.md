# ParkPulse & Co. — Melbourne Parking

A Vue.js single-page application that helps users discover parking in Melbourne and explore data-driven insights: car ownership trends, CBD population statistics, and historical parking availability with search and filters.

---

## Key Features

- **Home** — Landing page with a three-step guide (destination search, find parking, explore insights).
- **About** — Company and project overview with section cards.
- **Car Ownership Trends** — Interactive ECharts line chart of Victorian vehicle registrations (quarterly, 2016–2021) with impact summary and share action.
- **Parking History** — Search by zone or street; filter by year, month, day of week, and hour; multi-select filters; integration with parking API for markers and metadata.
- **Features hub** — Melbourne parking statistics view with chart type selector (e.g. car ownership, CBD population).
- **Reusable UI** — Line chart and forecast chart components (ECharts), multi-select dropdown, toggle switch, breadcrumbs.
- **API layer** — Centralised HTTP client; parking API (markers, meta, exists) and vehicle API (quarterly data).

---

## Tech Stack

| Category   | Technology        |
| ---------- | ----------------- |
| Framework  | Vue 3.4           |
| Router     | Vue Router 4.5    |
| Build      | Vite 5            |
| Styling    | Tailwind CSS 3.3  |
| Charts     | ECharts 6         |
| Tooling    | PostCSS, Autoprefixer, @vitejs/plugin-vue |
| Deploy     | gh-pages, shx     |

*(Taken from `package.json`.)*

---

## Setup

**Prerequisites:** Node.js (v18+ recommended) and npm.

1. **Clone and install**
   ```bash
   git clone <repository-url>
   cd vue-fit5120-onboardingproject-main
   npm install
   ```

2. **Run locally**
   ```bash
   npm run dev
   ```
   Open the URL shown in the terminal (e.g. `http://localhost:5173`).

3. **Build for production**
   ```bash
   npm run build
   ```

4. **Preview production build**
   ```bash
   npm run preview
   ```

Optional: set `VITE_API_BASE` in a `.env` file if the app should call a different backend base URL.

---

## Project Structure

```
src/
├── components/       # Reusable UI
│   ├── linechart.vue
│   ├── forecastchart.vue
│   ├── ToggleSwitch.vue
│   ├── MultiSelect.vue
│   └── breadcrumbs.vue
├── views/            # Page-level components (routes)
│   ├── home.vue
│   ├── about.vue
│   ├── feature.vue
│   ├── car_ownership.vue
│   ├── cbd_population.vue
│   └── parking_history.vue
├── router/           # Vue Router configuration
│   └── index.js
├── api/              # API clients
│   ├── parking.js
│   └── vehicle.js
├── lib/              # Shared utilities
│   └── http.js
├── assets/           # Styles and static assets
│   └── tailwind.css
├── App.vue
└── main.js
```

No global state store (Vuex/Pinia) is used; state is local to views and components.

---

## Screenshots

Add your own screenshots under `docs/screenshots/`. Suggested filenames:

| Screen            | Placeholder path                    |
| ----------------- | ----------------------------------- |
| Home              | `docs/screenshots/home.png`         |
| About             | `docs/screenshots/about.png`        |
| Car Ownership     | `docs/screenshots/car-ownership.png`|
| Parking History   | `docs/screenshots/parking-history.png` |

**Home**

![Home](docs/screenshots/home.png)

**About**

![About](docs/screenshots/about.png)

**Car Ownership Trends**

![Car Ownership](docs/screenshots/car-ownership.png)

**Parking History**

![Parking History](docs/screenshots/parking-history.png)

---

## License

All rights reserved — ParkPulse & Co.
