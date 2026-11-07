Points are single annotated pixels, as in a point-count survey. Each point has a class (Empty when new) and can have a note. Points are used for percent-cover estimates and to make training data for CoralNet ([chapter 10](CoralNet)).

> **Points have no undo**
>
> No point operation can be undone with <kbd>Ctrl</kbd>+<kbd>Z</kbd>. Save the project before you sample, label or import points.

## 5.1 Placing points by hand

<img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_point.png" height="22" alt=""> *Place annotation point*: SHIFT + click on the map adds a point (class Empty). Then:

- **Select** points like regions with the Pan tool (click, SHIFT + click, SHIFT + drag).
- **Give a class:** select the points, click the class in the Labels panel and press <kbd>A</kbd>, or double-click the class.
- **Delete:** select and press <kbd>Del</kbd>.
- The Data table lists the points (the *Regions* and *Points* boxes above it choose what it shows) and the Labels panel counts them (#P).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/tool_point.jpg" width="616" alt="Placing points: each point is drawn in the colour of its class."><br><em>Placing points: each point is drawn in the colour of its class.</em></p>

## 5.2 Sampling points on a map

**Points ▸ Sample Points On This Map** places points automatically, inside one or more *sampling areas*:

1. Choose where the sampling areas go:
    - **Add a single sampling area:** click the selection button, then click or drag on the map to place it (or type its top and left corner in pixels).
    - **Sampling the Working Area with multiple random areas:** a number of areas placed at random inside the working area.
    - **Sampling a transect with multiple sampling areas:** click the line button, SHIFT + click the two ends of the transect, then choose the number of areas and *Equi-spaced* or *Random*.
2. Set the sampling area itself: **Method** (*Grid*: a regular grid; *Random*; *Stratified*: one random point in each cell of a grid), **# Points**, an **Offset** (a margin left free inside the area) and the **Width** and **Height** of the area (in px or cm).
3. **Generate.** The points are added as Empty; the sampling areas are drawn on the map (layer *Sampling areas*).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/sampling_settings.png" width="704" alt="Sample Points On This Map."><br><em>Sample Points On This Map.</em></p>

## 5.3 Labelling points from the regions

When the map is already outlined, **Points ▸ Label Points from Regions...** gives each point the class of the region under it, and adds new points inside the regions so that every class has enough training points for CoralNet. It works on the active map, inside the working area if one is set.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/points_from_regions.png" width="660" alt="Label Points from Regions."><br><em>Label Points from Regions.</em></p>

| Option | Meaning |
|---|---|
| Give the points already on the map the class of the region under them | Labels existing points (for example from Sample Points) |
| Only the points still Empty | Keeps the classes given by hand or imported from CoralNet |
| Add a point in every region without one, then more until every class has at least *N* points | New points, spread over the regions of each class by area (default 20) |
| Edge distance (default 2 mm) | A point closer than this to another class, or to an area without regions, stays Empty and is not exported: its label is uncertain. New points keep this distance from edges and twice it from each other |
| Points on no region | Leave them Empty, or give them a class (for example Sand, when the sand is not outlined) |

Where regions overlap, the smaller one wins (for example a sponge drawn on a sand region without a hole). Before anything changes, a summary shows what will happen; **Yes** applies it. Running it again with the same options gives the same points.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/points_from_regions_question.png" width="430" alt="The summary shown before the points are changed."><br><em>The summary shown before the points are changed.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/points_on_map.jpg" width="430" alt="The points added inside the regions (fill turned off with Q)."><br><em>The points added inside the regions (fill turned off with Q).</em></td></tr></table>

## 5.4 Importing points

- **Points ▸ Import CoralNet Point Annotations**: a CoralNet annotation CSV (for example the confirmed annotations or the machine suggestions of a source), with at least the columns Name, Row and Column. Points on the tiles exported by TagLab are put back at their place on the map. Classes not in the project are added to the labels (give them a colour in the Labels Dictionary Editor). CoralNet's machine suggestions and confidences appear in the *AI Suggestions* tab of the Info panel.
- **Points ▸ Import Viscore Point Annotations**: a Viscore points CSV; the window asks for the scale.
- **Points ▸ Export CoralNet Point Annotations**: all the points of the map (or of the working area) as one CoralNet CSV.

For training a CoralNet source with your regions, see [chapter 10](CoralNet).
