When a plot is surveyed again, its new map is added to the same project and TagLab follows each colony from one survey to the next. Each colony of the older map is **matched** to the same colony in the newer one; from the two outlines TagLab computes its **fate** (grew, shrank, stayed the same, died, was born, split or fused). The chain of matches through all the surveys is the colony's **genet**.

> **Sample data**
>
> The screenshots use the official 2013 and 2014 maps of the same reef plot. For the Alignment Tool, a copy of the 2014 map was turned by 7° and shifted, to look like a new survey that is not yet aligned.

## 8.1 The workflow

1. **Add the new survey** to the plot's project (**Project ▸ Add New Map...**, [section 3.1](Setting-up-a-project#31-create-the-project-and-add-a-map)).
2. **Align it** to the previous survey with the Alignment Tool ([8.2](#82-aligning-a-new-survey-the-alignment-tool)), so that the same colony is at the same pixel position in both maps. Skip this only if the maps were made in the same coordinate system and line up already.
3. **Open split screen** with the older map on the left and the newer one on the right ([8.3](#83-split-screen)).
4. **Annotate the new map**, in one of two ways:
    - **Carry Regions Over** ([8.5](#85-carrying-regions-over-to-a-new-survey)): TagLab copies the old outlines onto the new map, fits them to the new image and flags the doubtful ones for review. Then add the recruits by hand. Fastest for most plots.
    - Or outline the new map from scratch ([chapter 4](Annotating-regions)), then **Compute Automatic Matches** ([8.4](#84-automatic-matches)).
5. **Check the comparison table** ([8.6](#86-the-comparison-table)): the colonies to check, the dead and born ones, wrong matches.
6. **Export** the matches and the genets ([8.7](#87-exporting-the-year-to-year-data)). Save the project.

## 8.2 Aligning a new survey: the Alignment Tool

**Project ▸ Alignment Tool** lines up a map (*Image to align*) on another one (*Reference Image*) with matching points called **markers**. It can turn, shift and (optionally) scale the map, then writes a new, aligned copy of its files. The original files are never changed.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/align_markers.jpg" alt="The Alignment Tool after Auto Markers: the reference (2013, left) and the map to align (the turned 2014 copy, right), with the markers in both."><br><em>The Alignment Tool after Auto Markers: the reference (2013, left) and the map to align (the turned 2014 copy, right), with the markers in both.</em></p>

### Markers

- **Auto Markers** finds them by itself, whatever the rotation between the maps (it took a few seconds here and found 30 markers). With DEMs on both maps, *Match on* can use the **DEM relief** instead of the colours: it still works after bleaching, algae growth or a change of light.
- **By hand:** SHIFT + click a recognisable spot on the left map, then SHIFT + click the same spot on the right map. SHIFT + click on a marker switches it between *soft* (yellow) and *hard* (red, three times the weight). Drag a marker with the **right** button to move it; <kbd>Del</kbd> deletes the marker under the mouse; **Clear Markers** deletes them all.
- Use at least 4–6 markers spread over the whole plot, on things that don't move (rock, dead colony skeletons, the plot pins), not on soft corals, sponges or sand.
- **Sync** moves and zooms both maps together.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/align_controls_c0_60_1770_320.png" alt="The marker table: untick Use to leave a marker out. X err, Y err and Dist err are how far each marker is from where the fit puts it (mm)."><br><em>The marker table: untick <em>Use</em> to leave a marker out. X err, Y err and Dist err are how far each marker is from where the fit puts it (mm).</em></p>

The fit is shown on the right of the table:

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/align_controls_c1800_60_2400_215.png" width="352" alt="Fit summary: markers used, RMSE (the typical marker error) and the largest error, the rotation, and the scale difference (applied only with Apply scale)."><br><em>Fit summary: markers used, RMSE (the typical marker error) and the largest error, the rotation, and the scale difference (applied only with <em>Apply scale</em>).</em></p>

> **Reading the errors**
>
> A good alignment has an RMSE of a few mm and no marker much worse than the others. A marker with a large error (red in the table) is usually on something that moved or was clicked at the wrong spot: untick it or delete it. Leave **Apply scale** off unless the two surveys clearly have different scales (the fitted scale is far from 1).

### Checking the alignment

**Preview Alignment** shows the two maps on top of each other. Each pane has its own view:

| View | What it shows |
|---|---|
| Blend | The two maps mixed (slider: how much of each) |
| Red / cyan overlay | Reference in red, aligned map in cyan. Grey where they match; a shift shows as red and cyan edges side by side |
| Difference | Bright where the maps differ |
| Checkerboard | Squares of one map and of the other: edges must continue across the squares |
| Swipe | Reference left of a line that follows the mouse, aligned map right of it |
| Flicker | The two maps in turn: a shift shows as a jump |
| DEM shading / Height difference | With DEMs on both maps (see below) |

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/align_preview.jpg" width="430" alt="Preview: Blend (left) and red / cyan overlay (right)."><br><em>Preview: Blend (left) and red / cyan overlay (right).</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/align_preview_modes.jpg" width="430" alt="Checkerboard (left) and Swipe (right)."><br><em>Checkerboard (left) and Swipe (right).</em></td></tr></table>

**Fit** and **1:1** set the zoom; **Adjust Tx / Ty / R** move or turn the aligned map by hand, in small steps (**Reset Adjustments** removes them). **Back to Edit** returns to the markers.

**Check alignment** measures what is left of the misalignment on a grid of about 12 × 12 cells. Each cell is green (≤ 1 mm), yellow (≤ 3 mm), red (> 3 mm) or grey (not measurable: no texture, no data, or the place changed), with an arrow showing the direction. **Worst ▶** zooms on the worst cell, then the next one.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/align_quality_map.jpg" width="528" alt="The quality map on the aligned 2014 copy."><br><em>The quality map on the aligned 2014 copy.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/align_preview_controls_c720_330_2400_400.png" alt="The result line: median, 90% and worst leftover shift."><br><em>The result line: median, 90% and worst leftover shift.</em></p>

In this example most cells are yellow (median 2.7 mm): 2013 and 2014 are two separate photogrammetry models with small local distortions, and the colonies grew in between. Red cells are mostly places that changed. If most arrows point the same way, the label says how far the map sits off; fix it with more markers or with Adjust Tx / Ty.

**With DEMs on both maps:**

- *Show: DEM shading* shades both DEMs with the same light; every view and the check can use it.
- TagLab compares the heights and fits the difference with a tilted plane (height offset in cm, tilt in degrees). **Match DEM heights to the reference** (on by default) removes that offset and tilt from the aligned DEM. The *Height difference* view shows lower places in blue and higher places in red.

### Confirm

**Confirm** writes the aligned map (files with the suffix `_coreg`, next to the originals) and **replaces the original map in the project**. The map keeps its name and id, so its colonies, comparison tables and exports stay the same. Its regions are moved with it; their surface areas and DEM metrics are cleared when the heights or the scale change (compute them again). If the aligned map reaches beyond the left or top edge of the reference, TagLab asks whether to **extend** the reference (it is padded with an exact shift) or **crop** the aligned map. Nothing is saved until you save the project. TagLab also records that the two maps are on the same pixel grid, so a georeference given later to one of them applies to both ([section 6.5](Checking-and-exporting#65-working-with-arcgis-pro)).

## 8.3 Split screen

**Compare ▸ Enable Split Screen** (<kbd>Alt</kbd>+<kbd>S</kbd>) or the toolbar button <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_split.png" height="22" alt=""> shows two maps side by side.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/split_screen.jpg" alt="Split screen on the 2013 and 2014 maps."><br><em>Split screen on the 2013 and 2014 maps.</em></p>

1. The **older** map (the *source* of the comparison).
2. The **newer** map (the *target*).
3. The map shown on the left.
4. The map shown on the right: choose the pair here.
5. The **comparison table** of that pair, in place of the Data table.

Both maps move and zoom together. Clicking a row of the comparison table selects the colony on both maps. Every tool works on both maps; the map you last clicked is the *active* one (the menus and exports act on it).

## 8.4 Automatic matches

**Compare ▸ Compute Automatic Matches** (toolbar <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_automatch.png" height="22" alt="">) matches the colonies of the two maps of the split screen. Two colonies are matched when they have the **same class** (not Empty) and they overlap by at least **60% of the smaller one**.

- If the pair already has a table, TagLab asks whether to clear it and replace all the matches.
- When the maps are not on the same pixel grid, TagLab says how it placed them (through the georeferencing, or an offset it found from the images) and asks: **Yes** uses that placement, **No** compares the maps as they are, **Cancel** stops. After the Alignment Tool the maps are on the same grid and the question doesn't appear.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/automatch_question.png" width="528" alt="The placement question on the 2013 / 2014 sample, which has a small offset of its own."><br><em>The placement question on the 2013 / 2014 sample, which has a small offset of its own.</em></p>

Colonies of the old map without a match become **dead**, colonies of the new map without a match become **born**. A class change between the years shows up as dead + born: check those pairs.

## 8.5 Carrying regions over to a new survey

**Compare ▸ Carry Regions Over...** annotates the new map from the old one. Each colony of the old map is placed on the new map, at the same position or, if it was moved or turned (nursery bricks), where it is found nearby. Its outline is fitted to the new image, and TagLab checks whether the colony is still there (structure, colour, brightness, texture and, with DEMs, height).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/carry_dialog.png" width="528" alt="The Carry Regions Over window."><br><em>The Carry Regions Over window.</em></p>

| Option | Use |
|---|---|
| From map / To map | The annotated map and the new one (they must be aligned) |
| Classes to carry over | Untick classes you don't follow (e.g. Sand) |
| Colonies may have moved or turned | On for nursery bricks and anything that can be moved; search distance (default 15 cm) |
| Fit the outlines to the new map | On: the outline can shrink or grow (RITM + colour) |
| Use the elevation change (DEM) | Only when both maps have a DEM: a colony that disappeared also lowers the surface |

**Run** (about 1 s per colony on an annotation computer). The new map gets every colony, with the same class, name and attributes, matched to its old one in the comparison table, and three new attributes:

| Attribute | Values |
|---|---|
| `carryover` | `ok`, `check`, `possibly gone`, or `kept` after review |
| `carry_conf` | 0 to 1: how sure TagLab is that the colony is still there |
| `carry_from` | The id of the colony on the old map |

**Nothing is deleted automatically.** The doubtful colonies (`check` and `possibly gone`) open in the **review** window, most likely gone first, and each one is shown on both maps:

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/carry_review.png" width="704" alt="The review window after carrying the 53 colonies of 2013 to 2014: 33 ok (not listed), 18 to check and 2 possibly gone. The Why column gives the reasons."><br><em>The review window after carrying the 53 colonies of 2013 to 2014: 33 ok (not listed), 18 to check and 2 possibly gone. The Why column gives the reasons.</em></p>

| Key / button | Action |
|---|---|
| <kbd>N</kbd> / <kbd>P</kbd> | Next / previous colony |
| <kbd>K</kbd> | Keep it (status `kept`) |
| <kbd>Del</kbd> | Remove it from the new map: it becomes *dead* in the comparison table |
| Move / correct | Selects the colony with the Move Region tool: drag it, turn it (<kbd>,</kbd> <kbd>.</kbd>), correct its outline with points ([section 4.10](Annotating-regions#410-move-region)) |
| Re-fit outline | Fits the outline to the image again (after moving it) |

You can also redraw the colony with any tool or change its class (for example to a dead-coral class). Moving or re-fitting doesn't change the status: press <kbd>K</kbd> to keep it. **Compare ▸ Review Carried-over Colonies** reopens the list. One <kbd>Ctrl</kbd>+<kbd>Z</kbd> removes everything the carry-over added.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/carry_maps.jpg" alt="A colony under review: the old outline on 2013 (left) and the carried one on 2014 (right)."><br><em>A colony under review: the old outline on 2013 (left) and the carried one on 2014 (right).</em></p>

> **Check the ok colonies too**
>
> `ok` means that TagLab found the colony in place, not that the outline is perfect. Look through the new map with the fill off (<kbd>Q</kbd>) and correct outlines, then outline the **recruits** (new colonies), which carry-over cannot find.

## 8.6 The comparison table

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/compare_table.png" width="616" alt="The comparison table of 2013 → 2014."><br><em>The comparison table of 2013 → 2014.</em></p>

| Column | Meaning |
|---|---|
| Genet | The colony's lineage number |
| Id1, Id2 | The colony's id in the left and the right map (empty for dead / born) |
| Area1, Area2 | Its area in each map (cm²; or surface area, see *Compare*) |
| Class | Its class |
| Action | Its fate (below) |
| Split\Fuse | *split*: one colony became several; *fuse*: several became one; *none* |

| Fate | Meaning |
|---|---|
| grow / shrink | The area changed by more than 5% |
| same | The area changed by 5% or less |
| dead | No match in the newer map (or set by hand on a matched colony that died in place) |
| born | No match in the older map (a recruit, or a colony missed in the older survey) |

- Fates are always computed in cm² from the current outlines. For a split or fusion the whole group gets one fate.
- **Dark red rows** are *to check*: TagLab could not keep the match by itself (after an edit, a repair or a doubtful carry-over). Look at them and fix the match.
- **Search and filter** (click to open): *Filter* shows only one fate or the rows *To check*; *Compare* switches the areas between **Area** and **Surface Area** (computed in [chapter 7](DEM-surface-area-and-3D-metrics)); *Search Id1 / Id2* finds a colony.
- **Double-click the Action** of a matched colony to set it to *dead* (a colony that died in place: the skeleton is still outlined) or back to its computed fate.
- Click a row to select the colonies on both maps.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/compare_table_dead.png" width="484" alt="The same table filtered on Dead."><br><em>The same table filtered on Dead.</em></p>

### Editing matches by hand

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_manualmatch.png" height="22" alt=""> **Compare ▸ Edit Manual Matches**:

- **Create a match:** SHIFT + click the colony on the left map and its match on the right map (SHIFT + click more colonies for a split or a fusion; SHIFT + click again to unselect one), then <kbd>Space</kbd>.
- **Delete a match:** select its row in the comparison table and press <kbd>Del</kbd>: the colonies become dead and born.

Creating or deleting matches by hand **cannot be undone**: save before you start.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/match_tool.jpg" alt="The Edit matches tool in split screen."><br><em>The Edit matches tool in split screen.</em></p>

## 8.7 Exporting the year-to-year data

****Compare ▸ Export Matches**** writes one CSV per pair of maps, ready for R or a spreadsheet:

| Columns | Meaning |
|---|---|
| `colony` | Stable name of the colony: the map and id of its first region, e.g. `2013:45` |
| `genet` | TagLab's lineage number (can change after edits) |
| `map1, date1, id1, class1, area1_cm2, surf_area1_cm2` | The colony in the first map (surface area empty if not computed) |
| `map2, date2, id2, class2, area2_cm2, surf_area2_cm2` | The same in the second map |
| `fate` | grow / shrink / same / dead / born |
| `split_fuse` | none / split / fuse |
| `change_cm2, change_pct` | Area change; for splits and fusions, the change of the whole group |
| `years` | Time between the two dates, for annual rates |
| `to_check` | TRUE for the dark-red rows |

****Compare ▸ Export Genet Data as CSV**** writes one row per colony per map: `colony, genet, map, date, id, class, area_cm2, surf_area_cm2` (long format, for growth curves over many years). ****Compare ▸ Export Genet Data As Shapes**** draws the outlines of each genet through the years in an SVG file.

**Compare ▸ Clear Comparison Table** deletes the table of the current pair (the regions stay).

## 8.8 SOP: annotating a new year

1. Save a copy of the project (**File ▸ Save As**, with the date in the name).
2. **Project ▸ Add New Map...**: the new orthomosaic and DEM, its date and pixel size.
3. **Project ▸ Alignment Tool**: reference = last year's map, image to align = the new map. Auto Markers, check the table, Preview, Check alignment, Confirm. Save.
4. Split screen: last year left, the new map right.
5. **Compare ▸ Carry Regions Over...**, then review every `check` and `possibly gone` colony (K / Del / Move / Re-fit).
6. Check the `ok` colonies and outline the recruits.
7. In the comparison table, look at *To check*, *Dead* and *Born*; fix the wrong matches.
8. Compute surface areas / DEM metrics on the new map if needed ([chapter 7](DEM-surface-area-and-3D-metrics)).
9. Save; export the data table of the new map and **Compare ▸ Export Matches**.
