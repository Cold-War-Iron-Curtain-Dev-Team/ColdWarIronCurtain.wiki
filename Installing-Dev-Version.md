## Setting up the Development Version

1. Open the HoI4 mod folder at “Documents\Paradox Interactive\Hearts of Iron IV\mod”, creating the “mod” folder if it doesn’t exist.

1. Download the Dev version “Cold_War_Iron_Curtain.mod” file from the following link and place it in the “Documents\Paradox Interactive\Hearts of Iron IV\mod” folder. https://drive.google.com/file/d/16ZHeTmkWM6pFnjuvkHPnM2Q6H3iJFPG1/view?usp=sharing

1. Download and install Fork from https://git-fork.com/ (this is free, only bugs you occasionally, and is much better than GitHub)

1. Open Fork, and set a name, email and default folder for git. These don’t matter for CWIC Dev version, only if you later use Fork for your own git projects

1. Go to “File”, “Clone...” (or press Ctrl-N).

   1. Repository URL: “https://github.com/swf541/ColdWarIronCurtain/”
   1. Parent folder should be set to your HoI4 mod folder “C:\Users\user_name\Documents\Paradox Interactive\Hearts of Iron IV\mod”, but adjust it to your user.
   1. Name: “CWIC Dev” (careful with capitalizations, must be EXACTLY like this)

1. Press “Clone”

1. You will be prompted for a username and password (or not if you’re already logged into Git on this computer), enter your Gitlab username and password.

1. Wait as Fork downloads the mod. This may take a while depending on your internet speed.

1. When it completes, you will be shown the repository and the list of recent commits. The mod should now be ready to use, and Fork will show you as having the latest version.

## Updating the Development Version

1. Open Fork

1. Open the CWIC Dev repository

1. Press the “Pull” button, then “Pull” on the window that opens (or just Ctrl-Pull), and Fork should update the mod within a few seconds

## Installation Issues

1. If the mod doesn’t appear on the Launcher (or says it’s not present), make sure to check your Playset in the Launcher: click Mods > Manage Playset > Add More Mods, and select it.

1. Some players (on old PCs mostly) either crash or freeze on ‘Precalculating naval Distances’. If that happens try these steps 1 by 1 (trying to launch the game after each):

   1. Restart PC
   1. Go to Windows Update and check if there are any pending updates
   1. Verify your drivers for newer versions
   1. Do a clean HoI4 Installation
   1. Use the "-OpenGL" launch option on steam (right-click on Hearts of Iron IV on Steam, click on Properties then write -OpenGL in Launch Options
   1. Download the following file and place it in “Documents\Paradox Interactive\Hearts of Iron IV\mod\CWIC Dev\Cold War Iron Curtain\interface”, replacing the file already there https://drive.google.com/file/d/1vffm8MPfKW8bEgsTZdewiKf0d-WjMfdr/view
This will disable the Main Menu video and might fix some very rare cases of this issue.
If you do did, then you will have to repeat this step every time you update the mod from got, since that will always replace this file with the git version
**This is the same as the _optimization submod_.**
   1. If none of the above work, then I’m afraid you will need a better computer...

1. If you load the mod up to the Main Menu and crash during “loading wire frames”, try lowering the Graphics Settings or doing steps 2.v and 2.vi.

