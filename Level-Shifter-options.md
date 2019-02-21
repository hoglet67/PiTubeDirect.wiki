The Acorn Tube interface uses 5V levels, where as the Raspberry Pi's GPIO header uses 3.3V levels, therefore some kind of a level shifter is required, or else damage will result.

There are several options:

### Buy one on eBay UK

Steve Picton (ctorwy31)
* https://www.ebay.co.uk/sch/ctorwy31/m.html?_nkw=&_armrs=1&_ipg=&_from=

Mark Haysman (retroclinic)
* https://www.ebay.co.uk/str/retroclinic/RetroClinic-Upgrades/_i.html?_storecat=19992182017

### Kjell's Level Shifter board (or kit)

Kjell Sundby has published a design of an interface board [here](https://easyeda.com/sundbyk/PiTubeDirect-ske82kCTf) and is also selling this board and another board at a reasonable price - see [here](http://www.stardot.org.uk/forums/viewtopic.php?f=8&t=11761). This design is popular and has been successfully used by many people. You will need to decide whether you want a cable-connected universal version, a compact under-Beeb version, or an in-Master version.

![Kjell board under BBC Micro](http://www.sundby.com/wp-content/uploads/2017/01/20170120_184309.jpg)

### Purchase a Tube Silencer and some Jumper Cables

[[images/Tube-Silencer-with-Pi-Zero.jpg]]

The Tube Silencer is made by John Kortink, and can be purchased [here](http://www.zeridajh.org/hardware/tubesilencer/index.htm). (Also shown is a serial connection, needed only for debugging during development.)

### Breadboard a Level Shifter

[[images/Breadboard-Level-Shifter-V1.jpg]]

This uses two 74LVC245A chips, which cost very little from Farnell.

### Wait for our Level Shifter Pi Hat PCB

This is currently being designed on KiCAD v4. The design files are in Github:
https://github.com/hoglet67/PiTubeDirect/tree/master/kicad

It is essentially the same as the breadboard design, with some optional components for signal conditioning, that hopefully will not need to be fitted.

[[images/PiHat-Level-Shifter-V1a.jpg]]
[[images/PiHat-Level-Shifter-V1b.jpg]]

## Other options

Simon Inns has also designed a board and shared his design files here:
http://www.stardot.org.uk/forums/viewtopic.php?p=143605#p143605
