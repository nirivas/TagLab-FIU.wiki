## Maps and projects

**Project**<br>A TagLab `.json` file. It holds the list of maps (with the paths of their image files), the labels, every region and point, the comparison tables and the settings of the project. The images are not inside it: keep the images where the project expects them, or TagLab asks for them when it opens the project.

**Map**<br>One survey of one plot in a project: an orthomosaic, optionally with its DEM, a name, a pixel size and an acquisition date. Called *image* in some TagLab messages.

**Plot**<br>The area of reef surveyed and compared over time (for example a Culebra year-to-year plot or a PEV plot).

**Orthomosaic (ortho)**<br>A single top-down image of the plot, stitched from many photos by photogrammetry (Metashape, Viscore…), with the same scale everywhere.

**DEM (digital elevation model)**<br>A raster of heights (one value per pixel, in metres) made with the orthomosaic. TagLab uses it for surface area, DEM metrics, plot rugosity and the height checks of the Alignment Tool and Carry Regions Over.

**Channel**<br>One image of a map: **RGB** (the orthomosaic) or **DEM**. <kbd>C</kbd> switches the view between them.

**Pixel size**<br>The size of one map pixel on the reef, in millimetres (mm/px). Every area, perimeter and length in cm depends on it. TagLab never reads it from the GeoTIFF: type it in Map Settings or measure it with the Ruler.

**Acquisition date**<br>The survey date of a map (YYYY-MM-DD). The year-to-year exports use it to compute the time between two maps.

**Georeference**<br>The position of the map in real-world coordinates: in its GeoTIFF, or set in TagLab with **Project ▸ Georeference Map...** (stored in the project). Needed by the shapefile, GeoPackage and GeoTIFF exports; when both maps of a pair have one, it is also used to line them up.

**GeoTIFF**<br>A TIFF image with a georeference. Orthomosaics and DEMs exported by photogrammetry software are usually GeoTIFFs.

**Coordinate system (CRS)**<br>The system the coordinates are expressed in, usually named by an EPSG code. A *projected* system in metres, such as WGS 84 / UTM zone 20N (EPSG 32620), is the one to use for maps: areas and distances in ArcGIS are then in m². Latitude / longitude (WGS 84, EPSG 4326) is what a GPS gives, but it is not in metres.

**Control point**<br>A point of the map whose real-world coordinates are known (a surveyed plot corner, a tag, a GPS point), used to georeference the map in ArcGIS Pro or in TagLab (*From coordinates*).

**Co-registered maps**<br>Maps on the same pixel grid: the same spot of the reef is at the same pixel (up to a recorded shift). A map aligned with the Alignment Tool is co-registered with its reference, and a georeference given to one of them applies to the others.

**GeoPackage (`.gpkg`)**<br>A single-file GIS database that ArcGIS Pro and QGIS open directly. TagLab's GeoPackage export holds the regions and points of each map and the year-to-year tables.

**VRT (view)**<br>A small GDAL file (`.vrt`) that points to an image and adds a georeference to it. The GeoPackage export writes one for the orthomosaic and the DEM of each map, so ArcGIS shows them in place without copying the images.

**Working area**<br>A rectangle of the map set with **Project ▸ Set Working Area**. Exports, DEM plot metrics, Label Points from Regions and the training dataset can be limited to it. Not the same as the *work area* of RITM or SAM.

**Work area (RITM, SAM)**<br>The part of the map an AI tool looks at: for RITM, the view at the first click; for SAM, the square chosen in step 1. Keep it small: larger areas are slower and less precise.

**Grid**<br>A grid of cells drawn on the map (toolbar button *Create grid*), to annotate a large map cell by cell. Each cell can be marked empty, incomplete or complete, with a note.

**Sampling area**<br>An area where **Points ▸ Sample Points On This Map** places points (a single rectangle, the working area, or transects).

**Layer**<br>An extra drawing over a map (for example an imported shapefile, the grid or sampling areas), listed in the Layers panel.

**Label, class**<br>The category a region or point belongs to (a species, Sand, Brick…), with a fill colour. The project's list of labels is shown in the Labels panel.

**Dictionary**<br>A `.json` file with a list of labels and their colours (for example `FDEP.json`, `spongenursery.json`). It is copied into the project when you load it; later changes to the file are not synced.

**FDEP list**<br>The Florida Department of Environmental Protection species list used by the lab (`FDEP.json`).

**Region attributes**<br>Extra fields that every region can have (numbers, text or keyword lists), defined in **Project ▸ Region Attributes...**. DEM metrics and the carry-over status are stored as region attributes.

**Autosave file**<br>`<project>_autosave.json`, written next to the project every few minutes when autosave is on. It never replaces the project file.

**`TagLab.log`**<br>The log file in the TagLab folder. Errors, timings and the results of long operations are written there.

**`config.json`**<br>TagLab's settings file in the TagLab folder. It lists the available classifiers (networks).

## Regions and annotation

**Region**<br>One outlined object on a map (a colony, a sponge, a patch of sand…): an outline, optional holes, a class, an id and measurements. Called *blob* in the code.

**Outline (contour)**<br>The border of a region. Holes inside a region are *inner contours*.

**Id**<br>The number of a region in its map. Ids are never reused, so a deleted id stays unused.

**Empty**<br>The class of a new region before a class is assigned. Empty regions are skipped by auto-match and by most exports.

**Point (annotation point)**<br>A single annotated position with a class, as in point-count surveys and CoralNet.

**Selection**<br>The regions (and points) currently highlighted. Operations such as Merge, Delete or Calculate DEM Metrics work on the selection.

**Active map**<br>In split screen, the map you clicked last. Menu commands work on it.

**Split screen**<br>Two maps side by side (usually two years of the same plot), each with its own view.

**Tool instructions**<br>The panel at the bottom left of the map that lists the mouse and keys of the current tool.

**Positive / negative point**<br>A click that tells an AI tool "this is part of the object" (positive, SHIFT + left click) or "this is not" (negative, SHIFT + right click).

**RITM**<br>The positive/negative clicks tool: an AI model that outlines an object from a few clicks. It also corrects an existing region. Works well on a CPU.

**DEXTR (4 clicks)**<br>An AI model that outlines an object from its four extreme points (top, bottom, left, right).

**SAM (Segment Anything)**<br>A large AI model that outlines every object in an area, or one object from clicks. Very slow without an NVIDIA GPU, and optional at install time.

**Refine Border**<br>Moves the border of the selected region onto the nearest strong edges of the image.

**Snap Borders**<br>Makes the borders of touching regions follow each other exactly (no gaps or overlaps).

**Dilate / Erode**<br>Grow or shrink the selected regions by one pixel all around.

**Background region**<br>New regions (class Empty) that cover every part of the working area without a region (**Regions ▸ Create a Background Region using the WA**). Give them a class such as Sand.

**Background (training)**<br>In a training dataset, the pixels that belong to no exported class (black in the label images).

## Measurements

**Area**<br>The planar (top-down) area of a region in cm²: pixels × (pixel size)² / 100.

**Perimeter**<br>The length of the outline in cm: pixels × pixel size / 10.

**Surface area**<br>The 3D area of the region measured on the DEM (always larger than the planar area). Computed with **DEM ▸ Calculate Surface Area**.

**Slope**<br>The steepness of the reef surface, in degrees from horizontal, computed from the DEM with Horn's method (as `gdaldem slope`).

**Rugosity**<br>Surface area divided by planar area: 1 for a flat surface, larger for a rougher one. The value depends on the DEM resolution, so compare plots with `rugosity_1cm`.

**`rugosity_1cm`, `slope_1cm`**<br>Plot rugosity and slope computed on the DEM averaged to 1 cm cells. Use them to compare surveys whose DEMs have different resolutions.

**Relief**<br>For a colony: the height range inside its outline (cm). For the plot: the height range after removing the plot's overall tilt (1st to 99th percentile).

**Height above plane, volume**<br>The height (cm) and volume (cm³) of a colony above a plane fitted to the substrate just outside its outline.

**Elevation**<br>The DEM value (metres) inside a region: `elev_mean`, `elev_min`, `elev_max`.

**DEM metrics**<br>The values stored per region by **DEM ▸ Calculate DEM Metrics**: `slope_deg`, `elev_mean`, `elev_min`, `elev_max`, `relief_cm`, `height_cm`, `volume_cm3`, `rugosity`. Regions with less than half of their area covered by the DEM get no values.

**Plot metrics**<br>The rugosity, slope and relief of the whole plot (the working area or the whole map), stored with the map and exported by **DEM ▸ Export Plot Metrics (CSV)**.

**Centroid, bounding box**<br>The centre of a region, and the smallest rectangle that contains it (in map pixels).

## Year-to-year

**Timepoint**<br>One survey of a plot (one map in the project).

**Alignment (co-registration)**<br>Transforming the new map so that it lies exactly on the reference map, pixel for pixel. Done with the Alignment Tool before comparing years.

**Reference map, aligned map**<br>In the Alignment Tool, the map that stays as it is (reference, left) and the map that is moved onto it (right).

**Marker**<br>A pair of points, one on each map, on the same feature. The alignment is fitted to the markers. A *hard* marker (red; SHIFT + click on a marker toggles it) counts three times as much as a *soft* one in the fit.

**Auto Markers**<br>Finds markers automatically by matching image features (and, with DEMs, the relief), whatever the rotation.

**RMSE**<br>Root mean square error: the typical distance (mm) between where the markers are and where the fitted alignment puts them. Small is good; a marker with a large error is shown in red.

**Apply scale**<br>Lets the alignment also change the size of the moved map (when the two surveys have slightly different scales). Off by default (rotation and shift only).

**Check alignment, quality map**<br>A measurement, in the Alignment Tool preview, of the misalignment left after the fit, on a grid of cells: green ≤ 1 mm, yellow ≤ 3 mm, red > 3 mm, grey not measurable.

**Comparison table**<br>The table of matches between two maps (one table per pair), shown in split screen in place of the data table.

**Match**<br>A link between a region of the first map and a region of the second map: the same colony in the two surveys.

**Fate**<br>What happened to a colony between the two maps, in the Action column: **grow** / **shrink** (area changed by more than 5%), **same**, **dead** (no match in the second map, or set by hand), **born** (no match in the first map). **n/s** (not set) appears only for a moment, before the areas are computed.

**Split, fuse**<br>One colony matched to several (split) or several matched to one (fuse). The whole group gets one fate.

**Genet**<br>TagLab's lineage number: all the regions linked by matches across the maps form one genet. It is recomputed when matches change.

**Colony name**<br>A stable name for a colony in the exports, `map:id` of its first region (for example `2013:45`).

**To check**<br>A match TagLab could not keep with certainty (after an edit, a repair or a doubtful carry-over), shown in dark red.

**Placement**<br>How Carry Regions Over and auto-match line up two maps: *same grid*, *georeference*, or an *offset* found from the images.

**Carry-over**<br>Copying the regions of an annotated map onto the next survey (**Compare ▸ Carry Regions Over...**), refitting their outlines and checking whether each colony is still there.

**Carry-over status**<br>The `carryover` attribute of a carried region: **ok**, **check** (look at it), **possibly gone**, or **kept** (confirmed in the review). `carry_conf` is the confidence (0–1) and `carry_from` the id on the old map.

## AI

**Training dataset**<br>Image tiles and their label images exported from annotated maps (**Train ▸ Export New Training Dataset**), split into training, validation and test sets.

**Tile**<br>A square piece of the map (513 × 513 pixels for TagLab's networks) used for training and classification.

**Target pixel size**<br>The pixel size the tiles are resampled to. A classifier works best on maps with the pixel size it was trained on.

**Dataset split**<br>How the map is divided into training, validation and test areas: *uniform* (vertical or horizontal strips) or *biologically-inspired* (areas chosen so that each set has a similar mix of classes).

**Training / validation / test set**<br>Training tiles teach the network; validation tiles choose the best epoch; test tiles give the final, independent score.

**`classes.json`**<br>The file in an exported dataset that lists each class, its colour and the classes it was merged from. Train Your Network reads the classes from it.

**Class merge**<br>Exporting several classes under one name (for example "Vase (Boat)" + "Vase (Scuba)" → "Vase") without changing the regions.

**Network, classifier (`.net`)**<br>A trained model saved in `models/`. Classifiers are listed in `config.json` and chosen in the Select Classifier window.

**DeepLab V3+**<br>The type of semantic segmentation network TagLab trains (with a ResNet-101 backbone).

**Semantic segmentation**<br>Giving a class to every pixel of the map. TagLab then turns the classified pixels into regions.

**Epoch**<br>One pass of the training over all the training tiles.

**Batch size**<br>How many tiles the network sees at once. Larger batches need more GPU memory.

**Learning rate**<br>How large the steps are when the network's weights are adjusted.

**L2 regularization**<br>A penalty on large weights that reduces overfitting.

**Preset**<br>Training schedule: *Preset 1* adjusts all the weights of the network; *Preset 2* trains the last layer first, then the decoder, then the whole network.

**Loss**<br>The training error the network minimises. It should go down over the epochs for both training and validation.

**Accuracy**<br>The fraction of pixels classified correctly. It is dominated by the common classes (often the background).

**IoU, mIoU**<br>Intersection over union: the overlap between predicted and true pixels of a class, divided by their union (1 = perfect). mIoU is the mean over the classes (Background excluded); TagLab keeps the epoch with the best mIoU.

**Confusion matrix**<br>A table of how many pixels of each true class were predicted as each class.

**Overfitting**<br>When the network learns the training tiles by heart and does worse on new ones: training loss keeps going down while validation loss goes up.

**Augmentation**<br>Random changes to the training tiles (flips, rotations, colour changes, small holes) so that the network generalises better.

**Ignore unannotated pixels**<br>A training option: pixels with no label are left out instead of being taught as background. Use it only for areas annotated completely.

**Preview**<br>Classifying a small area in the Select Classifier window, to check a network before classifying the whole map.

**Fast / Maximum quality**<br>The two classification modes: overlapping tiles with smooth blending (default), or the old 9-pass method (about 8 times slower, nearly the same result).

**CPU, GPU, CUDA**<br>The processor and the graphics card. Training and SAM need an NVIDIA GPU (CUDA) to be practical; annotation tools such as RITM run fine on the CPU.

**`batch_processing.py`**<br>A script that classifies all the projects of a folder with a classifier, without the window (for the GPU PC).

**CoralNet, source, label set**<br>CoralNet is the online point-annotation and machine-learning platform. A *source* is a CoralNet project; its *label set* lists the labels it uses, each with a short *label code*.

**CoralNet Toolbox**<br>The window (**Points ▸ Open CoralNet-Toolbox...**) that signs in to CoralNet and uploads tiles and annotations or gets predictions.

## Software

**`venv`**<br>TagLab's own Python environment, in the `venv` folder of the TagLab folder.

**`opentaglab.bat`**<br>Starts TagLab (the desktop shortcut points to it).

**`install_windows.bat`**<br>Installs the Python packages, PyTorch (GPU version when there is an NVIDIA card) and the AI models.

**`update.bat`**<br>Updates TagLab from the lab's GitHub repository. Replaced files are saved first in `update_backups\`.

**`download_models.bat`**<br>Downloads missing or incomplete AI models; `--check` only lists them.

**Shortcut editor**<br>**File ▸ Keyboard and Mouse Shortcuts...**: changes any key, or puts an action on a mouse button.

**ArcGIS toolbox (`arcgis\TagLab.pyt`)**<br>A toolbox for ArcGIS Pro with two tools: *Import TagLab Project* and *Georeference TagLab Maps* ([section 6.5](Checking-and-exporting#65-working-with-arcgis-pro)).
