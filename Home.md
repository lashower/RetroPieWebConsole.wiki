# Welcome
The RetroPie Web Console is a tool for installing RetroPie onto your computer.

The main README.md contains instructions on how to setup the environment.

Here are the functions it allows:
* Automatic pull of RetroPie-Setup if not existing
* Automatic pull and import of RetroPie-Extra apps.
* Monitor (Shows performance stats, restart options, memory, and more)
* Applications (Lists available apps and bundles with search)
* Updates (Update RetroPie, my app, and more)
* Uninstall RetroPie (Currently not available)

Features:
* Execution History
* Queue update (Change priority order)
* Kill running apps
* Upload/Download ROMS, saves, and states

Plans for the future:
* Batch update settings
* Run updates/installs when you are not playing games.
* Export configs
* Command line GUI hooks
* Uninstall RetroPie
* Install multiple things at once
* Sync between other RetroPie Web Consoles (RetroPie Super Web Console?)
* Development hooks
* Developer extensions (Node.js scripts that I can hook into with the Web Console)
* Compile code.
* Push to GitHub.
* VNC Viewer?

# Sample Overview
## Main Page
Currently, the main page only shows you what user is running RetroPie-Setup, the version, where the ROMs will be stored, and where RetroArch is located.
I plan to add user login, sample execution history, batch job settings and more to this page.
![Main Page](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Main.JPG)

## Monitor
From the monitor page, you can view these performance metrics:
* CPU Utilization (Total and for each core)
* Memory Stats (How much RAM you are using)
* Temperatures (The temperature your pi is running at)
* File System (How much disk space you have available)
* Application Stats (What is running and the ability to kill them if necessary)
* Bluetooth Devices (Simple info on what is connected)
![Monitor 1](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Monitor1.JPG)
![Monitor 2](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Monitor2.JPG)
![Monitor 3](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Monitor3.JPG)
![Monitor 4](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Monitor4.JPG)

## Applications
From the applications page, you can not only search what is available, but you can also install, update, and remove packages.
![Filter options and commands](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Applications1.JPG)
![Searching for SNES](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Applications2.JPG)
![Applications 3](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Applications3.JPG)

## Games
From the games page, you can upload games or view existing ones.
![Games 1](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Games1.JPG)
![Games 2](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Games2.JPG)
![Games 3](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Games3.JPG)
![Games 4](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Games4.jpg)


## Updates
Grabs the latest and greatest RetroPie Web Console, RetroPie-Setup, and RetroPie-Extra scripts. After it executes, it will tell you specifics on regarding directory, success, git URL, and last update.
![Pull from Master](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Script%20Update.JPG)

## Queue
You can view you past, present, and potentially future application install requests through the easy to use Queue search.

Includes these filters:
* Status (All, Completed, Failed, Executing, Queued)
* Priority (All, 1-10, 10+)
* Minimum Date
* Maximum Date
![Queue 1](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Queue.JPG)
![Queue 2](https://github.com/lashower/RetroPieWebConsole/blob/master/images/Queue2.JPG)
