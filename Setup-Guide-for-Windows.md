Follow these steps to build MatViz3D on Windows using Open Source Qt.

## 1. Prerequisites

### Install Git
Download and install [Git for Windows](https://git-scm.com/download/win).

### Install Qt (Open Source)
1.  Download the **Qt Online Installer** from the [official website](https://www.qt.io/download-open-source).
2.  Run the installer and log in (requires a free Qt account).
3.  **Installation Settings:**
    * Select **Custom Installation**.
    * Under the specific Qt version (e.g., **Qt 6.x.x**), check the following **Required Tools** based on the image:
        * **MinGW 11.2.0 64-bit** (Recommended Compiler).
        * **Qt Creator** (IDE) - usually selected by default under "Developer and Designer Tools".
        * **QMake 3.30.5** (or the latest checked version)
        * **CDB Debugger Support**
        * **Debugging Tools for Windows**

    * **Optional:**
        * **Qt Quick** components are required only for the program version located on the **`qml-development`** branch.

### Install or Configure HDF5

MatViz3D requires the **HDF5 library**. You must either:

#### 1. Install HDF5 for Windows  
Download the official binaries from the HDF Group:

- Windows installer / binaries:  
  https://www.hdfgroup.org/downloads/hdf5/

After downloading, **install HDF5 to**:

```powershell
C:\Program Files\HDF_Group\HDF5\
```

(That's the default installation path.)
Then add the `bin` folder to your system **PATH**, for example:

```powershell
C:\Program Files\HDF_Group\HDF5\1.14.3\bin
```

#### 2. Or place `hdf5.dll` next to your compiled executable  
This option works if you prefer **not** to modify the PATH.  
Simply ensure that `hdf5.dll` is located in the same folder as `MatViz3D.exe`.

> **Important:** Without HDF5, the program will not start or will crash when reading/writing `.h5` files.

---

## 2. Building the Project

### Option A: Via Qt Creator (Easiest)
1. Open **Qt Creator**.
2. Click **Open Project** and select the `MatViz3D.pro` file from the `MatViz3D` folder.
3. **Configure Project:** Select the `Desktop Qt 6.x.x MinGW 64-bit` kit (or your installed Qt kit).
4. Press **Ctrl+B** to build and **Ctrl+R** to run.

### Option B: Via Command Line (PowerShell/CMD)
Ensure `qmake` and `mingw32-make` are in your PATH (Qt installer usually handles this if checked).

```powershell
cd MatViz3D
qmake MatViz3D.pro
mingw32-make
```
After building, run the executable from the release or debug folder inside MatViz3D.
