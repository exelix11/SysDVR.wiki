SysDVR is the sysmodule, aka the homebrew that stays in background on your console and streams gameplay.

Before continuing make sure you're using latest version of atmosphere (other CFWs should work but I won't provide support for them)

## Install SysDVR

Then go to the [Releases tab](https://github.com/exelix11/SysDVR/releases), you'll find the following releases:
- `SysDVR.zip` is the "full" version, can stream using both network and USB modes and comes with an homebrew app to switch between them
- `SysDVR-USB-Only.zip` will only stream via USB but uses less memory and should run alongside multiple sysmodules.

**Unless you have specific memory requirements you should use the full version, regardless of how you want to stream.**

Download one of the builds and extract it in the root of your sd card, if you use FTP make sure to reboot your console.\
Releases are meant to work on atmosphere. If you're using different CFWs you'll have to rename the folders accordingly.

**By default SysDVR will stream with [Simple network mode](https://github.com/exelix11/SysDVR/wiki/Network-RTSP-mode-(default-mode))**, to switch between modes and set the default one you can use the SysDVR Settings homebrew included in the zip.

## (Optional) Install recording patches to support most games
With the default configuration some games are not compatible with SysDVR, you can however download [dvr-patches](https://github.com/exelix11/dvr-patches/) to add support for most games. 

Read the warnings and steps in the [dvr-patches repo](https://github.com/exelix11/dvr-patches/)