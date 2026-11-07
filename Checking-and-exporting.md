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
> A map is *georeferenced* when its orthomosaic is a GeoTIFF with coordinates (as exported by Metashape or Agisoft with a coordinate system). TagLab then knows where each pixel is on Earth, and the shapefile and GeoTIFF exports are possible. Plain `.png` or `.jpg` maps are not georeferenced. The Maps Editor shows which maps are.

> **Before you export**
>
> Check the pixel size of each map (Maps Editor), compute surface areas and DEM metrics first if you need them in the table, and make sure every class you need is visible (the eye in the Labels panel): hidden classes are left out of the data table.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/export_table_options.png" width="352" alt="Export Annotations As Data Table asks what to export."><br><em>Export Annotations As Data Table asks what to export.</em></p>

**Importing** (**File ▸ Import**):

- **Import Label Image:** turns a label image of the map's size (one colour per class, for example from another program) into regions. Colours are matched to the project's labels.
- **Import Shapefile** (georeferenced map): as a *Labeling layer* its polygons become regions (choose the field that holds the class and the fields to keep); as a *Reference layer* or *Other* it is only drawn (Layers panel).
- **Add Another Project:** adds the maps of another project, with their annotations, to this one.
