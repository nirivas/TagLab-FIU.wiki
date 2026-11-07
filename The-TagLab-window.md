## 2.1 A tour of the window

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/window_parts.jpg" alt="The TagLab window with a map open. The numbers are explained below."><br><em>The TagLab window with a map open. The numbers are explained below.</em></p>

1. **Menu bar:** File, Project, Select, Regions, Points, DEM, Train, Compare, View, Help.
2. **Toolbar:** the annotation tools ([section 2.4](#24-the-toolbar)). The button of the current tool is highlighted.
3. **Map:** the map shown (choose another survey of the project here). In split screen there are two of these lists, one per map.
4. **Header bar:** what is drawn over the map (Fill, Boundaries, Ids, Grid, Map), the transparency of the fill, the zoom and the position of the mouse in map pixels.
5. **The map viewer.** The panel of instructions of the current tool appears at its bottom left.
6. **Labels:** the classes of the project, with the number of regions (#R) and points (#P) and the area covered.
7. **Layers:** the maps and the extra layers (grid, shapes, sampling areas) that can be shown or hidden.
8. **Data table:** the list of the regions and points of the map. In split screen the **comparison table** takes its place.
9. **Info and Attributes:** the properties of the selected region (id, class, area, perimeter, surface area, note) and its attributes.
10. **Map Preview:** the whole map, with the part shown in the viewer; click or drag in it to move there.

The panels (6–10) can be moved, floated or closed; **View** brings them back.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/header_bar.png" alt="The header bar. Transparency changes how much the fill of the regions hides the image."><br><em>The header bar. Transparency changes how much the fill of the regions hides the image.</em></p>

## 2.2 Moving around the map

| Action | How |
|---|---|
| Zoom in / out | Mouse wheel, centred on the mouse |
| Pan (move the view) | Drag with the left button (Pan/Zoom tool), or <kbd>Ctrl</kbd> + drag with any tool |
| Jump to a place | Click or drag in **Map Preview** |
| Go to a region by id | Type the id in *Search Id* of the Data table, then click its row |
| Show / hide the fill, borders, ids, grid | <kbd>Q</kbd>, <kbd>W</kbd>, <kbd>E</kbd>, <kbd>G</kbd> or the header bar checkboxes |
| See the DEM instead of the image | <kbd>C</kbd> (**DEM ▸ Switch RGB/DEM**), when the map has a DEM |

> **Ids**
>
> Turn the ids on (<kbd>E</kbd>) when you check a table or a CSV against the map: the number drawn on each region is its id, the same as in the Data table, the comparison table and the exports.

## 2.3 How the tools are used: SHIFT, SPACE and ESC

All the drawing tools follow the same rules:

- **The mouse acts on the map only with SHIFT held.** A plain drag always pans the view, so you can move around without leaving the tool. SHIFT + click adds a point, SHIFT + drag draws, SHIFT + right click adds a negative point.
- **<kbd>Space</kbd> confirms** what the tool has prepared (a new outline, a cut, a border edit).
- **<kbd>Esc</kbd> cancels** the operation in progress.
- **<kbd>Ctrl</kbd>+<kbd>Z</kbd>** removes the last point while a tool is working, and undoes the last operation otherwise (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> redoes).
- **The instructions panel** at the bottom left of the map always lists the clicks and keys of the current tool.
- **Double click** on a region selects it in the tools that work on one region (Edit Border, Cut).

## 2.4 The toolbar

The toolbar buttons, from top to bottom. Keys can be changed with **File ▸ Keyboard and Mouse Shortcuts...**.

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

Watershed and Rows appear only when the research field in **File ▸ Settings..** is *Digital Heritage*; the lab uses *Marine Ecology*.

## 2.5 Help inside TagLab

- **Help ▸ Help** (<kbd>Ctrl</kbd>+<kbd>H</kbd>) lists the main keys (it shows the keys set on that computer).
- The instructions panel describes the current tool.
- Hold the mouse over a button to see its name.
- `CHANGES.md` in the TagLab folder lists everything the lab version changes.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/help_window_c900_0_1650_1110.png" width="484" alt="The Help window (Ctrl+H) with the main keys."><br><em>The Help window (Ctrl+H) with the main keys.</em></p>
