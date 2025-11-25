# GUI Functionalities

This page provides a complete guide to the _Membrane Kymograph Generator_ interface.

We will cover all the sections of the GUI, explain each input parameter, describe the control buttons for each section, and provide tips for efficient use.

**Prerequisites:** 


- You should have the _Membrane Kymograph Generator_ installed. See the [Installation Guide](Installation) for instructions.
- You should have a basic understanding of kymographs and membrane analysis. See the [QuickStart Tutorial](QuickStart) for a brief introduction.
- For a typical workflow, please see the [Homepage](Homepage).
- If you do not have the test data, you can download the [Image](https://github.com/tatsatb/membrane-kymograph-generator/raw/refs/heads/main/example_data_config/RAW_IMAGE.tif) and [Binarized Mask](https://github.com/tatsatb/membrane-kymograph-generator/raw/refs/heads/main/example_data_config/RAW_IMAGE_mask.tif) from the links provided.

---

## Main Window

The GUI is organized into several sections:

Simple layout of the main window can be represented as:

```
┌─────────────────────────────────────────────────────┐
│  Input Parameters                                   │
│  ├─ Image Path    [Browse]                          │
│  └─ Mask Path     [Browse]                          │
├─────────────────────────────────────────────────────┤
│  Processing Parameters                              │
│  ├─ Membrane Width: [8]    Channels: [2]            │
│  ├─ Colormap: [Default ▼]                           │
│  └─ Output: ☑PNG ☑SVG ☐PDF                          │
├─────────────────────────────────────────────────────┤
│  [Generate] [Stop] [Save Config] [Load Config]      │
│  [Adjust Existing Kymographs] [Correlation Analysis]│
├─────────────────────────────────────────────────────┤
│  Progress                                           │
│  ├─ Processing frame 45/100...                      │
│  └─ Kymograph generation complete!                  │
├─────────────────────────────────────────────────────┤
│  Preview                                            │
│  ├─ Frame slider: [━━━●━━━━━━] 45/100               │
│  └─ [Kymograph preview image]                       │
└─────────────────────────────────────────────────────┘
```

---

- At the beginning, the GUI window will look like this:


![GUI Main Window](/images/main-gui-init.png)

![GUI Main Window](images/main-gui-init.png)

![GUI Main Window](./images/main-gui-init.png)

- During the processing, the preview area will update to show the current frame being processed, and the progress section will display real-time updates. The window title will also show the current frame number being processed. The screenshot below shows the GUI during processing:

![GUI During Processing](/images/main-gui-processing.png)

- After the processing is complete, the preview area will display the final kymographs for all channels, and the progress section will indicate that the generation is complete. The screenshot below shows the GUI after processing with final kymographs displayed:

![GUI After Processing](/images/main-gui-final.png)


- The preview area will then allow you to navigate through the frames using the slider at the bottom. You can also view all these files in your file manager in the output directory (same as image directory). The screenshot below shows the GUI after processing with the frame slider enabled:

![GUI After Processing with Slider at previous frame](/images/main-gui-rewind.png)

---

## Input Parameters

### Image Path

**Purpose**: Select your multi-channel time-lapse TIFF file

**Format requirements**: Please see [Input File Formats](Input-and-Output-Files#image-files) for details.

**How to use**:
1. Click **Browse** button and your file explorer will open
2. Navigate to your TIFF file
3. Select and click Open

**Tips**:
File path will be displayed in the text field and you can also type or paste the path directly (depending on your OS and file manager).

### Mask Path

**Purpose**: Select binary mask file.

**Format requirements**: Please see [Input File Formats](Input-and-Output-Files#mask-files) for details.

**How to use** and **Tips**: Same as Image Path above.


---

## Processing Parameters

### Membrane Width (pixels)

**Purpose**: Defines the width of the membrane sampling region

**Range**: 3-15 pixels  
**Default**: 8 pixels

**What it does**:
- Samples fluorescence from a region perpendicular to the membrane
- Larger values = average over wider region
- Smaller values = more localized sampling

**When to adjust**:
- **Thin membranes** or **high-resolution** images: Decrease to 5-6 pixels
- **Thick membranes** or **low-resolution** images: Increase to 10-12 pixels
- **Noisy images**: Increase for smoother results

**Tip**: Start with 8 and adjust if kymograph looks too noisy or over-smoothed

### Number of Channels

**Purpose**: Specify how many fluorescent channels to process

**Range**: 1-10 channels  
**Default**: 1 channel

**What it does**:
- Tells the software how many channels are in your TIFF stack
- Each channel gets its own kymograph
- Must match your image dimensions

**Examples**:
- Single-color imaging → 1
- Dual-color imaging → 2
- Multi-color imaging → 3 or more

**Error checking**: Software will validate against actual image dimensions

### Colormap

**Purpose**: Choose the color scheme for kymograph visualization

**Default**: Parula (slightly modified from MATLAB Parula, perceptually uniform)

**Available options**:
- **Default** (Parula): Blue → cyan → yellow (recommended for general use)
- **viridis**: Blue → green → yellow
- **plasma**: Dark purple → bright yellow 
- **inferno**: Black → red → yellow (good for dark backgrounds)
- **magma**: Black → purple → off-white (alternative to inferno)
- **cividis**: Blue → yellow 
- **Greys**: Black to white
- **jet**: Rainbow 
- **turbo**: Improved rainbow
- **gnuplot**: Black → purple → Red → yellow
- **gnuplot2**: Black → purple → Red → yellow → white (Alternative gnuplot)

Please see [Matplotlib Examples](https://matplotlib.org/stable/tutorials/colors/colormaps.html) and  [MATLAB Colormap Reference](https://www.mathworks.com/help/matlab/ref/colormap.html) for visual references.


**Note**: You can change colormap later using "Adjust Existing Kymograph"

### Output Format

For details about all output files, please see [Input and Output Files](Input-and-Output-Files#description-of-output-files).

**Purpose**: Select which image formats to generate

**Options**:
- ☑ **PNG** (default): Raster image, good for viewing and quick sharing
- ☑ **SVG** (default): Vector graphics, scalable without quality loss
- ☐ **PDF**: Publication-ready, embeddable in documents

**Recommendations**:
- **Quick analysis**: PNG only
- **Publication**: PNG + SVG or PDF

**Tip**: Enable multiple formats - doesn't slow processing. Use SVG/PDF for editing in vector software such as Adobe Illustrator or Inkscape.

---

## Control Buttons

### Generate Kymograph (Green)

**Action**: Starts kymograph generation process

**When enabled**: Always (unless processing is running)

**What happens**:
1. Validates input parameters
2. Loads image and mask
4. Processes each frame via `Processor` class
5. Generates kymographs for all channels
6. Saves output files

**Progress tracking**:
- Real-time updates in Progress section
- Preview updates as frames are processed
- Frame counter shows current progress

**Processing time**: 10 seconds to several minutes depending on:
- Number of frames
- Number of channels
- Image size
- RAM and CPU speed

### Stop (Red)

**Action**: Halts current processing

**When enabled**: Only during active processing

**What happens**:
- Gracefully stops processing
- Saves partial results (up to current frame)
- Re-enables Generate button

**Use when**:
- Wrong parameters selected and you see wrong boundaries getting drawn in the preview area
- Need to cancel and start over
- Computer is stuck or unresponsive

### Save Config

**Action**: Save current parameters to configuration file

**Saves**:
- Image and mask paths
- Membrane width
- Number of channels
- Colormap selection


**File format**: `.ini` (human-readable text).

Please see [Configuration Files](Config-File) for details.

### Load Config

**Action**: Load previously saved configuration

**Restores**:
- All parameter values
- File paths (if files still exist)

---

## Progress Section

### Text Display

**Shows**:
- Current processing status
- Frame-by-frame progress
- Completion messages
- Error messages (if any)
- Output file locations

**Example output** is shown in the screenshots above.

**Scrollable**: Automatically scrolls to show latest messages

---

## Preview Section

### Frame Slider

**Purpose**: Navigate through processed frames

**When enabled**: After processing completes

**Range**: 1 to total number of frames

**Features**:
- Shows current frame number
- Drag to browse frames
- Updates preview image in real-time

**Tip**: Use to verify boundary extraction and intensity sampling quality across all frames. 

### Preview Canvas

**Displays**:
- During processing: Current frame being processed
- After completion: Final kymographs for all channels

**Features**:
- Auto-scales to fit window
- Side-by-side view for multiple channels
- Updates as frames are processed

**Multi-channel display**:
- 1 channel: Single large view
- 2 channels: Side-by-side
- 3+ channels: Arranged horizontally

---

## Adjust Existing Kymograph

**Action**: Opens dialog to modify visualization of existing kymographs

**Purpose**:
- Fine-tune color intensity limits
- Change colormap
- Re-export with different settings

**Works with**: `.npy` kymograph data files (file names with `kymo_channel_X_smooth.npy`)

**Typical workflow**:
1. Generate kymograph first
2. Click "Adjust Existing Kymograph"
3. Load `kymo_channel_X_smooth.npy` file
4. Adjust sliders
5. Save new visualization

See the screenshot below that would appear after clicking the "Adjust Existing Kymograph" button. Here both the lower and upper color limits have been adjusted and a different colormap has been selected for better visualization of the kymograph.

![Adjust Kymograph Dialog](/images/adjust-gui.png)

---

## Correlation Analysis

**Action**: Opens dialog for channel correlation analysis

**Purpose**:
- Quantify co-localization between two channels
- Analyze temporal relationships
- Statistical significance testing

**Requirements**:
- Two kymograph `.npy` files (from different channels, file names with `kymo_channel_X_smooth.npy`)
- Must have same dimensions (frames × positions)

**Outputs**:
- Excel file with frame-by-frame correlations (Pearson's r and Spearman's r) and p-values
- Correlation coefficient plots
- P-value plots

See the screenshot below that would appear after clicking the "Correlation Analysis" button. Here two kymograph `.npy` files have been loaded for correlation analysis.

![Correlation Analysis Dialog](/images/correlation-gui.png)


Note that the "Status" window is showing all relevant information and output file locations after the correlation analysis is complete.

---

## Window Management

### Resizing

- Window is resizable
- Preview area expands to fill available space

### Default Size

- Adapts to screen size (90% of screen height)
- Maximum: 1200 × 1000 pixels
- Centered on screen

---

## Status Indicators

### Button States

- **Enabled** (normal color): Can be clicked
- **Disabled** (grayed out): Cannot be clicked
  - Generate: Disabled during processing
  - Stop: Disabled when not processing
  - Adjust/Correlation: Always enabled

### Progress Feedback

- **Text updates**: Real-time messages
- **Frame counter**: Current frame / total frames
- **Preview updates**: Visual confirmation of progress
- **Window title**: Shows current frame during processing

---

## Tips for Efficient Use

### Before Processing

1. ✅ Verify file paths are correct
2. ✅ Check parameter values
3. ✅ Select desired output formats
4. ✅ Save configuration if you'll use same settings again or share with others

### During Processing

- Monitor progress text for errors
- Watch preview to verify quality
- Can stop if parameters are wrong

### After Processing

- Use slider to review all frames
- Check output directory for files
- Use "Adjust Existing Kymograph" if colors need tweaking
- Run "Correlation Analysis" if analyzing multiple channels

---

## Common Workflows

### Single Analysis
```
Load files → Set parameters → Generate → View results
```

### Batch Processing (same parameters)
```
Save config → Process dataset 1 → Load config → 
Process dataset 2 → Load config → Process dataset 3...
```

Please see [Python API section](https://github.com/tatsatb/membrane-kymograph-generator/wiki/Advanced-Usage:-Python-API) for advanced batch processing details.


### Complete Analysis
```
Generate → Review frames → Adjust visualization → 
Run correlation → Export results
```

---

## Next Steps
- **Want to learn more?** → Check out the [Input and Output Files](Input-and-Output-Files) page to understand supported formats and file handling.
- **Need help with configuration files?** → See the [Configuration Files](Config-File) page for saving/loading settings.
- **Looking to automate with custom Python scripts?** → Explore the [Python API](https://github.com/tatsatb/membrane-kymograph-generator/wiki/Advanced-Usage:-Python-API) for scripting and batch processing.
- **Questions? Something else?** → Please feel free to [open an issue](https://github.com/tatsatb/membrane-kymograph-generator/issues) or join the [Discussion Forum](https://github.com/tatsatb/membrane-kymograph-generator/discussions).