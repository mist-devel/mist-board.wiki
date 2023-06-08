## One Chip to Rule them All ##

For discussion, find us at [Atari-Forum](http://www.atari-forum.com/viewforum.php?f=115).

Get your own MIST board e.g. from [Lotharek in Poland](https://lotharek.pl/productdetail.php?id=45), [Dragonbox shop in Germany](https://www.dragonbox.de/konsolen/sonstige-konsolen/), [AMedia in France](https://www.amedia-computer.com/en/accueil/275-mist-midi-13-board-black-metal-case.html), [Amigastore in Spain](https://amigastore.eu/en/358-mist-midi-fpga-computer-with-midi-add-on.html) or [Retrolemon in UK](https://retrolemon.co.uk/fpga-computers/12-mist-14-metal-case.html)

![](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/mist-midi-13-board-black-metal-case.jpg)

The MIST board was designed to implement classic 16 bit computers like the Amiga, Atari ST(E) or the Apple Macintosh (and even early 32 bit computers like the Acorn Archimedes) as a System-on-a-Chip using modern hardware. But it equally well supports 8 bit systems like the Atari 800/XL, ZX81, ZX Spectrum, C64, Atari VCS, Atari 5200, Colecovision, Apple II, Sega Master System, Nintendo Gameboy, Nintendo NES, Odyssey2 plus others and 16 bit consoles SNES, Genesis/Megadrive, PC Engine. It also supports over 450 Arcade games!

The MIST board is not about emulation. It's about the [re-implementation of the original hardware itself in so-called FPGAs](WhatIsThis).

Videos (click to view):

<a href='https://www.youtube.com/watch?v=CVq_jzj_u8U' target='_blank'><img src='https://i.ytimg.com/vi/CVq_jzj_u8U/mqdefault.jpg'/></a><a href='http://www.youtube.com/watch?feature=player_embedded&v=-j5NgsOtkAM' target='_blank'><img src='https://i.ytimg.com/vi/-j5NgsOtkAM/mqdefault.jpg'/></a>



### Latest news ###

| _Date_ |  _News_ |
|:----|:----------------------------------------------------------------------------------------------------------------------|
|08-Jun-2023 | [Neo Geo core](https://github.com/mist-devel/mist-binaries/tree/master/cores/neogeo) released. Ported by Gyurco. |
|22-Apr-2023 | New IBM PC/XT core released. [Info](https://github.com/somhi/PCXT_DeMiSTify) and [MIST binaries](https://github.com/mist-devel/mist-binaries/tree/master/cores/pcxt).|
|21-Apr-2023 | Arcade news: [Irem M92](https://www.system16.com/hardware.php?id=747) released in [Gehstock's repo](https://github.com/Gehstock/Mist_FPGA_Cores/tree/master/Arcade_MiST/IremM92%20Hardware).|
|12-Sept-2022 | [Minimig-AGA](https://github.com/mist-devel/mist-binaries/tree/master/cores/minimig-aga) got ATAPI CD-ROM support with CD audio playing. Arcade news: [Irem M72](https://www.system16.com/hardware.php?id=738) by Martin Donlon is in [Gehstock's repo](https://github.com/Gehstock/Mist_FPGA_Cores/tree/master/Arcade_MiST/IremM72%20Hardware).|
|30-March-2022 | [MiSTery](https://github.com/mist-devel/mist-binaries/tree/master/cores/mistery) supports the Cubase dongle internally |
|15-July-2021 | [PC Next186](https://github.com/mist-devel/mist-binaries/tree/master/cores/next186) core ported by Gyurco, PC MSDOS on the MiST!!! |
|04-July-2021 | Jotego releases [CPS2 arcade games](https://github.com/jotego/jtbin). <BR>[QL](https://github.com/mist-devel/mist-binaries/tree/master/cores/ql) speed selection and keyboard fixes. |
|27-June-2021 | [QL](https://github.com/mist-devel/mist-binaries/tree/master/cores/ql) adds second microdrive and ROM selection support |
|25-May-2021 | [Firmware update](https://github.com/mist-devel/mist-binaries/blob/master/firmware/firmware_210525.upg) supports exFAT with large(>4Gib) files.<br>[PCEngine/TurboGrafx16](https://github.com/mist-devel/mist-binaries/blob/master/cores/pcengine/) CD-ROM support!|
|08-Mar-2021 | [ZX Spectrum Next](https://github.com/mist-devel/mist-binaries/tree/master/cores/zxn) core ported by Gyurco. |
|19-Jan-2021 | Had to change the 100+ Arcade games to 200+ Arcade games. |
|23-Dec-2020 | The latest firmware supports saving NVRAM from cores into .RAM files. Midway MCR2/MCR3/Spy Hunter, Williams Defender/Robotron and Jotegos' CPS15 got support for saving service menu settings and high scores. |
|14-Sep-2020 | Minimig-AGA got RTG and C2P support by Alastair M. Robinson. Get it from [retroramblings.net](https://retroramblings.net/?p=1453), then prepare for [Doom Attack](http://aminet.net/package/game/shoot/DoomAttack-AIO)! **Update:** the core binary is at the [usual place](https://github.com/mist-devel/mist-binaries/tree/master/cores/minimig-aga).|
|08-Sep-2020 | New core: [TI-99/4A](https://github.com/mist-devel/mist-binaries/tree/master/cores/ti994a). |
|21-Aug-2020 | Lots of work done in recent months on many cores. Improvements/fixes for ZX Spectrum, Amiga, C64, A2600, MiSTery. Audio clock fixes in Archimedes. Alternative Amstrad CPC core. Jotego releases arcade cores [Bubble Bobble & Tokio.](https://github.com/jotego/jtbin) |
|30-May-2020 | [BBC Micro](https://github.com/mist-devel/mist-binaries/tree/master/cores/bbc) core has been updated with Master 128 mode & floppy disc, better video and improved timings. Mode 7 now displays using interlaced output (like the original hardware) |
|23-May-2020 | [Capcom CPS Arcade](https://github.com/jotego/jtbin) core released by Jotego. Use the [MRA tool](https://github.com/mist-devel/mra-tools-c/tree/master/release) to create ROMS & ARC files for it and get the MRA files from Jotego's site. Upgrade to the latest firmware. |
|21-May-2020 | Experimental General Sound interface in the [ZX Spectrum core](https://github.com/mist-devel/mist-binaries/tree/master/cores/spectrum). Need to update the ROM file also.| 
|16-May-2020 | The [Archimedes](https://github.com/mist-devel/mist-binaries/tree/master/cores/archimedes) finally supports saving the CMOS RAM. It needs a [firmware update](https://github.com/mist-devel/mist-binaries/tree/master/firmware), too.| 
|02-May-2020 | Don't forget to check your favourite demo in the [C64 core](https://github.com/mist-devel/mist-binaries/tree/master/cores/fpga64). Massive fixes in every components, especially in the VIC-II chip!| 
|31-Jan-2020 | More stunning Arcade cores from Gehstock & Gyurco: Williams Bubbles, Joust, Robotron 2084, Sinistar, Splat, Stargate, (and Defender fixes) in [Gehstock collection](https://github.com/Gehstock/Mist_FPGA_Cores).| 
|23-Jan-2020 | [Atari 2600](https://github.com/mist-devel/mist-binaries/tree/master/cores/a2600) fixed by gyurco. Haunted House now works! Arcade cores Rampage,Journey,Power Drive,Sarge,Sky Skipper,Max RPM & Tropical Angel released in [Gehstock collection](https://github.com/Gehstock/Mist_FPGA_Cores). Black Tiger released by [Jotego](https://github.com/jotego/jtbin)| 
|19-Dec-2019 | Even more arcade cores in [Gehstock's collection](https://github.com/Gehstock/Mist_FPGA_Cores/tree/master/Arcade_MiST) (Bomb Jack, Spy Hunter, Tapper, Timber, Atari Tetris and many more!)
|18-Nov-2019 | Jotego releases more [Arcade cores](https://github.com/jotego/jtbin) (Commando, Vulgus, Tiger Road, Bionic Commando, GunSmoke)
|26-Sep-2019 | [Nintendo SNES](CoreDocSNES) core ported to MIST by gyurco! Port of srg320's core.
|20-Aug-2019 | New [Atari ST/STe](https://github.com/mist-devel/mist-binaries/tree/master/cores/mistery) core based on original schematics and many cycle-exact components.
|20-May-2019 | Finally the main 8-bit cores got native tape format support: TAP for [C64](https://github.com/mist-devel/mist-binaries/blob/master/cores/fpga64), [C16](https://github.com/mist-devel/mist-binaries/blob/master/cores/c16) and [VIC-20](https://github.com/gyurco/VIC20_MiST/releases), TZX for [ZX-Spectrum](https://github.com/sorgelig/ZX_Spectrum-128K_MIST/tree/master/releases) and CDT for [Sorgelig's Amstrad CPC](https://github.com/sorgelig/Amstrad_MiST/tree/master/releases) and [Renaud Helias' Amstrad](https://github.com/mist-devel/mist-binaries/tree/master/cores/amstrad)
|29-Apr-2019 | New [1943](https://github.com/jotego/jtbin) arcade game from Jose Tejada (Jotego).
|19-Jan-2019 | New [Ghost'n Goblins](https://github.com/jotego/jtbin) arcade game from Jose Tejada (Jotego). 

These project pages contain the source code for the firmware of the MIST FPGA board as well as e.g. the Atari ST and Amiga FPGA cores.

# Featured Wiki Pages #

Start with these; more pages and details are available inside the wiki.


## Overview ##

  * [Getting started with your MIST](GettingStarted) (using the ST core)
  * [Frequently asked questions](FaQ)
  * [What is the MIST board?](WhatIsThis)
  * [Overview over the MIST board](TheBoard)
  * [Troubleshooting the board](Troubleshooting)
  * [Visit the MIST section of the Atari Forum](http://www.atari-forum.com/viewforum.php?f=115)

## Available cores ##
[Current Status](CoreStatus)
  * 25+ Computers
  * 12+ Consoles
  * over 450 Arcade games!

[Core changes](https://github.com/mist-devel/mist-binaries/blob/master/cores/Changes.md)

## Hardware ##
  * [MIDI expansion board](MidiAddon)
  * [MIST board V1.3 schematic and pcb layout](Board13)



## Development ##

  * [Mailing list](https://groups.google.com/forum/#!forum/mist-board-devel)
  * [List of various FPGA project that potentially run on the MIST](FPGA%20Projects)
  * [How to develop for the MIST](HowToDevelopForTheMist)
  * [How to compile the cores](HowToCompileTheCore)
  * [How to port other FPGA projects to the MIST](PortingCores)

![](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/mist_board.jpg)
