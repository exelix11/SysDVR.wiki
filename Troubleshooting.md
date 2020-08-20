# Asking for help
Before opening an issue or asking for help on [discord](https://discord.gg/rqU5Tf8) check if yours is one of the following common issues.\
If this doesn't help make sure to provide the **full error message and informations about your setup** (such as windows version, switch firmware, CFW version and everything else that may be useful) when asking for support.\
In particular post the result of [Streaming doesn't work, where is the problem ?](https://github.com/exelix11/SysDVR/wiki/Troubleshooting#streaming-doesnt-work-where-is-the-problem-)

# Version issues
Make sure SysDVR on your console and SysDVR-Client on your pc are the same version. Eg if you use SysDVR 2.0 and SysDVR-Client 3.0 **it won't work**. When updating update both the sysmoudle on your console sd and the client on your pc, you may have to reboot your console.

# Console Issues
### Is my game compatible ?
Long press the capture button: If you can record a video then the game is compatible. \
Some games allow capturing videos only in certain sections then you can stream with SysDVR only during those.

### After copying the sysmodule to the sd atmosphere won't boot anymore
This happens if you have too many sysmodules or ones particulary heavy like sysftpd, remove them to launch SysDVR.\
If you really need other sysmodules at the same time you can try using the USB-Only version as it uses less memory (300K vs 1.1MB)\
To remove SysDVR delete the `/atmosphere/contents/00FF0000A53BB665` folder, to remove other sysmodules if you're not sure about the right ID delete the whole `/atmosphere` folder and download a fresh copy of atmosphere.

### The SysDVR-settings app says that SysDVR isn't running but i've set it up correctly
If you're using the full version SysDVR launches ~20 seconds after console boot, if you launch the settings up too quickly it won't connect, wait a bit and try again. \
SysDVR USB-Only version doesn't support the settings app. \
In case you copied SysDVR with the console on you have to reboot for it to launch.

### Homebrews using USB like GoldLeaf or nxmtp won't launch anymore
This is because the USB interface is being used by SysDVR, if you're using the full version you can swith streaming modes using the SysDVR Settings homebrew included in the zip.

# PC Issues
### Streaming doesn't work, where is the problem ?
First thing you need to do is to check whether the problem is on the SysDVR side or something on your pc. \
Try streaming either in **USB or TCP Bridge mode** but enable `Log transfer info` in the GUI or append `--print-stats` to the command line, what happens ?
- A lot of scrolling text appears on screen: means that SysDVR is correctly transmitting data.
   - Your problem is related to mpv or your video player, scroll down to the issue about DLLs
- No new text appears or you get `timeout error`: means that SysDVR-client is not receiving any data.
   - Are you running a compatible game ? You can't stream if the game doesn't support video recording (long press of the capture button). You can't stream while you're in the home menu.
   - For USB streaming: Is the driver set up correctly ? scroll down to the `Streaming via USB doesn't work` issue
   - For network streaming: Your router or firewall may be blocking communication (common in wifi hotspots)

### Streaming via USB doesn't work, nothing happens or i get timeout errors
Try again the [USB setup](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup#usb-driver-setup).\
On Windows make sure you installed the `WinUsb` driver, the previous versions of SysDVR required `libusb-win32` but it has been changed to improve performances, you'll have to setup the driver again.\
If it still doesn't work try using the `Force LibUsb backend` option in the GUI or `--no-winusb` command line argument

### SysDVR-Client or mpv doesn't work. They complain about missing DLLs or nothing happens
Try installing the [Microsoft VC++ libs](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads), depending on your Windows version you may need the x86 or x64 version (or both)

### Streaming doesn't work, the GUI launches a single black window, if I double click SysDVR-Client.exe nothing happens
You didn't install the correct version of .NET core, try installing [this version](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-desktop-3.1.3-windows-x64-installer), if it still doesn't work check out [.NET core requirements](https://docs.microsoft.com/en-us/dotnet/core/install/dependencies?pivots=os-windows&tabs=netcore31) on microsoft's website. You may need to install [VC++ 2015 libs](https://www.microsoft.com/download/details.aspx?id=52685). If that still doesn't solve your issue you can try launching the client manually using `dotnet SysDVR-Client.dll` from the command propmt

### Everything is setup correctly but no video is showing
Before starting to display the video mpv needs to aqcuire a keyframe, this usually happens automatically every ~2 seconds but for games where the screen is mostly static like 2D platformers this may take some time. A simple fix is to move the game camera around so the console emits a keyframe.

### When using network stream there's a lot of delay or it increses over time
Mpv will use a cache buffer to avoid lag when the connection drops some packets but this increases delay, you can disable it by using `--cache=no --cache-secs=0`, if this doesn't solve the issue likely your connection is not good enough for streaming.

### The video is laggy or there are a lot of glitches
Make sure the connection between the console and your pc is good enough, if streaming via network move both closer to the router or switch to LAN, for USB try using an higher quality wire.