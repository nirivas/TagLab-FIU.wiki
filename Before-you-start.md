## 1.1 What TagLab does

TagLab is a program for annotating large images of the reef. You open an **orthomosaic** of a plot (one top-down image stitched from hundreds of photos), outline each colony as a **region**, give it a **class** (its species or category), and TagLab measures it. With the **DEM** of the same survey it also measures surface area, height, volume and rugosity. With two surveys of the same plot it follows each colony through time (growth, shrinkage, death, recruitment, fission and fusion).

Most outlines are not drawn by hand: AI tools draw them from a few clicks (RITM, the *4 clicks* tool, SAM), and a trained network can classify a whole map automatically. You then check and correct the result.

## 1.2 The lab computers

| | Annotation computers | GPU computer |
|---|---|---|
| Processor for AI | CPU only | NVIDIA GPU (CUDA) |
| Use it for | Annotating (RITM, 4 clicks, freehand, editing), points, exports, DEM metrics, the Alignment Tool, Carry Regions Over, exporting training datasets | Training networks (Train Your Network), classifying whole maps, SAM |
| Speed | RITM: about 0.5 s per click. Classifying a 1500 × 1500 px area: about 2 minutes. SAM: very slow. | Training and classification many times faster |

Both run the same TagLab version and open the same project files.

## 1.3 Installing, starting and updating

TagLab is already installed on the lab computers. To install it on a new computer, follow `SETUP_NEW_COMPUTER.md` in the TagLab folder. In short:

1. Install **Python 3.11 (64-bit)** from python.org, with *Add python.exe to PATH* ticked.
2. On https://github.com/nirivas/TagLab-FIU click **Code > Download ZIP** and extract it, for example to `C:\TagLab-FIU`.
3. Double-click **`install_windows.bat`**. It creates TagLab's own Python environment (the `venv` folder), installs the packages (the GPU version of PyTorch when the computer has an NVIDIA card) and downloads the AI models (about 1.4 GB). At the end it asks whether to download SAM (2.5 GB; only useful with an NVIDIA GPU).
4. Start TagLab with **`opentaglab.bat`** (right-click it > Send to > Desktop to make a shortcut).

**Updating.** When a newer lab version is on GitHub, TagLab shows a notice at start. Close TagLab and double-click **`update.bat`**. It replaces only the files that changed (the old ones are kept in `update_backups\`) and never touches your projects, your data, the models or the networks you trained. If it says that the required packages changed, run `install_windows.bat` again.

> **Use the lab version**
>
> The official TagLab (from the CNR-ISTI website) does not have the lab's fixes and tools, and its autosave can close the program. Open lab projects with the lab version.

## 1.4 The files TagLab uses

| File | What it is | Where |
|---|---|---|
| Project (`.json`) | Your work: the maps, every region and point, the labels, the comparison tables | Wherever you save it; keep it next to the images |
| Orthomosaic (`.tif`, `.png`, `.jpg`) | The image of a survey | Your data folder; the project stores its path |
| DEM (`.tif`) | The heights of a survey | Next to the orthomosaic |
| `<project>_autosave.json` | Autosave copy | Next to the project |
| Dictionary (`FDEP.json`, `spongenursery.json`) | A list of labels and colours | TagLab folder |
| `TagLab.log` | The log: errors and results of long operations | TagLab folder (rewritten at every start) |
| `config.json` | TagLab's settings and the list of classifiers | TagLab folder |
| `models\` | The AI models and the trained classifiers (`.net`) | TagLab folder |

The project file contains the **paths** of the images, not the images. If you move or rename the image files, TagLab asks you to locate the first missing one when you open the project; the others in the same folder are then found automatically. Save the project afterwards.

## 1.5 Rules for safe work

1. **Never edit the original orthomosaics or DEMs.** TagLab never changes them: the Alignment Tool writes new files (suffix `_coreg`) and leaves the originals as they are.
2. **One project per plot.** All the surveys of a plot go into the same project, so they can be compared.
3. **Save often** with <kbd>Ctrl</kbd>+<kbd>S</kbd>, and **turn on autosave** (**File ▸ Settings..**, see [section 3.7](Setting-up-a-project#37-saving-and-autosave)).
4. **Don't open the same project on two computers at the same time.** The last save wins and the other person's work is lost.
5. **OneDrive / SharePoint folders:** TagLab saves safely even while OneDrive syncs (the old file stays intact if a save fails), but wait for the sync to finish before opening the project on another computer.
6. **Before big operations** (Carry Regions Over, classification, import of a label map), save the project. They can be undone with <kbd>Ctrl</kbd>+<kbd>Z</kbd>, but a saved copy is the safest undo.
7. **When something goes wrong**, don't close TagLab at once: read the message, then copy `TagLab.log` (it is rewritten at the next start) and send it with a description of what you did.
