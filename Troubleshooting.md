# Version issues
Make sure SysDVR on your console and SysDVR-Client on your pc are the same version. Eg if you use SysDVR 5.0 and SysDVR-Client 4.0 **it won't work**. \
When updating update both the sysmoudle on your console sd and the client on your pc, **don't forget to reboot your console**.

# Console Issues
### Is my game compatible ?
Long press the capture button: If you can record a video then the game is compatible. \
Some games allow capturing videos only in certain sections then you can stream with SysDVR only during those. You can try downloading [dvr-paches](https://github.com/exelix11/dvr-patches/) to enable streaming for every game.

### After copying the sysmodule to the sd atmosphere won't boot anymore
This happens if you have too many sysmodules or ones particulary heavy like sysftpd, remove them to launch SysDVR.\
If you really need other sysmodules at the same time you can try using the USB-Only version as it uses less memory.
To remove SysDVR delete the `/atmosphere/contents/00FF0000A53BB665` folder, to remove other sysmodules if you're not sure about the right ID delete the whole `/atmosphere` folder and download a fresh copy of atmosphere.

### The SysDVR-settings app says that SysDVR isn't running but i've set it up correctly
If you're using the full version SysDVR launches ~20 seconds after console boot, if you launch the settings up too quickly it won't connect, wait a bit and try again. \
SysDVR USB-Only version doesn't support the settings app. \
If none of this works you might have an old version of Atmosphere or some setup issue on your SD card. Try to reinstall atmosphere and then SysDVR.

### The SysDVR-settings app says that SysDVR is outdated
If you just updated SysDVR reboot your console, sysmodules are reloaded only on reboot.

### Homebrew using USB like GoldLeaf or Twilli or nxmtp won't launch anymore
This is because the USB interface is being used by SysDVR, if you're using the full version you can swith streaming modes using the SysDVR Settings homebrew included in the zip. If you are using the USB-Only version you can't use USB homebrews at the same time, and must disable the sysmodule and reboot.

# Streaming Issues
### Network streaming doesn't work
Make sure you're using the right IP address, you can find it in the console settings. \
Some routers, especially public hotspots, may block communication between devices, try using a different network. \
If you're using a firewall make sure it's not blocking SysDVR. \

### Windows can't launch the client 
SysDVR-Client is only available for 64bit Windows, if you're using a 32bit version you can't use it.

### Install MSVC Redistributables
Some of the included components require installing [Microsoft C++ redistribuable libraries](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version), depending on your Windows version you may need the x86 or x64 version (or both)

### Everything is setup correctly but no video is showing
Before starting to show anything the video player needs to aqcuire a keyframe, this usually happens automatically every ~2 seconds but for games where the screen is mostly static like 2D platformers this may take some time. A simple fix is to move the game camera around so the console emits a keyframe.

### The video is laggy or there are a lot of glitches
Try to `Disable Audio/Video sync` in the settings, this will reduce latency but may cause audio to be out of sync.
Make sure the connection between the console and your pc is good enough, if streaming via network move both closer to the router or switch to LAN, for USB try using an higher quality wire.

### When using `Simple network mode` there's a lot of delay or it increses over time
Mpv will use a cache buffer to avoid lag when the connection drops some packets but this increases delay, you can disable it by using `--cache=no --cache-secs=0`, if this doesn't solve the issue likely your connection is not good enough for streaming.

### Manual driver installation on Windows
1) Download [Android's ADB USB Driver from Google](https://developer.android.com/studio/run/win-usb) or [direct link](https://dl.google.com/android/repository/usb_driver_r13-windows.zip) and extract all files to a folder.
2) The extracted folder should contain a folder called `usb_driver`, inside of it there is a file named `android_winusb.inf`.
3) Right click on `android_winusb.inf` and select `Install`.

# Asking for help
If nothing in this page helped you can ask for help on [discord](https://discord.gg/rqU5Tf8) or open an issue on github. Be patient as there are not many people active for support so replies may take up to a few days.