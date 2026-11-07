A project holds all the surveys of one plot. The project lead usually sets it up once; annotators then open it with **File ▸ Open Project** (<kbd>Ctrl</kbd>+<kbd>O</kbd>).

## 3.1 Create the project and add a map

1. **File ▸ New Project** (<kbd>Ctrl</kbd>+<kbd>N</kbd>). The new project gets the labels of the default dictionary ([section 3.4](#34-labels-and-dictionaries)).
2. **Project ▸ Add New Map...** (<kbd>Ctrl</kbd>+<kbd>L</kbd>) and fill in the window (Figure below):
    - **Map Name:** short and unique, with the plot and the year, for example `Plot12_2026`. It appears in the exports and in the colony names (`Plot12_2026:45`).
    - **RGB Image:** the orthomosaic (`...` to browse).
    - **Depth Image:** the DEM of the same survey, if there is one. It must cover the same area as the orthomosaic, with the same number of pixels.
    - **Acquisition Date:** the survey date, `YYYY-MM-DD`.
    - **Pixel size (mm):** the size of one pixel on the reef (see [3.2](#32-checking-the-pixel-size-with-the-ruler)).
3. **Apply.** Large maps take a while to load.
4. Save the project (**File ▸ Save As**) next to the images, with a clear name (`Plot12.json`).
5. Add the other surveys of the plot the same way (one map per survey).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/map_settings.png" width="748" alt="Add New Map (Map Settings). The same window opens from the Maps Editor to change a map."><br><em>Add New Map (Map Settings). The same window opens from the Maps Editor to change a map.</em></p>

> **The pixel size matters**
>
> Every area, perimeter, length and DEM metric in cm depends on the pixel size. TagLab does **not** read it from the GeoTIFF: take it from the photogrammetry report (ground resolution of the orthomosaic) or measure it with the Ruler. Check it in the Maps Editor before you export anything.

## 3.2 Checking the pixel size with the Ruler

1. Choose the Ruler <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ruler.png" height="22" alt=""> (<kbd>9</kbd>).
2. Zoom on an object of known length (a scale bar, a quadrat side, a tape).
3. SHIFT + click on one end, then SHIFT + click on the other. The *Measure And Set Scale* window shows the length in mm and in pixels.
4. To correct the pixel size, type the **true** length in the mm field: the pixel size is recomputed. Click **Set new pixel size**.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/ruler_window.png" width="396" alt="The Ruler window: measured length (mm and px), the pixel size it implies, and the map&#x27;s current pixel size."><br><em>The Ruler window: measured length (mm and px), the pixel size it implies, and the map's current pixel size.</em></p>

## 3.3 The Maps Editor

**Project ▸ Maps Editor...** (<kbd>Ctrl</kbd>+<kbd>M</kbd>) lists the maps of the project with their date, size, pixel size, whether they are georeferenced and have a DEM, and their number of annotations. **Edit** opens the map settings (name, files, date, pixel size); **Delete** removes the map and its annotations from the project (the image files stay on disk).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/maps_editor.png" width="748" alt="The Maps Editor."><br><em>The Maps Editor.</em></p>

## 3.4 Labels and dictionaries

The **labels** are the classes of the project. They come from a **dictionary** file, which is copied into the project:

- `FDEP.json`: the FDEP species list (the lab's default for coral plots).
- `spongenursery.json`: the sponge nursery labels (six sponges, each "(Boat)" and "(Scuba)", plus Sand, Macroalgae, Brick and Soft Coral).

To use a dictionary in a project: **Project ▸ Labels Dictionary Editor...** > **Load**, choose the file, and answer **Replace** (or **Append** to add its labels to the current ones), then **Ok**. In the same window you can add a label (name and RGB colour, **Add**), change one (**Update**) or remove one (**Delete**), and **Save** the list as a new dictionary file. Changing a dictionary file later does not change projects that already use it.

The dictionary used by new projects is set in **File ▸ Settings..** (*Default dictionary*).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/dictionary_editor.png" width="704" alt="The Labels Dictionary Editor."><br><em>The Labels Dictionary Editor.</em></p>

> **Colours**
>
> Every label must have its own colour. Avoid pure black: it is the colour of *Background* in training datasets (FDEP's "Sand" is black; TagLab warns about it when you export a dataset).

### The Labels panel

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/labels_panel.png" width="484" alt="The Labels panel: visibility (eye), colour, class, number of regions (#R) and points (#P), and the area covered (cm²)."><br><em>The Labels panel: visibility (eye), colour, class, number of regions (#R) and points (#P), and the area covered (cm²).</em></p>

- **Click a class** to make it the active class (used by the Assign tool).
- **Double-click a class** to give it to all the selected regions.
- **The eye** hides or shows the regions of that class.
- Click a column header to sort the classes (for example by number of regions); click the colour header to go back to the dictionary order.

## 3.5 Region attributes

Region attributes are extra fields every region can have, for example *bleaching* (keywords *none / partial / total*), *disease* (text) or *percent alive* (number). Define them in **Project ▸ Region Attributes...**: type a name, choose a type (string, integer number, decimal number, boolean, keyword), the min and max or the list of keywords, then **Add** and **Apply**. You fill them in for each region in the *Attributes* tab of the Info panel ([section 4.13](Annotating-regions#413-class-note-and-attributes-of-a-region)). They are exported as columns of the CSV and of the shapefile.

Some attributes are added by TagLab itself: the DEM metrics ([chapter 7](DEM-surface-area-and-3D-metrics)) and the carry-over status ([chapter 8](Year-to-year-comparison)).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/region_attributes.png" width="660" alt="Region Attributes."><br><em>Region Attributes.</em></p>

## 3.6 The working area

The working area is a rectangle of the map: the part being annotated or analysed. The data table export, the plot DEM metrics, Label Points from Regions and the training dataset export can be limited to it.

1. **Project ▸ Set Working Area**.
2. Click the selection button of the window, then drag a rectangle on the map; or type the top, left, width and height (in metres or in pixels).
3. **Set.** **Delete** removes the working area.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/working_area_dialog.png" width="430" alt="The Working Area window."><br><em>The Working Area window.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/working_area_map.jpg" width="430" alt="The working area drawn on the map."><br><em>The working area drawn on the map.</em></td></tr></table>

## 3.7 Saving and autosave

- **File ▸ Save Project** (<kbd>Ctrl</kbd>+<kbd>S</kbd>) saves to the project file; **File ▸ Save As** (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>S</kbd>) to a new one. TagLab first writes a temporary file and then replaces the project in one step, so a failed save never leaves a broken project file.
- **Autosave:** **File ▸ Settings..** > tick **Autosave** and choose every how many minutes. It writes `<project>_autosave.json` next to the project (never the project itself), only when something changed, and waits while TagLab is busy. The setting is remembered on that computer.
- **After a crash:** open `<project>_autosave.json` with **File ▸ Open Project**, check it, then **File ▸ Save As** under the project's own name.
- When you close TagLab it asks whether to save the project.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/settings.png" width="660" alt="Settings: research field, autosave and default dictionary. The Drawing page sets the colours and widths of the outlines."><br><em>Settings: research field, autosave and default dictionary. The <em>Drawing</em> page sets the colours and widths of the outlines.</em></p>

## 3.8 Moving a project to another computer

Copy the project `.json` **and** the image folders. When the project is opened on the other computer and an image is not where it was, TagLab asks you to locate it; the other images in the same folder are then found automatically. Save the project afterwards, so the new paths are kept.
