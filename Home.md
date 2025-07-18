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
1. Once the EuroScope has been installed, navigate to the `\AppData\Roaming` folder. This can be done via typing `%appdata%` in the File Explorer address bar and pressing Enter. There should be a folder named `EuroScope` created by the EuroScope installer there already. 
2. Inside the `EuroScope` folder, create a new folder (it is suggested to name this folder `CZYZ`) and extract all contents of the `CZYZ-X.Y.Z-full.zip` inside the newly created folder. <br> <p align="center"> <img src="figures/Installation%20Folder.png" width="700"> </p>
Naming the folder `CZYZ` is not mandatory, but suggested. 
3. The `.prf` file tyle is usually not linked to EuroScope during intial installation. To solve that, right click any `.prf` file and select `Properties`. <br> <p align="center"> <img src="figures/Properties.png" width="200"> </p>
4. In the `Properties` window, change the `Opens with:` to `EuroScope.exe`. By default, the EuroScope executable is located in `C:\Program Files (x86)\EuroScope`.  <br> <p align="center"> <img src="figures/Properties%20Window.png" width="300"> </p>

## Updates
An update package is provided for each new release of the sector files to avoid overwriting personal settings. The update package only contains files changed from the most recent release before it. 

**WARNING: You can only use the update package if you have the second-most-recent version of the sector files**. If your sector files are older than that, you must either install all update packages between your version and the current version in order, or use the full package and overwrite everything (including your settings).

To update, download the `update` package and drag and drop all files from it to the installation directory (If you followed the guide, it is the `CZYZ` folder) and select override/replace when promoted. 

## Profiles
There are two EuroScope profiles (`.prf` files) included with the Toronto Sector Files.
- `CZYZ.prf` is the primary profile. It utilizes realistic radar coverage and correlation, and should be used for all Radar views (including Tower). Note that all ground tags outside of radar coverage will never be correlated (squawk code will show in yellow even if they are on the correct code and mode C) and tag information may be unreliable when the mouse is not over the tag (for example, nonzero ground speed). 

- `CZYZ-Easy.prf` uses the Easy correlation mode and disregards radar coverage modeling. It is designed to be used for opening any ground views. This profile shares most of the settings with the primary profile, except for the ones stored in `General settings.txt`. For example, the `Transparent TAG background` option in the symbology setting can be turned off in the Easy profile without affecting the primary profile.

## Launching EuroScope

**When using the Toronto Sector Files, EuroScope MUST always be launched using a `.prf` file. Do NOT open EuroScope separately.**

To avoid having to navigate to the installation folder every time you want to launch EuroScope, it is suggested that you create shortcuts for both `.prf` files and place the somewhere convenient, such as your Desktop or Documents folders.

1. Double-click `CZYZ.prf` to launch EuroScope using the primary profile. **The Primary profile must always be launched first.**
2. WAIT for EuroScope to fully load. You should see this: <br> <p align="center"> <img src="figures/ES%20Window.png"  width="800"> </p> 
3. When and only when the first window has fully loaded, double-click `CZYZ-Easy.prf` to launch another EuroScope window using the Easy profile.
4. It is suggested that you split the two views half-and-half on your screen. To do this, right-click the Maximize icon and select `Left half` or `Right half`, as appropriate.
<br> <p align="center"> <img src="figures/screenpos.png" width="150"> </p>
5. When using multiple EuroScope windows, only one window is allowed to connect to VATSIM. The other windows 'proxy' everything through the main window.<br>The first window launched using the primary profile (`CZYZ.prf`) MUST be the main window. You must ensure the Proxy Server is running in the main window. To do this, in the main window, press `CONNECT`, look in the `Proxy Connection` section in the top right and ensure you see `Proxy listener is running` in the status.
<br> <p align="center"> <img src="figures/proxy-listener.png" width="800"> </p>
6. If the proxy listener is running, skip to the next step. If not, try to start it by pressing `Start Proxy Server` (normally EuroScope automatically starts it for the first window). If this fails, it means another EuroScope window is already running a proxy listener (many times, this is due to starting the Easy profile too early). Check the status of the proxy listener in each window and STOP all other listeners, then try again. If it still fails, you must stop any programs on your computer that use the proxy port `6410`.
7. `Close` the Connect dialog in your main window.
8. Open the `Connect` dialog in the SECONDARY window (the Easy profile). Fill all of the following fields:
  - Selection Connection Mode: To VATSIM via proxy
  - Callsign: CZYZ_(your initials)_OBS (or the position you intend to connect with)
  - Real Name: Your name, which must be compliant with [VATSIM CoC A4(b)](https://vatsim.net/docs/policy/code-of-conduct#a-general-rules-of-conduct).
  - Certificate: Your VATSIM CID.
<br> <p align="center"> <img src="figures/proxy-connect.png" width="800"> </p>
9. Press `Connect`. This action does not connect you to VATSIM, it just links your EuroScope windows together. If done correctly, you should see a proxy icon replace the `CONNECT` button at the top of EuroScope, as shown below. If you see a message about setting a logoff time, cancel - you did not set the connection mode.
10. Your EuroScope windows are now connected, and you are ready to connect to the network. In the future, provided you always open the windows in the correct order and wait for the first window to fully start before launching others, all other EuroScope windows should automatically connect to the proxy server, indicated by the icon shown above. Thus, you generally shouldn't need to repeat steps 5-9 in the future.

## Get Connected
1. If everything is set up correctly, the EuroScope window should look like this: 
 <br> <p align="center"> <img src="figures/ES%20Window.png"  width="800"> </p> 
 The gray menu bar on the top of the window is provided by the [VATCANsitu plugin](https://docs.google.com/document/d/1aj5PjG0xLEt-SWpXOiNb_CNLOoiEhnkv6wxoU_IrphQ/edit). 
2. Use `CONNECT` button on the top-left of the MAIN window to connect to the network.  
> [!IMPORTANT]  
> For observing purposes, choose `CZYZ_OBS` in the `Callsign` dropdown and **CHANGE IT** to `CZYZ_XX_OBS` where XX are your initials. You can select `Save Profile` so you don't need to modify `CZYZ_OBS` every time you want to observe. Note that if you do this, you must Save `Login Profiles` when exiting EuroScope.

Before connecting, ensure all of the following fields are correct:
  - Selection Connection Mode: Direct to VATSIM.
  - Callsign: `CZYZ_(your initials)_OBS` (or the position you intend to connect with). Always select a callsign using the dropdown, modifying it if necessary for relief or observing purposes. NEVER manually type a full callsign.
  - Real Name: Your name, which must be compliant with [VATSIM CoC A4(b)](https://vatsim.net/docs/policy/code-of-conduct#a-general-rules-of-conduct).
  - Certificate: Your VATSIM CID.
  - Password: Your VATSIM Password.
  - Facility: This is set automatically based on the Callsign selected from the dropdown. Therefore, it is imperative that you NEVER type a full callsign.
  - Rating: Your VATSIM Rating. If you are an S1, select `Ground/Delivery (STU1)`.
  - Server: `AUTOMATIC`. Do not use `SweatBox` unless told to by an Instructor.
    <br> <p align="center"> <img src="figures/main-connect.png" width="800"> </p>
Do not change any other fields in `Server connection`.

3. Use `OPEN SCT` button on the top menu bar to switch between different views (`.asr` files). Additional views can be found by clicking the `open` button and navigating to the `asrfiles` folder under the installation directory.  <br> <p align="center"> <img src="figures/Open%20SCT%20Menu.png" width="300"> </p>

> [!NOTE]
> To hear voice communications on frequency, an Audio-For-VATSIM Client, such as [TrackAudio](https://github.com/pierr3/TrackAudio/releases/latest), is required.

## Plugins
This package contains the following plugins:
- Status Updater v1.0 - Provides the `.updatetags` command
- VATCANSitu v0.5.12.3 - Provides Situ (the grey bar at the top of all radar views)
