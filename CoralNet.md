[CoralNet](https://coralnet.ucsd.edu) classifies **points** on reef photos with a network trained on point annotations. TagLab can turn the lab's region annotations into CoralNet training data, and can bring CoralNet's predictions back as points.

## 10.1 Training a CoralNet source with your regions

1. **Points:** **Points ▸ Sample Points On This Map** (optional, [section 5.2](Points#52-sampling-points-on-a-map)), then **Points ▸ Label Points from Regions...** ([section 5.3](Points#53-labelling-points-from-the-regions)). Every class gets at least the number of points you choose, away from the edges. Save the project.
2. **Export:** **Points ▸ Export Tiled Data for CoralNet** (below).
3. **Upload** to a CoralNet source whose label set has your codes: on the CoralNet website (upload the tiles, then the annotation CSV), or with the CoralNet Toolbox ([10.2](#102-the-coralnet-toolbox)). **Try it on a test source first.**

**Export Tiled Data for CoralNet** cuts the map (or the working area) into tiles and writes:

- `tiles\`: the tiles that contain points (JPEG, quality 95);
- `coralnet_annotations.csv`: one row per point with a class, columns *Name, Row, Column, Label*, as CoralNet's annotation upload expects (Empty points are left out, and each point is in exactly one tile);
- `label_codes.csv`: each class, its CoralNet code and its number of points.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/export_coralnet.png" width="616" alt="Export Tiled Data for CoralNet."><br><em>Export Tiled Data for CoralNet.</em></p>

- **Output Directory:** where the export folder is created.
- **Tile Size:** the side of the tiles in pixels (224–8000, default 2048). CoralNet accepts images up to 8000 px.
- **CoralNet code:** the short code of each class in your CoralNet source's label set (for example `PAST` for *Porites astreoides*, if that is the code in your source). The codes are saved with the project and filled in the next time.

## 10.2 The CoralNet Toolbox

**Points ▸ Open CoralNet-Toolbox...** talks to CoralNet directly. Type your CoralNet **Username** and **Password** yourself and press **Authenticate**: the source list shows the sources you can use.

- **Upload Training Data...** (after Authenticate): choose a folder made by Export Tiled Data for CoralNet. It checks the folder, lists the codes, and asks before uploading the tiles and then the annotations to **Source ID 1**. Point annotations already on those images in the source are replaced.
- **Apply** (predictions): tiles the map, uploads the tiles to Source ID 1, asks the classifier of **Source ID 2** to classify the points, maps the CoralNet labels to TagLab classes (*Label Mapping*, which can be saved and loaded with Export / Import Mapping) and imports the result as points with machine suggestions (Info panel, *AI Suggestions*). Set both Source IDs with **Set Source IDs** first.

<p align="center"><img src="https://raw.githubusercontent.com/nirivas/TagLab-FIU/main/docs/wiki/coralnet_toolbox.png" width="616" alt="The CoralNet Toolbox before signing in."><br><em>The CoralNet Toolbox before signing in.</em></p>

> **Your CoralNet account**
>
> Only type your CoralNet password into the Toolbox yourself; never write it in a file or a message. Uploads go to the CoralNet source you choose and can replace its annotations: check the Source ID twice.
