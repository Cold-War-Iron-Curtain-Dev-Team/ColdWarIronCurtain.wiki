
## Installation Issues

### Mod not appearing in launcher
If the mod doesn’t appear on the Launcher (or says it’s not present), make sure to check your Playset in the Launcher: click Mods > Manage Playset > Add More Mods, and select it. If this does not work, try the following steps.

1. Make sure you are subscribed to the correct Cold War Iron Curtain page on the Steam Workshop [Correct Cold War: Iron Curtain page on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1458561226)
1. Make sure the mod to is in a Playset.
   1. Click the small arrows at the right hand side of the Playset box (below the play button)
   1. Click ‘Add new Playset’
   1. Add a name to the new Playset
   1. Click ‘Add Mods’
   1. Click the checkbox on the right of ‘Cold War Iron Curtain’
1. If the mod still does not appear on the mods list after clicking on ‘Add mods’, download this [.mod file](https://drive.google.com/file/d/1GXU8rzfJTgrfh9KqCjr5BmTYaEyrrhfG/) and place it in the `mod` folder at `Documents\Paradox Interactive\Hearts of Iron IV\mod`
   * This forces the mod to appear on the mod list
1. If the mod loads the vanilla (no mod) version of HoI4
   1. Unsubscribe from the mod on Steam
   1. Delete folder `C:\Program Files (x86)\Steam\SteamApps\workshop\content\394360`
   1. Delete folder `Documents\Paradox Interactive\Hearts of Iron IV`
   1. Subscribe again on Steam
   1. If needed, repeat step ii and iii

### Crash on loading/startup

Some players (on old PCs mostly) either crash or freeze on ‘Precalculating naval Distances’. If that happens, try these steps one by one and try to launch the game with the mod loaded after each step.

1. Restart PC
1. Go to Windows Update and check if there are any pending updates
1. Verify your drivers for newer versions
1. Do a clean HoI4 Installation
   1. Fully uninstall HoI4
   1. Unsubscribe from the mod on Steam
   1. Delete folder `C:\Program Files (x86)\Steam\SteamApps\workshop\content\394360`
   1. Delete folder `Documents\Paradox Interactive\Hearts of Iron IV`
   1. Delete Folder `C:\Program Files (x86)\Steam\SteamApps\common\Hearts of Iron IV`
   1. Reinstall HoI4
   1. Verify game files in Steam
   1. Run base HoI4 vanilla without any mods to the main menu, then quit the game
   1. Subscribe again on Steam
   1. Add the mod to a Playset
1. Use the "-OpenGL" launch option on steam (right-click on Hearts of Iron IV on Steam, click on Properties then write -OpenGL in Launch Options
1. Download the following file and place it in “Documents\Paradox Interactive\Hearts of Iron IV\mod\CWIC Dev\Cold War Iron Curtain\interface”, replacing the file already there https://drive.google.com/file/d/1vffm8MPfKW8bEgsTZdewiKf0d-WjMfdr/view
This will disable the Main Menu video and might fix some very rare cases of this issue.
If you do did, then you will have to repeat this step every time you update the mod from got, since that will always replace this file with the git version
**This is the same as the _optimization submod_.**

1. If none of the above work, then I’m afraid you will need a better computer...

* If you load the mod up to the Main Menu and crash during “loading wire frames”, try lowering the Graphics Settings or doing steps 2.v and 2.vi.