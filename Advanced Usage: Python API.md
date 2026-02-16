# Python API Reference

This page delineates the complete Python API for _Membrane Kymograph Generator_, from basic usage to advanced batch processing and custom downstream analysis.

---

## Table of Contents

1. [Installation](#installation)
2. [Quick Start](#quick-start)
3. [Batch Processing](#batch-processing)
4. [Spatiotemporal Quantification](#spatiotemporal-quantification)
5. [Visualization](#visualization)
6. [Advanced Usage](#advanced-export-formats)
7. [Complete Examples](#a-couple-of-good-examples)
8. [API Reference](#api-reference)
9. [Troubleshooting](#troubleshooting)
---

## Installation

To use the Python API, install the `membrane-kymograph` package via PyPI or from source. 

While not strictly necessary, it is **strongly recommended** to use a virtual environment to manage dependencies. Please create and activate a virtual environment before installation, using any of your favorite environment managers (e.g., `venv`, `conda`, `virtualenv`, `pyenv`, `poetry`, `mise`, etc.).


### From PyPI

```bash
pip install membrane-kymograph
```

### From Source

```bash
git clone https://github.com/tatsatb/membrane-kymograph-generator.git
cd membrane-kymograph-generator
pip install -e .[dev] # for zsh, use pip install -e ".[dev]"
```

### Verify Installation

```python
import membrane_kymograph
print(membrane_kymograph.__version__)
```

---

## Quick Start

### Single File Processing

```python
from membrane_kymograph import KymographProcessor

# Initialize processor
processor = KymographProcessor()

# Process single file
processor.process(
    image_path='image.tif',
    mask_path='mask.tif',
    l_perp=8,
    n_channels=2,
    colormap='viridis',
    save_formats=['png', 'svg']
)
```

### Output Location

> [!TIP]
> **Important**: The `process()` method creates output directories (`Kymo_Processed_Data/` and `Kymo_Temporary_Images/`) in the **same directory** as the input image file. There is no `output_dir` or similar parameters. Please arrange your file structure accordingly.

**Example**:
```python
# If image is at: data/cell_001.tif
# Output will be: data/Kymo_Processed_Data/
processor.process('data/cell_001.tif', 'data/cell_001_mask.tif')
```

---

## Batch Processing

> [!NOTE]
> **IMPORTANT: Put your image and mask files in a directory (e.g., `./data/`), ensuring masks follow the naming convention: `{image}_mask.tif`.**



```python
from pathlib import Path
import shutil
from membrane_kymograph import KymographProcessor

processor = KymographProcessor()
data_dir = Path('./data')
work_dir = Path('./batch_work')
work_dir.mkdir(exist_ok=True)

# Find all image/mask pairs
for img in data_dir.glob('*.tif'):
    if '_mask' in img.name:
        continue
    
    mask = img.parent / f"{img.stem}_mask.tif"
    if not mask.exists():
        print(f"⚠ Skipping {img.name}: mask not found")
        continue
    
    # Create unique directory for this file
    cell_dir = work_dir / img.stem
    cell_dir.mkdir(exist_ok=True)
    
    # Copy files to unique directory
    img_copy = cell_dir / 'image.tif'
    mask_copy = cell_dir / 'mask.tif'
    shutil.copy(img, img_copy)
    shutil.copy(mask, mask_copy)
    
    print(f"✓ Processing: {img.name}")
    processor.process(
        image_path=str(img_copy),
        mask_path=str(mask_copy),
        l_perp=8,
        n_channels=2
    )
    print(f"  → Output: {cell_dir}/Kymo_Processed_Data/")

print(f"\n✓ Complete! Results in: {work_dir}")
```

**Directory structure created**:
```
batch_work/
├── cell_001/
│   ├── image.tif
│   ├── mask.tif
│   └── Kymo_Processed_Data/
│       ├── kymo_channel_1.png
│       ├── kymo_channel_1.npy
│       └── ...
├── cell_002/
│   ├── image.tif
│   ├── mask.tif
│   └── Kymo_Processed_Data/
└── cell_003/
    └── ...
```

### Skip Already Processed Files

```python
from pathlib import Path
import shutil
from membrane_kymograph import KymographProcessor

processor = KymographProcessor()
data_dir = Path('./data')
work_dir = Path('./batch_work')
work_dir.mkdir(exist_ok=True)

processed_count = 0
skipped_count = 0

for img in data_dir.glob('*.tif'):
    if '_mask' in img.name:
        continue
    
    mask = img.parent / f"{img.stem}_mask.tif"
    if not mask.exists():
        continue
    
    cell_dir = work_dir / img.stem
    output_dir = cell_dir / 'Kymo_Processed_Data'
    
    # Check if already processed
    if output_dir.exists():
        kymo_files = list(output_dir.glob('kymo_channel_*.npy'))
        if kymo_files:
            print(f"⊘ Skipping {img.name}: already processed")
            skipped_count += 1
            continue
    
    # Setup directory
    cell_dir.mkdir(exist_ok=True)
    img_copy = cell_dir / 'image.tif'
    mask_copy = cell_dir / 'mask.tif'
    
    if not img_copy.exists():
        shutil.copy(img, img_copy)
    if not mask_copy.exists():
        shutil.copy(mask, mask_copy)
    
    print(f"▶ Processing: {img.name}")
    processor.process(
        image_path=str(img_copy),
        mask_path=str(mask_copy),
        l_perp=8,
        n_channels=2
    )
    processed_count += 1

print(f"\n✓ Complete: {processed_count} processed, {skipped_count} skipped")
```

### Error Handling

```python
from pathlib import Path
import shutil
import traceback
from membrane_kymograph import KymographProcessor

processor = KymographProcessor()
data_dir = Path('./data')
work_dir = Path('./batch_work')
work_dir.mkdir(exist_ok=True)

success_cells = []
failed_cells = []

for img in data_dir.glob('*.tif'):
    if '_mask' in img.name:
        continue
    
    mask = img.parent / f"{img.stem}_mask.tif"
    if not mask.exists():
        failed_cells.append((img.name, "Mask not found"))
        continue
    
    cell_dir = work_dir / img.stem
    cell_dir.mkdir(exist_ok=True)
    
    img_copy = cell_dir / 'image.tif'
    mask_copy = cell_dir / 'mask.tif'
    shutil.copy(img, img_copy)
    shutil.copy(mask, mask_copy)
    
    print(f"Processing: {img.name}")
    
    try:
        processor.process(
            image_path=str(img_copy),
            mask_path=str(mask_copy),
            l_perp=8,
            n_channels=2
        )
        print(f"  ✓ Success")
        success_cells.append(img.name)
        
    except Exception as e:
        print(f"  ✗ Failed: {e}")
        failed_cells.append((img.name, str(e)))
        
        # Save error log
        error_log = cell_dir / f"error_{img.stem}.log"
        with open(error_log, 'w') as f:
            f.write(traceback.format_exc())

# Summary
print("\n" + "="*60)
print("BATCH PROCESSING SUMMARY")
print("="*60)
print(f"Total: {len(success_cells) + len(failed_cells)}")
print(f"✓ Success: {len(success_cells)}")
print(f"✗ Failed: {len(failed_cells)}")

if failed_cells:
    print("\nFailed files:")
    for filename, error in failed_cells:
        print(f"  - {filename}: {error}")
```

### Different Parameters Per Image

**Use case**: Different images need different settings (e.g., varying channel counumbers, membrane widths, colormaps, etc.).

**Method 1: Configuration dictionary** (easy, but less scalable):

```python
from pathlib import Path
import shutil
from membrane_kymograph import KymographProcessor

processor = KymographProcessor()
data_dir = Path('./data')
work_dir = Path('./batch_work')
work_dir.mkdir(exist_ok=True)

# Define parameters per file
file_params = {
    'cell_001': {'l_perp': 8, 'n_channels': 1},   # Single channel
    'cell_002': {'l_perp': 10, 'n_channels': 2},  # Two channels
    'cell_003': {'l_perp': 6, 'n_channels': 3},   # Three channels
    'cell_004': {'l_perp': 8, 'n_channels': 2},   # Two channels
}

# Default parameters for files not in dictionary
default_params = {'l_perp': 8, 'n_channels': 2}

for img in data_dir.glob('*.tif'):
    if '_mask' in img.name:
        continue
    
    mask = img.parent / f"{img.stem}_mask.tif"
    if not mask.exists():
        continue
    
    # Get parameters for this file
    params = file_params.get(img.stem, default_params)
    
    # Setup directory
    cell_dir = work_dir / img.stem
    cell_dir.mkdir(exist_ok=True)
    
    img_copy = cell_dir / 'image.tif'
    mask_copy = cell_dir / 'mask.tif'
    shutil.copy(img, img_copy)
    shutil.copy(mask, mask_copy)
    
    print(f"Processing {img.name}: l_perp={params['l_perp']}, n_channels={params['n_channels']}")
    processor.process(
        image_path=str(img_copy),
        mask_path=str(mask_copy),
        **params  # Unpack parameters
    )
```


**Method 2: Using a CSV configuration file** (more scalable, recommended for large datasets):


```python
from pathlib import Path
import shutil
import pandas as pd
from membrane_kymograph import KymographProcessor

processor = KymographProcessor()
data_dir = Path('./data')
work_dir = Path('./batch_work')
work_dir.mkdir(exist_ok=True)

# Load configuration from CSV
# CSV format: filename,l_perp,n_channels,colormap
config_df = pd.read_csv('batch_config.csv')

for _, row in config_df.iterrows():
    img_name = row['filename']
    img = data_dir / img_name
    
    if not img.exists():
        print(f"⚠ Skipping {img_name}: file not found")
        continue
    
    mask = img.parent / f"{img.stem}_mask.tif"
    if not mask.exists():
        print(f"⚠ Skipping {img_name}: mask not found")
        continue
    
    # Setup directory
    cell_dir = work_dir / img.stem
    cell_dir.mkdir(exist_ok=True)
    
    img_copy = cell_dir / 'image.tif'
    mask_copy = cell_dir / 'mask.tif'
    shutil.copy(img, img_copy)
    shutil.copy(mask, mask_copy)
    
    print(f"Processing {img_name}: l_perp={row['l_perp']}, n_channels={row['n_channels']}")
    processor.process(
        image_path=str(img_copy),
        mask_path=str(mask_copy),
        l_perp=int(row['l_perp']),
        n_channels=int(row['n_channels']),
        colormap=row['colormap'] if pd.notna(row['colormap']) else 'Default'
    )

print(f"\n✓ Processed {len(config_df)} files from config")
```

**Example CSV file** (`batch_config.csv`):

```csv
filename,l_perp,n_channels,colormap
cell_001.tif,8,1,viridis
cell_002.tif,10,2,plasma
cell_003.tif,6,3,inferno
cell_004.tif,8,2,viridis
```

### Progress Tracking

```bash
pip install tqdm
```

```python
from pathlib import Path
import shutil
from tqdm import tqdm
from membrane_kymograph import KymographProcessor

processor = KymographProcessor()
data_dir = Path('./data')
work_dir = Path('./batch_work')
work_dir.mkdir(exist_ok=True)

# Find all files
image_files = [f for f in data_dir.glob('*.tif') if '_mask' not in f.name]

# Process with progress bar
for img in tqdm(image_files, desc="Processing kymographs"):
    mask = img.parent / f"{img.stem}_mask.tif"
    if not mask.exists():
        continue
    
    cell_dir = work_dir / img.stem
    cell_dir.mkdir(exist_ok=True)
    
    img_copy = cell_dir / 'image.tif'
    mask_copy = cell_dir / 'mask.tif'
    shutil.copy(img, img_copy)
    shutil.copy(mask, mask_copy)
    
    processor.process(
        image_path=str(img_copy),
        mask_path=str(mask_copy),
        l_perp=8,
        n_channels=2
    )
```


---

## Spatiotemporal Quantification

### Temporal Analysis

```python
import numpy as np
import matplotlib.pyplot as plt

kymo = np.load('kymo_channel_1_smooth.npy')

# Extract intensity over time at specific position
position = 100
temporal_profile = kymo[position, :]

plt.figure(figsize=(10, 4))
plt.plot(temporal_profile)
plt.xlabel('Time (frames)')
plt.ylabel('Intensity')
plt.title(f'Temporal Profile at Position {position}')
plt.grid(True, alpha=0.3)
plt.show(block=False)
plt.savefig('temporal_profile.png', dpi=300)

# Extract multiple positions and plot mean ± SEM
from scipy import stats
positions = range(175, 186)  
temporal_profiles = kymo[positions, :] 


mean_profile = np.mean(temporal_profiles, axis=0)
sem_profile = stats.sem(temporal_profiles, axis=0)


plt.figure(figsize=(10, 4))
frames = np.arange(len(mean_profile))
plt.plot(frames, mean_profile, 'b-', linewidth=2, label='Mean')
plt.fill_between(frames, 
                 mean_profile - sem_profile, 
                 mean_profile + sem_profile,
                 alpha=0.3, color='b', label='SEM')
plt.xlabel('Time (frames)')
plt.ylabel('Intensity')
plt.title(f'Temporal Profile (Positions {positions[0]}-{positions[-1]}): Mean ± SEM')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show(block=False)
plt.savefig('temporal_profile_mean_sem.png', dpi=300)
```

### Spatial Analysis

```python
import numpy as np
import matplotlib.pyplot as plt

kymo = np.load('kymo_channel_1_smooth.npy')

# Extract intensity along membrane at specific time
timepoint = 50
spatial_profile = kymo[:, timepoint]

plt.figure(figsize=(10, 4))
plt.plot(spatial_profile)
plt.xlabel('Membrane Position (pixels)')
plt.ylabel('Intensity')
plt.title(f'Spatial Profile at Time {timepoint}')
plt.grid(True, alpha=0.3)
plt.show(block=False)
plt.savefig('spatial_profile.png', dpi=300)
```

---

## Visualization

### Basic Plotting

```python
import numpy as np
import matplotlib.pyplot as plt

kymo = np.load('kymo_channel_1.npy')

fig, ax = plt.subplots(figsize=(10, 6))
im = ax.imshow(kymo, aspect='auto', cmap='viridis')
ax.set_xlabel('Membrane Position (pixels)')
ax.set_ylabel('Time (frames)')
ax.set_title('Kymograph - Channel 1')
plt.colorbar(im, ax=ax, label='Intensity')
plt.tight_layout()
plt.savefig('kymograph.png', dpi=300)
```

### Custom Color Limits

```python
import numpy as np
import matplotlib.pyplot as plt

kymo = np.load('kymo_channel_1.npy')

# Custom limits (e.g., 5th-95th percentile)
vmin = np.percentile(kymo, 5)
vmax = np.percentile(kymo, 95)

fig, ax = plt.subplots(figsize=(10, 6))
im = ax.imshow(kymo, aspect='auto', cmap='plasma', vmin=vmin, vmax=vmax)
ax.set_xlabel('Position')
ax.set_ylabel('Time')
plt.colorbar(im, ax=ax)
plt.savefig('kymo_custom.png', dpi=300)
```

---

## Advanced Export Formats


#### CSV
```python
import pandas as pd

kymo = np.load('kymo_channel_1.npy')
df = pd.DataFrame(kymo)
df.to_csv('kymo_channel_1.csv', index=False)
```

#### EXCEL
```python
import pandas as pd

kymo = np.load('kymo_channel_1.npy')
df = pd.DataFrame(kymo)
df.to_excel('kymo_channel_1.xlsx', index=False)
```

#### MATLAB
```python
from scipy.io import savemat

kymo = np.load('kymo_channel_1.npy')
savemat('kymo_channel_1.mat', {'kymo': kymo})
```


---

## A couple of good examples

### (Almost) Production-ready batch processing Script

```python
#!/usr/bin/env python
"""
Production-ready batch kymograph processing with error handling,
progress tracking, and statistics collection.
"""

from pathlib import Path
import shutil
import numpy as np
import pandas as pd
import logging
from datetime import datetime
from tqdm import tqdm
from membrane_kymograph import KymographProcessor

# Setup logging
timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(f'batch_processing_{timestamp}.log'),
        logging.StreamHandler()
    ]
)
logger = logging.getLogger(__name__)

def process_batch(data_dir, work_dir, l_perp=8, n_channels=2):
    """Process all images in data_dir."""
    
    processor = KymographProcessor()
    work_dir.mkdir(exist_ok=True)
    
    # Find files
    image_files = [f for f in data_dir.glob('*.tif') if '_mask' not in f.name]
    logger.info(f"Found {len(image_files)} image files")
    
    results = []
    stats_list = []
    
    for img in tqdm(image_files, desc="Processing"):
        mask = img.parent / f"{img.stem}_mask.tif"
        
        if not mask.exists():
            logger.warning(f"Mask not found for {img.name}")
            results.append({'file': img.name, 'status': 'failed', 'error': 'Mask not found'})
            continue
        
        cell_dir = work_dir / img.stem
        output_dir = cell_dir / 'Kymo_Processed_Data'
        
        # Skip if already processed
        if output_dir.exists() and list(output_dir.glob('kymo_channel_*.npy')):
            logger.info(f"Skipping {img.name}: already processed")
            results.append({'file': img.name, 'status': 'skipped', 'error': None})
            continue
        
        # Setup directory
        cell_dir.mkdir(exist_ok=True)
        img_copy = cell_dir / 'image.tif'
        mask_copy = cell_dir / 'mask.tif'
        
        try:
            # Copy files
            if not img_copy.exists():
                shutil.copy(img, img_copy)
            if not mask_copy.exists():
                shutil.copy(mask, mask_copy)
            
            # Process
            processor.process(
                image_path=str(img_copy),
                mask_path=str(mask_copy),
                l_perp=l_perp,
                n_channels=n_channels
            )
            
            logger.info(f"✓ Processed {img.name}")
            results.append({'file': img.name, 'status': 'success', 'error': None})
            
            # Collect statistics
            for ch in range(1, n_channels + 1):
                kymo_file = output_dir / f'kymo_channel_{ch}.npy'
                if kymo_file.exists():
                    kymo = np.load(kymo_file)
                    stats = {
                        'cell': img.stem,
                        'channel': ch,
                        'n_timepoints': kymo.shape[0],
                        'n_positions': kymo.shape[1],
                        'mean': np.mean(kymo),
                        'std': np.std(kymo),
                        'min': np.min(kymo),
                        'max': np.max(kymo),
                        'median': np.median(kymo),
                    }
                    stats_list.append(stats)
            
        except Exception as e:
            logger.error(f"✗ Failed {img.name}: {e}")
            results.append({'file': img.name, 'status': 'failed', 'error': str(e)})
    
    # Save results
    df_results = pd.DataFrame(results)
    df_results.to_csv(work_dir / 'processing_results.csv', index=False)
    
    if stats_list:
        df_stats = pd.DataFrame(stats_list)
        df_stats.to_csv(work_dir / 'kymograph_statistics.csv', index=False)
    
    # Summary
    success = sum(1 for r in results if r['status'] == 'success')
    failed = sum(1 for r in results if r['status'] == 'failed')
    skipped = sum(1 for r in results if r['status'] == 'skipped')
    
    logger.info("="*60)
    logger.info("PROCESSING COMPLETE")
    logger.info("="*60)
    logger.info(f"Total: {len(results)}")
    logger.info(f"✓ Success: {success}")
    logger.info(f"⊘ Skipped: {skipped}")
    logger.info(f"✗ Failed: {failed}")
    
    return df_results, df_stats if stats_list else None

if __name__ == '__main__':
    data_dir = Path('./data')
    work_dir = Path('./batch_results')
    
    results, stats = process_batch(
        data_dir=data_dir,
        work_dir=work_dir,
        l_perp=8,
        n_channels=2
    )
    
    print(f"\n✓ Results saved to: {work_dir}")
```

### Variable Parameters with CSV Config

```python
#!/usr/bin/env python
"""
Batch processing with per-file parameter configuration from CSV.
Allows different n_channels, l_perp, colormap for each image.
"""

from pathlib import Path
import shutil
import pandas as pd
import logging
from datetime import datetime
from tqdm import tqdm
from membrane_kymograph import KymographProcessor

# Setup logging
timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(f'batch_processing_{timestamp}.log'),
        logging.StreamHandler()
    ]
)
logger = logging.getLogger(__name__)

def process_batch_with_config(data_dir, work_dir, config_file):
    """Process images with individual parameters from CSV config."""
    
    processor = KymographProcessor()
    work_dir.mkdir(exist_ok=True)
    
    # Load configuration
    # CSV columns: filename, l_perp, n_channels, colormap
    config_df = pd.read_csv(config_file)
    logger.info(f"Loaded config for {len(config_df)} files from {config_file}")
    
    results = []
    
    for idx, row in tqdm(config_df.iterrows(), total=len(config_df), desc="Processing"):
        img_name = row['filename']
        img = data_dir / img_name
        
        if not img.exists():
            logger.warning(f"Image not found: {img_name}")
            results.append({'file': img_name, 'status': 'failed', 'error': 'Image not found'})
            continue
        
        mask = img.parent / f"{img.stem}_mask.tif"
        if not mask.exists():
            logger.warning(f"Mask not found for {img_name}")
            results.append({'file': img_name, 'status': 'failed', 'error': 'Mask not found'})
            continue
        
        cell_dir = work_dir / img.stem
        output_dir = cell_dir / 'Kymo_Processed_Data'
        
        # Skip if already processed
        if output_dir.exists() and list(output_dir.glob('kymo_channel_*.npy')):
            logger.info(f"Skipping {img_name}: already processed")
            results.append({'file': img_name, 'status': 'skipped', 'error': None})
            continue
        
        # Setup directory
        cell_dir.mkdir(exist_ok=True)
        img_copy = cell_dir / 'image.tif'
        mask_copy = cell_dir / 'mask.tif'
        
        try:
            # Copy files
            if not img_copy.exists():
                shutil.copy(img, img_copy)
            if not mask_copy.exists():
                shutil.copy(mask, mask_copy)
            
            # Get parameters from config
            l_perp = int(row['l_perp'])
            n_channels = int(row['n_channels'])
            colormap = row['colormap'] if pd.notna(row['colormap']) else 'Default'
            
            logger.info(f"Processing {img_name}: l_perp={l_perp}, n_channels={n_channels}, colormap={colormap}")
            
            # Process with custom parameters
            processor.process(
                image_path=str(img_copy),
                mask_path=str(mask_copy),
                l_perp=l_perp,
                n_channels=n_channels,
                colormap=colormap
            )
            
            logger.info(f"✓ Processed {img_name}")
            results.append({
                'file': img_name, 
                'status': 'success', 
                'error': None,
                'l_perp': l_perp,
                'n_channels': n_channels
            })
            
        except Exception as e:
            logger.error(f"✗ Failed {img_name}: {e}")
            results.append({'file': img_name, 'status': 'failed', 'error': str(e)})
    
    # Save results
    df_results = pd.DataFrame(results)
    df_results.to_csv(work_dir / 'processing_results.csv', index=False)
    
    # Summary
    success = sum(1 for r in results if r['status'] == 'success')
    failed = sum(1 for r in results if r['status'] == 'failed')
    skipped = sum(1 for r in results if r['status'] == 'skipped')
    
    logger.info("="*60)
    logger.info("PROCESSING COMPLETE")
    logger.info("="*60)
    logger.info(f"Total: {len(results)}")
    logger.info(f"✓ Success: {success}")
    logger.info(f"⊘ Skipped: {skipped}")
    logger.info(f"✗ Failed: {failed}")
    
    return df_results

if __name__ == '__main__':
    data_dir = Path('./data')
    work_dir = Path('./batch_results')
    config_file = Path('./batch_config.csv')
    
    results = process_batch_with_config(
        data_dir=data_dir,
        work_dir=work_dir,
        config_file=config_file
    )
    
    print(f"\n✓ Results saved to: {work_dir}")
```

**Example configuration file** (`batch_config.csv`):
```csv
filename,l_perp,n_channels,colormap
cell_001.tif,8,1,viridis
cell_002.tif,10,2,plasma
cell_003.tif,6,3,inferno
cell_004.tif,8,2,Default
cell_005.tif,12,1,magma
```

---

## API Reference

### KymographProcessor

**Constructor**:
```python
processor = KymographProcessor()
```

**Methods**:

#### `process()`

Generate kymograph from image and mask.

```python
def process(
    image_path: str,
    mask_path: str,
    l_perp: int = 8,
    colormap: str = 'Default',
    n_channels: int = 1,
    save_formats: List[str] = None
) -> Dict[str, Any]
```

**Parameters**:
- `image_path` (str): Path to TIFF image file
- `mask_path` (str): Path to TIFF mask file (same dimensions as image; use `_mask` suffix for naming this binarized file)
- `l_perp` (int): Membrane width in pixels (default: 8)
- `colormap` (str): Matplotlib colormap name (default: 'Default')
- `n_channels` (int): Number of channels (default: 1)
- `save_formats` (List[str]): Output formats: 'png', 'svg', 'pdf' (default: ['png', 'svg'])

**Returns**:
- `Dict[str, Any]`: Dictionary with kymograph data

**Output Location**:
- Creates `Kymo_Processed_Data/` and `Kymo_Temporary_Images/` in same directory as input image

---

## Troubleshooting

### Error: Out of Memory

**Problem**: Processing large files runs out of memory.

**Solution**: Process files sequentially or reduce parallel jobs.

### Error: Mask Not Found

**Problem**: Mask file missing or wrong naming.

**Solution**: Ensure mask files follow naming convention: `{image}_mask.tif`


---

**Questions?** → Please feel free to [open an issue](https://github.com/tatsatb/membrane-kymograph-generator/issues) or join the [Discussion Forum](https://github.com/tatsatb/membrane-kymograph-generator/discussions)
