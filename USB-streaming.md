To use this mode you must [setup SysDVR-Client](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup) and the custom [USB driver](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup#usb-driver-setup).

To stream via USB select `Stream over USB` in SysDVR Config or download the USB-Only version.

### SysDVR-ClientGUI (Windows only)
Select `USB (requires setting up USB drivers)`, select the mpv path and click launch.

### SysDVR-Client
Launch `SysDVR-Client usb` to begin streaming, you can add the `--no-video` or `--no-audio` options to disable one of the streams. 

After that you just need to launch mpv like this: `mpv rtsp://127.0.0.1:6666/`.\
`127.0.0.1` is your computer static IP and you don't need to change it.
