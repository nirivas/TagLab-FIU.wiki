A **DEM** (digital elevation model) gives the height of every pixel of the map. It comes from the same photogrammetry survey as the orthomosaic and is added to the map as its *Depth Image* ([section 3.1](Setting-up-a-project#31-create-the-project-and-add-a-map)). With a DEM TagLab measures the 3D shape of each colony and of the whole plot.

> **Sample data**
>
> The screenshots of this chapter use the official sample *Plot18* (a reef plot from Moorea, with its DEM at 0.667 mm per pixel).

## 7.1 Seeing the DEM

**DEM ▸ Switch RGB/DEM** (<kbd>C</kbd>) shows the DEM in grey (dark = low, light = high) instead of the image, and back. Outlining is usually done on the image, but the DEM helps to see the edges of colonies on a busy background.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/dem_rgb.jpg" width="430" alt="Plot18: the orthomosaic."><br><em>Plot18: the orthomosaic.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/dem_dem.jpg" width="430" alt="The same view with the DEM (C)."><br><em>The same view with the DEM (<kbd>C</kbd>).</em></td></tr></table>

## 7.2 Surface area

**DEM ▸ Calculate Surface Area** computes the 3D surface area of **every region** of the map: each pixel counts as its planar area divided by the cosine of the local slope. It appears as *Surf. area* in the Info panel, the data table, the CSV exports and (when chosen) the comparison table. It is cleared when the outline of a region changes: compute it again after editing.

## 7.3 Colony DEM metrics

**DEM ▸ Calculate DEM Metrics** computes the metrics below for the **selected regions** or, with nothing selected, for **all the regions** of the map and for the whole plot ([section 7.4](#74-plot-metrics-plot-rugosity)). They are stored as region attributes (the *Attributes* tab of the Info panel) and exported as columns of the data table and of the shapefile.

| Attribute | Unit | Meaning |
|---|---|---|
| `slope_deg` | degrees | Mean slope of the colony surface (Horn's method, as GIS programs compute it; slopes over 87°, the vertical walls, are left out) |
| `elev_mean`, `elev_min`, `elev_max` | m | Mean, lowest and highest elevation of the colony, in the units of the DEM |
| `relief_cm` | cm | Highest minus lowest point of the colony |
| `height_cm` | cm | Height of the colony's highest point above the substrate around it. The substrate is a plane fitted to a 2-pixel ring just outside the outline |
| `volume_cm3` | cm³ | Volume between the colony surface and that substrate plane (parts below the plane count as zero) |
| `rugosity` | — | Surface area / planar area of the colony (1 = flat) |

- A region with less than half of its pixels covered by the DEM gets no values.
- Slopes use the DEM's own pixel size; areas and volumes use the map's pixel size. If the two differ by more than 5%, a warning says so (check the pixel size in the Maps Editor).
- The values are cleared when the outline changes (editing, moving, aligning with height correction): compute them again before exporting.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/dem_info_attributes.png" width="396" alt="DEM metrics of a colony in the Attributes tab."><br><em>DEM metrics of a colony in the Attributes tab.</em></p>

## 7.4 Plot metrics (plot rugosity)

With **no region selected**, Calculate DEM Metrics also measures the whole plot: the working area, or the whole map when there is none (only the part covered by the DEM counts). The results are shown in a message and saved with the map.

| Value | Meaning |
|---|---|
| `rugosity`, `slope_deg` | 3D surface area / planar area, and mean slope, at the DEM's own resolution |
| `rugosity_1cm`, `slope_1cm` | The same on the DEM averaged to 1 cm cells. **Use these to compare years or surveys**: a finer DEM always gives a higher rugosity |
| `relief_cm` | Height range of the plot after removing its overall tilt (1st to 99th percentile, so single spikes don't count) |
| `planar_m2`, `dem_coverage`, `dem_mm` | Area used, the fraction of it covered by the DEM, the DEM pixel size |

Unlike the colony metrics, the plot values keep the very steep slopes (walls of colonies and boulders), as the usual surface-area ratio does.

**DEM ▸ Export Plot Metrics (CSV)** writes one row per map (columns `map, date, area, top, left, width, height, planar_m2, dem_coverage, dem_mm, rugosity, slope_deg, cell_mm, rugosity_1cm, slope_1cm, relief_cm`). Its message lists maps without values, or computed on a different area than the current working area.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/dem_metrics_message.png" width="660" alt="The message after Calculate DEM Metrics with nothing selected on Plot18."><br><em>The message after Calculate DEM Metrics with nothing selected on Plot18.</em></p>

## 7.5 SOP: DEM metrics of a plot

1. Check that the map has a DEM (Maps Editor) and that its pixel size is right.
2. Set the working area to the plot ([section 3.6](Setting-up-a-project#36-the-working-area)), so that the plot values use the same area every year.
3. Finish and check the outlines first: editing a region clears its values.
4. **Select ▸ Select None** (<kbd>Ctrl</kbd>+<kbd>D</kbd>), then **DEM ▸ Calculate DEM Metrics**. Read the message (coverage, warnings).
5. **DEM ▸ Calculate Surface Area** if you need surface areas.
6. Save the project, then export the data table and **DEM ▸ Export Plot Metrics (CSV)**.
