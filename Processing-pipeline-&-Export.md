# Processing pipeline & Export

## Loading of assets

New assets to process are edited via `Add local asset` button at `Scene Manager - Assets` sidebar. The application will show a dialogue window where the user can choose a file to be loaded into the app. When the file is chosen, the loading begins behind the scenes; a loader is shown. After the file is loaded, the user can change the name of the asset and choose one of the categories of the asset.

Also, in the background, the file is not just loaded into RAM (into the app context so the user can work with it), but the app also creates a copy of the file in the folder `Processing/<Project GUID>`. It works like this: in this folder, we have a special file, `fileMappings.json`, which holds, for each asset ID, a file path where the given asset sits on the disk. If the asset file size is small, the file is copied to the folder. In case the file is bigger (size greater than 500MB), we just copy the original file path. This file is important later on in the pipeline. But now back to asset categories:

### Asset category
* `Volume`
* `Segmentation`
* `Structure`
* `Annotation`
* `Other`

Categories `Volume`, `Segmentation`, `Structure` and `Annotation` have their respective default folders (`/volumes`, `/segmentations`, `/structures` and `/annotations`) in the _asset filesystem structure_ (asset filesystem structure is a term used to describe the relative paths in the final MVSX archive). `Other` category describes assets which are neither volumes nor segmentations, and it is possible to choose the relative path yourself (up to three levels, e.g. `a/b/c`).

Note that the user can choose multiple files to add at the same time. In this case, the user loses the ability to change the name of the individual asset and can choose only one category for all assets.

As for loading, the user has a checkbox available to decide if asset(s) will be loaded in the background (note this option is switched on when file sizes exceed a certain limit (like 500MB)). If file(s) are loaded in the background, the dialogue is closed right away, and the user can await a notification that assets were loaded and can use them (meaning, change the name, category, use them in views etc.)

#### File streaming
The idea is: do we need to load the whole file at the beginning? Cannot we stream the data into the viewer as needed, lazily? In this case, we could have a special type of asset, which would work as a source of streaming data somewhere on the disk. However, this feature must still be decided.

### Some assets require  processing
Assets, whose format is not possible to show inside the Mol* viewer have to be converted first (note only extensions supported by `volsegtools` can be converted). Such assets have the property `requireProcessing`, which defines into which format they are converted to, and if any downsampling is used in the conversion.

### Channels
Even when input of processing is only one file, it can occur that more files within one resolution are returned as output. This happens because of different channels inside input are separated by `volsegtools`. If this happen, all channels in the chosen resolution are loaded. The names of the output files, which usually just copy the input file name, are appended by `channel_{N}` appendix. If it is not possible to parse the channel number, random appendix is generated in the form `channel_{RANDOM_UUID}`.

### Previewer-like quality preprocessing
When an asset is loaded, we have two options to do: process files right now or postpone processing until the end before exporting. The default way is the latter, but can be changed in `Settings - Processing` - `General pipeline`. If the user wants to process file(s) *right after loading*, the `Processing properties` dialogue will be shown, where the file paths are prefilled with their respective types (`Volume`/`Segmentation`) and the settings for processing are taken from the `Settings` - `Processing` - `Formats`. When processing starts, no assets are available before the processed variants are shown in the `Assets Tree`.

In the default case, the step of manual processing is skipped altogether. What we do in this case is following: we leverage preprocessing functionalities by downsampling the asset to previewer quality to reduce the complexity of the object. Whether we choose to downsample the asset is determined by a few factors: firstly, the asset size must reach the given threshold (50MB), and the asset must _offer_ processing. In the special case when the asset _requires_ preprocessing into a different format so it can be displayed in the viewer, this conversion is run automatically, no matter the size, along with possible downsampling. The decision of how an asset which requires processing will be automatically converted and downsampled can be set in `Settings` as a category for the given file extension (stored alongside the project).

The downsampling itself is carried out with the `nearest` downsampling algorithm to reduce the size as much as possible. This operation is carried out in the background; you can view it using the `Processing` window. In the background, the original asset stays as it was loaded but references currently running processing tied to it and, after that, also references these previewer-quality assets. Previewer-quality assets are `hidden`, which means they are not normally shown in the `Assets` tree. If you want to use an asset which is currently being processed, in the `View Builder`, you might be able to do so if the asset does not require processing. Otherwise, in the `AssetBuilderCard`, a badge is shown stating that the asset is being processed into previewer-quality. This component displays a combobox where the user can select which quality they want to see in the viewer (`High (Original)` or `Preview`).

## Export

To export the scene, the user clicks the `Edit` - `Export...` menu item. The special `Export dialogue` is opened. It is prefilled with all asset file paths currently in the views. Here comes the need for the aforementioned file path mappings, because for processing, we went to use the original files (we gather used assets IDs, and then have a look at our mapping file to see the original paths to assets). The user can set up the final processing parameters both for volumes and segmentations (the files for the export are automatically filled using the aforementioned `AssetType`s) and can also choose the bundling method. Then, the processing starts. `Processing` window is opened automatically. After processing, the user can select the file location, and the export is done.

When the project is closed, we should clear the `Processing/<Project GUID>` folder of copied assets.
