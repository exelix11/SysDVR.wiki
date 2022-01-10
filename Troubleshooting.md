# Asking for help
Before opening an issue or asking for help on [discord](https://discord.gg/rqU5Tf8) check if yours is one of the following common issues.\
If this doesn't help make sure to provide the **full error message and informations about your setup** (such as windows version, switch firmware, CFW version and everything else that may be useful) when asking for support.\
In particular post the result of [Streaming doesn't work, where is the problem ?](https://github.com/exelix11/SysDVR/wiki/Troubleshooting#streaming-doesnt-work-where-is-the-problem-)

# Version issues
Make sure SysDVR on your console and SysDVR-Client on your pc are the same version. Eg if you use SysDVR 5.0 and SysDVR-Client 4.0 **it won't work**. When updating update both the sysmoudle on your console sd and the client on your pc, don't forget to reboot your console.

# Streaming doesn't work, where is the problem ?
First thing you need to do is to check whether the problem is on the SysDVR side or something on your pc. \
Try streaming either in **USB or TCP Bridge mode** but enable `Show advanced options` and then `Log transfer info` in the GUI (add `--print-stats` if you're launching from the command line) to the command line, what happens ?
- You get a connection error like `device refused the connection`, `device not found` or similar
   - This usually means SysDVR is in the wrong streaming mode or not running, use the SysDVR Settings homebrew on your console to switch between modes. Remember to resume the game and waiting a few seconds after switching.
   - For USB streaming: Is the driver set up correctly ? scroll down to the `Streaming via USB doesn't work` issue, if you're using an USB hub try connecting the console to a main port of your PC.
   - For network streaming: Your router or firewall may be blocking communication (common in wifi hotspots)
- You get errors about missing files such as avcodec, SDL2 or other DLL files
   - Install the 64 bit version of dotnet, if you still get the 32 bit warning read [this](#i-installed-the-64-bit-version-of-dotnet-but-sysdvr-warns-about-being-the-32-bit-version)
   - Your problem is related to your setup, you may need to install msvc libraries on windows or the ffmpeg and sdl packages on linux and mac, scroll down to the various libraries and DLLs issues
- A lot of scrolling text appears on screen
   - It means that SysDVR is correctly transmitting data, your problem is related to your video player, scroll down to the issue about DLLs
- No new text appears or you get `timeout error`: means that SysDVR-client is not receiving any data.
   - This usually means that the game you're trying to stream is not compatible. You can't stream if the game doesn't support video recording (long press of the capture button). You can't stream while you're in the home menu or any other system application. Ony games are supported.
   - For USB streaming: Is the driver set up correctly ? scroll down to the `Streaming via USB doesn't work` issue, if you're using an USB hub try connecting the console to a main port of your PC.
   - For network streaming: Your router or firewall may be blocking communication (common in wifi hotspots)

# Console Issues
### Is my game compatible ?
Long press the capture button: If you can record a video then the game is compatible. \
Some games allow capturing videos only in certain sections then you can stream with SysDVR only during those. You can try downloading [dvr-paches](https://github.com/exelix11/dvr-patches/) to enable streaming for every game.

### After copying the sysmodule to the sd atmosphere won't boot anymore
This happens if you have too many sysmodules or ones particulary heavy like sysftpd, remove them to launch SysDVR.\
If you really need other sysmodules at the same time you can try using the USB-Only version as it uses less memory (300K vs 1.1MB)\
To remove SysDVR delete the `/atmosphere/contents/00FF0000A53BB665` folder, to remove other sysmodules if you're not sure about the right ID delete the whole `/atmosphere` folder and download a fresh copy of atmosphere.

### The SysDVR-settings app says that SysDVR isn't running but i've set it up correctly
If you're using the full version SysDVR launches ~20 seconds after console boot, if you launch the settings up too quickly it won't connect, wait a bit and try again. \
SysDVR USB-Only version doesn't support the settings app. \
In case you copied SysDVR with the console on you have to reboot for it to launch.

### Homebrew using USB like GoldLeaf or Twilli or nxmtp won't launch anymore
This is because the USB interface is being used by SysDVR, if you're using the full version you can swith streaming modes using the SysDVR Settings homebrew included in the zip.

# Streaming Issues
### I installed the 64 bit version of dotnet but sysdvr warns about being the 32 bit version
This usually means you installed both versions and the 32 bit one is taking priority, do the following:
1) Open the PATH environment variable editor [random tutorial from google](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)
2) You should see two entries like `C:\program files x86\dotnet\` and `C:\program files\dotnet\`, delete **only** the x86 one
3) Click OK to save, now everything should work.

### Streaming via USB doesn't work, nothing happens or i get timeout errors
Try again the [USB setup](https://github.com/exelix11/SysDVR/wiki/USB-Driver).\
On Windows make sure you installed the `WinUsb` driver, the previous versions of SysDVR required `libusb-win32` but it has been changed to improve performances, you'll have to setup the driver again.\
If it still doesn't work try using the `Force LibUsb backend` option in the GUI or `--no-winusb` command line argument

### One or more of the following libraries are missing: `avcodec`, `avformat`, `swresample`
These DLLs are related to ffmpeg, on 64-bit windows they are built-in the SysDVR-Client zip make sure you extracted everything from the zip, 32-bit Windows is not supported as ffmpeg official builds are not being made anymore, if you use unofficial builds extract them in the same folder as SysDVR-Client.dll.\
On linux and mac this depends on your package manager, try installing either ffmpeg or `libavcodec-dev`

### SDL libraries are missing
For windows SDL is built-in the client zip, make sure you extracted everything from the zip or try installing latest [Microsoft VC++ libs](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).\
On linux and mac this depends on your package manager, install SDL2, the package is called `libsdl2-dev` on ubuntu.

### SysDVR-Client or mpv don't work. They complain about missing DLLs or nothing happens
Try installing the [Microsoft VC++ libs](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads), depending on your Windows version you may need the x86 or x64 version (or both)

### Everything is setup correctly but no video is showing
Before starting to show anything the video player needs to aqcuire a keyframe, this usually happens automatically every ~2 seconds but for games where the screen is mostly static like 2D platformers this may take some time. A simple fix is to move the game camera around so the console emits a keyframe.

### The video is laggy or there are a lot of glitches
Make sure the connection between the console and your pc is good enough, if streaming via network move both closer to the router or switch to LAN, for USB try using an higher quality wire.

### When using `Simple network mode` there's a lot of delay or it increses over time
Mpv will use a cache buffer to avoid lag when the connection drops some packets but this increases delay, you can disable it by using `--cache=no --cache-secs=0`, if this doesn't solve the issue likely your connection is not good enough for streaming.