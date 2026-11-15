**The FIU Coral Reef Fisheries lab's guide to TagLab**, for the lab's version of TagLab (based on TagLab 2026.4.1).

How to set up a project, outline and classify colonies, measure them, follow them from one survey to the next, and train and use classifiers. New lab members: read the first four pages of the guide ([Before you start](Before-you-start), [The TagLab window](The-TagLab-window), [Setting up a project](Setting-up-a-project), [Annotating regions](Annotating-regions)) before the first annotation session. All the pages are listed on the right.

- **The same guide as PDF files:** [Guide for new lab members](https://github.com/nirivas/TagLab-FIU/blob/main/docs/TagLab_FIU_Guide.pdf) · [Quick reference](https://github.com/nirivas/TagLab-FIU/blob/main/docs/TagLab_FIU_Quick_Reference.pdf)
- **Installing TagLab on a computer:** [SETUP_NEW_COMPUTER.md](https://github.com/nirivas/TagLab-FIU/blob/main/SETUP_NEW_COMPUTER.md)
- **What the lab version changes:** [CHANGES.md](https://github.com/nirivas/TagLab-FIU/blob/main/CHANGES.md)

## Purpose

This guide explains how the lab uses TagLab to outline and classify colonies on reef orthomosaics, measure them (area, surface area, DEM metrics), follow them from one survey to the next, train and apply AI classifiers, and prepare CoralNet training data. It is written for new lab members: read chapters 1 to 4 before your first annotation session, and the other chapters when you need them. People who already annotate can use the [Quick reference](Quick-reference) instead.

## Scope

- **Software:** the lab's version of TagLab, from the GitHub repository `nirivas/TagLab-FIU`. It is the official TagLab 2026.4.1 plus the lab's changes (listed in `CHANGES.md` in the TagLab folder). Menus and buttons in this guide are those of that version; the official TagLab and its online manual differ in places.
- **Data:** the lab's plots (Culebra year-to-year plots, PEV plots with an orthomosaic and a DEM, the sponge nursery).
- **Not covered:** making the orthomosaics and DEMs (Metashape, Viscore), and the statistics done afterwards in R.

## Responsibilities

| Who | Does |
|---|---|
| Annotator | Annotates maps following this guide, saves often, keeps the project and its images together, reports problems with `TagLab.log`. |
| Project lead for a plot | Sets up the project (maps, pixel size, dictionary, working area), checks the annotations, runs the year-to-year comparison and the exports. |
| Lab member in charge of TagLab | Keeps TagLab up to date on the lab computers, trains the classifiers on the GPU computer, updates this guide. |

## Conventions

- Menu commands are written like this: **File ▸ Save Project**.
- Keys are written like this: <kbd>Ctrl</kbd>+<kbd>S</kbd>. **SHIFT + click** means: hold SHIFT and click with the left mouse button (LMB). **SHIFT + right click** uses the right button (RMB).
- Toolbar buttons are shown with their icon, for example <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_ritm.png" height="22" alt=""> *Positive/negative clicks segmentation*.
- The keys given are the defaults. Every key can be changed (**File ▸ Keyboard and Mouse Shortcuts...**); if a lab computer has different keys, the menus and the Help window show them.

> **About the screenshots**
>
> The screenshots were taken from TagLab itself, on the sample projects that come with TagLab (CC BY-NC-SA 4.0: orthoimages acquired and annotated by the Stuart Sandin Lab, Scripps Institution of Oceanography; the DEM sample courtesy of the Moorea Island Digital Ecosystem Avatar project). Their labels are Pacific corals (*Pocillopora*, *Montipora*, *Porites*). The lab's own dictionaries (FDEP, sponge nursery) work in exactly the same way.

## Revision history

| Version | Date | Changes |
|---|---|---|
| 1.0 | November 2026 | First version, for the FIU lab version of TagLab (based on 2026.4.1, with the lab changes up to November 2026). |
| 1.1 | November 2026 | Working with ArcGIS Pro ([section 6.5](Checking-and-exporting#65-working-with-arcgis-pro)): georeferencing maps in TagLab, the GeoPackage export and the ArcGIS Pro toolbox. |
