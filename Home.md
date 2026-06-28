# Membrane Kymograph Generator Documentation

[![DOI](https://img.shields.io/badge/DOI-10.1093%2Fbioinformatics%2Fbtag400-3b7ba0?style=for-the-badge)](https://doi.org/10.1093/bioinformatics/btag400)
[![PMID](https://img.shields.io/badge/PMID-42316814-bd2736?style=for-the-badge)](https://pubmed.ncbi.nlm.nih.gov/42316814/)

Welcome to the Membrane Kymograph Generator documentation! This free and open-source cross-platform tool helps you create and analyze membrane kymographs from live-cell time-lapse microscopy images.

This page provides an overview of the documentation structure and quick links to key resources.



## Getting Started

- [QuickStart Tutorial](QuickStart) - Generate your first kymograph in 5 minutes.
- [Installation Guide](Installation) - In-depth installation instructions. Use standalone executables for Windows, macOS, or Linux. Or use via pip inside a Python environment.

## User Guides

- [GUI Functionalities](GUI-Overview) - Understanding the interface and all the features. 
- [Input and Output Files](Input-and-Output-Files) - Supported formats and file handling. 
- [Configuration Files](Config-File) - Save and load your settings for reproducible analysis.

## Advanced Topics

- [Advanced Usage: Python API](https://github.com/tatsatb/membrane-kymograph-generator/wiki/Advanced-Usage:-Python-API) - Perform batch processing for large datasets, integrate kymograph generation into your own Python scripts, and create custom downstream analysis pipelines (examples provided).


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


If you use this software in your research, please cite the following publication:

> Tatsat Banerjee, Bedri Abubaker-Sharif, Peter N Devreotes, Pablo A Iglesias, "Membrane Kymograph Generator: a cross-platform GUI software for automated generation and analysis of kymographs along dynamic cell boundaries", _Bioinformatics_, Volume 42, Issue 6, btag400 (2026). DOI: [10.1093/bioinformatics/btag400](https://doi.org/10.1093/bioinformatics/btag400). PMID: [42316814](https://pubmed.ncbi.nlm.nih.gov/42316814/). PMCID: [PMC13310011](https://pmc.ncbi.nlm.nih.gov/articles/PMC13310011/).

You can use the following BibTeX entry: 

```bibtex
@article{Banerjee2026membrane,
title={Membrane Kymograph Generator: a cross-platform GUI software for automated generation and analysis of kymographs along dynamic cell boundaries},
author={Banerjee, Tatsat and Abubaker-Sharif, Bedri and Devreotes, Peter N and Iglesias, Pablo A},
journal={Bioinformatics},
volume={42},
number={6},
pages={btag400},
year={2026},
PMID={42316814}
}

```


--- 

## License

Copyright © 2025 Tatsat Banerjee, Bedri Abubaker-Sharif, Peter N. Devreotes, and Pablo A. Iglesias.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see https://www.gnu.org/licenses/.

---


