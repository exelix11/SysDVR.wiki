# USB Driver setup
To [stream via USB](https://github.com/exelix11/SysDVR/wiki/USB-streaming) you must install the custom SysDVR driver.\
**This step is only needed if you want to stream via USB, you can skip it if you're only using network modes.**

The driver won't interfere with other USB homebrews as it uses a custom device ID. 

If you did this before version 4.0 you must do it again as the USB implementation changed to improve performances.

If you have the full version of SysDVR **before continuing launch the SysDVR Settings homebrew on your switch and switch to `USB` streaming mode**.
## Driver setup on windows
Plug your switch in the computer and launch `SysDVR-ClientGUI.exe`.

Select `USB (requires setting up USB drivers)` and click launch.

If this is the first time you are using SysDVR you will be prompted to install the driver, click yes and follow through the steps. It may take a few minutes just be patient.

**If you don't see the driver install prompt and USB straming doesn't work you probably have an old version of SysDVR-Client**

If everything went correctly **unplug the console for a few seconds**, the driver is now installed and you can stream via USB.

## Driver setup on linux and mac
Installing the libusb library should be enough, it is most likely already installed on your pc. 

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

### Creating Udev rules
On some linux distros you will have to create Udev rules to allow SysDVR-client to connect to SysDVR without root, you will have to google how to do that on your distro, you will need the following information:

SysDVR Usb device vid is `0x057e` and pid is `0x3006`