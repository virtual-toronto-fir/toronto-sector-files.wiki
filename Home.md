Welcome to the toronto-sector-files wiki!

## Releases
Each release contains a `full` package and an `update` package. The `full` package contains all the files and is usually used for the initial setup. The `update` package contains only the files that have been updated since the last release. 

## Initial Installation
Reserved.

## Update
To update, drag and drop all files from the `update` package to the installation directory and select override when promoted. It is recommended to use the `update` package for subsequent updates to preserve personal settings.

## Profiles
`CZYZ.prf` is the primary profile. It utilizes the realistic radar coverage and correlation mode. The ground tag outside of the radar coverage can not be correlated (squawk code in yellow even if they are on the correct code and mode C) and may have unreliable tag information when the mouse is not over the tag (for example, nonzero ground speed). 

`CZYZ-Easy.prf` uses the Easy correlation mode and disregards radar coverage modeling. It is designed to be used on the minor tower positions and as the ground display. This profile shares most of the settings with the primary profile, except for the ones stored in `General settings.txt`. For example, the `Transparent TAG background` option in the symbology setting can be turned off in the Easy profile without affecting the primary profile.

## Plugins
This package contains the following plugins:
- Status Updater v1.0 - `.updatetags`
- VATCANSitu v0.5.12.3
