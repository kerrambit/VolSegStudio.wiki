# Application as state machine ‐ concept of Regimes

The app works in so-called regimes, which define what kind of actions should be carried out and essentially in what state the app is. 
The regimes' ```useEffect```s are defined in ```Viewer.tsx```. The regimes themselves are in ```RegimeProvider.ts```. 
The first step for any regime, however, is in ```Home.tsx``` where the user can select to process or view a file.

- Processing and staging
  - When the user selects processing, this regime is chosen and contains information about the file to be processed.
  - The corresponding ```useEffect``` begins the processing. If successful, the regime is set to **staging** and contains file information for the file to view (which was created as a new default MVS (```.mvsx```)). Note that this is of type ```FileData```, which is a virtual representation of a file in out app; it contains attributes like path (which can be relative) and, most importantly, the ```content``` attribute with the data itself.

- Staging and viewing
  - If the user selects a file to view directly from ```Home.tsx```, the regime is set to **staging**.
  - The ```useEffect``` for staging loads the file into the viewer, extracts views, and saves the state tree and source URL into the regime context alongside deconstructed assets (defined as ```FileData``` objects with relative paths).
  - The final step is the switch to the **viewing** state. Most editor operations are defined within this state.

- Restoring
  - If the application is in viewing state, and the user exits the Viewer page, we need to store the current workspace to be able to reload it after. The ```restoring``` regime thus defines the same attributes as ```viewing``` regime, but packs also some session-dependent data.
  - In general, when Viewer and Molstar should be inicialized, we first look if we are by any chance in ```restoring``` regime, and if yes, we pass some session data to ```initMolstar``` function to restore the workspace. Alongside this, given ```useEffect``` for ```staging``` regime sets the views and moves into ```viewing``` regime.

- Idling
  - This is an empty initial state, which serves as the default regime.
  - When the viewer editor is cleared, we set regime to ```idling```.

## Example for processing
1. User chooses a file (such as ```.map```) and the regime is set to **processing**.
2. The ```useEffect``` begins: via API, we call a server-side procedure to process the file.
3. The server returns a string array of created local asset file paths (absolute paths).
4. The client proceeds by creating a default ```multiple``` MVS containing an index file (```.mvsj```) with relative paths to the assets. Relative paths can be changed in Settings (e.g., from ```./``` to e.g. ```./volumes/```). 
5. This data (index file and assets) is bundled into an ```.mvsx``` archive and exported into a temporary directory. This approach allows future functionality where a user can choose, for each snapshot, whether to use local files or external URLs.
6. The regime is set to **staging** along with the ```FileData``` object containing the bundled MVS data.
7. In the staging ```useEffect```, data is loaded into the viewer, views are extracted, and local assets are extracted as a ```FileData``` array with the state tree and source URL. The regime is finally set to **viewing**, and the object is populated with all extracted data.
8. If there is no change in the viewer and the user decides to export right away, the saved temporary archive can be used.
9. Otherwise, the local archive and assets are cleared at the end of the session.

## Example for viewing
1. User selects a file to view and the regime is set to **staging**.
2. The file is deconstructed: views are extracted, along with possible asset files, the state tree, and the source URL.
3. The regime is set to **viewing**.