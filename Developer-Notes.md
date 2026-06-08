# Overview of app implementation
This section will explain the folder structure and the process flow of various elements of the app such as loading in images, running model prediction, and drawing annotations.

For more details please refer to the comments in the code.

## Folder Structure
```
├───app
│   ├───dependencies.py
│   ├───state.py
│   └───visualizer.py
├───controllers
│   ├───annotation_controller.py
│   ├───canvas_events_controller.py
│   ├───display_controller.py
│   ├───image_controls_controller.py
│   ├───local_seg_controller.py
│   ├───scene_controller.py
│   └───zoom_controller.py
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
│   └───Unet_model_12_.pt
├───ui
│   ├───annotation.py
│   ├───evaluation.py
│   ├───minimap.py
│   └───visualizer_layout.py
├───ArcticScope_User_Manual.pdf
├───create_executable.bat
├───main.py
├───README.md
└───requirements.txt
```
## Process flows
### Loading a SAR scene
Upon start up of the app, the user will be asked to choose a folder containing the necessary files for the SAR scene. Once the user picks the file the following steps are taken in the program to set up the image for prediction.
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
- Fill in land mask and nan values as white (255, 255, 255)
- Generate boundaries (first convert to grayscale)
↓
Load existing annotation - Look for same folder name as chosen scene in 'Custom_Annotation' folder
```

***

# Functions Deep Dive
This section will explain some of the functions to help users understand the logic behind the app.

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
`scale_hh_hv_earth_geometry`

1. **Calculate the target transform and shape**
```
dst_transform, dst_width, dst_height = calculate_default_transform(
        rcm_data["src_crs"],        # source CRS
        rcm_data["src_crs"],        # destination CRS
        rcm_data["hh"].shape[1],    # cols (width)
        rcm_data["hh"].shape[0],    # rows (height)
        *rcm_data["src_bounds"],    # *bounds
        resolution=target_spacing_m
)
```
The above code calls the `calculate_default_transform()` function from the `rasterio` library. This function will determine the optimal resolution and transform for the destination raster.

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
The `reproject()` function from the `rasterio` library maps the pixels of the destination raster with the destination CRS and transform to the pixels of the source image with a different CRS and transform. In this case the destination raster `hh_200m` (scaled down image) gets mapped to `rcm_data["hh"]` which is the original image.

Note: hh_200m is allocated based on `dst_height` and `dst_weight`.

For HV the inputs are the same except for the source and src_nodata which would be `rcm_data["hv"]` and 'rcm_data["nodata_hv"]` respectively.

3. **Create a transformer for geocoding**

`Transformer.from_crs` is used to create a transformer for use later on in the app. This saves us the trouble of recalculating the transform each time. This transformer will be used to calculate the latitude and longitude on mouse hover over the canvas in the app. The pixel coordinate that the mouse is hovering on will be converted first to image coordinates using the scaling values then to the geocoordinate using the transformer.

#### Sensor Geometry
`scale_hh_hv_sensor_geometry(rcm_data, target_spacing_m, range_spacing_m_key, azimuth_spacing_m_key) -> dict`

1. **Set up inputs for reprojection**

We use range spacing, azimuth spacing, and target spacing to retrieve the destination width and height. We then create affine transforms for the source and destination. For sensor geometry we treat the sensor grid as a planar metric grid (not Earth), but still define transforms in meters.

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
Similar idea to the Earth geometry reprojection.

### Land masks for Earth and sensor geometries
#### For Earth geometry
`build_land_masks_earth_geometry`

Generate a land mask aligned to a SAR image grid using a vector shapefile of ocean polygons.

This function rasterizes ocean geometries from a shapefile into the pixel grid of an RCM (RADARSAT Constellation Mission) product and returns the inverse as a land mask.

**Workflow:**
1. Load ocean polygons from the provided shapefile.
2. Reproject the shapefile geometries to match the SAR product CRS.
3. Clip geometries to the SAR image bounding box to reduce computation.
4. Merge all intersecting polygons into a single geometry.
5. Rasterize the merged geometry into the SAR grid using the provided affine transform.
6. Invert the rasterized ocean mask to produce a land mask.

**Args:**

shp_path (str):
- File path to a vector shapefile containing ocean polygons.
- Shapefile polygons represent OCEAN (ocean=1)

rcm_product (dict), Dictionary containing SAR image metadata and data. Required keys:
- "hh" (np.ndarray): SAR image array used to define output shape.
- "src_transform" (Affine): Affine transform mapping pixels to coordinates.
- "src_crs" (CRS): Coordinate reference system of the SAR image.
- "src_bounds" (BoundingBox): Spatial extent of the SAR image.
- "folder_name" (str): Identifier used for logging/debugging.

**Returns** np.ndarray:

Boolean land mask with the same shape as the SAR image:
- True  → land
- False → ocean or non-land regions

Returns None if no shapefile geometries intersect the SAR bounding box.

**Notes:**
- The shapefile is assumed to represent ocean regions. Land is computed as the inverse of the rasterized ocean mask.
- Rasterization uses `all_touched=True`, meaning any pixel touched by an ocean polygon will be marked as ocean.
- Accuracy depends on CRS alignment and resolution of the input data.
- Performance is improved by clipping geometries to the SAR bounding box before rasterization.

#### For sensor geometry
`build_land_mask_sensor_geometry`

Goal is to build a high-accuracy land mask for an RCM image in sensor geometry

**Workflow**
1. Geocode SAR image to EPSG:3413 at chosen resolution.
- Using `geocode_hh_to_3413_in_memory` to create an intermediate raster in map geometry at the requested resolution.
- Result used only to rasterize ocean polygons cleanly
2. Rasterize ocean shapefile onto that projected grid.
- Using `ocean_mask_on_geocoded_grid_fast` to reproject shapefile to EPSG:3413, clip to raster bounds, optionally simplify coastline, and then rasterize into binary ocean mask.
3. Resample ocean mask back to sensor grid using bilinear interpolation.
- Using `ocean_mask_back_to_sensor_bilinear` for each sensor pixel: interpolate lon/lat from tie-point grid, project to EPSG:3413, sample ocean_3413 using bilinear interpolation, and apply threshold to obtain boolean mask.
4. Invert to obtain land mask.
- `land_mask = ~ocean_sensor`

**Args:**

rcm_product (dict):
- Output from load_rcm_product (must contain hh + tie arrays).

shp_path (str):
- Path to ocean shapefile (polygons represent ocean).

mask_res_m (float):
- Intermediate projected raster resolution in meters.
- Smaller = sharper coastline but larger intermediate raster.

simplify_m (float):
- Optional coastline simplification tolerance (meters).
- Use 0 for maximum accuracy

threshold (float):
- Threshold applied after bilinear resampling (default = 0.5).

chunk_rows (int):
- Number of sensor rows process per chunk to control memory usage.

**Returns** np.ndarray:

Boolean land mask with the same shape as the SAR image:
- True  → land
- False → ocean or non-land regions

***

## Canvas View Related Functions

### Refreshing view
Comprised of three major steps:
1. Crop and resize image
- First get the zoomed region by obtaining the image coordinates of the viewport and clamp those values to image bounds.
- Crop the image arrays (prediction, img, boundmask, landmask, nan_mask) based on the bounded values.
- Get the canvas display size using the bounds and zoom factor.
- Resize the image arrays to the updated canvas display size. For boundmask, use `binary_dilation` from `skimage.morphology` to make it more visible at lower zoom levels.
- Adjust the canvas position to ensure it is centered correctly using the offset values and zoom factor.
- Apply brightness to the image, this part is parallalized using numba as we adjust each value accordingly.
- If local segmentation is on then crop and resize that as well
- Returns: resized image arrays and canvas position
2. Set overlay
- Set the overlay for the current scene based on the current predictions, boundaries, landmask, local seg, and opacity.
3. Display image
- Display the current image with overlay on the canvas by converting the image. `self.tk_image = ImageTk.PhotoImage(Image.fromarray(image))`

### Contrast and brightness implementation
Level is controlled by the user using a slider found on the left panel, defaults are 0 for contrast and 50% for brightness. Both contrast and brightness is only applied on the actual scene and not on the prediction overlay.

#### Contrast
Contrast related functions are stored in the `core\contrast_handler.py` file

When we load in the SAR scene, one of the steps consists of computing a histogram from 0 to 255 for all channels, we also store the number of valid pixels as the image may contain null values. 

When the user moves the slider (ranges from 0 to 0.25), the function `enhance_outlier_slider()` gets called. This function will calculate the upper and lower threshold for the quantiles. Using those values the float quantile in [0, 255] with within-bin linear interpolation is returned using `quantile_from_hist_linear()` and used in `build_lut_u8()` to build a lookup table (lut). It will clip the histogram at the upper and lower quantile values and then stretch the histogram to fill the [0, 255] range. Finally the updated image is constructed using the lut.

#### Brightness
Brightness is applied by increasing/decreasing the pixel value depending on the slider position.

### Geo coordinates (lat/lon on mouse hover)
Displays the geographic coordinates in both decimal degrees (DD) and degrees, minutes, seconds (DMS) format.

As both Earth and sensor geometry are supported in the tool there are two ways we calculate the geographic coordinates.

For Earth geometry, we have computed the transform when we loaded the image. Then we convert the downscaled image coordinates to the original image coordinates. Then the coordinates are transformed using the transformer to the corresponding geographic coordinates.

For sensor geometry, we have to use the tie points to interpolate the geographics coordinates. We first convert the pixel coordinates from the down sampled image to the original image using bilinear scaling then we call `make_pix2ll()` a function we defined when we loaded in the SAR scene. This function will map the pixel coordinate to geographic coordinates using bilinear interpolation on the provided tie point grid.

For both Earth and sensor geometry the result will be latitude and longitude in a DD format. These values are passed to a converter function that converts it to DMS. Both DD and DMS coordinates are shown in the app.

***

## Annotation Related Functions
The following functions pertain to use when the annotation panel is open.

### Drawing polygons
There are two different ways to draw polygons, rectangle or polygon selection. They are all stored in the same way with `polygon_points_img_coor` storing the corner points of the polygon, `selected_polygon_area_idx` storing the coordinates for all the points enclosed by the polygon

For rectangle selection, the app will start drawing on left click and the polygon will be created upon left click release. When the left click gets released the app uses the start coordinate (first left click) and the coordinates where the user releases the click to generate the corners of the rectangle. The coordinates are then scaled to the original image coordinates and `_finish_polygon()` is called to store the polygon.

### Local unsupervised segmentation (running, flood fill, boundaries)
The idea behind local unsupervised segmentation is to provide users with an way to generate polygons that follow natural contours without needing to manually draw using polygon points.

For the segmentation we use IRGS, an algorithm developed in-house and accessed using an in-house library called `magic`.

To perform the segmentation, the user has the option to run on the HH or HV channel and adjust the granularity. The user selects a rectangular area to run the segmentation model which gets passed to `run_local_segmentation`.

In that function the following is performed:
1. Create a np array of the local segmentation area and a mask for the land and nan areas within the selected area.
2. Run IRGS on the selected area, passing in the area, number of classes (granularity), number of iterations, and mask.
- IRGS will return a labeled array with integers denoting pixel classes and a boundaries array comprised of -1 and 1 where -1 denotes a boundary.
3. Remove edge touching polygons to only show polygons that follow natural boundaries found in the image, used to avoid polygons with straight sides due to the edge of the user selected area.
- In order to find the polygons that touch the border a flood-fill algorithm is used and converted to numba `erase_edge_touching_polygons_numba`. It changes the labels of the polygons that touch the border to the background value (default=-1), leaving just the fully natural polygons.
- The boundaries are altered using `one_pixel_boundaries` to ensure that the boundaries are all only 1-pixel thick. This is done by going through the output of the flood-fill algorithm and marking a pixel as a boundary if it differs from its right or down neighbour. The boundary pixel belongs to the current pixel (top/left side) to avoid double counting. This leaves a 1 pixel thick boundary line.
4. Refresh view to show the local segmentation mask

### Left click and double left click
When the annotation panel is open, several user actions can be performed using left click or double left click depending on the annotation mode.

#### Left click
- While no special mode is enabled the left click functions as before with panning if the user click and drags and zoom to selection if that is enabled.
- If the user selects draw a polygon, left click will put a polygon point where the user clicked.
- If the user selects draw a rectangle, left click and drag will create a rectangle with the starting point being where the user initially clicked.
- If the user selects the local segmentation option, left click and drag will create a rectangle which will be the area where the algorithm will run
- If the user is in "fill" mode (can be entered by right clicking one of the labels not in the dropdown), left click will select a polygon and left clicking the polygon again will label it.

#### Double left click
- Double left click performs no action unless the annotation panel is open.
- When the annotation panel is open, double clicking a polygon will select it if no special mode is chosen.
- In "fill" mode, double clicking a polygon will select and fill that polygon with the chosen label, providing a smooth and quick way to label polygons of the same type (ice/water/unknown).

Note: When the annotation panel is open, a delay is enabled when left clicking to check if the user has double clicked or single clicked. This may result in a delay when panning. A flag is used to keep track if the user has double clicked.

### Undo and redo
Undo and redo functions are incorporated by storing the polygon area and colors of the pixels in a stack. The limit in the stack is 25 actions.

#### Undo (`Ctrl+z`)
- When the user labels a polygon the previous state of the polygon area is saved and appended to the stack (also applied for any actions redone).
- Pressing `Ctrl-z` or the button in the annotation panel will pop the most recent polygon area and revert the label back to what it was previously.

#### Redo (`Ctrl+y` or `Ctrl+Shift+Z`)
- When the user undoes an action, the undone action will get put onto the redo stack.
- Pressing `Ctrl+y` or `Ctrl+Shift+Z` or the button in the annotation panel will pop the most recent polygon area from the redo stack and revert the area back to before the undo action.