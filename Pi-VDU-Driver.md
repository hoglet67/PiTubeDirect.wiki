## Introduction

The Hognose release of PiTubeDirect allows the Raspberry Pi's HDMI interface to be used to provide a second display for the system. A VDU driver is provided that is broadly equivalent to the VDU driver provided by the Master itself, including most the Acorn Graphics Extension (GXR) features such as circles, elipses, flood filling and sprites.Because this VDU driver is implemented natively on the Pi (in C), very much faster than drawing on the  BBC host display.

## Features

### VDU codes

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
   * 23,17,7,flags,xsize;ysize;0,0 - sets character size and spacing
* 23,19 - Select font and set font metrics
   * 23,19,0,<font number>,0,0,0,0,0,0
   * 23,19,0,<font number>,<h scale>,<v_scale>,<h_spacing>,<v_spacing>,<rounding>,0
   * 23,19,1,<h scale>,<v scale>,0,0,0,0,0
   * 23,19,2,<h spacing>,<v spacing>,0,0,0,0,0
   * 23,19,3,<rounding>
   * 23,19,"FONTNAME" (max of 8 characters, with 0 terminator if less than 8)
   * 23,19,128,<num>,0,0,0,0,0,0 (print the name of the font with number n)
* 23,22 - Select user defined screen mode
   * 23,22,xpixels;ypixels;xchars,ychars,colours,flags
* 23,27 - Sprite operations
   * 23,27,0,N,0,0,0,0,0,0 - select sprite to be plotted
   * 23,27,1,N,0,0,0,0,0,0 - define sprite
* 23,32..255 - Define character
* 24 - Define graphics window
* 25 - PLOT mode,x,y   
* 26 - Restore default windows
* 27 - Escape next character
* 28 - Define text window
* 29 - Define graphics origin
* 30 - Home text cursor to top left
* 31 - Move text cursor to x,y
* 127 - Delete character to left of cursor

The following VDU codes are ignored:
* 1 -  Send next character to printer only (do nothing)
* 2 -  Enable printer
* 3 -  Disable printer
* 6 -  Enable VDU drivers
* 14 - Page mode on
* 15 - Page mode off
* 21 - Disable VDU drivers or delete current line
* 23 - All other flavours of 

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
   * font scaling supported, so an font can be scaled by an integer amount (which can be different in X and Y)
   * font spacing supported, so additional spacing can be added
   * character rounding can be applied to any font
   * multiple fonts can be used on the screen at the same time

### VDU Commands



 Multiple screen modes are supported, including MODE 0..7, and the majority of RISC


it is much faster that drawing to the 



implements the majority of the Acorn VDU interface, 




The firmware provices
. The 


## Enabli