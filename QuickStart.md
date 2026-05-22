# Quick Start Tutorial

Generate your first membrane kymograph in 5 minutes!

## Installing Membrane Kymograph Generator:

- Please see [Installation Guide](Installation) for detailed instructions on installing the application on your operating system. 

- Briefly, go to the [release page](https://github.com/tatsatb/membrane-kymograph-generator/releases/latest) and download the appropriate installer or executable for your specific OS and architecture (x86_64 or ARM64):

  - **Windows**: Download and run the installer `.exe` file (If prompted by SmartScreen, click "More info" → "Run anyway").
  - **macOS**: Download and open the `.dmg` file, drag to Applications folder (If you see "unidentified developer" or similar security warnings, please run sudo `xattr -cr /Applications/Membrane\ Kymograph.app/` in Terminal, provide your password, and relaunch the app).
  - **Linux**: Download the `.AppImage`, make it executable, (Right-click the AppImage → Properties → Permissions → Check "Allow executing file as program"), and run it. Or use the `install.sh` script from the tarball for system-wide installation.

## Prepare Your Data

You will need two input files to generate membrane kymographs:

- ✅ Multi-channel time-lapse TIFF image
- ✅ Binary mask image (same dimensions as TIFF) - Use ImageJ/Fiji, CellPose, ilastik, or similar tools to create if needed. 

**Don't have test data?** Use the example files in the `example_data_config/` directory of the repository. Direct download link of [Image](https://github.com/tatsatb/membrane-kymograph-generator/raw/refs/heads/main/example_data_config/RAW_IMAGE.tif) and [Mask](https://github.com/tatsatb/membrane-kymograph-generator/raw/refs/heads/main/example_data_config/RAW_IMAGE_mask.tif) is here.   
---

## Step 1: Launch the Application

Note: It may take a few seconds to start up for the first time.

### Windows
- Start Menu → "Membrane Kymograph Generator"
- Or double-click desktop shortcut

### macOS
- Applications → "Membrane Kymograph"

### Linux

- If installed system-wide from the tarball's `install.sh` script:

    Click on the _Membrane Kymograph Generator_ icon in your desktop environment's application menu or run launcher. 

    Or run from terminal:

    ```bash
    membrane-kymograph
    ```

- If using downloaded AppImage:

    Right-click the AppImage file → Properties → Permissions → Check "Allow executing file as program" (or something similar). 

    Then, double-click the AppImage to launch.


    Or from terminal, navigate to the directory containing the AppImage and run:

    ```bash
    chmod +x membrane-kymograph-*.AppImage
    ./membrane-kymograph-*.AppImage
    ```

---

## Step 2: Load Your Images

### Image File

1. Click **"Browse"** next to "Image Path"
2. Select your **multi-channel time-lapse TIFF** file
   - Example: `RAW_IMAGE.tif`
   - Format: It needs to be a TIFF stack with multiple frames. If you have a different format (e.g., TIFF sequence, CZI, LSM, ND2, etc.), convert to TIFF first by opening them in ImageJ/Fiji and saving as TIFF.


### Mask File

1. Click **"Browse"** next to "Mask Path"
2. Select your **binary mask** image
   - Example: `RAW_IMAGE_mask.tif`
    - Format: Single-channel binary image (inside cell: white/1/255, outside: black/0)
   - Must have same spatial and temporal dimensions as image

---

## Step 3: Set Parameters

### Membrane Width
- **Default**: 8 pixels (good starting point, but can vary based on image resolution and cell size)
- **Range**: 3-15 pixels
- Controls the width of the membrane region to sample
- **Tip**: Start with 8, adjust if membrane is thicker/thinner

### Number of Channels
- Set to match your image
- **Example**: 2 channels for dual-color imaging
- **Range**: 1-10 channels

### Colormap (Optional)
- **Default**: Parula (MATLAB-like, perceptually uniform)
- **Popular options**:
  - `viridis` - Blue to yellow (scientific standard)
  - `inferno` - Dark to bright (high contrast)
  - `jet` - Rainbow (classic)

### Output Formats
- ☑ **PNG** - Raster images (default)
- ☑ **SVG** - Vector graphics (scalable, can be edited in Illustrator and Inkscape)
- ☐ **PDF** - Publication-ready, can be edited in Illustrator and Inkscape. 

**Tip**: Enable at least PNG for quick viewing

---

## Step 4: Generate Kymograph

1. Click **"Generate Kymograph"** button (green)
2. Watch the progress in the text area
3. **Preview updates** in real-time as frames are processed

**Processing time**: 1-2 minutes depending on image size and number of frames

**Note:** If you see your masks outlines are not matching the cell boundaries well, you may need to change the mask or "Membrane Width" parameter and try again. To abort processing in the middle, click the **"Stop"** button (red).

---

## Step 5: View Results

### Real-time Preview
- Watch frames being processed in the preview area
- Kymographs will appear in the 'Preview' area as processing completes
- Use the **slider** to browse through frames after completion

### Output Files

Results are saved in root (where images were) and `Kymo_Processed_Data/` subdirectory. Example output structure after processing a 2-channel image (notes are in parentheses):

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

**Key files**:
- `.png/.svg` - Ready-to-use kymographs
- `.npy` - Raw data for further analysis or adjustment

---

## Step 6: Interpret Your Kymograph

### Axes
- **X-axis (horizontal)**: Time (frame number)
- **Y-axis (vertical)**: Position along membrane
  - Top: π (180°)
  - Middle: 0°
  - Bottom: -π (-180°)

### Colors
- **Bright regions**: High fluorescence intensity
- **Dark regions**: Low fluorescence intensity
- Patterns reveal membrane dynamics over time

### How to interpret patterns
- **Vertical stripes**: Stable localization
- **Diagonal stripes**: Moving/traveling waves
- **Horizontal bands**: Global changes in intensity
- **Puncta**: Localized accumulations

---

## Step 7: Adjust Visualization (Optional)

If kymograph colors are too bright/dark:

1. Click **"Adjust Existing Kymograph"**
2. Load a `.npy` file (e.g., `kymo_channel_1_smooth.npy`)
3. Click **"Auto-Suggest Limits"** for optimal contrast (might not be perfect, so adjust further)
4. Adjust sliders manually if needed
5. **Update Preview** to see changes
6. **Save Kymograph** when satisfied


---

## Step 8: Correlation Analysis (Multi-channel Only)

Compare dynamics between channels:

1. Click **"Correlation Analysis"**
2. Load two `.npy` kymograph files (e.g., `kymo_channel_1_smooth.npy` and `kymo_channel_2_smooth.npy`)
3. Set channel names (e.g., "PHAKt-GFP", "Lifeact-mCherry")
4. Check **"Exclude zero values"** (recommended)
5. Click **"Run Analysis"**

**Output**:
- Excel file with frame-by-frame correlations (You can open in Excel or similar software and plot in Excel, Python, MATLAB, OriginPro, etc.)
- Plots showing Pearson and Spearman coefficients
- P-values indicating statistical significance

Results are saved in `Kymo_Processed_Data/Correlation_Analysis` subdirectory.

---

## Complete Example Workflow


1. Launch application
    - Windows: Start Menu → "Membrane Kymograph Generator"
    - macOS: Applications → "Membrane Kymograph"
    - Linux: Run `membrane-kymograph` or double-click AppImage

 2. In GUI:
    - Image: examples/Image_9.tif
    - Mask: examples/Image_9_Mask.tif
    - Membrane Width: 8
    - Channels: 2
    - Colormap: Default
    - Formats: PNG ✓, SVG ✓

 3. Click "Generate Kymograph"

 4. Wait ~120 seconds

 5. Results in: `examples/` and `examples/Kymo_Processed_Data/`

 6. Optional: Adjust or analyze --> Use "Adjust Existing Kymograph" or "Correlation Analysis" or custom scripts with `kymo_channel_X_smooth.npy` files


---

## Tips for Best Results

### Image Quality
- ✅ Use high SNR (signal-to-noise ratio) images
- ✅ Consistent illumination across frames


### Mask Quality

- ✅ Largest single connected component in each frame is considered the cell
- ✅ Matches cell shape closely

### Parameters
- Start with defaults (8 pixels, Default colormap)
- Adjust membrane width if:
  - Membrane is very thin or resolution is low → decrease to 5-6
  - Membrane is thick or resolution is high → increase to 10-12
  - Please see the [Input and Output Files](Input-and-Output-Files) guide for more details on how mask quality and membrane width affect the kymograph.


### Inter-frame Interval

The software does _not_ impose any hard restriction on the inter-frame interval. The rotational alignment algorithm performs an exhaustive search over all possible cyclic shifts between consecutive boundaries, so a result is always produced for any pair of valid (non-empty) masks. However, the **interpretability** of the alignment — i.e., whether the same physical patch of membrane stays at the same kymograph row across time — depends on how similar consecutive boundaries are. As a general principle, choose an acquisition interval commensurate with the membrane process you intend to study.

**Practical guidance from our validation experiments:**

- ✅ **Fast amoeboid cells** with fast membrane dynamics (e.g., *Dictyostelium*, HL-60 neutrophils, etc. — typically migrating at ~5–20 µm/min): **5–30 sec/frame** has worked reliably.
- ✅ **Slower or less deformable cells** (e.g., epithelial sheets, stably-adherent fibroblasts): longer intervals (up to ~1-2 min/frame, sometimes more) are typically acceptable.
- ⚠ **Very long intervals relative to a cell's membrane dynamics** (e.g., >1 min/frame for fast amoeboid cells, or anything substantially longer than the timescale of the membrane events you care about): may produce occasional vertical discontinuities in the kymograph. This happens because two membrane patches can produce nearly identical alignment costs, and the chosen correspondence can swap between them. The processing itself does not fail — it just yields apparent "jumps" or row shifts in the pattern.

**How to verify alignment quality:**

- After processing, use the **frame slider** below the Preview panel (or open `Kymo_Temporary_Images/frame_*.png` images directly with your preferred image viewer) to step through frames and inspect the boundary overlay — blue contour with yellow perpendicular sampling lines. The rotational starting position should remain consistent from frame to frame.
- If you observe sudden vertical pattern shifts in the final kymograph, this is the alignment algorithm picking between two near-tied minima — typically a sign that the inter-frame interval is too long for your cell type. Consider shortening the interval in future acquisitions, or analyze only sub-windows of the time series where boundaries change gradually.
- As a rough rule of thumb that has worked well in our hands: pick an interval such that the cell's centroid moves less than roughly 70% of a cell diameter between consecutive frames.


### Processing
- Close other applications for faster processing
- Large images (>500 frames) may take several minutes



---

## Troubleshooting

### "File not found" error
- Check file paths are correct
- Avoid spaces or special characters in paths

### "An error occurred: Image and mask temporal dimensions don't match"
- Mask and image have different number of frames (probably using wrong mask)
- Double-check that you used correct "Number of Channels" parameter

### Kymograph too bright/dark
- Use "Adjust Existing Kymograph" feature
- Click "Auto-Suggest Limits"


---

## Need More Help?

**Issues with installation?** → See the [Installation Guide](Installation) for step-by-step instructions.

**Documentation** → See the [User Guides](GUI-Overview), [Input and Output Files](Input-and-Output-Files), [Configuration Files](Config-File), and [Advanced Usage: Python API](https://github.com/tatsatb/membrane-kymograph-generator/wiki/Advanced-Usage:-Python-API) for more details on features and options.

**Other questions?** → Please feel free to [open an issue](https://github.com/tatsatb/membrane-kymograph-generator/issues) or join the [Discussion Forum](https://github.com/tatsatb/membrane-kymograph-generator/discussions)


