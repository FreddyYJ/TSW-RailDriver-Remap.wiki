## Contribution

### Prerequisites

* Windows 10+ (11 is recommended)
* Epic Games Launcher with your account
* Latest Train Sim World (Steam or Epic Games version)

### Setup environment

#### 1. Install TSW PC Editor

Run the Epic Games Launcher, login, and move to the store of latest Train Sim World Standard Edition by searching it.
Scroll down to "Train Sim World 6 edition" and find "Train Sim World PC Editor".
Don't worry: it's free. Just download and install it.

I recommend to install the editor in your custom path, without space and non-ASCII characters in the path.

* Note: PC Editor is only available at Epic Games, not in Steam, but it supports TSW Steam version too.

![Epic Games Store](https://github.com/FreddyYJ/TSW-RailDriver-Remap/blob/main/images/epic-games-store.png)

This editor is based on Unreal Engine editor v4.26.1.

Before moving to the next step, run TSW Editor once to initialize the files and directories.

#### 2. Install TSW-RailDriver-Remap

Clone this repo in the directory you want.
I highly recommend to clone outside from TSW Editor installation.

```
git clone https://github.com/FreddyYJ/TSW-RailDriver-Remap.git
```

After cloning, you have to synchronize the assets and scripts to your TSW Editor installation.
The main working directory is
```
<path-to-editor>\TrainSimWorldPCEditor\TS2Prototype
```

There are several options to do this.

1. Manual Copy & Paste

Just copy `Mods`, `Plugins` and `Saved` directories to main work directory.
After you modify them, copy and paste them back to the repo.

2. Synchronize the directories

The scripts below automatically synchronize the files.
This script is generate by AI and I didn't test it.
You may modify some codes or paths.

```batch
@echo off
set /p EDITOR_ROOT="Editor project root (e.g. <path to editor>\TrainSimWorldPCEditor\TS2Prototype): "

if not exist "%EDITOR_ROOT%" (
    echo Error: Path not found.
    pause & exit /b 1
)

set REPO_BASE=%~dp0

for %%D in (Mods Plugins Saved) do (
    if exist "%EDITOR_ROOT%\%%D" (
        echo Syncing %%D...
        xcopy /e /y /i "%EDITOR_ROOT%\%%D\*" "%REPO_BASE%%%D\" > nul
    ) else (
        echo [SKIP] %%D
    )
)

echo Done!
pause
```

3. Copy the files and create junction

Most comfortable way is copying every files into editor work directory and create junctions in the repo.

First, copy every files in `Mods`, `Plugins` and `Saved` into the working directory.
Be careful the path after paste in `TS2Prototype`.

And then, remove `Mods`, `Plugins` and `Saved` directory in the repo.

Lastly, open the Command Prompt and create junctions with:
```batch
mklink /J "<path to repo>\TSW6-RailDriver-Remap\Plugins" "<path to editor>\TrainSimWorldPCEditor\TS2Prototype\Plugins"
mklink /J "<path to repo>\TSW6-RailDriver-Remap\Mods" "<path to editor>\TrainSimWorldPCEditor\TS2Prototype\Mods"
mklink /J "<path to repo>\TSW6-RailDriver-Remap\Saved" "<path to editor>\TrainSimWorldPCEditor\TS2Prototype\Saved"
```

This will create junctions in the repo.

#### 3. Verify the installation

Run the TSW Editor, and check the installation.

1. Check "Mod Manager" and check there are a lot of mods.
2. In "Content Browser", open the folder and click "DLG_DB_BR146-2". Move to Data > EHC and check there are two files: "EHC_DLG_DB_BR146-2" and "EHC_DLG_DB_BR146-2_BAK".

Until now, you are all set to start your work!

### Modify the remaps

To modify the remaps for specific locomotives, go to Mod Manager and click the mod you want to work.
Check the proper plugins to modify.
It may have multiple plugins for a single locomotive.

After you check the proper plugin, move to it in Content Browser.
A RailDriver mapping asset is usually in Data > EHC or "RailDriver Remapping".

In the folder, there will be two data assets: modified one and original backup.
Please do not change anything in backup file (a file ends with `_BAK`).
Just change the other data asset.

Refer to `index.odp` in the repository to know how to change the remapping.

After changing, don't forget to save it!

### Create a pak file

After changing a remapping, go to Mod Manager, select changed mod and press "cook".

To start cooking, press "Start cooking".
It will takes about 5 minutes, depends on the number of plugins.

After cooking finished, move to `TS2Prototype\Saved` and run `Run_This.bat`.
The editor may create some unnecessary files in default, so run this script to remove them to make the mod works properly.

And then, Move to `ModStaging` and run `Rebuild <mod> Package.bat` to re-package the mod after removing unnecessary files.

Finally, the pak file is generated!
Install it to your TSW installation folder and check your changes!

### Issues when creating a mod

1. Build failure when cooking the mod
  -> Delete `ModStaging` in `Saved` and `Saved` folder in `Plugins\DLC\<plugin>`, and try again.
2. Copy failure when copying the pak file into TSW installation folder (`TS2Prototype\Content\DLC`)
  -> Close both TSW Editor and TSW game itself, and try again.
3. Changed locomotive is gone at in-game
  -> Don't forget to run `Run_This.bat` and `Rebuild <mod> Package.bat`. Try again after running them.