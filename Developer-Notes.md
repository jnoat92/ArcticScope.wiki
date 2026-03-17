# Overview of app implementation
This section will explain the folder structure and the process flow of various elements of the app such as loading in images, running model prediction, and drawing annotations.

For more details please refer to the comments in the code.

## Folder Structure
```
├───app
│   ├───state.py
│   └───visualizer.py
├───core
│   ├───contrast_handler.py
│   ├───io.py
│   ├───overlay.py
│   ├───parallel_handler.py
│   ├───render.py
│   ├───segmentation.py
│   └───utils.py
├───icons
│   ├───polygon.png
│   ├───rectangle.png
│   ├───redo.png
│   └───undo.png
├───landmask
│   ├───StatCan_ocean.dbf
│   ├───StatCan_ocean.prj
│   ├───StatCan_ocean.shp
│   └───StatCan_ocean.shx
├───model
│   ├───DL
│   │   └───unet
│   │       ├───__init__.py
│   │       ├───unet_model.py
│   │       └───unet_parts.py
│   ├───model_helper.py
│   └───Unet_model_12_.pt <-- Can be changed by user
├───ui
│   ├───annotation.py
│   ├───evaluation.py
│   └───minimap.py
├───ArcticScope_User_Manual.pdf
├───create_executable.bat
├───main.py
├───README.md
└───requirements.txt
```