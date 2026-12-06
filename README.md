# cartaxo-3d

This is an interactive 3D model of **Cartaxo e Vale da Pinta** (Portugal), built from open data and shown in the browser with three.js.

> **Status: work in progress.**
Display modes

The viewer offers three levels of visual detail:

<p align="center">
  <img src="images/gray_blocks.png" width="32%" alt="Gray blocks mode" />
  <img src="images/flat_colour.png" width="32%" alt="Flat colour mode" />
  <img src="images/full_aerial.png" width="32%" alt="Full aerial mode" />
</p>

Camera views

A few views showing the 3D environment and its camera perspectives.

<p align="center">
  <img src="images/camara.png" width="85%" alt="Camera view of central Cartaxo" />
</p>

Areas of interest

<p align="center">
  <img src="images/school_and_pratas.png" width="48%" alt="School and Pratas area" />
  <img src="images/vale_da_pinta.png" width="48%" alt="Vale da Pinta" />
</p>


## What the viewer shows

- Terrain from an elevation model (30 m; LiDAR-based terrain planned)
- ~12,600 building footprints, extruded, with hip/gable roofs and windows/doors near the town centres
- Roads, land use (vineyards, farmland, forest, parks), water, railway, pools and sports pitches
- Aerial photo draped over the ground, with a sharper tile over central Cartaxo
- Roof colours sampled from the aerial photo
- Trees: mapped trees plus canopy detected automatically from the aerial photo
- Orange dashed outline of the freguesia boundary, labels for a few landmarks, and four camera presets

Three display stages: **Gray blocks**, **Flat color**, **Full (aerial)**.

## Data sources and licences

| Layer | Source | Licence / credit |
|---|---|---|
| Roads, land use, water, railway, trees, boundary | OpenStreetMap via Overpass Turbo | ODbL. Credit "© OpenStreetMap contributors" |
| Building footprints | Overture Maps `buildings` theme (Microsoft ML Buildings + OpenStreetMap) | ODbL; see Overture's attribution requirements |
| Aerial photo | DGT orthophotos (Direção-Geral do Território), 2018, 25 cm, cropped and downscaled | Check the licence on the DGT record before redistributing |
| LiDAR (MDS/MDT) | DGT Centro de Dados (`cdd.dgterritorio.gov.pt`) | CC-BY-4.0. Credit DGT |
| Current terrain | 30 m elevation GeoTIFF supplied by the project author | Add the original source here |
| 3D engine | three.js r128 (loaded from jsDelivr) | MIT |


## Coordinate conventions

- Local metres, anchored on the Igreja Matriz de São João Batista in Cartaxo:
  `lon0 = -8.78598`, `lat0 = 39.16204`
- `x = (lon - lon0) * 111320 * cos(lat0)` (east is positive)
- `z = -(lat - lat0) * 110574` (**north is negative z**), `y` is up
- Focus box in local metres: `x -5700..3000`, `z -4700..5000`
- Focus box in degrees: west -8.853, east -8.750, south 39.116, north 39.205

## How the data was prepared

It was need [QGIS](https://qgis.org) (it includes GDAL) and Python 3 with `numpy`, `Pillow` and `opencv-python`. On Windows, run the GDAL commands in the **OSGeo4W Shell**, which is installed with QGIS.

### 1. OpenStreetMap (roads, land use, trees, boundary)

```
[out:json][timeout:240][maxsize:1073741824];
(
  nwr["building"](39.125,-8.895,39.255,-8.735);
  nwr["building:part"](39.125,-8.895,39.255,-8.735);
  way["highway"](39.125,-8.895,39.255,-8.735);
  way["railway"](39.125,-8.895,39.255,-8.735);
  node["natural"="tree"](39.125,-8.895,39.255,-8.735);
  way["natural"="tree_row"](39.125,-8.895,39.255,-8.735);
  node["highway"="street_lamp"](39.125,-8.895,39.255,-8.735);
  nwr["natural"~"wood|scrub|grassland|heath|water"](39.125,-8.895,39.255,-8.735);
  nwr["landuse"](39.125,-8.895,39.255,-8.735);
  nwr["leisure"](39.125,-8.895,39.255,-8.735);
  nwr["amenity"="parking"](39.125,-8.895,39.255,-8.735);
  nwr["waterway"](39.125,-8.895,39.255,-8.735);
  way["barrier"~"wall|hedge"](39.125,-8.895,39.255,-8.735);
  rel["boundary"="administrative"]["name"~"Vale da Pinta|Cartaxo"](39.125,-8.895,39.255,-8.735);
);
out geom;
```

OpenStreetMap alone is sparse in Cartaxo (about 390 buildings within 1.5 km of the church), so the footprints come from Overture instead.

### 2. Building footprints (Overture)

```
pip install overturemaps
overturemaps download --bbox=-8.895,39.125,-8.735,39.255 -f geojson --type=building -o cartaxo_buildings.geojson
```

### 3. Aerial photo (DGT orthophotos)

The 2018 25 cm orthophoto service from the DGT SNIG record, add it in QGIS, and export two crops with GDAL. Use the OSGeo4W Shell, in the folder with the source tiles:

```
dir /b *.tif > list.txt
gdalbuildvrt -input_file_list list.txt all.vrt
gdal_translate -of VRT -b 1 -b 2 -b 3 all.vrt rgb.vrt

:: whole focus box, about 2 m per pixel
gdalwarp -multi -wo NUM_THREADS=ALL_CPUS -t_srs EPSG:4326 -te -8.853 39.116 -8.750 39.205 -tr 0.00002 0.00002 -r average -co COMPRESS=JPEG -co JPEG_QUALITY=85 -co PHOTOMETRIC=YCBCR -co TILED=YES rgb.vrt cartaxo_wide.tif

:: central Cartaxo, about 0.5 m per pixel
gdalwarp -multi -wo NUM_THREADS=ALL_CPUS -t_srs EPSG:4326 -te -8.7992 39.153 -8.7728 39.171 -tr 0.000005 0.000005 -r average -co COMPRESS=JPEG -co JPEG_QUALITY=85 -co PHOTOMETRIC=YCBCR -co TILED=YES rgb.vrt cartaxo_centre.tif
```

### 4. LiDAR (DGT, still in progress !!)

Used the QGIS plugin **DGT CDD Downloader**. In the Processing Toolbox choose *DGT CDD LiDAR Downloader (password)*. A free account on `cdd.dgterritorio.gov.pt` is required.

| Run | Collections | Extent (type it in the Extent box) |
|---|---|---|
| Whole area, 2 m | MDS-2m, MDT-2m | `-8.853,-8.750,39.116,39.205 [EPSG:4326]` |
| Centre, 0.5 m | MDS-50cm, MDT-50cm | `-8.800,-8.770,39.150,39.175 [EPSG:4326]` |

Keep all four collections in one folder (`lidar/`). The plugin creates one subfolder and one `.vrt` per collection. Then reduce and crop:

```
gdalwarp -t_srs EPSG:4326 -te -8.853 39.116 -8.750 39.205 -tr 0.00004 0.00004 -r average -dstnodata -9999 -co COMPRESS=DEFLATE -co PREDICTOR=3 MDT-2m.vrt dtm_wide.tif
gdalwarp -t_srs EPSG:4326 -te -8.853 39.116 -8.750 39.205 -tr 0.00004 0.00004 -r average -dstnodata -9999 -co COMPRESS=DEFLATE -co PREDICTOR=3 MDS-2m.vrt dsm_wide.tif
gdalwarp -t_srs EPSG:4326 -te -8.7992 39.153 -8.7728 39.171 -tr 0.00001 0.00001 -r average -dstnodata -9999 -co COMPRESS=DEFLATE -co PREDICTOR=3 MDT-50cm.vrt dtm_centre.tif
gdalwarp -t_srs EPSG:4326 -te -8.7992 39.153 -8.7728 39.171 -tr 0.00001 0.00001 -r average -dstnodata -9999 -co COMPRESS=DEFLATE -co PREDICTOR=3 MDS-50cm.vrt dsm_centre.tif
```

Height above ground is `DSM - DTM`. The LiDAR will replace the estimated building heights, help find missing buildings, and place trees with real heights. **This step is not yet integrated into the viewer.** A first download covered only part of the area, so the extents above must be re-run and checked.

## How the viewer is built

1. Project everything to local metres (see above) and crop to the focus box.
2. Merge Overture footprints with OpenStreetMap layers. Use `height` or `num_floors` when present, otherwise estimate from footprint size and the distance to the town centre.
3. Crop and compress the orthophotos to JPEG and sample a roof colour for each footprint (shadowed or vegetated samples fall back to a terracotta palette).
4. Detect extra terracotta roofs and dark-green canopy in the aerial photo, excluding areas already covered by footprints and roads (OpenCV: HSV thresholds, distance-transform watershed to split touching roofs, minimum-area rectangles).
5. Embed everything (data, DEM as Int16 in decimetres, both images) into one self-contained HTML file with three.js. The result is about 11 MB.

## Known limitations

- **Heights are mostly estimated.** Only a few dozen buildings carry a tagged height. LiDAR heights are not applied yet. In the part of the centre covered by early LiDAR data, measured heights suggested the estimates were too tall.
- **Automatic roof and tree detection is approximate.** It only finds terracotta roofs, so flat, white or grey roofs are often missing. Detected buildings are plain rectangles with guessed heights. Trees may include shrubs, orchards and some vineyards, and the number of trees is capped for performance.
- **Terrain is a 30 m surface model**, so rooftops and treetops are baked in until the LiDAR terrain is used.
- **The aerial photo already has houses and shadows painted on the ground**, so they appear twice (flat under the 3D buildings).
- **The Vale da Pinta label is inferred** from the densest building cluster inside the freguesia boundary, not from a named object. Verify it.
- **Machine-detected footprints are rough**, and the orthophoto and footprints do not align to the metre.

## Repository layout

```
cartaxo-3d/
  README.md
  DATA.md            where each data file comes from, with dates
  scripts/           processing scripts (projection, merging, image sampling, detection, HTML build)
  viewer/            viewer template (three.js) without embedded data
  data/              ignored by git: raw and intermediate files
```

## Credits

Map data © OpenStreetMap contributors (ODbL). Building footprints from Overture Maps, including Microsoft ML Buildings. Aerial imagery, orthophotos and LiDAR from Direção-Geral do Território (DGT). 3D rendering with three.js.
