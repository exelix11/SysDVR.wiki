**After copying the sysmodule to the sd atmosphere won't boot anymore** \
This happens if you have too many sysmodules or ones particulary heavy like sysftpd, remove them to launch SysDVR.\
If you really need other sysmodules at the same time you can try using the USB-Only version as it uses less memory (300K vs 1.1MB)\
To remove SysDVR delete the `/atmosphere/contents/00FF0000A53BB665` folder, to remove other sysmodules if you're not sure about the right ID delete the whole `/atmosphere` folder and download a fresh copy of atmosphere.

**The SysDVR-settings app says that SysDVR isn't running but i've set it up correctly**\
If you're using the full version SysDVR launches ~20 seconds after console boot, if you launch the settings up too quickly it won't connect, wait a bit and try again.
SysDVR USB-Only version doesn't support the settings app.

**Streaming via USB doesn't work, I get timeout errors**\
Make sure you installed the `WinUsb` driver, the previous versions of SysDVR required `libusb-win32` but it has been changed to improve performances, you'll have to setup the driver again. If it still doesn't work try using the `Force LibUsb backend` option in the GUI or `--no-winusb` command line argument

**Homebrews using USB like GoldLeaf or nxmtp won't launch anymore**\
This is because the USB interface is being used by SysDVR, if you're using the full version you can swith streaming modes using the SysDVR Settings homebrew included in the zip.

**USB streaming and mpv don't work, they complain about missing DLLs or nothing happens**\
Try installing the [Microsoft VC++ libs](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads), depending on your Windows version you may need the x86 or x64 version (or both)

**Streaming doesn't work, the GUI launches a single black window, if I double click SysDVR-Client.exe nothing happens**\
You didn't install the correct version of .NET core, try installing [this version](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-desktop-3.1.3-windows-x64-installer), if it still doesn't work check out [.NET core requirements](https://docs.microsoft.com/en-us/dotnet/core/install/dependencies?pivots=os-windows&tabs=netcore31) on microsoft's website. You may need to install [VC++ 2015 libs](https://www.microsoft.com/download/details.aspx?id=52685). If that still doesn't solve your issue you can try launching the client manually using `dotnet SysDVR-Client.dll` from the command propmt

**Everything is setup correctly but nothing is being streamed**\
First thing you need to do is to check whether the problem is on the SysDVR side or something on your pc. Try streaming again but enable `Log transfer info` in the GUI or append `--print-stats` to the command line.\
This will print all the data being transferred from the switch. If nothing is being printed your problem is the game or the communication channel (Usb driver, firewall), if logs appears on screen the data is being received correctly and your problem is related to mpv or your video player. 

**Everything is setup correctly but no video is showing**\
Before starting to display the video mpv needs to aqcuire a keyframe, this usually happens automatically every ~2 seconds but for games where the screen is mostly static like 2D platformers this may take some time. A simple fix is to move the game camera around so the console emits a keyframe.

**When using network stream there's a lot of delay or it increses over time**\
Mpv will use a cache buffer to avoid lag when the connection drops some packets but this increases delay, you can disable it by using `--cache=no --cache-secs=0`, if this doesn't solve the issue likely your connection is not good enough for streaming.

**The video is laggy or there are a lot of glitches** \
Make sure the connection between the console and your pc is good enough, if streaming via network move both closer to the router or switch to LAN, for USB try using an higher quality wire.