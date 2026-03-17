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
## Process flows
### Loading a SAR scene
Upon start up of the app, the user will be asked to choose a folder containing the necessary files for the SAR scene. Once the user picks the file the following steps are taken in the program.
```
Load image and supporting files (load_rcm_product())
↓
Scale to required size (currently 200m) (scale_hh_hv())
↓
Build land masks
↓
Normalize and prepare images - gives geocords and histogram for contrast in addition to the images
↓
Build tiepoint grid interpolator if in sensor geometry (no transformer unlike earth geometry so use interpolation for lat/lon coords)
↓
Create colour composites (HH, HH, HV) and (HH, HV, HV) (layer_imagery())
↓
Load prediction - will be expanded upon below
```
### Load and run prediction model
Running the prediction model 
```
Retrieve model from model folder
↓
Run prediction model
- Min-max normalize HH, HV stack using only valid pixels
- Create tensor from numpy array
- Forward model committee - run an ensemble of segmentation models by averaging logits
- Fill in land mask and nan values as while (255, 255, 255)
- Generate boundaries (first convert to grayscale)
↓
Load existing annotation - Look for same folder name as chosen scene in 'Custom_Annotation' folder
```
# Functions Deep Dive
This section will explain some of the functions on a lower level to help users understand the logic behind the app.

## Handling SAR Scenes
The required files for the app is a `.img` or `.tif` file for the image and a `.xml` for associated metadata. The key information found in the `.xml` file are namely:
```
productId
sampledPixelSpacing
sampledLineSpacing
geolocationGrid
  imageTiePoint
    imageCoordinate
      line
      pixel
    geodeticCoordinate
      latitude
      longitude
``` 

Ensure that the `.img` or `.tif` file has two bands (HH and HV)

### Scaling earth/sensor geometry

### Geo coords

### Land masks for earth and sensor geometries

## View Related Functions

### Refreshing view

### Contrast and brightness implementation

## Annotation Related Functions

### Drawing polygons 
(how these are stored and used later in annotate)

### Local unsupervised segmentation (running, flood fill, boundaries)

### Left click and double left click

### Undo and redo