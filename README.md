# Japan 47 Prefectures — CC0 Public Domain Maps, SVG Outlines & Dataset

Free **CC0 1.0 (Public Domain)** printable maps of Japan, 47 individual prefecture SVG/PNG silhouettes, and structured reference data (`CSV`, `JSON`, `GeoJSON`) — ready for classrooms, geography quizzes, web apps, D3/GIS visualizations, editorial graphics, and commercial print.

- **Interactive Printable Map Library (A4 PDF / PNG / SVG):** https://www.prefecturestea.com/printable-japan-map
- **Interactive Japan Map Maker (Color Visited Prefectures):** https://www.prefecturestea.com/japan-map-maker
- **Complete 47 Prefectures Reference Table (Kanji, Capitals, Population):** https://www.prefecturestea.com/list-of-japanese-prefectures
- **47 Individual Prefecture Silhouettes (SVG & PNG):** https://www.prefecturestea.com/japanese-prefecture-outlines
- **Machine-Readable Site Index (`llms.txt`):** https://www.prefecturestea.com/llms.txt
- **Hosted Streamable HTTP MCP Endpoint (4 Japan map tools, no auth):** `https://www.prefecturestea.com/mcp/japan-maps` (overview: https://www.prefecturestea.com/agents)

## What's Included

| Folder | Files | Formats | Contents |
|---|---|---|---|
| `data/` | 3 | `CSV`, `JSON`, `GeoJSON` | All 47 prefectures (ISO 3166-2 `JP-01`–`JP-47`, English, kanji, hiragana, region, capital, area km², 2020 census & 2025 preliminary census, simplified Natural Earth polygons) |
| `maps/` | 81 | `SVG`, `PNG`, `PDF` (A4) | 9 national maps (blank, romaji, kanji, hiragana, kanji+romaji, numbered quiz + answer key, 8 regions) + 18 regional maps (blank & labeled for all 9 regions) |
| `outlines/` | 94 | `SVG`, `PNG` | Individual clean vector & raster silhouette for every prefecture (`01-hokkaido` through `47-okinawa`) |

## Quick Usage

### Python / pandas
```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/carrabre/japan-47-prefectures-cc0-maps/main/data/japanese-prefectures.csv")
print(df.head())
```

### JavaScript / GeoJSON
```js
const res = await fetch("https://raw.githubusercontent.com/carrabre/japan-47-prefectures-cc0-maps/main/data/japan-prefectures.geojson");
const japanGeo = await res.json();
```

## Notes on Map Geometry & Sources
- Polygons are simplified from Natural Earth public domain boundaries for clean print and web rendering, moving the Amami Islands to Kagoshima Prefecture where they belong administratively.
- Official population & area statistics come from the Statistics Bureau of Japan (e-Stat / 2020 Census & 2025 preliminary figures) and Geospatial Information Authority of Japan (GSI).
- Every file in this repository is released under **CC0 1.0 Universal** (no attribution required; links back to [prefecturestea.com](https://www.prefecturestea.com/printable-japan-map) are always appreciated).

## Related Prefectures Tea Open Data & Tools
- [Japanese Traditional Patterns (Wagara) CC0 SVG Library](https://github.com/carrabre/japanese-traditional-patterns-cc0-svg) — [Live gallery](https://www.prefecturestea.com/japanese-patterns)
- [Japan Tea Regions Geo Data](https://github.com/carrabre/japan-tea-regions-geo-data) — [Interactive Tea Map](https://www.prefecturestea.com/japanese-tea-map)
- [Japanese Tea Production Data (MAFF 2015–2025)](https://github.com/carrabre/japanese-tea-production-data)
- [Japanese Tea Kanji Anki Deck](https://github.com/carrabre/japanese-tea-kanji-anki)
- [Japan Konbini Tea Pocket Guide](https://github.com/carrabre/japan-konbini-tea-pocket-guide)
- [Prefectures Tea MCP Server](https://github.com/carrabre/prefectures-tea-mcp)

## Additional Free Japan Map Formats & 2027 Tools
- **Excel Choropleth Map of Japan (Color 47 Prefectures by Value):** https://www.prefecturestea.com/japan-map-excel
- **Editable PowerPoint Map of Japan (`.pptx`):** https://www.prefecturestea.com/japan-map-powerpoint
- **3D Printable STL & Heightmap of Japan:** https://www.prefecturestea.com/japan-map-stl
- **Clean GeoJSON Boundaries & Topology:** https://www.prefecturestea.com/japan-map-geojson
- **Printable Japan Prefectures Classroom Test & Answer Key:** https://www.prefecturestea.com/japan-prefectures-test-printable
- **47-City Japan Trip Dates & Weather Checker:** https://www.prefecturestea.com/japan-trip-dates
- **2027 Japan Calendar (Reiwa 9 / 17 Holidays) & Sakura Forecast:** https://www.prefecturestea.com/printable-2027-japan-calendar · https://www.prefecturestea.com/japan-sakura-tea-travel-2027
