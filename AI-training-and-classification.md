TagLab can learn the lab's classes from maps that are already annotated, then classify new maps automatically. The network is a **DeepLab V3+** semantic segmentation model: it gives every pixel a class, and TagLab turns the classified pixels into regions. The result is a first draft: it always needs checking and correcting with the tools of [chapter 4](Annotating-regions).

| Step | Where | Computer |
|---|---|---|
| 1. Export a training dataset from annotated maps | **Train ▸ Export New Training Dataset** | Any |
| 2. Train a network on the dataset | **Train ▸ Train Your Network** | GPU computer |
| 3. Classify a map, check and correct the regions | Toolbar <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_auto.png" height="22" alt=""> (<kbd>0</kbd>), or `batch_processing.py` | GPU computer (a CPU works for small areas) |

> **Sample data**
>
> The screenshots use the official VOS sample and a 2-epoch training on a few tiles, run only to show the windows. Its scores are meaningless (a real training runs for many epochs on the GPU computer).

## 9.1 Exporting a training dataset

The dataset is a folder of image **tiles** cut from the map, each with a **label image** in which every annotated pixel has the colour of its class and everything else is black (*Background*).

1. Open the annotated map. Annotate the area completely: every colony of the classes to learn must be outlined, or the network learns it as background.
2. Optionally set the working area to the annotated part.
3. **Train ▸ Export New Training Dataset** and fill in the window (below).
4. **Merge classes...** if needed ([9.2](#92-merging-classes-on-export)), then **Export**. A message gives the folder and the number of classes, and the dataset folder gets a `classes.json` that lists them.
5. Save the project (the merges and any new labels are saved with it).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/export_dataset.png" width="581" alt="Export New Training Dataset."><br><em>Export New Training Dataset.</em></p>

| Field | Meaning |
|---|---|
| Dataset folder | A new, empty folder for the dataset |
| Area to export | The part of the map (the working area by default); the button draws it on the map |
| Tile name prefix | Start of the tile names (the map name) |
| Dataset split | How the area is divided into training (70%), validation (15%) and test (15%) parts, below |
| Target pixel size | Pixel size (mm) of the tiles; the map is resampled to it. Keep the same value for all the datasets of a network |
| Data format | *Tiles* for Train Your Network; *COCO* or *YOLO-v5* for other programs |
| Classes | How many classes are exported, after merges |

**Dataset split:**

- *Uniform (vertical)*: training is the top 70% of the area, then a band for validation and one for test.
- *Uniform (horizontal)*: the same from left to right.
- *Biologically-inspired*: TagLab searches for validation and test areas whose class composition is closest to the whole area, so rare classes are represented in all three parts. Best for maps where the classes are not spread evenly.

> **Black classes**
>
> Black is the Background colour of the label images. A class drawn in black (FDEP's *Sand*) would be confused with it: TagLab warns about it. Give such a class another colour (Labels Dictionary Editor) or merge it into another class before exporting.

## 9.2 Merging classes on export

**Merge classes...** gives each class an *Export as* name. Classes with the same name become one class in the tiles, for example *Vase (Boat)* and *Vase (Scuba)* → *Vase*: the network cannot tell how a sponge was planted, but the project keeps both classes for the CSVs and the year-to-year tracking.

- **Drop the (…) part of the names** does this for all the classes at once.
- *Background* leaves a class out (its pixels become black).
- A new name gets its own colour (the average of its classes, or click the colour to choose one); it must not be black or used by another label.
- The merges are saved with the project and reused at the next export. The new names are added to the project's labels.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/merge_classes.png" width="704" alt="Merge Classes: the two Montipora classes of the sample exported as one class, &quot;Montipora&quot;."><br><em>Merge Classes: the two Montipora classes of the sample exported as one class, "Montipora".</em></p>

## 9.3 Training a network (GPU computer)

**Train ▸ Train Your Network**:

1. **Network name:** short and clear, for example `nursery_sponges_2026`. It becomes `models\<name>.net`.
2. **Dataset folder** (`...`): the exported folder. The classes and their share of the pixels are listed (from the dataset's `classes.json`). Untick a class to train without it (it is added to the background).
3. Set the parameters (below) and press **Train**. A progress bar shows the epochs; training takes from minutes to hours.
4. The **results** window opens at the end ([9.4](#94-reading-the-training-results)). **Confirm** adds the network to the list of classifiers; **Cancel** leaves it out (its file stays in `models\`).

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/train_your_network.png" width="748" alt="Train Your Network, with the classes read from the dataset&#x27;s classes.json."><br><em>Train Your Network, with the classes read from the dataset's classes.json.</em></p>

| Parameter | Meaning | Suggested |
|---|---|---|
| Training | *Preset 1*: small adjustments to all the weights. *Preset 2*: the last layer first, then the decoder, then everything (epochs per stage); helps against overfitting on small datasets | Preset 1 |
| Optimizer | Adam, or QHAdam (a variant) | Adam |
| Number of epochs | How many times the network sees every training tile | 50–100 |
| Learning rate | Size of each adjustment (Preset 1 only) | 0.00005 |
| L2 regularization | Penalty on large weights, against overfitting | 0.0005 |
| Batch size | Tiles processed together; limited by the GPU memory | 8 (GPU), 4 (CPU) |
| Ignore unannotated pixels | Leaves black pixels out of the training instead of learning them as Background. Only for datasets where everything (sand, rubble, hard substrate…) is annotated, so the black pixels are just colonies that were missed | Off |

## 9.4 Reading the training results

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/training_results.png" width="686" alt="The results window of the 2-epoch example (its scores are meaningless)."><br><em>The results window of the 2-epoch example (its scores are meaningless).</em></p>

- **Test Results** are measured on the *test* part of the dataset, which the training never used.
  - **Accuracy:** the fraction of pixels classified correctly. It is misleading when one class (often the background) covers most pixels.
  - **IoU per class** (intersection over union): the overlap between the predicted and the true pixels of a class, 0 to 1. **mIoU** is their mean over the classes (Background excluded): the main score. Training keeps the network of the epoch with the best mIoU on the validation part.
  - **Display Confusion Matrix** shows which classes are mistaken for which.
- **Training Graphs:** the training loss (and the validation loss, computed every 2 epochs and at the end) should go down. A validation loss that rises while the training loss keeps falling means *overfitting*: the network memorises the training tiles.
- **Predictions:** *Select* a test tile to see it with its true labels and the network's prediction.
- As a rule of thumb, a class IoU above 0.7 gives good drafts, 0.5–0.7 usable drafts that need correcting, below 0.5 a class that needs more or better examples.

**Discarding a test network:** press **Cancel** in the results window, then delete `models\<name>.net` (about 230 MB). If it was confirmed, also delete its entry (from `{"Classifier Name": "<name>"` to the closing `}`) in `config.json`, with TagLab closed. Make a copy of `config.json` first.

## 9.5 Classifying a map

Toolbar <img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/icon_auto.png" height="22" alt=""> (<kbd>0</kbd>) opens the classifier window.

1. **Classifier:** choose the network. Its file, classes and *training scale* (pixel size) are shown; the map is resampled to that pixel size.
2. **Check it on a small area first:** click the area button, drag a square on the map, then **Preview**. The right pane shows the classes found.
3. Adjust **Prediction threshold** (a pixel gets a class only when the network is at least that sure; higher = fewer, surer pixels) and **Transparency**. *Auto color* and *Auto contrast* correct the colours of a map that is much darker or bluer than the training maps.
4. **Apply** classifies the **working area** (or the whole map without one) in the background, with a progress window and Cancel. If some classes are not labels of the project, TagLab asks to add them.
5. The regions are added to the map as one undo step. Check and correct them, and outline what was missed.

<table><tr><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/classifier_window.photo.jpg" width="430" alt="The classifier window with a preview area chosen."><br><em>The classifier window with a preview area chosen.</em></td><td width="50%" valign="top" align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/classifier_preview.photo.jpg" width="430" alt="After Preview: the Pocillopora colonies found (pink)."><br><em>After Preview: the Pocillopora colonies found (pink).</em></td></tr></table>

- **Speed:** the normal (fast) mode is about 8 times quicker than the old method, with the same result on 99.5% of the pixels. On an annotation computer a 1500 × 1500 px area takes about 2 minutes; whole maps belong on the GPU computer. **Maximum quality** uses the old 9-pass method (much slower).
- **Classifiers:** the networks listed are those in `config.json`. A network trained with this version carries its class colours, so it can be applied to any project.

### Classifying many maps: batch_processing.py

On the GPU computer, in a command window opened in the TagLab folder (use `venv\Scripts\python.exe` instead of `python` when TagLab has its own environment):

```
python batch_processing.py --projects_folder D:\Plots --classifier_name "Pocillopora" --output_folder D:\Classified
```

It classifies every map of every project (`.json`) in the projects folder, inside each project's working area, and saves the classified projects in the output folder (the originals are not changed). `--classifier_name` is the name shown in the classifier window. Options: `--autocolor`, `--autolevels`, `--quality` (maximum quality), `--batch-size N`, `--output-label-maps 0|1|2` (no label images / the working area / the whole map).

## 9.6 Good practice for training data

- **More examples beat more epochs.** Each class should have dozens of colonies over several maps, light conditions and years.
- **Annotate completely** inside the exported area: a colony left out is taught as background.
- **Merge classes the network can't see apart** in the image ([9.2](#92-merging-classes-on-export)); keep them apart in the project.
- **Keep a test set** that the network never saw (the test split, or a separate map), and compare networks on it.
- **Keep the pixel size** the same for all datasets of one network.
- Write down the dataset, parameters and scores of each network you keep (lab log).
