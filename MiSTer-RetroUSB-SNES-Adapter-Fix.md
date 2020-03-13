### MiSTer RetroUSB SNES Adapter Fix

As of 2020-03-13, the [retrousb snes adapter](https://www.retrousb.com/product_info.php?cPath=21&products_id=29&osCsid=f61ba00a4ca3529a722b8dcaf6abdf7b) does not work properly without a fix.

To fix: modify the `/media/fat/linux/u-boot.txt` file and add to the line: 

`usbhid.quirks=0xf000:0x00f1:0x100000`

