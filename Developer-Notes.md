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

***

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
Notable external functions/libraries:
- `calculate_default_transform()`, `Resampling`, and `reproject()` from `rasterio.warp`.
- `Affine` from `rasterio.transform`
- `CRS` from `rasterio.crs`
- `Transformer` from `pyproj`

The process to handle earth geometry and sensor geometry is different so two separate functions were created.
#### For earth geometry
`scale_hh_hv_earth_geometry(rcm_data, target_spacing_m) -> dict`

1. **Calculate the target transform and shape**
```
dst_transform, dst_width, dst_height = calculate_default_transform(
        rcm_data["src_crs"],
        rcm_data["src_crs"],
        rcm_data["hh"].shape[1],    # cols,
        rcm_data["hh"].shape[0],    # rows,
        *rcm_data["src_bounds"],
        resolution=target_spacing_m
)
```
Note: Using "hh" as both "hh" and "hv" have the same shape.

2. **Resample HH and HV**
```
reproject(
        source=rcm_data["hh"],
        destination=hh_200m,
        src_transform=rcm_data["src_transform"],
        src_crs=rcm_data["src_crs"],
        dst_transform=dst_transform,
        dst_crs=rcm_data["src_crs"],
        resampling=Resampling.average,
        src_nodata=rcm_data["nodata_hh"],
        dst_nodata=np.nan
)
```
Note: hh_200m is allocated based on `dst_height` and `dst_weight`.

For HV the inputs are the same except for the source and src_nodata which would be `rcm_data["hv"]` and 'rcm_data["nodata_hv"] respectively.

3. **Create a transformer for geocoding**

This transformer will be used to calculate the latitude and longitude on mouse hover over the canvas in the app

#### Sensor Geometry
`scale_hh_hv_sensor_geometry(rcm_data, target_spacing_m, range_spacing_m_key, azimuth_spacing_m_key) -> dict`

1. **Set up inputs for reprojection**

Use range spacing, azimuth spacing, and target spacing to retrieve the destination width and height. Also create affine transforms for the source and destination. Treat the sensor grid as a planar metric grid (not Earth), but still define transforms in meters.

Since we don't have transforms from the data we can create a dummy crs to satisfy rasterio/gdal as `src_crs == dst_crs` anyways.

2. **Resample HH and HV**
```
reproject(
        source=hh,
        destination=hh_out,
        src_transform=src_transform,
        src_crs=dummy_crs,
        dst_transform=dst_transform,
        dst_crs=dummy_crs,
        resampling=Resampling.average,
        src_nodata=rcm_data.get("nodata_hh", 0.0),
        dst_nodata=np.nan,
)
```
Similar idea to the earth geometry reprojection.

### Land masks for earth and sensor geometries
`build_land_masks_earth_geometry(shp_path, rcm_product) -> dict`

***

## Canvas View Related Functions

### Refreshing view
Comprised of three major steps:
1. Crop and resize image
2. Set overlay
3. Display image

### Contrast and brightness implementation
Level is controlled by user, defaults are 0 for contrast and 50% for brightness

### Geo coordinates (lat/lon on mouse hover)
Displays the geographics coordinates in both decimal degrees (DD) and degrees, minutes, seconds (DMS) format.

***

## Annotation Related Functions

### Drawing polygons 
(how these are stored and used later in annotate)

### Local unsupervised segmentation (running, flood fill, boundaries)

### Left click and double left click

### Undo and redo