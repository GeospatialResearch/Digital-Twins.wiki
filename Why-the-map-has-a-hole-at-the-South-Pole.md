Layers in the Antarctic Digital Twin now reach the South Pole in the 3D view. If you still see an empty circle there, one of the causes below explains it. It is not a bug in the app.

## What causes it

- **The basemap.** The basemaps use [Web Mercator](https://en.wikipedia.org/wiki/Web_Mercator_projection), which stops at about 85°S. The circle is there even with every layer turned off. Layers draw over it right up to the pole.
- **The 2D view.** Terria's 2D map is always Web Mercator, so layers stop at 85°S there. Use the 3D view to see the pole.
- **The layer's projection.** Layers are now requested in [EPSG:4326](https://epsg.io/4326), which covers the pole ([Digital-Twins#465](https://github.com/GeospatialResearch/Digital-Twins/pull/465), [eddie_antarctica#99](https://github.com/GeospatialResearch/eddie_antarctica/pull/99), [eddie_antarctica#124](https://github.com/GeospatialResearch/eddie_antarctica/pull/124)). Rasters are served in their own CRS unless `DISPLAY_CRS` is set, and the core refuses Web Mercator for any raster that reaches the pole ([Digital-Twins#479](https://github.com/GeospatialResearch/Digital-Twins/pull/479)). A layer only stops at 85°S if its catalog entry asks for `EPSG:3857`.
- **The data.** Some datasets have no values near the pole, for example satellite products with a gap over the pole, regional models, and ocean-only products such as sea ice.

## Finding the cause

1. Switch to the 3D view and turn off every layer. If the circle is still there, it is the basemap.
2. Turn on one layer and hover over the edge of its circle. The latitude is shown in the bar at the bottom right of the map. The `Graticule_15` layer under "Static Files" draws lines every 15° to help ([Digital-Twins#455](https://github.com/GeospatialResearch/Digital-Twins/pull/455)).
3. If the layer stops at about 85°S, it is requested in Web Mercator. Check its `crs` (step 4 below).
4. If it stops at any other latitude, the data does not reach the pole.

## Checking whether a dataset reaches the pole

A layer covers the pole only if all four checks pass. The GDAL commands below come with the project's conda environment.

1. **The file reaches the pole.** Run [`gdalinfo`](https://gdal.org/en/stable/programs/gdalinfo.html) and check that **Lower Left** shows a latitude between 86°S and 90°S. For a file in metres, such as EPSG:3031, read the degrees `gdalinfo` prints in brackets.

   ```bash
   gdalinfo file.tif
   ```

   Expected for a global EPSG:4326 file: `Lower Left  (-180.0000000, -90.0000000)`

2. **The file has a polar-safe CRS.** Run [`gdalsrsinfo`](https://gdal.org/en/stable/programs/gdalsrsinfo.html). It should print `EPSG:4326` or `EPSG:3031`. `EPSG:3857` cannot reach the pole. The core processes data in the CRS set by `EDDIE_WORKING_CRS`; the Antarctic Digital Twin sets it to `4326` so GeoServer does not have to reproject ([Digital-Twins#462](https://github.com/GeospatialResearch/Digital-Twins/pull/462), [eddie_antarctica#132](https://github.com/GeospatialResearch/eddie_antarctica/pull/132)).

   ```bash
   gdalsrsinfo -o epsg file.tif
   ```

3. **GeoServer serves the same extent.** In GeoServer (default `http://localhost:8088/geoserver`), open **Layers** and click the layer. On the **Data** tab, check that the **Lat/Lon Bounding Box** Min Y matches the file's lowest latitude. See [GeoServer: Layers](https://docs-archive.geoserver.org/stable/en/user/data/webadmin/layers.html) for where this is.

4. **The catalog requests EPSG:4326.** Open `http://localhost:5000/terria-catalog.json` and check that the layer's entry has `"crs": "EPSG:4326"`. Layers GeoServer publishes get this automatically. Hand-written entries in `catalog.json` need it added. If the field says `EPSG:3857`, or is missing from a hand-written entry, the layer stops at 85°S.
