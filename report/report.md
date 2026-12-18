# NYC Arrests Explorer: Two Decades of Policing in New York City (2006–2025)

## Authors

- Lada Spektorovska (595755)
- Maksym Konshyn (595740)
- Nikita Dakhno (599440)

## Used technologies

1. Python 3
   - Standard library (`urllib`, `json`, `csv`, `math`, `subprocess`)
   - Socrata Query Language (SoQL) server-side aggregation
2. JavaScript (ES2020+, Typed Arrays)
   - D3.js (v7.9.0)
   - Leaflet (v1.9.4)
   - leaflet.heat (v0.2.0)
3. HTML5, SVG and CSS3 (CSS Grid, theme tokens, light/dark mode)
4. Node.js (data-layer sanity checks)
5. Esri World Light/Dark Gray Canvas (basemap tiles)
6. GitHub Pages (static hosting)

## Keywords

- policing
- crime
- New York City
- geography
- demography
- seasonality
- public safety

## Abstract

NYC Arrests Explorer is an interactive web dashboard built on 6,264,978 official NYPD arrest records from 2006 to 2025. Four linked views answer four questions about policing in New York City: where arrests concentrate, what offenses make up the total, who is arrested across charge severities, and when arrests happen over the week and year. The views are a three-layer precinct map (choropleth, density heat, and zoom-splitting severity donut clusters), a precinct detail panel with offense drill-down and indexed trends, 10×10 demographic waffle charts, and a weekday × month calendar heatmap.

Rather than sending six million raw rows to the browser or running a backend server, a Python script aggregates the data on the NYC Open Data API with SoQL into static JSON files and lazy-loaded cross-filter slices. Users filter by year, offense, and precinct, or click any demographic cohort or weekday to cross-filter the rest of the dashboard.

## Data sources + data preprocessing

### Data sources

- Arrest records: [NYPD Arrests Data (Historic), NYC Open Data (`8h9b-rp9u`)](https://data.cityofnewyork.us/Public-Safety/NYPD-Arrests-Data-Historic-/8h9b-rp9u/about_data), 6,264,978 rows × 19 attributes covering daily NYPD arrests from 2006-01-01 to 2025-12-31 via the [Socrata API endpoint](https://data.cityofnewyork.us/resource/8h9b-rp9u.json).
- Precinct boundaries: [NYC Open Data — Police Precincts (`y76i-bdw7`)](https://data.cityofnewyork.us/City-Government/Police-Precincts/y76i-bdw7), MultiPolygon geometry for all 78 NYPD precincts (`y76i-bdw7.geojson`).
- Precinct population: 2020 U.S. Census population (`P1_001N`) aggregated to precincts from [jkeefe/census-by-precincts](https://github.com/jkeefe/census-by-precincts), combined with block interior points from the [U.S. Census TIGERweb 2020 MapServer](https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_Census2020/MapServer/10/query) to compute Precinct 116's population.

### Preprocessing (`prep/build_data.py`)

Six million raw rows are too large to load directly in the browser, so `prep/build_data.py` runs all aggregation offline and writes static JSON files to `data/`.

1. Server-side SoQL queries: every aggregation runs `GROUP BY` on the Socrata server (by year, month, weekday, precinct, offense code, detailed offense code, severity, and demographic columns), so the raw rows are never downloaded. Responses are cached under `prep/cache/` by URL hash so reruns only re-aggregate locally.
2. Cleaning and label normalization:
   - Offense categories (`ky_cd`, 77 distinct categories) and detailed descriptions (`pd_cd`, 338 distinct descriptions) take their most frequent non-null label, title-cased with acronym preservation. Where two codes share a name, the script appends the dominant severity (such as *Dangerous Drugs (Misdemeanor)* vs. *Dangerous Drugs (Felony)*).
   - Blank or invalid `law_cat_cd` values (like `"9"` or `"(null)"`) and invalid `age_group` entries (like `"895"`) are grouped under `Unknown`. In the Race view, `American Indian / Alaskan Native` and `Other` are folded into one group in the UI while keeping their original indices in the data.
   - Four arrests in invalid precinct codes without polygons (`27`: 1 arrest, `483`: 3 arrests) are excluded from the precinct cubes and recorded in `meta.json`.
   - For the heat layer, points are binned server-side onto a `0.004°` (~400 m) grid inside the NYC bounding box (`40.4°–41.0° N`, `74.3°–73.6° W`). That excludes 7,116 records with missing or out-of-bounds coordinates (mostly from 2009–2012); those records remain in all other views.
3. Precinct geometry and boundary splits:
   - A topology-preserving Douglas–Peucker pass (`eps = 0.0001°`–`0.0003°`) simplifies shared borders once per arc so neighbouring precincts stay aligned without slivers, keeping per-feature area change under 1% and bringing `precincts.geojson` down to `372 KB`.
   - Two precincts were created during the 20-year span: Precinct 121 (Jul 2013, carved from 120 and 122) and Precinct 116 (Dec 19, 2024, carved from 105 and 113). Because the 2020 census precinct table predates Precinct 116, we reassigned every 2020 census block whose TIGER interior point falls inside the new 116 polygon. Precincts 105 and 113 use their pre-split populations (`199,218` and `135,221`) for 2006–2024 and post-split figures (`123,446`, `122,199`, and `88,794` for 116) from 2025 onward.
   - Precinct 22 (Central Park) has only 129 residents, so it is excluded from per-10k rates, rankings, and outlier thresholds.
4. Missing 2025 demographics: 147,237 records (52.8% of all 2025 arrests) have `"(null)"` for `perp_sex` and `age_group`. We keep 2025 in single-year views with the `Unknown` share shown as recorded and a warning banner above the waffles, exclude 2025 from "All years" Sex and Age totals, and start the app on 2024.
5. Core payload and lazy slices: the page loads about `3.3 MB` on startup (`meta.json`, `cube.json`, `demo.json`, `calendar.json`, `precincts.geojson`) and indexes it into `Int32Array` typed arrays in `js/data.js`. Per-year heatmaps (`data/heat/`), per-precinct PD descriptions (`data/pd/`), and cohort, weekday, and precinct × offense cross-filter files (`data/x/`) load on demand and are cached after first use.
6. Verification: every build checks that cube, demographic, calendar, PD, heat, and cross-filter totals match independent API queries. `test/check_data.js` runs further checks on the JS data layer under Node.js.

## Motivation

Over the past twenty years, policing in New York City went through major shifts: the peak and pullback of stop-and-frisk around 2009–2011, marijuana decriminalization followed by legalization in 2021, COVID-19 lockdowns in 2020, and a post-2020 rebound concentrated in felonies and retail theft. NYC Open Data publishes the full arrest history, but six million rows in a flat table make it hard to compare how location, offense type, demographics, and timing move together.

We built this dashboard around four questions corresponding to our six project tasks (T1–T6):

- Where (T3): which precincts have unusually high arrest counts or per-capita rates for an offense, and how do those hotspots move over 20 years?
- What (T5, T6): which offenses are most common in a precinct and year, what detailed charges (`pd_desc`) sit under a category, and how does local severity compare to the city average?
- Who (T1, T4): how do sex, race, and age distributions differ across charge severities and offense types?
- When (T2): what long-term trends and weekday or monthly cycles appear across different offenses?

We also wanted the interface to keep one caveat front and center: arrest records measure police activity, not crimes committed. Policy changes and deployment choices move arrest counts just as much as underlying incidents.

## Explanation of the design choices

### Layout and visual encodings

The page uses a 2×2 grid of four panels under a single global filter bar (Year slider and Play button, Offense dropdown, Precinct chip, and Cross-filter chip):

- View A — Where (Leaflet map): supports three layers for different spatial questions. The default Choropleth uses a sequential blue square-root scale fixed across 2006–2025 so animating through years shows actual changes in volume rather than re-scaling every frame. Dashed borders mark statistical outliers (`> Q3 + 1.5·IQR`), diagonal hatching marks precincts before they existed (121 before Jul 2013, 116 before Dec 2024), and a Count / Per 10k toggle normalizes by 2020 census population. The Density Heat layer (`leaflet.heat` on the 400 m grid) shows sub-precinct hotspots without polygon-area bias. Donut Clusters encode arrest volume by marker radius (`∝ √arrests`) and severity mix by the outer ring (Felony, Misdemeanor, Violation, Other); below zoom 12 they group by borough, and clicking a borough or zooming to level 12 splits them into precinct markers.
- View B — What (Precinct detail): combines three views for either the whole city or the selected precinct. Sorted horizontal bars show the top 10 offenses, with the remaining categories listed as a plain number ("Other") so their sum never compresses the bar scale; clicking any bar filters all views and loads the detailed `pd_desc` breakdown underneath (T5). The Over-time line chart indexes each series to its own 2006–2025 mean (`= 100`), putting a single precinct and the entire city on the same axis despite the ~50× difference in volume; clicking or dragging on the chart also sets the global year. Below it, a 100% stacked Severity Mix bar uses fixed colours (orange = Felony, violet = Misdemeanor, green = Violation, grey = Other) with a faded NYC average bar underneath when a precinct is selected.
- View C — Who (10×10 isotype waffles): shows three 10×10 person-icon grids (Felony, Misdemeanor, Violation) with toggles for Sex, Race, and Age, plus This year / All years. Each figure equals 1% of arrests at that severity level using Hamilton's largest-remainder method so every grid adds up to 100 figures. We chose waffles over pie charts (dropped in Design Sheet 1) because grouped units are easier to count and compare across columns than angles. Age uses a sequential green ramp, while Sex and Race use categorical colours. A footnote states that arrests reflect police activity, and a yellow warning banner appears whenever incomplete 2025 sex or age data is shown.
- View D — When (7×12 calendar heatmap): plots mean arrests per day by weekday (rows) and month (columns), with marginal row and column means. Dividing by the exact number of Mondays, Tuesdays, etc. in each month prevents 5-weekend months from skewing the cells. We chose a grid over the radial cycle diagram from Design Sheet 1 so rows and columns compare linearly. Toggling Abs / % switches from a sequential red scale (mean arrests per day) to a diverging blue–grey–red scale (% deviation from the period mean), separating seasonal and weekday swings from long-term volume changes.

### Linked interaction and cross-filtering

All four views follow the three global filters (year, offense, precinct) and support one active cross-filter at a time:

- Clicking a precinct on the map filters Views B, C, and D to that precinct.
- Clicking an offense bar in View B filters Views A, C, and D and opens the PD-description drill-down.
- Clicking a waffle cell or legend entry in View C filters the map, detail panel, and calendar to that demographic cohort.
- Clicking a calendar cell or weekday label in View D filters the map, detail panel, and waffles to that weekday.
- Pressing `Esc` clears the active cross-filter first, then the precinct. When a lazy slice takes more than 300 ms to load, the affected panel stays on its previous render and dims slightly instead of flashing blank. Any scope limit (such as the heat layer and PD drill-down not being cross-filtered) is noted directly in the view subtitle.
- Styling follows `prefers-color-scheme` (light and dark themes) and `prefers-reduced-motion`, and bars, waffle legend items, and calendar cells are keyboard-accessible.

### Changes from the Final Design Sheet (Design Sheet 5)

We kept Design Sheet 5's 2×2 layout and visual encodings, with five changes made during implementation:

1. Static D3 + Leaflet instead of Python/Dash/Plotly: Sheet 5 listed Dash, Plotly, and GeoPandas. Moving to static D3 v7 + Leaflet over pre-aggregated SoQL JSON and typed arrays removed the need for a running server, made year animation and cross-filtering instant, and allowed hosting directly on GitHub Pages.
2. PD-description drill-down and indexed timeline in View B: to cover T5 (offense hierarchy) without adding a fifth panel or sunburst, we added an on-demand `pd_desc` list below the top-10 bars whenever an offense is selected. We also indexed the trend line (`mean = 100`) and made it scrubbable so one precinct compares directly with the citywide curve.
3. Age toggle, multi-year mode, and % deviation in Views C and D: we added Age alongside Sex and Race in View C (T4), added This year / All years toggles to Views C and D, and defined View D's `%` mode as percent deviation from the period mean with row and column averages.
4. Cohort and weekday cross-filtering plus IQR outliers: beyond precinct selection, we added lazy `data/x/` slices for cohort and weekday cross-filtering, and brought over the `> Q3 + 1.5·IQR` outlier borders from Design Sheet 2.
5. Real precinct count and boundary-split populations: Sheet 5 assumed 77 precincts, whereas current NYC Open Data has 78 after Precinct 116 opened in December 2024. We handled both mid-period splits (121 and 116), pre-/post-split census populations for 105 and 113, Central Park's exclusion in Per-10k mode, and set the initial year to 2024 so the landing view has complete demographic data.

## Interesting observations

- Arrest volume fell 67% between 2010 and 2020 while the felony share nearly doubled: in View B, total arrests peaked at 422,322 in 2010, dropped to 140,413 in 2020 (stop-and-frisk pullback, decriminalization, and COVID-19 lockdowns), and rose back to 278,953 in 2025. Over the same period, felonies grew from 22.8% of arrests (2011) to 46.5% (2020) and 41.9% (2024), while violations fell from 7.8% (2014) to 0.2% (2021) and 0.9% (2024). Selecting *Dangerous Drugs (Misdemeanor)* and opening the PD drill-down shows a big piece of that drop: *Marijuana, Possession 4 & 5* alone reached 51,654 arrests in 2011 (over 12% of all NYPD arrests), fell to 941 in 2019, and hit 0 from 2022 onward after legalization in 2021 (Figure 5).
- Proactive and reactive offenses have opposite calendar patterns: across 2006–2025 (View D in `%` mode, Figure 4), Wednesdays average 1,053.2 arrests/day (+22.8% above the 857.6 mean), while Sundays drop to 586.2/day (−31.6%) and Mondays to 661.4/day (−22.9%), with December the lowest month (−16.2%). Filtering by offense separates two mechanisms. Discretionary enforcement such as *Dangerous Drugs (Misdemeanor)* drops −56% on Sundays and −50% on Mondays while rising +33% on Wednesdays and +32% on Fridays (Figure 5). Reactive offenses like *Assault 3* barely move across weekdays (−7% to +7%) and instead peak in warmer months (+7% May, +6% June, +5% July vs. −12% December), with *Felony Assault* peaking at +10% in June and +9% in July.
- Per-10k normalization exposes Midtown's commuter population and contrasts commercial vs. residential hotspots: in 2024, Precinct 14 (Midtown South, Manhattan) ranked first in both raw count (9,887 arrests) and per-capita rate (3,524.8 per 10k residents, over 5× the IQR outlier threshold of 672.4) because only 28,050 people live in an area packed with commuters and shoppers. Clicking Precinct 14 in View B shows a retail and transit offense profile led by *Petit Larceny* (21.1%, 2,082 arrests) and *Other Offenses Related to Theft* (11.3%) (Figure 2). Residential hotspots look very different: Precinct 75 (East New York, Brooklyn) ranked second by count in 2024 (8,675) with *Assault 3* (14.4%) and *Felony Assault* (9.1%) on top, down from 15,505 arrests in 2010 when *Dangerous Drugs (Misdemeanor)* alone accounted for 31.0%.
- Demographic shares vary sharply by offense, and youth robbery arrests follow the school calendar: from 2006 to 2024, male arrestees account for 84% of felonies, 82% of misdemeanors, and 93% of violations, while female share ranges from 11.3% in *Robbery* and 13.2% in *Dangerous Drugs (Misdemeanor)* up to 26.6% in *Felony Assault* and 30.5% in *Petit Larceny*. In the Age waffles, arrestees under 18 make up 9% of all felonies, yet account for 30.4% of *Robbery* arrests (and 60.4% are under 25). Cross-filtering on `Age: <18` for *Robbery* (Figure 3) reveals a clear school-year cycle in View D: arrests run +26% to +34% above average on Tuesday–Thursday, then fall on weekends (−36% Saturday, −49% Sunday) and during summer break (−15% July, −13% August, −12% September).
- A 2025 reporting break shows up immediately in the waffles: switching to 2025 in View C triggers the warning banner and reveals that 52.8% of 2025 records are missing `perp_sex` and `age_group`, while `perp_race` stays populated.

## Lessons learned

- Pushing `GROUP BY` queries to the Socrata API and checking every output file against independent API totals let us ship a 6.26M-row dataset on static GitHub Pages without a backend, and caught bugs like Sunday-vs-Monday weekday offsets and unmatched precinct codes early.
- Civic datasets come with real boundary and reporting quirks: Precincts 121 (2013) and 116 (2024) split mid-period, Central Park has 129 residents, and 52.8% of 2025 records lack sex and age. Encoding those gaps explicitly with hatching, pre-/post-split census denominators, and banners worked much better than silently dropping or hiding them.
- Fixed domains and relative scales matter when comparing across years or geographies: keeping the choropleth scale fixed across 2006–2025, indexing precinct vs. NYC trends to `mean = 100`, and offering `% deviation` in the calendar kept comparisons honest as total arrest volume dropped by two-thirds.
- Sketching separate Design Sheets (2–4) before merging into Sheet 5 let each teammate test a different angle first, so the combined 2×2 dashboard ended up simpler than any one of our early sketches.
- Demographic policing charts need careful framing: keeping the caveat that arrests reflect police activity visible on the page, avoiding loaded colour choices, and separating `Unknown` from recorded groups were just as important as the chart mechanics.

## Contributions of each teammate

All three teammates worked together on topic selection, initial data exploration, task definition, Design Sheets 1 and 5, testing, and the final report. Individual responsibilities were:

- **Lada Spektorovska (595755):** Created Design Sheet 4 (*Demographic Matrix & Map Explorer*), proposing the 10×10 normalized isotype waffle charts (View C), zoom-splitting donut clusters (View A), and demographic cross-filtering. Implemented View C's waffle grids, Hamilton apportionment, and 2025 missing-data banner (`js/app.js`, `js/data.js`), the Donut Clusters layer (`js/map.js`), cohort cross-filtering, and light/dark visual styling (`style.css`).
- **Nikita Dakhno (599440):** Created Design Sheet 3 (*NYC Policing Visualisation*), proposing the 2-D weekday × month calendar heatmap (View D) with the Abs / % toggle, the spatial density heatmap layer (View A), and hierarchical offense drill-down. Implemented View D's calendar heatmap, daily-mean and `%` deviation calculations (`js/app.js`, `js/data.js`), the `leaflet.heat` density layer (`js/map.js`), weekday cross-filtering, the on-demand PD-description drill-down, and data-layer verification checks (`test/check_data.js`).
- **Maksym Konshyn (595740):** Created Design Sheet 2 (*Spatial hotspots on a precinct map*), proposing the Leaflet choropleth with Count / Per-10k normalization, IQR outlier detection, year animation, the Precinct Detail panel (View B), and server-side aggregation. Built the Python SoQL preprocessing and GeoJSON simplification pipeline (`prep/build_data.py`), core typed-array cube indexing (`js/data.js`), the choropleth map layer (`js/map.js`), the global filter bar and View B's top-10 bars, indexed trend line, and severity bar (`index.html`, `js/app.js`), plus GitHub Pages deployment.

## Link to the project

- Deployed dashboard: [NYC Arrests Explorer](https://mavakon.github.io/nypd-arrests-explorer/)
- Source code: [github.com/mavakon/nypd-arrests-explorer](https://github.com/mavakon/nypd-arrests-explorer)

## Screenshots

Figure 1: Default 2×2 dashboard view for 2024 (citywide, all offenses), showing the precinct choropleth with dashed IQR outlier borders (View A), top-10 offenses, indexed 2006–2025 trend line and severity mix (View B), 10×10 sex waffles (View C), and the weekday × month calendar heatmap with marginal means (View D).
![Dashboard overview in 2024](images/01_overview.png)

Figure 2: Per-10k rate and linked filtering for Precinct 14 (Midtown South, Manhattan) and *Petit Larceny*. Midtown South stands out as a per-capita outlier (`742 per 10k`), View B expands the PD-description drill-down alongside NYC comparison lines, and Views C and D filter to Precinct 14.
![Precinct 14 per-10k rate and Petit Larceny drill-down](images/02_precinct14_per10k.png)

Figure 3: Cohort cross-filtering for *Robbery* and `Age: <18`. Clicking `<18` in View C (`31%` of felony robbery arrests across 2006–2024) filters Views A, B, and D to youth arrests, shows the `Age: <18 ×` chip and 2025 incomplete-demographics banner, and highlights the school-week vs. summer-break split in View D (`%` mode).
![Cross-filtering by Age <18 for Robbery arrests](images/03_crossfilter_youth_robbery.png)

Figure 4: Donut Clusters layer zoomed past level 12 to show precinct-level severity rings sized by `√arrests`, paired with 2006–2025 Race waffles in View C and citywide `%` calendar seasonality in View D (+23% on Wednesdays, −32% on Sundays).
![Zoomed precinct donut clusters, Race waffles, and citywide seasonality](images/04_donuts_precincts_race.png)

Figure 5: 2010 *Dangerous Drugs (Misdemeanor)* arrests on the Density Heat layer (`400 m` grid), with *Marijuana, Possession 4 & 5* (`51,595` arrests in 2010) at the top of View B's PD drill-down, the 2010–2021 decline in the trend line, and the weekday enforcement swing (−56% Sunday, −50% Monday vs. +33% Wednesday, +32% Friday) in View D.
![2010 Dangerous Drugs density heatmap, marijuana drill-down, and weekday enforcement cycle](images/05_heat_2010_drugs.png)
