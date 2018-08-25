# Introduction #

Get the [Core binaries here](https://github.com/mist-devel/mist-binaries/tree/master/cores/spectrum)

This page has operating instructions for the ZX Spectrum core.

The core supports the Sinclair Interface 2 Joystick interface only.

This core is cycle exact so it even displays the colour bars from the [Shock Megademo](http://www.worldofspectrum.org/infoseekid.cgi?id=0007726) and similar demos correctly.

# Links #
  * [Sorgelig's source github repository](https://github.com/sorgelig/ZX_Spectrum-128K_MIST/tree/master)
  * [T80 core by Daniel Wallner and MikeJ](http://opencores.org/project,t80)
  * [Mike Stirlings ZX Spectrum on FPGA homepage](http://www.mike-stirling.com/retro-fpga/zx-spectrum-on-an-fpga/)
  * [Info on the CSW1 file format](http://ramsoft.bbk.org.omegahg.com/csw.html#CSW1FORMAT)
  * [ESXDOS Homepage](http://www.esxdos.org/)

# Installation #

Copy the `*`.rbf file at the root of the SD card, as well as a specially patched spectrum.rom file from 
[this page](https://github.com/mist-devel/mist-binaries/tree/master/cores/spectrum) or from [Sorgelig's page](https://github.com/sorgelig/ZX_Spectrum-128K_MIST/tree/master/releases)

You can rename the file to core.rbf if you want the MiST to load it automatically at startup.


## Using DIVMMC/ESXDOS ##

_DivMMC supports loading .TAP, .Z80, and .SNA files_

The DIVMMC/[ESXDOS](http://www.esxdos.org/) combo provides easy and fast access to spectrum games stored on SD card. From release [r877](https://github.com/mist-devel/mist-binaries/tree/master/cores/spectrum) the zxmmc has been replaced by a DIVMMC implementation in the spectrum core.

The latest core already includes the necessary `ESXMMC.BIN` from the [`esxdos085.zip`](http://www.esxdos.org/files/esxdos085.zip). Follow the instructions in the ESXDOS archive and copy the entire `BIN` and `SYS` directories onto your SD card and boot your MIST with that.

Power on your MIST and boot into the well-known ZX Spectrum menu. Then press either `F11` or select `ESXDOS Menu (F11)` from the OSD or by press the fourth button on your USB gamepad (of course only if the gamepad has at least four buttons). This will enable and boot ESXDOS and the SD card should immediately be detected.

Press `F11` again or select the menu entry in the OSD again or press the fourth gamepad button again to open the ESXDOS menu at any time. You can now select various files (e.g. ZX spectrum tap files) directly from the SD card.

With ESXDOS in place CSW uploads doesn't work anymore. Reboot the core with ESXDOS autoload not enabled if you need CSW upload.

## Converting CSW1 files ##

_Note: CSW loading is only supported via the OSD menu, and not the DivMMC interface_

  * The [TZX2WAV utility](https://github.com/mist-devel/mist-board/tree/master/tools/tzx2wav) can convert TZX files into CSW.
  * To convert TAP files into TZW you might need to use older utilities.

Some older utilities no longer work in the latest version of Windows, but you can use Dosbox to run them.

---

# OSD Menu #

The following descriptions are a little outdated ...

The core will start with a blank screen. Press F12 to enter the OSD menu:

<img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/zx_speccy_osd1.jpg' title='OSD Menu - Page 1' width='320px' />

  * **Load `*`.TRD**: load a TRD tape file from the SD card
  * **Load `*`.TAP**: load a TAP tape file from the SD card
  * **Load `*`.CSW**: load a CSW tape image from the SD card
  * **Fast Tape Load**: (on/off) 
  * **Video Type**: (ZX/Pent) 
  * **Video version**: (48k/128k) timings to use (will match original hardware)
  * **ULA+ & Timex**: (Enable/Disable) Turns on ULA+ extended mode (better graphics)

<img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/zx_speccy_osd2.jpg' title='OSD Menu - Page 1' width='320px' />

The second page contains some general options:
  * **Firmware & core**: allows to switch to another core or upgrade the MiST firmware
  * **Save settings**: save the current settings to the SD card for next startup

In the rom selection screen, you can select a CSW with Enter.

## Notes ##

  * Video mode is 720x572p at 50hz.


---


# Gameplay videos #

<a href='https://www.youtube.com/watch?v=Ho0aiM0PPF8' target='_blank'><img src='http://img.youtube.com/vi/Ho0aiM0PPF8/0.jpg' width='425' height=344 /></a>


<a href='https://www.youtube.com/embed/nSrlLkBdbPo' target='_blank'><img src='http://img.youtube.com/vi/nSrlLkBdbPo/0.jpg' width='425' height=344 /></a>

<a href='http://www.youtube.com/watch?feature=player_embedded&v=1NdAtpZnerE' target='_blank'><img src='http://img.youtube.com/vi/1NdAtpZnerE/0.jpg' width='425' height=344 /></a>

<a href='http://www.youtube.com/watch?feature=player_embedded&v=-noxm7VzhfM' target='_blank'><img src='http://img.youtube.com/vi/-noxm7VzhfM/0.jpg' width='425' height=344 /></a>


---


# Demos #

<a href='http://www.youtube.com/watch?feature=player_embedded&v=WV0I8n1uMTo' target='_blank'><img src='http://img.youtube.com/vi/WV0I8n1uMTo/0.jpg' width='425' height=344 /></a>