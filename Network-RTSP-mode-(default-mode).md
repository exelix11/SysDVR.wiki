This is the simplest to setup but requires a very strong connection between the PC and your console. For this you need just your console and a video player that supports RTSP, SysDVR-Client is not needed. For better quality you should try [TCP Bridge](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode).

1) Launch the SysDVR Settings homebrew on your console and select `Simple network mode`.
2) Launch a **compatible game**.
3) Open your video player and connect to `rtsp://<SwitchIpAddress>:6666/`, replace `<SwitchIpAddress>` with the IP address of your console, you can find it in the settings.

### Recommended player on windows
On windows i use [mpv](https://mpv.io/). After downloading it open a cmd in its folder and run `mpv rtsp://<SwitchIpAddress>:6666/`.

**How do i open a command prompt in the mpv directory on windows ?**
![](https://media.discordapp.net/attachments/643455945854156831/705706723771678761/s2.gif) \
(this gif shows the SysDVR-client folder, you need to do it in the folder that contains mpv)

*Note for windows 10 users:* In the past i recommended to use windows 10 hotspot mode in case you don't have a LAN adapter, turns out that windows firewall may block the data from the switch when using certain players, as a workaround you can try a different player or **temporarily** disable windows firewall while streaming. 

## RTSP over TCP and UDP 
The SysDVR server supports both RTSP over TCP and UDP, this usually doesn't matter but I've found different programs will connect using different modes, eg. mpv will always use TCP while obs will try UDP first and then TCP. Depending on your network environment you can find one to perform worse than the other so you'll have to test which one works best for you.

In mpv you can force udp mode by running `mpv rtsp://<SwitchIpAddress>:6666/ --rtsp-transport=udp`.