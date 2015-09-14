# Scart Cable #

The MIST can be connected to a SCART TV via a VGA to SCART cable. This must
be supported by the running core and the core must generate a TV compliant 
RGB signal with the appropriate composite sync signal in order to enable
the TV to correctly pick up the signal. The video signal must be a 
15kHz/50Hz PAL signal.

## Core support ##

SVART TV (15khz) is typically enabled by the following line in the MIST.INI (see the [INI file documentation](DocIni)):

```
scandoubler_disable=1
```

The scandoubler is the component inside the Core that converts the standard TV signal the original machines generated into a VGA compliant signal. Disabling this component makes cores supporting this to output a signal similar to the one delivered by the original machine.

## Supported cores ##

Cores know to support this option are:

  - Atari ST
  - Amiga AGA
  - C64
  - ZX Spectrum 
  - VIC-20 
  - ... and others ...

Some cores come with their own method of enabling 15khz/TV support. This is
e.g. true for the PC-Engine and MSX cores which allow to enable TV mode via
an OSD option (so you need to connect a VGA screen first to be able to use
the OSD and change mode). Or simply by using a certain core version as the
Atari XL and Atari 5200 cores do.

Please refer to the core documentation fo details.

## The cable ##

SCART TVs expect at least five signals: The three analog color
signals, a composite sync signal and a signal telling the TV to switch
into RGB mode. The color signals are directly taken from the VGA
connector and have a similar function as in VGA mode. The composite
sync signal (a combination of the H- and VSYNC signals) required by
SCART TVs has to be delivered via the VGA connectors HSYNC pin and the
RGB switch signal (permanent high) is being taken from the VGA
connectors VSYNC signal.

### Audio ###

The MIST provides analog audio signals on the 3.5mm audio plug. These signals
can optionally also be connected to the SCART connector on a TV.

### Ground connections ###

There are various ground connections on the VGA as well as the SCART
connector. Some of them are usually being used to shield the color
signals as well as he audio signals. At least the connection between
VGA pin 10 and SCART pin 18 is required. But it is recommended to
connect the shield connections as well to protect the analog signals
from noise.

### Diagram ###

<img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/scart.png' title='mapper supprot' width='640px' />

[PDF](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/scart.pdf)

