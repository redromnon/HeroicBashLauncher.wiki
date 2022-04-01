_Note: This guide is subject to change over time_

## Setup Guide

1. Install **Heroic Games Launcher** and **Flatseal** from **Discover (Software Store)**.

2. Log in to your **Epic Games** and/or **GOG account**.

3. Install any game(s).

4. [Download the latest release of Bash Launcher (Flatpak version)](https://github.com/redromnon/HeroicBashLauncher/releases).

5. In **Flatseal**, enable the _All user files_ or set the path to the HeroicBashLauncher directory in _Other files_ under **Filesystem** for **Heroic Games Launcher**.

6. Run the **HeroicBashLauncher executable** in **GameFiles** with a double-click. You should be greeted by the _Process Finished_ dialog at the end along with the newly generated **AddToSteam.sh** script placed in the above directory.

## Adding and Running Games from Steam

You will find launch scripts for all of your installed games under **GameFiles.** For newly installed games, run the executable again.

1. Verify if the games' **.sh** files launch the game with a double-click. 

2. Run the **AddToSteam.sh** script with a double-click and select a game to be added to **Steam**. You should be greeted by the _Process Finished_ dialog at the end.

3. Repeat **Step 2** to add more games to **Steam**.

4. Restart **Steam** or switch to the **Game Mode UI** to find your **Heroic** games added to your _Library_.

## Issues

If you're having problems in running the executable or launching a game's launch script - 

1. Make sure the game launches from **Heroic Games Launcher**.

2. Right-click anywhere on the **HeroicBashLauncher** or **GameFiles** folder and select the "Open in Terminal" or similar option.

3. Type the following command `./HeroicBashLauncher` or `./<GameName>_Heroic.sh` and run.

The errors will now be displayed on the terminal. Feel free to [submit an issue](https://github.com/redromnon/HeroicBashLauncher/issues) or report it on Discord.

 