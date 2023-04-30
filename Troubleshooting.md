# Version issues
Make sure SysDVR on your console and SysDVR-Client on your pc are the same version. Eg if you use SysDVR 5.0 and SysDVR-Client 4.0 **it won't work**. \
When updating update both the sysmoudle on your console sd and the client on your pc, **don't forget to reboot your console**.

# Streaming doesn't work, where is the problem ?
Try the following: attempt to stream but enable `Show advanced options` and then `Log transfer info` in the GUI (add `--debug stats` if you're launching from the command line) to the command line, what do you see ?
- If you see a connection error like `device refused the connection` or `device not found` or similar
   - First of all Reboot your console to be safe, then launch a compatible game (or use [dvr-patches](https://github.com/exelix11/dvr-patches))
   - Ensure SysDVR on the console is in the right mode, open the SysDVR Settings homebrew on your console to switch between modes. After switching, launch in a compatible game.
   - For USB streaming: Try to [reinstall the USB driver](https://github.com/exelix11/SysDVR/wiki/USB-Driver), then **unplug the console** and try again. Try a different USB port on your pc and a different cable. Don't use USB C to USB C cables, they are known to cause issues.
   - For network streaming: Your router or firewall may be blocking communication, public hotsposts like school wifi won't work.
- You get errors about missing files such as avcodec, SDL2 or other DLL files
   - On apple silicon macs install native arm .NET and not the intel version
   - On Windows install the [64 bit version of dotnet](https://dotnet.microsoft.com/en-us/download), if you still get the 32 bit warning read [remove it from PATH](#i-installed-the-64-bit-version-of-dotnet-but-sysdvr-warns-about-being-the-32-bit-version)
   - Make sure you correctly extraxted the release archive, on windows all dll files should be included.
   - On windows: See [installing MSVC redistributables](#Install-MSVC-Redistributables)
   - On mac and linxu: try again [installing native dependencies](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup)
- No new text appears or you get `timeout error`: means that SysDVR-client is not receiving any data.
   - This means that the game you're trying to stream is not compatible. You can't stream if the game doesn't support video recording (long press of the capture button). You can't stream while you're in the home menu or any other system application, ony games are supported.
   - To stream incompatible games try installing [dvr-patches](https://github.com/exelix11/dvr-patches)
   - For USB streaming: If you just installed the driver unplug your console and try again, you can also try different USB ports.
   - For network streaming: Your router or firewall may be blocking communication (common in wifi hotspots)
- A lot of scrolling text appears on screen
   - It means that SysDVR is correctly transmitting data.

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
In case you copied SysDVR with the console on you have to reboot for it to launch.

### The SysDVR-settings app says that SysDVR is outdated
If you just updated SysDVR reboot your console, sysmodules are reloaded only on reboot.

### Homebrew using USB like GoldLeaf or Twilli or nxmtp won't launch anymore
This is because the USB interface is being used by SysDVR, if you're using the full version you can swith streaming modes using the SysDVR Settings homebrew included in the zip.

# Streaming Issues
### The installed .NET version is 32 bit
This usually means you installed both versions and the 32 bit one is taking priority, do the following:
1) Open the PATH environment variable editor [random tutorial from google](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)
2) You should see two entries like `C:\program files (x86)\dotnet\` and `C:\program files\dotnet\`, delete (or move at the end of the list) **only** the x86 one
   - If you only see `C:\program files (x86)\dotnet\` and not the other one it means you did not install 64-bit .NET, [install it first](https://aka.ms/dotnet/6.0/windowsdesktop-runtime-win-x64.exe) then close the environment editor and open it again so it updates.
3) Click OK to save, now everything should work.

### Install MSVC Redistributables
Some of the included components require installing [Microsoft VC++ libs](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads), depending on your Windows version you may need the x86 or x64 version (or both)

### Everything is setup correctly but no video is showing
Before starting to show anything the video player needs to aqcuire a keyframe, this usually happens automatically every ~2 seconds but for games where the screen is mostly static like 2D platformers this may take some time. A simple fix is to move the game camera around so the console emits a keyframe.

### The video is laggy or there are a lot of glitches
Try enabling advanced options in the GUI and enabling `Ignore Audio/Video sync`, from the command line use `--debug nosync`
Make sure the connection between the console and your pc is good enough, if streaming via network move both closer to the router or switch to LAN, for USB try using an higher quality wire.

### When using `Simple network mode` there's a lot of delay or it increses over time
Mpv will use a cache buffer to avoid lag when the connection drops some packets but this increases delay, you can disable it by using `--cache=no --cache-secs=0`, if this doesn't solve the issue likely your connection is not good enough for streaming.

### Manual driver installation on Windows
1) Download [Android's ADB USB Driver from Google](https://developer.android.com/studio/run/win-usb) or [direct link](https://dl.google.com/android/repository/usb_driver_r13-windows.zip) and extract all files to a folder.
2) The extracted folder should contain a folder called `usb_driver`, inside of it there is a file named `android_winusb.inf`.
3) Right click on `android_winusb.inf` and select `Install`.

# Asking for help
If nothing in this page helped you can ask for help on [discord](https://discord.gg/rqU5Tf8) or open an issue on github. Be patient as there are not many people active for support so replies may take up to a few days.