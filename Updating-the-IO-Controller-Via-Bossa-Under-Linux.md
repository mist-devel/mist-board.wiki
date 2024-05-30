Updating the IO controller via Bossa under Linux
===================================================

* Install the **`bossa-cli`** package, available on Debian and derivatives and verify it is working
~~~
$ sudo apt install bossa-cli
$ bossac --info
No device found on /dev/ttyACM0
~~~

* As a verification step, connect the MIST board to your Linux System via USB. In the default configuration, the device should appear as such:
```
lsusb  | grep MIST
Bus 001 Device 023: ID 1c40:0537 EZPrototypes MIST Board
```

* Switch the board off, remove the SD card

* Close the JP1 jumper on the board. This means you need to put a jumper on the two connectors marked as JP1 on the board.
The exact location of the JP1 jumper varies between hardware releases. For a Lotharek 1.5 board, you can have a look at https://lotharek.pl/upimages/MIST%204%20layers%20VCC%20PLANE%20top.png to find the JP1 location in the right side of the board.

* Switch the board on, wait 10 seconds and switch it off again. The I/O controller SAMBA boot loader is now installed.

* Power the board on. The PC should recognize the board with the bootloader
```
$ lsusb | grep Atmel
Bus 001 Device 024: ID 03eb:6124 Atmel Corp. at91sam SAMBA bootloader
```

```
$ bossac --info
Device       : AT91SAM7S256
...
```

* Install the firmware to the board
~~~
$ bossac --write firmware_240405.bin
Write 226024 bytes to flash (883 pages)
[==============================] 100% (883/883 pages)
Done in 11.822 seconds
~~~

* Power the board off, disconnect the USB cable, insert the SD card

* Power the board on. The new firmware should load.
