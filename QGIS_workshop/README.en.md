# QGIS: A Two-Hour Hands-On Workshop

[한국어](README.md) · **[Open the presentation](https://littlekg87.github.io/lecture/QGIS_workshop/)**

An introductory GIS workshop for graduate students and researchers in history and the humanities. No prior GIS experience is assumed. The Korean-language presentation explains tables, geometry, coordinate reference systems, scale and layers, followed by step-by-step exercises using QGIS 3.44 LTR.

## Getting started

1. Open the presentation above in a web browser.
2. Click **실습 파일** (Practice files) to download the three CSVs listed below.
3. Download external datasets separately using the original-source links in this README.
4. Follow the exercises in QGIS and save your project and outputs in your own working folder.

Use **목차** for navigation, scroll within practice pages, expand supplementary explanations and click images to enlarge them. **전체 읽기** displays all slides in one continuous document.

For offline viewing, use **Code → Download ZIP** in the repository and open `QGIS_workshop/index.html` in a browser. Keep `index.html` beside its `data` folder. External websites and online basemaps require an internet connection.

## Workshop sequence

| Topic | Exercise or focus |
|---|---|
| GIS foundations | Historical GIS examples, tables and maps, vectors and rasters, CRS, scale and layers |
| Points | Geocode addresses and map ports, warehouses and distribution locations |
| Lines | Connect port → warehouse → distribution location; encode goods with color and quantity with width |
| Polygons | Digitize the Korean Peninsula and export geometry as WKT in a CSV |
| Buffers and spatial relationships | Create 3 km warehouse buffers and select distribution points inside them |
| External data | Open National Institute of Korean History SHP and GeoPackage datasets; inspect attributes, dates and sources |
| Georeferencing | Register control points across the full Daedongyeojido map and inspect the result |
| AI assistance | Extract and review candidate fortification symbols near the Amnok and Tumen rivers; transform pixel coordinates |

## Included practice data

These CSVs are distributed **unchanged from the original workshop files**, including their encoding.

| File | Contents | Data rows |
|---|---|---:|
| [01_places_geocoding.csv](data/01_points/01_places_geocoding.csv) | Address table with blank latitude and longitude | 16 |
| [01_places_geocoding_complete.csv](data/01_points/01_places_geocoding_complete.csv) | Point table with coordinates filled in | 16 |
| [02_relief_movements.csv](data/02_lines/02_relief_movements.csv) | Origin/destination coordinates, goods and quantities | 19 |

For individual downloads, open a CSV link and click GitHub's **Download raw file**, or use the presentation's **실습 파일** menu.

- Point columns: `id`, `장소이름` (place name), `종류` (type), `현재 주소` (current address), `위도` (latitude), `경도` (longitude).
- Point composition: 3 ports, 3 warehouses and 10 distribution locations in Busan.
- Line columns: `id`, `출발지` (origin), `출발 위도`, `출발 경도`, `도착지` (destination), `도착 위도`, `도착 경도`, `물건 종류` (goods), `물건 수량` (quantity).
- Five goods categories: rice, flour, powdered milk, clothing and blankets. Multiple records share an origin/destination pair, so some of the 19 line features overlap on the map.

**The relief movements, quantities and assigned site functions are fictional teaching examples.** The data uses present-day addresses and coordinates and does not reconstruct documented historical logistics. Straight lines represent connections, not actual transport routes.

### Coordinates and Korean text

- Latitude/longitude CSVs use **EPSG:4326 / WGS 84**. Set X to longitude and Y to latitude.
- For the Busan buffer exercise, reproject the layer to **EPSG:5179 / KGD2002 Unified CS** before creating a 3 km buffer. Reprojection changes coordinate values; merely assigning a different CRS does not.
- If Korean text is garbled in Excel, use **Data → From Text/CSV** and select **UTF-8** rather than opening the file by double-clicking.
- For new QGIS CSV exports, use UTF-8 and `WRITE_BOM=YES`. Choose `GEOMETRY=AS_XY` for points or `AS_WKT` for polygons, and document the CRS separately.

## Original sources for external materials

Original external datasets are **not bundled** in this folder. Download them from their providers.

| Material | Source | Download or use |
|---|---|---|
| Modern-period historical maps and locations | [NIKH Modern Geographic Information](https://hgis.history.go.kr/mod_g1/main.do) | Compare maps, inspect facility details and use the map download interface |
| Historical facility points (SHP) | [NIKH open datasets](https://hgis.history.go.kr/pro_g1/dataset.do) | Download the ZIP under **근대지리정보 심볼 포인트**. Keep the `.shp`, `.shx`, `.dbf`, `.prj` and other companion files together |
| Railway network (GeoPackage) | [NIKH open datasets](https://hgis.history.go.kr/pro_g1/dataset.do) | GIS download under **철도망 라인정보 공간 데이터**. Expand the GPKG in QGIS to inspect its layers |
| Historical topographic map sheet index | [NIKH open datasets](https://hgis.history.go.kr/pro_g1/dataset.do) | XLS under **일제시기 지형도 도엽 목록**, for checking map dates and sheets |
| Daedongyeojido (JPG) | [Wikimedia Commons: Daedongyeojido-full.jpg](https://commons.wikimedia.org/wiki/File:Daedongyeojido-full.jpg) | **Original file** provides the high-resolution scan. Use a smaller version to learn georeferencing and the original for symbol inspection |

Follow each provider's attribution and usage terms. For NIKH facility points, a map date should not automatically be interpreted as a facility's founding date; inspect the accompanying metadata.

The Daedongyeojido page identifies Kim Jeong-ho's 1861 map and a Kyujanggak copy. Downloaded images can differ from the instructor's working copy in resolution or margins. **Create control points for your own image. Do not apply the appendix's transformation coefficients to a different image without recalculating and checking them.**

## Outputs created during the exercises

Polygons, buffers, selected points, GCP `.points` files, georeferenced images, AI-extracted fortification points and QGIS projects are exercise outputs and are not included in this public data bundle. Screenshots show the instructor's demonstration. Its 52 retained candidates and reported residuals are specific to that demonstration, not a complete inventory or validated historical locations.

## References

- GIS theory and historical examples: Geunha Kim's Pukyong National University H-GIS lecture — [original presentation](https://littlekg87.github.io/lecture/2026_Pukyong_GIS/). The data normalization section is omitted from this workshop.
- [QGIS 3.44 User Guide](https://docs.qgis.org/3.44/en/docs/user_manual/)
- [Instructor portfolio](https://kunslab.com/)

Cite the original sources of external example images and datasets shown in the presentation.
