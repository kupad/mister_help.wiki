# MiSTer RetroUSB Adapter Fix

As of 2020-04-09 some [retrousb adapters](https://www.retrousb.com/index.php?cPath=21) will not work without a fix.

Specifics below:

## RetroUSB SNES Adapter Fix

To fix: modify the `/media/fat/linux/u-boot.txt` file and add to the line: 

`usbhid.quirks=0xf000:0x00f1:0x100000`

## RetroUSB Genesis Adapter Fix

Contributed by reddit user [mfncl](https://old.reddit.com/user/mfncl):

To fix: modify the `/media/fat/linux/u-boot.txt` file and add to the line: 

`usbhid.quirks=0xf000:0x0008:0x100000`

### Note about u-boot.txt

The fixes all involve adding to the `/media/fat/linux/u-boot.txt` file. Make sure all your changes are on the same line.

So, for example, if you are using 1ms polling, and 2 controller fixes, your file might look like the following, all on one line:

`v=loglevel=4 usbhid.jspoll=1 usbhid.quirks=0xf000:0x0008:0x100000 usbhid.quirks=0xf000:0x00f1:0x100000`

NOTE: If you use a script from Scripts that modifies the u-boot.txt file, like turning on/off 1ms polling you might lose this change and will need to modify the file again.

### Details

An earlier commit to the linux kernel requires a specific quirk to be applied to specific joysticks for them to work

>     commit 190d7f02ce8ef6774a69d3ec18c288c8a9601a4e
>     ...
>
>     HID: input: do not increment usages when a duplicate is found
>     
>     ...
>   
>     For backward compatibility, a quirk HID_QUIRK_INCREMENT_USAGE_ON_DUPLICATE
>     is created and can be applied to any device that needs this behavior.
-- [https://bugzilla.kernel.org/show_bug.cgi?id=202711](https://bugzilla.kernel.org/show_bug.cgi?id=202711)

You can see that in the mainline linux kernel, the quirk is being applied to the retrousb snes hardware:

`{ HID_USB_DEVICE(USB_VENDOR_ID_RETROUSB, USB_DEVICE_ID_RETROUSB_SNES_RETROPAD), HID_QUIRK_INCREMENT_USAGE_ON_DUPLICATE },`
`{ HID_USB_DEVICE(USB_VENDOR_ID_RETROUSB, USB_DEVICE_ID_RETROUSB_SNES_RETROPORT), HID_QUIRK_INCREMENT_USAGE_ON_DUPLICATE },`

[https://github.com/torvalds/linux/blob/master/drivers/hid/hid-quirks.c#L144](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-quirks.c#L144)

But the HID_QUIRK_INCREMENT_USAGE_ON_DUPLICATE is missing from the Mister FPGA fork of the kernel: [https://github.com/MiSTer-devel/Linux-Kernel_MiSTer/blob/socfpga-4.19-MiSTer/drivers/hid/hid-quirks.c](https://github.com/MiSTer-devel/Linux-Kernel_MiSTer/blob/socfpga-4.19-MiSTer/drivers/hid/hid-quirks.c) 

Until fpga linux fork is patched with a fix, the quirk has to be applied via a kernel parameter.
