The Acorn Tube interface uses 5V levels, where as the Raspberry Pi's GPIO header uses 3.3V levels, therefore some kind of a level shifter is required, or else damage will result.

There are several options:

### Buy one via Stardot

Ken Lowe sells ready made Tube and 1MHz bus level shifters for PiTubeDirect and Pi1MHz via a for-sale thread on stardot: [FS: Raspberry Pi to 1MHz and Tube bus interfaces](https://stardot.org.uk/forums/viewtopic.php?t=18910)

Schematic and Gerber files for Ken's designs are also available on github:
* https://github.com/kgl2001/TubeLevelShifter
* https://github.com/kgl2001/Pi1MHzLevelShifter

### Buy one on eBay UK

Several vendors sell suitable Tubelevel shifters on ebay, most notably:

Steve Picton (ctorwy31):
* https://www.ebay.co.uk/usr/ctorwy31

Mark Haysman (retroclinic)
* https://www.ebay.co.uk/str/retroclinic

Mark also sells blank PCBs.

### Re-purpose John Kortink's Tube Silencer and some Jumper Cables

Update: I wouldn't recommend this option in 2026, as there are better/cheaper/more robust options covered above.

[[images/Tube-Silencer-with-Pi-Zero.jpg]]

The Tube Silencer is made by John Kortink, and can be purchased [here](http://www.zeridajh.org/hardware/tubesilencer/index.htm). (Also shown is a serial connection, needed only for debugging during development.)

### Breadboard a Level Shifter

Update: I wouldn't recommend this option in 2026, as there are better/cheaper/more robust options covered above.

[[images/Breadboard-Level-Shifter-V1.jpg]]

This uses two 74LVC245A chips, which cost very little from Farnell.
