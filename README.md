# ReDynEs Design Modification

This MATLAB app was developed for TU Dresden’s ReDynEs project to explore flywheel energy storage designs. Enter the power, energy capacity and speed you need, then examine the resulting rotor and bearings, vibration behaviour, estimated cost and power losses. [ReDynEs project at TU Dresden](https://tu-dresden.de/ing/maschinenwesen/imd/bm/forschung/forschungsprojekte-1/redynes-nachwuchsforschergruppe)

## Install the standalone app

You can run ReDynEs Design Modification without a MATLAB license. Download the v1.0.0 installer for your operating system:

- [Windows 64-bit (Intel or AMD)](https://github.com/fatemeh-fgh/redynes-gui/releases/download/v1.0.0/ReDynEsDesignInstaller-windows-x86_64.zip)
- [Linux 64-bit (Intel or AMD)](https://github.com/fatemeh-fgh/redynes-gui/releases/download/v1.0.0/ReDynEsDesignInstaller-linux-x86_64.zip)

Extract the ZIP and open `INSTALL.md` for instructions on installing and launching the app. Keep an internet connection during setup so the installer can download MATLAB Runtime R2025b if needed.

## Run the app in MATLAB

If you already use MATLAB, download or clone the project using one of the options below. This distribution has been tested with **MATLAB R2025b**. It includes the App Designer interfaces, MATLAB P-code, reference designs and user manual. The figure files use Git Large File Storage (Git LFS).

### Download a ZIP

On the GitHub repository page, select **Code → Download ZIP** and extract the archive.

### Clone with Git LFS

With Git and Git LFS installed, run the following in a terminal to download the app and its figures.

```sh
git lfs install
git clone https://github.com/fatemeh-fgh/redynes-gui.git
cd redynes-gui
git lfs pull
```

### Launch from MATLAB

Set the MATLAB **Current Folder** to the extracted or cloned folder containing `ReDynEsGUI.prj`. In the **Command Window**, run:

```matlab
openProject('ReDynEsGUI.prj');
main
```

Opening the project sets up the search path. The `main` command launches **ReDynEs Design Modification** from the supplied `main.p` file. Close the app window before closing the project.

## Try a first design

1. Keep the default values under **System requirement** and select **Compute**.
2. Review **Rotor design results** and **Bearing design results**. Select **Inspect** for a larger rotor drawing or **Loss assessment** for this design’s mechanical and auxiliary losses.
3. To explore a grid application, select **FCR reference design** or **FFR reference design**, then **Load reference design** in the new window.

For a walkthrough with screenshots and explanations of the inputs and results, open the user manual. [PDF](user_manual/ReDynEs_Toolbox_User_Manual.pdf)

## Contact

For more information about the app or the ReDynEs project, email [baumaschinen@tu-dresden.de](mailto:baumaschinen@tu-dresden.de).
