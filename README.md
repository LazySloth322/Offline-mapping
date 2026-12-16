# Offline-mapping
This guide will provide basic step-by-step instructions how to setup self-hosted world offline maps (Only maps! No satellite imagery). This guide, first of all, written for myself

![Wien](https://github.com/LazySloth322/Offline-mapping/blob/main/Wien.png)

# Guide
## Software
1. Docker
2. tilemaker
3. tileserver-gl
4. Any browser

## Step #1
First of all you need to install Docker. To install use official [Docker website](https://www.docker.com/get-started/) or my [cheatsheet](https://github.com/LazySloth322/Offline-mapping/blob/main/Docker_installation.md)

After successful installation pull following images to use them offline:
- `ghcr.io/systemed/tilemaker:master`
- `maptiler/tileserver-gl:latest`

To pull Docker image use `docker pull <image_name>`
> [!NOTE]
> If you are using linux: `sudo docker pull <image_name>`

> [!TIP]
> Downloading Docker images as `.tar` files: `docker save -o <path for generated tar file> <image name>`
>
> To load Docker image from `.tar` file run `docker load --input <image_name>.tar`

## Step #2
Download this repository!

Download `.osm.pbf` file of country or region you want from [Geofabrik](https://download.geofabrik.de/index.html)

Now it is obligatory needed to convert `.osm.pbf` to `.mbtiles` using `tilemaker`. Just move to folder, where `config-openmaptiles.json` and `process-openmaptiles.lua` are located, copy your `.osm.pbf` file there and simply run:

`docker run -it --rm -v "${PWD}:/data" ghcr.io/systemed/tilemaker:master /data/<name>.osm.pbf --output /data/<output_name>.mbtiles --config /data/config-openmaptiles.json --process /data/process-openmaptiles.lua`

**Merging**

Just add `--merge` and the end of the command above. Note: output `.mbtiles` file must already exist for a successful merge.

>[!NOTE]
> It is recommended to download the smallest object possible and then merging it up to something bigger (i.e. from different regions to whole country) if you have lower than 16GB of RAM.
>
>16GB of RAM will easily process `.osm.pbf` files up to ~1.5GB

## Step #3

- Move your `.mbtiles` file to `tileserver` folder
- Open `config.json` and change `*.mbtiles` to your `<output_name>.mbtiles` file name.
- Move to `tileserver` folder and then execute `docker run -it --rm -v "${PWD}:/data" -p 8080:8080 maptiler/tileserver-gl:latest`
- Open web-browser and enter `http://localhost:8080` link
- Select "Viewer"
- Zoom out until you see something on a map.
- Enjoy!

> [!NOTE]
> If any issuses seen (something not loading on different levels) please clear your browser cache within last day

## Optional step: setting up world ocean (vector, z0–z13)

This builds a **vector** ocean layer for the whole world with `tilemaker` (no QGIS, no `ogr2ogr`, no `tippecanoe`). It is separate from your region map: it is just another vector source in `style-local.json`.

### Files you need

Put all of these into one working folder (e.g. `ocean/`):

1. `water_polygons.shp` + `.shx` + `.dbf` + `.prj` + `.cpg` — the **unprojected** WGS84 (EPSG:4326) package from [osmdata.openstreetmap.de](https://osmdata.openstreetmap.de/data/water-polygons.html): download `water-polygons-split-4326.zip` (~0.9 GB) and extract it. Do **not** take the `3857` (Mercator) one — tilemaker expects raw lon/lat (WGS84).
2. `config-ocean.json` — a config with a single `ocean` layer (contents below).
3. `process-ocean.lua` — a tiny Lua file (contents below).
4. Install nothing else locally: all processing runs in the `ghcr.io/systemed/tilemaker:master` Docker image.

### `config-ocean.json`

```json
{
  "layers": {
    "ocean": {
      "minzoom": 0,
      "maxzoom": 13,
      "source": "water_polygons.shp",
      "filter_below": 12,
      "filter_area": 0.5,
      "simplify_below": 13,
      "simplify_level": 0.0001,
      "simplify_ratio": 2,
      "simplify_algorithm": "visvalingam"
    }
  },
  "settings": {
    "minzoom": 0,
    "maxzoom": 13,
    "basezoom": 13,
    "include_ids": false,
    "bounding_box": [-180, -85.0511, 180, 85.0511],
    "name": "World Ocean",
    "version": "1.0",
    "description": "Vector ocean from OSM coastline water polygons",
    "compress": "gzip"
  }
}
```

Why these choices:

- `maxzoom`/`basezoom` = 13 keeps the file around **7–10 GB** (z14 would be ~20+ GB by itself). MapLibre will overzoom z13 tiles on the client at z14+.
- If you have plenty of disk and want full detail at z14, change the layer's `maxzoom` and `settings.maxzoom`/`settings.basezoom` to `14`. It will roughly triple the size.
- `simplify_below: 13` means z13 gets the full data and z0–z12 get progressively simplified polygons.
- `filter_below: 12` drops holes/parts smaller than the threshold at z0–z11 to keep low-zoom tiles light; ocean polygons are huge, so this is safe.
- `bounding_box` in degrees; `-85.0511..85.0511` is the Web Mercator limit tilemaker can represent.

### `process-ocean.lua`

```lua
function node_function() end
function way_function() end

function attribute_function(attr, layer)
  if layer == "ocean" then
    return { class = "ocean" }
  end
  return attr
end
```

`attribute_function` is the only function tilemaker needs for shapefile input; the two empty OSM callbacks are harmless placeholders because the `.osm.pbf` input is not used at all.

### Build

From the folder containing the shapefile and both files:

```bash
docker run -it --rm -v "${PWD}:/data" -w /data \
  ghcr.io/systemed/tilemaker:master \
  --output /data/worldocean.mbtiles \
  --config /data/config-ocean.json \
  --process /data/process-ocean.lua \
  --bbox -180,-85.0511,180,85.0511
  --shard-stores
```

Notes:

- There is **no input `.osm.pbf`** — tilemaker reads the shapefile directly, and `--bbox` supplies the extent (the `bounding_box` in the JSON is a fallback if you omit `--bbox`).
- The relative `source` path `water_polygons.shp` is resolved from the container working dir, hence `-w /data`.
- **RAM:** the 1.2 GB shapefile with ~80 million vertices is held in memory; expect several GB (comfortably fits 16 GB). Build time for the world at z13 is on the order of hours.
- Output should be checked with `ls -lh worldocean.mbtiles`.

### Wire it into tileserver-gl

Move `worldocean.mbtiles` into the `tileserver/` folder and edit:

`tileserver/config.json` — add under `"data"`:

```json
"worldocean": {
  "mbtiles": "worldocean.mbtiles"
}
```

`tileserver/styles/osm-liberty/style-local.json` — add under `"sources"`:

```json
"worldocean": {
  "type": "vector",
  "url": "mbtiles://{worldocean}"
}
```

and add this layer near the top of `"layers"` (after `"background"`, before the OSM layers):

```json
{
  "id": "ocean-fill",
  "type": "fill",
  "source": "worldocean",
  "source-layer": "ocean",
  "filter": ["==", "class", "ocean"],
  "paint": { "fill-color": "rgb(158,189,255)" }
}
```

Then run Step #3. Water bodies that come from the OSM extract (`source-layer: "water"`) still draw on top of this layer, which is what you want.

> [!NOTE]
> `maxzoom` is 13, so at z14+ the client stretches z13 coastline vectors. They stay smooth (no pixel stairs like the old raster overlay). If z14 coastlines look too coarse for you, rebuild with `maxzoom`/`basezoom` set to `14`.

# References:
1. [OpenStreetWiki](https://openstreetwiki.org)
2. [Tilemaker](https://github.com/systemed/tilemaker) ([Licence](https://github.com/systemed/tilemaker/blob/master/LICENCE.txt))
3. [tileserver-gl](https://github.com/maptiler/tileserver-gl) ([Licence](https://github.com/maptiler/tileserver-gl/blob/master/LICENSE.md))
4. [OSM-Liberty](https://github.com/maputnik/osm-liberty) ([Licence](https://github.com/maputnik/osm-liberty/blob/gh-pages/LICENSE.md))

All rights belongs to it authors.
