## 4.1 Which tool when

| Situation | Best tool | Why |
|---|---|---|
| Most colonies, sponges, clear objects | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ritm.png" height="22" alt=""> Positive/negative clicks (RITM), <kbd>3</kbd> | One click often gives the whole outline; extra clicks fix it; fast on a CPU |
| A compact colony with clear edges | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_dexter.png" height="22" alt=""> 4 clicks, <kbd>2</kbd> | Four clicks on its extreme points, no confirmation needed |
| Low contrast, odd shapes, the AI fails | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_pencil.png" height="22" alt=""> Freehand, <kbd>4</kbd> | You draw exactly what you want |
| Fix part of an outline | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_edit.png" height="22" alt=""> Edit Border, <kbd>6</kbd>, or RITM points on the selected region | Redraw only the wrong part |
| Two colonies drawn as one | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_scissors.png" height="22" alt=""> Cut, <kbd>7</kbd> | Splits a region along a line |
| A region in the wrong place (carry-over, nursery bricks) | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_moveregion.png" height="22" alt=""> Move Region | Drag, turn, then correct with points |
| Many small objects in an area | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_sam.png" height="22" alt=""> SAM (GPU computer) | Outlines everything in a square at once |
| A whole map, with a trained network | <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_auto.png" height="22" alt=""> classifier, <kbd>0</kbd> | See [chapter 9](AI-training-and-classification) |

Every new region is created with the class **Empty**. Give it its class right away ([section 4.9](#49-assigning-classes)), or outline all the colonies of an area first and assign the classes afterwards.

## 4.2 Selecting regions

With the Pan/Zoom tool <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_move.png" height="22" alt=""> (<kbd>1</kbd>):

- **Click** a region to select it (its outline is highlighted and the Info panel shows it).
- **SHIFT + click** adds a region to the selection or removes it.
- **SHIFT + drag** draws a rectangle and selects the regions in it.
- <kbd>Ctrl</kbd>+<kbd>A</kbd> selects all, <kbd>Ctrl</kbd>+<kbd>D</kbd> none, <kbd>Ctrl</kbd>+<kbd>I</kbd> inverts the selection. The **Select** menu also selects by the current class, by working area, or by properties ([section 6.2](Checking-and-exporting#62-selecting-by-properties)).
- In the tools that work on one region (Edit Border, Cut), **double-click** the region.
- **Right-click** on the map opens the region menu ([section 4.11](#411-region-operations-regions-menu-and-right-click)).

## 4.3 Positive/negative clicks (RITM)

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ritm.png" height="22" alt=""> <kbd>3</kbd>. An AI model draws the outline of the object under your clicks. It is the main tool of the lab.

1. **Zoom** so that the colony and a margin around it fill a good part of the view. RITM works on the area visible at the first click (the *work area*): a smaller view is faster and more precise.
2. **SHIFT + click** inside the colony (a *positive* point). The outline appears.
3. Where the outline goes **too far**, SHIFT + **right** click there (a *negative* point). Where it **misses** a part, SHIFT + click on that part. The outline is recomputed after each point. <kbd>Ctrl</kbd>+<kbd>Z</kbd> removes the last point.
4. <kbd>Space</kbd> confirms the region; <kbd>Esc</kbd> cancels.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_ritm_positive.jpg" width="430" alt="One positive point (green): the outline already covers the colony."><br><em>One positive point (green): the outline already covers the colony.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_ritm_negative.jpg" width="430" alt="A negative point (red) outside stops the outline from leaking."><br><em>A negative point (red) outside stops the outline from leaking.</em></td></tr></table>

**Correcting an existing region with RITM:** select the region (Pan tool, click), choose RITM, and add points: the first point starts from the region's own outline. <kbd>Space</kbd> replaces the outline; the region keeps its id, class, name, note, attributes and matches (its surface area and DEM metrics are cleared, because the outline changed).

> **Good clicks**
>
> Put the first point well inside the colony, not on its edge. Add negative points on the substrate the outline leaked into, close to the true edge. Two or three points are usually enough; if the outline keeps jumping, press <kbd>Esc</kbd> and start again zoomed closer.

## 4.4 4 clicks (DEXTR)

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_dexter.png" height="22" alt=""> <kbd>2</kbd>. SHIFT + click on the **top, bottom, left and right** extreme points of the colony, in any order. After the fourth click the outline is computed and added at once (no <kbd>Space</kbd>). <kbd>Ctrl</kbd>+<kbd>Z</kbd> removes the last point.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_fourclicks_points.jpg" width="430" alt="Three of the four extreme points placed."><br><em>Three of the four extreme points placed.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_fourclicks_result.jpg" width="430" alt="The fourth point gives the outline (a new region, class Empty)."><br><em>The fourth point gives the outline (a new region, class Empty).</em></td></tr></table>

## 4.5 Freehand

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_pencil.png" height="22" alt=""> <kbd>4</kbd>. SHIFT + drag to draw the outline as a **closed** curve (end where you started), then <kbd>Space</kbd>. You can draw it in several strokes; the shape is closed between the end and the start. Zoom in for precision: the drawn line is the outline.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_freehand.jpg" width="616" alt="Freehand: the line drawn with SHIFT + drag, before Space."><br><em>Freehand: the line drawn with SHIFT + drag, before Space.</em></p>

## 4.6 SAM (Segment Anything)

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_sam.png" height="22" alt=""> *SAM - all instances in an area* outlines every object in a square:

1. **Step 1:** SHIFT + mouse wheel changes the size of the square; SHIFT + click places it.
2. **Step 2:** SHIFT + wheel changes the spacing of the seed points; <kbd>Space</kbd> runs SAM.

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_saminteractive2.png" height="22" alt=""> *SAM - positive/negative clicks in an area* works like RITM inside the square.

> **SAM needs the GPU computer**
>
> SAM is a very large model. On the annotation computers (CPU only) one square can take minutes. Check every outline it makes: SAM also outlines substrate, shadows and parts of colonies.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_sam.jpg" width="616" alt="SAM, step 1: the dashed square is the work area."><br><em>SAM, step 1: the dashed square is the work area.</em></p>

## 4.7 Edit Border

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_edit.png" height="22" alt=""> <kbd>6</kbd>. Redraws part of the border of one region:

1. Double-click the region to select it.
2. SHIFT + drag a line that **starts inside the region, goes out along the correct border and comes back inside** (to add a part), or that starts outside, cuts in and leaves again (to remove a part). The line must cross the border at both ends.
3. <kbd>Space</kbd> applies the change.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_editborder.jpg" width="430" alt="The line drawn from inside the region, around the missing part, and back."><br><em>The line drawn from inside the region, around the missing part, and back.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_editborder_result.jpg" width="430" alt="After Space: the part is added to the region."><br><em>After Space: the part is added to the region.</em></td></tr></table>

## 4.8 Cut

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_scissors.png" height="22" alt=""> <kbd>7</kbd>. Double-click a region, SHIFT + drag a line across it (from outside to outside), then <kbd>Space</kbd>: the region becomes two regions with new ids. In year-to-year projects both pieces keep the match of the original colony.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_cut.jpg" width="430" alt="The cut line across the selected region."><br><em>The cut line across the selected region.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_cut_result.jpg" width="430" alt="After Space: two regions (314 and 315)."><br><em>After Space: two regions (314 and 315).</em></td></tr></table>

## 4.9 Assigning classes

Three ways:

- **Assign tool** <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_bucket.png" height="22" alt=""> (<kbd>5</kbd>): click the class in the Labels panel, then SHIFT + click each region.
- **Several regions at once:** select them (Pan tool), then **double-click** the class in the Labels panel.
- **Key <kbd>A</kbd>** (**Regions ▸ Assign Class to Region**) gives the class selected in the Labels panel to the selected regions.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_assign.jpg" width="616" alt="The region drawn with 4 clicks (class Empty, white) after SHIFT + click with the Assign tool: it now has the colony&#x27;s class and colour."><br><em>The region drawn with 4 clicks (class Empty, white) after SHIFT + click with the Assign tool: it now has the colony's class and colour.</em></p>

A class change spreads to the same colony in the other years of the project (through the matches), except a change to Empty, which stays in its year.

## 4.10 Move Region

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_moveregion.png" height="22" alt=""> Moves and turns regions that are in the wrong place, and corrects their outline, without changing their id (so their matches and attributes stay). It is used after Carry Regions Over ([chapter 8](Year-to-year-comparison)) and for nursery bricks that were moved.

| Action | How |
|---|---|
| Move a region (or the whole selection) | SHIFT + drag it |
| Move by 1 pixel / 10 pixels | Arrow keys / SHIFT + arrow keys |
| Turn by 5° / 90° | <kbd>,</kbd> and <kbd>.</kbd> / SHIFT + <kbd>,</kbd> and <kbd>.</kbd> (or <kbd>&lt;</kbd> and <kbd>&gt;</kbd>) |
| Correct the outline | SHIFT + click (positive point), SHIFT + right click (negative point); <kbd>Space</kbd> confirms, <kbd>Esc</kbd> cancels, <kbd>Ctrl</kbd>+<kbd>Z</kbd> removes the last point |
| Re-fit the outline to the image at its new place | <kbd>Space</kbd> without points |

Move and turn first, then add points: moving is off while there are points. A region moves by whole pixels, so its area does not change; surface area and DEM metrics are cleared (they were measured at the old place).

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_moveregion.jpg" width="430" alt="A selected region with the Move Region tool."><br><em>A selected region with the Move Region tool.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_moveregion_moved.jpg" width="430" alt="After SHIFT + drag and a 90° turn (SHIFT + .)."><br><em>After SHIFT + drag and a 90° turn (SHIFT + .).</em></td></tr></table>

## 4.11 Region operations (Regions menu and right click)

Select the regions, then use the key, the **Regions** menu or the right-click menu. Operations that need two regions are greyed out until two are selected.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/context_menu.png" width="264" alt="The right-click menu on a selected region."><br><em>The right-click menu on a selected region.</em></p>

| Operation | Key | Selection | Result |
|---|---|---|---|
| Assign Class | <kbd>A</kbd> | any | The active class of the Labels panel |
| Delete | <kbd>Del</kbd> | any | Removes the regions |
| Merge Overlapping Regions | <kbd>M</kbd> | 2 or more | One region, the union |
| Divide Regions | <kbd>D</kbd> | 2 overlapping | The overlap is shared out, so they no longer overlap |
| Subtract Regions | <kbd>S</kbd> | 2 | The first selected minus the second |
| Snap Borders | <kbd>B</kbd> | 2 touching | Their common border is made identical (no gap, no overlap) |
| Fill Region | <kbd>F</kbd> | any | Holes filled |
| Refine Border | <kbd>R</kbd> | 1 | Border moved onto the nearby image edges |
| Dilate / Erode | <kbd>+</kbd> / <kbd>-</kbd> | any | Grown / shrunk by about one pixel |

- **Regions ▸ Refine All Borders** refines every region of the map.
- **Regions ▸ Create a Background Region using the WA** (<kbd>N</kbd>) creates Empty regions over every part of the working area that has no region (for example to class the rest as Sand).

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/refine_before.jpg" width="430" alt="A region drawn too small (region 263)."><br><em>A region drawn too small (region 263).</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/refine_after.jpg" width="430" alt="After Refine Border (R): the border follows the colony edge."><br><em>After Refine Border (<kbd>R</kbd>): the border follows the colony edge.</em></td></tr></table>

## 4.12 Undo and redo

<kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes the last operation and <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> redoes it. Each viewer (each map in split screen) has its own history. The comparison tables follow undo and redo. Operations on **points** cannot be undone.

## 4.13 Class, note and attributes of a region

The **Info and Attributes** panel shows the selected region:

- **Properties:** id, genet, class, area (cm²), perimeter (cm) and surface area (cm², 0.0 until it is computed).
- **Attributes:** the region attributes of the project ([section 3.5](Setting-up-a-project#35-region-attributes)) and the values TagLab adds (DEM metrics, carry-over status); type the values here. Below them, the **Notes** field (free text, saved with the region and exported).
- **AI Suggestions:** class suggestions imported from CoralNet for points.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/info_properties.png" width="430" alt="Properties of the selected region."><br><em>Properties of the selected region.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/info_attributes.png" width="430" alt="The Attributes tab of a project without region attributes: only the Notes field."><br><em>The Attributes tab of a project without region attributes: only the Notes field.</em></td></tr></table>

## 4.14 Other tools

- **Place annotation point** <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_point.png" height="22" alt="">: see [chapter 5](Points).
- **Create crack** (<kbd>8</kbd>, no button): draws a thin gap through a region along a line.
- **Watershed** and **Rows** are for the *Digital Heritage* research field and are hidden in the lab's setting.
- **Grid** <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_grid.png" height="22" alt=""> <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_grid-edit.png" height="22" alt="">: divides a large map into cells to annotate one at a time. Create it (width, height, rows, columns, position), then turn grid operations on: the right-click menu marks the cell under the mouse as empty, incomplete or complete and adds a note; <kbd>U</kbd> changes the state of the cell under the mouse; <kbd>G</kbd> shows or hides the grid.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/grid_settings.png" width="352" alt="Create grid: its size in metres, rows and columns, and its top-left corner (the button picks it on the map)."><br><em>Create grid: its size in metres, rows and columns, and its top-left corner (the button picks it on the map).</em></p>

## 4.15 SOP: annotating a plot

1. Open the project and choose the map in the **Map** list. Check its pixel size in the Maps Editor.
2. If only part of the map is to be annotated, check that the working area is set.
3. Work systematically, for example in horizontal bands from top left, so that no colony is missed. Turn on the grid for large maps.
4. Outline each colony with RITM (or another tool, [section 4.1](#41-which-tool-when)) and give it its class at once.
5. Every 10–15 minutes, or after a difficult colony, save (<kbd>Ctrl</kbd>+<kbd>S</kbd>).
6. When the area is done, check: turn the fill off (<kbd>Q</kbd>) to see the edges, look for Empty regions (**Select ▸ Select by current Class** with Empty active), and sort the Data table by area to find tiny regions made by mistake.
7. Save, and note in the lab log which part of the map you annotated.
