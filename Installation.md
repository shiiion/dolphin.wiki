_[See here for a full list of supported games!](https://github.com/shiiion/dolphin/wiki/Frequently-Asked-Questions#does-this-work-with-the-gamecube-versions-of-metroid-prime)_

# Navigation
- [Downloading (Windows)](https://github.com/shiiion/dolphin/wiki/Installation#downloading)
  - [PrimeHack Updater](https://github.com/shiiion/dolphin/wiki/Installation#primehack-updater)
    - [Using the Updater as a launcher (Optional)](https://github.com/shiiion/dolphin/wiki/Installation#using-the-updater-as-a-launcher-optional)
    - [Windows cannot access the specified device, path or file..](https://github.com/shiiion/dolphin/wiki/Installation#windows-cannot-access-the-specified-device-path-or-file)
  - [Downloading Manually](https://github.com/shiiion/dolphin/wiki/Installation#downloading-manually)
  - [Ishiiruka](https://github.com/shiiion/dolphin/wiki/Installation#ishiiruka)
    - [Setting the PrimeHack Updater to download Ishiiruka](https://github.com/shiiion/dolphin/wiki/Installation#setting-the-primehack-updater-to-download-ishiiruka)
- [Settings](https://github.com/shiiion/dolphin/wiki/Installation#settings)
  - [Adding your dump](https://github.com/shiiion/dolphin/wiki/Installation#adding-your-dump)
  - [Changing PrimeHack Settings](https://github.com/shiiion/dolphin/wiki/Installation#changing-primehack-settings)
  - [Beams and Visors](https://github.com/shiiion/dolphin/wiki/Installation#beams-and-visors)
  - [PrimeHack Defaults (Important)](https://github.com/shiiion/dolphin/wiki/Installation#primehack-defaults-important)
  - [Performance Guide](https://github.com/shiiion/dolphin/wiki/Performance-Guide)
  - [Glitches and Bugs](https://github.com/shiiion/dolphin/wiki/Glitches-and-Bugs)

# Downloading (Windows)
## VCRUNTIME140_1.DLL
![VCRUNTIME](https://i.imgur.com/FrWWuaG.png)

PrimeHack needs [Microsoft Visual C++ Redistributable 2019 x64](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads) to be installed.

### [You can download it here.](https://aka.ms/vs/16/release/vc_redist.x64.exe)

## PrimeHack Updater
The [PrimeHack Updater](https://github.com/SirMangler/PrimeHack-Updater/releases/latest) downloads PrimeHack automatically, and keeps it updated. You can use the updater as a launcher to go directly into the game or to just start Dolphin.

To use the updater, place `PrimeHack.Updater.exe` into a folder and run it.

![UpdaterPage](https://i.imgur.com/1jbEhsa.png)

### Using the Updater as a launcher (Optional)

You can set the launcher to boot directly into `Metroid Prime: Trilogy` or `Metroid Prime` by setting a QuickLaunch path.
You are given three options.
 - **Yes** will make the Updater boot directly into your selected ISO
 - **Never** will only start Dolphin and will not ask again.
 - **Ask Later** will show this screen the next time you start the Updater.  

   ![QuickLaunch](https://i.imgur.com/jX1KFgM.png)

### Windows cannot access the specified device, path, or file..
![Blocked](https://i.imgur.com/GN0GW0J.png)

This is because Windows has decided to block the PrimeHack Updater because you downloaded it from the internet. 

You must right click `PrimeHack.Updater.exe`, go to `Properties`, and select `Unblock`, at the bottom of the screen. The same problem may occur for `Dolphin.exe`.

***
## Downloading Manually
You do not need to use the Updater, you can simply [download PrimeHack directly](https://github.com/shiiion/dolphin/releases/latest) and extract it into an *empty* folder.

***

## Ishiiruka (Optional)
PrimeHack is offered in an [Ishiiruka version](https://github.com/shiiion/ishiiruka/) as well as the regular version of PrimeHack. The majority of users will want to use **regular** PrimeHack. You can download PrimeHack-Ishiiruka manually or alternatively use the PrimeHack Updater.

### Setting the PrimeHack Updater to download Ishiiruka
You can make the PrimeHack Updater download Ishiiruka instead by editing `updater.cfg` and setting **mainbranch** to **False**

![UpdaterIshiiruka](https://i.imgur.com/J8oXLx8.png)

# Settings

## Adding your dump
If you haven't setup Dolphin before, you'll see a grey screen asking you to set a game directory. You can double click this window and select the folder containing your [dump of Metroid Prime: Trilogy](https://dolphin-emu.org/docs/guides/ripping-games/). 
Alternatively you can navigate to `Config > Paths` and select **Add...**

![DolphinFront](https://i.imgur.com/3E4KG0x.png)

## Changing PrimeHack Settings
You can change your PrimeHack controls and settings by going to `Controllers > Wii Remote 1 Configure > PrimeHack`

**Camera Sensitivity** is your regular aiming sensitivity.
**Cursor Sensitivity** is the mouse sensitivity in menus.

![PrimeHackTab](https://i.imgur.com/umJhNPr.png)

## Beams and Visors
The reticle is locked, meaning the original beams and visor menus are unusable, so PrimeHack disabled them. In order to select beams or visors, you must press an associated bind or use the `Next`/`Previous` binds to scroll through them.

By *default*, you select **Scan Visor** by pressing `E + 1`, the same way you do `Ctrl + C` to copy. To select **Power Beam**, you simply press `1`. 

![BeamsVisors](https://i.imgur.com/cITt2gb.png)

## PrimeHack Defaults (Important)
PrimeHack has defaults designed to play all three Metroid games. This includes controls to change beams and visors, and motion controls in Prime 3. Dolphin's defaults can cause minor issues with PrimeHack.

See the *default controls guide (to be completed)*

**We highly recommend you press this button to ensure these defaults are selected.**

![Defaults](https://i.imgur.com/aPh5Xxs.png)

## Setting up a Controller
*To be completed*

## Performance Guide
[See the performance guide page..](https://github.com/shiiion/dolphin/wiki/Performance-Guide)

## Glitches and Bugs
[See the glitches and bugs page..](https://github.com/shiiion/dolphin/wiki/Glitches-and-Bugs)