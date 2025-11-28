# 🐧 Setup Guide for Linux

Instructions for **Ubuntu/Debian** based distributions.

---

## 1. System Dependencies

Before installing Qt, you need C++ compilers and essential build tools. Open a terminal and run:

```bash
sudo apt update
sudo apt install build-essential git cmake libgl1-mesa-dev
```
---
## 2. Install Qt Framework

We recommend using the **Qt Online Installer** to ensure version consistency with Windows developers.

1.  Download the **Qt Online Installer for Linux** from [qt.io](https://www.qt.io/download-open-source).
2.  Make the file executable:
    ```bash
    chmod +x qt-unified-linux-x64-*-online.run
    ```
3.  Run the installer:
    ```bash
    ./qt-unified-linux-x64-*-online.run
    ```
4.  **Select Components:**
    * Select the latest **Qt 6.x.x**.
    * Select **Desktop gcc 64-bit**.
    * Ensure **Qt Creator** is selected.

---
## 3. Building the Project

### Option A: Via Qt Creator (Recommended)

1.  Open **Qt Creator**.
2.  Open the **MatViz3D** project (`CMakeLists.txt`).
3.  Configure the **Desktop Qt 6.x.x GCC 64-bit** kit.
4.  Build (**Ctrl+B**) and Run (**Ctrl+R**).

### Option B: Via Terminal

```bash
cd MatViz3D
mkdir build && cd build
cmake ..
make -j$(nproc)
```