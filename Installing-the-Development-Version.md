> [!IMPORTANT]
> * We recommend at least 20 GB of free storage space
> * The Development Version is basically an alpha, it is not 100% stable
> * Things will be broken in it, if you want a more playable experience use the [Steam Version](https://steamcommunity.com/sharedfiles/filedetails/?id=1458561226) of the mod
> * We use different git branches for different content, ask on our Discord if you're not sure which one to use
> * **This version is not for everybody**. Although this guide is simplified as much as possible it still requires you to do more technical stuff to set it up

***

## Setting up the Development Version

1. Open the HoI4 mod folder which can be found in Windows at `Documents\Paradox Interactive\Hearts of Iron IV\mod`. Adjust it to your user and create the “mod” folder if it doesn’t exist.

1. Download the Dev version “Cold_War_Iron_Curtain.mod” file from the following link and place it in the `Documents\Paradox Interactive\Hearts of Iron IV\mod` folder. https://drive.google.com/file/d/16ZHeTmkWM6pFnjuvkHPnM2Q6H3iJFPG1/view?usp=sharing. You might have to rename it to a .mod file if it downloads as a .mpeg
    1. Open the .mod file in notepad or other .txt editor and change the path line to your mod path, example `path="C:/Users/user/Documents/Paradox Interactive/Hearts of Iron IV/mod/CWIC Dev/Cold War Iron Curtain"` **This has to be forward slash /**

1. Download and install a Git client of your choice. Any client works, for example:
    * [GitHub Desktop](https://desktop.github.com/) (simplest for beginners)
    * [Fork](https://git-fork.com/)
    * [Git for Windows](https://git-scm.com/download/win) (command line)

1. If your client asks you to set a name and email on first launch, enter anything you like. These don’t matter for the CWIC Dev version, they are only used if you later make your own commits.

1. Clone the repository using your client’s **Clone** option (usually under “File” → “Clone repository...”):
    1. Repository URL: `https://github.com/swf541/ColdWarIronCurtain.git`
    1. Location / parent folder: your HoI4 mod folder. For Windows that should be `C:\Users\user_name\Documents\Paradox Interactive\Hearts of Iron IV\mod`. Adjust it to your user.
    1. Folder name: `CWIC Dev` (careful with capitalization, it must be EXACTLY like this so it matches the path in the .mod file)

    > **Command line:** open a terminal in your mod folder and run
    > `git clone https://github.com/Cold-War-Iron-Curtain-Dev-Team/ColdWarIronCurtain.git "CWIC Dev"`

    > **GitHub Desktop:** it puts the repository in a folder named after the repo by default. Make sure the final “Local path” ends in `\mod\CWIC Dev`.

1. If you are asked to sign in, sign in with your GitHub account. The repository is public, so most clients will not ask.

1. Wait while the client downloads the mod. This may take a while depending on your internet speed.

1. When it completes, the mod is ready to use.

1. The current development build is on the `development-branch` branch. Scroll down to learn how to switch branches.

## Updating the Development Version

1. Open your Git client and select the CWIC Dev repository

1. **Pull** the latest changes:
    * **GitHub Desktop:** “Fetch origin”, then “Pull origin”
    * **Fork:** the “Pull” button, then “Pull” in the window that opens
    * **Command line:** `git pull` inside the `CWIC Dev` folder

## Changing the Branch

1. Make sure you have pulled the newest changes before you continue

1. Switch (check out) to the branch you want, for example `development-branch`:
    * **GitHub Desktop:** click “Current branch” at the top, then select the branch (remote branches are listed under “Other branches”)
    * **Fork:** in the left panel under **Remotes**, double-click the branch, then click **Track** in the “Track Remote Branch” window
    * **Command line:** `git switch development-branch` inside the `CWIC Dev` folder

1. Pull again after switching so the branch is up to date