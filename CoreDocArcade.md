# Overview #

This page documents how to setup the arcade cores.
They are all quite similar, just vary slightly in supported features.

Many new Arcade cores have been ported by Gehstock https://github.com/Gehstock/Mist_FPGA/tree/master/Arcade_MiST. Follow the [Discussions.](http://www.atari-forum.com/viewtopic.php?f=115&t=31112). These support VGA & 15khz modes. 


Also Jotego's Arcade core collection https://github.com/jotego/jtbin


# Installation #

The arcade cores are normally self-contained in their own `*.rbf` file, so it is enough to copy them and a ROM file (if needed) to the root of an SD card.

# MRA and ARC files #

Newer updates contains the so-called MRA files (invented in the MiSTer project), which greatly simplifies the creation of the ROM files. Just get a collection of zipped MAME ROM files (e.g. archive.org) and grab the [MRA tool](https://github.com/sebdel/mra-tools-c/tree/master/release). An example how to use it:

```
mra -A -z /path/to/mame/roms Defender.mra
```

This will create DEFENDER.ROM and "Defender (Red label).arc" files. Copy both of them next to the core's RBF (Defender.rbf in this case). Why do you need an [ARC file](ARC-Files)? Some cores support more than one arcade machine, and the ARC file contains information about the hardware variant, and the ROM file to load. So instead of having 4 RBFs for the Defender-like hardware, there's only one RBF, and 4 ARC files.

In a bash-like shell, you can create ROMs and ARCs from several MRAs easily:
```
for i in *.mra; do mra -A -z /path/to/mame/roms "$i"; done
```
The same in Windows shell:
```
for %f in (*.mra) do (mra -A -z /path/to/mame/roms "%f")
```

If a core supports only one machine variant, you can omit the ARC file creation (-A switch), and create the ROM only. Although some games require DIP switch information present only in the ARC file so in case of malfunction when using the RBF directly, try generating the ARC and running from it.

If you don't want to see the RBF file in the core list, you can set the hidden attribute on it (very handy if you created a separate [Arcade directory](https://github.com/mist-devel/mist-board/wiki/SDCardSetup#sd-card-with-multiple-fpga-cores):

```
fatattr +h Defender.rbf
```
on Linux
```
attrib +h Defender.rbf
```
on Windows.

Or simply hide all RBFs in one directory:
```
fatattr +h *rbf
```
or
```
attrib +h *.RBF
```

