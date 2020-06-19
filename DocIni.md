# Using mist.ini #

The MiST firmware has a few configuration options available, which can be set by adding a ```mist.ini``` file to the root of the SD card.

Overall the file should contain a ```[mist]``` tag at the top:

```
[mist]
keyrah_mode=0
scandoubler_disable=0
mouse_boot_mode=0
joystick_ignore_hat=0
joystick_ignore_osd=0
joystick_disable_shortcuts=0
joystick0_prefer_db9=0
key_menu_as_rgui=0
reset_combo=0
ypbpr=0
keep_video_mode=0
led_animation=0
key_remap=04,05
key_remap=05,04
hid_button_remap=
joystick_remap=
joy_key_map=
[c16]
rom=1541KRNL
rom=KERNAL

```

Comments can be added after each setting by using ; e.g.:

```
[mist]
scandoubler_disable=0 ; leave at 0 if not sure
...
```
# Description #

## scandoubler\_disable ##

If set to 1, some cores will disable their scandoubler to produce a 15khz video signal. This works better for upscalers and arcade displays. Also if you want to use a VGA-to-SCART cable with MiST, you need to set this option to 1.

Support is core specific; currently it is used by the ST, Amiga, Colecovision, Vic20 and Astrocade and several other cores. Cores not supporting this will ignore the setting.

Holding the middle (OSD) button for some seconds toggle this setting, too. This can be used to temporary switch displays without the need to edit ```mist.ini```.

For more details see [Scart cable](ScartCable).

## csync\_disable ##

In 15 kHz mode, cores are producing composite sync signal on Pin 13 (Hsync), and constant high level on Pin 14. Some older, non-VGA monitor, which accepts a 15 kHz video signal doesn't work with that properly, they need separate HSync and VSync. Set this to 1 to enable these monitors to work. Core support for this setting is only at the beginning (as of Feb 2020).

## joystick0_prefer_db9 ##

If set to 1, it disables joystick0 reordering. Default value is 0.
Joystick reordering is used when one or more USB joystick devices are detected, and it moves any DB9 - connected devices to joystick numbers 3, 4, etc. When this setting is enabled, it allows use of a real Amiga DB9 mouse even if USB devices are present.

## joystick_remap ##

Joystick remapping allows to rearrange the joystick/gamepad buttons. More information can be found [here](USBJoystickMapping).

## joy_key_map ##

This allows you to [USB HID keycodes](http://www.freebsddiary.org/APC/usb_hid_usages.php) (keyboard keys) to a joystick button. For example to map F1 key to Joystick L2 (1000) use:
```
[mist]
joy_key_map=1000,3A
```
You can then use joystick_remap to remap that L2 button to any button on your joystick/gamepad.

## joystick_emu_fixed_index ##

Setting this to 1 will always emulate joystick 0 and 1 if controller emulation turned on (via Num Lock). Default is to follow the reordering of the DB9 ports.

## joystick_db9_fixed_index ##

Setting this to 1 will prefer DB9 joysticks over USB joysticks (since firmware 200614).

## led_animation ##

If set to 1, the four LEDs on the bottom side of the MiST V1.3+ boards (some sold in clear cases) show some knight rider like animation.

## ypbpr ##

If set to 1, some cores will enable component (YPbPr) video output. For more details see [YPbPr/RGsB cable](YPbPr_Cable).

## keep_video_mode ##

If set to 1, YPbPr and/or Scandoubler modes will be preserved between cores till reset button is pressed (either on MiST board, or hard reset key combination).

## reset_combo ##

Choose key combination for reset:
```
0 - LCtrl-LAlt-RAlt
1 - LCtrl-LGui-RGui (Ctrl-LAmiga-RAmiga)
2 - LCtrl-LAlt-Delete
```

## keyrah_mode ##

If set to 0 then keyrah v2 converter will have special tweaks for convenient usage in Minimig and other cores. Please note it requires ISO US/UK type of keyboard (with two blank keys). For ANSI and localized keyboards set this option to 1 to disable all keyrah tweaks.

## mouse\_boot\_mode ##

Set to 1 to revert back to an old mouse handler which may solve compatibility issues with some mice (the default handler is much more compatible with keyboard/mouse wireless devices, though).

## joystick\_ignore\_hat ##

If set to 1, the firmware will revert to old behavior of using analog axes instead of the digital direction pad, which is the default behaviour for newer firmwares (since firmware 150524).

## key\_remap ##

This allows you to remap USB HID keycodes reported to the cores. For example, if you want to exchange the keys 'a' and 'b' on your keyboard you'd want to have the USB HID keycodes 04 (the USB Usage ID of the key labeled 'a') and 05
to be exchanged the ```mist.ini``` would look like:

```
[mist]
key_remap=04,05
key_remap=05,04
```

This makes key 04 to be reported as key 05 and vice versa.

## rom ##

Most cores allow to upload a default ROM named `<corename>.rom`. For some cores like the c16 core this file
includes several ROM files. In case of the c16 this file e.g. includes the 16 kBytes floppy ROM, the 16 kBytes
kernal ROM and the 16 kBytes basic ROM. These are usually only available as seperate files and the user
would have to combine them into one file for MiST upload.

The rom option allows to specify several file names for upload like so:

```
[c16]
rom=1541KRNL
rom=KERNAL
```

In this case a file named 1541KRNL.ROM and a file named KERNAL.ROM are uploaded. The files names must be
short (max 8 characters) and they must only consist of uppercase letters and numbers. Also the .ROM extension
is not explicitely specified in the ini file but appended automaticallc. The example above would load the
16 kBtyes 1541KRNL.ROM file and the 16 kBytes KERNAL.ROM file whenever the c16 core is being loaded.

ROMs are uploaded in the order they appear in the ini file. The ROM option should always be used in the "per core settings" as described below since the ROMs are highly core specific.

# Per core settings override #
Each core may need some different settings like key remap or scandoubler enable/disable. Any option from "mist" section can be overridden for specific core. Just add another section with core name (case-insensitive) and new value for desired setting.
Hardcoded names for specific cores: MINIMIG, ST, PACE, ARCHIE. For 8bit cores use names you see on main page of OSD on the left vertical stripe.

Example:
```
[minimig]
scandoubler_disable=1
```

```[mist]``` section should be the first section in ```mist.ini```!

# Special sections for Minimig and Atari ST #

```
[minimig_config]
kick1x_memory_detection_patch=1
conf_default="68020 AGA"
;conf_1="68000 ECS"
;conf_2="68000 OCS"
;conf_3=
;conf_4=

[atarist_config]
conf_default="STe 2.06"
;conf_1="STf 1.04"
;conf_2="MSTe"
;conf_3="STeroids"
;conf_4=
```
## kick1x_memory_detection_patch ##

Patches Kickstart 1.x to detect the memory size in every boot.

## conf_XXX ##

Displays a friendly name for profiles on the save/load profile OSD page.
