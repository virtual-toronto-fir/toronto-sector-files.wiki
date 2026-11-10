Welcome to the toronto-sector-files wiki!

## Releases
Each release contains a `full` package and an `update` package. The `full` package contains all the files and is usually used for the initial setup. The `update` package contains only the files that have been updated since the last release. 

## Removal of previous sector files
If you have the previous type of Toronto Sector Files downloaded either directly from within EuroScope or from AeroNav, you will need to move them prior to starting because the two sector file systems are incompatible with each other. **If you do not have the old sector files installed, skip this section.**
1. Navigate to the EuroScope Sector Files folder by typing `%appdata%\EuroScope` in the File Explorer address bar and pressing Enter.
2. If there is a `CZYZ` folder, rename it to something else (`CZYZold`) prior to continuing.

You may delete the `CZYZold` folder once you have successfully installed the new sector files.

## Initial Installation
### Prerequisites
- **EuroScope version 3.2.9**  
  Download the MSI installer for EuroScope v3.2.9 from the `#facility-announcements` channel in the FIR Discord. If you are logged in to Discord, [this link](https://discord.com/channels/952699491272753222/1390179008251166750/1513660340263714868) will take you directly there. If you are not in the FIR Discord, join it using [this link](https://discord.torontofir.ca) or the Discord logo on the [FIR Website](https://torontofir.ca). 
- [Toronto Sector File Full Package](https://github.com/virtual-toronto-fir/toronto-sector-files/releases/latest)  
  Download the latest release for `CZYZ-X.Y.Z-full.zip`.

> [!WARNING]
> Do not use any version of EuroScope newer than 3.2.9. This will cause one of the plugins to crash. 

### EuroScope Installation
Open the MSI installer and follow the Setup Wizard. The process is very straight forward and the installation location does not matter.

### Sector File Installation
1. Once the EuroScope has been installed, navigate to the EuroScope Sector Files folder by typing `%appdata%\EuroScope` in the File Explorer address bar and pressing Enter.
2. Inside the EuroScope Sector Files folder, create a folder (suggested name: `CZYZ`).
3. Inside the new folder, extract all contents of `CZYZ-X.Y.Z-full.zip`. <br> <p align="center"> <img src="figures/Installation%20Folder.png" width="700"> </p>
4. The `.prf` file type may not open with EuroScope by default. If the file icon is not the EuroScope icon (see image above), right click any `.prf` file and select `Properties`. <br> <p align="center"> <img src="figures/Properties.png" width="200"> </p>
5. In the `Properties` window, change the `Opens with:` to `EuroScope.exe`. By default, it is located in `C:\Program Files (x86)\EuroScope`.  <br> <p align="center"> <img src="figures/Properties%20Window.png" width="300"> </p>

## Updates
An update package is provided for each new release of the sector files to avoid overwriting personal settings. The update package only contains files changed from the most recent release before it. 

> [!WARNING]
> You can only use the update package if you have the version of the sector files directly before the update package version. See the [list of releases](https://github.com/virtual-toronto-fir/toronto-sector-files/releases). <br>For example, if the three most recent releases are 2502.0.0, 2501.0.1 and 2501.0.0, the update package for 2502.0.0 is only valid for users of 2501.0.1.

If you missed more than one update, you must either:
- Install all update packages between your version and the current version in chronological order (e.x. if you have 2501.0.0 and want to upgrade to 2502.0.0, install the update package for 2501.0.1, then 2502.0.0), or
- Use the full package and overwrite everything (including your settings).

To update, download the `update` package and extract all files from it to the installation directory (In this guide, the `CZYZ` folder) and replace when promoted.

## Profiles
There are two EuroScope profiles (`.prf` files) included with the Toronto Sector Files.
- `CZYZ.prf` is designed to be used with all Radar views (including Tower). It uses realistic radar coverage and correlation. <br>All ground tags outside of radar coverage will never be correlated. Side effects include:
  - Yellow squawk codes even if aircraft are on the correct code and squawking mode C.
  - Unreliable ground tag data when the mouse is not over the tag (&#40;)e.x. nonsensical ground speed).
- `CZYZ-Easy.prf` is designed to be used with ground views. It uses the Easy correlation mode and disregards radar coverage modeling.<br>This profile shares most settings with the realistic profile, except for those stored in `General settings.txt`. For example, the `Transparent TAG background` option in `Symbology settings` can be turned off in the Easy profile without affecting the other profile.

## Get Connected
1. Launch EuroScope by double-clicking either `.prf`.

> [!IMPORTANT]
> When using the Toronto Sector Files, EuroScope should always be launched using a `.prf` file. Starting EuroScope from the Start Menu and then separately loading the `.prf` file may result in bugs.

> [!TIP]
> You can create shortcuts for both `.prf` files and place them somewhere convenient, such as your Desktop or Documents folders.

2. If everything is set up correctly, the EuroScope window should look like this: 
 <br> <p align="center"> <img src="figures/ES%20Window.png"  width="600"> </p> 
 The gray menu bar at the top of the window is provided by the [VATCANsitu plugin](https://docs.google.com/document/d/1aj5PjG0xLEt-SWpXOiNb_CNLOoiEhnkv6wxoU_IrphQ/edit). 
3. Press the `CONNECT` button in the top-left corner to open the Connect dialog and connect to the network. For detailed information, see [Connection Settings](https://www.euroscope.hu/wp/connection-settings/).
> [!IMPORTANT]
> For observing purposes, choose `CZYZ_OBS` in the `Callsign` dropdown and **CHANGE IT** to `CZYZ_XX_OBS` where XX are your initials.

4. Use the `OPEN SCT` button on the top menu bar to switch between different views (`.asr` files). Additional views can be found by clicking `Open ...` and navigating to the `asrfiles` folder under the installation directory.  <br> <p align="center"> <img src="figures/Open%20SCT%20Menu.png" width="285"> </p>

> [!NOTE]
> To hear voice communications on frequency, an Audio for VATSIM Client such as [TrackAudio](https://github.com/pierr3/TrackAudio/releases/latest) is required.

## Plugins
This package contains the following plugins:
- Status Updater v1.0 - Provides the `.updatetags` command
- VATCANSitu v0.5.12.3 - Provides Situ (the grey bar at the top of all radar views)
