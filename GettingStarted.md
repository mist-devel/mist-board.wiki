This page covers the initial setup of a MiST FPGA board.

# What You Need

To set up your board, you will need:

* The MiST board itself.
* A USB keyboard.
* A micro USB phone charger, or a micro USB cable connected to a USB hub or computer.
* A FAT-formatted SD or SDHC card, at least 1GB.
* A VGA screen and cable.

For potential compatibility issues, see the [peripherals wiki page](https://github.com/mist-devel/mist-board/wiki/Peripherals).

# 1. Prepare the SD card

To set up your MiST FPGA board for the first time, we recommend using an Atari ST setup. Afterwards, you can continue [updating your board to the latest firmware and core](HowToInstallTheFirmware) or start using other cores.

You need to place three files in the root directory of your FAT-formatted SD card:

* `core.rbf`, the Atari ST FPGA core. Choose the appropriate one based on when you got your MiST: [for boards purchased before May 2015](https://github.com/mist-devel/mist-binaries/blob/master/cores/mist/core.rbf) or [for boards purchased May 2015 or later](https://github.com/mist-devel/mist-binaries/raw/master/cores/mist/core_181017.rbf). If either of these links are broken, just use the latest core_<something>.rbf, available [here](https://github.com/mist-devel/mist-binaries/tree/master/cores/mist).

> **A note about the Atari ST core versions:** The MiST board uses permanently-installed firmware in on-board flash as well as the FPGA core file on the SD card. If the versions of the firmware and the core differ too much, then the core may not boot. There have been two firmware versions installed on MiST boards before shipment, which is why there are two options for the core. Boards with the newer firmware from April 2015 started shipping in May 2015.

* `tos.img`, the ATARI ST operating system. You can use the latest [EmuTOS](https://sourceforge.net/projects/emutos/files/emutos/) or [a real TOS image](http://www.atariworld.org/tos-rom/). TOS 1.00, 1.02, 1.04, and 2.06 will all work in any language. Please note that copyright still applies to real TOS images.
* `disk_a.st`, [a default floppy disk image for drive A:](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/disk_a.st). Without a floppy disk enabled, booting may be very slow. TOS will automatically recognize this file and boot times will be much faster.

Optionally, you can also include:

* firmware below 200516: `system.fnt`, [the Atari font file](https://github.com/mist-devel/mist-binaries/blob/master/cores/mist/system.fnt), if you want to use it for initial boot messages. Otherwise, it will use the same font as the on-screen display.
* firmware since 200516: `system.fnt` is the common font file for on-screen display and MiST core initial boot messages. It must contain 8x8 fonts, 768 bytes (ASCII chars 32-127) or 1024 bytes (ASCII chars 0-127) length file. [Fonts_MiSTer](https://github.com/MiSTer-devel/Fonts_MiSTer/blob/master/README.md) repo has a large collection of fonts.

Make sure to name the files exactly as listed above: `core.rbf`, `tos.img`, `disk_a.st`, and optionally `system.fnt`.

# 2. Connect the Components

Once your SD card is ready, connect the components in the following order:

1. Insert the SD card into the MiST.
2. Connect the VGA screen and USB keyboard.
3. Connect the micro USB power source.
4. Switch the board on.

It should boot into the Atari ST desktop or into the kickstart splash screen.

If you used the wrong core, the video output may be broken or the core may not boot at all, but it will not damage your board at all. To fix it, replace the wrong core on the SD card with the correct version.

For other issues, check out the [troubleshooting page](https://github.com/mist-devel/mist-board/wiki/Troubleshooting).

# 3. Update the Firmware and Core

Once you've verified that your board is working and the Atari ST boots, you can update your board to the latest firmware and core. All boards are physically the same, so you can update regardless of the initial core you used.

You can find some information about the updates and changes in [the firmware and core changelog thread](http://www.atari-forum.com/viewtopic.php?f=115&t=26513).

### Firmware

You can check your current firmware version by opening the on-screen display (OSD) with `F12` and selecting `Firmware & Core`.

![Checking the firmware version](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/osd_fw_ver.jpg)

This displays the installed firmware version after `ARM s/w ver.`, as above.

To upgrade your firmware:

1. Download [the latest firmware](https://github.com/mist-devel/mist-binaries/tree/master/firmware), which will have the highest revision number.
2. Rename the `.upg` file to `firmware.upg` and upload it to your SD card.
3. Boot into your Atari ST setup and go to the `Firmware & Core` submenu.
4. Select `Update` and follow the instructions.

You can find more detail in [How to Install the Firmware](https://github.com/mist-devel/mist-board/wiki/HowToInstallTheFirmware).

### Core

To upgrade your Atari ST core:

1. Download [the latest core](https://github.com/mist-devel/mist-binaries/tree/master/cores/mist), which will have the highest revision number.
2. Rename the file to `core.rbf` and upload it to your SD card, replacing the existing `core.rbf`.

# Next Steps

Once the board works there are many things to explore:

* Press `F12` or the menu key on the connected keyboard to explore the on-screen display.
* Connect a USB mouse or speakers.
* Explore [other MiST cores](https://github.com/mist-devel/mist-board/wiki/CoreStatus).
* Learn how to put [multiple FPGA cores on a SD card](SDCardSetup) and how to start them via [Startup menu](https://github.com/sorgelig/Menu_MIST).
* Visit the [MiST section in the Atari Forum](http://www.atari-forum.com/viewforum.php?f=115).
* Visit the [MiST thread in the Minimig Forum](http://www.minimig.net/viewtopic.php?f=3&t=546).

If you prefer video tutorials, you can check out:

[![What is the MiST FPGA computer?](https://i.ytimg.com/vi/CVq_jzj_u8U/mqdefault.jpg)](https://www.youtube.com/watch?v=CVq_jzj_u8U)[![MiST FPGA computer first time guide](https://i.ytimg.com/vi/-j5NgsOtkAM/mqdefault.jpg)](http://www.youtube.com/watch?v=-j5NgsOtkAM)