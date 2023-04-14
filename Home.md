Welcome to the SysDVR wiki, here you can find the new SysDVR guide.

Note that this guide is only for SysDVR verion 5.5, for previous versions refer to the [previous versions of the guide](https://github.com/exelix11/SysDVR/wiki/Home/_history) 

Before starting here's a few info to keep in mind:
- To use SysDVR your console must be hacked, as in be running a CFW
- Users reported that SysDVR doesn't seem to cause bans
- Only games that support video recording (long press of the capture button) are compatible with SysDVR
    - There is an [experimental patch](https://github.com/exelix11/dvr-patches) to enable support for all games, use it at your own risk
- To stream homebrew you must launch a game that supports video recording with title takeover, aka keeping R pressed while launching the game will actually launch the homebrew launcher
- Stream quality depends heavily on the environment, you need a good usb wire or a stable connection
   - Stable connection means good WiFi signal strength on both pc and switch, NOT your internet speed

## Getting started
The first step is to [set up SysDVR on your console](https://github.com/exelix11/SysDVR/wiki/Setting-up-SysDVR).

Now you have to choose a streaming mode, you can change the streaming mode at any time by launching the SysDVR settings app from the homebrew menu on your console. \
(If you downloaded the USB only version you can't change the streaming mode and won't find the settings app)

There are three streaming modes available:
- **TCP Bridge (recommended)**: Stream with max possible quality via network. 
   1) [Setup SysDVR-Client on your pc](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup) (Only the first time)
   2) Then follow the [TCP Bridge guide](https://github.com/exelix11/SysDVR/wiki/Network-TCP-Bridge-mode)
- **USB**: Stream with max possible quality via USB, doesn't work when docked.
   1) [Setup SysDVR-Client on your pc](https://github.com/exelix11/SysDVR/wiki/SysDVR-Client-setup) (Only the first time)
   2) [Install the custom USB driver](https://github.com/exelix11/SysDVR/wiki/USB-Driver) (Only the first time)
   3) Then follow the [USB streaming guide](https://github.com/exelix11/SysDVR/wiki/USB-streaming)
- **Simple network mode**: Stream with ok quality via network directly to a video player. This mode doesn't require the client app so you can stream to your phone or smart tv but it may have high latency or not look as good as the others. 
   - Follow the [simple network mode guide](https://github.com/exelix11/SysDVR/wiki/Network-RTSP-mode-(default-mode))

**In case of issues read the [troubleshooting page](https://github.com/exelix11/SysDVR/wiki/Troubleshooting)**