## 12.1 When something goes wrong

1. **Read the message.** In the lab version an error does not close TagLab: a window says *An error occurred*, and the details go to `TagLab.log`.
2. **Save your work under a new name** (**File ▸ Save As**) before going on.
3. **Copy `TagLab.log`** (in the TagLab folder) somewhere safe: it is rewritten every time TagLab starts.
4. Write down what you did just before the error, and send both to the lab member in charge of TagLab.

## 12.2 Common problems

| Problem or message | What to do |
|---|---|
| TagLab closes at start without a message | Double-click `opentaglab.bat` and read the black window. Run `update.bat`, then `install_windows.bat` again |
| A message at start says a newer version is available | Close TagLab and run `update.bat` |
| *Locate the image* when opening a project | The images were moved or renamed: point to the first one; the others in the same folder are found. Save the project |
| RITM or 4 clicks is slow, or runs out of memory | Zoom in: the tools work on the visible area |
| The outline of RITM keeps jumping | <kbd>Esc</kbd>, zoom closer, start with a point well inside the colony |
| A tool does nothing when you click | Hold SHIFT: tools act only on SHIFT + click. A plain drag pans |
| *This map is not georeferenced* | The map is not a GeoTIFF with coordinates: georeference it with **Project ▸ Georeference Map...** ([section 6.5](Checking-and-exporting#65-working-with-arcgis-pro)), from a file georeferenced in ArcGIS Pro or from typed coordinates |
| The GeoPackage *can't be replaced: it is open in another program* | ArcGIS Pro or QGIS has it open: remove its layers from the map, or export to another file name |
| The ArcGIS toolbox says TagLab's Python was not found | Install TagLab on that computer (`install_windows.bat`), or choose `venv\Scripts\python.exe` of the TagLab folder in the tool's *TagLab Python* parameter (Advanced) |
| *DEM not found* | Add the DEM to the map in the Maps Editor (Depth Image) |
| Areas are clearly wrong | Check the pixel size of the map (Maps Editor, Ruler) |
| *rows of the comparison tables ... were repaired* when opening | Look at the dark-red rows (filter *To check*), fix them, save |
| The autosave cannot write its file | The folder is read-only or locked (OneDrive): TagLab keeps trying; check the folder, save by hand |
| Train Your Network lists only Background | The dataset has no `classes.json` and its colours don't match the project's labels: export the dataset again with this version |
| *damaged or incomplete* base network, or a model seems broken | `download_models.bat --check` lists every model as present, MISSING or INCOMPLETE; `download_models.bat` re-downloads the incomplete ones |
| *The label X is missing* when classifying | The classifier is older than this version: load the dictionary it was trained with |

## 12.3 Keeping TagLab up to date

- `update.bat` updates TagLab from the lab's GitHub repository (`nirivas/TagLab-FIU`). It backs up every replaced file in `update_backups\` and never touches projects, data, models, `config.json` or trained networks.
- After an update that changes the required packages, run `install_windows.bat` again.
- `CHANGES.md` lists what the lab version changes; this guide is in `docs\`.
