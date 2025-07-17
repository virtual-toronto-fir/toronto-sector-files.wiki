Welcome to the toronto-sector-files wiki!

## Releases
Each release contains a `full` package and an `update` package. The `full` package contains all the files and is usually used for the initial setup. The `update` package contains only the files that have been updated since the last release. 

## Initial Installation
### Prerequisites
- [EuroScope MSI Installer](https://www.euroscope.hu/wp/installation/)  
  Download the latest version under the `Download` section.  
- [Toronto Sector File Full Package](https://github.com/virtual-toronto-fir/toronto-sector-files/releases/latest)  
  Download the latest release for `CZYZ-X.Y.Z-full.zip`.

### EuroScope Installation
Open the MSI installer and follow the Setup Wizard. The process is very straight forward and the installation location does not matter.

### Sector File Installation
1. Once the EuroScope has been installed, navigate to the `\AppData\Roaming` folder. This can be done via typing `%appdata%` in the File Explorer address bar. There should be a folder named `EuroScope` created by the EuroScope installer. 
2. Inside the `EuroScope` folder, create a new folder and extract all contents of the `CZYZ-X.Y.Z-full.zip` inside the newly created folder. <br> <p align="center"> <img src="figures/Installation%20Folder.png" width="700"> </p>
The name of the new folder can be arbitrary and it's chosen to be `CZYZ` in the example shown above. 
3. For new users to the EuroScope, the `.prf` file is usually not linked to the actual program. To solve that, right click any of the `.prf` file and select properties. <br> <p align="center"> <img src="figures/Properties.png" width="200"> </p>
4. In the `Properties` window, change the `Opens with:` to `EuroScope.exe`. By default, the EuroScope executable is located in `C:\Program Files (x86)\EuroScope`.  <br> <p align="center"> <img src="figures/Properties%20Window.png" width="300"> </p>

## Update
To update, drag and drop all files from the `update` package to the installation directory and select override when promoted. It is recommended to use the `update` package for subsequent updates to preserve personal settings.

## Profiles
- `CZYZ.prf` is the primary profile. It utilizes the realistic radar coverage and correlation mode. The ground tag outside of the radar coverage can not be correlated (squawk code in yellow even if they are on the correct code and mode C) and may have unreliable tag information when the mouse is not over the tag (for example, nonzero ground speed). 

- `CZYZ-Easy.prf` uses the Easy correlation mode and disregards radar coverage modeling. It is designed to be used on the minor tower positions and as the ground display. This profile shares most of the settings with the primary profile, except for the ones stored in `General settings.txt`. For example, the `Transparent TAG background` option in the symbology setting can be turned off in the Easy profile without affecting the primary profile.

## Get Connected
1. If everything is set up correctly, the EuroScope window should look like: 
 <br> <p align="center"> <img src="figures/ES%20Window.png"  width="800"> </p> 
 The gray menu bar on the top of the window is provided by the [VATCANsitu plugin](https://docs.google.com/document/d/1aj5PjG0xLEt-SWpXOiNb_CNLOoiEhnkv6wxoU_IrphQ/edit). 
2. Use `CONNECT` button on the top-left to connect to the network.  
> [!IMPORTANT]  
> For observing purpose, choose `CZYZ_OBS` in the `Callsign` dropdown and **CHANGE IT** to `CZYZ_XX_OBS` where XX is your initial. 
3. Use `OPEN SCT` button on the top menu bar to switch between different views (`.asr` files). Additional views can be found by clicking the `open` button and navigate to the `asrfiles` folder under the installation directory.  <br> <p align="center"> <img src="figures/Open%20SCT%20Menu.png" width="300"> </p>

> [!NOTE]
> To hear the voice communication on frequency, an Audio-For-VATSIM Client, such as [TrackAudio](https://github.com/pierr3/TrackAudio/releases/latest), is required.

## Plugins
This package contains the following plugins:
- Status Updater v1.0 - `.updatetags`
- VATCANSitu v0.5.12.3
