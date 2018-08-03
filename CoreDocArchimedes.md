# Introduction #

This page has operating instructions for the Acorn Archimedes **BETA** core by Stephen Leary.

**CURRENTLY THIS CORE IS IN BETA STATUS**

  1. Basic internals are implemented.
  1. Basic Floppy disk support
  1. Sound support added but may not work in all situations.
  1. The core emulates an A3000 type machine with 4 MiB RAM with an ARM2a with caches disabled for now (has an A3010 style joystick interface).
  1. Core runs at ~91% of an ARM2 @ 8Mhz when using VGA Modes.
  1. Some games now run. Expect issues.

If someone has an MMC/SD card driver/podule then please mention it in the forums so it can be include it in the core.

# Links #

  * [Core binaries](https://github.com/mist-devel/mist-binaries/tree/master/cores/archimedes)
  * [Source code](https://github.com/mist-devel/mist-board/tree/master/cores/archie)
  * [The Amber CPU core](http://opencores.org/project,amber)
  * [Alternative core binary reportedly working on later MIST revisions](http://www.mediafire.com/file/1myv3d7jvd3jh4v/archimedes140MHZ.rar)

# Installation #

Make sure to upgrade to the latest MiST firmware first.

Copy the Archimedes core into the root folder of the SD card. To make the MiST start with this core, rename it to `core.rbf`.

Copy a version of the RISC OS ROM into the root folder, renaming it to `riscos.rom`. Emulators sometimes come with four files comprising the ROM image, see [here](http://arcem.sourceforge.net/manual/arcem-1.50.html#romimages) how to join these files into the one file needed by the Archimedes core and how to save the ROM from a real machine.

# Floppy disk images #

The current version supports two floppy drives. Floppy disk images ADF format and of exactly 819200 bytes in size are currently required. This is the most common format for the Acorn Archimedes. Note that this is not identical to Amiga .ADF format.

Images named `floppy0.adf` and `floppy1.adf` are auto-inserted into the floppy disk drives on startup. Other images can be selected via the on-screen-display (OSD) which can be opened using the **Print Screen** key.


---


# OSD Menu #

If the ROM is recognized the core should boot into RISC OS.
Press **Print Screen** to open the OSD menu (the MIST usual F12 is used by the Archimedes).

  * Floppy 0: Choose the floppy disk images to use for floppy 0
  * Floppy 1: Choose the floppy disk images to use for floppy 1
  * OS ROM: Choose the RISC OS rom to use
  * Firmware & Core: Change MiST core or upgrade firmware
  * Save config: Save current config for next boot

You can move to other pages of settings by pressing the right arrow key.

## Notes ##

  * For best results it is recommended to use this as the startup core.
  * If the core does not start, try resetting the MiST (first button next to the SD card slot)
  * Compatible versions of RISC OS are RISC OS 2, RISC OS 3.10, RISC OS 3.11 and RISC OS 3.19
  * Only RISC OS 3.1x supports (S)VGA compatible output for all screen modes.
  * Older RISC OS 2.xx versions will need a VGA to SCART cable at present (future versions may have a scandoubler).

## License notes ##

This core uses the Amber CPU core from OpenCores which is LGPL.
The core itself is dual licensed LGPL/BSD.


---


## Desktop videos ##

<a href='http://www.youtube.com/watch?feature=player_embedded&v=h0TMT6Tp068' target='_blank'><img src='http://img.youtube.com/vi/h0TMT6Tp068/0.jpg' width='425' height=344 /></a>
<a href='http://www.youtube.com/watch?feature=player_embedded&v=YG_RhA6UBnk' target='_blank'><img src='http://img.youtube.com/vi/YG_RhA6UBnk/0.jpg' width='425' height=344 /></a>


---


## RISC OS links ##

  * [German introduction to RISC OS 3.1x](http://riscosblog.huber-net.de/classic-risc-os-fuer-neueinsteiger/)
  * [Original A3010 Welcome Guide - contains a good introduction to RISC OS 3.1x](http://chrisacorns.computinghistory.org.uk/docs/Acorn/Manuals/Acorn_A3010WG.pdf)
  * [Scans of RISC OS-related manuals](http://chrisacorns.computinghistory.org.uk/docs/Acorn/Manuals/Manuals.html)