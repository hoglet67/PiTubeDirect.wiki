## Introduction

The Hognose release of PiTubeDirect allows the Raspberry Pi's HDMI interface to be used to provide a second display for the system. A VDU driver is provided that is broadly equivalent to the VDU driver provided by the Master itself, including most the Acorn Graphics Extension (GXR) features such as circles, elipses, flood filling and sprites.Because this VDU driver is implemented natively on the Pi (in C), very much faster than drawing on the  BBC host display.


## User Guide

### Enabling the framebuffe

PiTubeDirect disables the framebuffer by default.

To enable it, edit cmdline.txt set vdu=1:
```
copro=0 copro1_speed=3 copro3_speed=4 tube_delay=0 elk_mode=0 vdu=1
```

Connect a HDMI cable up to the Pi, and power up the system.

You should see the following screen:

TODO: Add screen shot

### Using the framebuffer from one of the 6502 Co Processors

The framebuffers is available to any of the 6502 Co Processors: (Co Pros 0..3, 15-16, 24)

On the 6502 Co Processor, the only way to access the frame buffer is via a VDU interface (i.e. it's not possible to write directly to the frame buffer memory, as it's too large to fit into the limited 6502 address space).

The VDU interface can be accessed directly through the following registers:
- &FEF8 - send a character to the VDU FIFO (write only)
- &FEF1 - return the X location of the edit cursor in characters (read only)
- &FEF2 - return the Y location of the edit cursor in characters (read only)
- &FEF3 - return the character at the edit cursor (read only)

So, the following BBC Basic command will write a single "A" character to the framebuffer:
- ?&FEF8=65

To make using the framebuffer easier a small 6502 VDU driver is provided. This driver provides:
- a host side OSWRCH redirector (which writes to the VDU FIFO at host address &FEF2/4)
- a parasite side OSWRCH redirector (which writes to the VDI FIFO at parasite address &FEF8)
- a parasite side OSWORD0 implemention that implements cursor editing

To start the 6502 VDU driver:
```
CALL &F700
```
You should now be able to use the Pi framebuffer as if it were the main display on the BBC.

The source for the 6502 VDU driver is here:
https://github.com/hoglet67/PiTubeDirect/blob/hognose-dev/tools/frame_buffer/osword.asm


## Reference Guide

### VDU codes

The VDU interface provides access to all of the framebuffer features.

For a complete list of VDU codes, see:
http://beebwiki.mdfs.net/VDU

The following VDU codes are supported:
* 0 -  Does nothing
* 4 -  Write text at text cursor
* 5 -  Write text at graphics cursor
* 7 -  Make a short beep (do nothing)
* 8 -  Backspace cursor one character
* 9 -  Forward space cursor one character
* 10 - Move cursor down one line
* 11 - Move cursor up one line
* 12 - Clear text area
* 13 - Move cursor to start of current line
* 16 - Clear graphics area
* 17 - Define text colour
* 18 - Define graphics colour
* 19 - Define logical colour
* 20 - Reset logical colours to defaults
* 22 - Select screen mode
* 23,1 - Enable/Disable cursor
* 23,9 - Set flash mark (on) time
* 23,10 - Set flash space (off) time
* 23,17 - Set subsidary colour effects
   * 23,17,0 - sets tint for text foreground colour
   * 23,17,1 - sets tint for text background colour
   * 23,17,2 - sets tint for graphics foreground colour
   * 23,17,3 - sets tint for graphics background colour
* 23,19 - Select font and set font metrics
   * 23,19,0,font_number,0,0,0,0,0,0
   * 23,19,0,font_number,h_scale,v_scale,h_spacing,v_spacing,rounding,0
   * 23,19,1,h_scale,v_scale,0,0,0,0,0
   * 23,19,2,h_spacing,v_spacing,0,0,0,0,0
   * 23,19,3,rounding
   * 23,19,"FONTNAME" (max of 8 characters, with 0 terminator if less than 8)
   * 23,19,128,font_number,0,0,0,0,0,0 (print the name of the font)
* 23,22 - Select user defined screen mode
   * 23,22,xpixels;ypixels;xchars,ychars,colours,flags
* 23,27 - Sprite operations
   * 23,27,0,N,0,0,0,0,0,0 - select sprite to be plotted
   * 23,27,1,N,0,0,0,0,0,0 - define sprite
* 23,32..255 - Define character
* 24 - Define graphics window
* 25 - PLOT mode,x,y (see plot codes below)
* 26 - Restore default windows
* 27 - Treat next character as a normal (non-control) character, execept for:
   * 27,136 - Move edit cursor left
   * 27,137 - Move edit cursor right
   * 27,138 - Move edit cursor down
   * 27,139 - Move edit cursor up
* 28 - Define text window
* 29 - Define graphics origin
* 30 - Home text cursor to top left
* 31 - Move text cursor to x,y
* 32-126 - Plot character at the currently active cursor 
* 127 - Delete character to left of cursor
* 128-255 - Plot character at the currently active cursor 

The following VDU codes are not yet implemented and are ignored:
* 1 -  Send next character to printer only (do nothing)
* 2 -  Enable printer
* 3 -  Disable printer
* 6 -  Enable VDU drivers
* 14 - Page mode on
* 15 - Page mode off
* 21 - Disable VDU drivers or delete current line
* 23 - All other flavours of VDU 23 other than the ones listed above

### Plot codes

The Acorn VDU interface provides access to a wide range of drawing primtives through VDU 25. 

In BBC BASIC:
* MOVE x,y is equivalent to VDU 25,4,x;y;
* DRAW x,y is equivalent to VDU 25,5,x;y;
* PLOT k,x,y is equivalent to VDU 25,k,x;y;
 
For a complete list of the VDU 25 plot codes, see:
http://beebwiki.mdfs.net/VDU_25

The following plot codes are supported by the PiTubeDirect VDU driver:
* 0-7     - Plot solid line (both endpoints included)
* 8-15    - Plot solid line (final endpoint omitted)
* 16-23   - Plot dotted line (both endpoints included)
* 24-31   - Plot dotted line (final endpoint omitted)
* 32-39   - Plot solid line (initial endpoint omitted)
* 40-47   - Plot solid line (final endpoint omitted)
* 48-55   - Plot dotted line (initial endpoint omitted)
* 56-63   - Plot dotted line (final endpoint omitted)
* 64-71   - Plot point
* 72-79   - Horizontal line fill (left and right) to non-background
* 80-87   - Fill a triangle
* 88-95   - Horizontal line fill (right only) to background
* 96-103  - Fill a rectangle
* 104-111 - Horizontal line fill (left and right) to foreground
* 112-119 - Fill a parallelogram
* 120-127 - Horizontal line fill (right only) to non-foreground
* 128-135 - Flood fill to non-background
* 136-143 - Flood fill to foreground
* 144-151 - Draw a circle outline
* 152-159 - Fill a circle
* 160-167 - Plot a circular arc
* 168-175 - Plot a filled chord segment
* 176-183 - Plot a filled sector
* 184-191 - Move/Copy rectangle
* 192-199 - Plot ellipse outline
* 200-207 - Plot solid ellipse
* 232-239 - Draw Sprite

### Screen Modes

The following screen modes are supported:
* Screen modes 0..6 as per the original BBC micro
* Screen mode 7 (teletext) which has been extensively tested using the latest test suites
* Screen modes 8..53 as per RISC OS, see this [list of RISCOS Screen Modes](https://www.riscosopen.org/wiki/documentation/show/Screen%20Modes)
* Screen mode 64: 640x512 @ 8bpp
* Screen mode 65: 1280x1024 @ 8bpp
* Screen mode 66: 640x512 @ 16bpp
* Screen mode 67: 1280x1024 @ 16bpp
* Screen mode 68: 640x512 @ 24bpp
* Screen mode 69: 1280x1024 @ 24bpp
* Further custom screen modes can be defined using VDU 23,22

### Fonts

* Standard MODE 0..6 BBC 8x8 font
* Full set of MODE 7 teletext fonts
   * SAA5050 (UK)
   * SAA5051 (German)
   * SAA5052 (Swedish)
   * SAA5053 (Italian)
   * SAA5054 (Belgian)
   * SAA5055 (US
   * SAA5056 (Hebrew)
   * SAA5057 (Cyrillic)
* Additional 31 fonts:
   * 8X10 (8x10)
   * 8X11SNSF (8x11)
   * 8X14 (8x14)
   * 8X8 (8x10)
   * 8X8ITAL (8x10)
   * 9X16 (8x14)
   * BIGSERIF (8x14)
   * BLCKSNSF (8x10)
   * BLOCK (8x14)
   * BOLD (8x14)
   * BROADWAY (8x14)
   * COMPUTER (8x14)
   * COURIER (8x14)
   * FUTURE (8x14)
   * GREEK (8x14)
   * HOLLOW (8x14)
   * ITALICS (8x14)
   * LCD (8x14)
   * MEDIEVAL (8x14)
   * NORWAY (8x14)
   * SANSERIF (8x14)
   * SCRIPT (8x14)
   * SLANT (8x14)
   * SMALL (6x 8)
   * STANDARD (8x14)
   * STRETCH (8x14)
   * SUB (8x14)
   * SUPER (8x14)
   * THIN (8x14)
   * THIN8X8 (8x 8)
   * THNSERIF (8x14)
* Acorn Atom 6847 font
* Advanced font capabilities:
   * font selection by name or number using VDU 23,19
   * font scaling and spacing useing VDU 23,17
   * font scaling allows a font to be scaled by an integer amount (which can be different in X and Y)
   * font spacing allows additional padding between characters
   * character rounding can be applied to any font
   * multiple fonts can be used on the screen at the same time

## Known issues

* Disabling the VDU drivers is not implemented:
   * VDU 6 - Enable VDU driver
   * VDU 21 - Disable VDU driver

* Page mode is not implemented:
   * VDU 14 - Enable page mode
   * VDU 15 - Disable page mode

* Cursor direction control is not implemented:
   * VDU 23,16

* Chararacter size and spacing is implemented in a non-standard way:
   * it uses VDU 23,19 rather than VDU 23,17,7

* Plot codes 208-215 (font plotting) are not implemented

* Plot codes 184-191 (copy/move/swap block) is incomplete, only the block copy (185/189) is implemented and cliping is incomplete

* Dotted line patterns are not implemented:
   * VDU 23,6 (Set dotted line pattern)

* Fill patterns are not implemented:
   * VDU 23,2-5 (Define ECF pattern N)
   * VDU 23,11 (Default ECF patterns)
   * VDU 23,12-15 (Set simple ECF pattern N)
   * VDU 23,17,4 (Select colour patterns) is not implemented
   * VDU 23,17,5 (Set ECF origin) is not implemented

* Draw arc is buggy:
   * it doesn't currently handle screen modes with non-square pixels
   * it sometimes omits the final points

* Fill arc/segment is buggy:
   * it sometimes misses bits of a very thin shapes
