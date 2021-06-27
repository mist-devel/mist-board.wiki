# Introduction #

This page has operating instructions for the Amiga core, which is a version of [_Minimig_](https://www.techtravels.org/wp-content/uploads/pefiles/minimig/weeren001/minimig.html) customized for the MiST.

# Links #

  * [Core Binaries](https://github.com/mist-devel/mist-binaries/tree/master/cores/minimig-aga)
  * Minimig AGA Source Code
    * [github.com/rkrajnc](https://github.com/rkrajnc/minimig-mist)
    * [github.com/mist-devel](https://github.com/mist-devel/minimig-mist) (archived)
  * Minimig AGA+[RTG](https://en.wikipedia.org/wiki/Retargetable_graphics)+[Akiko](https://en.wikipedia.org/wiki/Amiga_custom_chips#Akiko) Source Code
    * [github.com/robinsonb5](https://github.com/robinsonb5/MinimigAGA_TC64) (archived)
    * [github.com/minimig-dev](https://github.com/minimig-dev/MinimigAGA-MiST-TC64)
  * [INI file to disable scandoubler](https://github.com/mist-devel/mist-binaries/blob/master/cores/mist.ini)
  * [MinimigUtils](https://github.com/mist-devel/mist-binaries/blob/master/cores/minimig-aga/MinimigUtils.adf), a floppy disk image with utilities & drivers:
    * wheel mouse support: _WheelDriver_, _FreeWheel_
    * Picasso96 driver for RTG
    * _SetAkiko_ to enable C2P hardware conversion
    * FAT95 driver and Mount File for SD card
    * Keymaps

# Installation #

Copy the minimig FPGA core into a root folder of the SD card. To make the MiST start with this core, rename it to `core.rbf`.

Copy a version of the Kickstart ROM into the root folder, renaming it to `kick.rom`. Kickstart 1.2, 1.3, 2.0 and 3.1 have been tested. Very good compatibility has been reported on firmware 2.0 37.350 for A600.

Disk files (HDF, ADF) can be copied anywhere on the SD card, including subfolders.
If you have many files you might want to store them sorted by type (games/apps) and alphabetical folders for finding files easily.

_For the BETA AGA core_

You can optionally copy files `minimig.art`, `minimig.cop`, and `minimig.bal` to have an animation at boot.


---


# OSD Menu #

If the Kickstart ROM is recognized you should see the familiar "insert disk" logo.
Press F12 to open the OSD menu.

<img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/amiga_start.jpg' title='OSD Menu' width='320px' />

  * df0: select first floppy disk (.adf)
  * df1: select second floppy disk (.adf)
  * +/- : press +/- on numeric keypad to add or remove floppy disk drives
  * \<Backspace\>: removes the disk images from all floppy disk drives
  * Floppy disk turbo: enable faster load, only compatible with some Kickstart versions
  * Hard disk settings: configure mass storage options

You can move to other pages of settings by pressing the right arrow key:

<img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/amiga_osd2.jpg' title='OSD Menu 2' width='320px' />

  * **Load/Save config**: store up to 5 different configurations (and define startup config)
  * **Chipset settings**: configure CPU (68000/68010/68020), turbo mode, video mode (PAL/NTSC), Amiga chipset (OCS/ECS/AGA) and CD32Pad
  * **Memory settings**: configure RAM (Chip, Slow, Fast), ROM file and debug monitor HRTmon
  * **Video settings**: scanline and smoothing options (Lores Filter, Hires Filter, Scanlines, Dither)

<img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/amiga_osd3.jpg' title='OSD Menu 3' /> <img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/amiga_osd4.jpg' title='OSD Menu 3' />





## Notes ##

  * PAL video mode is 720x576p at 50Hz
  * NTSC video mode is 720x480p at 60Hz
  * On the AGA core, use Maximum Fast RAM to enable full speed.


---


## Gameplay videos (AGA beta core) ##

<a href='http://www.youtube.com/watch?feature=player_embedded&v=PAebp_4ulHo' target='_blank'><img src='http://img.youtube.com/vi/PAebp_4ulHo/0.jpg' width='425' height=344 /></a>

<a href='http://www.youtube.com/watch?feature=player_embedded&v=d4OMVJOOrWU' target='_blank'><img src='http://img.youtube.com/vi/d4OMVJOOrWU/0.jpg' width='425' height=344 /></a>

<a href='http://www.youtube.com/watch?feature=player_embedded&v=2wmm0lQLSHg' target='_blank'><img src='http://img.youtube.com/vi/2wmm0lQLSHg/0.jpg' width='425' height=344 /></a>

<a href='http://www.youtube.com/watch?feature=player_embedded&v=HDA5D0HNhbc' target='_blank'><img src='http://img.youtube.com/vi/HDA5D0HNhbc/0.jpg' width='425' height=344 /></a>