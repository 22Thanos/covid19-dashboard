# Coronavirus Dashboard (SD): open-source version

An open-source take on the Esri "Monitoring COVID-19: A Dashboard" exercise, built with Leaflet and Chart.js.
The layout, colors and widgets are styled to match the finished-dashboard screenshot on page 14 of the PDF.
The data is the same Johns Hopkins CSSE COVID-19 Cases V2 feature service the Esri exercise uses.

| Exercise step | Here |
|---|---|
| 1. Map: JHU layers, Dark Gray Canvas basemap, refresh 60 min | Live JHU Cases and Deaths layers, Esri Dark Gray Canvas tiles, auto-refresh every 60 min |
| 2. Pop-up: County, Province/State, Country/Region, Confirmed, Deaths, Last Update | Same fields, same order |
| 3. Dark theme | Dark theme |
| 4. Map: line scalebar, legend, search, zoom | All four (search covers JHU locations) |
| 5. List: max 50, sort Last Update desc, actions Pan + Flash | Same; click a row to pan to it and flash it |
| 6. Indicators: Sum Confirmed (red), Sum Deaths (white) | Same, docked on the right |
| 7. Serial chart "Total Cases": Confirmed + Deaths | Upright bars, Confirmed red and Deaths white, matching the finished-dashboard screenshot on PDF p.14 |
| 8. Filter by map extent: list, indicators, chart | All update on every pan or zoom |
| 9. Header "COVID-19 Outbreak", "2019-2020", white icon | Same |
| 10. Share publicly | Host on GitHub Pages, then submit the URL |

Notes
- JHU stopped updating the data on 3/10/2023, so the totals are final: 676,609,955 confirmed and 6,881,955 deaths across all records.
- Records without coordinates (about 0.4%) aren't mapped, so they can't appear in the map-extent totals.
- `data/` holds a snapshot taken 12/11/2026. The page loads it automatically if the live feed is unreachable.
- To run locally: `python -m http.server` in this folder, then open http://localhost:8000.
