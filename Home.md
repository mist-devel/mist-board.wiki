## One Chip to Rule them All ##

For discussion, find us at [Atari-Forum](http://www.atari-forum.com/viewforum.php?f=101).

Get your own MIST board e.g. from [Lotharek in Poland](https://lotharek.pl/productdetail.php?id=45), [Dragonbox shop in Germany](https://www.dragonbox.de/de/364-mist-fpga-v13-plus-midi-konsolen-4260416650978.html), [AMedia in France](https://www.amedia-computer.com/en/accueil/275-mist-midi-13-board-black-metal-case.html), or [Amigastore in Spain](https://amigastore.eu/en/358-mist-midi-fpga-computer-with-midi-add-on.html)!

The MIST board was designed to implement classic 16 bit computers like the Amiga, Atari ST(E) or the Apple Macintosh (and even early 32 bit computers like the Acorn Archimedes) as a System-on-a-Chip using modern hardware. But it equally well supports 8 bit systems like the Atari XL, ZX81, ZX Spectrum, C64, Atari VCS, Atari 5200, Colecovision, Apple II, Sega Master System, Nintendo Gameboy, Nintendo NES, Odyssey2 and many many more ...

The MIST board is not about emulation. It's about the [re-implementation of the original hardware itself in so-called FPGAs](WhatIsThis).


Videos (click to view):

<a href='https://www.youtube.com/watch?v=CVq_jzj_u8U' target='_blank'><img src='https://i.ytimg.com/vi/CVq_jzj_u8U/mqdefault.jpg'/></a><a href='http://www.youtube.com/watch?feature=player_embedded&v=-j5NgsOtkAM' target='_blank'><img src='https://i.ytimg.com/vi/-j5NgsOtkAM/mqdefault.jpg'/></a>



### Latest news ###

| _Date_        |  _News_ |
|:------------|:----------------------------------------------------------------------------------------------------------------------|
|20-Aug-2018 | ZX81 core replaced with new [ZX80/ZX81](https://github.com/mist-devel/mist-binaries/tree/master/cores/zx01) core. Adds instant loading and fixes the skewed top video lines. |
|19-Aug-2018 | Alternative core [ZX Spectrum 48k](http://www.joco.homeserver.hu/fpga/mist_zx48_en.html) that loads SNA files |
|19-Aug-2018 | Many new [Arcade cores](https://github.com/Gehstock/Mist_FPGA/tree/master/Arcade_MiST) have been ported by Gehstock. |
|20-Apr-2018 | Major improvements to the [Sega Genesis/Megadrive](http://www.atari-forum.com/viewtopic.php?f=115&t=31029&start=175#p343793) core. |
|27-Feb-2017 | RGB 15khz support added to [ZX81](https://github.com/mist-devel/mist-binaries/tree/master/cores/zx01) and [Atari 2600](https://github.com/mist-devel/mist-binaries/tree/master/cores/a2600) |
|30-Jan-2017 | New core: [Galaga](http://www.atari-forum.com/viewtopic.php?f=101&t=31112) |
|21-Jan-2017 | New core: [Commodore PET](http://www.atari-forum.com/viewtopic.php?f=101&t=30651) |
|15-Jan-2017 | New core: [Sega Genesis/Megadrive (beta)](http://www.atari-forum.com/viewtopic.php?f=101&t=31029) |
|27-Oct-2016 | New core: [TRS-80 Model I](http://www.atari-forum.com/viewtopic.php?f=101&t=30634) |
|31-Aug-2016 | New core: [Mattel Aquarius](https://github.com/mist-devel/mist-binaries/tree/master/cores/aquarius) |
|29-Jul-2016 | New core: [Commodore C16](https://github.com/mist-devel/mist-binaries/tree/master/cores/c16) |
|23-May-2016 | New core: [SAM Coupe](https://github.com/sorgelig/SAMCoupe_MIST) |
|09-May-2016 | [ZX Spectrum core](https://github.com/mist-devel/mist-board/wiki/CoreDocSpectrum) got ULA+ and Timex support |
|03-May-2016 | Another major update in [ZX Spectrum core](https://github.com/mist-devel/mist-board/wiki/CoreDocSpectrum) |
|30-Apr-2016 | [Apogee/Radio86RK](https://github.com/sorgelig/Apogee_MIST) core - popular USSR i8080-based computers |
|30-Apr-2016 | [Menu core](https://github.com/sorgelig/Menu_MIST) for startup and quick core selection |
|26-Apr-2016 | The [ZX Spectrum core](https://github.com/mist-devel/mist-board/wiki/CoreDocSpectrum) got a major update |
|23-Mar-2016 | Sorgelig did it again: The [Vector06](https://github.com/sorgelig/Vector06_MIST) |
|1-Feb-2016 | And another brand new core: [BK0011M](https://github.com/sorgelig/BK0011M) |

These project pages contain the source code for the firmware of the MIST FPGA board as well as e.g. the Atari ST and Amiga FPGA cores.


# Featured Wiki Pages #

Start with these; more pages and details are available inside the wiki.


## Overview ##

  * [Getting started with your MIST](GettingStarted) (using the ST core)
  * [Frequently asked questions](FaQ)
  * [What is the MIST board?](WhatIsThis)
  * [Overview over the MIST board](TheBoard)
  * [Troubleshooting the board](Troubleshooting)
  * [Visit the MIST section of the Atari Forum](http://www.atari-forum.com/viewforum.php?f=101)

## Available cores ##
[Current Status](CoreStatus)
  * 25 Computers
  * 11 Consoles
  * 7+ Arcade games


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
