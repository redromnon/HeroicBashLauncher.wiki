_Note: This guide is subject to change over time_

## Setup Guide

1. Install **Heroic Games Launcher** and **Flatseal** from **Discover (Software Store)**.

2. Log in to your **Epic Games** and/or **GOG account**.

3. Install any game(s).

4. [Download the latest release of Bash Launcher (Flatpak version)](https://github.com/redromnon/HeroicBashLauncher/releases).

5. In **Flatseal**, select **Heroic Games Launcher Flatpak** under _Applications_ and allow it to access the directory Bash Launcher. 
   - i.e. under **Filesystem**, either add the **HeroicBashLauncher** directory as a new in _Other files_ or simply toggle the _All user files_ option for simplicity.

6. Run the `setup.sh` script. 

7. **If you're a Steam Deck user**, you should be greeted by the _Process Finished_ dialog at the end and your entire **Heroic** library will be automatically synced to **Steam**.

8. **If you're a Non-Steam Deck user**, you should be greeted by the _Process Finished_ dialog at the end along with the newly generated **AddToSteam.sh** script placed in the above directory.

## Adding and Running Games from Steam

You will find launch scripts for all of your installed games under **GameFiles.** For newly installed games, run the executable again.

1. Verify if the games' **.sh** files launch the game with a double-click.

2. **If you're a Steam Deck user**, skip to **Step 5**.

3. Run the **AddToSteam.sh** script with a double-click and select a game to be added to **Steam**. You should be greeted by the _Process Finished_ dialog at the end.

4. Repeat **Step 3** to add more games to **Steam**.

5. Restart **Steam** or switch to the **Game Mode UI** to find your **Heroic** games, along with the game's **cover art**, added to your _Library_.

## Issues

If you're having problems in running the executable or launching a game's launch script - 

- Make sure the game launches from **Heroic Games Launcher**.

- In some cases, the program fails to run when **Steam** is already running in the background. Exit Steam, run the program, and launch Steam again.

- The program will crash if the **shorcuts.vdf** file is not found. It is present in `/.steam/steam/userdata/<Your-Steam-ID>/config/shortcuts.vdf`. (Multiple account support coming soon)

- The program will also crash or fail to run the launch script if any of the game-related folder name has a special character (like **Wine Prefix**). Consider deleting that symbol.

- Don't enable the **Proton compatibility layer** for the newly added launch script. You're not trying to run a game but a script. You can set the **Wine/Proton version** under the game's settings in **Heroic** itself.

- Check the logs to debug the issue.

   - For game launch scripts, the logs are present under `GameFiles/logs`
   - For the program, the log is present in the base directory

If it's not working for you, feel free to [submit an issue](https://github.com/redromnon/HeroicBashLauncher/issues) or report it on Heroic's Discord channel.

 