# Manually
BepInEx can be installed manually by performing the following steps:

## 1. Download the correct version of BepInEx.
* At the time of writing, the ideal version of BepInEx is [5.4.22](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22).
* Pick a version depending on your OS:
  * Windows (x64): [BepInEx_x64_5.4.22.0.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.22/BepInEx_x64_5.4.22.0.zip)
  * Linux/MacOS: [BepInEx_unix_5.4.22.0.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.22/BepInEx_unix_5.4.22.0.zip)

## 2. Extract the contents into the game root folder.
After you have downloaded the correct version, extract the contents of the zip archive into the game folder (the folder that Sun Haven is installed in).
|OS|Location|
|-|-|
|Windows|Where the `Sun Haven.exe` game executable is located.<br>This is likely `%ProgramFiles(x86)%\Steam\steamapps\common\Sun Haven`|
|Linux|Where the executable `<Game>.x86` or `<Game>.x86_64` is located.|
|MacOS|Where the game `<Game>.app` is located.|

On Windows, your Sun Haven folder should look like this:

![image](https://github.com/KryziK/sun-haven-modding/assets/82416255/2c578f57-b295-4ca9-a2e1-7054959b667c)

**Note:** If you play Sun Haven on Steam, you can right click it in your Steam Library, "Manage" > "Browse local files".

## 3. (Optional) Do a first run to generate configuration files.
#### Windows
1. Simply run the game executable. This should generate BepInEx configuration file into `BepInEx/config` folder and an initial log file BepInEx/LogOutput.txt.

#### Linux/MacOS:
1. First, [Configure Steam to run BepInEx](https://docs.bepinex.dev/articles/advanced/steam_interop.html).
2. Then, open the included run script `run_bepinex.sh` in a text editor of your choice.
3. Edit the line `executable_name="";` to be the name of the game executable.
    1. On Linux, this is simply the name of the game executable.
    2. On macOS, this is the name of the game app with `.app` extension. For example: `SunHaven.app`
4. Finally, open the terminal in the game folder and make the run_bepinex.sh script executable: `chmod u+x run_bepinex.sh`
5. You can now run BepInEx by executing the run script: `./run_bepinex.sh`
6. This should generate BepInEx configuration file into `BepInEx/config` folder and an initial log file `BepInEx/LogOutput.txt`.

## 4. Install desired mods.
1. If you did step #3, exit the game after the first run.
2. Download your desired mods, and extract their folder or DLL into `BepInEx/plugins`.

On Windows, here's a sample of what the Custom Textures mod might look like once installed properly.

Note that, on Windows, you can either have texture replacement files loose within the CustomTextures folder, or you can organize them into sub-folders. **Note:** Just make sure you don't have two texture files with the same name (meaning they would replace the same texture) or else they may conflict!

#### Good:
![image](https://github.com/KryziK/sun-haven-modding/assets/82416255/b04a0c03-5645-4de7-a0bc-53da2c67c8ab)

#### Bad:
![image](https://github.com/KryziK/sun-haven-modding/assets/82416255/3b67d5b6-bdf5-4928-8e95-50d16c6ef6a2)

## Mac
Mac-specific instructions, provided by Morthy, can be found here:

https://docs.google.com/document/d/e/2PACX-1vS35RZEE9GSYzgCeNnZ1MhqS9wN_-LXwMBF48LIDQtjWl_aNC3y5qKa9UtjXwnlQDjSonvndUeXPp65/pub

## Resources
* [Official BepInEx Documentation](https://docs.bepinex.dev/articles/user_guide/installation/index.html)
* [Run Native Unix Games Through Steam](https://docs.bepinex.dev/articles/advanced/steam_interop.html)
* [Running under Proton/Wine (Linux/Mac/SteamOS/etc.)](https://docs.bepinex.dev/articles/advanced/proton_wine.html)
* [Devopsdinosaur's BepInEx Troubleshooting Guide](https://forums.nexusmods.com/index.php?/topic/12717399-installing-troubleshooting-bepinex-for-sun-haven/)