## 6.1 The Data table

The **Data table** panel lists the regions (Type R) and points (Type P) of the map shown, with their id, class and area (cm²).

- Click a row to select the region and show it on the map; <kbd>Ctrl</kbd> or SHIFT + click selects several rows.
- Click a column header to sort, for example by **Area** to find tiny regions made by mistake, or by **Class**.
- Type an id in **Search Id** to find a region.
- The **Regions** and **Points** boxes choose what is listed.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/data_table.png" width="440" alt="The Data table."><br><em>The Data table.</em></p>

## 6.2 Selecting by properties

**Select ▸ Select by Properties** selects the regions whose area, perimeter, class or position (of the centroid or of the whole region) are within the ranges you tick. **Add** adds them to the selection, **Remove** takes them out; **All**, **None** and **Invert** work on the whole map. The bottom line gives the number of regions and of selected ones. Use it to check, for example, all regions smaller than 1 cm².

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/select_by_properties.png" width="484" alt="Select by Properties: area and perimeter ranges, class, position."><br><em>Select by Properties: area and perimeter ranges, class, position.</em></p>

## 6.3 Shape measurements

**Regions ▸ Compute Geometric Info** (with regions selected) measures each selected region: area and perimeter, the area of its convex hull and bounding box, the sides and orientation of the smallest rectangle around it, and the axes and orientation of a fitted ellipse (mm and mm²). It can colour the regions by a measure, draw the rectangles or ellipses, **Export to CSV**, or **Add Geometric Measurements as Region Attributes** (then they are exported with the data table).

## 6.4 Exports

All exports are in **File ▸ Export**, except the ones named otherwise below. They export the **map shown** (the active map in split screen).

| Export | What you get | Needs |
|---|---|---|
| **File ▸ Export ▸ Export Annotations As Data Table** | A CSV, one row per region and/or point (the window asks: Regions, Points or Both). Columns in [Appendix D](Appendices#appendix-d-columns-of-the-data-table-export) | Only visible classes; only inside the working area, if one is set |
| **File ▸ Export ▸ Export Regions As Shapefile** | The outlines as GIS polygons, with the same columns as the CSV (attribute names are cut to 10 characters) | A georeferenced map |
| **File ▸ Export ▸ Export Regions As GeoPackage (ArcGIS)...** | One file for ArcGIS Pro or QGIS: the regions of every map you tick, their points, the comparison and colonies tables, and views of the orthos and DEMs ([section 6.5](#65-working-with-arcgis-pro)) | Georeferenced maps |
| **File ▸ Export ▸ Export Regions As Labeled Image (PNG)** | An image of the map's size, each region painted in its class colour | — |
| **File ▸ Export ▸ Export Regions As A GeoTiff** | The same label image as a georeferenced GeoTIFF (working area only, if set) | A georeferenced map |
| **File ▸ Export ▸ Export Orthoimage As A GeoTiff** | The map image as a georeferenced GeoTIFF (working area only, if set) | A georeferenced map |
| **DEM ▸ Export Clipped Raster** | The DEM cut to the regions (or to those of the working area) | A DEM |
| **File ▸ Export ▸ Export Histogram From Regions** | A histogram of the colony sizes of the classes you tick (Preview, Save As) | — |
| **File ▸ Export ▸ Export Regions As DXF** / **File ▸ Export ▸ Export Regions As SVG** | Outlines for CAD or drawing programs | Their georeferenced option does not work in this version |
| **DEM ▸ Export Plot Metrics (CSV)** | One row per map with the plot DEM metrics | DEM metrics computed ([chapter 7](DEM-surface-area-and-3D-metrics)) |
| **Compare ▸ Export Matches**, **Compare ▸ Export Genet Data as CSV** | Year-to-year tables | [Chapter 8](Year-to-year-comparison) |
| **Train ▸ Export New Training Dataset** | Tiles for training a network | [Chapter 9](AI-training-and-classification) |
| **Points ▸ Export Tiled Data for CoralNet** | Tiles and point labels for CoralNet | [Chapter 10](CoralNet) |

> **Georeferenced map**
>
> A map is *georeferenced* when TagLab knows where each of its pixels is on Earth: its orthomosaic is a GeoTIFF with coordinates (as exported by Metashape with a coordinate system), or you georeferenced it in TagLab with **Project ▸ Georeference Map...** ([section 6.5](#65-working-with-arcgis-pro)). Then the shapefile, GeoPackage and GeoTIFF exports are possible. The Maps Editor shows which maps are ("Yes (set in TagLab)" for the second kind).

> **Before you export**
>
> Check the pixel size of each map (Maps Editor), compute surface areas and DEM metrics first if you need them in the table, and make sure every class you need is visible (the eye in the Labels panel): hidden classes are left out of the data table.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/export_table_options.png" width="352" alt="Export Annotations As Data Table asks what to export."><br><em>Export Annotations As Data Table asks what to export.</em></p>

**Importing** (**File ▸ Import**):

- **Import Label Image:** turns a label image of the map's size (one colour per class, for example from another program) into regions. Colours are matched to the project's labels.
- **Import Shapefile** (georeferenced map): as a *Labeling layer* its polygons become regions (choose the field that holds the class and the fields to keep); as a *Reference layer* or *Other* it is only drawn (Layers panel).
- **Add Another Project:** adds the maps of another project, with their annotations, to this one.

## 6.5 Working with ArcGIS Pro

TagLab and ArcGIS Pro work together through files. TagLab stores where each map is on Earth (its *georeference*) and writes a **GeoPackage**, a single file that ArcGIS Pro (and QGIS) opens directly. A **toolbox** does both from inside ArcGIS Pro.

### Georeferencing a map

A map whose orthomosaic is a GeoTIFF with a coordinate system (Metashape's export) is georeferenced already. For any other map, use **Project ▸ Georeference Map...** and choose the map at the top. The window has two tabs.

**From an ArcGIS file:**

1. In ArcGIS Pro, add the map's orthomosaic to a map, select it and use **Imagery > Georeference**: add control points on features whose position you know (GPS points, plot markers, a basemap).
2. Save the result with **Save as New** (recommended: it writes a new, georeferenced raster). **Save** also works: it writes the georeference next to the orthomosaic.
3. In TagLab, **Browse...** to the new raster (after Save: **The map's own file**) and click **Read the georeference**. TagLab finds its map in the raster by matching the two images and shows how many points it matched and the error in mm. Fewer than 6 points or more than 2 mm gives a warning.

**From coordinates** (points whose coordinates you know: surveyed plot corners, tags, ground control points):

1. Choose the **input coordinate system**: latitude / longitude (WGS 84, as a GPS gives them), WGS 84 / UTM zone 20N or 19N, NAD83(2011) Puerto Rico and Virgin Islands, or any EPSG code. Latitude / longitude is converted to a metric system: by default the UTM zone of the points (for example 20N at Culebra, 17N in the Florida Keys).
2. Click the point on the map (a plain click; a drag pans the map, dragging a point moves it), then type its two coordinates in the table. Decimal degrees (`18.3195`) and degrees-minutes-seconds (`18°19'12.3"N`) both work; S and W make a value negative.
3. Choose the **fit**. The default, **Keep TagLab's pixel size**, only turns and moves the map: two points are enough, or one point and the **map rotation** (the direction of the map's top edge, in degrees clockwise from north). **Fit the scale too** (2 points or more) and **Affine** (3 points or more) also change the size of the map: use them only when you trust the coordinates more than the map's pixel size.
4. Check the error of each point (cm) and the RMSE. A point with a large error is usually a typing mistake or a click on the wrong spot.

The result panel shows the coordinate system, the pixel size given by the georeference next to TagLab's, the rotation, and warnings (pixel sizes more than 2% apart, latitude / longitude output, a stretched or mirrored map). **Apply** stores the georeference in the project (the image files are not changed); **save the project** to keep it. **Remove TagLab's georeference** takes it away again.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/gis_georef_coords.photo.jpg" width="836" alt="Project &gt; Georeference Map, From coordinates: points clicked on the map and their typed coordinates, with the error of each point."><br><em>Project &gt; Georeference Map, From coordinates: points clicked on the map and their typed coordinates, with the error of each point.</em></p>

> **Areas don't change**
>
> TagLab's areas, perimeters and DEM metrics keep using the pixel size of the Maps Editor. The georeference only places the map in ArcGIS.

### Aligned maps share the georeference

When a map is aligned with the Alignment Tool ([section 8.2](Year-to-year-comparison#82-aligning-a-new-survey-the-alignment-tool)), TagLab records that the two maps are on the same pixel grid. Georeferencing one of them then georeferences all of them: they are listed, ticked, under **Apply to**. For maps aligned before this version of TagLab, click **Check the other maps**: TagLab compares the images and ticks the maps that line up within 1 mm.

### The GeoPackage

**File ▸ Export ▸ Export Regions As GeoPackage (ArcGIS)...** asks which maps to export (only georeferenced maps can be ticked), what to include and where to save the file (by default next to the project, `<project>.gpkg`).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/gis_gpkg_export.png" width="396" alt="The GeoPackage export window."><br><em>The GeoPackage export window.</em></p>

In ArcGIS Pro, **Add Data** and choose the `.gpkg`. It holds:

- `regions_<map>`: the outlines of each map, with `region_id`, `map`, `date`, `class`, `colony`, `genet`, `area_cm2`, `surf_area_cm2`, `perimeter_cm`, `centroid_x` / `centroid_y` (map pixels), `note`, `to_check` and every region attribute (DEM metrics, carry-over status, your own)
- `points_<map>`: the point annotations
- `matches_<map1>_<map2>` and `colonies`: the tables of [chapter 8](Year-to-year-comparison) (`id1` / `id2` are the `region_id` of each map)

The **views** `<project>_<map>_ortho.vrt` and `_dem.vrt` show the orthomosaic and DEM in place. They are small files that point to TagLab's images: keep them next to the GeoPackage, and don't move the images.

> **Exporting again**
>
> ArcGIS Pro keeps the GeoPackage open while its layers are in a map, and TagLab can't replace an open file. Remove the layers from the map (or choose another file name) before exporting again.

### The ArcGIS Pro toolbox

The toolbox is `arcgis\TagLab.pyt` in the TagLab folder. In ArcGIS Pro, open the **Catalog** pane, right-click **Toolboxes > Add Toolbox** and choose it. It needs TagLab installed on the same computer. `arcgis\README.txt` describes every parameter.

- **Import TagLab Project** makes the GeoPackage, optionally copies it into a file geodatabase (where the fields also show readable names), and adds everything to the current map: a group per map, with the regions in TagLab's class colours on top of the orthomosaic.
- **Georeference TagLab Maps** does the *From an ArcGIS file* step without opening TagLab: choose the project, the map and the raster you georeferenced in ArcGIS Pro. **Close the project in TagLab first** and tick *The project is closed in TagLab*. The tool saves the project and keeps the previous version next to it (`<project>.before_georef_<date>_<time>.json`).
