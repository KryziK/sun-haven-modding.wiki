# Manually
BepInEx can be installed manually by performing the following steps:

## 1. Download the correct version of BepInEx.
* At the time of writing, the ideal version of BepInEx is [5.4.21](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.21).
* Pick a version depending on your OS:
  * Windows (x64): [BepInEx_x64_5.4.21.0.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.21/BepInEx_x64_5.4.21.0.zip)
  * Linux/MacOS: [BepInEx_unix_5.4.21.0.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.21/BepInEx_unix_5.4.21.0.zip)

## 2. Extract the contents into the game root folder.
After you have downloaded the correct version, extract the contents of the zip archive into the game folder (the folder that Sun Haven is installed in).
|OS|Location|
|-|-|
|Windows|Where the `Sun Haven.exe` game executable is located.<br>This is likely `%ProgramFiles(x86)%\Steam\steamapps\common\Sun Haven`|
|Linux|Where the executable `<Game>.x86` or `<Game>.x86_64` is located.|
|MacOS|Where the game `<Game>.app` is located.|

**Note:** If you play Sun Haven on Steam, you can right click it in your Steam Library, "Manage" > "Browse local files".

## 3. Do a first run to generate configuration files.
### Windows
1. Simply run the game executable. This should generate BepInEx configuration file into BepInEx/config folder and an initial log file BepInEx/LogOutput.txt.

#### Linux/MacOS:
1. First, [Configure Steam to run BepInEx](https://docs.bepinex.dev/articles/advanced/steam_interop.html).
2. Then, open the included run script `run_bepinex.sh` in a text editor of your choice.
3. Edit the line `executable_name="";` to be the name of the game executable.
    1. On Linux, this is simply the name of the game executable.
    2. On macOS, this is the name of the game app with `.app` extension. For example: `SunHaven.app`
4. Finally, open the terminal in the game folder and make the run_bepinex.sh script executable: `chmod u+x run_bepinex.sh`
5. You can now run BepInEx by executing the run script: `./run_bepinex.sh`
6. This should generate BepInEx configuration file into BepInEx/config folder and an initial log file BepInEx/LogOutput.txt.

## 4. Install desired mods.
1. Exit the game after the first run.
2. Download your desired mods, and extract their folder or DLL into the `BepInEx/plugins` folder that was created in step #3.

## Resources
* [Official BepInEx Documentation](https://docs.bepinex.dev/articles/user_guide/installation/index.html)
* [Run Native Unix Games Through Steam](https://docs.bepinex.dev/articles/advanced/steam_interop.html)
* [Devopsdinosaur's BepInEx Troubleshooting Guide](https://forums.nexusmods.com/index.php?/topic/12717399-installing-troubleshooting-bepinex-for-sun-haven/)
# Other

BepInEx can be automatically installed via the XYZ mod manager TBD...