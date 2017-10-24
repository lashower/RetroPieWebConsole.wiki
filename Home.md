# Welcome
The RetroPie Web Console is a tool for installing RetroPie onto your computer.

The main README.md contains instructions on how to setup the environment.

Here are the functions it allows:
* Automatic pull of RetroPie-Setup if not existing
* Basic Install
* Manage Packages (Including search by type, name, description, and installed)
* Update RetroPie-Setup Script
* Reboot computer

Plans for the future:
* Execution History
* Queue update (Change priority order)
* Kill job (GUI executions hang)
* Batch update settings
* Run updates/installs when you are not playing games.
* Upload/Download ROMS, saves, and states
* Export configs
* GUI hooks
* Uninstall RetroPie
* Install multiple things at once
* Sync between other RetroPie Web Consoles (RetroPie Super Web Console?)
* Development hooks
* Develop Node.js scripts that I can hook into with the Web Console
* Compile code.
* Push to GitHub.
* VNC Viewer?
* Performance Metrics?

# Sample Overview
## Main Page
Currently, the main page only shows you what user is running RetroPie-Setup, the version, where the ROMs will be stored, and where RetroArch is located.
I plan to add user login, sample execution history, batch job settings and more to this page.
![Main Page](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Main.JPG)

## Basic Install
From the Basic Install, you can install all of the core and main packages for RetroPie.
I might consider merging this with Manage Packages to clear up some menu space for other functionality. On mobile devices, the menu takes up a lot of space.
![Basic Install 1](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Basic1.JPG)
![Basic Install 2](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Basic2.JPG)

## Manage Packages.
From the manage packages page, you can not only search what is available, but you can also install, update, and remove packages.
![Filter options and commands](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Manage1.JPG)
![Searching for SNES](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Manage2.JPG)

## Script Update
Grabs the latest and greatest RetroPie-Setup scripts. After it executes, it will tell you specifics on where it sent the update
![Pull from Master](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Script%20Update.JPG)

## Perform Reboot
Ever have the need to reboot your computer from a website? Well, now you have it.
![Reboot](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Reboot.JPG)
