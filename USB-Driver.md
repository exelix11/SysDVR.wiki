# USB Driver setup
To [stream via USB](https://github.com/exelix11/SysDVR/wiki/USB-streaming) you must install the custom SysDVR driver.\
**This step is only needed if you want to stream via USB, you can skip it if you're only using network modes.**

The driver won't interfere with other USB homebrews as it uses a custom device ID. 

If you did this before version 4.0 you must do it again as the USB implementation changed to improve performances.

If you have the full version of SysDVR **before continuing launch the SysDVR Settings homebrew on your switch and switch to `USB` streaming mode**.
## Driver setup on windows
Plug your switch in the computer and launch [zadig](https://zadig.akeo.ie/).

If you never installed a driver for SysDVR before you should see two devices called `SysDVR - Video (Interface 0)` and `SysDVR - Audio (Interface 1)`, install the `WinUSB` driver for both of them.

If you installed the old LibUsb driver you may see only one `SysDVR (Nintendo Switch)` device, replace its driver by installing `WinUSB`.

**If you see a device called just `Nintendo Switch` SysDVR is not running, double check your setup.** \
If you don't see the SysDVR device in the devices list try selecting `List all devices` in the `Options` menu.

**Before installing make sure the target device USB ID is `057e 3006`**, if it's different the sysmodule may not be running, try waiting a bit (it should start around 20 seconds after the console boot) or check again your setup.

After installing you may need to unplug and plug back in your console for the new driver to start working, in case of issues try rebooting your pc.

## Driver setup on linux and mac
Installing the libusb library should be enough, it is most likely already installed on your pc. 

**M1 macs currently don't seem to support usb streaming, this is being tracked in [#166](https://github.com/exelix11/SysDVR/issues/166)**

In case you get errors try installing it from your package manager: 
- `sudo apt install libusb-1.0-0` for Ubuntu, on other distros it depends on your package manager but you should be able to figure it out on your own ;)
- `brew install libusb` for Mac

On some installations the library file may have a different name than `libusb-1.0`, you can make a symlink to the correct one as described on the [LibUsbDotNet repo](https://github.com/LibUsbDotNet/LibUsbDotNet#linux-users):\
`sudo find / -name "libusb-1.0*.so*"` and then
```
cd /lib/x86_64-linux-gnu
sudo ln -s libusb-1.0.so.0 libusb-1.0.so
```
(Example commands, change the paths with the one you find on your pc)