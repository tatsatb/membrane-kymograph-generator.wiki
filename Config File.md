# Configuration Files

A configuration file (in .ini format) can be used to save and load processing parameters for reproducible analysis and efficient processing.

During batch processing using the Python API, .csv configuration files can be loaded programmatically to apply consistent settings across multiple datasets. For more details on that, see the [Method 2 in batch processing](https://github.com/tatsatb/membrane-kymograph-generator/wiki/Advanced-Usage:-Python-API#batch-processing). This document focuses on using configuration files with the GUI application.

---

## Overview

Configuration files allow you to:
- **Save** current parameter settings
- **Load** previous settings
- **Share and Standardize** parameters with collaborators or across experiments
- **Document** analysis parameters for publications
- **Optimize** analyses without manual re-entry of input images and parameters

**File format**: .ini (plain text configuration file format)

---

## Saving Configuration


1. Set all parameters in main GUI:

   - Image Path
   - Mask Path
   - Membrane width
   - Number of channels
   - Colormap
   - Output formats

2. Click **"Save Config"** button

3. Choose filename and location:
   - Example: `RBD_PH_experiment1_cell1.ini`

4. Click **Save**

**Success**: Confirmation dialog appears

---

## Loading Configuration

### When to Load


1. Click **"Load Config"** button

2. Select `.ini` file

3. Click **Open**

**Result**: All parameter fields automatically populated

**Note**: File paths are loaded too (make sure files still exist at those locations)

---

## Configuration File Format


**Example configuration file**:

```ini
[Parameters]
image_path = /path/to/image.tif
mask_path = /path/to/mask.tif
l_perp = 8
n_channels = 2
colormap = Default
```

### Sections and Keys

**[Parameters] section**:

| Key | Description | Type | Example |
|-----|-------------|------|---------|
| `image_path` | Path to image file | string | `/home/user/data/image.tif` |
| `mask_path` | Path to mask file | string | `/home/user/data/mask.tif` |
| `l_perp` | Membrane width in pixels | integer | `8` |
| `n_channels` | Number of channels | integer | `2` |
| `colormap` | Colormap name | string | `Default`, `viridis`, etc. |


### File Paths

**Absolute paths**:
```ini
image_path = /home/user/experiments/2025/image.tif
mask_path = /home/user/experiments/2025/mask.tif
```

**Platform-specific**:

```ini
# Windows
image_path = C:\Users\Name\Documents\image.tif

# macOS/Linux
image_path = /Users/name/Documents/image.tif
```

**Important**: Paths are saved as absolute paths. May need updating when sharing between machines.

---

## Manual Editing

Manual Editing of Configuration Files is possible using any text editor, but it is not recommended to avoid syntax errors.

If you choose to edit manually, make sure that, parameters are valid:

```python
# membrane width
3 <= l_perp <= 15

# channels
1 <= n_channels <= 10

# colormap (must match one of these)
colormap in ['Default', 'viridis', 'plasma', 'inferno', 
             'magma', 'cividis', 'Greys', 'jet', 'turbo',
             'gnuplot', 'gnuplot2']

```

---

**Questions?** → Please feel free to [open an issue](https://github.com/tatsatb/membrane-kymograph-generator/issues) or join the [Discussion Forum](https://github.com/tatsatb/membrane-kymograph-generator/discussions).

