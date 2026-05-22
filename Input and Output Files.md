# Input and Output files for Membrane Kymograph Generator

This document provides detailed information about the input file formats supported by the _Membrane Kymograph Generator_ software and the output files it generates. It also delineates the how to handle these files effectively.

## Overview

**Input formats**: Image, mask, and configuration files 
**Output formats**: Data arrays, plots, processed images, Kymograph images, etc. 

## Input Files

The Membrane Kymograph Generator supports the following input file formats:

### Image Files:
  - Multi-page TIFF stacks (.tif, .tiff)
  - Supported for multi-channel time-lapse microscopy images.
  - TIFF files can be hyperstacks with multiple channels and time points. The files would be read using the `tifffile` Python library. 
  - See the example image stack [here](https://github.com/tatsatb/membrane-kymograph-generator/raw/refs/heads/main/example_data_config/RAW_IMAGE.tif).

### Mask Files:

  - Binary masks in TIFF format (.tif, .tiff)
  - Masks should be single-channel binary images where the inside cells should be is marked as true (1 or 255) and the background in false (0). 
  - The spatial dimensions (height × width) of the mask must match those of the image file.
  - **IMPORTANT:** the largest connected component in the mask will be considered as the cell for kymograph generation at each frame.
  - See the example mask image [here](https://github.com/tatsatb/membrane-kymograph-generator/raw/refs/heads/main/example_data_config/RAW_IMAGE_mask.tif).
  - Masks can be created using popular image analysis tools like [ImageJ/Fiji](https://imagej.net/software/fiji/), [ilastik](https://www.ilastik.org/), [CellProfiler](https://cellprofiler.org/), [CellPose](https://www.cellpose.org/) or custom segmentation algorithms. <br/><br/>   
    >If you are using the ImageJ/Fiji, you can use the intensity and size-based thresholding or even machine learning-based segmentation plugins (such as [Trainable Weka Segmentation](https://imagej.net/plugins/tws/)) to create a simple binary masks from your images. For simple thresholding, you can use the following simple steps:
    >1. Open your image in ImageJ/Fiji and split the channels (Image > Color > Split Channels). 
    >2. Use the "Threshold" tool (Image > Adjust > Threshold) to set the appropriate intensity range that defines the cell while mostly excluding the background.
    >4. Apply the threshold to create a mask (We recommend checking ‘Don’t reset range’ and unchecking ’Calculate threshold for each image’ option).
    >5. Use the "Analyze Particles" tool (Analyze > Analyze Particles) to remove small objects/noise.
    >6. Apply morphological operations (Process > Binary > Options) like "Fill Holes", "Erode", "Dilate", etc. to refine the mask. For finer control over the mask, you can manually edit the mask by deleting or adding areas (or use plugins).
    >7. Save the mask as a TIFF file (File > Save As > Tiff...).

#### Mask quality and its effect on the kymograph

The cell boundary used for perpendicular intensity sampling is derived directly from the largest connected component of the binary mask. As a result, any systematic offset or missing feature in the mask propagates into the resulting kymograph. The most common ways this manifests are:

- **Small mask offsets are tolerated.** The perpendicular sampling window extends ±`l_perp` pixels (default: ±8 px, set via the *Membrane Width* parameter in the GUI or `l_perp` in the Python API) and uses the mean of the top-5 intensities along that line. This means a few pixels of mismatch between the mask and the true membrane edge is usually invisible in the kymograph.
- **Over-smoothed or under-segmented masks can miss fine/high-curvature features.** Heavily Gaussian-smoothed thresholds or models trained on rounded cells often round out filopodia tips and sharp membrane invaginations. Those locations simply have no boundary points and therefore no signal in the resulting kymograph and they would appear as gaps or attenuated regions in fast-moving rows.
- **Masks dilated by several pixels outward or eroded by several pixels inward from the true cell edge** still capture the bright membrane band within the ±`l_perp` sampling window, but may increasingly include cytoplasmic and background pixels in the top-5 average. This reduces membrane-specific signal-to-noise and dampens dynamic contrast in the kymograph (events may look weaker than they really are).


##### How to check and refine mask quality

Before drawing conclusions from a kymograph, we strongly recommend inspecting the per-frame boundary overlays the software writes to `Kymo_Temporary_Images/frame_*.png` (blue contour + yellow perpendicular sampling lines drawn on top of the fluorescence image). Scroll through them with the GUI's frame slider, or open them in your favorite image viewer. If you see the boundary clearly missing the true membrane in particular frames, you have several options to refine the mask:

- **Morphological operations** in Fiji/ImageJ (`Process > Binary > Dilate / Erode / Open / Close / Fill Holes`) or scikit-image (`skimage.morphology.binary_dilation`, etc.) — useful for small systematic offsets or gaps.
- **Retraining or re-tuning the upstream segmentation tool** (CellPose, ilastik, Trainable Weka, CellProfiler) with additional training data or adjusted thresholds — needed when fine features are consistently missed across many frames.
- **Increasing `l_perp`** if the membrane consistently lies just outside the default sampling window — keep in mind this may also incorporate more cortical and cytoplasmic signal and may reduce membrane-specific contrast.
- **Cropping or excluding problematic frames** if only a few frames are affected (e.g., when the cell briefly touches the field of view boundary).
 

### Configuration Files:

  - Configuration files in INI format (.ini). These files are not mandatory as the parameters can be set directly in the GUI, but they are useful for reproducibility and batch processing.
  - These files store user-defined parameters for kymograph generation and analysis and can be loaded/saved via the GUI.
  - See the details about configuration files [here](Config-File).


## Output Files

As mentioned in the [QuickStart](QuickStart) guide, the Membrane Kymograph Generator produces several output files, which are saved in specific directories. The output files include (notes are in parentheses):

```
├── IMAGE_mask.tif # (original mask file)
├── kymo_channel_1.pdf # (Final kymograph for channel 1 in PDF format)
├── kymo_channel_1.png # (Final kymograph for channel 1 in PNG format)
├── kymo_channel_1.svg # (Final kymograph for channel 1 in SVG format)
├── kymo_channel_2.pdf # (Final kymograph for channel 2 in PDF format)
├── kymo_channel_2.png # (Final kymograph for channel 2 in PNG format)
├── kymo_channel_2.svg # (Final kymograph for channel 2 in SVG format)
├── Kymo_Processed_Data # (processed data files)
│   ├── boundary.npy 
│   ├── centroid.npy
│   ├── centroid.xlsx
│   ├── channel_1.npy 
│   ├── channel_2.npy
│   ├── Correlation_Analysis # (only if multi-channel and correlation analysis run)
│   │   ├── correlation_analysis.xlsx 
│   │   ├── correlation_coefficients.pdf
│   │   ├── correlation_coefficients.png
│   │   ├── correlation_pvalues.pdf
│   │   └── correlation_pvalues.png
│   ├── kymo_channel_1_smooth.npy # (Final kymograph data for channel 1 in NPY format)
│   ├── kymo_channel_1_smooth.xlsx
│   ├── kymo_channel_2_smooth.npy # (Final kymograph data for channel 2 in NPY format)
│   ├── kymo_channel_2_smooth.xlsx
│   └── smoothboundary.npy
├── Kymo_Temporary_Images # (intermediate files, can be deleted)
│   ├── frame_10.png
│   ├── frame_11.png
│   ├── frame_12.png
│   ├── frame_13.png
│   ├── frame_14.png
│   ├── frame_15.png
│   ├── frame_16.png
│   ├── frame_17.png
│   ├── frame_18.png
│   ├── frame_19.png
│   ├── frame_1.png
│   ├── frame_20.png
│   ├── frame_21.png
│   ├── frame_22.png
│   ├── frame_23.png
│   ├── frame_24.png
│   ├── frame_25.png
│   ├── frame_26.png
│   ├── frame_27.png
│   ├── frame_28.png
│   ├── frame_29.png
│   ├── frame_2.png
│   ├── frame_30.png
│   ├── frame_31.png
│   ├── frame_32.png
│   ├── frame_33.png
│   ├── frame_34.png
│   ├── frame_35.png
│   ├── frame_36.png
│   ├── frame_37.png
│   ├── frame_38.png
│   ├── frame_39.png
│   ├── frame_3.png
│   ├── frame_40.png
│   ├── frame_41.png
│   ├── frame_42.png
│   ├── frame_4.png
│   ├── frame_5.png
│   ├── frame_6.png
│   ├── frame_7.png
│   ├── frame_8.png
│   └── frame_9.png
└── RAW_IMAGE.tif # (original image file)
```

### Description of Output Files:

- **Kymograph Images**: The final kymograph images for each channel are saved in PDF, PNG, and/or SVG formats (as per the user's selection) for high-quality visualization and publication purposes. The files will be saved in the root directory where the original image file is located. We recommend using PDF or SVG for publication-quality figures due to their scalability without loss of resolution. These files should be fully editable in vector graphic software like Adobe Illustrator or Inkscape.
    - `kymo_channel_X.pdf`, `kymo_channel_X.png`, `kymo_channel_X.svg`: Final kymograph images for each channel.

- **`Kymo_Temporary_Images` Directory**: Contains intermediate image files generated during the kymograph creation process. These files can be deleted after the kymograph generation is complete to save disk space. Note that these files are not generated if the program is run in headless mode using Python API(without GUI). Nevertheless, these files can be useful for debugging or understanding the intermediate steps of the kymograph generation process, especially to check whether optimal parameters were used for proper membrane tracking and extractions.
    - `frame_X.png`: Intermediate frames used in kymograph generation, should show a overlay of first channel (in viridis colormap), extracted boundary (in blue) and perpendicular straight lines across which intensity profiles are extracted (in yellow).

- **`Kymo_Processed_Data` Directory**: Contains all the processed data files generated during kymograph creation and analysis. This includes:
  - `boundary.npy`: Numpy array file containing the detected cell boundary coordinates over time.
  - `centroid.npy` and `centroid.xlsx`: Numpy array and Excel file containing the cell centroid coordinates over time.
  - `channel_X.npy`: Numpy array files for each channel containing the raw intensity values along the membrane over time.
  - `kymo_channel_X_smooth.npy` and `kymo_channel_X_smooth.xlsx`: Numpy array and Excel files for each channel containing the smoothed kymograph data.
  - `smoothboundary.npy`: Numpy array file containing the smoothed cell boundary coordinates.
  - **`Correlation_Analysis` Directory** (only if multi-channel and correlation analysis is run using "Correlation Analysis" option in GUI):
    - `correlation_analysis.xlsx`: Excel file containing correlation coefficients and p-values between channels. Users can use this data for further statistical analysis or plotting in other software like GraphPad Prism, R, MATLAB, etc.
    - `correlation_coefficients.pdf` and `correlation_coefficients.png`: Plots of correlation coefficients over time. These plots can be edited further in vector graphic software like Adobe Illustrator or Inkscape for publication purposes.
    - `correlation_pvalues.pdf` and `correlation_pvalues.png`: Plots of p-values over time. These plots can be edited further in vector graphic software like Adobe Illustrator or Inkscape for publication purposes.

- **Original Files**: The original image and mask files are also copied to the output directory for reference.
  - `RAW_IMAGE.tif`: Original multi-channel time-lapse image file.
  - `IMAGE_mask.tif`: Original binary mask file.

> [!NOTE]
> **Variability in cell perimeter across frames is normal**, not an error. The kymograph matrix has a fixed spatial-axis length, set by the longest frame's boundary length. Frames with shorter perimeters are center-padded with zeros along the spatial axis, producing the **dark bands** sometimes visible at the top and bottom of the kymograph. These are direct geometric consequences of the cell's shape, not analysis issues.

---

**Want to learn more about the GUI or Python API?** →  See the [GUI Functionalities](GUI-Overview) or [Advanced Usage: Python API](https://github.com/tatsatb/membrane-kymograph-generator/wiki/Advanced-Usage:-Python-API) for detailed guides.


**Questions? Something else?** → Please feel free to [open an issue](https://github.com/tatsatb/membrane-kymograph-generator/issues) or join the [Discussion Forum](https://github.com/tatsatb/membrane-kymograph-generator/discussions).