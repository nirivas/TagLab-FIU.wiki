A summary for people who already annotate. Every menu command and the default keys are in [Appendices](Appendices), the terms in the [Glossary](Glossary).

## 1. The window and the basic rules

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/window_parts.jpg" alt="The TagLab window."><br><em>The TagLab window.</em></p>

1. Menu bar
2. Toolbar (tools)
3. Map list (the survey shown)
4. Header bar: Fill, Boundaries, Ids, Grid, transparency, zoom, mouse position
5. Map viewer; the instructions of the current tool at its bottom left
6. Labels: classes, #regions, #points, area
7. Layers
8. Data table (comparison table in split screen)
9. Info and Attributes of the selected region
10. Map Preview: click or drag to move

**The rules of every tool**

- The mouse acts on the map **only with SHIFT held**: SHIFT + click (positive point, place, select), SHIFT + right click (negative point), SHIFT + drag (draw). A plain drag pans; <kbd>Ctrl</kbd> + drag pans in any tool.
- <kbd>Space</kbd> confirms, <kbd>Esc</kbd> cancels, <kbd>Ctrl</kbd>+<kbd>Z</kbd> removes the last point (or undoes the last operation), <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> redoes.
- **Double-click** selects the region to work on (Edit Border, Cut).
- New regions are class **Empty**: give them a class.
- Points have **no undo**. Creating or deleting matches by hand has no undo.
- Save often (<kbd>Ctrl</kbd>+<kbd>S</kbd>) and turn on autosave (**File ▸ Settings..**).

The view keys are in [section 4](#4-selection-region-operations-and-view-keys).

## 2. The toolbar

| Icon | Button | Key | What it does |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_move.png" height="22" alt=""> | Pan/Zoom | <kbd>1</kbd> | Pan and zoom the map; click a region to select it (SHIFT: add to the selection), SHIFT + drag: select with a rectangle. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_point.png" height="22" alt=""> | Place annotation point |  | Place an annotation point (SHIFT + click). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_dexter.png" height="22" alt=""> | 4-clicks segmentation | <kbd>2</kbd> | Outline a colony from 4 clicks on its top, bottom, left and right edge (DEXTR). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ritm.png" height="22" alt=""> | Positive/negative clicks segmentation | <kbd>3</kbd> | Outline a colony with positive (inside) and negative (outside) clicks (RITM). Also corrects a selected region. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_pencil.png" height="22" alt=""> | Freehand segmentation | <kbd>4</kbd> | Draw the outline by hand, then SPACE. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_watershed.png" height="22" alt=""> | Watershed segmentation *(hidden here)* |  | Scribbles inside and outside a colony (shown only in the Digital Heritage research field). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_sam.png" height="22" alt=""> | SAM - all instances in an area |  | SAM: outline every object in a square work area (slow without an NVIDIA GPU). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_saminteractive2.png" height="22" alt=""> | SAM - positive/negative clicks in an area |  | SAM with positive / negative clicks in a work area. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_brick.png" height="22" alt=""> | Rows analysis *(hidden here)* |  | Rows analysis (Digital Heritage only). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_bucket.png" height="22" alt=""> | Assign class to region | <kbd>5</kbd> | Give the class chosen in the Labels panel to a region (SHIFT + click). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_edit.png" height="22" alt=""> | Edit region border | <kbd>6</kbd> | Redraw part of the border of the selected region. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_scissors.png" height="22" alt=""> | Cut region | <kbd>7</kbd> | Cut the selected region in two along a line. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_moveregion.png" height="22" alt=""> | Move region (SHIFT + drag or the arrow keys; SPACE re-fits the outline) |  | Move, turn and correct regions (drag, arrows, , and ., points). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ruler.png" height="22" alt=""> | Measure tool | <kbd>9</kbd> | Measure a distance; set the pixel size from a known length. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_auto.png" height="22" alt=""> | Fully auto semantic segmentation | <kbd>0</kbd> | Classify the map with a trained network (Select Classifier window). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_grid.png" height="22" alt=""> | Create grid |  | Create a grid of cells on the map (to annotate cell by cell). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_grid-edit.png" height="22" alt=""> | Active/disactive grid operations |  | Turn grid operations on or off (cell states and notes). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_split.png" height="22" alt=""> | Split screen | <kbd>Alt</kbd>+<kbd>S</kbd> | Show two maps side by side (year-to-year). |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_automatch.png" height="22" alt=""> | Compute automatic matches |  | Match the colonies of the two maps automatically. |
| <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_manualmatch.png" height="22" alt=""> | Edit matches |  | Edit the matches by hand. |

## 3. Tool cards

#### Positive/negative clicks (RITM) <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ritm.png" height="22" alt=""> <kbd>3</kbd>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_ritm_negative.jpg" width="360" alt=""></p>

- Zoom on the colony first (the view is the work area).
- SHIFT + click inside, SHIFT + right click outside where it leaks.
- <kbd>Space</kbd> confirms. On a selected region: corrects it (keeps id, class, matches).

#### 4 clicks <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_dexter.png" height="22" alt=""> <kbd>2</kbd>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_fourclicks_points.jpg" width="360" alt=""></p>

- SHIFT + click the top, bottom, left and right extreme points.
- The 4th click creates the region (no Space).

#### Freehand <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_pencil.png" height="22" alt=""> <kbd>4</kbd>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_freehand.jpg" width="360" alt=""></p>

- SHIFT + drag a closed outline (several strokes allowed).
- <kbd>Space</kbd> creates the region.

#### Assign class <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_bucket.png" height="22" alt=""> <kbd>5</kbd>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_assign.jpg" width="360" alt=""></p>

- Click the class in the Labels panel, SHIFT + click the regions.
- Many at once: select them, double-click the class (or <kbd>A</kbd>).

#### Edit Border <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_edit.png" height="22" alt=""> <kbd>6</kbd>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_editborder.jpg" width="360" alt=""></p>

- Double-click the region.
- SHIFT + drag a line that crosses the border out and back in.
- <kbd>Space</kbd> applies.

#### Cut <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_scissors.png" height="22" alt=""> <kbd>7</kbd>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_cut.jpg" width="360" alt=""></p>

- Double-click the region.
- SHIFT + drag a line right across it, <kbd>Space</kbd>: two regions.

#### Move Region <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_moveregion.png" height="22" alt="">

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_moveregion_moved.jpg" width="360" alt=""></p>

- SHIFT + drag moves; arrows 1 px (SHIFT 10 px).
- <kbd>,</kbd> <kbd>.</kbd> turn 5°; SHIFT + <kbd>,</kbd> <kbd>.</kbd> turn 90°.
- Then SHIFT + click / SHIFT + right click points; <kbd>Space</kbd> confirms. <kbd>Space</kbd> without points re-fits the outline.

#### Ruler <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ruler.png" height="22" alt=""> <kbd>9</kbd>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_ruler.jpg" width="360" alt=""></p>

- SHIFT + click both ends: length in mm and px.
- Type the true length to set a new pixel size.

#### SAM <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_sam.png" height="22" alt=""> <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_saminteractive2.png" height="22" alt="">

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_sam.jpg" width="360" alt=""></p>

- SHIFT + wheel sizes the square, SHIFT + click places it; SHIFT + wheel sets the seed spacing; <kbd>Space</kbd> runs.
- GPU computer only. Check every outline.

#### Place point <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_point.png" height="22" alt="">

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_point.jpg" width="360" alt=""></p>

- SHIFT + click places a point (Empty).
- Select points like regions; <kbd>A</kbd> gives the class; <kbd>Del</kbd> deletes.

## 4. Selection, region operations and view keys

| Select | How |
|---|---|
| One / add or remove one | Click / SHIFT + click (Pan tool) |
| A rectangle | SHIFT + drag (Pan tool) |
| All / none / invert | <kbd>Ctrl</kbd>+<kbd>A</kbd> / <kbd>Ctrl</kbd>+<kbd>D</kbd> / <kbd>Ctrl</kbd>+<kbd>I</kbd> |
| By class, working area, properties | **Select** menu |

| Operation | Key | Needs | Result |
|---|---|---|---|
| Assign Class | <kbd>A</kbd> | any | Active class of the Labels panel |
| Delete | <kbd>Del</kbd> | any | Regions removed |
| Merge Overlapping Regions | <kbd>M</kbd> | 2+ | One region (union) |
| Divide Regions | <kbd>D</kbd> | 2 overlapping | No more overlap |
| Subtract Regions | <kbd>S</kbd> | 2 | First minus second |
| Snap Borders | <kbd>B</kbd> | 2 touching | Common border, no gap |
| Fill Region | <kbd>F</kbd> | any | Holes filled |
| Refine Border | <kbd>R</kbd> | 1 | Border onto the image edges |
| Dilate / Erode | <kbd>+</kbd> / <kbd>-</kbd> | any | ±1 pixel |
| Create a Background Region using the WA | <kbd>N</kbd> | working area | Empty regions where there is none |

**Regions ▸ Refine All Borders** refines every region; **Regions ▸ Compute Geometric Info** measures the selected ones.

| View | Key |
|---|---|
| Fill / boundaries / ids / grid on or off | <kbd>Q</kbd> / <kbd>W</kbd> / <kbd>E</kbd> / <kbd>G</kbd> |
| Image ↔ DEM | <kbd>C</kbd> |
| Grid cell state under the mouse | <kbd>U</kbd> |
| Split screen | <kbd>Alt</kbd>+<kbd>S</kbd> |
| Help (keys in use) | <kbd>Ctrl</kbd>+<kbd>H</kbd> |
| Zoom / pan | Mouse wheel / drag (Pan tool) or <kbd>Ctrl</kbd> + drag |

## 5. Checklists

#### New plot (project lead)

- ☐ **File ▸ New Project**, then **Project ▸ Labels Dictionary Editor...** > Load the dictionary (FDEP / sponge nursery)
- ☐ **Project ▸ Add New Map...**: name `Plot_Year`, orthomosaic, DEM, date, pixel size
- ☐ Check the pixel size with the Ruler; check it in **Project ▸ Maps Editor...**
- ☐ **Project ▸ Region Attributes...** if the plot needs extra fields
- ☐ **Project ▸ Set Working Area**
- ☐ **File ▸ Save As** next to the images

#### Annotating a map

- ☐ Choose the map; check pixel size and working area
- ☐ Work in bands; grid on for large maps
- ☐ Outline (RITM first), give the class at once
- ☐ <kbd>Ctrl</kbd>+<kbd>S</kbd> every 10–15 min
- ☐ Fill off (<kbd>Q</kbd>); look for Empty regions and tiny regions (Data table sorted by Area)
- ☐ Save; note in the lab log what was done

#### DEM metrics

- ☐ Outlines finished (editing clears the values)
- ☐ Working area = the plot
- ☐ **Select ▸ Select None**, **DEM ▸ Calculate DEM Metrics**; read the message
- ☐ **DEM ▸ Calculate Surface Area** if needed
- ☐ Save; **File ▸ Export ▸ Export Annotations As Data Table**; **DEM ▸ Export Plot Metrics (CSV)**
- ☐ Compare years with `rugosity_1cm`, not `rugosity`

#### A new year

- ☐ **File ▸ Save As** a dated copy
- ☐ **Project ▸ Add New Map...**
- ☐ **Project ▸ Alignment Tool**: Auto Markers, untick bad markers, Preview, Check alignment, Confirm; save
- ☐ Split screen: old left, new right
- ☐ **Compare ▸ Carry Regions Over...**; review every check / possibly gone
- ☐ Check the ok ones; outline the recruits
- ☐ Comparison table: To check, Dead, Born
- ☐ **Compare ▸ Export Matches**; save

#### Training dataset → network → classification

- ☐ Annotated area complete; working area on it
- ☐ **Train ▸ Export New Training Dataset**: folder, split, target pixel size, *Merge classes...*
- ☐ Save the project (merges, new labels)
- ☐ On the GPU computer: **Train ▸ Train Your Network**; read the per-class IoU; Confirm or Cancel
- ☐ Classifier window (<kbd>0</kbd>): Preview a small area, threshold, Apply
- ☐ Check and correct every region

#### CoralNet training points

- ☐ Save the project (points have no undo)
- ☐ **Points ▸ Sample Points On This Map** (optional)
- ☐ **Points ▸ Label Points from Regions...**: min points per class, edge distance; Yes
- ☐ **Points ▸ Export Tiled Data for CoralNet**: tile size, codes
- ☐ Upload to a **test** source first (website or Toolbox)

#### Maps in ArcGIS Pro

- ☐ Map not a GeoTIFF with coordinates: georeference it in Pro (Imagery > Georeference, **Save as New**)
- ☐ **Project ▸ Georeference Map...**: the new raster, Read; or From coordinates (UTM, keep TagLab's pixel size)
- ☐ Apply to the aligned maps too; save
- ☐ Export in Pro with the toolbox `arcgis\TagLab.pyt` (Import TagLab Project), or in TagLab with **File ▸ Export ▸ Export Regions As GeoPackage (ArcGIS)...**
- ☐ Remove the layers in Pro before exporting again

## 6. Year-to-year at a glance

| Fate | Meaning |
|---|---|
| grow | area2 > 1.05 × area1 |
| shrink | area2 < area1 / 1.05 |
| same | in between |
| dead | no match in the newer map, or set by hand (double-click Action) |
| born | no match in the older map |
| split / fuse | 1 → several / several → 1 (the group's fate) |
| dark-red row | to check |

Auto-match: same class, not Empty, overlap ≥ 60% of the smaller colony.

| Carry-over | Meaning |
|---|---|
| `ok` | Found in place, outline fitted |
| `check` | Doubtful (the *Why* column says why) |
| `possibly gone` | Probably dead or missing |
| `kept` | Checked and kept in the review |

| Review | Key |
|---|---|
| Next / previous | <kbd>N</kbd> / <kbd>P</kbd> |
| Keep | <kbd>K</kbd> |
| Remove (→ dead) | <kbd>Del</kbd> |
| Move / correct, Re-fit outline | buttons |

**Alignment Tool:** SHIFT + click the same spot on both maps adds a marker (SHIFT + click on a marker: soft ↔ hard); right drag moves it; <kbd>Del</kbd> deletes it. Untick markers with large errors. Check alignment: green ≤ 1 mm, yellow ≤ 3 mm, red > 3 mm, grey not measurable. Confirm replaces the map (files `_coreg`), keeps its name and id.

**Edit matches** (<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_manualmatch.png" height="22" alt="">): SHIFT + click the colony on each map, <kbd>Space</kbd> creates the match; select a row of the comparison table and <kbd>Del</kbd> deletes it.

## 7. Exports and DEM metrics

| Export | Menu | Needs |
|---|---|---|
| Data table (CSV) | **File ▸ Export ▸ Export Annotations As Data Table** | Visible classes only; working area if set |
| Shapefile | **File ▸ Export ▸ Export Regions As Shapefile** | Georeferenced map |
| GeoPackage for ArcGIS Pro / QGIS (all maps, points, tables, ortho and DEM views) | **File ▸ Export ▸ Export Regions As GeoPackage (ArcGIS)...** | Georeferenced maps |
| Label image | **File ▸ Export ▸ Export Regions As Labeled Image (PNG)** | — |
| Label / ortho GeoTIFF | **File ▸ Export ▸ Export Regions As A GeoTiff**, **File ▸ Export ▸ Export Orthoimage As A GeoTiff** | Georeferenced map |
| Size histogram | **File ▸ Export ▸ Export Histogram From Regions** | — |
| Plot DEM metrics | **DEM ▸ Export Plot Metrics (CSV)** | DEM metrics computed |
| Clipped DEM | **DEM ▸ Export Clipped Raster** | DEM |
| Matches (tidy CSV) | **Compare ▸ Export Matches** | Comparison table |
| Genets (long CSV) | **Compare ▸ Export Genet Data as CSV** | Comparison table |
| Training dataset | **Train ▸ Export New Training Dataset** | — |
| CoralNet training data | **Points ▸ Export Tiled Data for CoralNet** | Labelled points |

| Colony DEM metric | Unit | Meaning |
|---|---|---|
| `slope_deg` | ° | Mean slope (walls > 87° left out) |
| `elev_mean/min/max` | m | Elevation |
| `relief_cm` | cm | Highest − lowest point |
| `height_cm` | cm | Top above the plane of the substrate around it |
| `volume_cm3` | cm³ | Volume above that plane |
| `rugosity` | — | Surface / planar area |

Units: area cm² = pixels × *s*² / 100, perimeter cm = pixels × *s* / 10, with *s* the pixel size in mm.
