# Scart Cable #

The MIST can be connected to a SCART TV via a VGA to SCART cable. This must
be supported by the running core and the core must generate a TV compliant 
RGB signal with the appropriate composite sync signal in order to allow
the TV to correctly pick up the signal. The video signal must be 
15kHz and can be 50hz or 60hz.

## Core support ##

The generation of a SCART TV (15khz) compliant signal is typically enabled by the following line in the MIST.INI (see the [INI file documentation](DocIni)):

```
scandoubler_disable=1
```

The scandoubler is the component inside the Core that converts the standard TV signal the original machines generated into a VGA compliant signal. Disabling this component makes cores supporting this to output a signal similar to the one delivered by the original machine.

You can also switch between 15khz and VGA output by holding down the middle button on the MiST.

Most cores support this configuration. Some cores such as Plus Too (Mac) don't support 15khz as their output is too high resolution for 15khz. Atari 800 is a special case that requires a certain core version for the output you want.

## The cable ##

Matching cables can be bought e.g. from - [WOLFSOFT/Germany](https://www.wolfsoft.de/shop/product_info.php/products_id/15401//mister-premium-rgb-kabel-2m.html) or from [Lotharek](https://lotharek.pl/productdetail.php?id=171) or from
[AMedia Computer](https://www.amedia-computer.com/en/accessories/2-vga-to-scart-cable-for-minimig.html).

SCART TVs expect at least five signals: The three analogue colour
signals, a composite sync signal and a signal telling the TV to switch
into RGB mode. The colour signals are directly taken from the VGA
connector and have a similar function as in VGA mode. The composite
sync signal (a combination of the H- and VSYNC signals) required by
SCART TVs has to be delivered via the VGA connectors HSYNC pin and the
RGB switch signal (permanent high) is being taken from the VGA
connectors VSYNC signal.

The cable being used for this on the MIST is the same one that was
used on the original Minimig. Any "Minimig SCART" cable will thus work.

### Audio ###

The MIST provides analogue audio signals on the 3.5mm audio plug. These signals
can optionally also be connected to the SCART connector on a TV.

### Ground connections ###

There are various ground connections on the VGA as well as the SCART
connector. Some of them are usually being used to shield the colour
signals as well as he audio signals. At least the connection between
VGA pin 10 and SCART pin 18 is required. But it is recommended to
connect the shield connections as well to protect the analogue signals
from noise.

### Diagram ###

**Beware that this diagram is for building a male SCART cable.**  
If you want to make a VGA to **female** SCART connector adapter, you have to solder SCART audio pins to 1 and 3 instead of 2 and 6 respectively, and SCART sync signal to 19 instead of 20. This is because **SCART cables are crossed**.

<img src='https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/scart.png' title='mapper support' width='640px' />

[PDF](https://raw.githubusercontent.com/wiki/mist-devel/mist-board/img_docs/scart.pdf)

## Converting similar cables ##

Various similar SCART-to-VGA cables can be found on auction and shopping sites using the "SCART VGA cable" search phrase. Most of these cables are configured to allow to connect equipment like DVD players with SCART output to devices with VGA input (e.g. projectors). These cables are **not compatible** with the MIST SCART use case since SCART uses separate pins for input and output and a SCART-to-VGA cable differs in direction from a VGA-to-SCART cable. Also the usage of the composite sync and RGB detect signals differ.

Fortunately these cables **can be fixed**. SCART connectors can usually easily be opened. The pins inside the SCART connector can then carefully be extracted using a pair of telephone pliers and then be reinserted to form the required cable. Unfortunately there are usually no audio connections prepared in these cables.

# Links #

- [Compatible cables from WOLFSOFT/Germany](https://www.wolfsoft.de/shop/product_info.php/products_id/15401//mister-premium-rgb-kabel-2m.html)
- [Compatible cables from Amigastore/Spain](https://amigastore.eu/en/512-mist-scart-cable-mist-db15-f-to-scart-tv.html)
- [Compatible cables from AMedia/France](https://www.amedia-computer.com/en/accessories/2-vga-to-scart-cable-for-minimig.html)
- [Compatible cables from Dragonbox/Germany](https://www.dragonbox.de/de/zubehoer/kabel/mist-scart-kabel-2m-kabel)
- [Compatible cables from Lotharek/Poland](https://lotharek.pl/productdetail.php?id=171)

- [DIY instructions for the original Minimig SCART cable](https://web.archive.org/web/20180916151157/http://home.kpn.nl/bderogee1980/projects/minimig_scart_cable/minimig_scart_cable.html)
- [Wikipedia: SCART](https://en.wikipedia.org/wiki/SCART)
- [Wikipedia: VGA Connector](https://en.wikipedia.org/wiki/VGA_connector)
