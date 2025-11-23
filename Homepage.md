# Membrane Kymograph Generator Documentation

Welcome to the Membrane Kymograph Generator documentation! This free and open-source cross-platform tool helps you create and analyze membrane kymographs from live-cell time-lapse microscopy images.

This page provides an overview of the documentation structure and quick links to key resources.



## Getting Started

- [QuickStart Tutorial](QuickStart) - Generate your first kymograph in 5 minutes.
- [Installation Guide](Installation) - In-depth installation instructions. Use standalone executables for Windows, macOS, or Linux. Or use via pip inside a Python environment.

## User Guides

- [GUI Functionalities](GUI-Overview) - Understanding the interface and all the features. 
- [Input and Output Files](Input-Output-Files.md) - Supported formats and file handling. 
- [Configuration Files](Configuration-Files.md) - Save and load your settings for reproducible analysis.

## Advanced Topics

- [Advanced Usage: Python API](https://github.com/tatsatb/membrane-kymograph-generator/wiki/Advanced-Usage:-Python-API) - Perform batch processing for large datasets and integrate kymograph generation into your own Python scripts. Programmatic access to all features and provides examples for cutsom downstream analysis pipelines.


## Example Workflow

```
1. Prepare your data
   └─ Multi-channel time-lapse TIFF stack
   └─ Binary mask defining cell boundary

2. Load files in GUI
   └─ Select image and mask
   └─ Set parameters (membrane width, channels, etc.)
   └─ Use config files to load/save settings

3. Generate kymographs
   └─ Process all channels
   └─ Preview results in real-time
   └─ View kymographs in GUI and also on your file manager

4. Analyze results
   └─ Adjust color limits if needed
   └─ Run correlation analysis
   └─ Export publication-ready figures

5. (Optional) Automate with Python API
   └─ Write scripts to batch process multiple datasets
   └─ Integrate kymograph generation into custom analysis pipelines

```

## Important Links

- **Found a bug?** [Report it on GitHub](https://github.com/tatsatb/membrane-kymograph-generator/issues).
- **Have a question? Need some help? Request a new feature or support** Join the [Discussion Forum](https://github.com/tatsatb/membrane-kymograph-generator/discussions). 
- **Want to view the source code or contribute?** See the [GitHub Repository](https://github.com/tatsatb/membrane-kymograph-generator).
- **Want to learn how this software actually works or cite this tool in your research?** See the Citation section below.


## Citation

If you use this software in your research, please cite:

> Membrane Kymograph Generator: A cross-platform GUI software for automated generation and analysis of kymographs along dynamic cell boundaries. [Preprint coming soon]

--- 

## License

Copyright © 2025 Tatsat Banerjee, Bedri Abubaker-Sharif, Peter N. Devreotes, and Pablo A. Iglesias.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see https://www.gnu.org/licenses/.

---


