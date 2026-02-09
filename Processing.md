# Processing

1. Via API, we call a server-side procedure to process the volume file, such as ```.map```.
2. Server returns to the client a string array of created local asset file paths (absolute).
3. Client proceeds with creating a default ```single``` MVS containing an index file (```.mvsj```) with relative paths to the assets (relative paths can be changed in Settings from ```./``` to something like ```./volumes/```). This MVS is loaded directly into the viewer. And possibly, MVS is then bundled in ```.mvsx``` archive and exported into the temporary directory alongside the local assets. This approach also allows future functionality for the user to choose for each snapshot to choose from local files for example.
4. If there is no change and the user decides to export data right away, the saved archive is used.
5. Otherwise, the local archive and assets are cleared after the end of the session (in the future, we can think about another approach).

