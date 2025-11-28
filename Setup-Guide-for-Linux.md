Instructions for **Ubuntu/Debian** based distributions.

---

## 1. System Dependencies & Qt Framework

This method installs the Qt framework and HDF5 libraries directly from the system repositories, eliminating the need for the external Qt Installer.

Open a terminal and run:

```bash
sudo apt update
sudo apt install build-essential git qmake6 qt6-base-dev libqt6charts6-dev mesa-common-dev libhdf5-dev
```
---
## 2. Project Setup

Download the source code and switch to the development branch.

1.  Clone the repository:
    ```bash
    git clone [https://github.com/MME-NTU-KhPI/MatViz3D.git](https://github.com/MME-NTU-KhPI/MatViz3D.git)
    ```
2.  Navigate to the project directory:
    ```bash
    cd MatViz3D
    ```
3.  Switch to the development branch:
    ```bash
    git checkout development
    ```
4.  Ensure you have the latest changes:
    ```bash
    git pull
    ```
---
## 3. Building the Project

Use qmake to generate the makefile and compile the project.

```bash
qmake6
make -j6 all
```
---
## 4. Run the application:
```bash
./MatViz3D
````