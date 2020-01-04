Note: Some UI may look different, this is because this an updated page of the information originally written for Ishiiruka. All information applies.
# PrimeHack isn't working because of....

These are the most common problem(s):
* I cannot select my visor/beams! Please refer to [PrimeHack's settings to select your beam/visor buttons.](https://github.com/shiiion/Ishiiruka/wiki/Installation#primehack--fps-settings)

## Unwanted Dolphin Defaults
Some problems are related to dolphin's default settings. It's worth resetting your controls to default as this can sometimes solve problems and conflicts.
![](https://i.imgur.com/bcWIkqv.png)

# Visual Glitches

There isn't one perfect configuration for Dolphin, results vary based on hardware, software and drivers.
Here are some known problems and solutions:

* Screen flickering, sometimes crashes and general visual glitches can often be solved by enabling **Synchronize GPU Thread**, however this can cause a small performance hit:
![](https://i.imgur.com/i59iLRV.png)

* **Immediately Present XFB** can sometimes solve visual glitches, however like Sync GPU Thread, it can cause a small performance hit.
![](https://i.imgur.com/qALjOyZ.png)

* Prime 2 Scan Visor not working: Disable EFB to Texture or use **Automatically Disable EFB To Texture while scanning in MP2 & MP3**

![](https://i.imgur.com/bve71lo.png)

Sometimes this setting is required to prevent crashes/glitches, so a work-around is binding a key to toggle EFB To Texture by going to `Options > HotKeys > Graphics`:
![](https://i.imgur.com/sE4YnEL.png)

# Performance Increases

Once again, people get different results on different hardware, but there are some known speedups.

* Enable **Dual Core** and (if you want faster loading times) **Speed up Disc Transfer Rate**

![](https://i.imgur.com/Kioll9J.png)

* **Automatically disable "EFB to Texture" while scanning in MP2 & MP3**

![](https://i.imgur.com/bve71lo.png)

* Metroid Prime: 1, you can improve performance in water and lava with **Store EFB to Texture** enabled.

## Enhancements tab

**These settings depend on what your hardware can take and what kind of hardware you have, so to get the best settings for you, we recommend you try things.**

* **Anti-Aliasing**, on some computers, this setting can really destroy performance. If you're having issues, try reducing it. (I personally disable it entirely and my game looks great)

![](https://i.imgur.com/agHmDjI.png)

## NVIDIA users
You might find that you get better performance using PrimeHack [https://github.com/shiiion/Ishiiruka/wiki/Installation](Ishiiruka) and the Vulkan video backend.

## General tab
* **Backend**, we recommend you use either Vulkan or Direct3D 12. We suggest you do not use OpenGL as this has been known to cause performance issues.
* **Shader Compilation: Asynchronous**, this setting can reduce stuttering, particularly when loading new rooms.

![](https://i.imgur.com/ph7JflN.png)
# Known Bugs
This is a list of some bugs we're aware of and planning to fix. If there are any missing, please report them on the [PrimeHack Discord](https://discord.gg/tchQne2).
* Problems scanning small objects, particular to MP3