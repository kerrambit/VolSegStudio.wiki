# Views logic

1. Open ```single``` state tree
    - Convert it automatically to the ```multiple``` state tree, leave the camera empty if no camera node was defined.
    - Load state tree into context.
    - Load the current (and only) root into the viewer, display the `NewViewCreatorCard`.
    - If there is a change, then override the existing root with applied changes automatically and create ```multiple``` state tree ouf of it, resulting in one snapshot at this moment.


2. Open ```multiple``` state tree
    - Load state tree into context.
    - Load the primal (the first one) snapshot into the viewer, display a list of `ViewCard` for every snapshot there is.
    - Selection of the snapshot (view) is possible by different means (using the custom `ViewCard` UI interface or using the default Molstar UI).
    - If there is a change (to the current selected view), apply these changes to the copy of the current snapshot (view).
    - Based on the user's action, either modify the concrete view in the state tree by overriding it, or push it to the state tree snapshots' list.