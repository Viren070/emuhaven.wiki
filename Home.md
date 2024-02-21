# Emulator Manager Wiki
## Overview
Emulator Manager is a Python application that provides a graphical user interface (GUI) for managing various game emulators.

## Table of Contents
1. [Getting Started]()
2. [Emulators]()
3. [Settings]()
4. [CLI Usage]()

## Getting Started

To get started with Emulator Manager, you need to install the required Python packages. You can find the list of required packages in the [requirements.txt]() file. To install the packages, run the following command:
```
pip install -r requirements.txt
```

After installing the required packages, you can start the application by running the main.py script:

```
python src/main.py
```

## Emulator

Emulator Manager supports several game emulators:

* Dolphin
* Ryujinx
* Xenia
* Yuzu

For more information on each emulator and the capabilities of Emulator Manager for each app, see the respective page for each emulator

## Settings

Each emulator has its own settings, which you can configure through the GUI
You can configure the appearance and behavior of Emulator Manager through the application settings.

## CLI Usage

Emulator Manager supports basic CLI. It currently only has the --launch argument. 

Usage:
```
"Emulator Manager.exe" --launch [dolphin/yuzu/ryujinx] -update
```
As of 21/02 it does not support launching xenia. The -update flag is optional 



-------------------------------------------------------------------------------------------

### `Play` Menu 

There will be an install, launch & delete button. Clicking the button will perform its respective and appropriate function. 
Holding shift while clicking the install button will allow you to use a custom archive to install the emulator. The archive needs to be in the appropriate format but any archive that was downloaded from the emulators official website will work. 
Holding shift while clicking the launch button wil skip updating the emulator and launch the emulator immediately.

The latest versions of most emulators are fetched using the GitHub API. The amount of requests you have left and the time left till it resets is shown in the app settings.

#### Dolphin

The dolphin menu has a dropdown menu in the top right corner which allows you to switch between development and beta release channels. Only one version of dolphin is installed at a time, so switching channels and then installing dolphin (either through the install button or updating) will overwrite the previous version.

#### Yuzu 

The yuzu menu has a dropdown menu in the top right corner which allows you to switch between early access and mainline builds. Two versions can be installed at a time so switching channels will not overwrite the other channels installation when you install again.

Within the folder that is selected as the installation directory, two folders are used for mainline and early access: `yuzu-windows-msvc` and `yuzu-windows-early-access-msvc` respectively.
If you want to be able to choose the asset that you want downloaded, create a feature request through an issue. 


Below the 3 main buttons, there is another section that contains two dropdown menus and one install button to the left of each dropdown menu. One row is for firmware and the other for keys. You can select a version to download from the dropdown menu and then click install to download and extract the file(s) to the correct directory.

If the shift key is held while clicking install, then you can use a custom firmware/key archive to install to the emulators directory instead. a .keys file will also work for keys.

If it is your first time launching the app, the dropdown menus will say `Click to fetch versions`. Upon clicking the dropdown menu, a request will be sent to the website hosting the firmware and keys and a dictionary collating the information about each version will be collected. Once it has been created, it will be stored in the cache file and the next time you launch the app the dropdown menu will have the available versions displayed. 
However, if the age of the cached data becomes more than 7 days old, it will not be used and you will have to click the dropdown menu to fetch the versions again.

#### Ryujinx 

The ryujinx menu has no dropdown menu (I could add one for the LDN builds, make a feature request through an issue if you want this to be added). 

Within the folder that is selected as the installation directory, a `publish` folder is used to store the builds of ryujinx.


Below the 3 main buttons, there is another section that contains two dropdown menus and one install button to the left of each dropdown menu. One row is for firmware and the other for keys. You can select a version to download from the dropdown menu and then click install to download and extract the file(s) to the correct directory.

If the shift key is held while clicking install, then you can use a custom firmware/key archive to install to the emulators directory instead. a .keys file will also work for keys.

If it is your first time launching the app, the dropdown menus will say `Click to fetch versions`. Upon clicking the dropdown menu, a request will be sent to the website hosting the firmware and keys and a dictionary collating the information about each version will be collected. Once it has been created, it will be stored in the cache file and the next time you launch the app the dropdown menu will have the available versions displayed. 
However, if the age of the cached data becomes more than 7 days old, it will not be used and you will have to click the dropdown menu to fetch the versions again.


### `Manage Data` Menu 

3 option menus on the left with a button to the right for each. 
option menus are used to determine what part to carry out the action on. 
The button is used to perform the action 

All emulators have the choice of either All Data or Custom. 

Choosing custom will open a menu where you can select specific folders to carry out the action on (You can only choose root folders).
Choosing All Data does as described - it will simply carry out the action on every folder and file within the user directory or directory you select. 

#### Yuzu & Ryujinx 

These 2 emulators have the extra choice of 'Save Data'. This will export/import/delete ALL save data for every profile within the emulator. 

### `Manage ROMs` Menu

This menu contains a Tabview frame which as it suggests, allows you to display separate tabs.

#### Dolphin

Dokphin's Manage ROMs menu has 4 tabs. One called `My ROMs` which will show you the roms you currently have downloaded (provided that the correct path is provided in the settings). And it will display the size that it takes and a delete button next to it. 
The next 2 tabs allow you to download ROMs from Myrient. One tab for Wii ROMs and one for GameCube ROMS. 

Shift clicking the download button will open the download link in your browser.

If it is your first time launching the app, there will be a `Fetch ROMs` button in the top left corner of the tab. Upon clicking this, a request will be sent to the Myrient website and a list of all the links for ROMs will be collected. It will be added to the cache so next time you launch the app it will already be loaded. 
The age of the cached data is not considered currently, but I will add a check to see if the data is more than 14 days old. 

The last tab is the downloads tab which will show any ongoing downloads. 

#### Yuzu & Ryujinx 

Yuzu and Ryujinx have the same manage ROMs menu. 
The only tab is the tab for your current games.
Upon opening the manage ROMs menu for yuzu and ryujinx the presence of the [titlesDB](https://github.com/arch-box/titledb) will be checked for. If it is not present it will be downloaded and stored in the cache directory.
The methodology is as follows:
- Scan the relevant folder within the emulators user directory(`cache\game_list\` and `games` for yuzu and ryujinx respectively) and obtain a list of title IDs.
- Use this title ID to obtain all the relevant metadata using the eShop data from this 
- Grab the name, description and icon url for each title.
- Search the cache for the icon of each title and use the icon if available. If the icon has not been cached, then use a placeholder_icon for now and download the icon and update the image and cache it.
- Generate a frame for each title. The cover will take up the left side of the frame with the title and description alongisde the download saves and download mdos button to the right.

The icon for each game can be right clicked to choose a custom image as the cover. 

If you hold shift while right clicking the cover, the app will attempt to download the original icon again.

Upon clicking the download saves button, the presence of the list of all saves will be checked for in cache. If the list does not exist in the cache, then it will be fetched from https://new.mirror.lewd.wtf/archive/nintendo/switch/savegames/. 
Using the games title ID, the list of saves will be searched for any saves of the corresponding title. If no saves are found, then show an error saying no saves were found. Otherwise, initialise a new window that will have a scrollable frame containing a button for each save that was found. When clicked, open a new ProgressWindow that will show the progress of the save being downloaded. 


### Settings 

Each emulator has its own settings within the app. There will be a user directory setting, which is used for handling user data, and a emulator install directory, where the emulator will be downloaded to. 
Some emulators will have a ROM directory setting if there is the option to download ROMs for the emulator within the app. 

#### Yuzu settings 

Yuzu has 2 additional custom settings that control the usage of a external application to install/update yuzu. One is to provide the path to this application. The other is a toggleable checkbox that controls whether to make use of the application or not. 
It was designed to work with the official liftinstall developed by the yuzu team but it works with [pinEApple's liftinstall](https://github.com/pineappleEA/liftinstall) that allows you to install early access for free using their builds from the same repository I use to source early access builds. The sources to everything I use are provided at the bottom of this README.md

#### App settings 

There is an appearance mode setting which will control whether the app is in light mode or dark mode. 
Switching the appearance mode may not change the appearance by a huge amount depending on the theme. 

The theme can be controlled through the theme setting. These themes were sourced from various GitHub repositories which I linked above. 

The next two settings are toggleable checkboxes. One is to control whether files are deleted after their contents have been installed to the emulators directory. This includes firmware and key archives or archives of builds of emulators. 
The other settings controls whether the app will check for an update upon starting the app. 
