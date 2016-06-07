First things first, don't use some random Pi distribution you happen to already have on an SD card.

Start afresh with a blank card, and use the RASPBIAN JESSIE LITE distribution:
https://www.raspberrypi.org/downloads/raspbian/

The version I'm using is dated 2016-05-27.

Unzip the downladed image, and write it to the SD Card (using dd on Linux, win32diskimager on windows)

Remove the SD Card, and re-insert, and you should see the "boot" parition being mounted.

Copy the kernel.img onto the SD Card "boot" partition,
- Important Note: For the Pi2/3 this should be renamed to kernel7.img

Next [[Recommended config.txt and cmdline.txt options]]
