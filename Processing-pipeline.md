# Processing pipeline

## Loading of assets

New assets to process are edited via `Add local asset` button at `Scene Manager - Assets` sidebar. The application will show a dialogue window where the user can choose a file to be loaded into the app. When the file is chosen, the loading begins behind the scenes; a loader is shown. After the file is loaded, the user can change the name of the asset and choose one of the categories of the asset.

### Asset category
* `Volume`
* `Segmentation`
* `Structure`
* `Annotation`
* `Other`

Categories `Volume`, `Segmentation`, `Structure` and `Annotation` have their respective default folders (`/volumes`, `/segmentations`, `/structures` and `/annotations`) in the _asset filesystem structure_ (asset filesystem structure is a term used to describe the relative paths in the final MVSX archive). `Other` category describes assets which are neither volumes nor segmentations, and it is possible to choose the relative path yourself.

Note that the user can choose multiple files to add to the app at the same time. In this case, the user loses the ability to change the name of the asset and can choose only one category for all assets.

As for loading, the user has a checkbox available to decide if asset(s) will be loaded in the background (note this option is switched on when file sizes exceed a certain limit (like 500MB)). If file(s) are loaded in the background, the dialogue is closed right away, and the user can await a notification that assets were loaded and can process them more (meaning, change the name, category etc.)

#### File streaming
The idea is: do we need to load the whole file at the beginning? Cannot we stream the data into the viewer as needed, lazily? In this case, we could have a special type of asset, which would work as a source of streaming data somewhere on the disk. However, this feature must still be decided.

### Previewer-like quality preprocessing
When given assets that can be preprocessed, preprocessing begins when the asset reaches the given size threshold (like 150MB). The setting is the `nearest` downsampling algorithm to reduce the size as much as possible (so-called previewer quality). This is carried out in the background; you can view it using the `Processing` window. If you want to use an asset which is currently being processed into previewer quality, in the `View Builder, you might be able to do so if the asset does not require processing; we can show the raw, unprocessed asset. However, if not, the assets cannot be used, and a warning is shown.

## Export

When you want to export the scene, you can set up the final processing parameters both for volumes and segmentations and can also choose the bundling method. If the chosen settings is available, processing is ommited, otherwise new processed assets are then bundled and exported.
