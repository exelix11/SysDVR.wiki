SysDVR is the sysmodule, aka the homebrew that stays in background on your console and streams gameplay.

Before continuing make sure you're using latest version of atmosphere (other CFWs should work but I won't provide support for them)

Then go to the [Releases tab](https://github.com/exelix11/SysDVR/releases), you'll find the following releases:
- `SysDVR.zip` is the "full" version, can stream using both network and USB modes and comes with an homebrew app to switch between them
- `SysDVR-USB-Only.zip` will only stream via USB but uses less memory and should run alongside multiple sysmodules.

**Unless you have specific memory requirements you should use the full version, regardless of how you want to stream.**

Download one of the builds and extract it in the root of your sd card, the zips already contain the correct file structure for atmosphere. If you're using different CFWs you'll have to rename the folders accordingly.\
If you copied the files with the console on, you will need to **restart your console** for the module to be loaded.

**By default SysDVR will stream with [Simple network mode](https://github.com/exelix11/SysDVR/wiki/Network-RTSP-mode-(default-mode))**, to switch between modes and set the default one you can use the SysDVR Settings homebrew included in the zip.