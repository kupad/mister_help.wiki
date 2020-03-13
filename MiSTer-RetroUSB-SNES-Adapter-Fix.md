# ## ### MiSTer RetroUSB SNES Adapter Fix

As of 2020-03-13, the [retrousb snes adapter](https://www.retrousb.com/product_info.php?cPath=21&products_id=29&osCsid=f61ba00a4ca3529a722b8dcaf6abdf7b) does not work properly without a fix.

To fix: modify the `/media/fat/linux/u-boot.txt` file and add to the line: 

`usbhid.quirks=0xf000:0x00f1:0x100000`

NOTE: If you use an script from Scripts that modifies the u-boot.txt file, you might lose this change and will need to modify the file again.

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










