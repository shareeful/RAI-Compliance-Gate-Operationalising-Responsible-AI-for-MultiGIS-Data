# Data for the SuDS sub-study notebook

The SuDS sub-study covers Chelmer Village and Beaulieu Park in North Chelmsford. Its inputs are 1 m rasters in EPSG:27700. They are not stored in this repository because together they take about 390 MB.

The notebook needs these thirteen files in one folder:

| File | Content |
|---|---|
| `DEM_clipped.tif` | LiDAR digital terrain model, 1 m |
| `slope.tif` | Slope from the DTM |
| `flow_acc.tif` | Flow accumulation from the DTM |
| `profile_curv.tif` | Profile curvature |
| `plan_curv.tif` | Plan curvature |
| `depression_depth.tif` | Depression depth |
| `local_std.tif` | Local standard deviation of elevation |
| `road_distance_to_nearest.tif` | Distance to the nearest road |
| `ndvi_aligned_to_dem.tif` | Sentinel-2 NDVI aligned to the DTM |
| `ndwi_aligned_to_dem.tif` | Sentinel-2 NDWI aligned to the DTM |
| `ndbi_aligned_to_dem.tif` | Sentinel-2 NDBI aligned to the DTM |
| `landuse_aligned_to_dem.tif` | ESA WorldCover land cover aligned to the DTM |
| `flood_labels_surface.tif` | Environment Agency surface water flood risk labels (classes 2, 3 and 4 are inside the extent) |

To request the files, contact the AI4MultiGIS team at Anglia Ruskin University.
