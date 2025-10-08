![](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/mist_board.jpg)

# Main Components #

  * Altera Cyclone EP3C25 [FPGA](WhatIsThis#what-is-fpga-and-this-hdl-it-uses) (24,624 Logic Elements. 66 M9K blocks)
  * 32 Megabytes 16 bit wide SDR SDRAM
  * AT91SAM7S56 ARM IO controller
  * MAX3421E USB host controller
  * TUSB2046 USB HUB

# External Connectors, buttons and LEDs #

  * 4 USB host ports
  * Analog VGA output with 3\*6 bits colour depth
  * Stereo analog audio output
  * Micro USB for [Power Supply](Peripherals#power-supply) and [IO Controller flash update](HowToInstallTheFirmware#updating-the-io-controller-via-sam-ba-under-windows)
  * 2 classic DB9 Atari style joystick connectors
  * [SD Card](SDCardSetup) slot
  * 3 LEDs (Power, FPGA and IO Controller)
  * 3 [Pushbuttons](JoystickShortcuts#on-board-buttons) (Board Reset, Menu, Core defined)
  * Power Switch
  * MiST V1.3+: [four LEDs](Configuration-files-(.ini)#led_animation) on the bottom side

# Internal Connectors, switches and jumpers #

  * 1 Flash Jumper for IO Controller [flash update via Micro USB](HowToInstallTheFirmware#updating-the-io-controller-via-sam-ba-under-windows)
  * 2 DIP switches (FPGA bypass, core defined)
  * ARM JTAG connector for ARM IO Controller [development and debugging](HowToDevelopForTheMist#development-hardware)
  * [FPGA JTAG connector](UsingAByteBlaster) for FPGA development and debugging
  * [ARM Debug connector](Usb2Serial) for development
  * FPGA Expansion connector for [MIDI](Midi)/RS232/Debugging/...