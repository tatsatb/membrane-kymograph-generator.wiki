# Installation Guide

This guide covers installation of _Membrane Kymograph Generator_ on all supported platforms: Windows, Linux, and macOS.

Note that there are two main installation methods: standalone executables (recommended for most users) and Python package installation (for developers and advanced users). 

> [!NOTE]
> **IMPORTANT**: If you are using standalone executables, please make sure to download the correct version for your operating system and architecture. The x86_64 (Intel/AMD) users should grab the x86_64 version (filenames with `x64`) and ARM64 (Apple Silicon, Raspberry Pi) users should grab the ARM64 version (filenames with `arm64` or `aarch64`) from the [release page](https://github.com/tatsatb/membrane-kymograph-generator/releases/latest).

---

## Table of Contents

- [Choose Your Installation Method](#choose-your-installation-method)
    - [1. Standalone Executables (Recommended)](#1-standalone-executables-recommended)
    - [2. Python Package (Advanced)](#2-python-package-advanced)
- [Windows Installation](#windows-installation)
    - [Method 1: EXE Installer (Recommended)](#method-1-exe-installer-recommended)
    - [Method 2: Portable ZIP](#method-2-portable-zip)
    - [Troubleshooting Windows Installation](#troubleshooting-windows-installation)
- [macOS Installation](#macos-installation)
    - [Method 1: DMG Installer (Recommended)](#method-1-dmg-installer-recommended)
    - [Method 2: Using Homebrew](#method-2-using-homebrew)
    - [Troubleshooting macOS Installation](#troubleshooting-macos-installation)
- [Linux Installation](#linux-installation)
    - [Method 1: AppImage (Recommended)](#method-1-appimage-recommended)
    - [Method 2: System-wide Installation](#method-2-system-wide-installation)
    - [Method 3: Run from Tarball (No Installation)](#method-3-run-from-tarball-no-installation)
    - [Troubleshooting Linux Installation](#troubleshooting-linux-installation)
- [Python Package Installation](#python-package-installation)
    - [Requirements](#requirements)
    - [Installation](#installation)
    - [Launching the GUI Application from Python Package](#launching-the-gui-application-from-python-package)
    - [Verifying Installation](#verifying-installation)
- [Next Steps](#next-steps)

---


## Choose Your Installation Method: 

### 1. Standalone Executables (Recommended)

**No Python is required!** Download pre-built executables for your platform.

- ✅ Easy installation
- ✅ No dependencies to manage
- ✅ Works immediately
- ✅ Includes GUI

For standalone executables, there are two main options:

- Method 1. System-wide installers (Integrates with OS, Start Menu, desktop shortcuts, etc. Recommended for most users).

- Method 2. Portable versions (no installation needed, just run from any folder)

Please see the sections below for detailed instructions for each operating system.

### 2. Python Package (Advanced)

For developers or users who prefer pip installation.

- ✅ Integrate with existing Python environment
- ✅ Offers built-in Python API access to Membrane Kymograph Generator features
- ✅ Update via pip
- ❌ Requires Python 3.10+, pip, and a virtual environment manager (recommended) installed on the system.

You can either install from PyPI or install from the source by cloning the GitHub repository and installing in editable mode.

---

## Windows Installation

### Method 1: EXE Installer (Recommended)

1. **Download the installer**
   - Go to [Releases](https://github.com/tatsatb/membrane-kymograph-generator/releases/latest) page. 
   - Download `membrane-kymograph-v0.0.7-windows-x64-installer.exe`.

2. **Run the installer**
   - Double-click the `.exe` file
   - Follow the installation wizard and click "Next" several times (default options are fine). 
   - Choose installation location (default: `C:\Program Files\Membrane Kymograph Generator`)

3. **Launch the application**
   - Find "Membrane Kymograph Generator" in Start Menu
   - Or run from desktop shortcut

**Features:**
- Automatic Start Menu integration
- Desktop shortcut creation
- Easy uninstallation via Control Panel


### Method 2: Portable ZIP

1. **Download** `membrane-kymograph-v0.0.7-windows-x64.zip`
2. **Extract** to any folder (using built-in Windows extractor or 7-Zip or WinRAR etc.)
3. Open the folder containing the extracted files and **Run** `membrane-kymograph\membrane-kymograph.exe` 

No installation required - great for USB drives or restricted systems.

See Troubleshooting section above for common issues.

#### Troubleshooting Windows Installation:

- If you see "Windows protected your PC" message, click "More info" → "Run anyway" → "Yes" to proceed.
- If antivirus blocks the installer, add an exception for it (false positive).
- These are normal for new executables not yet recognized by Microsoft SmartScreen. Our installer is free and open-source, auditable, and safe.

---

## macOS Installation

### Method 1: DMG Installer (Recommended)

1. **Download the DMG**
   - Go to [Releases](https://github.com/tatsatb/membrane-kymograph-generator/releases/latest) page. 
   - **Intel Macs**: `membrane-kymograph-v0.0.7-macos-x64.dmg`
   - **Apple Silicon**: `membrane-kymograph-v0.0.7-macos-arm64.dmg`

   **If you are not sure, check your Mac type by running this command in Terminal application:**
   ```bash
   uname -m
   # x86_64 = Intel → download macos-x64.dmg
   # arm64 = Apple Silicon → download macos-arm64.dmg
   ```

2. **Install the application**
   - Open the `.dmg` file
   - Drag "Membrane Kymograph" to Applications folder

3. **First launch**
   - Open Applications folder
   - **Right-click** → "Open" (first time only, to bypass Gatekeeper)
   - Click "Open" in the security dialog
   - **📢🎙️ IMPORTANT:** If this does not work and macOS still blocks the app or asks for deletion, close the promot, and please open terminal (by searching "Terminal" in Spotlight) and run:
     ```bash
     sudo xattr -cr /Applications/Membrane\ Kymograph.app/
     ```
   - Now launch it again via searching "Membrane Kymograph" in Spotlight or via Applications folder.
   - Note that, for the first launch, it may take a bit longer than usual (1-2 minute, depending on your system).


### Method 2: Using Homebrew

While we recommend using the DMG installer, you can also install via [Homebrew](https://brew.sh/) and [pipx](https://pipx.pypa.io/) if you prefer managing packages that way. Note that, homebrew installations is not recommended and it may not integrate as seamlessly as the DMG installer and have some scaling issues on some macOS versions.

1. **Install Homebrew** (if not already installed)
   - Follow instructions at https://brew.sh/
2. **Install a supported Python version (and associated Tkinter library)**
   ```bash 
   brew install python@3.12
   brew install python-tk@3.12
   ```
3. **Install pipx** (if not already installed) using Homebrew:
   ```bash
   brew install pipx
   pipx ensurepath
   sudo pipx ensurepath # Run this too to ensure system-wide path is set 
   ```
4. **Install Membrane Kymograph Generator via pipx**
   ```bash
   pipx install --python python3.12 membrane-kymograph
   ```
5. **Launch the application**
   ```bash
   membrane-kymograph
   ```      

#### Troubleshooting macOS Installation:

- **Note:** macOS may show "unidentified developer" or similar warnings on first launch. This is normal for unsigned apps. Our app is open-source and safe. Just follow the steps above to bypass Gatekeeper.

- It may ask for you permission to access "Downloads" or other folders. Please allow it, as the app needs file system access to open/save files.

- If the `xattr` command (provided above) does not work, you can try temporarily disabling Gatekeeper (make sure to re-enable it later for security):

    ```bash
    sudo spctl --master-disable
    ```

    After running the above command, go to try launching the app again. 

- If you want to uninstall, just delete the `Membrane Kymograph.app` from Applications folder. 

   If you installed via Homebrew/pipx, you can uninstall via:

    ```bash
    pipx uninstall membrane-kymograph
    ```

---

## Linux Installation

### Method 1: AppImage (Recommended)

**Most portable option** - runs on any standard Linux distribution out-of-the-box (including Ubuntu, Debian, Linux Mint, Pop!_OS, Fedora, ArchLinux, etc.). 

Although this method does not integrate with the system menus out-of-the-box, you can mannually create your own desktop entry or just use a third-party tool like [Gear Lever](https://github.com/mijorus/gearlever) for one-click integrations. Alternatively, consider using the system-wide installation (Method 2) below.


1. **Download the AppImage**
   - Go to [Releases](https://github.com/tatsatb/membrane-kymograph-generator/releases/latest) page. 
   - **x86_64**: `membrane-kymograph-v0.0.7-linux-x86_64.AppImage` (most users should choose this)
   - **ARM64**: `membrane-kymograph-v0.0.7-linux-aarch64.AppImage`

   **If you are not sure, check your Linux architecture by running this command in Terminal application:**
   ```bash
   uname -m
   # x86_64 → download x86_64.AppImage
   # aarch64 → download aarch64.AppImage
   ```

2. **Make it executable**
   
    - Right-click the AppImage file → Properties → Permissions → Check "Allow executing file as program" (or similar, depending on your file manager and desktop environment).

    - You can also do this via terminal:    

        ```bash
        chmod +x membrane-kymograph-*.AppImage # Use the correct filename
        ```

3. **Run it**
    - Double-click the AppImage file to launch
    - You can also do this via terminal:  


        ```bash
        ./membrane-kymograph-*.AppImage # Use the correct filename
        ```

**Advantages:**
- No installation required
- Runs everywhere, even from USB drives 
- No system-wide changes 

### Method 2: System-wide Installation

**For integration with system menus and desktop environment**

1. **Download and extract the tarball**
   ```bash
   # Instead of wget, you can also download via browser from the Releases page. Make sure to use the right filename in the command below.
   wget https://github.com/tatsatb/membrane-kymograph-generator/releases/download/v0.0.7/membrane-kymograph-v0.0.7-linux-x64.tar.gz

   # You can also use Archive Manager or similar tool to extract from the GUI desktop environment. 
   tar -xzf membrane-kymograph-v0.0.7-linux-x64.tar.gz
   cd membrane-kymograph-v0.0.7-linux-x64
   ```

2. **Install system-wide**
   ```bash
   sudo ./install.sh # This will install to /opt/membrane-kymograph and create symlink in /usr/local/bin. Sudo privileges are required.
   ```

3. **Launch the application**
   - From terminal: `membrane-kymograph`
   - From application menu or run launcher: Search "Membrane Kymograph Generator"

**What gets installed:**
- Application: `/opt/membrane-kymograph`
- Symlink: `/usr/local/bin/membrane-kymograph`
- Desktop entry: `/usr/share/applications/`
- Icons: `/usr/share/icons/hicolor/`

**If you have installed system-wide and want to uninstall, find the uninstall script in the extracted folder and run (you can also re-download the tarball from GitHub and extract):**

```bash
sudo ./uninstall.sh
```

### Method 3: Run from Tarball (No Installation)

You can also download the tarball from the [Releases](https://github.com/tatsatb/membrane-kymograph-generator/releases/latest) page (
filename should be `membrane-kymograph-v0.0.7X-linux-x64.tar.gz` or `membrane-kymograph-v0.0.7X-linux-arm64.tar.gz`). 

Next, just extract and run. You can extract it with _Archive Manager/File Roller_ or similar tool and run it from any folder without installation.

If you use terminal, make sure to use the right filename in the command below.

```bash
tar -xzf membrane-kymograph-v0.0.7-linux-x64.tar.gz
cd membrane-kymograph-v0.0.7-linux-x64
./membrane-kymograph/membrane-kymograph
```

#### Troubleshooting Linux Installation:

1. **AppImage not launching:**
   - Make sure it is executable (`chmod +x filename.AppImage`)
   - Check terminal for error messages when running from terminal
   - FUSE 2 issue:
   
        > **IMPORTANT:**
        >  AppImage is widely considered as one of the universal Linux packaging formats as many major softwares continue to use AppImage as their primary mode of distribution (e.g., Krita, Kdenlive, Inkscape, digiKam, Obsidian, etc.). AppImage is supported by all major distributions as they usually ship either FUSE version 2 or FUSE version 3 out-of-the-box and our software is designed to work with either versions.
        > However, if you have never used AppImage before in your system and having issues running our software in your somewhat old or non-standard Linux distro, you may need to install FUSE (something like `libfuse2` package) manually for your distro, using the instructions below.
   
   For Ubuntu/Debian/Linux Mint/Pop!_OS/etc.:
   
    ```bash
    sudo add-apt-repository universe # if not already enabled
    sudo apt-get install libfuse2 # Use libfuse2t64 instead of libfuse2 on Debian>= 13 and Ubuntu >= 24.04
    ```

   For Fedora/RHEL/etc.:
   
    ```bash
    sudo dnf install fuse fuse-libs
    ```

    For Arch Linux/Manjaro/etc.: 
   
    ```bash
    sudo pacman -S fuse2
    ```

   For other distributions (or other issues with `fuse2`), please refer to your distribution's package manager documentation or check AppImage documentation [here](https://github.com/AppImage/AppImageKit/wiki/fuse) and [here](https://docs.appimage.org/user-guide/troubleshooting/fuse.html).

2. **"GLIBC version too old" error:**
   - Your distribution is too old
   - Requires Ubuntu 22.04+, Debian 12+, or equivalent (GLIBC 2.35+)
   - Check version: `ldd --version`

3. **Desktop entry not showing after system-wide install:**
```bash
update-desktop-database /usr/share/applications
```


---

## Python Package Installation

### Requirements

- Python 3.10, 3.11, 3.12, or 3.13
- pip package manager
- While not technically necessary, it is **strongly recommended** to use a virtual environment to manage dependencies. 

> [!CAUTION]
> Please create and activate a virtual environment before installation, using your favorite environment managers (e.g., `venv`, `conda`, `pyenv`, `mise`, etc.). Otherwise, you will probably run into dependency conflicts with other Python packages installed globally on your system. In the next commands, we assume you are inside an activated virtual environment. 


### Installation

1. **Install from PyPI:**

    ```bash
    pip install membrane-kymograph
    ```


2. **Alternatively, one can also build the software from the latest source code on GitHub:**

    ```bash
    git clone https://github.com/tatsatb/membrane-kymograph-generator
    cd membrane-kymograph-generator
    pip install -e .[dev]  # On Bash
    pip install -e ".[dev]"  # On Zsh
    ```

### Launching the GUI Application from Python Package

```bash
membrane-kymograph
```
   

---


### Verifying Installation

From your activated Python environment, run:

```bash
python -c "import membrane_kymograph; print(membrane_kymograph.__version__)"
```

If no errors occur and the version number is printed, the installation was successful.

---

## Next Steps


**Installation successful?** → [Quick Start Tutorial](QuickStart)

**Questions? Something else?** → Please feel free to [open an issue](https://github.com/tatsatb/membrane-kymograph-generator/issues) or join the [Discussion Forum](https://github.com/tatsatb/membrane-kymograph-generator/discussions).